# Activity Diagram: AD-UC-2.09 Calculate Market Price and Confidence

| Field | Value |
|---|---|
| AD ID | `AD-UC-2.09` |
| Use case | `UC-2.09 Calculate Market Price and Confidence` |
| Feature | `F-02 Market Price` |
| Primary actor | none: invoked by UC-2.04 (weekly run, per vehicle) and UC-2.10 (per backfill week) |
| Lanes | TASCO Mobility System  |
| Inputs (L3-L5) | Context Diagram  · Use Case Diagram · Sequence: `S-06`  and `S-07`  · Architecture/ADR: FR-02-05, FR-02-06 |
| Trigger | UC-2.04 reaches the price-calculation step of the weekly run, or UC-2.10 reaches it for a backfill week |
| Preconditions | Comparable listings and the comparison level are available from UC-2.08; the valid source set of the week is known (S-6.09) |
| Success end state | A weekly price record (median, P25-P75, confidence) is saved |
| Failure end state(s) | INSUFFICIENT_DATA is recorded and no price is saved |
| FRs covered | `FR-02-05-BE`, `FR-02-06-BE` |
| Business rules applied | [NEEDS CLARIFICATION: BR IDs for the rounding and the confidence rules] |
| Version / status | v0.5 · Reviewed |
| Author | Nguyễn Hà Phương |

## 

1. **Diagram**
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
 d1{"Validate sample size on the listings received from UC-2.08: at least 30 comparable listings?"}
 s1("Calculate median and P25-P75 of the listing prices (FR-02-06-BE)")
 s2("Round median, P25 and P75 to the nearest million VND (FR-02-06-BE)")
 d2{"Level 2 criteria used? (mileage +-40%)"}
 d3{"Level 1 criteria used (year +-2) or one marketplace missing from this week's valid source set?"}
 s5("Assign Low (FR-02-05-BE)")
 s4("Assign Medium (FR-02-05-BE)")
 s3("Assign High (FR-02-05-BE)")
 m1{" "}
 s6("Save weekly price record (FR-02-06-BE, FR-02-05-BE)")
 s7("Record INSUFFICIENT_DATA, no price (FR-02-06-BE, FR-02-05-BE)")
 stop1@{ shape: fr-circ }
 stop2@{ shape: fr-circ }
