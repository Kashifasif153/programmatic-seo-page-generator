# Programmatic SEO Page Generator

Generate a complete, structured plan for programmatic SEO pages — service × industry × material × location — with URLs, titles, meta descriptions, H1s, and keyword mapping, ready to hand to a developer or content writer.

By **Kashif Asif** — SEO & Digital Growth Specialist, 6+ years. Programmatic SEO for B2B CNC machining and precision manufacturing websites (including Zintilon.com and Yicenprecision.com), plus USA transportation and home-services websites.

## What is in this toolkit

| File | What it does |
| --- | --- |
| `generator/programmatic-seo-generator.html` | Interactive generator — paste your services, locations, industries and materials, and it builds every page: URL slug, title, meta description, H1, and primary keyword. Export as CSV. No data leaves your computer. |
| `templates/page-template.md` | The structure every generated page should follow, so pages are useful and not thin duplicates. |
| `templates/keyword-mapping-template.csv` | A spreadsheet-ready template for mapping one primary keyword (and secondary keywords) to each generated page. |
| `examples/cnc-machining-example.csv` | A worked example: CNC machining services × materials × US locations, with titles, metas, and H1s. |
| `docs/programmatic-seo-guide.md` | When programmatic SEO works, when it does not, and the quality checks that keep generated pages out of trouble. |

## How to use it

1. **Decide your combinations.** Pick 2–3 dimensions only — for example Service × Location, or Service × Material. Four dimensions at once usually creates far more pages than you can keep useful.
2. **Open the generator** (`generator/programmatic-seo-generator.html`) in any browser. Paste one item per line in each box, add your domain and brand, and click Generate.
3. **Review the output.** Check the page count, the title and meta lengths, and the duplicate warnings. If two pages would target the same keyword, merge them — do not publish both.
4. **Export the CSV** and fill in the keyword mapping using `templates/keyword-mapping-template.csv`.
5. **Build each page from `templates/page-template.md`** — every page needs its own specific details (real services, real locations, real examples). A page that only swaps one word in the title is thin content, not programmatic SEO.
6. **Launch in batches, then measure.** Publish a first batch, check indexation and traffic in Google Search Console, fix what is not indexing, and only then publish the next batch.

## Rules this generator follows

- One primary keyword per page — no two pages competing for the same term.
- Titles under 60 characters, meta descriptions under 160 characters, checked in the generator.
- Clean, readable URL slugs: lowercase, hyphens, no parameters.
- Every generated page must have unique, specific content — the generator gives you the structure, not the content itself.
- No invented rankings, traffic, or results — the example file shows page structures only.

## Who this is for

- SEO specialists planning service / industry / material / location page systems
- B2B and e-commerce teams with a real catalogue of services and locations
- WordPress / WooCommerce / Shopify site owners who want a structured way to scale landing pages

## Related project

- [Technical SEO Audit Toolkit](https://github.com/Kashifasif153/technical-seo-audit-toolkit) — audit the site first, before scaling pages on it.

## Contact

- GitHub: [Kashifasif153](https://github.com/Kashifasif153)
- LinkedIn: [linkedin.com/in/kashifasif153](https://linkedin.com/in/kashifasif153)
- Email: kashifasif153@gmail.com
