# FMCGLOBAL website

A bilingual Thai/English static landing page for FMCGLOBAL.

## Files

- `index.html` — responsive website, language switch, styles, and page content.
- `favicon.svg` — site icon.
- `_headers` — security response headers for Cloudflare Pages.

## Cloudflare Pages deployment

This repository is ready to be connected as a static site:

1. In Cloudflare, open **Workers & Pages** and create a Pages project from an existing Git repository.
2. Authorize the GitHub connection and choose `9kornz/FMCGLOBAL`.
3. Set the production branch to `main`.
4. Use no framework preset, leave the build command blank, and set the build output directory to `.`.
5. Deploy. Cloudflare will publish the top-level `index.html` and redeploy when changes reach `main`.

The Cloudflare account connection, Pages project creation, and optional custom domain must be completed in the Cloudflare dashboard. No API token or account credentials are stored in this repository.
