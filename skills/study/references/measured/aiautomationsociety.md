# aiautomationsociety.ai (community landing page, no award recorded, https://aiautomationsociety.ai/)

Clean-room teardown: behaviour and numbers only. The identity (the night-ridge photography, event and classroom photos, the mock app screen, the copy, the palette as a set) belongs to its owners; borrow the technique, never the identity. Built into `skills/scroll-story/references/render-engine-and-patterns.md`, `skills/signature-site/references/typed-heading-reveal.md` and two `skills/motion-qa` checks.

Source tags used in this file: **READ** = read from the shipped code; **SEEN** = seen in full-page screenshots; **INFERRED** = reasoning, not observed. **Nothing here was timed at runtime** (see "Not verified"), so a READ value is exact as written in the code and still unmeasured as behaviour. Re-measure with the `study` skill before relying on a duration or a feel.

## Stack (read from the public files; nothing saved)
Hand-built static page: `index.html` (32 KB), `styles.css` (31 KB), `app.js` (14 KB, one IIFE), Lenis vendored (19 KB). No framework, no build step, no GSAP, no three.js. [READ + REA] Fonts: Montserrat 400/500/600; Roboto Mono 400/500 for small labels. [READ] About 30 local media files: JPG photos, WebP ridge layers for the hero, avatars. [READ] Sections in order: nav, hero, intro, features (tabbed photo carousel), get (stacked decks), live (dated event rows), plans, faq (tabbed), videos, cta, footer. [READ]

## Engine
| Decision | Detail | Source |
|---|---|---|
| One render function | every scroll effect derives from one scroll value in a single `render(y)`; exposed as `window.__ais.render(y)` so a test can drive it by hand | READ |
| Read, then write | `render` reads all rects first, then writes all transforms, so each frame lays out once | READ |
| Near-viewport work only | IntersectionObservers flag sections as near; off-screen sections get no work and `will-change` is removed from them | READ |
| Phones (under 900 px) | scroll events coalesced to one render per frame (Lenis smooths only the wheel; touch stays native); decks become a plain list; gradient canvas at 1/8 resolution, 30 fps | READ |
| Reduced motion | Lenis off, no parallax, reveals and typed headings shown instantly, gradient drawn once as a still | READ |

## Moments
One easing everywhere: `cubic-bezier(.22, 1, .36, 1)`. Durations 0.2 to 0.4 s for hover and colour, 0.6 to 1.1 s for reveals and movement. No keyframe animations. [READ]

| Moment | Trigger or scroll range | Duration | Easing | Source | Confidence |
|---|---|---|---|---|---|
| Smooth scroll: Lenis lerp 0.14 (default is 0.1), wheelMultiplier 1; touch native | wheel | not timed | exponential, lerp 0.14 | READ | high as written; feel not timed |
| Anchor links | click | 1.4 s, offset -70 px | Lenis scrollTo | READ | high as written |
| Hero parallax: three ridge layers at scroll rates far 0.31, mid 0.17, front 0; product-screen mockup 0.2; `translate(-50%, y * rate)` | scrubbed, only while the hero is in view | n/a | linear | READ | high as written |
| Background drift around the viewport centre: rates 0.08, 0.18, 0.09, 0.02; `translateY(-centerOffset * rate)` | scrubbed | n/a | linear | READ | high as written |
| Reveal on enter: fade plus 18 px rise; optional delays 80 / 180 / 260 / 380 ms | IntersectionObserver threshold 0.12, rootMargin bottom -8%, once | 1 s | house curve | READ | high as written |
| Typed headings (11 of them): split to characters; each from opacity 0, blur 6 px, 4 px down | fires once at 40% visible | opacity 0.32 s; blur and move 0.5 s; 22 ms stagger per character, total stagger capped at 1.4 s | house curve | READ + SEEN | high as written; SEEN mid-reveal in a still |
| Typed headings on phones | same | same, no blur | house curve | READ | high as written |
| Intro spotlight: paragraphs dim by distance from the viewport middle, floor opacity 0.22; `o = max(.22, 1 - max(0, d - .1) * 1.3)`, `d = abs(centre - vh/2) / (vh * 0.42)` | scrubbed | n/a | piecewise linear | READ + SEEN | high as written |
| Stacked decks: 4 cards, CSS `position: sticky` (top 120 px, 628 px tall, radius 28 px); as the next card covers one, the one beneath scales to 0.95 and dims to brightness 0.55 | scrubbed, proportional to overlap | n/a | linear in overlap | READ + SEEN | high as written |
| Stacked decks on phones (under 900 px) | none: a plain list | n/a | n/a | READ | high as written |
| Nav: 72% black ground, 16 px backdrop blur and a bottom line | after 40 px of scroll | 0.2 to 0.4 s family | house curve | READ | high as written |
| Progress bar: 2 px bar at the top, `scaleX(progress)`, blue gradient with a glow and a glowing white dot on its leading edge | scrubbed over the page | n/a | linear | READ | high as written |
| Feature carousel: 4 tabs auto-advance; a click restarts the timer | every 4.5 s, only while on screen | n/a | n/a | READ + SEEN | high as written |
| Live gradient: canvas of 5 radial blobs on slow sine paths, additive blending; half resolution plus CSS blur on desktop; stops off screen and in hidden tabs | continuous | n/a | sine | READ + SEEN | high as written |
| Dated rows: an event row is removed after its `data-until` date | page load | n/a | n/a | READ | high as written |

