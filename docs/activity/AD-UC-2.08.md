# Activity Diagram: AD-UC-2.08 Select Comparable Vehicles

| Field | Value |
|---|---|
| AD ID | `AD-UC-2.08` |
| Use case | `UC-2.08 Select Comparable Vehicles` |
| Feature | `F-02 Market Price`|
| Primary actor | none: invoked by UC-2.04 (weekly run, per vehicle) and UC-2.10 (per backfill week) |
| Lanes | TASCO Mobility System  |
| Inputs (L3-L5) | Context Diagram  · Use Case Diagram  · Sequence: `S-06`  and `S-07` · Architecture/ADR:  · FR-02-03, FR-02-05, FR-02-06 |
| Trigger | UC-2.04 reaches the comparable-selection step of the weekly run, or UC-2.10 reaches it for a backfill week (AD-UC-2.10, s5) |
| Preconditions | Cleaned listings (UC-2.07) and the vehicle's verified minimum mileage and manufacturing year, found plausible by UC-2.03, are available |
| Success end state | At least 30 comparable listings, with the comparison level, are passed to price calculation |
| Failure end state(s) | INSUFFICIENT_DATA is recorded and the run stops (fewer than 30 listings after Level 2). On screen S-F02-01 this is the Empty state (weekly run) or a week without a price in the chart (backfill) |
| FRs covered | `FR-02-03-BE`, `FR-02-05-BE`, `FR-02-06-BE` |
| Business rules applied | [NEEDS CLARIFICATION: BR IDs for the 30-listing minimum, the IQR rule and the level tolerances] |
| Version / status | v0.5 · Reviewed |
| Author | Nguyễn Hà Phương |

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
 s1("Select Level 0 listings from the Listing Store: same make and model, year +-1, mileage +-20% of the vehicle's verified mileage, minimum +-10,000 km (FR-02-03-BE)")
 s2("Exclude listings with price outside Q1 - 1.5 x IQR to Q3 + 1.5 x IQR (FR-02-03-BE)")
 d1{"Validate sample size in the Listing Store: at least 30 listings remain?"}
 s3("Expand to Level 1 (year +-2), reselect listings and exclude price outliers by IQR (FR-02-03-BE)")
 d2{"Validate sample size in the Listing Store: at least 30 listings remain?"}
 s4("Expand to Level 2 (mileage +-40%, minimum +-20,000 km), reselect listings and exclude price outliers by IQR (FR-02-03-BE)")
 d3{"Validate sample size in the Listing Store: at least 30 listings remain?"}
 m1{" "}
 s5("Pass comparable listings and level to price calculation (FR-02-03-BE)")
 s6("Record INSUFFICIENT_DATA status for the week, do not calculate a price or confidence, and stop (FR-02-05-BE, FR-02-06-BE)")
 stop1@{ shape: fr-circ }
 stop2@{ shape: fr-circ }
