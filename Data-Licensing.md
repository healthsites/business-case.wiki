# Data licensing

A brief for the CSSci team. It covers the licences that apply to baseline health facility data, and one way for a Ministry of Health to publish openly: CC BY 4.0 with an OpenStreetMap waiver.

This page is about the **facility data**. For how to reuse and credit the team's own report, notebook and slides, see [[Licensing]].

This is general guidance, not legal advice. National data policy and the terms on each dataset decide what is allowed in practice.

## Why licensing matters to the business case

Licensing affects the business case in three places:

1. **Your analysis.** You can only link an official facility list to OpenStreetMap (OSM) data, and publish the result, if both licences allow it.
2. **Your recommendation.** If the business case recommends open publication, it also has to recommend a licence. "Open" with no licence is not open.
3. **Your stakeholder analysis.** Licence choice is where a ministry's concerns about control, credit and sovereignty show up. It is part of why the problem hasn't been solved.

## Is open publication the right assumption?

Treat it as a hypothesis to test, not a starting point. A useful framing for the report:

> Open publication of the minimum facility record is the lowest-cost route to accurate baseline health facility data.

**Arguments for:**

- **Cheap to share, costly to collect.** Another user of a facility's name, type, location and identifier costs nothing. Every separate survey costs real money. Closed lists push donors, programmes and responders to collect their own.
- **Accuracy depends on use.** The more people use a list, the more errors are noticed and the more likely it is to be funded and kept current (WHO, 2018).
- **Shared identifiers only work if they are shared.** Linking health information, supply chain and research data needs a facility code everyone can see.
- **It follows WHO guidance.** WHO recommends open public access, without credentials, for non-sensitive master facility list data (WHO, 2018).

**Limits to test:**

