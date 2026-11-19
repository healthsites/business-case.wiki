# Research Framing

## The practice we study

Group Project IV requires a **social practice** at the centre of the systems diagram. "Health facility data" is an object, not a practice.

The practice is: **how health facility data gets produced, reconciled, and kept current (or fails to) inside a ministry health information system, and who does that work.**

This gives the team:

- **Something to observe:** data officers, campaign field staff, and facility managers doing (or not doing) reconciliation.
- **A clear system boundary:** Ministry of Health data units, national statistics offices, donor-funded surveys, OpenStreetMap / healthsites.io contributors, and the facilities themselves.
- **A link to the brief:** reconciliation is manual, duplicated, and under-resourced. That is itself evidence of the cost we are measuring.

## The method: discrepancy-based costing

The brief offers four possible angles. We take **cost of inaccuracy**, measured through discrepancy, and compare it with the **cost of getting it right once**, using published survey and verification costs.

1. **Import** an official facility list for the anchor country (ministry portal, open dataset, or published file).
2. **Link** it to the healthsites.io / OSM dataset for the same country: fuzzy name matching, coordinate distance, facility-type classification.
3. **Measure** the discrepancy field by field on the signature domain ([[Facility Attributes]]): match rate, missing coordinates, conflicting types, duplicates, operational status.
4. **Cost** it: apply published figures for facility surveys, verification visits, and reconciliation exercises (sources identified in WG3).
5. **Attribute** it: which user stories each discrepancy breaks ([[Facility Attributes]]), who absorbs the cost (ministry staff time, duplicate donor surveys, delayed response) and why they haven't solved it (fragmented mandates, no shared unique identifier, siloed funding).

Steps 1 to 4 live in **one Jupyter Notebook**, from raw import to cost estimate, so the reasoning can be audited end to end. The same notebook satisfies the brief and the course's code-and-data requirement.

## Why this fits the course

- The import requirement is met by the official list and the healthsites.io API.
- Record linkage and classification are data science techniques the course grades.
- Ethnography explains *why* the discrepancy exists; the notebook shows *how large* it is.
