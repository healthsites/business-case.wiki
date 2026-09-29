# Data Sources

WG3 requires at least three sources, at least one of which must be scraped.

| # | Source | Access | Role |
|---|---|---|---|
| 1 | Official facility list for the anchor country (e.g. Zambia MoH CSV on GitHub, Senegal consolidated list) | Direct import | Reference list to compare against |
| 2 | [healthsites.io API](https://healthsites.io/api/docs/) | API | Facility name, coordinates, type, unique ID, contact for the same country |
| 3 | WHO harmonized health facility assessment documentation | Documents | Cost-of-survey and cost-of-verification benchmarks |
| 4 | OpenStreetMap changeset history *(optional)* | API / dumps | When records were last updated or verified; supports "why hasn't this been solved?" |
| 5 | Non-downloadable government facility register (e.g. DRC via IHP-ProSANI) | **Scrape** | Satisfies the scraping requirement |

## The scraping requirement

Sources 1 and 2 are direct imports, not scrapes. A scraped source is needed elsewhere. The clearest candidate is the DRC facility list via IHP-ProSANI, which exists but has no clean download. A similar non-downloadable register in the anchor country also works.

**Flag this choice explicitly in the WG3 write-up.**

## Annotation template

Each source in the WG3 write-up needs:

- **Usefulness:** what it contributes to the research question
- **Ethics:** terms of use, `robots.txt` (for scraped sources), sensitive content
- **Relevance:** which step of the method it supports

## Ethics

Government facility lists are public-interest, publicly available data. Still:

- Check each source's terms of use before building the pipeline.
- Check `robots.txt` before scraping.
- Never import, scrape, or publish patient-identifying or facility-security-sensitive information.
