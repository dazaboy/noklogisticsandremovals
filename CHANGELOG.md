## Changelog — NOK LOGISTICS & REMOVALS website

### Unreleased
- Added responsive image support and lazy-loading to gallery images (srcset, sizes, loading="lazy", decoding="async").
- Added -webkit-backdrop-filter vendor prefix for Safari compatibility in `assets/css/style.css`.
- Removed unsupported `referrerpolicy` from the Google Maps iframe and added an accessible `title` in `contact.html`.
- Added a theme-color meta tag variant for light color-scheme in `index.html` (progressive enhancement).
- Prepared favicon/manifest scaffolding and image-generation scripts (requires ImageMagick locally to produce icon files and responsive image variants).

Notes:
- Responsive image files (400/800/1200 widths) must be generated in `assets/images/` before the srcset targets become live. See `assets/images/GENERATE_FAVICONS.ps1` and the project README for commands.
