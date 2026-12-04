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
| Business rules applied | Each portal is queried up to 3 attempts in total |
| Version / status | v3.0 · Review |
| Author | Nguyễn Hương Giang |

## 1. Diagram

swimlane-beta TB
  subgraph SYS["TASCO Mobility System"]
    start@{ shape: sm-circ }
    s1("Query mortgage status by VIN, max 3 attempts (FR-03-04-BE)")
    d1{"Portal returned data<br>within 3 attempts?"}
    s2("Insert mortgage status in the report (FR-03-04-BE)")
    o1["Mortgage status [Have data]"]
    s3("Insert tag 'Chưa xác minh' in the mortgage status field (FR-03-04-BE)")
    o2["Mortgage status [No data]"]
    m1{" "}
    stop1@{ shape: fr-circ }
  end
  subgraph STR["Secured Transaction Registry Portal"]
    p1("Return mortgage status")
  end
  start --> s1 --> p1 --> d1
  d1 -->|"[yes]"| s2 --> o1 --> m1
  d1 -->|"[no]"| s3 --> o2 --> m1
  m1 --> stop1

Reading notes:

- `p1` is the portal's answer. When the portal has no record or does not respond, the flow still reaches `d1` and takes the [no] branch.
- The merge `m1` joins two outcomes. In every case the flow continues, so the sale request is never blocked by this check.
- The connector is the existing FR-01-12-INT. The updating banner and the "—" badge (FR-03-04-FE) are drawn in AD-UC-3.02.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Query mortgage status, max 3 tries | FR-03-04-BE |
| p1 | Action (external lane) | Return mortgage status | FR-03-04, FR-01-12-INT |
| d1 | Decision | Portal returned data within 3 tries? | FR-03-04 |
| d2 | Decision | Vehicle is mortgaged? | FR-03-04 |
| s2 | Action | Attach red flag with credit institution | FR-03-04-BE |
| o1 | Object node | Mortgage status [Mortgaged] | FR-03-04 (state value) |
| s3 | Action | Indicate no outstanding mortgage | FR-03-04-BE |
| o2 | Object node | Mortgage status [No mortgage] | FR-03-04 (state value) |
| s4 | Action | Insert tag "Chưa xác minh" | FR-03-04-BE |
| o3 | Object node | Mortgage status [No data] | FR-03-04 (state value) |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [yes] | the Secured Transaction Registry Portal has record, and respond in 3 tries | the sale request is created | the report indicates no outstanding mortgage |
| d1 [no] | the Secured Transaction Registry Portal has no record, or does not respond in 3 tries | the sale request is created | the report displays "Chưa xác minh" in the mortgage field and the flow continues |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Mortgage status | Mortgaged, No mortgage, No data | No mortgage, Mortgaged, No data |

## 5. Screens touched

| Action | Screen ID |
|---|---|
| Result displayed as a legal badge while and after the update | S-F03-01 (updating state) |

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
| Every FR of UC-3.04 appears in the diagram | Pass (FR-03-04) | Nguyễn Hương Giang | 2026-12-04 |
| Lane names match the Context Diagram | Pass | Nguyễn Hương Giang | 2026-12-04 |
