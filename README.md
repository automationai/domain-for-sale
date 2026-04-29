# Premium Domain Portfolio

Static landing site for a small, curated portfolio of premium domain names.

## Domains

- **marmotdelight.com** — brandable two-word .com (outdoor / pet / food / wellness)
- **blueicegadget.com** — keyword-rich .com (tech / gadget / ecommerce)
- **groupdeal.ca** — descriptive Canadian .ca (group buying / deals / marketplace)
- **gacds.com** — short 5-letter .com (SaaS / consulting / corporate acronym)

## Contact

All offers and inquiries: **jun.pan.ca@gmail.com**

## Site

Built as a static site — pure HTML + CSS, no build step. Hosted on GitHub Pages.

- `index.html` — portfolio homepage
- `marmotdelight.html`, `blueicegadget.html`, `groupdeal.html`, `gacds.html` — per-domain landing pages
- `styles.css` — shared stylesheet
- `404.html` — fallback page
- `sitemap.xml`, `robots.txt` — SEO

## Optional: Pointing the actual domains here

To direct traffic from each for-sale domain to its landing page:

1. Update DNS at your registrar to forward each domain (with masking off) to the corresponding URL on the GitHub Pages site, e.g. `https://<your-username>.github.io/<repo-name>/marmotdelight.html`.
2. Or, if you'd prefer a custom subdomain like `for-sale.yourdomain.com`, add a `CNAME` file to this repo and configure DNS per [GitHub's docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
