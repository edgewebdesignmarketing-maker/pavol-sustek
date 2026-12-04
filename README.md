# Pavol Sustek – demo landing page

Static one-pager: `index.html` + `styles.css`. Open `index.html` in a browser, no build step.

## Re-skin
All colors, fonts, spacing and radius are CSS custom properties at the top of `styles.css`.

## Brand fonts (not included – licensed)
Drop these files into `fonts/`; until then the page falls back to Helvetica Neue / Arial:
- `fonts/BTGrotesk-Regular.woff2` – BT Grotesk Regular (BeauType): wordmark, H1, H2
- `fonts/MakkingVariable.woff2` – Makking Variable: location label + services block
Manrope (body, buttons) loads from Google Fonts.

## Open placeholders
- `[DOMENA]` – canonical URL (also make og:image / JSON-LD image absolute)
- `[IČO]`, `[E-MAIL]` – footer
- Hero photo was cleaned of sketch annotations by inpainting; replace `img/realizacia-zilina-*.webp` with the original, unannotated photo.
