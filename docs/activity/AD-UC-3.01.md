# Activity Diagram: AD-UC-3.01 Submit Sale Request

| Field | Value |
|---|---|
| AD ID | AD-UC-3.01 |
| Use case | UC-3.01 Submit Sale Request |
| Feature | F-03 Sale Request |
| Primary actor | Car Owner |
| Lanes | Car Owner · TASCO Mobility System |
| Inputs (L3-L5) | Context Diagram (Car Owner) · Use Case Diagram v3 · Sequence: S-08 v3 · W1 row FR-03-01 |
| Trigger | The car owner opens the sale request form S-F03-01 |
| Preconditions | The car owner is signed in and the vehicle report exists for the car. |
| Success end state | One `Sale request` in state `Created` exists; the legal status update and the packaging (UC-3.02 to UC-3.05) have been started. |
| Failure end state | No sale request is created; the car owner sees why (field error, mileage error or error popup) and can correct the input or close the popup. |
| FRs covered | FR-03-01 |
| Business rules applied | BR-ODO-01, BR-RET-05 |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph CO["Car Owner"]
    start@{ shape: sm-circ }
    a1("Open the sale request form (S-F03-01)")
    m1{" "}
    a2("Enter current mileage, desired price and phone number")
    a3("Tap Submit")
    a4("Choose Retry or Close (FR-03-01-FE)")
    d4{"Retry or Close?"}
    stop1@{ shape: fr-circ }
    stop2@{ shape: fr-circ }
  end
  subgraph SYS["TASCO Mobility System"]
    d1{"Input valid?"}
    s1("Display inline error, keep Submit disabled (FR-03-01-FE)")
    s2("Compare declared mileage with verified minimum mileage (FR-03-01-BE2)")
    d2{"Declared mileage more than<br>20% below verified minimum?"}
    s3("Display mileage error, send nothing (FR-03-01-BE2)")
    m2{" "}
    s4("Create sale request, max 3 tries, 5 seconds apart (FR-03-01-BE)")
    d3{"Sale request created?"}
    s5("Display error popup with Retry and Close (FR-03-01-FE)")
    o1["Sale request [Created]"]
  end
  start --> a1 --> m1 --> a2 --> d1
  d1 -->|"[no]"| s1 --> m1
  d1 -->|"[yes]"| a3 --> s2 --> d2
  d2 -->|"[yes]"| s3 --> m1
  d2 -->|"[no]"| m2 --> s4 --> d3
  d3 -->|"[yes]"| o1 --> stop1
  d3 -->|"[no]"| s5 --> a4 --> d4
  d4 -->|"[Retry]"| m2
  d4 -->|"[Close]"| stop2
```

Reading notes:

- `m1` is a **merge** node. Both error branches return to the data entry through the merge, not directly to the action `a2`.
- Valid input format means: every field filled; mileage digits only; desired price digits only and greater than 0; phone number exactly 10 digits, no space.
- This diagram ends when the sale request is created. The legal status update, the packaging and the forwarding are drawn in AD-UC-3.02 to AD-UC-3.05, which are triggered by this use case

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| d1 | Decision | Input valid? | FR-03-01-FE |
| s1 | Action | Display inline error, keep Submit disabled | FR-03-01-FE |
| s2 | Action | Compare declared mileage with verified minimum mileage | FR-03-01-BE2, BR-ODO-01 |
| d2 | Decision | Declared mileage more than 20% below verified minimum? | FR-03-01-BE2, BR-ODO-01 |
| s3 | Action | Display mileage error, send nothing | FR-03-01-BE2, BR-ODO-01 |
| s4 | Action | Create sale request, max 3 tries, 5 seconds apart | FR-03-01-BE, BR-RET-05 |
| d3 | Decision | Sale request created? | FR-03-01-BE, BR-RET-05 |
| s5 | Action | Display error popup with Retry and Close | FR-03-01-FE, BR-RET-05 |
| a4 | Action | Choose Retry or Close | FR-03-01-FE |
| d4 | Decision | Retry or Close? | FR-03-01-FE, BR-RET-05 |
| o1 | Object node | Sale request [Created] | FR-03-01-BE (state value) |

| Rule ID | Description | Applied Node |
| :--- | :--- | :--- |
| BR-ODO-01 | The declared mileage must not be more than 20% below the verified minimum mileage; otherwise the system rejects the request and creates no sale request. | s2, d2, s3 |
| BR-RET-05 | When creating the sale request fails, the system tries up to 3 attempts in total (including the first), 5 seconds apart, then shows an error popup with Retry and Close. | s4, d3, s5, d4 |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] | the phone number has 9 digits | the car owner enters it | an inline error is displayed, Submit stays disabled and nothing is sent |
| d1 [yes] → d2 [yes] | the verified minimum mileage is 50.000 km | the car owner declares 39.000 km and taps Submit | no sale request is created and a mileage error is displayed |
| d1 [yes] → d2 [no] | the verified minimum mileage is 50.000 km and all fields are valid | the car owner declares 45.500 km and taps Submit | one sale request in state Created exists |
| d3 [no] → d4 [Retry] | the sale request cannot be created after 3 tries (5 seconds apart) | the car owner taps Retry | the system tries to create the sale request again |
| d3 [no] → d4 [Close] | the sale request cannot be created after 3 tries (5 seconds apart) | the car owner taps Close | the popup closes and no sale request is created |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Sale request submission | Created | Created, Sending, Sent |

## 5. Screens touched

| Car owner action | Screen ID |
|---|---|
| Open the form, Enter data, Tap Submit | S-F03-01 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
|  | None | No | - |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every decision has guards on all outgoing flows | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every fork has a matching join | Pass (no fork) | Nguyễn Hương Giang | 2026-12-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every FR of UC-3.01 appears in the diagram | Pass (FR-03-01) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
