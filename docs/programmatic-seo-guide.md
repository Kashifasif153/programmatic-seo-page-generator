# Programmatic SEO Guide

Programmatic SEO means creating many landing pages from a structured template and a real data set — services × industries × materials × locations — instead of writing each page by hand. It works well for B2B manufacturing, home services, transportation, and e-commerce, where the same service genuinely exists in many places or for many industries.

## When it works

- **You have real data.** A real list of services, a real list of locations you serve, real materials or industries. The data is the product — without it, there is nothing to generate.
- **Each combination has real search demand.** People actually search for "[service] in [location]" or "[service] for [industry]". Check this in keyword research first; do not generate pages for combinations nobody searches for.
- **Each page can be genuinely different.** Different materials, different tolerances, different use cases, different local details. If every page would say the same thing, you do not have a programmatic opportunity — you have one page.
- **The site is technically sound first.** Run a technical audit (see the [Technical SEO Audit Toolkit](https://github.com/Kashifasif153/technical-seo-audit-toolkit)) before scaling pages. Hundreds of new pages on a site with crawl or indexation problems just creates hundreds of problems.

## When it does not work

- Generating pages for locations you do not serve, or industries you do not work in.
- Publishing thousands of pages at once with no plan to check indexation.
- Swapping one word in the title and calling it a new page. That is thin, duplicate content, and Google treats it that way.
- Using programmatic pages to target keywords your main pages already target. One keyword, one page.

## How many pages?

Start small. A first batch of 20–50 pages is enough to learn what indexes and what ranks. Check Google Search Console after 2–4 weeks:

- How many of the batch are indexed?
- Which ones get impressions?
- Which ones get clicks?

Fix the batch that is not indexing before publishing the next one. A site with 50 useful indexed pages beats a site with 5,000 unindexed ones.

## Quality checks before publishing a batch

- [ ] Every page has a unique introduction with a specific, true detail.
- [ ] No two pages target the same primary keyword.
- [ ] Titles are 50–60 characters, metas 120–160 characters.
- [ ] Every page has internal links in and out — no orphan pages.
- [ ] Schema is valid and matches the visible content.
- [ ] Pages are in the XML sitemap, and the sitemap is submitted in Google Search Console.
- [ ] A sample of pages was read by a human, not just generated and published.

## Common patterns

| Pattern | Example | Good for |
| --- | --- | --- |
| Service × Location | CNC milling in Texas | Local / service-area businesses |
| Service × Industry | CNC milling for aerospace | B2B manufacturing |
| Service × Material | CNC milling in aluminum | Manufacturing, materials |
| Service × Location × Industry | CNC milling for aerospace in Texas | B2B with a real location footprint |
| Product × Category | (e-commerce) | Shopify / WooCommerce stores |

Use two dimensions to start. Add a third only when the two-dimension pages are indexing and performing.

## Internal linking

Programmatic pages need links, or they will not be found or valued:

- Every generated page links to its main service page.
- The main service page links to its generated pages (or to hub pages that do).
- Related generated pages link to each other where it helps the reader.
- Breadcrumbs reflect the URL structure.

## Measurement

- **Indexation:** GSC Pages report — how many generated pages are indexed, and why the rest are not.
- **Visibility:** GSC Performance — impressions and clicks per page, grouped by pattern.
- **Conversions:** quote requests, contact form fills, calls — per page group, not just site-wide.
- **Quality:** bounce / engagement on generated pages vs. main service pages. If generated pages engage far worse, the content is too thin.

Review monthly for the first three months, then quarterly.
