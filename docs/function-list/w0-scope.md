# W0 Scope: Verified Vehicle Report

Lesson 5 (Function List workshop, block W0). Inputs: [CVCA](/docs/context/cvca.md), [Context Diagram](docs/context/context-diagram.md), [Use Case Diagram](/docs/use-case).

## Table 1. Use case inventory

| Use case ID | Use case name | Primary actor | Assigned feature | Login required |
|---|---|---|---|---|
| UC-1.01 | Enter VIN to initialize Report | Car Owner | F-01 | Yes |
| UC-1.02 | View Vehicle Identification | Car Owner | F-01 | Yes |
| UC-1.03 | View Verified Minimum Mileage | Car Owner | F-01 | Yes |
| UC-1.04 | View Maintenance & Repair History in Carpla Service | Car Owner | F-01 | Yes |
| UC-1.05 | Upload External Maintenance & Repair Invoices | Car Owner | F-01 | Yes |
| UC-1.06 | View Battery State of Health (SoH) | Car Owner | F-01 | Yes |
| UC-1.07 | Refresh Legal Status | Car Owner | F-01 | Yes |
| UC-1.08 | View Inspection Status | Car Owner | F-01 | Yes |
| UC-1.09 | View Unpaid Traffic Fine Status | Car Owner | F-01 | Yes |
| UC-1.10 | View Mortgage Status | Car Owner | F-01 | Yes |
| UC-2.01 | View Market Price | Car Owner | F-02 | Yes |
| UC-2.02 | View 12-Week Price Trend Chart | Car Owner | F-02 |Yes |
| UC-2.03 | Check Verified Mileage Plausibility | Weekly timer | F-02 |No|
| UC-2.04 | Calculate Weekly Market Price | Weekly timer | F-02 |No |
| UC-2.05 | Sync Listings from Partner Marketplaces | Weekly timer | F-02 |No |
| UC-2.06 | Sync 180-Day Listing History | Weekly timer | F-02 |No |
| UC-2.07 | Normalize and Clean Listings | Weekly timer | F-02 | No|
| UC-2.08 | Select Comparable Vehicles | Weekly timer | F-02 | No|
| UC-2.09 | Calculate Market Price and Confidence | Weekly timer | F-02 |No |
| UC-2.10 | Backfill 12-Week Price History | Car Owner | F-02 | No|
| UC-3.01 | Submit Sale Request | Car Owner | F-03 | Yes |
| UC-3.02 | Update Inspection Status | Car Owner | F-03 |No|
| UC-3.03 | Update Unpaid Traffic Fine Status | Car Owner | F-03 |No|
| UC-3.04 | Update Mortgage Status | Car Owner | F-03 |No|
| UC-3.05 | Package and Forward Verified Vehicle Report and Market Price to Carpla Staff | Car Owner | F-03 |No|
| UC-3.06 | Review Verified Vehicle Report | Carpla Staff | F-03 |Yes (staff login)|
| UC-3.07 | Send Preliminary Quote to Car Owner | Carpla Staff | F-03 |Yes (staff login)|
| UC-3.08 | View Preliminary Quote | Car Owner | F-03 |Yes|

Use cases listed: 28. All assigned.

## Table 2. Feature list (flows into W1)

| Feature ID | Feature name (business noun) | Scope in one sentence | Primary actors served | Owner | Use cases covered |
|---|---|---|---|---|---|
| F-01 | Verified Vehicle Identification & Status | A car owner creates a vehicle profile from its VIN and builds a verified record of identity, repair invoices and legal status. | Car Owner | Đinh Thu Thảo, Nguyễn Danh Quang | UC-1.01, UC-1.02, UC-1.03, UC-1.04, UC-1.05, UC-1.06, UC-1.07, UC-1.08, UC-1.09, UC-1.10 |
| F-02 | Market Price | Every week the system collects partner-marketplace listings and shows the car owner a market price with a 12-week price chart. | Car Owner, Weekly Timer | Vũ Hương Ly, Nguyễn Hà Phương | UC-2.01, UC-2.02, UC-2.03, UC-2.04, UC-2.05, UC-2.06, UC-2.07, UC-2.08, UC-2.09, UC-2.10 |
| F-03 | Sale Request & Preliminary Quote | The owner asks to sell; the system re-checks legal status and sends the verified report including vehicle identification, status and market price to Carpla staff, who return a preliminary quote. | Car Owner, Carpla Staff | Nguyễn Hương Giang | UC-3.01, UC-3.02, UC-3.03, UC-3.04, UC-3.05, UC-3.06, UC-3.07, UC-3.08 |

