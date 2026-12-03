# Activity Diagram: AD-UC-3.06 Review Verified Vehicle Report

| Field | Value |
|---|---|
| AD ID | AD-UC-3.06 |
| Use case | UC-3.06 Review Verified Vehicle Report |
| Feature | F-03 Sale Request |
| Primary actor | Carpla Staff |
| Lanes | Carpla Staff · Carpla CRM |
| Inputs (L3-L5) | Context Diagram (Carpla Staff, Carpla CRM) · Use Case Diagram v3 · Sequence: S-10 v3 · W1 rows FR-03-06, FR-03-07 |
| Trigger | The staff member opens the sale request list in Carpla CRM |
| Preconditions | The staff member is signed in to Carpla CRM. |
| Success end state | The staff member has seen the declared information, the verified vehicle report and the market price of one request, and has formed a preliminary price. |
| Failure end state | No report is displayed: the list is empty or cannot be loaded and the staff member closes the popup. |
| FRs covered | FR-03-06, FR-03-07 |
| Business rules applied | The list is loaded at most 3 times, 5 seconds apart. Missing or unverified fields display "Chưa xác minh". |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph CS["Carpla Staff"]
    start@{ shape: sm-circ }
    a1("Open the sale request list (S-F03-02)")
    a2("Choose Retry or Close (FR-03-06-FE)")
    a3("Select a request from the list")
    a4("Evaluate the preliminary price from the report")
    stop1@{ shape: fr-circ }
    stop2@{ shape: fr-circ }
  end
  subgraph CRM["Carpla CRM"]
    m1{" "}
    d1{"List loaded within 3 tries?<br>(FR-03-06-BE)"}
    c2("Display error popup with Retry and Close (FR-03-06-FE)")
    d2{"Retry or Close?"}
    d3{"Any sale request exist?"}
    c3("Display empty message (FR-03-06-FE)")
    c4("Display the list, newest first, with owner name, VIN, model, desired price and status (FR-03-06-FE)")
    d4{"All fields present and verified?<br>(FR-03-07-BE)"}
    c6("Display missing fields as 'Chưa xác minh' with a banner (FR-03-07-FE)")
    c7("Display the report with complete fields (FR-03-07-FE)")
    m2{" "}
  end
  start --> a1 --> m1 --> d1
  d1 -->|"[no]"| c2 --> a2 --> d2
  d2 -->|"[Retry]"| m1
  d2 -->|"[Close]"| stop2
  d1 -->|"[yes]"| d3
  d3 -->|"[no]"| c3 --> stop2
  d3 -->|"[yes]"| c4 --> a3 --> d4
  d4 -->|"[no]"| c6 --> m2
  d4 -->|"[yes]"| c7 --> m2
  m2 --> a4 --> stop1
```

Reading notes:

- `m1` is a **merge**: the first load and the manual Retry both enter the decision `d1` through it. Loading the data is part of the display step, so there is no separate read action: the load (max 3 tries, 5 seconds apart) is checked in `d1`, and the package of the selected request is checked in `d4`. `m2` merges the two ways of displaying the report before the staff evaluate the price.
- Evaluating the price (`a4`) is the staff member's own judgment, so it has no FR trace. Sending the quote is UC-3.07 and is not part of this diagram.
- "Empty list" and "Close" both end in the failure state because no report can be reviewed.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| d1 | Decision | List loaded within 3 tries? | FR-03-06, FR-03-06-BE |
| c2 | Action | Display error popup with Retry and Close | FR-03-06-FE |
| d2 | Decision | Retry or Close? | FR-03-06-FE |
| d3 | Decision | Any sale request exist? | FR-03-06 |
| c3 | Action | Display empty message | FR-03-06-FE |
| c4 | Action | Display the list, newest first | FR-03-06-FE |
| d4 | Decision | All fields present and verified? | FR-03-07, FR-03-07-BE |
| c6 | Action | Display missing fields as "Chưa xác minh" | FR-03-07-FE |
| c7 | Action | Display the report with complete fields | FR-03-07-FE |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] → d2 [Retry] | the list cannot be loaded in 3 tries | the staff member taps Retry | the system loads the list again |
| d1 [no] → d2 [Close] | the list cannot be loaded in 3 tries | the staff member taps Close | the popup closes and no list is displayed |
| d1 [yes] → d3 [no] | the CRM holds no sale request | the staff member opens the list | an empty message is displayed |
| d1 [yes] → d3 [yes] | the CRM holds several requests | the staff member opens the list | the requests are displayed newest first with owner name, VIN, model, desired price and status |
| d4 [no] | the inspection status of the request is "Chưa xác minh" | the staff member selects the request | that field displays "Chưa xác minh" and the report is displayed with a banner |
| d4 [yes] | the package of the request is complete | the staff member selects the request | the report is displayed with complete fields |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Sale request (status in the list) | Chờ báo giá, Đã gửi báo giá (displayed only) | Chờ báo giá, Đã gửi báo giá |

## 5. Screens touched

| Staff action | Screen ID |
|---|---|
| Open the list, Choose Retry or Close, Select a request | S-F03-02 |
| Display the report | S-F03-03 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: sequence S-10 has no branch for an empty list or a list loading error, but FR-03-06 does.] | No | Drawn as in FR-03-06. Add the two branches to S-10. |
| 2 | [NEEDS CLARIFICATION: sequence S-10 displays "Chưa xác minh" only for missing fields; the "package complete" branch of FR-03-07 is not drawn.] | No | Drawn as in FR-03-07. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | To check | | |
| Every decision has guards on all outgoing flows | Pass | | |
| Every fork has a matching join | Pass (no fork) | | |
| Every system action cites an FR | Pass | | |
| Every FR of UC-3.06 appears in the diagram | Pass (FR-03-06, FR-03-07) | | |
| Lane names match the Context Diagram | To check | | |
