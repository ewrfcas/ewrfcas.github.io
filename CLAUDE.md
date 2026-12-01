# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Personal academic website for Chenjie Cao, deployed via GitHub Pages at `ewrfcas.github.io`. Based on Jon Barron's academic website template but heavily customized with a modern card-based design.

## Architecture

This is a static site with no build system, package manager, or tests. Changes are deployed by pushing to the repository.

- **`index.html`** — The entire website is a single HTML file with all CSS inlined in a `<style>` block. It contains: hero/bio section, experience timeline, publications list, and awards. This is the only file you typically need to edit.
- **`stylesheet.css`** — Legacy Lato font-face definitions from the original Barron template. The current site uses Google Fonts (Inter + Source Serif 4) loaded via `<link>` in `index.html`, so this file is effectively unused.
- **`img/`** — Publication thumbnails and profile photo. Images are referenced by filename in `index.html`.
- **`data/`** — Contains `resume_ccj.pdf`.
- **`Uni3C/`** — A redirect page (`index.html`) that forwards to an external project page.

## How to Preview

Open `index.html` directly in a browser, or use any local HTTP server (e.g., `python3 -m http.server`).

## Adding a Publication

Publications are in the `<!-- PUBLICATIONS -->` section of `index.html`, grouped by year with `<div class="year-divider">` headers. Each publication follows the `.pub-card` structure:

```html
<div class="pub-card">
  <div class="pub-thumb"><img src="img/FILENAME.jpg" alt="NAME"></div>
  <div class="pub-info">
    <div class="pub-title"><a href="PAPER_URL">TITLE</a></div>
    <div class="pub-authors">AUTHORS (<strong>Chenjie Cao</strong> for self)</div>
    <div class="pub-venue"><span class="venue-name">VENUE YEAR</span></div>
    <div class="pub-links">
      <a href="URL">page</a>
      <a href="URL">paper</a>
      <a href="URL">code</a>
    </div>
    <div class="pub-desc">One-line description.</div>
  </div>
</div>
```

Use `<span class="venue-badge">Oral</span>` or `<span class="venue-badge">Highlight</span>` after the venue name for special designations. Use `*` in author lists for equal contribution.

## Styling

All CSS is in the inline `<style>` block of `index.html` using CSS custom properties (e.g., `--accent`, `--card-bg`, `--border`). The design is responsive with a mobile breakpoint at 640px. The visitor counter uses the busuanzi third-party script.
