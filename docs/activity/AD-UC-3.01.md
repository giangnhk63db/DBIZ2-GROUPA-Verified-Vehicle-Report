# Activity Diagram: AD-UC-3.01 Submit Sale Request

| Field | Value |
|---|---|
| AD ID | AD-UC-3.01 |
| Use case | UC-3.01 Submit Sale Request |
| Feature | F-03 Sale Request |
| Primary actor | Car Owner |
| Lanes | Car Owner · TASCO Mobility System |
| Inputs (L3-L5) | Context Diagram (Car Owner) · Use Case Diagram v3 · Sequence: S-09 v3 · W1 row FR-03-01 |
| Trigger | The car owner opens the sale request form S-F03-01 |
| Preconditions | The car owner is signed in and the vehicle report exists for the car. |
| Success end state | One `Sale request` in state `Created` exists; the legal status update and the packaging (UC-3.02 to UC-3.05) have been started. |
| Failure end state | No sale request is created; the car owner sees why and can correct the input. |
| FRs covered | FR-03-01 (FR-03-02-FE for the updating banner) |
| Business rules applied | Declared mileage must not be more than 20% below the verified minimum mileage (FR-03-01-BE2) |
| Version / status | v1.0 · Review |
| Author | (team member) |

## 1. Diagram

Notation follows the DBIZ2 activity profile. Rendered with `swimlane-beta`, which needs Mermaid 11.16 or later.

```mermaid
swimlane-beta TB
  subgraph CO["Car Owner"]
    start@{ shape: sm-circ }
    a1("Open the sale request form (S-F03-01)")
    m1{" "}
    a2("Enter current mileage, desired price and phone number")
    a3("Tap Submit")
    stop1@{ shape: fr-circ }
  end
  subgraph SYS["TASCO Mobility System"]
    d1{"Input valid?"}
    s1("Display inline error, keep Submit disabled (FR-03-01-FE)")
    s2("Compare declared mileage with verified minimum mileage (FR-03-01-BE2)")
    d2{"Declared mileage more than<br>20% below verified minimum?"}
    s3("Display mileage error, send nothing (FR-03-01-BE2)")
    s4("Create sale request (FR-03-01-BE)")
    o1["Sale request [Created]"]
    s5("Display banner: updating legal status (FR-03-02-FE)")
    s6("Start legal status update and packaging, UC-3.02 to UC-3.05 (FR-03-01-BE)")
  end
  start --> a1 --> m1 --> a2 --> d1
  d1 -->|"[no]"| s1 --> m1
  d1 -->|"[yes]"| a3 --> s2 --> d2
  d2 -->|"[yes]"| s3 --> m1
  d2 -->|"[no]"| s4 --> o1 --> s5 --> s6 --> stop1
```

Reading notes:

- `m1` is a **merge** node. Both error branches return to the data entry through the merge, not directly to the action `a2`.
- Valid input means: every field filled; mileage digits only; desired price digits only and greater than 0; phone number exactly 10 digits, no space.
- The legal status update, the packaging and the forwarding are drawn in their own diagrams (AD-UC-3.02 to AD-UC-3.05). This diagram ends when they have been started.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| d1 | Decision | Input valid? | FR-03-01 (format rules) |
| s1 | Action | Display inline error, keep Submit disabled | FR-03-01-FE |
| s2 | Action | Compare declared mileage with verified minimum mileage | FR-03-01-BE2 |
| d2 | Decision | Declared mileage more than 20% below verified minimum? | FR-03-01-BE2 |
| s3 | Action | Display mileage error, send nothing | FR-03-01-BE2 |
| s4 | Action | Create sale request | FR-03-01-BE |
| o1 | Object node | Sale request [Created] | FR-03-01-BE (state value) |
| s5 | Action | Display banner: updating legal status | FR-03-02-FE |
| s6 | Action | Start legal status update and packaging | FR-03-01-BE |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] | the phone number has 9 digits | the car owner enters it | an inline error is displayed, Submit stays disabled and nothing is sent |
| d1 [yes] → d2 [yes] | the verified minimum mileage is 50.000 km | the car owner declares 39.000 km and taps Submit | no sale request is created and a mileage error is displayed |
| d1 [yes] → d2 [no] | the verified minimum mileage is 50.000 km and all fields are valid | the car owner declares 45.500 km and taps Submit | one sale request in state Created exists and the updating banner is displayed |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Sale request submission | Created | Created, Sending, Sent |

## 5. Screens touched

| Car owner action | Screen ID |
|---|---|
| Open the form, Enter data, Tap Submit | S-F03-01 |
| Display the updating banner | S-F03-01 (updating state) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: FR-03-01 says an error popup is displayed when the request "cannot be created", but sequence S-09 has no failure branch for "Create sale request".] | No | Not drawn. Only the forwarding failure is drawn (AD-UC-3.05). |
| 2 | [NEEDS CLARIFICATION: after the mileage error, can the car owner edit and submit again?] | No | Yes: the form stays editable. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | To check | | |
| Every decision has guards on all outgoing flows | Pass | | |
| Every fork has a matching join | Pass (no fork) | | |
| Every system action cites an FR | Pass | | |
| Every FR of UC-3.01 appears in the diagram | Pass (FR-03-01) | | |
| Lane names match the Context Diagram | To check | | |
