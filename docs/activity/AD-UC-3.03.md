# Activity Diagram: AD-UC-3.03 Update Unpaid Traffic Fine Status

| Field | Value |
|---|---|
| AD ID | AD-UC-3.03 |
| Use case | UC-3.03 Update Unpaid Traffic Fine Status |
| Feature | F-03 Sale Request |
| Primary actor | TASCO Mobility System (triggered by UC-3.01) |
| Lanes | TASCO Mobility System · Traffic Fine Lookup Portal |
| Inputs (L3-L5) | Context Diagram (Traffic Fine Lookup Portal) · Use Case Diagram v3 · Sequence: S-08 v3 · W1 rows FR-03-03 |
| Trigger | A sale request has been created (UC-3.01). This check runs in parallel with UC-3.02 and UC-3.04. |
| Preconditions | The sale request exists in state Created. |
| Success end state | The verified report holds the unpaid traffic fines. |
| Failure end state | The verified report holds the tag "Chưa xác minh" in the unpaid traffic fine status field; the flow continues. |
| FRs covered | FR-03-03 (FR-03-03-FE, FR-03-03-BE) |
| Business rules applied | BR-RET-05, BR-LEG-01 |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Display updating banner and '—' unpaid traffic fines badge on S-F03-01 (FR-03-03-FE)")
    s2("Query unpaid traffic fines by license plate, max 3 attempts (FR-03-03-BE)")
    d1{"Portal returned data<br>within 3 attempts?"}
    s3("Insert unpaid traffic fines in the report (FR-03-03-BE)")
    o1["Unpaid fines [Have data]"]
    s4("Insert tag 'Chưa xác minh' in the unpaid traffic fine status field (FR-03-03-BE)")
    o2["Unpaid fines [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph TFP["Traffic Fine Lookup Portal"]
    p1("Return unpaid traffic fines")
  end
  start --> s1 --> s2 --> p1 --> d1
  d1 -->|"[yes]"| s3 --> o1 --> m1
  d1 -->|"[no]"| s4 --> o2 --> m1
  m1 --> stop1
```

Reading notes:

- `p1` is the portal's answer. When the portal has no record or does not respond, the flow still reaches `d1`, which covers both cases and takes the [no] branch.
- "Have data" includes the case where the portal answers and the vehicle has fines. How a "no fines" answer is stored is an open question below.
- The connector is the existing FR-01-11-INT. `s1` displays the updating banner and the "—" unpaid traffic fines badge (FR-03-03-FE). The banner is shared with AD-UC-3.02 and AD-UC-3.04 and stays while the three updates are running.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Display updating banner and "—" unpaid traffic fines badge | FR-03-03-FE |
| s2 | Action | Query unpaid traffic fines, max 3 attempts | FR-03-03-BE, BR-RET-05 |
| p1 | Action (external lane) | Return unpaid traffic fines | FR-03-03, FR-01-11-INT |
| d1 | Decision | Portal returned data within 3 tries? | FR-03-03, BR-RET-05, BR-LEG-01 |
| s3 | Action | Insert unpaid traffic fines in the report | FR-03-03-BE |
| o1 | Object node | Unpaid fines [Have data] | FR-03-03 (state value) |
| s4 | Action | Insert tag "Chưa xác minh" | FR-03-03-BE, BR-LEG-01 |
| o2 | Object node | Unpaid fines [No data] | FR-03-03 (state value) |

| Rule ID | Description | Applied Node |
| :--- | :--- | :--- |
| BR-RET-05 | When querying the Traffic Fine Lookup Portal fails, the system tries up to 3 attempts in total (including the first), 5 seconds apart. If all attempts fail, the system inserts "Chưa xác minh" and continues. | s2, d1 |
| BR-LEG-01 | An unpaid traffic fine status field without a record or response is shown as "Chưa xác minh"; it never blocks the sale request. | d1, s4 |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [yes] | the portal answers for the license plate | the sale request is created | the report displays the unpaid traffic fines |
| d1 [no] | the portal has no record, or does not respond in 3 tries | the sale request is created | the report displays "Chưa xác minh" in the unpaid traffic fine field and the flow continues |
| s1 | the sale request has just been created | the legal status is being updated | the updating banner and the "—" unpaid traffic fines badge are displayed on S-F03-01 |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Unpaid fines | Have data, No data | Have data, No data |

## 5. Screens touched

| Action | Screen ID |
|---|---|
| Result displayed as a legal badge while and after the update | S-F03-01 (updating state) |
| Result displayed to staff | S-F03-03 (see AD-UC-3.06) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: when the portal answers that the vehicle has no fine, is that "Have data" (empty list) or "No data"?] | No | "Have data": the portal answered. "No data" only means no record or no response. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every decision has guards on all outgoing flows | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every fork has a matching join | Pass (no fork) | Nguyễn Hương Giang | 2026-12-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every FR of UC-3.03 appears in the diagram | Pass (FR-03-03-FE, FR-03-03-BE) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
