# Photo Studio Tools

Single-file, static site (no build, no server, no payment). Photos never leave the browser.

**Tabs:** Passport photo (40x50 mm, A4 sheet, batch, background color, pairs, straighten) · ID card A4 · Document A4 · Resize (px + max KB) · Signature · CV maker (2 designs, Bangla/English) · Job ledger (saved in browser, CSV export).

## Run
Open `index.html` in a browser, or host it free with GitHub Pages:
1. Push `index.html` and `README.md` to a new GitHub repo.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open `https://<username>.github.io/<repo>/`

## AI
Background removal and face alignment use Google MediaPipe models (Apache 2.0), loaded from a CDN the first time (about 20-30 MB, then cached by the browser). Internet is needed for the first load. If loading fails, the page falls back to a simple edge-based method.

## Notes
- Face detection uses the browser `FaceDetector` API (Chrome). Elsewhere, photos start centered; use the sliders.
- Background replacement is edge flood-fill: best on plain backgrounds.
- Job ledger uses localStorage: export CSV regularly.

## Next
Bundled face model (MediaPipe/face-api) for all browsers, handwriting OCR, customer file library and logins (Supabase/Firebase).
