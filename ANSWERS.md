# CSS Assignment 3.5  Responsive Design & Debugging

## 1. Mobile-first approach
I wrote base styles for small screens, then used `min-width`-free overrides at
`max-width: 900px`, `600px`, and `360px` to adjust layout where needed. Fluid
values (`clamp()`, `minmax()`, `auto-fit`) reduce how many breakpoints are
required.

## 2. Fluid grids
`.products` and `.pricing-grid` use:
```css
grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));