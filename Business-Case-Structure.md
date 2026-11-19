# Business Case Structure

A business case sets out why an investment is worth making, so that a decision-maker can approve, fund, or reject it. This page describes the standard structure the team's final report follows, and what each section must contain for **the business case for accurate baseline health facility data**.

The primary audience is a **Ministry of Health, national statistics office, or donor**. Write every section for that reader.

## The structure at a glance

| # | Section | Question it answers | Main input |
| - | ------- | ------------------- | ---------- |
| 1 | Executive summary | What are we asking for, and why? | All sections (write last) |
| 2 | Problem statement | What does inaccurate facility data cost today? | [Research Framing](https://github.com/healthsites/business-case/wiki/Research-Framing) |
| 3 | Strategic fit | Why does this matter to the decision-maker? | Stakeholder analysis |
| 4 | Options analysis | What are the alternatives, including doing nothing? | Notebook, literature |
| 5 | Recommended option | What exactly is proposed? | Options analysis |
| 6 | Financial case | What does it cost, and what does it save? | Notebook cost estimate |
| 7 | Benefits | What improves, and how will we measure it? | Notebook, user stories |
| 8 | Risks and mitigations | What could go wrong? | [Risks](https://github.com/healthsites/business-case/wiki/Risks) |
| 9 | Implementation | How would it be delivered, and when? | Campaign method |
| 10 | Governance | Who owns, decides, and is accountable? | [Guardrails](https://github.com/healthsites/business-case/wiki/Guardrails) |
| 11 | Conclusion and ask | What decision do we need? | All sections |
| 12 | Appendices | Where is the supporting detail? | Data sources, stakeholder analysis |

## Section guidance

### 1. Executive summary

One page at most. State the problem, the recommended option, its cost, its expected return, and the decision requested. Write it last.

### 2. Problem statement

Describe what goes wrong when facility lists are incomplete, duplicated, mislocated, or misclassified, and who is affected. Use the discrepancy measured in the notebook (match rate, missing coordinates, conflicting types, duplicates) for the anchor country.

Illustrative stories from past outbreak responses can frame the problem here. They stay out of the quantitative sections (Guardrail 4).

### 3. Strategic fit

Show how accurate baseline facility data supports goals the decision-maker already holds, for example:

- national health information system and digital health strategies
- universal health coverage monitoring (SDG 3.8.1)
- emergency preparedness and outbreak response
- reducing duplicate donor-funded facility surveys

### 4. Options analysis

Compare three or four options on cost, benefit, risk, and feasibility. For open options, also compare licence routes; see [Data Licensing](https://github.com/healthsites/business-case/wiki/Data-Licensing). Always include "do nothing" as the baseline. Suggested options:

1. **Do nothing.** Fragmented lists persist; reconciliation stays manual and repeated.
2. **Ministry-only reconciliation.** The ministry resurveys and reconciles its own list.
3. **Open, community-validated campaign.** Field validation on an open dataset, with the Ministry of Health as validator of record.
4. **Continuous validation through a shared open registry.** Ongoing updates through a shared, open facility registry, with a funded maintenance cadence.

### 5. Recommended option

State which option is recommended and why. Define the scope: what is in, what is out, and who benefits. Say which data the recommendation covers: the signature domain, and which emergency service attributes, if any ([Facility Attributes](https://github.com/healthsites/business-case/wiki/Facility-Attributes)).

### 6. Financial case

This is the core output of the Jupyter Notebook.

- **Cost of the problem:** the discrepancy converted into a cost using published survey, verification, and reconciliation figures.
- **Cost of each option:** one-off and recurring costs.
- **Comparison:** net saving or cost avoided over three to five years, and break-even where relevant.
- **Assumptions:** list every parameter and its source so the estimate can be audited and rerun with other country data.

### 7. Benefits

Separate quantitative benefits (staff time saved, surveys avoided, coverage gaps closed) from qualitative ones (trust, interoperability, response readiness). For each, name the indicator and how it would be measured.

### 8. Risks and mitigations

List the main risks with likelihood, impact, and response. Include data access and ministry buy-in, data quality, sustainability of funding, and political or institutional change.

### 9. Implementation

Outline phases, milestones, resources, and dependencies. Any step that publishes data to OpenStreetMap must include the mandatory 14-day OSM Import Review as a scheduling dependency.

### 10. Governance

Set out who owns the data, who decides, how progress is reported, and which licence the data is published under. Two points are fixed:

- The **Ministry of Health is the validator of record.** healthsites.io is a steward and publisher, not a replacement for ministry authority.
- The **data stays open** under the Open Database License (ODbL). The durable value is the validation and provenance layer.

### 11. Conclusion and ask

End with a specific, answerable request, for example approval of a validation campaign for a defined region, a data-sharing agreement, or a funding commitment for a set period.

### 12. Appendices

Stakeholder analysis, data sources and ethics, notebook outputs, and any detailed cost tables.

## Writing rules

- Follow the [Guardrails](https://github.com/healthsites/business-case/wiki/Guardrails) in every section.
- Use sentence case and plain language. Avoid em dashes.
- Cite in author-date format in the text, for example (Macharia et al., 2025), with full references at the end.

## Key references

Herringer, M., Ndiaye, L., & South, A. (2023). Senegal field validation methodology. State of the Map Europe. https://doi.org/10.5281/zenodo.10443334

Macharia, P. M., et al. (2025). Geolocated health facility datasets in sub-Saharan Africa. BMC Medicine. https://doi.org/10.1186/s12916-025-04023-z

Mbulayi, et al. (2026). 2026 Bundibugyo virus outbreak response in the Democratic Republic of the Congo. The Lancet Infectious Diseases. https://doi.org/10.1016/S1473-3099(26)00330-0

South, A., et al. (2021). Open access health facility data in Africa. Wellcome Open Research. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7780339/

---

Documentation: CC BY 4.0 · Code: BSD-3-Clause · Health facility data: ODbL 1.0 (© OpenStreetMap contributors). See [Licensing](https://github.com/healthsites/business-case/wiki/Licensing).
