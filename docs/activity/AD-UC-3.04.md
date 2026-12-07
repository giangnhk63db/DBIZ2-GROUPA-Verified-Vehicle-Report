# Activity Diagram: AD-UC-3.04 Update Mortgage Status
 
| Field | Value |
|---|---|
| AD ID | AD-UC-3.04 |
| Use case | UC-3.04 Update Mortgage Status |
| Feature | F-03 Sale Request |
| Primary actor | TASCO Mobility System (triggered by UC-3.01) |
| Lanes | TASCO Mobility System · Secured Transaction Registry Portal |
| Inputs (L3-L5) | Context Diagram (Secured Transaction Registry Portal) · Use Case Diagram v3 · Sequence: S-08 v3 · W1 rows FR-03-04 |
| Trigger | A sale request has been created (UC-3.01). This check runs in parallel with UC-3.02 and UC-3.03. |
| Preconditions | The sale request exists in state Created. |
| Success end state | The verified report holds the mortgage status. |
| Failure end state | The verified report holds the tag "Chưa xác minh" in the mortgage status field; the flow continues. |
| FRs covered | FR-03-04 (FR-03-04-FE, FR-03-04-BE) |
| Business rules applied | BR-RET-05, BR-LEG-01 |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |
 
## 1. Diagram
 
```mermaid
swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Display updating banner and '—' mortgage badge on S-F03-01 (FR-03-04-FE)")
    s2("Query mortgage status by VIN, max 3 attempts (FR-03-04-BE)")
    d1{"Portal returned data<br>within 3 attempts?"}
    s3("Insert mortgage status in the report (FR-03-04-BE)")
    o1["Mortgage status [Have data]"]
    s4("Insert tag 'Chưa xác minh' in the mortgage status field (FR-03-04-BE)")
    o2["Mortgage status [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph STR["Secured Transaction Registry Portal"]
    p1("Return mortgage status")
  end
  start --> s1 --> s2 --> p1 --> d1
  d1 -->|"[yes]"| s3 --> o1 --> m1
  d1 -->|"[no]"| s4 --> o2 --> m1
  m1 --> stop1
```

Reading notes:
 
- `p1` is the portal's answer. When the portal has no record or does not respond, the flow still reaches `d1` and takes the [no] branch.
- "Have data" includes both answers of the portal: the vehicle is mortgaged, or the vehicle is not mortgaged. Only "no record" or "no response" is "No data".
- The merge `m1` joins the two outcomes. In both cases the flow continues, so the sale request is never blocked by this check.
- The connector is the existing FR-01-12-INT. `s1` displays the updating banner and the "—" mortgage badge (FR-03-04-FE). The banner is shared with AD-UC-3.02 and AD-UC-3.03 and stays while the three checks are running.
 
## 2. Node trace
 
| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Display updating banner and "—" mortgage badge | FR-03-04-FE |
| s2 | Action | Query mortgage status, max 3 attempts | FR-03-04-BE, BR-RET-05 |
| p1 | Action (external lane) | Return mortgage status | FR-03-04, FR-01-12-INT |
| d1 | Decision | Portal returned data within 3 attempts? | FR-03-04, BR-RET-05, BR-LEG-01 |
| s3 | Action | Insert mortgage status in the report | FR-03-04-BE |
| o1 | Object node | Mortgage status [Have data] | FR-03-04 (state value) |
| s4 | Action | Insert tag "Chưa xác minh" | FR-03-04-BE, BR-LEG-01 |
| o2 | Object node | Mortgage status [No data] | FR-03-04 (state value) |

| Rule ID | Description | Applied Node |
|---|---|---|
| BR-RET-05 | When querying the Secured Transaction Registry Portal fails, the system tries up to 3 attempts in total (including the first), 5 seconds apart. If all attempts fail, the system inserts "Chưa xác minh" and continues. | s2, d1 |
| BR-LEG-01 | A mortgage status field without a record or response is shown as "Chưa xác minh"; it never blocks the sale request. | d1, s4 |
 
## 3. Branches and acceptance tests
 
| Branch | Given | When | Then |
|---|---|---|---|
| s1 | the sale request has just been created | the legal status is being updated | the updating banner and the "—" mortgage badge are displayed on S-F03-01 |
| d1 [yes] | the registry answers that the vehicle is mortgaged | the sale request is created | the report displays the mortgage status "mortgaged" or "not mortgaged" |
| d1 [no] | the registry has no record, or does not respond in 3 attempts | the sale request is created | the report displays "Chưa xác minh" in the mortgage field and the flow continues |
 
## 4. Object states used
 
| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Mortgage status | Have data, No data | Have data, No data |
 
## 5. Screens touched
 
| Action | Screen ID |
|---|---|
| Result displayed as a legal badge while and after the update | S-F03-01 (updating state) |
| Result displayed to staff | S-F03-03 (see AD-UC-3.06) |
 
## 6. Open questions
 
| # | Question | Blocking? | Default applied |
|---|---|---|---|
| | None | No | - |
 
## 7. Verification log
 
| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every decision has guards on all outgoing flows | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every fork has a matching join | Pass (no fork) | Nguyễn Hương Giang | 2026-12-04 |
| Every system action cites an FR | Pass | Nguyễn Hương Giang | 2026-12-04 |
| Every FR of UC-3.04 appears in the diagram | Pass (FR-03-04-FE, FR-03-04-BE) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
