# Lightbox photo expansion — design

**Date:** 2026-08-01
**Project:** Heated Rivalry Bingo (hrbingo)

## Goal

Clicking any photo in the app expands it to fill the browser window; a click, ESC, or a × button dismisses it. Applies to both places photos appear: the main draw-view image and the review/history thumbnails.

## Design

- **State:** one new app-state field, `lightbox` — the URL of the image being viewed, or `null` (default).
- **Opening:** the two existing `React.createElement('img', …)` sites (main image, `currentImgEl`; review thumbnails, `imgEl` in `reviewView`) get an `onClick` that sets `lightbox` to that image's URL, and `cursor: zoom-in`.
- **Overlay:** a new template element rendered only when `lightbox` is non-null: a `position: fixed` full-window backdrop in the app's dark palette (`#0d0608` at ~95% opacity), the image scaled to **fill** the window — `width/height: 100%` with `object-fit: contain`, so images smaller than the window are upscaled (accepted trade-off: slight blur on small captures), larger ones scaled down, letterboxed either way — and a × button in the top corner. *(Amended 2026-08-01: was `max-width/max-height: 100%`, which never enlarges small images — they floated at natural size in the backdrop.)*
- **Closing:** clicking anywhere on the overlay (image included), pressing ESC, or clicking × sets `lightbox` back to `null`. The ESC key listener is registered once at component mount.
- **Scope:** all edits are inside the `data-dc-script` block of `index.html`. `support.js`, quote data, reveal/guess flow, language toggle, and image assignment are untouched. No pinch-zoom/pan — fit-to-screen only.

## Testing

Serve the repo locally on port 9000 and verify in Chrome:

1. Clicking the main draw image opens the lightbox; the image **fills** the window uncropped (small images are upscaled, not left at natural size).
2. Clicking a review thumbnail opens the same lightbox with the full (uncropped) image filling the window.
3. Each close path works: click overlay, press ESC, click ×.
4. The rest of the flow (draw, reveal, language toggle, assign image) behaves as before.
