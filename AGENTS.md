# AGENTS.md

## Architecture
This is a static, single-page marketing site for Greenleaf Mechatronic with no build step and no backend. Netlify publishes `public/` as it is (see `netlify.toml`).

## Key files
- `public/index.html`: the entire site. CSS sits in one `<style>` block in `<head>`, with design tokens as CSS custom properties on `:root` (spruce green and signal yellow palette, Barlow Condensed headings, IBM Plex Sans body text). A small inline IIFE at the end of `<body>` handles the mobile menu and the footer year.
- `public/greenleaf-presentation.pdf`: linked from the hero, the contact section and the footer using the `download` attribute.
- `public/og-image.png`: the social preview image. The OG and Twitter tags use absolute URLs on `https://app-2910c4.netlify.app/`.

## Conventions
- Keep the site dependency-free: no framework, bundler or package.json unless a future feature truly needs one.
- Make small, in-place edits to `index.html` and reuse the existing classes and tokens instead of adding new styles.
- In-page navigation relies on section ids (`why`, `gates`, `capabilities`, `lean`, `consulting`, `contact`, `audit`). Keep the links and the ids in sync.
- Icons are inline SVG `<symbol>` elements referenced with `<use href="#i-...">`.
- Contact happens through `mailto:` and `tel:` links only. There is no form. If you add one, use Netlify Forms. Form detection is currently turned off for this project, so it must be turned on as described in the netlify-forms skill.