Feature count: 3 (allowed 3 to 6): PASS.

## Table 3. Won't-have (recorded, never dropped silently)

| Excluded from scope | How it surfaced | Reason for exclusion |
|---|---|---|
| Sale Alert when there is good notifications from market based on market price | Not on the diagrams | This feature did not match with insight of car owner. Car owner only want to sell when they have available need. |
| Maintainance Alert | Not on the diagrams | This feature did not create much profit for Carpla. Defining the exact number of km car has driven is too difficult. If car owner has to enter it manually regularly, it creates more trouble for car owner rather than value. |

## Table 4. Data functions

| Data group | ILF / EIF | Why | Function points |
|---|---|---|---|
| Verified vehicle report | ILF | The system directly creates, stores, and updates verified vehicle digital records and passport status linked to registered car owners in its internal database. | 10 |
| Uploaded maintenance invoice | ILF | The system stores and manages external invoice files, extracted line items, and confirmed repair timeline entries uploaded by car owners. | 10 |
| Market listing | EIF | Read only reference dataset crawled or synced from partner car sales marketplaces, utilized strictly by valuation algorithms without TASCO Mobility maintaining original postings. | 7 |
| Weekly market price | ILF | The system calculates, records, and maintains weekly market price snapshots and 12 week historical price tracking curves within its own database. | 10 |
| Sale request and preliminary quote | ILF | The system stores transaction requests initiated by owners, Carpla staff evaluation notes, and issued preliminary quotation records. | 10 |
| VETC vehicle data | EIF | Read only reference data queried via API from the VETC system to verify license plates, engine numbers, and minimum passage odometer readings. | 7 |
| Carpla Service records | EIF | Read only official maintenance and repair service history retrieved directly via API from the external Carpla Service CRM system. | 7 |
| Electronic invoice portal data | EIF | Read only authentication records queried from the General Department of Taxation electronic invoice portal to verify invoice legitimacy. | 7 |
| EV charging station data | EIF | Read only charging session data and logs retrieved from the electric vehicle charging stations (TASCO and partner stations, through the same interface) to calculate battery state of health. | 7 |
| Vehicle inspection data | EIF | Read only technical compliance and certification dates queried on demand from the National Vehicle Inspection Portal. | 7 |
| Traffic fine data | EIF | Read only traffic violation records and penalty status queried directly from the Traffic Police Department portal. | 7 |
| Secured transaction registry data | EIF | Read only legal encumbrance and bank mortgage status queried on demand from the National Secured Transaction Registry Portal. | 7 |
| Partner marketplace listings | EIF | Read only external listing feeds synced periodically from designated partner car portals for market pricing comparison. | 7 |
| **Total data-function points** | | | **103** |

The data group names are the names Screen Specs use as data sources (Lesson 8).

## Table 5. Business rules