Derived from the spotlight formula (arithmetic, not observed) [INFERRED]: a paragraph is fully opaque only while its centre is within 4.2% of the viewport height of the middle (`d <= 0.1`); it reaches the 0.22 floor when its centre is 29% of the viewport height away (`d = 0.7`). At the floor, near-white text on the near-black ground is about 1.8:1 contrast (computed from the two hex values below, not sampled from pixels).

## Design (for the look, not for reuse)
- Grounds `#050506`, `#0b0c0e`, `#121316`; text `#f4f5f7` at 100 / 64 / 40 / 24%; lines white at 8% and 14%; accent `#37bdf8` used sparingly (deep `#1f6f9f`). [READ]
- Type: Montserrat; 11 to 17 px body and UI, 22 to 26 card titles, 32 to 40 section titles, 56 hero. Radii: pills 999, big cards 28, cards 18 to 24, small 8 to 12. Content 1080 px wide, wide 1265, nav 60 tall; breakpoints 1100 / 1000 / 900. [READ]
- Look: dark, calm, photographic; small chips with a blue dot label each section; two-tone section titles, second line grey. [SEEN]

The one decision that makes it work: one scroll value, one function. Every scroll effect on the page is a pure function of `y` computed in a single `render(y)` that reads first and writes second, and only for sections near the viewport. That is why a 14 KB script with no animation library can run parallax, drift, a spotlight, stacked cards and a progress bar together, and why the whole page can be tested by calling `render(y)` by hand. One easing curve does the same job for everything timed.

What to borrow: the single `render(y)` engine with read-then-write and a test hook; near-viewport gating and a cheaper canvas on phones; sticky stacked decks (scale 0.95, brightness 0.55, plain list on phones); the per-character heading reveal (22 ms stagger capped at 1.4 s, no blur on phones); the distance-from-centre paragraph spotlight; Lenis lerp 0.14 as "smooth but not floaty"; one easing curve for the whole page.

What not to borrow [INFERRED, from the code and stills; no assistive technology was run]: the letter-split headings carry no `aria-label` and no hidden full-text copy, so a screen reader may read them letter by letter; the 4.5 s auto-advancing carousel has no pause control, and a click restarts its timer instead of stopping it (WCAG 2.2.2); the spotlight floor of 0.22 takes paragraphs far from the centre down to about 1.8:1 contrast (computed), below any legibility line; pixel values for the deck (120 px top, 628 px tall) instead of viewport units; the identity itself.

## Not verified
No live CDP probes, no frame timing, no real-device scrolling, no screen-reader pass. Every motion value above is from the shipped code, not from runtime measurement: durations, the feel of lerp 0.14, frame pacing with the gradient running, and the phone path are all unmeasured. The two accessibility watch-outs are inferred from the markup and script, not confirmed with a screen reader or a keyboard run.

Studied on: 2026-11-18, from the public HTML, `styles.css`, `app.js` and the vendored `lenis.min.js`; REA CLI analysis (rea-agents 6.7.0, `analyze-javascript-application`, Evidence `ev_e1f0f1bfc854d39cdbd7ee9062e1ab583651e38f14d81a4833f3fa69f38b9853`, 2 JS files parsed); full-page screenshots at 1440 and 390 px. Evidence kept outside the repo.
