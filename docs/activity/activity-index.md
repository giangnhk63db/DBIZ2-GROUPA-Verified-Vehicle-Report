# Activity Diagram Index: Verified Vehicle Report

One row per use case in the Use Case inventory. Every use case appears, even when it needs no diagram, so a reader can see that the decision was made on purpose.

## 1. **Input checks**

| \# | Finding | Source to fix | Action | Owner | Status |
| ----- | ----- | ----- | ----- | ----- | ----- |
| 1 | Check verified mileage plausibility & Mileage plausible are missing in the feature list | W1 | Add features in feature list | Nguyễn Hương Giang | Done |
| 2 | The \[No data\] guard has no counterpart in sequence Figure 16, which only has the alt “Any API gateway fails / All checks succeed”. Add a branch to the sequence? | Sequence Diagram | Add an alt for “portal answers without a record” to the sequence | Vũ Hương Ly | Done |
| 3 | AD-UC-1.05 (file check, XML/OCR, review and manual entry, confirmation, 4 fields, BR-RET-03 retry, Error API popup) has no counterpart in sequence S-02 v2 | Sequence Diagram, W1, traceability | Redraw S-02 v3 from AD-UC-1.05 (S-2.01 to S-2.45); rewrite EARS and L3 of FR-01-05 to FR-01-07; renumber list of messages and traceability | Đinh Thu Thảo  | Done |
| 4 | The 4 fields sent to the Electronic Invoice Portal differ between documents (invoice symbol, 3 fields, 4 fields) | Context Diagram, glossary, W1 | Fix the 4 fields of AD-UC-1.05: seller tax code, invoice number, total amount, invoice date (flow-17, glossary, FR-01-06, FR-01-07) | Đinh Thu Thảo | Done |
| 5 | AD-UC-1.06 relies on a background sync of charging sessions and a per-model configuration that no FR covers; FR-01-08 EARS has no cache, retry or minimum-session rule | W1 | Add FR-01-08-INT2 and FR-01-08-BE2, rewrite EARS of FR-01-08; update S-03 message list (S-3.01 to S-3.18) and traceability | Đinh Thu Thảo | Done |

## 2. **Use cases**

Rule used in this course: draw an activity diagram for every Must use case that has at least one decision, more than one lane, or a time trigger. A use case that is a single display step gets “not needed” and a one-line reason. A use case has at most one diagram, and one diagram never covers two use cases.

| Use case | Name | Feature | Priority | Activity diagram | Status | Reason if not needed |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| UC-1.01 | Enter VIN to initialize Report  | F-01  | Must | AD-UC-1.01.md  | Review |  |
| UC-1.02 | View Vehicle Identification | F-01 | Must |  | Review | Pure read-only data retrieval flow. The system fetches data via VETC API and displays information directly on the screen without branching logic or complex exception handling.  |
| UC-1.03 | View verified Minimum Mileage | F-01 | Must | AD-UC-1.03.md | Review |  |
| UC-1.04 | View Maintenance & Repair History in Carpla Service | F-01 | Must |  | Review | The function focuses purely on fetching maintenance history data from the Carpla Service system and displaying it in a timeline format, without triggering decision branches or complex business errors  |
| UC-1.05 | Upload External Maintenance & Repair Invoices  | F-01 | Should | AD-UC-1.05 | Review | Priority is Should (W1 FR-01-05), but the diagram is kept: the flow has several decisions, three lanes and an automatic retry. |
| UC-1.06 | View Battery State of Health (SoH)  | F-01 | Could | AD-UC-1.06 | Review | Priority is Could (W1 FR-01-08), but the diagram is kept: the flow has a cache decision, three lanes and an automatic retry. |
| UC-1.07 | Refresh Legal Status  | F-01 | Must | AD-UC-1.07 | Review |  |
| UC-1.08 | View Inspection Status  | F-01 | Must |  | Review | Only involves a single display step; the complex retrieval logic is already covered by UC-1.07.  |
| UC-1.09 | View Unpaid Traffic Fine Status  | F-01 | Must |  | Review | Only involves a single display step; the complex retrieval logic is already covered by UC-1.07.  |
| UC-1.10 | View Mortgage Status  | F-01 | Must |  | Review | Only involves a single display step; the complex retrieval logic is already covered by UC-1.07.  |
| UC-2.01 | View Market Price | F-02 | Must |  | Review | Only one actor is involved, with no parallel flows. |
| UC-2.02 | View 12-Week Price Trend Chart | F-02 | Must |  | Review | A simple timeline diagram. |
| UC-2.03 | Check Verified Mileage Plausibility | F-02 | Must |  | Review | There is only one condition.  |
| UC-2.04 | Calculate Weekly Market Price | F-02 | Must | AD-UC-2.04 | Review |  |
| UC-2.05 | Sync Listings from Partner Marketplaces | F-02 | Must | AD-UC-2.05 | Review |  |
| UC-2.06 | Sync 180-Day Listing History | F-02 | Must |  | Review | A straightforward flow, no branching conditions. |
| UC-2.07 | Normalize and Clean Listings | F-02 | Must | AD-UC-2.07 | Review |  |
| UC-2.08 | Select Comparable Vehicles | F-02 | Must  | AD-UC-2.08 | Review |  |
| UC-2.09 | Calculate Market Price and Confidence | F-02 | Must | AD-UC-2.09 | Review |  |
| UC-2.10 | Backfill 12-Week Price History | F-02 | Must | AD-UC-2.10 | Review |  |
| UC-3.01 | Submit Sale Request | F-03 | Must | AD-UC-3.01 | Review |  |
| UC-3.02 | Update Inspection Status | F-03 | Should | AD-UC-3.02 | Review |  |
| UC-3.03 | Update Unpaid Traffic Fine Status | F-03 | Should | AD-UC-3.03 | Review |  |
| UC-3.04 | Update Mortgage Status | F-03 | Should | AD-UC-3.04 | Review |  |
| UC-3.05 | Package & Forward Verified Report and Market Price to Carpla Staff | F-03 | Must | AD-UC-3.05 | Review |  |
| UC-3.06 | Review Verified Vehicle Report | F-03 | Must | AD-UC-3.06 | Review | |
| UC-3.07 | Send Preliminary Quote to Car Owner | F-03 | Should |  | Review | Priority is Should, so the course rule does not require a diagram. The validation, "already quoted", retry and push notification branches are already described clearly in sequence S-09 and FR-03-08. |
| UC-3.08 | View Preliminary Quote | F-03 | Should |  | Review | Priority is Should, so the course rule does not require a diagram. The screen is read-only; the waiting, success popup and error branches are already described in sequence S-09 and FR-03-10.  |