| BR | Rule | Use case |
|---|---|---|
| BR-VFVR-01 | A VIN must have exactly 17 alphanumeric characters and must not contain the letters I, O or Q; otherwise the system rejects it and shows a format error. | UC-1.01 |
| BR-RET-01 | When a call to VETC fails or times out, the system retries up to 3 times (4 attempts in total), then stops, logs the error and notifies the user. | UC-1.03 |
| BR-DIST-01 | Verified minimum mileage is the sum of the distances between consecutive toll stations in time order; a turnaround counts both segments, and a duplicate scan at the same station counts 0. | UC-1.03 |
| BR-FILE-01 | Only .pdf, .xml, .jpg and .png files within the size limit (e.g. 10 MB) are accepted; other files are rejected at validation. | UC-1.05 |
| BR-OCR-01 | The system extracts the seller tax code, invoice number, total amount and invoice date by parsing or OCR; if all four fields are extracted in a valid format, the owner reviews, edits if needed and confirms them; if the file is unreadable or any field is missing or invalid, the file is not rejected and the owner fills in the missing fields or chooses another file. The owner must provide all four fields before confirming. Edits and manual entries do not skip BR-INV-01. | UC-1.05 |
| BR-INV-01 | An invoice is valid only if the tax code exists, the details match, and the invoice is not cancelled or replaced on the Electronic Invoice Portal. | UC-1.05 |
| BR-RET-03 | When the verification call to the Electronic Invoice Portal fails (no response within 5 seconds, server error or unreadable response), the system retries up to 3 times, 2 seconds apart (4 attempts in total), with the same confirmed invoice information; during the retries the invoice is neither accepted nor rejected. If all attempts fail, the system stops, logs the error, keeps the confirmed information and shows an error popup with "Thử lại" and "Đóng". An invalid status returned by the Portal is a valid response, not a failure, and is never retried. | UC-1.05 |
| BR-RET-02 | When charging data cannot be retrieved, the system retries up to 3 times (4 attempts in total), then stops, logs the error and notifies the user. | UC-1.06 |
| BR-SOH-01 | SoH grade: Good if SoH ≥ 80%; Average if 65% ≤ SoH < 80%; Low if SoH < 65%. | UC-1.06 |
| BR-SOH-02 | SoH is calculated only with at least 3 valid charging sessions in the standard voltage window; otherwise the screen shows the Empty state. | UC-1.06 |
| BR-SOH-03 | SoH is rounded to a whole number using Round Half Up (91.5% → 92%). | UC-1.06 |
| BR-SOH-04 | When the owner opens the screen, SoH is recalculated only if no result exists yet, a new valid charging session has been synced since the last calculation, or 30 days have passed since the last calculation; otherwise the cached result is shown without calling the charging stations. | UC-1.06 |
| BR-SOH-05 | The success popup appears only when SoH is newly calculated. | UC-1.06 |
| BR-SOH-06 | The voltage window V1 to V2 and the new-battery charging time are configured per vehicle model, not hard-coded; a charging session is valid only if it was made at a connected charging station, its log covers the whole V1 to V2 window without interruption, and its data is complete; if the model has no configured window or reference, SoH is not calculated and the Empty state is shown. | UC-1.06 |
| BR-REF-01 | When refreshing legal status, the system queries the Inspection, Traffic Fine and Secured Transaction portals in parallel. | UC-1.07 |
| BR-ERR-01 | If one portal fails or times out, the system logs the error, skips it and still shows the data from the other portals. | UC-1.07 |
| BR-MIL-01 | A price is calculated only if verified minimum mileage ÷ max(car age, 1) ≥ 2,000 km/year (configurable); otherwise INSUFFICIENT_DATA. | UC-2.04 |
| BR-COM-01 | A price is calculated only if at least 30 comparable listings remain after outlier removal and widening up to Level 2; otherwise INSUFFICIENT_DATA. | UC-2.04 |
| BR-RET-04 | When a marketplace sync fails, the system retries up to 3 times, 6 hours apart, then stops for that marketplace and logs an ERROR with the HTTP status. | UC-2.05 |
| BR-PRI-01 | Requests to marketplaces contain only the vehicle make and model; VIN, plate and owner information are never sent. | UC-2.05 |
| BR-PRC-01 | Prices are rounded to the nearest million VND. | UC-2.09 |
| BR-CONF-01 | Confidence: High = Level 0 and all sources available; Medium = Level 1 or one marketplace missing that week; Low = Level 2. | UC-2.09 |
| BR-ODO-01 | The declared mileage must not be more than 20% below the verified minimum mileage; otherwise the system rejects the request and creates no sale request. | UC-3.01 |
| BR-RET-05 | When creating the sale request, querying a legal status portal, forwarding the package, reading the list or sending the quote fails, the system tries up to 3 attempts in total (including the first), 5 seconds apart, then shows an error popup with Retry and Close (portal queries: insert "Chưa xác minh" and continue). | UC-3.01 to UC-3.08 |
| BR-QUO-01 | A preliminary quote needs a lowest and a highest price, both digits only and greater than 0, with lowest not greater than highest. A request that already has a quote cannot be quoted again. | UC-3.07 |
| BR-LEG-01 | A legal status field without a record or response is shown as "Chưa xác minh"; it never blocks the sale request. | UC-3.02 to UC-3.04, UC-3.06 |
