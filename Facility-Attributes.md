# Facility attributes

This page defines the facility data the business case is about. It has two tiers:

1. **The signature domain:** the data that identifies and locates a facility. This is what the notebook compares between the official list and OpenStreetMap (OSM).
2. **Emergency service attributes:** the data that priority emergency health user stories need, beyond the signature domain.

The user stories come from the [emergency health data wiki](https://github.com/healthsites/emergency-health-data/wiki). They are requirements: they show what each attribute is for. They are not evidence of cost on their own.

## Tier 1: the signature domain

WHO defines the signature domain as the data elements that uniquely identify and locate a facility. They should change little over time, and they are the minimum content of a master facility list (WHO, 2018).

| WHO element | What it is | OSM equivalent | In the minimum open record | Compared in the notebook |
|---|---|---|---|---|
| Facility unique identifier | A code that never changes and carries no meaning | A national ID tag such as `ref:<scheme>`, agreed per country | **Required** | Yes, where both lists hold one |
| Facility name | Official name, one language in the main field | `name` (other names in `name:<lang>`, `alt_name`) | **Required** | Yes (fuzzy match) |
| Facility type | Classification set by the national authority | `amenity` + `healthcare`, with a crosswalk from national types | **Required** | Yes |
| Geographic coordinates | Latitude and longitude in decimal degrees | The OSM object's geometry | **Required** | Yes (distance) |
| Ownership or managing authority | Who owns or runs the facility | `operator`, `operator:type` | Recommended | If available |
| Operational status | Operational, pending, closed, does not exist, duplicate | `operational_status` (OSM values differ; a crosswalk is needed) | Optional | Yes, where both lists hold it |
| Administrative areas | District, province or health zone | Derived from OSM boundaries | Not needed (derived) | Derived |
| Postal address | Street, city, postal code | `addr:*` | Optional | No |
| Contact information | Phone and email | `phone`, `email` | Optional | No |
| Record date | When the record was collected or validated | `check_date`, or the OSM edit date | Optional | Yes, as a freshness measure |

**Source** (`source`) is not in WHO's list but should travel with every record. It records who supplied the data, so users can judge how far to trust it.

### The minimum open record

The four required fields (identifier, name, type, coordinates), plus operator and source, are the record the business case tests for open publication (see [[Data Licensing]]). They are non-sensitive for most facilities and cheap to keep current, because they rarely change.

## Tier 2: emergency service attributes

WHO places services, infrastructure and staffing in the **service domain**. This data changes more often and costs more to maintain, so countries should include only what they can keep current (WHO, 2018).

### Priority user stories

| ID | Persona | User story |
|---|---|---|
| E1 | Pregnant mother | I want to know where the nearest **emergency care facility** is, so that I can plan for complications during childbirth |
| E2 | Pregnant mother | I want to know where the nearest **birthing centre** is, so that I can plan for the birth |
| E3 | Pregnant mother | I want to know **how long it takes** to reach the nearest emergency obstetric care facility, so that my child and I can get emergency care when needed |
| E4 | Pregnant mother | I want to know if a facility has a staffed **operating theatre**, should I need a caesarean section |
| E5 | Mother of a newborn | I want to know if a facility has a **neonatal unit** or staff skilled in emergency obstetric and newborn care |
| E6 | Pregnant mother | I want to visit a facility with an **ultrasound** to prepare for birth |
| E7 | Citizen at a road accident | I want to know where the nearest **emergency facility** is, so that I take the injured person to the right place |
| E8 | Ministry of Health data administrator | I want to know **how long it takes** citizens to reach health facilities, so that I can improve access to care |
| E9 | Ministry of Health data administrator | I want to know the **geographic coordinates** of health facilities, so that I can perform a spatial analysis |
| E10 | Vaccination programme planner | I want to know where the **operational** clinics are, so that I can plan a vaccination campaign |
| E11 | Epidemiologist | I want to know where the **diagnostic services** are, so that samples can be analysed |
| E12 | Epidemiologist | I want to know which facilities have **ICU beds and ventilators**, so that I can support severely ill patients |
| E13 | Epidemiologist | I want to know the **number of beds, doctors and nurses**, so that I can assess capacity to manage an outbreak |
| E14 | Epidemiologist | I want to know the **electricity supply** and backup power at a facility, so that I can plan for diagnostics, ventilators and cold storage |

### Attributes and tags

Tags follow the Global Healthsites Mapping Project data model on the OSM wiki. **Draft** means the source wiki lists the attribute as a draft or has no agreed tag yet. Check each tag's status on the OSM wiki before using it in analysis.

| Attribute | OSM tag | Status | User stories |
|---|---|---|---|
| Emergency department | `emergency=yes`, `healthcare:speciality=emergency` | Data model | E1, E3, E7 |
| Birthing centre | `healthcare=birthing_center` | Data model | E2 |
| Obstetric care | `healthcare:speciality=obstetrics:caesarean_section` (also `obstetrics:antenatal`, `obstetrics:postnatal`) | Data model | E3, E4 |
| Surgery | `healthcare:speciality=surgery` | Data model | E4 |
| Neonatal unit | No agreed value | Draft | E5 |
| Imaging equipment | `healthcare:equipment=ultrasound`, `x_ray`, `mri` | Data model | E6 |
| Vaccination | `healthcare:speciality=vaccination` | Data model | E10 |
| Laboratory and diagnostics | `healthcare=laboratory`, `healthcare:speciality=clinical_pathology`, `diagnostic_radiology` | Data model (test-level detail is draft) | E11 |
| Intensive care | `healthcare:speciality=intensive` | Data model | E12 |
| Ventilators | `healthcare:speciality=ventilators` | Draft | E12 |
| Beds | `beds=<number>` | Data model | E12, E13 |
| Doctors and nurses | `staff_count:doctors`, `staff_count:nurses` | Data model | E13 |
| Electricity | `electricity=grid`, `generator`, `solar`, `other`, `none` | Draft | E14 |

### What each story needs

| Story | Signature domain alone | Also needs service data | Also needs other data |
|---|---|---|---|
| E9 | Fully | | |
| E8 | Fully | | Road network (OSM) |
| E10 | Location and status | Vaccination | |
| E1, E7 | Location | Emergency department | |
| E2 | Location and type, if national types include birthing centres | | |
| E3 | Location | Emergency department, obstetric care | Road network (OSM) |
| E4, E5, E6 | Location | Surgery, neonatal unit, imaging | |
| E11 to E14 | Location and identifier | Diagnostics, ICU, beds, staff, electricity | |

Every story depends on the signature domain. Errors there break all of them. Missing service data breaks only the "what can this facility do" part.

## How to use this in the business case

**In the notebook:** measure the discrepancy field by field on the signature domain. Include service attributes only if both lists hold them.

**In the cost model and benefits:** link each type of discrepancy to the stories it breaks.

| Discrepancy | Stories affected | Example consequence |
|---|---|---|
| Missing facility | All, for that facility | Coverage under-counted; patients referred further than necessary |
| Duplicate facility | E8, E9, E10 | Coverage over-counted; teams plan for facilities that don't exist |
| Wrong location | E1, E3, E7, E8 | Wrong "nearest facility"; wrong travel times |
| Wrong type | E1, E2, E4, E7 | Referral to a facility that can't provide the care |
| Wrong operational status | E1, E7, E10 | Teams and patients sent to closed facilities |
| No shared identifier | E11 to E13 | Beds, staff and lab data can't be linked to the right facility |

**In the recommendation:** the signature domain is the strongest candidate for open publication. Service attributes cost more to keep current, so recommend them only where a country can maintain them.

Keep outbreak counterfactuals out of the quantitative sections ([[Guardrails]]).

## References

Global Healthsites Mapping Project (n.d.).
Global Healthsites Mapping Project: data model. OpenStreetMap Wiki. https://wiki.openstreetmap.org/wiki/Global_Healthsites_Mapping_Project

healthsites.io (n.d.).
Emergency health data wiki: user stories and emergency health attributes. GitHub. https://github.com/healthsites/emergency-health-data/wiki

World Health Organization (2018).
Master facility list resource package: guidance for countries wanting to strengthen their master facility list. Geneva: WHO. https://www.who.int/publications/i/item/-9789241513302
