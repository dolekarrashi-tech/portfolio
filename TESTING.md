# Portfolio testing checklist

## Layout and navigation
- [ ] Open the home page at desktop width (1440px).
- [ ] Check tablet and mobile widths (768px and 390px).
- [ ] Confirm the mobile menu opens, closes after a navigation link is selected, and updates aria-expanded.
- [ ] Press Escape while the mobile menu is open; confirm it closes and focus returns to the menu button.
- [ ] Click outside the mobile menu and confirm it closes.
- [ ] Use Tab and Shift+Tab to check visible keyboard focus.
- [ ] Check the page with browser zoom at 200%.

## Content and links
- [ ] Confirm all four project links open the correct demos.
- [ ] Confirm GitHub and LinkedIn links open in a new tab.
- [ ] Confirm the footer year updates automatically.
- [ ] Check that no placeholder email, fake contact form or missing resume download is shown.

## Accessibility and resilience
- [ ] Check headings and landmarks with browser accessibility tools.
- [ ] Confirm the skip link appears on keyboard focus.
- [ ] Enable reduced motion and confirm the page remains usable.
- [ ] Check contrast and layout in forced-colors mode.
- [ ] Test with JavaScript disabled; all main content and links should remain readable.