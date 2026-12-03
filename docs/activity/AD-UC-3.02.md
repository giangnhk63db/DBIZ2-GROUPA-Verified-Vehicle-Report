# Activity Diagram: AD-UC-3.02 Update Inspection Status

| Field | Value |
|---|---|
| AD ID | AD-UC-3.02 |
| Use case | UC-3.02 Update Inspection Status |
| Feature | F-03 Sale Request |
| Primary actor | TASCO Mobility System (triggered by UC-3.01) |
| Lanes | TASCO Mobility System · Vehicle Inspection Portal |
| Inputs (L3-L5) | Context Diagram (Vehicle Inspection Portal) · Use Case Diagram v3 · Sequence: S-09 v3 · W1 rows FR-03-02 |
| Trigger | A sale request has been created (UC-3.01). This check runs in parallel with UC-3.03 and UC-3.04. |
| Preconditions | The sale request exists in state Created. |
| Success end state | The verified report holds the inspection validity. |
| Failure end state | The verified report holds the tag "Chưa xác minh" in the inspection status field; the flow continues. |
| FRs covered | FR-03-02 |
| Business rules applied | Each portal is retried at most 3 times. |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Query inspection status by license plate and VIN, max 3 tries (FR-03-02-BE)")
    d1{"Portal returned data<br>within 3 tries?"}
    s2("Insert inspection validity in the report (FR-03-02-BE)")
    o1["Inspection status [Have data]"]
    s3("Insert tag 'Chưa xác minh' in the inspection status field (FR-03-02-BE)")
    o2["Inspection status [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph VIP["Vehicle Inspection Portal"]
    p1("Return inspection validity")
  end
  start --> s1 --> p1 --> d1
  d1 -->|"[yes]"| s2 --> o1 --> m1
  d1 -->|"[no]"| s3 --> o2 --> m1
  m1 --> stop1
```

Reading notes:

- `p1` is the portal's answer. When the portal has no record or does not respond, the flow still reaches `d1`, which covers both cases and takes the [no] branch.
- The merge `m1` joins the two outcomes. In both cases the flow continues, so the sale request is never blocked by this check.
- The connector is the existing FR-01-10-INT. The updating banner (FR-03-02-FE) is drawn in AD-UC-3.01.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Query inspection status, max 3 tries | FR-03-02-BE |
| p1 | Action (external lane) | Return inspection validity | FR-03-02, FR-01-10-INT |
| d1 | Decision | Portal returned data within 3 tries? | FR-03-02 |
| s2 | Action | Insert inspection validity in the report | FR-03-02-BE |
| o1 | Object node | Inspection status [Have data] | FR-03-02 (state value) |
| s3 | Action | Insert tag "Chưa xác minh" | FR-03-02-BE |
| o2 | Object node | Inspection status [No data] | FR-03-02 (state value) |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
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
| 1 | [NEEDS CLARIFICATION: Function List gives FR-03-02 priority Should, while the activity index lists UC-3.02 as Must.] | No | Draw the diagram (index priority Must). Align one of the two files. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | To check | | |
| Every decision has guards on all outgoing flows | Pass | | |
| Every fork has a matching join | Pass (no fork) | | |
| Every system action cites an FR | Pass | | |
| Every FR of UC-3.02 appears in the diagram | Pass (FR-03-02) | | |
| Lane names match the Context Diagram | To check | | |
