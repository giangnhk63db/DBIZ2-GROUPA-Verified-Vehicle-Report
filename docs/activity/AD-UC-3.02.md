# Activity Diagram: AD-UC-3.02 Update Inspection Status

| Field | Value |
|---|---|
| AD ID | AD-UC-3.02 |
| Use case | UC-3.02 Update Inspection Status |
| Feature | F-03 Sale Request |
| Primary actor | TASCO Mobility System (triggered by UC-3.01) |
| Lanes | TASCO Mobility System · Vehicle Inspection Portal |
| Inputs (L3-L5) | Context Diagram (Vehicle Inspection Portal) · Use Case Diagram v3 · Sequence: S-08 v3 · W1 rows FR-03-02 |
| Trigger | A sale request has been created (UC-3.01). This check runs in parallel with UC-3.03 and UC-3.04. |
| Preconditions | The sale request exists in state Created. |
| Success end state | The verified report holds the inspection validity. |
| Failure end state | The verified report holds the tag "Chưa xác minh" in the inspection status field; the flow continues. |
| FRs covered | FR-03-02 (FR-03-02-FE, FR-03-02-BE) |
| Business rules applied | BR-RET-05, BR-LEG-01 |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Display updating banner and '—' inspection badge on S-F03-01 (FR-03-02-FE)")
    s2("Query inspection status by license plate and VIN, max 3 attempts (FR-03-02-BE)")
    d1{"Portal returned data<br>within 3 tries?"}
    s3("Insert inspection validity in the report (FR-03-02-BE)")
    o1["Inspection status [Have data]"]
    s4("Insert tag 'Chưa xác minh' in the inspection status field (FR-03-02-BE)")
    o2["Inspection status [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph VIP["Vehicle Inspection Portal"]
    p1("Return inspection validity")
  end
  start --> s1 --> s2 --> p1 --> d1
  d1 -->|"[yes]"| s3 --> o1 --> m1
  d1 -->|"[no]"| s4 --> o2 --> m1
  m1 --> stop1
```

Reading notes:

- `p1` is the portal's answer. When the portal has no record or does not respond, the flow still reaches `d1`, which covers both cases and takes the [no] branch.
- The merge `m1` joins the two outcomes. In both cases the flow continues, so the sale request is never blocked by this updates.
- The connector is the existing FR-01-10-INT. `s1` displays the updating banner and the "—" inspection badge (FR-03-02-FE). The unpaid traffic fines and mortgage badges FR-03-03-FE and FR-03-04-FE are drawn in AD-UC-3.03 and AD-UC-3.04. The banner is shared by the three updates and stays while they are running; when all three have finished, AD-UC-3.05 starts.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Display updating banner and "—" inspection badge | FR-03-02-FE |
| s2 | Action | Query inspection status, max 3 attempts | FR-03-02-BE, BR-RET-05 |
| p1 | Action (external lane) | Return inspection validity | FR-03-02, FR-01-10-INT |
| d1 | Decision | Portal returned data within 3 tries? | FR-03-02, BR-RET-05, BR-LEG-01 |
| s3 | Action | Insert inspection validity in the report | FR-03-02-BE |
| o1 | Object node | Inspection status [Have data] | FR-03-02 (state value) |
| s4 | Action | Insert tag "Chưa xác minh" | FR-03-02-BE, BR-LEG-01 |
| o2 | Object node | Inspection status [No data] | FR-03-02 (state value) |

| Rule ID | Description | Applied Node |
| :--- | :--- | :--- |
| BR-RET-05 | When querying the Vehicle Inspection Portal fails, the system tries up to 3 attempts in total (including the first), 5 seconds apart. If all attempts fail, the system inserts "Chưa xác minh" and continues. | s2, d1 |
| BR-LEG-01 | An inspection status field without a record or response is shown as "Chưa xác minh"; it never blocks the sale request. | d1, s4 |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| s1 | the sale request has just been created | the legal status is being updated | the updating banner and the "—" inspection badge are displayed on S-F03-01 |
| d1 [yes] | the portal holds an inspection record for the car | the sale request is created | the report displays the inspection validity |
| d1 [no] | the portal has no record, or does not respond in 3 tries | the sale request is created | the report displays "Chưa xác minh" in the inspection field and the flow continues |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Inspection status | Have data, No data | Have data, No data |

## 5. Screens touched

| Action | Screen ID |
|---|---|
| Result displayed as a legal badge while and after the update | S-F03-01 (updating state) |
| Result displayed to staff | S-F03-03 (see AD-UC-3.06) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | None | No | - |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every decision has guards on all outgoing flows | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every fork has a matching join | Pass (no fork) | Nguyễn Hương Giang | 2026-12-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every FR of UC-3.02 appears in the diagram | Pass (FR-03-02-FE, FR-03-02-BE) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
