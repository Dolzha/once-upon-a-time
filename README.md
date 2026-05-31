# 🧥 Once Upon a Time — Vintage Store Landing

A landing page for a vintage clothing store. A warm, paper-like aesthetic with a curated catalog and a request form. No bundler — React and JSX compile directly in the browser.

**🔗 Live demo: [once-upon-a-time-orcin.vercel.app](https://once-upon-a-time-orcin.vercel.app)**

![Once Upon a Time preview](preview.jpg)

## Features

- Editorial hero and a catalog of selected items
- Request form (UI)
- Warm, typography-driven design

## Tech stack

- **React 18** (UMD) + **Babel standalone** (in-browser JSX)
- Plain CSS
- Cormorant Garamond / EB Garamond / Inter

## Getting started

The in-browser Babel loads JSX via fetch, so a local HTTP server is required (opening the file directly won't work):

```bash
python -m http.server 8765
```

Then open http://localhost:8765/