- **Open does not mean maintained.** Publishing removes the cost of duplication, but nobody is obliged to pay for upkeep. Others can use the data for free without contributing.
- **Open is not strictly necessary.** A ministry could keep an accurate list behind a login. The "ministry-only reconciliation" option in the [Business Case Structure](https://github.com/healthsites/business-case/wiki/Business-Case-Structure) tests this.
- **Not all data should be open.** The case is strongest for the signature domain (see [[Facility Attributes]]). Service data and sensitive sites, such as military facilities or services for highly vulnerable groups, need separate treatment.

## What counts as open data

Under the Open Definition, data is open if anyone can freely use, reuse and redistribute it. A licence may require attribution and share-alike, and nothing more (Open Knowledge Foundation, 2015).

These terms are **not open**:

- "All rights reserved"
- Non-commercial only (for example CC BY-NC)
- Free on registration or request only
- No licence stated

## The licences

| Licence | What it requires | Strengths | Limits | Can go into OSM? |
|---|---|---|---|---|
| **CC0 1.0 / PDDL 1.0** | Nothing (public domain) | Easiest to combine with any other data | No attribution, which ministries may not accept. Nothing stops someone taking the data and closing it off | Yes |
| **CC BY 4.0** | Attribution | Widely understood and government-friendly. Easy to reuse | Extra permission needed for OSM (see the method below) | Only with a signed waiver |
| **ODC-By 1.0** | Attribution | Written for databases rather than creative works | Less familiar to governments | Check with the OSM Foundation before use |
| **ODbL 1.0** | Attribution, plus share-alike for databases built from it | Keeps the shared layer open for good. Maps, reports and dashboards made from it are exempt from share-alike | Share-alike puts off some government and commercial users and complicates mixing with other data | Yes. OSM itself is ODbL |
| **CC BY-SA 4.0** | Attribution and share-alike | Familiar | Its share-alike terms conflict with the ODbL | Not without extra permission |
| **National open government licences** (for example France's Licence Ouverte 2.0) | Usually attribution | Fit national policy | Each must be checked against the others | Case by case |

### ODbL terms you need for this project

- **Database:** the data itself, such as a facility list.
- **Derivative database:** a database changed or added to, such as an official list matched to OSM records. If you share it publicly, it must be shared under the ODbL.
- **Produced work:** a map, chart, table or report made from the data. It can be published on any terms, with attribution.
- **Collective database:** independent datasets kept side by side, not merged. Under the OSM Foundation's community guidelines, the non-OSM part does not have to be shared under the ODbL (OpenStreetMap Foundation, n.d.-a).

For the notebook, this means your cost estimate and charts are produced works. A published table of matched facility records is a derivative database.

## Method: CC BY 4.0 with an OSM waiver

This is one route for a ministry that wants to publish openly but finds the ODbL a hard first step. It is sometimes called an "ODbL waiver". Strictly, it is a waiver of two CC BY 4.0 terms so the data can be used in OSM under the ODbL.

### Why a waiver is needed

The OSM Foundation does not accept CC BY 4.0 data on its own, for two reasons (OpenStreetMap Foundation, 2017):

1. **Technological measures.** CC BY 4.0 section 2(a)(5)(B) bars anyone from applying technical restrictions to the data downstream. The ODbL allows restricted distribution as long as an unrestricted copy is also available. The two conflict.
2. **Attribution.** CC BY expects credit close to each use. OSM credits sources centrally, through its copyright page and the contributors list on the OSM wiki. The publisher has to agree to that.

### Steps

1. **The ministry publishes its list under CC BY 4.0** on its own portal or data repository. This is the authoritative copy, and it stays CC BY 4.0.
2. **The ministry signs the OSM Foundation's CC BY 4.0 waiver.** It waives section 2(a)(5)(B) for OSM and accepts attribution through OSM's website. The template is on the OSM Foundation wiki (OpenStreetMap Foundation, n.d.-b). The person signing must have authority to license the data.
3. **The waiver is recorded.** A copy is kept with the import documentation, and the source is listed on the OSM wiki contributors page.
4. **The import follows the OSM Import Guidelines**, including a documented import plan and the mandatory 14-day community review before any upload (OpenStreetMap Wiki, n.d.). Sensitive facilities are removed first.
5. **Two copies, two licences.** The ministry's copy stays CC BY 4.0. The copy in OSM is under the ODbL, with improvements shared back under the same terms.

### What the waiver does and does not do

| It does | It does not |
|---|---|
| Let the data go into OSM | Change the licence of the ministry's own copy |
| Keep the ministry credited, through OSM's attribution page | Transfer ownership of the data |
| Let anyone reuse the ministry's copy under familiar CC BY terms | Cover uses outside OSM |
| | Make it acceptable to publish sensitive facilities |

### How it compares with the alternatives

| Route | Ministry's obligations | Ministry credited | Reaches OSM | Protected from being closed off |
|---|---|---|---|---|
| CC BY 4.0 plus OSM waiver | Low | Yes | Yes, after the waiver | The OSM copy is protected. The ministry's copy is not |
| Publish directly under the ODbL | Higher (share-alike applies to its own derived databases) | Yes | Yes | Yes |
| CC0 or PDDL | None | No | Yes | No |
| Restrictive terms (registration, non-commercial, all rights reserved) | Varies | Yes | No | Not applicable |

The business case does not have to pick one route. It should show the trade-offs, so a ministry can choose.

## What this means for your work

| When | What to do |
|---|---|
| **WG3** (data source assessment) | Record each source's licence and whether it allows linking and publication. Add it to the annotation template on [[Data Sources]] |
| **Before WG4** (data acquisition) | Check the official list's licence against the ODbL before you build the linked dataset. For example, the terms of use for the Senegal consolidated facility list stated "all rights reserved" when checked in September 2026 |
| **WG4 to WG8** (notebook) | If the linked dataset can't be published, publish the code and aggregate results only. Never commit restricted raw data to the repo |
| **Final report** | In the options analysis, compare licence routes on reuse, attribution, OSM compatibility, protection from being closed off and ministry acceptability. In governance, say who holds the rights and who would sign |

State your licensing assumptions in the report and flag where national policy could override them.

## References

Creative Commons (n.d.).
Attribution 4.0 International (CC BY 4.0) legal code. https://creativecommons.org/licenses/by/4.0/legalcode

Open Data Commons (n.d.).
Open Database License (ODbL) v1.0. https://opendatacommons.org/licenses/odbl/1-0/

Open Knowledge Foundation (2015).
Open Definition 2.1. https://opendefinition.org/od/2.1/en/

OpenStreetMap Foundation (2017).
Use of CC BY data. OpenStreetMap blog, 17 March 2017. https://blog.openstreetmap.org/2017/03/17/use-of-cc-by-data/

OpenStreetMap Foundation (n.d.-a).
Community guidelines on the ODbL. https://osmfoundation.org/wiki/Licence/Community_Guidelines

OpenStreetMap Foundation (n.d.-b).
Waiver and permission templates. https://osmfoundation.org/wiki/Licence/Waiver_and_Permission_Templates

OpenStreetMap Wiki (n.d.).
Import guidelines. https://wiki.openstreetmap.org/wiki/Import/Guidelines

World Health Organization (2018).
Master facility list resource package: guidance for countries wanting to strengthen their master facility list. Geneva: WHO. https://www.who.int/publications/i/item/-9789241513302
