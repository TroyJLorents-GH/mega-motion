# Typed heading reveal (an alternative to the highlight wipe)

Source: `../../study/references/measured/aiautomationsociety.md` (studied 2026-11-18). The numbers were read from that site's shipped code and **not timed at runtime**. The accessibility section is this plugin's fix: the reference ships the effect without it. Not built into the template; `motion/wipe.js` is still the highlight wipe.

## When to use it

Use it **instead of** the highlight wipe, never beside it, for a brand with no colour block to wipe with: calm, dark, photographic, where a slab of brand colour over every heading would be louder than the brand. One heading gesture per build still holds.

What it costs: the wipe is the brand mask in miniature, so intro, page change and heading are one event. The typed reveal has no mask sibling. A build that uses it keeps "one gesture" through one easing curve and one fade-and-rise family (section reveals, cards and headings all arrive the same way), not through the mark.

## The numbers (reference)

| Property | Value |
|---|---|
| Unit | one character |
| From | opacity 0, blur 6 px, 4 px below its place |
| Opacity | 0.32 s |
| Blur and rise | 0.5 s |
| Stagger | 22 ms per character; the total stagger is capped at 1.4 s, so a heading over about 64 characters shortens its step to fit |
| Trigger | once, when the heading is 40% visible |
| Easing | `cubic-bezier(.22, 1, .36, 1)`, the reference's only curve |
| Phones (under 900 px) | the same without blur: opacity and rise only |
| Reduced motion | final state at once, no split needed |

A 35-character heading finishes in about 1.25 s (34 steps of 22 ms, plus 0.5 s); the longest possible takes 1.9 s.

Build notes (*ours*):
- Use the build's own reveal ease (the template's wipe uses `power3.out`) rather than adding another curve to the system.
- `../../direct/references/principles.md` §32 says letters are for one or two hero words. The reference runs letters on eleven headings and gets away with it because the travel is 4 px, the cap is 1.4 s and it plays once. Keep it to section headings; never body copy, labels or anything inside a pinned reading range. A heading that takes more than about 1.3 s to finish is past the hero-reveal default (600 to 900 ms): shorten the cap before lengthening the heading.
- Wrap each word in an inline-block, no-wrap span and split characters inside it, so a line never breaks mid-word. Split after `document.fonts.ready`.
- Blur is an animated `filter`: paint work on every character, and a bug by default (Frame budget row in `../../../shared/defaults.md`). Desktop only, and only after the Performance panel clears it at 4x CPU throttle; phones get opacity and rise. Never animate `filter` on an ancestor of a scroller (iOS row in `../../scroll-story/references/ios-safari.md`).
- Apply the hidden start state from script, at split time. If the script fails, the heading is simply visible.

## Accessibility: one readable string (required)

A heading split into character spans can reach a screen reader as dozens of fragments, read letter by letter or in pieces. This is failure mode 27 in `../../../shared/failure-modes.md`. The heading must still expose its full text exactly once. Pick one:

1. **Heading with plain text.** Put the full text in `aria-label` on the heading and mark the split wrapper inside it `aria-hidden="true"`. This works on `h1` to `h6` (and on links and buttons) because those roles take an author-supplied name. GSAP SplitText does this by default (`../../web-3d/references/pipeline.md`).
2. **Anything else, or a heading that contains a link or emphasis.** Animate a copy marked `aria-hidden="true"` and keep a visually hidden copy with the real markup beside it. Use this for paragraphs, `div`s and `span`s: `aria-label` on an element with no naming role is not reliably read.

Either way:
- The text is in the HTML before any script runs, so reader modes, search engines and no-script visitors get the sentence.
- Nothing focusable sits inside an `aria-hidden` copy.
- Reduced motion: do not split at all.
- Check find-in-page still matches the heading and that selecting and copying it gives the words in order (not tested here).

`../../motion-qa/references/qa-automation.md` has the gate ("Split text accessible name") and the checklist line.
