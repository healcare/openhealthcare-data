# Research Notes: Pasadena Orthopedic Surgeons

**Status:** complete
**Depth:** Quick

## Plan

- **Question:** Which current first-party Pasadena orthopedic surgeon profiles have enough identity, in-city office, and source-stated professional evidence for a bounded review handoff?
- **Scope:** Pasadena city limits only; exclude nearby cities, directory rankings, inferred access or availability, unsupported credentials, and unapproved portraits.
- **Audience:** OpenHealthcare research reviewers and the app implementation agent.
- **Deliverable:** A dated, source-linked research manifest with eligible records, excluded leads, unresolved fields, and no publication or indexing approval.

## Focus Areas

| # | Area | Status | Sources |
|---|---|---|---|
| 1 | Pasadena orthopedic practices and first-party clinician profiles | done | 8 |
| 2 | Current office addresses and municipal boundary evidence | done | 7 |
| 3 | Independent identity and professional corroboration | done | 12 |

## Coverage Checklist

- [x] Does each proposed clinician have a current, individually named first-party profile?
- [x] Does each profile identify orthopedic specialty without inference?
- [x] Does an official source show a current Pasadena office address?
- [x] Is each office address inside the City of Pasadena boundary?
- [x] Do independent authoritative records corroborate identity without overstating license verification?
- [x] Are source dates, practice contacts, unknowns, and limitations explicit?
- [x] Are excluded candidates documented without implying nonexistence or ineligibility?

## Findings Log

_[@key] markers reference sources in research/sources.json; they become numbered citations in the final handoff._

### Pasadena profiles

- Pasadena Orthopedics has named first-party profile pages for Annette Billings, Robert Klenck, and Aaron Gipsman, with explicit orthopedic specialties [@annette-pasadena-profile] [@robert-pasadena-profile] [@aaron-pasadena-profile].
- PIH Health separately lists those clinicians and a Pasadena office at 959 E Walnut St #150 [@annette-pih-profile] [@robert-pih-profile] [@aaron-pih-profile].
- Cedars-Sinai lists John M. Itamura in orthopaedics and names Congress Orthopaedics Associates at 800 S Raymond Ave, Pasadena [@john-itamura-cedars-profile].

### Location and city limits

- Pasadena Orthopedics and PIH Health list 959 E Walnut St #150, and Cedars-Sinai lists 800 S Raymond Ave, 2nd Floor [@pasadena-practice-location] [@annette-pih-profile] [@john-itamura-cedars-profile].
- Census Public_AR_Current points for those addresses intersect the City GIS boundary feature FID 2; the address coordinates are approximate [@pasadena-city-boundary-catalog] [@census-geocoder-method].
- The 2627 E Washington Blvd point for Gregory Northrop did not intersect the City boundary feature, despite the Pasadena mailing city [@gregory-northrop-cedars-profile] [@pasadena-city-boundary-catalog] [@census-geocoder-method].
- The 2025 Census boundary map provides corroborating reference context but is not used instead of the City polygon query [@census-pasadena-map].

### Identity and professional corroboration

- CMS NPPES records corroborate the names and orthopedic taxonomy, but several records contain older or different practice addresses; NPPES explicitly does not verify licensure [@annette-nppes] [@aaron-nppes] [@robert-nppes] [@john-nppes].
- Aaron Gipsman’s NPPES record lists Suite 220 while Pasadena Orthopedics and PIH Health list Suite 150; preserve the discrepancy rather than silently resolving it [@aaron-nppes] [@aaron-pih-profile] [@aaron-pasadena-profile].
- No exact California Medical Board profiles were checked. The official lookup route and its warning that specialty claims are self-reported were reviewed; individual licensure remains unverified [@california-license-lookup] [@california-specialty-faq].

## Conflicts & Open Questions

- NPPES Annette Billings and Robert Klenck location records were last updated in 2010 and 2007 and name Los Angeles and Santa Monica, respectively; they do not resolve the current Pasadena office listings.
- NPPES lists Aaron Gipsman at 959 E Walnut St, Suite 220; PIH Health and Pasadena Orthopedics list Suite 150. The exact current suite/provider assignment is unresolved.
- Cedars-Sinai lists John Itamura at 800 S Raymond Ave, while his NPPES record lists 301 N Lake Ave; both geocoded points intersect the City layer, and current schedules were not reconciled.
- Search-result snippets remain discovery evidence only; they do not establish any profile fact unless an underlying page was fetched.

### Address reconciliation follow-up — 2026-12-27

The [dated reconciliation record](pasadena-address-reconciliation-2026-12-27.md)
reviews only the captures already attached to this packet. The practice and
PIH pages supporting Gipsman at Suite 150 have no stated page-update date;
NPPES explicitly says it was last updated 2022-03-24 and lists Suite 220.
Cedars-Sinai's captured Itamura page lists 800 S Raymond Ave, 2nd Floor but
provides no page-update date; NPPES explicitly says it was last updated
2021-02-09 and lists 301 N Lake Ave, Suite 201. The saved evidence does not
resolve current suite or office-schedule relationships. No sources were
re-fetched, no calls were made, and neither discrepancy was silently corrected.

## Gaps

- The Pasadena boundary catalog does not state positional accuracy or a legally operative vintage; Census address points are interpolated.
- No exact current California license verification, phone call, phone-archive review, portrait reuse review, appointment-capacity check, insurance check, fee/referral check, language review, or physical-accessibility check was completed.
- No claim is made that this four-profile cohort is complete, ranked, accepting new patients, in-network, or available.