Object state lists collected from all diagrams (copy into the data model in DBIZ3):

| Object | States | Activity Diagram |
| ----- | ----- | ----- |
| Verified Vehicle Report | Initialized, Validating, Completed, Outdated, Refreshing, Updated, Expired | AD-UC-1.01, AD-UC-1.07 |
| Toll Transaction Data | Initial, Requested, Retrieved, Parsed, Calculated, Failed | AD-UC-1.03 |
| History View | Initial, Loading, Displayed, Error | AD-UC-1.03 |
| Invoice File | Uploaded, Stored, Parsed, Verified, Archived, Rejected | AD-UC-1.05 |
| Maintenance Timeline | Initial, Consolidated, Pending Update, Updated, Synced | AD-UC-1.05 |
| Charging Data | Initial, Requested, Retrieved, Validated, Processed, Failed | AD-UC-1.06 |
| Battery Health Report | Initial, Loading, Computed, Displayed, Empty, Error | AD-UC-1.06 |
| Consolidated Legal Record | Empty, Outdated, Refreshing, Aggregated, Partially Aggregated | AD-UC-1.07 |
| External Portal Query (Inspection / Fine / Secured Transaction) | Pending, Sent, Responded, Timeout, Error | AD-UC-1.07 |
| Weekly Price Record | API\_FAILED, INSUFFICIENT\_DATA, saved, saved with back-calculation flag \[final state names to be fixed in the data model\] | AD-UC-2.04, AD-UC-2.07 to AD-UC-2.10 |
| Status returned by Market Price Service (S-05) | OK, Calculating, Error API, INSUFFICIENT\_DATA, previous record | AD-UC-2.07 to AD-UC-2.10 |
| Listing | cleaned, excluded | AD-UC-2.07 |
| Comparison level | Level 0, Level 1, Level 2 | AD-UC-2.08 |
| Confidence | Low, Medium, High (stored); Thấp, Trung bình, Cao (shown) | AD-UC-2.09, AD-UC-2.10 |
| Screen state of S-F02-01 | Default, Empty, Loading, Error (API), Success | AD-UC-2.10 |
| Sale request submission | Created, Sending, Sent | AD-UC-3.01 |
| Inspection status | Have data, No data | AD-UC-3.02 |
| Unpaid fines | Have data, No data | AD-UC-3.03 |
| Mortgage status | Have data (mortgaged or not mortgaged), No data | AD-UC-3.04 |
| Package forwarded | Forwarding, Forwarded, Unable to forward | AD-UC-3.05 |
| Market price | Have data, No data | AD-UC-3.05 |
| Sale request (status in the list) | Chờ báo giá, Đã gửi báo giá | AD-UC-3.06 |
