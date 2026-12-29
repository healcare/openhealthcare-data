# Pasadena Orthopedics Profiles and Portraits

**Status:** source review and application/browser validation complete; human editorial review and portrait reuse approval remain open
**Depth:** Quick

## Plan

- **Question:** Which dated official profile facts and exact named-page portraits can be safely added to the four existing Pasadena profiles?
- **Scope:** Annette Billings, Aaron Michael Gipsman, Robert E. Klenck, and John M. Itamura; no license, office-conflict, or human-review resolution.
- **Audience:** OpenHealthcare data reviewers and readers.
- **Deliverable:** Source evidence, four concise source-grounded narratives, individually inspected source-image references, and a reviewable app/data diff.

## Focus Areas

| # | Area | Status | Sources |
|---|---|---|---|
| 1 | Billings and Klenck official biographies and exact portraits | complete | Pasadena Orthopedics named profiles and exact image assets |
| 2 | Gipsman official biography and exact portrait | complete | Pasadena Orthopedics named profile and exact image asset |
| 3 | Itamura institutional profile and exact portrait | complete | Cedars-Sinai provider, faculty, and exact image assets |

## Coverage Checklist

- [x] Confirm each profile's useful biography facts against a current named official page.
- [x] Identify the exact photo bytes displayed by each named official page.
- [x] Inspect each decoded photo and verify the page supports its association with the clinician.
- [x] Record source, retrieval date, dimensions, byte hash, reuse limits, and delivery/privacy observations.
- [x] Preserve unresolved address, license, review, claim, and indexing states.
- [x] Verify app API projection, rendered profile, accessible source attribution, responsive layout, zero initial third-party image requests, and remote-image loading after activation.

## Findings Log

### Billings and Klenck

- Pasadena Orthopedics' current named profiles display both portraits. Billings's biography says she taught nuclear engineering for the Navy before medical school and lists education and hand/upper-extremity training; it also lists music and yoga as personal interests. Klenck's biography traces education through organic chemistry and USC, and describes research papers and development or modification of instruments for the direct anterior total-hip approach. Source-page patient-outcome, ranking, and marketing language was not adopted.

### Gipsman

- Pasadena Orthopedics' current profile connects Gipsman's NYU sports-medicine fellowship with service as an assistant team physician for the New Jersey Devils and reports additional graduate degrees. PIH Health's corresponding page displayed a generic silhouette, not a named portrait, so it was not used for the image.

### Itamura

- Cedars-Sinai's named provider page displays the matching portrait and lists the Congress Orthopaedics Associates Pasadena office. Its education record lists shoulder/elbow and hand/upper-extremity fellowships. A separate Cedars-Sinai faculty profile lists a professor appointment. The Kerlan-Jobe profile returned a browser-check page and was not retried.

## Portrait byte manifest

| Provider | Named-page source | Workspace-only image check (not committed) | Response and decoded image | SHA-256 | Attribution and limits |
|---|---|---|---|---|---|
| Annette Billings | [Pasadena Orthopedics biography](https://www.pasadenaorthopedics.com/dr-annette-billings) | `.local/review-worktrees/pasadena-photo-cache-2026-12-28/annettebillings.png` | HTTP 200, image/png; 591 × 586 px; 95,500 bytes | `9ff3a7129d255eb13a6ab4d23b05667678bc8d6efa8b55635e611269e94351de` | Exact source bytes retained only in the workspace cache. No recrop or resize. Rights and derivative permission not established. |
| Aaron Gipsman | [Pasadena Orthopedics biography](https://www.pasadenaorthopedics.com/dr-aaron-gipsman) | `.local/review-worktrees/pasadena-photo-cache-2026-12-28/aarongipsman.png` | HTTP 200, image/png; 840 × 840 px; 659,908 bytes | `ffb96fa512b38be853bd787e0d8f0030456740a2c32c7dcb93eeb6daf3a5b492` | Exact source bytes retained only in the workspace cache. No recrop or resize. Rights and derivative permission not established. |
| Robert Klenck | [Pasadena Orthopedics biography](https://www.pasadenaorthopedics.com/dr-robert-klenck) | `.local/review-worktrees/pasadena-photo-cache-2026-12-28/robertklenck.png` | HTTP 200, image/png; 591 × 588 px; 204,009 bytes | `2457711645a2f6770a85e2204ea1c2d45afece9057fd7869b996d2406a882eb7` | Exact source bytes retained only in the workspace cache. No recrop or resize. Rights and derivative permission not established. |
| John M. Itamura | [Cedars-Sinai provider profile](https://www.cedars-sinai.org/provider/john-itamura-429119.html) | `.local/review-worktrees/pasadena-photo-cache-2026-12-28/johnitamura.jpg` | HTTP 200, image/jpeg; 174 × 243 px decoded; 46,007 bytes | `834994cd06a5ec99142ff146551eca1adc3d48c813c6911db1370649767c0c22` | Exact source bytes retained only in the workspace cache. No recrop or resize. Rights and derivative permission not established. |

The exact downloaded bytes were visually inspected. Each direct image GET returned no
`Set-Cookie` header. Pasadena Orthopedics source-page screenshots showed a
cookie-preference dialog; that observation does not establish actual cookie behavior,
which was not audited. The data records keep `remote-reference-only` usage. The app
candidate uses the existing **Load portrait from source** control, so the browser loads
the image only after a visitor activates it; **Photo source page** remains a separate
link. The app's local-delivery guard requires a reviewed patient-ready baseline, so no
local image files or baseline approvals were added. Structured-data and share-image use
remain withheld. The exact image bytes are retained in the workspace-only cache above,
not in either Git review branch.

## Conflicts & Open Questions

- Existing Aaron Gipsman Suite 150 / Suite 220 disagreement remains unresolved.
- Existing John Itamura current-office / older NPPES address disagreement remains unresolved.
- No individual California Medical Board result or separate human editorial-review decision is in scope.
- Portrait ownership, reuse terms, and derivative/share-image approvals remain unknown.

## Gaps

- The Kerlan-Jobe page was unavailable behind a browser-check page; Cedars-Sinai provided usable provider and faculty pages.
- The isolated application candidate passed TypeScript and data validation, profile-preservation validation, 120 HTTP tests, 127 contract tests, four profile-card tests, and four Chromium scenarios (desktop, touch mobile, no-JavaScript/200% zoom, and dark mode). Browser assertions verified separate accessible source links, no image request before activation, and successful decoding of all four exact remote source images after activation. This was not a screen-reader, physical-device, broad browser-privacy, or production audit.
- Fresh biography retrieval is source-stated content, not an independent identity or credential check. All review, claim, license, address, and indexing states remain unchanged.
