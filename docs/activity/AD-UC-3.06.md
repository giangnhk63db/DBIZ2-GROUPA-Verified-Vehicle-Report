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
| Failure end state | No report is shown: the list is empty or cannot be read and the staff member closes the popup. |
| FRs covered | FR-03-06, FR-03-07 |
| Business rules applied | The list is read at most 3 times, 5 seconds apart. Missing or unverified fields show "Chưa xác minh". |
| Version / status | v2.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

```mermaid
swimlane-beta TB
  subgraph CS["Carpla Staff"]
    start@{ shape: sm-circ }
    a1("Open the sale request list (S-F03-02)")
    a2("Read error popup and choose Retry or Close (FR-03-06-FE)")
    a3("Select a request from the list")
    a4("Evaluate the preliminary price from the report")
    stop1@{ shape: fr-circ }
    stop2@{ shape: fr-circ }
  end
  subgraph CRM["Carpla CRM"]
    m1{" "}
    c1("Read the sale requests, newest first, max 3 tries (FR-03-06-BE)")
    d1{"List read within 3 tries?"}
    c2("Show error popup with Retry and Close (FR-03-06-FE)")
    d2{"Retry or Close?"}
    d3{"Any sale request?"}
    c3("Show empty message (FR-03-06-FE)")
    c4("Show the list with owner name, VIN, model, desired price and status (FR-03-06-FE)")
    c5("Read the package of the selected request (FR-03-07-BE)")
    d4{"All fields present and verified?"}
    c6("Show missing fields as 'Chưa xác minh' with a banner (FR-03-07-FE)")
    c7("Show the report with complete fields (FR-03-07-FE)")
    m2{" "}
  end
  start --> a1 --> m1 --> c1 --> d1
  d1 -->|"[no]"| c2 --> a2 --> d2
  d2 -->|"[Retry]"| m1
  d2 -->|"[Close]"| stop2
  d1 -->|"[yes]"| d3
  d3 -->|"[no]"| c3 --> stop2
  d3 -->|"[yes]"| c4 --> a3 --> c5 --> d4
  d4 -->|"[no]"| c6 --> m2
  d4 -->|"[yes]"| c7 --> m2
  m2 --> a4 --> stop1
```

Reading notes:

- `m1` is a **merge**: the first read and the manual Retry both enter the read action through it. `m2` merges the two ways of showing the report before the staff evaluate the price.
- Evaluating the price (`a4`) is the staff member's own judgment, so it has no FR trace. Sending the quote is UC-3.07 and is not part of this diagram.
- "Empty list" and "Close" both end in the failure state because no report can be reviewed.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| c1 | Action | Read the sale requests, newest first, max 3 tries | FR-03-06-BE |
| d1 | Decision | List read within 3 tries? | FR-03-06 |
| c2 | Action | Show error popup with Retry and Close | FR-03-06-FE |
| d2 | Decision | Retry or Close? | FR-03-06-FE |
| d3 | Decision | Any sale request? | FR-03-06 |
| c3 | Action | Show empty message | FR-03-06-FE |
| c4 | Action | Show the list | FR-03-06-FE |
| c5 | Action | Read the package of the selected request | FR-03-07-BE |
| d4 | Decision | All fields present and verified? | FR-03-07 |
| c6 | Action | Show missing fields as "Chưa xác minh" | FR-03-07-FE |
| c7 | Action | Show the report with complete fields | FR-03-07-FE |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] → d2 [Retry] | the list cannot be read in 3 tries | the staff member taps Retry | the system reads the list again |
| d1 [no] → d2 [Close] | the list cannot be read in 3 tries | the staff member taps Close | the popup closes and no list is shown |
| d1 [yes] → d3 [no] | the CRM holds no sale request | the staff member opens the list | an empty message is shown |
| d1 [yes] → d3 [yes] | the CRM holds several requests | the staff member opens the list | the requests are shown newest first with owner name, VIN, model, desired price and status |
| d4 [no] | the inspection status of the request is "Chưa xác minh" | the staff member selects the request | that field shows "Chưa xác minh" and the report is shown with a banner |
| d4 [yes] | the package of the request is complete | the staff member selects the request | the report is shown with complete fields |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Sale request (status in the list) | Chờ báo giá, Đã gửi báo giá (displayed only) | Chờ báo giá, Đã gửi báo giá |

## 5. Screens touched

| Staff action | Screen ID |
|---|---|
| Open the list, Read error popup, Select a request | S-F03-02 |
| See the report | S-F03-03 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: sequence S-10 has no branch for an empty list or a list read error, but FR-03-06 does.] | No | Drawn as in FR-03-06. Add the two branches to S-10. |
| 2 | [NEEDS CLARIFICATION: sequence S-10 shows "Chưa xác minh" only for missing fields; the "package complete" branch of FR-03-07 is not drawn.] | No | Drawn as in FR-03-07. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | To check | | |
| Every decision has guards on all outgoing flows | Pass | | |
| Every fork has a matching join | Pass (no fork) | | |
| Every system action cites an FR | Pass | | |
| Every FR of UC-3.06 appears in the diagram | Pass (FR-03-06, FR-03-07) | | |
| Lane names match the Context Diagram | To check | | |
