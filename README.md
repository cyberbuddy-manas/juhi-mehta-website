# Juhi Mehta — Personal Website

Bilingual (English / German) personal website for Juhi Sanjay Mehta. A self-contained
`index.html` plus the portrait in `assets/` — no build step, no dependencies.

## Features

- **EN / DE toggle** in the header; the choice is remembered in `localStorage`.
- **Automatic language detection**: first visit serves German if the browser's preferred
  languages include German, otherwise English.
- **Modern 3D look**: animated WebGL "silk" background (raw GLSL, no libraries),
  glassmorphism panels, pointer-tilt 3D cards, and a framed portrait that falls back to
  a "JM" monogram if the photo is missing.
- **Light & dark theme** via `prefers-color-scheme`, with a manual header toggle —
  page colors, browser chrome and the shader palette all adapt.
- **Graceful fallbacks**: static frame for `prefers-reduced-motion`, plain background
  without WebGL, tilt disabled on touch devices.
- Responsive layout, print-friendly, no external requests (fonts, icons and favicon are inlined).

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy

Any static host works (Vercel, Netlify, GitHub Pages). For Vercel: `vercel deploy`.

## Editing content

All content lives in `index.html`. Every piece of text exists twice, marked with
`lang="en"` and `lang="de"` attributes — edit both when changing content. CSS shows only
the active language based on the `data-lang` attribute on `<html>`.
