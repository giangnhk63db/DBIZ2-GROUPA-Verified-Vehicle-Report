# Activity Diagram: AD-UC-2.07 Normalize and Clean Listings

| Field | Value |
|---|---|
| AD ID | `AD-UC-2.07` |
| Use case | `UC-2.07 Normalize and Clean Listings` |
| Feature | `F-02 Market Price`  |
| Primary actor | none: invoked by UC-2.04 (weekly run, per vehicle model) and UC-2.10 (per backfill week) |
| Lanes | TASCO Mobility System |
| Inputs (L3-L5) | Context Diagram v[n] · Use Case Diagram v[n] · Sequence: `S-06` v2 (messages S-6.11 to S-6.15) and `S-07` v2 (S-7.14, S-7.15) · Architecture/ADR: [n] · W1 row FR-02-04 (L3 FR-02-04-BE) |
| Trigger | New listings are stored (FR-02-04): UC-2.04 reaches the cleaning step of the weekly run, or UC-2.10 reaches it for a backfill week (AD-UC-2.10, s4) |
| Preconditions | Listings of the vehicle model are stored in the Listing Store and, in the weekly run, at least one marketplace synchronization succeeded (S-06: otherwise API_FAILED and no cleaning) |
| Success end state | Each listing that passes all validations is handed to pricing as a cleaned listing |
| Failure end state(s) | A listing that fails a validation is excluded from pricing |
| FRs covered | `FR-02-04-BE` |
| Business rules applied | [NEEDS CLARIFICATION: BR IDs for the 90-day rule, the 'Negotiable' rule and the duplicate rule] |
| Version / status | v0.5 · Reviewed |
| Author | [Nguyễn Hà Phương] |

## 1. Diagram

```mermaid
---
config:
  flowchart:
    nodeSpacing: 80
    rankSpacing: 90
    curve: linear
---
flowchart TB
subgraph SYS["TASCO Mobility System"]
  direction TB
  start@{ shape: f-circ }
  s1("Map the listing's make and model to the TASCO catalog (FR-02-04-BE)")
  d0{"Validate against the TASCO catalog in the system database: make and model matched?"}
  s2("Convert price to VND and mileage to km (FR-02-04-BE)")
  d1{"Validate in the Listing Store: publication date within 90 days of the reference date and removal date empty?"}
  d2{"Validate in the Listing Store: mandatory fields filled, price above 0, price not marked 'Negotiable'?"}
  d3{"Validate in the Listing Store: a listing from another marketplace with same make, model, manufacturing year and mileage within 1,000 km?"}
  d5{"Validate publication dates in the Listing Store: is this the most recently published of the duplicates?"}
  m2{" "}
  s4("Pass cleaned listing to pricing (FR-02-04-BE)")
  m1{" "}
  s5("Exclude listing from pricing (FR-02-04-BE)")
  stop1@{ shape: fr-circ }
  stop2@{ shape: fr-circ }
end
start --> s1 --> d0
d0 -->|"[yes]"| s2 --> d1
d0 -->|"[no]"| m1
d1 -->|"[yes]"| d2
d1 -->|"[no]"| m1
d2 -->|"[yes]"| d3
d2 -->|"[no]"| m1
d3 -->|"[yes]"| d5
d3 -->|"[no]"| m2
d5 -->|"[yes]"| m2
d5 -->|"[no]"| m1
m2 --> s4 --> stop1
m1 --> s5 --> stop2
```

Reading notes:

- One listing goes through the diagram; S-06 cleans all listings of a vehicle model, so the diagram is repeated for each listing.
- Reference date = the run date in the weekly flow ("last 90 days", S-6.13) and the end of the checkpoint week in backfill ("active at the checkpoint", S-7.14).
- Order of validations is the order of S-06: map and normalize (S-6.12), 90 days (S-6.13), missing fields, zero or negotiable price (S-6.14), duplicates (S-6.15).
- This use case produces no screen text: an excluded listing is not shown to the Car Owner. Its effect on the screen S-F02-01 is only indirect (fewer comparable listings, so possibly INSUFFICIENT_DATA and the Empty state).


## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Map the listing's make and model to the TASCO catalog | FR-02-04-BE; S-6.12 |
| d0 | Decision | Validate against the TASCO catalog: make and model matched? | FR-02-04-BE ("invalid listings"); assumption, not in S-06 |
| s2 | Action | Convert price to VND and mileage to km | FR-02-04-BE; S-6.12 |
| d1 | Decision | Validate publication date within 90 days of the reference date and removal date empty | FR-02-04-BE; 90-day rule from the UC-2.07 description; S-6.13; S-7.14 |
| d2 | Decision | Validate mandatory fields filled, price above 0, not 'Negotiable' | FR-02-04-BE ("missing or invalid mandatory field"); S-6.14 |
| d3 | Decision | Validate whether a duplicate exists on another marketplace | FR-02-04-BE; duplicate rule (same make, model, year, mileage within 1,000 km) from the UC-2.07 description; S-6.15 |
| d5 | Decision | Validate whether this is the most recently published of the duplicates | FR-02-04-BE; S-6.15 ("retain the most recent listing") |
| s4 | Action | Pass cleaned listing to pricing | FR-02-04-BE; S-6.15; S-7.15 |
| s5 | Action | Exclude listing from pricing | FR-02-04-BE; S-6.14 |
| m1 | Merge | Joins d0 [no], d1 [no], d2 [no] and d5 [no] | N/A |
| m2 | Merge | Joins d3 [no] and d5 [yes] | N/A |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d0 [yes] | A Chợ Tốt listing titled "Vios" matches catalog entry Toyota Vios | The cleaning reaches d0 | Price and mileage are converted (s2) |
| d0 [no] | A listing whose make and model text matches no catalog entry | The cleaning reaches d0 | The listing is excluded (s5) |
| d1 [yes] | Reference date 3 Nov 2026; listing published 30 days before, removal date empty | The cleaning reaches d1 | The listing goes to d2 |
| d1 [yes] (boundary) | Reference date 3 Nov 2026; listing published exactly 90 days before (5 Aug 2026), removal date empty | The cleaning reaches d1 | The listing goes to d2 (boundary treated as inclusive, open question 7) |
| d1 [no] | Reference date 3 Nov 2026; listing published 120 days before (or with a removal date) | The cleaning reaches d1 | The listing is excluded |
| d2 [yes] | Mandatory fields filled, price 650,000,000 VND, not 'Negotiable' | The cleaning reaches d2 | The listing goes to d3 |
| d2 [no] | Price is 0 or marked 'Negotiable' | The cleaning reaches d2 | The listing is excluded |
| d3 [yes] | Vios 2020 at 45,000 km on one marketplace and Vios 2020 at 45,800 km on another | The cleaning reaches d3 | The listing goes to d5 |
| d3 [no] | No other listing matches make, model, year and mileage within 1,000 km | The cleaning reaches d3 | The listing is passed to pricing |
| d5 [yes] | The duplicate pair was published 1 Nov and 3 Nov; this is the 3 Nov listing | The cleaning reaches d5 | The listing is passed to pricing |
| d5 [no] | Same pair; this is the 1 Nov listing | The cleaning reaches d5 | The listing is excluded |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Listing | cleaned (s4), excluded (s5) | cleaned, excluded (no other listing state in S-05, S-06, S-07) |
| Weekly price status | none | INSUFFICIENT_DATA, API_FAILED (S-06); Calculating, Error API (S-05); saved record with back-calculation flag (S-07) |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| (none: system-initiated) | |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|

| 1 | Does "published within 90 days" include the exact boundary date (published exactly 90 days before the run)? | No | Treat the 90-day boundary as inclusive until confirmed |
| 2 | If two duplicate listings have the same publication timestamp, how should the system choose the retained listing? (affects d5) | No | Tie-break rule is not defined; retain this as an implementation clarification rather than inventing a rule |
| 3 | Does "removed" mean explicitly removed by the marketplace, unavailable at retrieval time, or both? (affects d1) | No | Use the source's explicit removed indicator; confirm whether retrieval unavailability also counts |
| 4 | The duplicate rule is described as same brand, model and manufacturing year with mileage difference ≤1,000 km. Is mileage compared pairwise between listings, or against a representative listing in a duplicate group? (affects d3, d5) | No | Use pairwise comparison for the draft; confirm the grouping algorithm |


## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Not run | | |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass | Nguyễn Hà Phương | 2026-11-30 |
| No action has two incoming flows (merge used instead) | Pass | Nguyễn Hà Phương | 2026-11-30 |
| Every fork has a matching join | Pass (no forks) | Nguyễn Hà Phương | 2026-11-30 |
| Every system action cites an FR | Pass | Nguyễn Hà Phương | 2026-11-30 |
| Every FR of this use case appears in the diagram | 1 of 1 (FR-02-04) | Nguyễn Hà Phương | 2026-11-30 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Open: lane name (Q1) | Nguyễn Hà Phương| 2026-11-30 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Order and rules match S-06 (S-6.12 to S-6.15) and S-07 (S-7.14, S-7.15); d0 not in the sequences (Q2) | Nguyễn Hà Phương | 2026-11-30 |
| AI critic prompt run, findings resolved or logged as open questions | Run; findings in section 6 | Nguyễn Hà Phương | 2026-11-30 |
