# CSS Assignment Submission
Name: Shettima Abba
Assignment number: 3.5
GitHub repository URL: https://github.com/shetimaabba/module03_assignment3.5
Live preview URL: https://shettimaabba.github.io/module03_assignment3.5/
Compulsory platform: X
Direct social post URL: https://x.com/dev_fadawu/status/2136854425272725638

## What I built
I made the site mobile-first and responsive. I introduced CSS custom properties
for colours, spacing and typography, switched product/pricing/footer grids to
`repeat(auto-fit, minmax(..., 1fr))`, used `clamp()` for fluid type and spacing,
added a CSS-only hamburger menu (checkbox hack) for mobile navigation, and
added `prefers-reduced-motion` support. I documented real bugs I found in
DevTools and how I fixed them.

## What I learned (at least three points)
1. `repeat(auto-fit, minmax(260px, 1fr))` creates a fluid responsive grid
   without writing separate breakpoints for every screen size.
2. `clamp(min, preferred, max)` with `vw` gives fluid typography and spacing.
3. CSS custom properties (`--color-primary`) centralise design tokens; changing
   one variable updates every element that references it.
4. A checkbox + label can drive a mobile menu with no JavaScript
   (`:checked ~ .main-nav { display: block; }`).
5. `input { font-size: 16px }` prevents iOS Safari from zooming on focus, and
   `-webkit-text-size-adjust: 100%` stops font inflation in landscape.

## Biggest problem and how I fixed it
On mobile the page had horizontal scrolling and the featured pricing badge
overflowed the card. Using DevTools Device Toolbar I found the overflow came
from the fixed back-to-top button plus `img` without `max-width`. I fixed it
with `overflow-x: hidden` on `body`, `max-width: 100%` on images, and a media
query that repositions the badge at small widths. I verified the fix at 320px,
375px, 768px, and 1440px.

## Evidence
- Screenshots: evidence/before-3.5.png, evidence/after-3.5.png
- Responsive screenshots: evidence/responsive-320.png, evidence/responsive-768.png, evidence/responsive-1440.png
- Required exercise/game proof: evidence/css-diner.png + evidence/devtools-responsive.png
- Relevant report file: ANSWERS.md
