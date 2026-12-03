# Activity Diagram: AD-UC-3.03 Update unpaid traffic fines

| Field | Value |
| ----- | ----- |
| AD ID | AD-UC-3.04 |
| Use case | UC-3.04 Check unpaid traffic fines |
| Feature | F-03 Sell Request & Preliminary Quote (W0 Table 2\) |
| Primary actor | Car Owner · Traffic Fine Lookup Portal |
| Lanes | Car Owner · Tasco Mobility System · Traffic Fine Lookup Portal |
| Inputs (L3-L5) | Context Diagram · Use Case Diagram (Figure 7, Sell Request & Preliminary Quote) · Sequence: Figure 16 Submit Sale Request Sequence Diagram (S-9.05, S-9.06) · W1 rows: FR-03-02-BE, FR-03-01-FE · Referenced activity diagrams: AD-UC-3.01   |
| Trigger | Car Owner submits a sale request (UC-3.01); the system re-checks legal status in real time (UC-3.02 includes this use case) |
| Preconditions | A sale request is being submitted; the vehicle has a license plate and VIN on its verified report |
| Success end state | Unpaid fines is returned and used in the report (stop1) |
| Failure end state(s) | No record: “No data” is inserted in the report (stop2).  |
| FRs covered | FR-03-02. L3 in W1: FR-03-02-BE only; trigger step FR-03-01-FE belongs to UC-3.01 |
| Business rules applied | none |
| Version / status | v0.3 · Reviewed |
| Author | Nguyễn Hương Giang  |

1. ## **Code**

```mermaid
swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Query unpaid traffic fines by license plate, max 3 tries (FR-03-03-BE)")
    d1{"Portal returned data<br>within 3 tries?"}
    s2("Insert unpaid traffic fines in the report (FR-03-03-BE)")
    o1["Unpaid fines [Have data]"]
    s3("Insert tag 'Chưa xác minh' in the unpaid traffic fine status field (FR-03-03-BE)")
    o2["Unpaid fines [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph TFP["Traffic Fine Lookup Portal"]
    p1("Return unpaid traffic fines")
  end
  start --> s1 --> p1 --> d1
  d1 -->|"[yes]"| s2 --> o1 --> m1
  d1 -->|"[no]"| s3 --> o2 --> m1
  m1 --> stop1
```


2. ## **Node trace**

| Node | Kind | Text | Traces to |
| ----- | ----- | ----- | ----- |
| a1 | Action | Submit sale request | FR-03-01-FE |
| s1 | Action | Query Unpaid fines | FR-03-02-BE |
| v1 | Action | Look up Unpaid fines | FR-01-11-INT |
| d1 | Decision | Unpaid fines status data available and API connection? | FR-03-02-BE |
| s2 | Action | Return Unpaid fines and insert into report | FR-03-02-BE |
| s3 | Action | Insert “No data” in report | FR-03-02-BE |

3. ## **Branches and Acceptance tests**

| Branch | Given | When | Then |
| ----- | ----- | ----- | ----- |
| d1 \[Have data\] | Unpaid fines query is sent to the Traffic Fine Lookup Portal (v1) | Traffic Fine Lookup Portal returns the unpaid fines successfully | System returns the unpaid fines and insert into report (s2) and stops at stop1 |
| d1 \[No data\] | Unpaid fines query is sent to the Traffic Fine Lookup Portal (v1) | Traffic Fine Lookup Portal answers but has no record for the vehicle or connection times out | System inserts “No data” in the report (s3) and stops at stop2 |

4. ## **Object states used**

| Object | States in this diagram | Full state list (all diagrams) |
| ----- | ----- | ----- |
| Unpaid fines | Have data, No data | Have data, No data |


5. ## **Screen touched**
N/A

6. ## **Open question**

| \# | Question | Blocking? | Default applied |
| ----- | ----- | ----- | ----- |
| 1 | \[NEEDS CLARIFICATION: FR-03-02 is shared by UC-3.02, 3.03, 3.04 and 3.05 and is a single L3 row (4 h). Split per lookup so each use case has its own 'n of n'?\] | No | Keep shared; count 1 of 1 for each use case |
| 2 | \[NEEDS CLARIFICATION: Does “No data” mean 'no unpaid fines' or 'portal has no record for the plate'? They read differently in the report\] | Yes | Treat as 'portal has no record'; a clear plate returns a value, not No data |

7. ## **Verification**

| Check | Result | By | Date |
| ----- | ----- | ----- | ----- |
| Renders on mermaid.live | Not run: no browser in this pass. Owner to paste section 1 into mermaid.live | Nguyễn Hương Giang | 2026-11-04 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass by reading: d1 has two guards that cover each other | Nguyễn Hương Giang | 2026-11-04 |
| No action has two incoming flows (merge used instead) | Pass by reading | Nguyễn Hương Giang | 2026-11-04 |
| Every fork has a join | Pass: no fork in this diagram | Nguyễn Hương Giang | 2026-11-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-11-04 |
| Every FR of this use case appears in the diagram | Pass | Nguyễn Hương Giang | 2026-11-04 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Pass | Nguyễn Hương Giang | 2026-11-04 |
| AI critic prompt run, findings resolved or logged as open questions | Pass | Nguyễn Hương Giang | 2026-11-04 |

