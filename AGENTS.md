# Project guidance

This repository is a GitHub Pages website built with Jekyll.

- Keep page content in `pages/*.html` and preserve their current URLs via `permalink` front matter unless a change explicitly requires otherwise.
- Store shared structured data (such as contacts and garage availability) in `_data/`.
- Use Jekyll front matter and the shared layout in `_layouts/` for page metadata and the document shell.
- Put reusable markup in `_includes/` and reference it with Liquid `{% include ... %}` tags.
- Keep shared styles in `styles.css`; use root-relative paths (e.g., `/styles.css`, `/trailer/1/single-bike.jpg`) for internal links and asset URLs.
- You can check the rendered result on the preview server available at `http://host.docker.internal:4000`.
