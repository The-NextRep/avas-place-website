# Ava's Place Foundation — Website

Live at **https://avasplace.org** (GitHub Pages, `main` branch; also the-nextrep.github.io/avas-place-website).

A plain static site, no build step needed to publish. Open `index.html` in a browser to preview.

## Files

- `index.html` — homepage (resources, course tracks, tiers, access/pricing, Bella books, get involved)
- `courses.html` — course catalog (**generated**, see below)
- `course-*.html` — one full page per course (**generated**)
- `rep-card.html` — printable Rep Card (**generated**)
- `start.html` — Start learning free: suggested course paths by age (generated)
- `certificate.html` — printable completion certificate (generated)
- `schools.html` — school/district/college licenses, Title I, and the request form (generated; requests email the address in `CONTACT` in `tools/build_course_pages.py`)
- `athletes.html` — Aspiring Athlete Program page
- `insights.html`, `what-we-do.html`, `our-programs.html`, `why-it-matters.html` — Insights (owner, Dec 20 2026: "begin insights page" about what we do, the programs and why it matters). Hand-written pages styled by `insights.css`; to add an article, copy one, change its text, title and description, and add a card on `insights.html` and a line in `sitemap.xml`. The wording is the site's, built from what the site already says; change it if the owner sends her own.
- Influential Women recognition (Carrie, Dec 23 2026: she sent her Influential Women "Verified" badge and asked for it on the site): the founder note on the homepage ends with the badge (`images/influential-women-verified.png`) beside "Recognized by Influential Women", linked to her profile at influentialwomen.com/connect/carrie-arredondo (`.fn-recognition` in `styles.css`).
- `sitemap.xml`, `robots.txt` — for search engines; add new public pages to the sitemap
- `apply.html` — parent/guardian registration for the Aspiring Athlete Program (opens a pre-filled email to the contact address)
- `images/sports/` — original sports illustrations (redraw with `python3 tools/make_sports_art.py`)
- `styles.css` — all styling; brand colors and fonts are set at the top under `:root` (logo navy `#0B3A5C`, logo gold `#E0A93B`)
- `site.js` — mobile menu
- `images/` — logo (transparent `.webp`), Bella book covers, favicon, social share image
- `tools/` — small scripts that generate parts of the site

## Updating the courses

The catalog summaries live in `tools/build_courses.py`; the full course pages (sessions, tools, age adaptations, self-checks) come from `tools/courses.json`. Edit either, then run:

```
python3 tools/build_courses.py
```

Search listings: where a course's own title or opening line is much shorter or longer than a search result shows, `SEARCH_TITLE` and `SEARCH_DESC` in `tools/build_course_pages.py` hold the hidden title and description for that page (they restate what the page says and do not appear on it).

## Still to fill in

Search for `[` in `index.html` and `tools/courses.template.html`:

- Contact email, city, nonprofit status / EIN
- Adaptive programs & partners and advocacy & benefits guides for the Disability community card (the placeholders were removed until there is content)
- Founder story behind the name
- Local support directory, adaptive programs & partners, advocacy & benefits guides
- Newsletter: "Subscribe" opens a pre-filled email to the foundation for now; swap for an email provider's signup form when there is one
