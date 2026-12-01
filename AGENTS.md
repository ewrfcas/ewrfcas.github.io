# Repository Guidelines

## Project Structure & Module Organization
This repository is a static personal academic website. The main page lives at `index.html`, with shared styling in `stylesheet.css`. Images and thumbnails are stored in `img/`, downloadable files such as the resume live in `data/`, and `Uni3C/index.html` is a separate project page. There is no `src/` or build output directory; edits are made directly to the published assets.

## Build, Test, and Development Commands
No build step is required. For local preview, run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000`. Use `open index.html` for a quick browser check on macOS, but prefer the local server when verifying image paths and relative links. There is no automated test suite in the repository.

## Coding Style & Naming Conventions
Use 2-space indentation in HTML and CSS to match the existing files. Keep HTML semantic and prefer clear section comments only when structure is hard to follow. Reuse the current lowercase naming style for assets, for example `img/worldcompass.jpg`. When adding new pages or files, use short lowercase names with hyphens only if needed.

## Testing Guidelines
Validation here is manual. After each change, verify the homepage loads, navigation anchors still work, PDFs download from `data/`, and newly added images render at the expected size. If you touch project-specific content such as `Uni3C/index.html`, test that page directly in the browser as well.

## Commit & Pull Request Guidelines
Recent history uses short, imperative commit messages such as `update index, cvpr2026` and `update paper info`. Follow that pattern: keep subjects brief, lowercase, and focused on the visible change. Pull requests should include a short summary, note any updated assets or links, and attach screenshots for layout changes so visual regressions can be reviewed quickly.

## Content & Asset Tips
Optimize large images before committing and keep filenames stable when replacing existing assets to avoid broken references. For publication updates, change the relevant HTML content and confirm linked images, PDFs, and external URLs all resolve correctly.
