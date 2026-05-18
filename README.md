# Sri Krishna Mandir Singapore — Website

Redesign of [srikrishnamandir.org](https://srikrishnamandir.org) for ISKM Singapore.

## Structure

| Path        | Page             |
|-------------|------------------|
| `/`         | Home Page        |
| `/about`    | About Us         |
| `/contact`  | Contact Us       |
| `/patron`   | Become a Patron  |

Each page is a single self-contained HTML file with inline CSS and JS — no build step required. Static assets live alongside each page in `images/` subfolders.

## Stack

- Plain HTML + CSS + vanilla JS (no framework)
- Hosted on [Vercel](https://vercel.com)
- Three.js + d3-geo on the About page (interactive globe of ISKM centers worldwide)
- Font Awesome 6.5.1 + Playfair Display + Source Sans 3 (Google Fonts)

## Local preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

Every push to `main` redeploys automatically to the production URL.
No preview deployments are created for other branches (configured in `vercel.json`).

## Brand

Follows the ISKM Brand Guidelines v1.0:
- Navy `#1e3a6e` · Gold `#f4c96b` · Pink `#f8a4c0` · Cream `#fdf5ed`
- Playfair Display (display) + Source Sans 3 (body)
- Patron CTA (pink) is the primary conversion action; Donate is the secondary
