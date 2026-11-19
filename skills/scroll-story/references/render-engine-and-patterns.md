# One render function, near-viewport gating, and three scroll patterns

Source: `../../study/references/measured/aiautomationsociety.md` (studied 2026-11-18). Every number marked *reference* was read from that site's shipped code and **not timed at runtime**; treat durations and feel as leads until re-measured. Lines marked *ours* are this plugin's judgment, added where the reference conflicts with `../../../shared/defaults.md` or leaves a gap. No code here is the reference's; the sketches were written from the behaviour.

Read this when a page has many light scroll effects (parallax, drift, a spotlight, stacked cards, a progress bar) and no timelines, or when a build stutters because several handlers each read layout and write styles.

## 1. One render(y)

Reference: every scroll effect on the page derives from one scroll value inside a single `render(y)`. The function reads all rects first, then writes all transforms, so each frame lays out once. It is exposed on `window` so a test can call `render(y)` by hand. On phones, scroll events are coalesced to one render per frame.

This is the DOM form of the one-ticker rule in `../../web-3d/references/principles-3d.md` (§25) and of `chapter(name, render(p))` in the product-story template: one owner per animated value, one place that turns scroll into pixels.

```js
// One scroll value in, every effect out. All reads before any write.
const fx = [];                                  // {el, near, docTop, measure(y, vh), apply()}
let queued = false;

function render(y = scrollY) {
  const vh = innerHeight;
  for (const f of fx) if (f.near) f.measure(y, vh);   // read phase: maths, and live rects only where needed
  for (const f of fx) if (f.near) f.apply();          // write phase: transform and opacity only
}

addEventListener('scroll', () => {              // one render per frame, however many scroll events fire
  if (queued) return;
  queued = true;
  requestAnimationFrame(() => { queued = false; render(); });
}, {passive: true});

window.__page = {render};                       // test hook: __page.render(1200)
```