end
start --> s1 --> s2 --> d1
d1 -->|"[yes]"| m1
d1 -->|"[no]"| s3 --> d2
d2 -->|"[yes]"| m1
d2 -->|"[no]"| s4 --> d3
d3 -->|"[yes]"| m1
d3 -->|"[no]"| s6 --> stop2
m1 --> s5 --> stop1
```

Reading notes:

- d1, d2, d3 ask the same question after each level; each level builds on the previous one (Level 1 adds year +-2, Level 2 adds mileage +-40%).
- The mileage tolerance has a minimum: +-10,000 km at Level 0 and +-20,000 km at Level 2 (S-6.20, S-6.23).
- The same diagram serves the weekly run (S-06) and a backfill week (S-07); in a backfill week the listings are those active at the end of the checkpoint week.
- The threshold of 30 listings is the same as d3 of AD-UC-2.10; when this diagram ends in s6, AD-UC-2.10 continues at s8.
- This use case produces no screen text. INSUFFICIENT_DATA is shown on S-F02-01 only through the Empty state (price "—", empty bar, message of element 16).

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Select Level 0 listings: same make and model, year +-1, mileage +-20%, minimum +-10,000 km | FR-02-03-BE; S-6.20; S-7.16 |
| s2 | Action | Exclude price outliers by IQR | FR-02-03-BE; S-6.21 (IQR rule from the UC-2.08 description) |
| d1 | Decision | Validate sample size after Level 0: at least 30 listings? | FR-02-03-BE; S-6.22 (alt: fewer than 30 and expansion available) |
| s3 | Action | Expand to Level 1 (year +-2), reselect, exclude outliers | FR-02-03-BE; S-6.22 |
| d2 | Decision | Validate sample size after Level 1: at least 30 listings? | FR-02-03-BE; S-6.22 |
| s4 | Action | Expand to Level 2 (mileage +-40%, minimum +-20,000 km), reselect, exclude outliers | FR-02-03-BE; S-6.23 |
| d3 | Decision | Validate sample size after Level 2: at least 30 listings? | FR-02-05-BE, FR-02-06-BE (fewer than 30 after Level 2); S-6.24; S-7.17 |
| s5 | Action | Pass comparable listings and level to price calculation | FR-02-03-BE; S-6.25 (hand-off to UC-2.09); S-7.18 |
| s6 | Action | Record INSUFFICIENT_DATA, no price, no confidence, and stop | FR-02-05-BE, FR-02-06-BE; S-6.24; S-7.17 |
| m1 | Merge | Joins d1 [yes], d2 [yes] and d3 [yes] | N/A |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [yes] | 42 listings remain at Level 0 after outlier exclusion | The selection reaches d1 | Level 0 and the 42 listings go to s5 |
| d1 [no] | 18 listings remain at Level 0 | The selection reaches d1 | The selection expands to Level 1 (s3) |
| d2 [yes] | 35 listings remain at Level 1 | The selection reaches d2 | Level 1 and the 35 listings go to s5 |
| d2 [no] | 22 listings remain at Level 1 | The selection reaches d2 | The selection expands to Level 2 (s4) |
| d3 [yes] | 31 listings remain at Level 2 | The selection reaches d3 | Level 2 and the 31 listings go to s5 |
| d3 [no] | 12 listings remain at Level 2 | The selection reaches d3 | INSUFFICIENT_DATA is recorded, no price and no confidence, and the run stops |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Weekly price status | INSUFFICIENT_DATA (s6) | INSUFFICIENT_DATA, API_FAILED (S-06); Calculating, Error API (S-05); saved record with back-calculation flag (S-07) |
| Comparison level | Level 0, Level 1, Level 2 | Level 0, Level 1, Level 2 |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| (none: system-initiated) | |

## **6\. Open questions**

| \# | Question | Blocking? | Default applied |
| :---- | :---- | :---- | :---- |
| 1 | S-6.20 mentions a minimum tolerance of ±10,000 km, while the Level 0 description says mileage ±20%. Is the actual mileage window the greater of 20% and 10,000 km, or a different rule? | No | Diagram retains the stated ±20% label; the ±10,000 km note is flagged for confirmation |
| 2 | Does IQR outlier removal run independently after each expansion level, using the price distribution of that level's selected listings? | No | Yes, as implied by the supplied actions for Level 0, Level 1 and Level 2 |
| 3 | Is the 30-listing threshold evaluated after outlier removal at every level? | No | Yes, following the diagram's order: select → remove outliers → check sample size |
| 4 | The supplied node trace says “loop until 30 listings or Level 2”, but the diagram uses a sequential expansion without a loop-back edge. Is the sequential representation intended? | No | Keep the three explicit checks and expansions; no loop is needed because each level is attempted once |
| 5 | The source trace for the insufficient-data action includes FR-02-04 and FR-02-06 as well as FR-02-05. Which FR owns recording the status versus consuming it downstream? | No | Keep all three references on s6 pending W1 ownership confirmation |
| 6 | The supplied trace uses FR-02-05-BE and related suffixes, while the completed UC-2.09 example uses shortened FR IDs. | No | Use shortened IDs consistently in this draft; confirm canonical W1 identifiers |

## **7\. Verification log**

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Mermaid code supplied; external rendering not independently verified | Nguyễn Hà Phương | 2026-11-04 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass: d1, d2 and d3 each have yes/no guards | Nguyễn Hà Phương | 2026-11-04 |
| No action has two incoming flows (merge used instead) | Pass: m1 joins the successful branches before s5 | Nguyễn Hà Phương | 2026-11-04 |
| Every fork has a matching join | Pass: no fork is used | Nguyễn Hà Phương | 2026-11-04 |
| Every system action cites an FR | Pass: s1-s6 cite one or more FRs | Nguyễn Hà Phương | 2026-11-04 |
| Every FR of this use case appears in the diagram | 3 referenced FRs: FR-02-04, FR-02-05, FR-02-06; ownership of the failure status remains open | Nguyễn Hà Phương | 2026-11-04 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Weekly Timer and TASCO Mobility System follow the supplied diagram; Context Diagram naming still requires confirmation | Nguyễn Hà Phương | 2026-11-04 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Figure 13 S-6.20-S-6.24 is reflected in s1-s6 and d1-d3; confirm the sequence participant and exact alt-fragment labels | Nguyễn Hà Phương | 2026-11-04 |
| AI critic prompt run, findings resolved or logged as open questions | Draft self-check completed; independent critic review remains outstanding | Nguyễn Hà Phương | 2026-11-04 |

## 
