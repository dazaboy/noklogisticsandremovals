# Diff Summary

Files changed:

- gallery.html
  - Added responsive `srcset` and `sizes` attributes to gallery images.
  - Added `loading="lazy"` and `decoding="async"` for improved performance.

- assets/css/style.css
  - (Already updated earlier) Added `-webkit-backdrop-filter` vendor prefix for broader compatibility.

- contact.html
  - Removed unsupported `referrerpolicy` attribute from iframe and added an accessible `title` attribute.

- index.html
  - Added `meta name="theme-color"` variant for light color-scheme (progressive enhancement).

Other artifacts:
- CHANGELOG.md — high-level summary of changes.
- assets/images/GENERATE_FAVICONS.ps1 / .sh — scripts added previously to help generate icons (ImageMagick required locally).

Notes:
- Responsive image files referenced by `srcset` must be generated locally (pattern: originalname-400w.jpg, -800w.jpg, -1200w.jpg) for browsers to pick the appropriate size. I can generate these or update filenames if you provide the resized files or allow running ImageMagick locally.