Rules (*ours*, from the reference's two decisions):
- A write followed by a read in the same frame forces a second layout. Keep every `getBoundingClientRect`, `offsetTop` and `getComputedStyle` in the read phase.
- Cache what does not move: measure each element's document offset on load, on resize and after fonts load, and compute its viewport position as `docTop - y`. Read live rects only for elements whose position scroll changes in a way the cache cannot know (anything `position: sticky`).
- The hook is exact only for effects computed from cached offsets. For sticky-dependent effects, scroll for real (`scrollTo(0, y)`), then call `render()`.
- The hook is what makes the Determinism gate in `../../motion-qa/references/qa-automation.md` cheap: the same `y` must give the same frame from above, from below and after a reload. No timers and no hysteresis on scroll position inside `render`.
- Under `?capture` (see `../../../shared/web-studio/README.md`) run without Lenis, so `scrollY` is the value `render` sees.
- Choose this engine when the page has no pinned timelines. With pinned chapters and timelines, keep ScrollTrigger and apply the same read-then-write order inside each `onUpdate`. Never run both a hand-rolled scroll handler and ScrollTrigger on the same property.

## 2. Near-viewport gating

Reference: IntersectionObservers flag each section as near; a section that is not near gets no work in `render`, and `will-change` is removed from it. The gradient canvas stops off screen and in hidden tabs. On phones the canvas runs at 1/8 resolution and 30 fps (half resolution plus a CSS blur on desktop).

```js
const io = new IntersectionObserver((entries) => {
  for (const e of entries) {
    const f = fx.find((f) => f.el === e.target);
    f.near = e.isIntersecting;
    f.el.style.willChange = f.near ? 'transform, opacity' : '';   // promoted only while it can move
  }
  render();
}, {rootMargin: '50% 0px'});                    // ours: the reference's margin was not recorded
fx.forEach((f) => io.observe(f.el));

document.addEventListener('visibilitychange', () => {
  document.hidden ? stopCanvas() : startCanvas();   // plus the same stop when its section is not near
});
```

- This is the scroll-page form of "`will-change` on the few elements that move, removed when they stop" (`../../direct/references/principles.md` §14). A page that leaves `will-change` on thirty sections holds thirty layers in memory for nothing.
- Gate decorative canvases and video the same way: stop the loop off screen and when the tab is hidden; resume on entry.
- A blurred, low-resolution canvas is the cheap way to get a soft gradient: render small, let CSS scale and blur it. Set the resolution once per device tier, never during scroll.
- Never use `will-change` in a composition that is rendered frame by frame (failure mode 79).

## 3. Sticky stacked cards

Reference: four cards, each `position: sticky` (top 120 px, 628 px tall, radius 28 px). As the next card slides over one, the card beneath scales to 0.95 and dims to brightness 0.55, in proportion to how much of it is covered. Under 900 px wide there is no stack: a plain list.

```js
// read phase, per card i (not the last): how much of it the next card covers, 0 to 1
const a = cards[i].getBoundingClientRect(), b = cards[i + 1].getBoundingClientRect();
cover[i] = Math.min(1, Math.max(0, (a.bottom - b.top) / a.height));
// write phase
cards[i].style.transform = `scale(${1 - 0.05 * cover[i]})`;
shade[i].style.opacity = 0.45 * cover[i];       // a black overlay child; see below
```

- CSS sticky, not a GSAP pin: no pin spacer, native compositing on iOS (see the pin-entry row in `ios-safari.md`), works with Lenis.
- *Ours:* `filter: brightness()` repaints the card every frame, and `filter` is a bug by default (Frame budget row in `../../../shared/defaults.md`). A black overlay child fading from opacity 0 to 0.45 gives the same dimming on the compositor. Use the filter only if the Performance panel clears it at 4x CPU throttle.
- *Ours:* the reference sizes the card in pixels. 120 + 628 px needs a viewport about 750 px tall, so on a short laptop the bottom of each card never shows. Size it in viewport units with a cap, for example `height: min(628px, 100svh - 160px)`.
- A sticky stack is pinned scroll. Count its length in the pin budget by hand: the studio's pin check does not count CSS sticky (product-story `TEMPLATE.md`). The stack itself is the progress affordance (a visibly finite pile), and each card at rest is the readable stop.
- The covered card is no longer being read, so dimming it does not break the read rule. The top card must be still and fully opaque while it is the one on show.
- Phones and reduced motion: a plain list, no scale and no dimming.

## 4. Centre spotlight on paragraphs

Reference: each paragraph's opacity depends on how far its centre is from the middle of the viewport: `d = abs(centre - vh/2) / (vh * 0.42)`, `opacity = max(0.22, 1 - max(0, d - 0.1) * 1.3)`. Scrubbed; a pure function of scroll.

What the formula does (arithmetic on the reference's colours, near-white on near-black; computed, not sampled from pixels):

| Paragraph centre, distance from the viewport middle | Opacity | Contrast |
|---|---|---|
| up to 4.2% of viewport height | 1 | full |
| 10% | 0.82 | readable |
| 21% | 0.47 | about 4.5:1, the legibility line |
| 29% and beyond | 0.22 (floor) | about 1.8:1, decoration |

This presses against the first rule of this skill (text is readable wherever the user stops) and against the Text-still-while-readable gate (opacity at least 0.98 inside a reading range). *Ours:*
- With the reference's numbers, the nearest paragraph is always legible only if paragraph centres sit no more than about 40% of the viewport height apart: short paragraphs, tight spacing, one idea each. A long paragraph, or wide gaps, leaves stops where nothing on screen passes 4.5:1.
- The strict gate passes only in a band about 10% of the viewport height tall per paragraph. Declare that band as the paragraph's reading range (`data-read`), or widen the plateau (raise the 0.1 in the formula to about 0.25) so the band is a comfortable stop.
- For body copy people scan or reread, raise the floor to about 0.5 (about 4.9:1 on those colours; 0.47 is the 4.5:1 line). Recompute for the build's own colours.
- It is deterministic (no timers, no hysteresis), so it passes the Determinism gate as long as nothing else animates the same opacity.
- Reduced motion: every paragraph at full opacity.

## 5. Lenis lerp: two data points

| lerp | Site | What is known |
|---|---|---|
| 0.1 (the Lenis default) | landonorris.com | measured: a 100 px wheel notch reaches 50% at 150 ms, 90% at 416 ms, settles at about 950 ms |
| 0.14 | aiautomationsociety.ai | read from code, not timed. On the same exponential model it should reach 90% about 30% sooner (computed). The reference's own intent: smooth without feeling floaty |

- The 0.14 site keeps `wheelMultiplier` at 1, so the wheel still moves the page the distance the user asked for; only the catch-up is smoothed. The Scroll-ownership gate (ten 100 px ticks move 1000 px, plus or minus 5%) holds only at 1.
- The 0.14 site leaves touch native and switches Lenis off under reduced motion. The 0.1 site ignores reduced motion; do not borrow that.
- The decision whether to smooth at all is unchanged: see step 4 in `../SKILL.md` and `scroll-principles.md`.
- *Ours:* start at 0.1 for a slow, heavy page with a scrubbed 3D beat; move toward 0.14 for a reading page where 0.1 feels late. Time the notch before shipping either.
- The 0.14 site's anchor links: 1.4 s, offset -70 px (its header is 60 px tall). Match the offset to the build's measured sticky-header height.
