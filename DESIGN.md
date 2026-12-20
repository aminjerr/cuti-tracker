# MYCUTI, design direction

Dials: ENERGY 2, RHYTHM 2, MOTION 1.
Reason: a personal leave tracker opened for a few seconds at a time.
Calm, scannable, one number first: the remaining annual balance.

## Decisions and reasons
- Brand navy #0A1F44, ocean #0B5FFF, amber #FFB020 stay fixed across user
  accent themes, so the logo and profile card never change identity.
- The logo mark keeps the one navy to ocean gradient in the app. It is the
  brand symbol, matching the app icon. Every other surface is solid:
  buttons, progress bars, ring, profile card, splash, accent swatches.
- Glass blur only on modal and panel scrims, where it separates a dialog
  from the page behind it. Topbar, bottom nav, slide panels and banners
  are solid so text contrast never depends on what scrolls underneath.
- Category colors are a data legend: blue annual, rose sick, violet
  emergency, green public holiday. Text shades pass WCAG AA 4.5:1 in
  light and dark mode, including button text on every accent theme.
- Uppercase labels mark data fields only, tracking kept at 0.05em.
- Radius 16px on cards, pill only for selectors and status chips.
- System font stack: no webfont download, native feel, full Malay and
  English coverage. Inter was named before but never loaded, so removed.
- Motion: panel slide and balance ring only, both tied to navigation or
  to the number changing. No decorative entrance animation.
