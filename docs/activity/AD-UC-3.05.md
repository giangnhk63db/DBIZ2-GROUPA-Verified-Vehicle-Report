# Activity Diagram: AD-UC-3.05 Package & Forward Verified Vehicle Report and Market Price to Carpla Staff

| Field | Value |
|---|---|
| AD ID | AD-UC-3.05 |
| Use case | UC-3.05 Package & Forward Verified Vehicle Report and Market Price to Carpla Staff |
| Feature | F-03 Sale Request |
| Primary actor | TASCO Mobility System (the Car Owner sees the result) |
| Lanes | Car Owner · TASCO Mobility System · Carpla CRM |
| Inputs (L3-L5) | Context Diagram v2 (Car Owner, Carpla CRM) · Use Case Diagram v3 · Sequence: S-08 v3 · W1 rows FR-03-05 |
| Trigger | The legal status updates (UC-3.02, UC-3.03, UC-3.04) have finished |
| Preconditions | The sale request exists and the verified report holds the three legal status fields (data or "Chưa xác minh"). |
| Success end state | Carpla CRM holds the package of the request; the car owner sees the success popup. |
| Failure end state | The package is not forwarded; the car owner sees the error popup and closes it. |
| FRs covered | FR-03-05 (FR-03-05-FE, FR-03-05-BE, FR-03-05-INT) |
| Business rules applied | Forwarding is tried at up to 3 attempts in total, 5 seconds apart. A missing market price is marked unavailable, it does not stop the package. |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph CO["Car Owner"]
    a2("Choose Retry or Close (FR-03-05-FE)")
    d4{"Retry or Close?"}
    stop1@{ shape: fr-circ }
    stop2@{ shape: fr-circ }
  end
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    d1{"Latest market price exists?"}
    s1("Mark the price as unavailable (FR-03-05-BE)")
    m1{" "}
    s2("Bundle owner name, mileage, desired price, phone number, verified report and market price (FR-03-05-BE)")
    o1["Package [Forwarding]"]
    m2{" "}
    s3("Forward the package to Carpla CRM, max 3 tries, 5 seconds apart (FR-03-05-INT)")
    d2{"Carpla CRM acknowledged?"}
    o2["Package [Forwarded]"]
    a1("Display success popup, request submitted (FR-03-05-FE)")
    d3{"Tried 3 times?"}
    o3["Package [Unable to forward]"]
    s4("Display error popup with Retry and Close (FR-03-05-FE)")
  end
  subgraph CRM["Carpla CRM"]
    c1("Store the package in the sale request list, status 'Chờ báo giá' (FR-03-05-INT)")
  end
  start --> d1
  d1 -->|"[no]"| s1 --> m1
  d1 -->|"[yes]"| m1
  m1 --> s2 --> o1 --> m2 --> s3 --> d2
  d2 -->|"[yes]"| c1 --> o2 --> a1 --> stop1
  d2 -->|"[no]"| d3
  d3 -->|"[no]"| m2
  d3 -->|"[yes]"| o3 --> s4 --> a2 --> d4
  d4 -->|"[Retry]"| m2
  d4 -->|"[Close]"| stop2
```

Reading notes:

- `m1` merges the two market price outcomes. `m2` is the merge in front of the forward action: the first attempt, the automatic retry after 5 seconds and the manual Retry all enter through it.
- The 5-second wait between tries is part of the action `s3`, not a separate node. Automatic attempts stop after 3 tries (`d3`). Manual Retry starts a new round of up to 3 tries.
- "Close" in the error popup ends the flow without forwarding. How the package is sent later is an open question below.
- Closing the success popup opens S-F03-04 (see section 5).

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| d1 | Decision | Latest market price exists? | FR-03-05 |
| s1 | Action | Mark the price as unavailable | FR-03-05-BE |
| s2 | Action | Bundle the package | FR-03-05-BE |
| o1 | Object node | Package [Forwarding] | FR-03-05 (state value) |
| s3 | Action | Forward the package to Carpla CRM, max 3 tries, 5 seconds apart | FR-03-05-INT |
| d2 | Decision | Carpla CRM acknowledged? | FR-03-05-INT |
| c1 | Action (external lane) | Store the package, status "Chờ báo giá" | FR-03-05-INT, FR-03-06 |
| o2 | Object node | Package [Forwarded] | FR-03-05 (state value) |
| d3 | Decision | Tried 3 times? | FR-03-05-INT |
| o3 | Object node | Package [Unable to forward] | FR-03-05 (state value) |
| s4 | Action | Display error popup with Retry and Close | FR-03-05-FE |
| a1 | Action | Display success popup, request submitted | FR-03-05-FE |
| a2 | Action | Choose Retry or Close | FR-03-05-FE |
| d4 | Decision | Retry or Close? | FR-03-05-FE |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] | no market price exists for the car | the package is bundled | the price is marked unavailable and the package is still forwarded |
| d1 [yes] | a market price exists | the package is bundled | the package contains the latest market price |
| d2 [yes] | Carpla CRM is available | the package is forwarded | the CRM stores it with status "Chờ báo giá" and the car owner sees the success popup |
| d2 [no] → d3 [no] | the CRM does not answer on the first try | 5 seconds pass | the system tries again |
| d3 [yes] | the CRM does not answer in 3 tries | the third try fails | the car owner sees the error popup with Retry and Close |
| d4 [Retry] | the error popup is displayed | the car owner taps Retry | the system forwards the package again |
| d4 [Close] | the error popup is displayed | the car owner taps Close | the popup closes and the package is not forwarded |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Package forwarded | Forwarding, Forwarded, Unable to forward | Forwarding, Forwarded, Unable to forward |
| Market price | No data (marked unavailable), Have data | No data, Have data |

## 5. Screens touched

| Action | Screen ID |
|---|---|
| Display success popup, Display error popup, Choose Retry or Close | S-F03-01 (success and error popup) |
| Close the success popup | S-F03-01, then opens S-F03-04 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: after the car owner taps Close on the error popup, does the sale request stay in the system and is the package forwarded later?] | No | The sale request stays Created; the package is not forwarded until the car owner retries. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every decision has guards on all outgoing flows | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every fork has a matching join | Pass (no fork) | Nguyễn Hương Giang | 2026-12-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every FR of UC-3.05 appears in the diagram | Pass (FR-03-05) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
