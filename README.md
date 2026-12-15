# BMW 1 Series Engines

A single-page SEO guide targeting the keyword **"BMW 1 Series Engines"**.

Live URL: https://bmw1seriesengines.github.io/-/

## Files

| File | Purpose |
|------|---------|
| `index.html` | Main page: 2,000+ words, light bento-style design, Article and FAQ schema |
| `robots.txt` | Allows all search engines and points to the sitemap |
| `sitemap.xml` | Lists the page URL for Google Search Console |
| `README.md` | This file |

## Page structure

1. Top bar and header with the "BMW 1 Series Engines" logo (no button)
2. Bento hero: H1, byline with last updated date, F40 photo and three stat tiles
3. Introduction
4. "Pick your generation" cards (E8x, F20, F40, F70)
5. Engine family tree by cylinder count (3, 4, 6)
6. Generation deep dives with petrol and diesel engine lists and photos
7. Rear-drive vs front-drive explainer
8. Reliability scorecard (traffic-light table)
9. Interactive "Which engine suits you?" picker
10. When an engine needs replacing (contains the link)
11. Maintenance tips
12. Q&A cards (with FAQPage schema)
13. Quick reference summary and footer

## Link

- One contextual link in the "When a 1 Series Engine Needs Replacing" section: anchor text **BMW 1 Series Engines** → https://bmwengines.uk/1-series
- No buttons, and no "we" or "our" in the content.

## SEO setup

- **Title:** BMW 1 Series Engines: Petrol & Diesel Guide (2004–Today)
- **Meta description:** under 160 characters
- **Canonical:** `https://bmw1seriesengines.github.io/-/` (self-referencing)
- **Robots meta:** `index, follow`
- **Structured data:** Article + FAQPage (JSON-LD)

## GitHub Pages notes

- Put `index.html`, `robots.txt`, `sitemap.xml` and `README.md` in the root of the `-` repository.
- Search engines only read `robots.txt` from the root of the domain (`https://bmw1seriesengines.github.io/robots.txt`). The copy inside `/-/` is harmless but is not read. If you also have a `bmw1seriesengines.github.io` repository, put a copy of `robots.txt` there. GitHub Pages allows crawling by default, so the page is still indexable without it.
- In Google Search Console, add a URL-prefix property for `https://bmw1seriesengines.github.io/-/` and submit `https://bmw1seriesengines.github.io/-/sitemap.xml`.

## Images

Five real BMW photos load from Wikimedia Commons, with credits in the captions:

- 2019 BMW 118i SE (F40), hero
- BMW E87 front
- BMW 118d M Sport (F20)
- BMW N54B30 engine
- BMW E87 with N47D20 engine (author Gamgee)

If a 1280px version fails to load, the page automatically tries a smaller 640px version. Check each licence on Commons before publishing. For better SEO, download the images into an `images` folder with keyword file names and update the `src` links.

## If the URL changes

Update the URL in `index.html` (canonical, `og:url`, schema), `robots.txt` and `sitemap.xml`.
