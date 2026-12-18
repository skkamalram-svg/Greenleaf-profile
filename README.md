# Greenleaf Mechatronic

The marketing website for Greenleaf Mechatronic, a turnkey contract-manufacturing and virtual-factory partner. It covers precision tooling, 2K/IML molding, surface finishing, line-ready sub-assemblies, the four-gate engineering review, the lean factory audit and consulting services, and it includes a downloadable company presentation.

## Technologies

- Plain HTML, CSS and a short inline script (no framework, no build step)
- Google Fonts (Barlow Condensed and IBM Plex Sans)
- Hosted on Netlify, which publishes the `public/` folder as configured in `netlify.toml`

## Project layout

```
public/
  index.html                  the whole site: markup, styles and the menu script
  greenleaf-presentation.pdf  the company presentation linked from the site
  og-image.png                the 1200x630 image shown when the site is shared
netlify.toml                  publish folder and cache headers
```

## Running locally

Any static file server works, for example:

```
npx serve public
```

You can also use `netlify dev`.

## Editing

- Text and sections are all in `public/index.html`. Sections use ids that the navigation links to: `why`, `gates`, `capabilities`, `lean`, `consulting`, `contact`.
- To change the presentation, replace `public/greenleaf-presentation.pdf` and keep the same file name.
- The social sharing tags (`og:url`, `og:image`, `twitter:image`) point to `https://app-2910c4.netlify.app/`. Update them if the site moves to a custom domain or a new project name.