end
start --> d1
d1 -->|"[yes]"| s1 --> s2 --> d2
d1 -->|"[no]"| s7 --> stop2
d2 -->|"[yes]"| s5 --> m1
d2 -->|"[no]"| d3
d3 -->|"[yes]"| s4 --> m1
d3 -->|"[no]"| s3 --> m1
m1 --> s6 --> stop1

  
```
**Reading notes**

- The workflow starts when the weekly timer fires and ends in one of two final nodes: the weekly price record is saved, or INSUFFICIENT\_DATA is recorded.  
- Decision d1 checks the minimum sample size. Exactly 30 comparable listings is sufficient; fewer than 30 ends the use case without calculating a price or assigning confidence.  
- Decisions d2 and d3 apply BR-CONF-01 in order: Low first (Level 2), then Medium (Level 1 or one marketplace missing), otherwise High (Level 0 and all valid sources).  
- Therefore, if Level 2 was used and one marketplace is missing, the result is Low because the Level 2 condition is evaluated first (Open Question 2).  
- The diagram covers one vehicle. The loops over each vehicle model and each vehicle in the model group (Figure 13\) belong to UC-2.04.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| d1 | Decision | Validate sample size: at least 30 comparable listings? | FR-02-06-BE (IF clause); S-6.24; S-7.17 |
| s1 | Action | Calculate median and P25-P75 | FR-02-06-BE; S-6.25; S-7.18 |
| s2 | Action | Round median, P25 and P75 to the nearest million VND | FR-02-06-BE; S-6.25 |
| d2 | Decision | Level 2 criteria used? (mileage +-40%) | FR-02-05-BE; UC-2.09 description (Low when Level 2); S-6.26 |
| d3 | Decision | Level 1 criteria used (year +-2) or one marketplace missing? | FR-02-05-BE; UC-2.09 description (Medium); valid sources from S-6.09 (FR-02-02-INT1, FR-02-02-INT2); S-6.26 |
| s5 | Action | Assign Low | FR-02-05-BE; S-6.26; S-7.18 |
| s4 | Action | Assign Medium | FR-02-05-BE; S-6.26; S-7.18 |
| s3 | Action | Assign High | FR-02-05-BE; S-6.26; S-7.18 (High when Level 0 and all valid sources available) |
| m1 | Merge | Joins s5, s4 and s3 | N/A |
| s6 | Action | Save weekly price record | FR-02-06-BE, FR-02-05-BE; S-6.27; S-7.19 |
| s7 | Action | Record INSUFFICIENT_DATA, no price | FR-02-06-BE, FR-02-05-BE; S-6.24 |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [yes] | 35 comparable listings | The calculation reaches d1 | Median and P25-P75 are calculated (s1) |
| d1 [no] | 12 comparable listings | The calculation reaches d1 | INSUFFICIENT_DATA is recorded, no price is saved |
| d2 [yes] | Level 2 was used (mileage +-40%) | The calculation reaches d2 | Low is assigned |
| d2 [no] | Level 0 or Level 1 was used | The calculation reaches d2 | The calculation goes to d3 |
| d3 [yes] | Level 1 was used, or only one of the two marketplaces synchronized this week | The calculation reaches d3 | Medium is assigned |
| d3 [no] | Level 0 was used and both marketplaces synchronized | The calculation reaches d3 | High is assigned; median 650,400,000 VND is saved as 650,000,000 VND |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Weekly price status | saved (s6), INSUFFICIENT_DATA (s7) | INSUFFICIENT_DATA, API_FAILED (S-06); Calculating, Error API (S-05); saved record with back-calculation flag (S-07) |
| Confidence | Low, Medium, High | Low, Medium, High (stored); Thấp, Trung bình, Cao (shown) |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| (none: system-initiated) | |


## **6\. Open questions**

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | W1 gives FR-02-05 the source trace UC-2.08 and S-6.20 → S-6.24, but in S-06 steps 20-24 belong to UC-2.08 and the confidence is assigned at step 26 (s3, s4, s5), inside UC-2.09. Which use case and steps own FR-02-05? | No | FR-02-05 is covered here at S-6.26. The integrator updates the W1 source trace to UC-2.09 |
| 2 | UC-2.09 says Medium applies when Level 1 is used or one marketplace is missing, and Low applies when Level 2 is used. Which level applies to Level 2 with one marketplace missing? (affects d2, d3) | No | Low. Level 2 is tested first (d2), so Low wins when two rules match |
| 3 | FR-02-05 says confidence depends on the size of the comparable sample and the comparison level, but the UC-2.09 rule uses comparison level and marketplace availability. Is a sample-size rule needed? (affects d2, d3) | No | Use the UC-2.09 rule. Sample size matters only through the minimum of 30 listings |
| 4 | In S-06 the alternative [Fewer than 30 listings after Level 2] (step 24, INSUFFICIENT_DATA) sits inside the UC-2.08 band, and the UC-2.09 band starts only in the alternative [Sufficient sample size]. S-07 does the same (S-7.17). FR-02-06 repeats the same guard. Which use case records the status? (affects d1, s7) | No | d1 stays in this diagram as the guard of the FR-02-06 IF clause. It is not reached in practice because UC-2.08 already stops the run (AD-UC-2.08, s6), so the outcome is the same |
| 5 | UC-2.09 says the weekly record also holds vehicle ID, week reference date, sample size, mileage used, expansion level, number of contributing marketplaces, source set, status and backfill flag, but no FR lists these fields. UC-2.09 is also reused per checkpoint by UC-2.10 (S-07, steps 18-19) with the back-calculation flag. Which FR owns the record fields? (affects s6) | No | Keep s6 generic ("Save weekly price record"). The backfill path is handled in AD-UC-2.10 (s6, s7) |

## 7\. Verification log

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Mermaid code supplied; external rendering not independently verified | Nguyễn Hà Phương | 2026-11-05 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass: d1, d2 and d3 each have two mutually exclusive guards | Nguyễn Hà Phương | 2026-11-05 |
| No action has two incoming flows (merge used instead) | Pass: m1 joins the three confidence branches before s6 | Nguyễn Hà Phương | 2026-11-05 |
| Every fork has a matching join | Pass: no fork is used | Nguyễn Hà Phương | 2026-11-05 |
| Every system action cites an FR | Pass: s1-s7 cite FR-02-06 and/or FR-02-04 | Nguyễn Hà Phương | 2026-11-05 |
| Every FR of this use case appears in the diagram | 2 of 2: FR-02-06 and FR-02-04 | Nguyễn Hà Phương | 2026-11-05 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Weekly Timer and TASCO Mobility System follow Figure 6 and the supplied diagram; Context Diagram naming remains open under Question 5 | Nguyễn Hà Phương | 2026-11-05 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Figure 13: steps 25-27 map to s1-s6; \[Sufficient sample size\] is represented by d1 \[yes\], and \[Fewer than 30 listings after Level 2\] by d1 \[no\]/s7. Confidence branches d2 and d3 come from the UC-2.09 description; Figure 14 steps 19-20 are covered by AD-UC-2.10 | Nguyễn Hà Phương | 2026-11-05 |
| AI critic prompt run, findings resolved or logged as open questions | Draft self-check completed; the six questions above are retained; independent critic review remains outstanding | Nguyễn Hà Phương | 2026-11-05 |

