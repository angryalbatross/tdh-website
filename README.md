# Third Day Horticulture — tdhort.com

Hugo-powered lead-generation website for Third Day Horticulture in Tyler, Texas. Specializes in container gardens, commercial planters, and seasonal planter rotations.

## Build

```bash
hugo server
# production
hugo --minify
```

## Sitemap

- `/` Home
- `/services/` Services (overview)
  - `/services/commercial/` — Commercial Planter Services in Tyler, TX
  - `/services/residential/` — Residential Container Gardens in Tyler, TX
  - `/services/seasonal-rotations/` — Seasonal Color & Planter Rotations in Tyler, TX
  - `/services/planter-design/` — Planter Design & Installation in Tyler, TX
  - `/services/restaurant-planters/` — Restaurant Outdoor Planter Service in Tyler, TX
  - `/services/holiday-planters/` — Holiday & Christmas Planters in Tyler, TX
  - `/services/medical-office-planters/` — Medical, Dental & Healthcare Office Planter Services in Tyler, TX
- `/gallery/` Gallery (`/projects/` redirects here)
- `/service-area/` Service Area
  - `/service-area/tyler/`
  - `/service-area/flint/`
  - `/service-area/bullard/`
  - `/service-area/whitehouse/`
  - `/service-area/lindale/`
  - `/service-area/longview/`
- `/about/` About
- `/contact/` Contact

## SEO

- Every page has page-specific `metaTitle` and `metaDescription`.
- Every page renders `LocalBusiness` JSON-LD; non-home pages add `BreadcrumbList`; service pages add `Service`; three service pages add `FAQPage` (commercial, residential, seasonal rotations).
- Primary keyword targets by page are documented in `.github/PREVIEWS.md`? No — they're naturally embedded in H1s, intro copy, card text, and internal links. See the PR description for the keyword map.

## Project structure

- `content/` — Page front-matter (routes, meta titles/descriptions)
- `data/projects/*.yaml` — Earlier gallery items (title, subtitle, category, img/preview)
- `data/installs.yaml` — Recent commercial planter installs, grouped by season
- `layouts/` — Section templates (home, services, about, contact, gallery)
- `layouts/partials/header.html` + `footer.html` — Site-wide layout shell, overrides the minimal theme
- `static/css/tdh.css` — Custom design system (overrides theme + bootstrap)
- `static/img/portfolio/` — Earlier site photography
- `assets/img/installs/` — Recent install photos; Hugo resizes these to WebP/JPEG at 600, 1200, and 1800 widths

## Reused assets

Recent commercial install photos live in `assets/img/installs/` and are served through Hugo image processing. Earlier site photography remains in `static/img/portfolio/`. Key roles:

- `assets/img/installs/tdh-portfolio-*.jpg` — the 18 recent install photos. The gallery shows all 18. Each marketing page uses its own photo; listing pages drop card images rather than reuse a photo.
- Earlier `static/img/portfolio/` photos are assigned to one marketing page each, or appear only in the gallery’s earlier-projects section.
- `logo.png` is site chrome and appears on every page.

## Missing / recommended assets

Worth sourcing on the client's next shoot:

1. Headshot of Alison Burgett (Founder) for the About page split
2. Wide horizontal hero-oriented photographs (current library is mostly vertical hospital shots)
3. Country club entry planter photography (currently implied, not pictured)
4. Additional winter / holiday container installs beyond the current gallery set
5. "Before / after" residential examples

## Metadata / SEO

- Per-page `metaTitle`, `metaDescription`, `ogImage` via front matter
- LocalBusiness JSON-LD rendered on the home page (`layouts/partials/header.html`)
- Canonical, Open Graph, Twitter, and geo meta on every page
- `robots.txt` + Hugo-generated `sitemap.xml`
- `aliases` on `/gallery/` redirect old `/projects/` URL; also handled in `_redirects` for Netlify
