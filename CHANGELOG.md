# Changelog

## [1.1.7] – 2026-11-18

- Fix: HTTP errors (e.g. 429) are no longer treated as “no more pages” and cached as empty results
- Fix: Cached reviews that have since dropped out of the 12-month window are no longer counted
- Show “No current reviews” when a plugin has no ratings in the last 12 months
- Use pagehide instead of beforeunload; reload automatically when restored from back/forward cache
- README aligned with the actual behavior
- Code cleanup
- If you are still here, thank you! So I know I'm not wasting my time writing these lines.

---

## [1.1.6] – 2026-03-05

- Render unto Firefox what is Firefox’s (Firefox users will get https://addons.mozilla.org
 instead of the Chrome Web Store in the credits.)
- A little bit of this, a little bit of that

---

## [1.1.5] – 2026-02-16

- Internal cleanup and stability polishing. Nice and tidy.
- Tightened a few small screws, or rather tiny, almost imperceptible ones.

---

## [1.1.4] – 2026-02-15

- Living on the edge? A rare edge case has been fixed where leaving the page while retrieving data and returning to it would display an incorrect result.
- Gave the X-axis and year labels a gentle nudge so they finally behave like civilized UI elements.
- Under-the-hood codebase cleanup — cleaner internals, same performance.

---

## [1.1.3] – 2026-02-12

- Speed! (parallel fetching). Like when another checkout suddenly opens at the supermarket.

---

## [1.1.2] – 2026-02-09

- Arabic translation added, thanks @FakhriAz
- small changes (don't ask, it's boring)

---

## [1.1.1] – 2026-02-05

- Hello Firefox 🦊

---

## [1.1.0] – 2026-02-05

- The extension, formerly known as 'WP Rating Trend', has been renamed to 'WordPress Plugin Rating Trends'. If Prince can do it, so can I.
- Footer credits added.

---

## [1.0.9] – 2026-02-04

- \***NEW**\* Now with 100% more loading animation  
  … but automatically disabled for users who prefer reduced motion

---

## [1.0.8] – 2026-02-02

- The number of reviews per 12 months is now displayed (no more secrets between us).
- small fixes

---

## [1.0.7] – 2026-02-02
- some small adjustments to make the extension Chrome Web Store ready

---

## [1.0.6] – 2026-01-31
- Dutch translation added, thanks to Peter Smits, plus a small text change. Details matter.
- Coming from a localised page, you will now be redirected correctly to a page where you will see the chart, and no longer to the reviews without any chart (not even a very small one).
- Not so logical strings are more logical now, thanks @la-geek.

---

## [1.0.5] – 2026-01-30
- Refinements, small fixes, a bit of Salt’n’Pepa.

---

## [1.0.4] – 2026-01-30

### Improved
- You don't understand what the chart is all about? Tooltips are here to help. Furthermore, there's a legend, too.

---

## [1.0.3] – 2026-01-29

### Bugfixing
- You could get into a "Loading data..." loop. Loops are for roller coasters.
- sometimes it's the small things - small translation fix (german)

### Improved
- The dots are grown up! (More reviews make bigger dots)

---

## [1.0.2] – 2026-01-27

### Bugfixing
- When on localised page, show a link instead of "Loading data…" - you like that more, don't you?
- Caching is back

### Improved
- Caching got lost on the way - it's back and stronger than ever! (7 days instead of 6 hours)

---

## [1.0.1] – 2026-01-26

### Improved
- More accurate visual distinction between real data points and interpolated segments
- Bezier-based line rendering without visual overshoot
- General chart robustness across plugins with sparse reviews

---

## [1.0.0] – 2026-01-22
- Initial release
