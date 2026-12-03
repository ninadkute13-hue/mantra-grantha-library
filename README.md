# Mantra Grantha Library

A responsive Progressive Web App starter built around the supplied 2,993-page `FINAL_Index_Mantra.pdf`.

## Included
- Searchable, redesigned index generated from the first 12 PDF index pages (337 detected entries).
- Each entry opens its indexed PDF page directly.
- PDF.js rendering from the original PDF with zoom, fit, page navigation and full-screen controls.
- PWA manifest and service worker for installability on supported browsers.
- Original PDF retained unchanged at `pdf/library.pdf`.

## Run locally
Use a local HTTP server (do not open `index.html` as a `file://` URL):

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

PDF.js and Google Fonts are loaded from CDNs, so the first load requires internet access. The original PDF and app files are served from this project.

## Publish as a website / installable app
Deploy this folder to any static HTTPS host (for example, GitHub Pages, Netlify or Cloudflare Pages). On Android Chrome, open the hosted site and choose **Install app** / **Add to Home screen** when offered.

## Android APK
This folder is a PWA, not a signed APK. To create an APK, publish it over HTTPS and wrap the hosted PWA with a Trusted Web Activity (Bubblewrap) or Capacitor. An Android signing key and Android build environment are required to produce a distributable signed APK.

## Important index-data note
The PDF's embedded text layer contains OCR/font-mapping errors in some Devanagari titles. The extracted index JSON is a first-pass transcription and should be proofread against the scanned index pages before public release. Page targets are taken from the printed index entries; verify them during QA.
