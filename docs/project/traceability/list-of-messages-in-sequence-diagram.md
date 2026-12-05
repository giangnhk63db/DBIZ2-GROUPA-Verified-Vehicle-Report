# List of messages in sequence diagrams: Verified Vehicle Report

| SEQ: S-X.Y | No. - Name | Message |From | To | Note |
|---|---|---|---|---|---|
| SEQ: S-1.01 | 01 - Vehicle Report | Select Create Verified Vehicle Report | Car Owner | TASCO Mobility System |  |
| SEQ: S-1.02 | 01 - Vehicle Report | Enter 17-character VIN | Car Owner | TASCO Mobility System |  |
| SEQ: S-1.03 | 01 - Vehicle Report | Initialize digital vehicle profile | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-1.04 | 01 - Vehicle Report | Vehicle profile created | TASCO Mobility System | Car Owner |  |
| SEQ: S-1.05 | 01 - Vehicle Report | Open Vehicle Identification | Car Owner | TASCO Mobility System |  |
| SEQ: S-1.06 | 01 - Vehicle Report | Query core vehicle identity data | TASCO Mobility System | VETC |  |
| SEQ: S-1.07 | 01 - Vehicle Report | Return identity data | VETC | TASCO Mobility System |  |
| SEQ: S-1.08 | 01 - Vehicle Report | Display verified identification | TASCO Mobility System | Car Owner |  |
| SEQ: S-1.09 | 01 - Vehicle Report | Request vehicle mileage | Car Owner | TASCO Mobility System |  |
| SEQ: S-1.10 | 01 - Vehicle Report | Retrieve logged mileage records | TASCO Mobility System | VETC |  |
| SEQ: S-1.11 | 01 - Vehicle Report | Return mileage records | VETC | TASCO Mobility System |  |
| SEQ: S-1.12 | 01 - Vehicle Report | Display verified minimum ODO | TASCO Mobility System | Car Owner |  |
| SEQ: S-2.01 | 02 - Maintenance & Repair History and Upload External Invoice | Select "Xem tất cả", S-F01-04 opens | Car Owner | TASCO Mobility System | UC-1.04 |
| SEQ: S-2.02 | 02 - Maintenance & Repair History and Upload External Invoice | Display Loading state | TASCO Mobility System | Car Owner | UC-1.04 |
| SEQ: S-2.03 | 02 - Maintenance & Repair History and Upload External Invoice | Fetch official service and repair records | TASCO Mobility System | Carpla Service | loop up to 4 attempts |
| SEQ: S-2.04 | 02 - Maintenance & Repair History and Upload External Invoice | Return records, or timeout, or error | Carpla Service | TASCO Mobility System |  |
| SEQ: S-2.05 | 02 - Maintenance & Repair History and Upload External Invoice | Wait 2 seconds, then retry | TASCO Mobility System | TASCO Mobility System | [failed, retries below 3] |
| SEQ: S-2.06 | 02 - Maintenance & Repair History and Upload External Invoice | Merge Carpla Service records with verified external invoices | TASCO Mobility System | TASCO Mobility System | [records returned] |
| SEQ: S-2.07 | 02 - Maintenance & Repair History and Upload External Invoice | Display consolidated maintenance timeline | TASCO Mobility System | Car Owner | [at least one record] |
| SEQ: S-2.08 | 02 - Maintenance & Repair History and Upload External Invoice | Display Empty state | TASCO Mobility System | Car Owner | [no record] |
| SEQ: S-2.09 | 02 - Maintenance & Repair History and Upload External Invoice | Display error popup "Không tải được lịch sử" | TASCO Mobility System | Car Owner | [failed after 4 attempts] |
| SEQ: S-2.10 | 02 - Maintenance & Repair History and Upload External Invoice | Close popup | Car Owner | TASCO Mobility System | [Đóng] |
| SEQ: S-2.11 | 02 - Maintenance & Repair History and Upload External Invoice | Retry, new cycle | Car Owner | TASCO Mobility System | [Thử lại] |
| SEQ: S-2.12 | 02 - Maintenance & Repair History and Upload External Invoice | Tap "Tải hóa đơn lên", sheet opens | Car Owner | TASCO Mobility System | UC-1.05 |
| SEQ: S-2.13 | 02 - Maintenance & Repair History and Upload External Invoice | Choose a file, or take a photo | Car Owner | TASCO Mobility System | loop m1 |
| SEQ: S-2.14 | 02 - Maintenance & Repair History and Upload External Invoice | Check file type and size | TASCO Mobility System | TASCO Mobility System | BR-FILE-01 |
| SEQ: S-2.15 | 02 - Maintenance & Repair History and Upload External Invoice | Show Error validate FE inline error | TASCO Mobility System | Car Owner | [file invalid] |
| SEQ: S-2.16 | 02 - Maintenance & Repair History and Upload External Invoice | Choose another file | Car Owner | TASCO Mobility System | [Chọn tệp khác / Remove file] |
| SEQ: S-2.17 | 02 - Maintenance & Repair History and Upload External Invoice | Close sheet | Car Owner | TASCO Mobility System | [close] |
| SEQ: S-2.18 | 02 - Maintenance & Repair History and Upload External Invoice | Show Loading state with upload progress | TASCO Mobility System | Car Owner | [file valid] |
| SEQ: S-2.19 | 02 - Maintenance & Repair History and Upload External Invoice | Store uploaded file | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-2.20 | 02 - Maintenance & Repair History and Upload External Invoice | Detect real file type | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-2.21 | 02 - Maintenance & Repair History and Upload External Invoice | Parse XML tags directly | TASCO Mobility System | TASCO Mobility System | [XML] |
| SEQ: S-2.22 | 02 - Maintenance & Repair History and Upload External Invoice | Extract PDF text, or preprocess image and run OCR | TASCO Mobility System | TASCO Mobility System | [PDF or image] |
| SEQ: S-2.23 | 02 - Maintenance & Repair History and Upload External Invoice | Extract and normalize the 4 fields | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-2.24 | 02 - Maintenance & Repair History and Upload External Invoice | Show Review state | TASCO Mobility System | Car Owner | [all 4 fields valid] |
| SEQ: S-2.25 | 02 - Maintenance & Repair History and Upload External Invoice | Check or edit the 4 fields, confirm | Car Owner | TASCO Mobility System | [confirm] |
| SEQ: S-2.26 | 02 - Maintenance & Repair History and Upload External Invoice | Chụp lại, discard the read result | Car Owner | TASCO Mobility System | [retake] |
| SEQ: S-2.27 | 02 - Maintenance & Repair History and Upload External Invoice | Show OCR incomplete state | TASCO Mobility System | Car Owner | [field missing or invalid] |
| SEQ: S-2.28 | 02 - Maintenance & Repair History and Upload External Invoice | Fill in the missing fields, confirm | Car Owner | TASCO Mobility System | [enter manually] |
| SEQ: S-2.29 | 02 - Maintenance & Repair History and Upload External Invoice | Choose another file | Car Owner | TASCO Mobility System | [Chọn tệp khác] |
| SEQ: S-2.30 | 02 - Maintenance & Repair History and Upload External Invoice | Show Loading API state | TASCO Mobility System | Car Owner | [confirmed] |
| SEQ: S-2.31 | 02 - Maintenance & Repair History and Upload External Invoice | Verify seller tax code, invoice number, total amount, invoice date | TASCO Mobility System | Electronic Invoice Portal | loop up to 4 attempts |
| SEQ: S-2.32 | 02 - Maintenance & Repair History and Upload External Invoice | Authenticity result, or timeout, or error | Electronic Invoice Portal | TASCO Mobility System |  |
| SEQ: S-2.33 | 02 - Maintenance & Repair History and Upload External Invoice | Wait 2 seconds, then retry | TASCO Mobility System | TASCO Mobility System | [API failed, retries below 3] |
| SEQ: S-2.34 | 02 - Maintenance & Repair History and Upload External Invoice | Merge invoice into vehicle history | TASCO Mobility System | TASCO Mobility System | [invoice valid] |
| SEQ: S-2.35 | 02 - Maintenance & Repair History and Upload External Invoice | Show Success popup with invoice summary | TASCO Mobility System | Car Owner | [invoice valid] |
| SEQ: S-2.36 | 02 - Maintenance & Repair History and Upload External Invoice | Close success popup | Car Owner | TASCO Mobility System | [invoice valid] |
| SEQ: S-2.37 | 02 - Maintenance & Repair History and Upload External Invoice | Display updated timeline with the "Đã xác thực" card | TASCO Mobility System | Car Owner | [invoice valid] |
| SEQ: S-2.38 | 02 - Maintenance & Repair History and Upload External Invoice | Reject invoice | TASCO Mobility System | TASCO Mobility System | [invoice invalid] |
| SEQ: S-2.39 | 02 - Maintenance & Repair History and Upload External Invoice | Show popup "Hóa đơn không tồn tại" | TASCO Mobility System | Car Owner | [invoice invalid] |
| SEQ: S-2.40 | 02 - Maintenance & Repair History and Upload External Invoice | Close popup | Car Owner | TASCO Mobility System | [Đóng] |
| SEQ: S-2.41 | 02 - Maintenance & Repair History and Upload External Invoice | Choose another file | Car Owner | TASCO Mobility System | [Chọn tệp khác] |
| SEQ: S-2.42 | 02 - Maintenance & Repair History and Upload External Invoice | Log error, keep confirmed info | TASCO Mobility System | TASCO Mobility System | [API failed after 4 attempts] |
| SEQ: S-2.43 | 02 - Maintenance & Repair History and Upload External Invoice | Show Error API popup "Không kiểm tra được hóa đơn" | TASCO Mobility System | Car Owner | [API failed after 4 attempts] |
| SEQ: S-2.44 | 02 - Maintenance & Repair History and Upload External Invoice | Close popup | Car Owner | TASCO Mobility System | [Đóng] |
| SEQ: S-2.45 | 02 - Maintenance & Repair History and Upload External Invoice | Retry, new cycle | Car Owner | TASCO Mobility System | [Thử lại] |
| SEQ: S-3.01 | 03 - View Battery State of Health | Select "Xem chi tiết" in "Sức khỏe pin" on S-F01-02, S-F01-04 opens | Car Owner | TASCO Mobility System |  |
| SEQ: S-3.02 | 03 - View Battery State of Health | Check stored sessions and stored result, recalculation needed? | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-3.03 | 03 - View Battery State of Health | Display cached SoH in Default state, no Loading, no popup | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.04 | 03 - View Battery State of Health | Display Loading state on S-F01-04 | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.05 | 03 - View Battery State of Health | Request charging session logs and battery metrics | TASCO Mobility System | Electric Vehicle Charging Stations |  |
| SEQ: S-3.06 | 03 - View Battery State of Health | Return logs and data, or timeout after 5 seconds, or error | Electric Vehicle Charging Stations | TASCO Mobility System |  |
| SEQ: S-3.07 | 03 - View Battery State of Health | Wait 2 seconds, then retry | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-3.08 | 03 - View Battery State of Health | Count valid sessions in the V1 to V2 window of the vehicle model | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-3.09 | 03 - View Battery State of Health | Calculate SoH, round Half Up, classify Tốt or Trung bình or Thấp, save result and date | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-3.10 | 03 - View Battery State of Health | Display SoH with success popup "Đã tính xong sức khỏe pin" | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.11 | 03 - View Battery State of Health | Close success popup with "Đóng" | Car Owner | TASCO Mobility System |  |
| SEQ: S-3.12 | 03 - View Battery State of Health | Display Default state with the new values | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.13 | 03 - View Battery State of Health | Display Empty state with insufficient data banner, no popup | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.14 | 03 - View Battery State of Health | Log error | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-3.15 | 03 - View Battery State of Health | Display error popup "Không kết nối được trạm sạc" with "Đóng" and "Thử lại" | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.16 | 03 - View Battery State of Health | Close popup | Car Owner | TASCO Mobility System |  |
| SEQ: S-3.17 | 03 - View Battery State of Health | Card keeps "—" in all values | TASCO Mobility System | Car Owner |  |
| SEQ: S-3.18 | 03 - View Battery State of Health | Retry, new cycle of up to 4 attempts starts | Car Owner | TASCO Mobility System |  |
| SEQ: S-4.01 | 04 - Refresh Legal Status | Click Refresh Legal Status | Car Owner | TASCO Mobility System |  |
| SEQ: S-4.02 | 04 - Refresh Legal Status | [par: UC-1.08] Send plate and VIN | TASCO Mobility System | Vehicle Inspection Portal |  |
| SEQ: S-4.03 | 04 - Refresh Legal Status | [par: UC-1.08] Registration and inspection validity | Vehicle Inspection Portal | TASCO Mobility System |  |
| SEQ: S-4.04 | 04 - Refresh Legal Status | [par: UC-1.09] Send plate | TASCO Mobility System | Traffic Fine Lookup Portal |  |
| SEQ: S-4.05 | 04 - Refresh Legal Status | [par: UC-1.09] Outstanding unpaid fines | Traffic Fine Lookup Portal | TASCO Mobility System |  |
| SEQ: S-4.06 | 04 - Refresh Legal Status | [par: UC-1.10] Send VIN | TASCO Mobility System | Secured Transaction Registry Portal |  |
| SEQ: S-4.07 | 04 - Refresh Legal Status | [par: UC-1.10] Mortgage status | Secured Transaction Registry Portal | TASCO Mobility System |  |
| SEQ: S-4.08 | 04 - Refresh Legal Status | Update Verified Vehicle Report | TASCO Mobility System | TASCO Mobility System |  |
| SEQ: S-4.09 | 04 - Refresh Legal Status | Display latest legal status | TASCO Mobility System | Car Owner |  |
| SEQ: S-5.01 | 05 - View Market Price and 12 Week Chart | Open the Market Price section | Car Owner | Verified Vehicle Report |  |
| SEQ: S-5.02 | 05 - View Market Price and 12 Week Chart | Request the vehicle’s market price | Verified Vehicle Report | Market Price Service |  |
| SEQ: S-5.03 | 05 - View Market Price and 12 Week Chart | Retrieve the latest weekly price record | Market Price Service | Weekly Price DB |  |
| SEQ: S-5.04 | 05 - View Market Price and 12 Week Chart | Return the weekly price record | Weekly Price DB | Market Price Service |  |
| SEQ: S-5.05 | 05 - View Market Price and 12 Week Chart | [Status OK] Median price, P25-P75, trend, confidence level, listing count, update date, minimum verified mileage | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-5.06 | 05 - View Market Price and 12 Week Chart | [Status OK] Display the price, the label “Asking Prices for Similar Vehicles”, and a trend arrow with the percentage change | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.07 | 05 - View Market Price and 12 Week Chart | [Status OK] Display a note that actual mileage may be higher, which could result in a lower price | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.08 | 05 - View Market Price and 12 Week Chart | [Status OK] Display a disclaimer that the reference price is based on asking prices and is not Carpla’s purchase price | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.09 | 05 - View Market Price and 12 Week Chart | [Status OK – Electric Vehicle] Display a note that the price has not been adjusted for battery SoH | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.10 | 05 - View Market Price and 12 Week Chart | [INSUFFICIENT_DATA] Return status INSUFFICIENT_DATA | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-5.11 | 05 - View Market Price and 12 Week Chart | [INSUFFICIENT_DATA] Display “Insufficient data to calculate the market price” (or insufficient verified mileage notice) | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.12 | 05 - View Market Price and 12 Week Chart | [New model, no listings] Return status “Calculating” | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-5.13 | 05 - View Market Price and 12 Week Chart | [New model, no listings] Display “Calculating Price” | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.14 | 05 - View Market Price and 12 Week Chart | [Latest sync failed on all marketplaces] Return the previous price record | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-5.15 | 05 - View Market Price and 12 Week Chart | [Latest sync failed on all marketplaces] Display the previous record with the label “Last Updated: dd/mm” | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.16 | 05 - View Market Price and 12 Week Chart | Request median prices for the latest 12 weeks | Verified Vehicle Report | Market Price Service |  |
| SEQ: S-5.17 | 05 - View Market Price and 12 Week Chart | Query 12 weekly records | Market Price Service | Weekly Price DB |  |
| SEQ: S-5.18 | 05 - View Market Price and 12 Week Chart | Return the list of records | Weekly Price DB | Market Price Service |  |
| SEQ: S-5.19 | 05 - View Market Price and 12 Week Chart | [Sufficient history] Return 12-week data | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-5.20 | 05 - View Market Price and 12 Week Chart | [Sufficient history] Render the chart, leave INSUFFICIENT_DATA weeks blank, label back-calculated data as “Estimated” | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.21 | 05 - View Market Price and 12 Week Chart | [Sufficient history] Display a chart note explaining market fluctuations and the impact of additional mileage driven | Verified Vehicle Report | Car Owner |  |
| SEQ: S-5.22 | 05 - View Market Price and 12 Week Chart | [Insufficient history] Display “No Historical Data Available” | Verified Vehicle Report | Car Owner |  |
| SEQ: S-6.01 | 06 - Calculate Weekly Market Price | Trigger weekly job at a fixed time | Weekly Timer | Market Price Service |  |
| SEQ: S-6.02 | 06 - Calculate Weekly Market Price | [par: Nextgen VN] Request incremental sync (make and model only) | Market Price Service | Nextgen VN |  |
| SEQ: S-6.03 | 06 - Calculate Weekly Market Price | [par: Nextgen VN - sync failed] Retry synchronization (up to 3 retries, 6 hours apart) | Market Price Service | Nextgen VN |  |
| SEQ: S-6.04 | 06 - Calculate Weekly Market Price | [par: Nextgen VN] Return new, price-updated, and removed listings | Nextgen VN | Market Price Service |  |
| SEQ: S-6.05 | 06 - Calculate Weekly Market Price | [par: Cho Tot] Request incremental sync (make and model only) | Market Price Service | Cho Tot |  |
| SEQ: S-6.06 | 06 - Calculate Weekly Market Price | [par: Cho Tot – sync failed] Retry synchronization (up to 3 retries, 6 hours apart) | Market Price Service | Cho Tot |  |
| SEQ: S-6.07 | 06 - Calculate Weekly Market Price | [par: Cho Tot] Return new, price-updated, and removed listings | Cho Tot | Market Price Service |  |
| SEQ: S-6.08 | 06 - Calculate Weekly Market Price | Store listings with source marketplace, original listing ID, posting date, removal date, and anonymized seller ID | Market Price Service | Listing Store |  |
| SEQ: S-6.09 | 06 - Calculate Weekly Market Price | Determine valid data sources for the current week | Market Price Service | Market Price Service |  |
| SEQ: S-6.10 | 06 - Calculate Weekly Market Price | [All syncs failed] Record status API_FAILED | Market Price Service | Weekly Price DB |  |
| SEQ: S-6.11 | 06 - Calculate Weekly Market Price | [≥1 sync succeeded] Retrieve listings for the vehicle model | Market Price Service | Listing Store |  |
| SEQ: S-6.12 | 06 - Calculate Weekly Market Price | Map make and model to the TASCO catalog, normalize prices to VND and mileage to km | Market Price Service | Market Price Service |  |
| SEQ: S-6.13 | 06 - Calculate Weekly Market Price | Retain listings active within the last 90 days | Market Price Service | Market Price Service |  |
| SEQ: S-6.14 | 06 - Calculate Weekly Market Price | Exclude listings with missing fields, zero prices, or negotiable prices | Market Price Service | Market Price Service |  |
| SEQ: S-6.15 | 06 - Calculate Weekly Market Price | Remove cross-marketplace duplicates and retain the most recent listing | Market Price Service | Market Price Service |  |
| SEQ: S-6.16 | 06 - Calculate Weekly Market Price | Retrieve minimum verified mileage and manufacturing year | Market Price Service | VETC |  |
| SEQ: S-6.17 | 06 - Calculate Weekly Market Price | Return minimum verified mileage and manufacturing year | VETC | Market Price Service |  |
| SEQ: S-6.18 | 06 - Calculate Weekly Market Price | Compare minimum verified mileage divided by vehicle age (minimum 1 year) against the configured threshold | Market Price Service | Market Price Service |  |
| SEQ: S-6.19 | 06 - Calculate Weekly Market Price | [Mileage below threshold] Record status INSUFFICIENT_DATA | Market Price Service | Weekly Price DB |  |
| SEQ: S-6.20 | 06 - Calculate Weekly Market Price | [Mileage plausible] Select Level 0 listings (year ±1, mileage ±20%, minimum mileage ±10,000 km) | Market Price Service | Market Price Service |  |
| SEQ: S-6.21 | 06 - Calculate Weekly Market Price | Remove price outliers outside Q1 - 1.5 x IQR to Q3 + 1.5 x IQR | Market Price Service | Market Price Service |  |
| SEQ: S-6.22 | 06 - Calculate Weekly Market Price | [<30 listings] Expand to Level 1 (year ±2) | Market Price Service | Market Price Service |  |
| SEQ: S-6.23 | 06 - Calculate Weekly Market Price | [<30 listings] Expand to Level 2 (mileage ±40%, minimum mileage ±20,000 km) | Market Price Service | Market Price Service |  |
| SEQ: S-6.24 | 06 - Calculate Weekly Market Price | [<30 listings after Level 2] Record status INSUFFICIENT_DATA | Market Price Service | Weekly Price DB |  |
| SEQ: S-6.25 | 06 - Calculate Weekly Market Price | [Sufficient sample] Calculate median and P25-P75, round to the nearest million VND | Market Price Service | Market Price Service |  |
| SEQ: S-6.26 | 06 - Calculate Weekly Market Price | [Sufficient sample] Assign confidence level: High, Medium, or Low | Market Price Service | Market Price Service |  |
| SEQ: S-6.27 | 06 - Calculate Weekly Market Price | [Sufficient sample] Save weekly price record | Market Price Service | Weekly Price DB |  |
| SEQ: S-7.01 | 07 - 12-week Backfill and 180-day Sync | Add a new vehicle | Car Owner | Verified Vehicle Report |  |
| SEQ: S-7.02 | 07 - 12-week Backfill and 180-day Sync | Trigger 12-week historical backfill | Verified Vehicle Report | Market Price Service |  |
| SEQ: S-7.03 | 07 - 12-week Backfill and 180-day Sync | Check whether the vehicle model already exists in the listing store | Market Price Service | Listing Store |  |
| SEQ: S-7.04 | 07 - 12-week Backfill and 180-day Sync | [Model not in store] Return status “Calculating Price” | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-7.05 | 07 - 12-week Backfill and 180-day Sync | [Model not in store] Display “Calculating Price” | Verified Vehicle Report | Car Owner |  |
| SEQ: S-7.06 | 07 - 12-week Backfill and 180-day Sync | [par: Nextgen VN] Request 180-day listing history for the vehicle model | Market Price Service | Nextgen VN |  |
| SEQ: S-7.07 | 07 - 12-week Backfill and 180-day Sync | [par: Nextgen VN] Return historical listings | Nextgen VN | Market Price Service |  |
| SEQ: S-7.08 | 07 - 12-week Backfill and 180-day Sync | [par: Cho Tot] Request 180-day listing history for the vehicle model | Market Price Service | Cho Tot |  |
| SEQ: S-7.09 | 07 - 12-week Backfill and 180-day Sync | [par: Cho Tot] Return historical listings | Cho Tot | Market Price Service |  |
| SEQ: S-7.10 | 07 - 12-week Backfill and 180-day Sync | Store retrieved listings | Market Price Service | Listing Store |  |
| SEQ: S-7.11 | 07 - 12-week Backfill and 180-day Sync | Retrieve minimum verified mileage as of the checkpoint (historical toll passage records) | Market Price Service | VETC |  |
| SEQ: S-7.12 | 07 - 12-week Backfill and 180-day Sync | Return mileage as of the checkpoint | VETC | Market Price Service |  |
| SEQ: S-7.13 | 07 - 12-week Backfill and 180-day Sync | [Mileage missing/implausible] Record INSUFFICIENT_DATA with the back-calculation flag | Market Price Service | Weekly Price DB |  |
| SEQ: S-7.14 | 07 - 12-week Backfill and 180-day Sync | [Valid mileage] Retrieve listings active at the checkpoint | Market Price Service | Listing Store |  |
| SEQ: S-7.15 | 07 - 12-week Backfill and 180-day Sync | Clean and standardize listings | Market Price Service | Market Price Service |  |
| SEQ: S-7.16 | 07 - 12-week Backfill and 180-day Sync | Select comparable vehicles | Market Price Service | Market Price Service |  |
| SEQ: S-7.17 | 07 - 12-week Backfill and 180-day Sync | [Insufficient sample] Record INSUFFICIENT_DATA with the back-calculation flag | Market Price Service | Weekly Price DB |  |
| SEQ: S-7.18 | 07 - 12-week Backfill and 180-day Sync | [Sufficient sample] Calculate price and confidence level | Market Price Service | Market Price Service |  |
| SEQ: S-7.19 | 07 - 12-week Backfill and 180-day Sync | [Sufficient sample] Save the price record with the back-calculation flag (displayed as “Estimated”) | Market Price Service | Weekly Price DB |  |
| SEQ: S-7.20 | 07 - 12-week Backfill and 180-day Sync | Backfill completed | Market Price Service | Verified Vehicle Report |  |
| SEQ: S-7.21 | 07 - 12-week Backfill and 180-day Sync | Display the market price and 12-week price trend chart | Verified Vehicle Report | Car Owner |  |
| SEQ: S-8.01 | 08 - Submit Sale Request | Enter current ODO, desired price and phone number | Car Owner | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.02 | 08 - Submit Sale Request | [Input not valid] Display FE validate error and keep Submit disabled | TASCO Mobility System | Car Owner | UC-3.01 |
| SEQ: S-8.03 | 08 - Submit Sale Request | [Input valid] Click Submit sale request | Car Owner | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.04 | 08 - Submit Sale Request | [Input valid] Validate declared ODO against verified minimum mileage | TASCO Mobility System | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.05 | 08 - Submit Sale Request | [Declared mileage is more than 20% below the verified minimum mileage] Display BE validate error, nothing is sent | TASCO Mobility System | Car Owner | UC-3.01 |
| SEQ: S-8.06 | 08 - Submit Sale Request | [Declared mileage valid] Create sale request (up to 3 attempts in total, 5 seconds apart) | TASCO Mobility System | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.07 | 08 - Submit Sale Request | [Sale request cannot be created after 3 attempts] Display error popup with Retry and Close | TASCO Mobility System | Car Owner | UC-3.01 |
| SEQ: S-8.08 | 08 - Submit Sale Request | [Car owner taps Retry] Tap Retry | Car Owner | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.09 | 08 - Submit Sale Request | [Car owner taps Retry] Create sale request again (up to 3 attempts in total, 5 seconds apart) | TASCO Mobility System | TASCO Mobility System | UC-3.01 |
| SEQ: S-8.10 | 08 - Submit Sale Request | [Sale request created] Display banner updating legal status (inspection, unpaid traffic fines, mortgage) | TASCO Mobility System | Car Owner | UC-3.01 |
| SEQ: S-8.11 | 08 - Submit Sale Request | [Sale request created] Query inspection status | TASCO Mobility System | Vehicle Inspection Portal | UC-3.02 |
| SEQ: S-8.12 | 08 - Submit Sale Request | [Portal returns data] Inspection validity | Vehicle Inspection Portal | TASCO Mobility System | UC-3.02 |
| SEQ: S-8.13 | 08 - Submit Sale Request | [Portal returns data] Insert inspection status in report | TASCO Mobility System | TASCO Mobility System | UC-3.02 |
| SEQ: S-8.14 | 08 - Submit Sale Request | [No record or no response] Insert tag "Chưa xác minh" in inspection status field in report | TASCO Mobility System | TASCO Mobility System | UC-3.02 |
| SEQ: S-8.15 | 08 - Submit Sale Request | [Sale request created] Query unpaid traffic fine status | TASCO Mobility System | Traffic Fine Lookup Portal | UC-3.03 |
| SEQ: S-8.16 | 08 - Submit Sale Request | [Portal returns data] Unpaid traffic fines | Traffic Fine Lookup Portal | TASCO Mobility System | UC-3.03 |
| SEQ: S-8.17 | 08 - Submit Sale Request | [Portal returns data] Insert unpaid traffic fines in report | TASCO Mobility System | TASCO Mobility System | UC-3.03 |
| SEQ: S-8.18 | 08 - Submit Sale Request | [No record or no response] Insert tag "Chưa xác minh" in unpaid traffic fine status field in report | TASCO Mobility System | TASCO Mobility System | UC-3.03 |
| SEQ: S-8.19 | 08 - Submit Sale Request | [Sale request created] Query mortgage status | TASCO Mobility System | Secured Transaction Registry Portal | UC-3.04 |
| SEQ: S-8.20 | 08 - Submit Sale Request | [Portal returns data] Mortgage status | Secured Transaction Registry Portal | TASCO Mobility System | UC-3.04 |
| SEQ: S-8.21 | 08 - Submit Sale Request | [Portal returns data] Insert mortgage status in report | TASCO Mobility System | TASCO Mobility System | UC-3.04 |
| SEQ: S-8.22 | 08 - Submit Sale Request | [No record or no response] Insert tag "Chưa xác minh" in mortgage status field in report | TASCO Mobility System | TASCO Mobility System | UC-3.04 |
| SEQ: S-8.23 | 08 - Submit Sale Request | [Sale request created] Retrieve latest market price | TASCO Mobility System | TASCO Mobility System | UC-3.05 |
| SEQ: S-8.24 | 08 - Submit Sale Request | [No market price exists] Mark the price as unavailable in market price field in report | TASCO Mobility System | TASCO Mobility System | UC-3.05 |
| SEQ: S-8.25 | 08 - Submit Sale Request | [Sale request created] Bundle owner name, current ODO, desired price, phone number, verified vehicle report and market price | TASCO Mobility System | TASCO Mobility System | UC-3.05 |
| SEQ: S-8.26 | 08 - Submit Sale Request | [Sale request created] Forward data package (up to 3 attempts in total, 5 seconds apart) | TASCO Mobility System | Carpla CRM | UC-3.05 |
| SEQ: S-8.27 | 08 - Submit Sale Request | [Forwarding fails after 3 attempts] Display error popup with Retry and Close | TASCO Mobility System | Car Owner | UC-3.05 |
| SEQ: S-8.28 | 08 - Submit Sale Request | [Car owner taps Retry] Tap Retry | Car Owner | TASCO Mobility System | UC-3.05 |
| SEQ: S-8.29 | 08 - Submit Sale Request | [Car owner taps Retry] Forward data package again (up to 3 attempts in total, 5 seconds apart) | TASCO Mobility System | Carpla CRM | UC-3.05 |
| SEQ: S-8.30 | 08 - Submit Sale Request | [Forwarded] Package stored with status "Chờ báo giá" | Carpla CRM | TASCO Mobility System | UC-3.05 |
| SEQ: S-8.31 | 08 - Submit Sale Request | [Forwarded] Display success popup, request submitted | TASCO Mobility System | Car Owner | UC-3.05 |
| SEQ: S-9.01 | 09 - Staff Review and Car Owner Preliminary Quote | Open sale request list | Carpla Staff | Carpla CRM | UC-3.06 |
| SEQ: S-9.02 | 09 - Staff Review and Car Owner Preliminary Quote | [Cannot load the list after max 3 attempts, 5 seconds apart] Display error popup with Retry and Close | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.03 | 09 - Staff Review and Car Owner Preliminary Quote | [Staff taps Retry] Tap Retry | Carpla Staff | Carpla CRM | UC-3.06 |
| SEQ: S-9.04 | 09 - Staff Review and Car Owner Preliminary Quote | [Staff taps Retry] Load the list again | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.05 | 09 - Staff Review and Car Owner Preliminary Quote | [No sale request] Display empty message | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.06 | 09 - Staff Review and Car Owner Preliminary Quote | [List loaded] Display list of requests, newest first, with owner name, VIN, vehicle model, desired price and status | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.07 | 09 - Staff Review and Car Owner Preliminary Quote | [List loaded] Select a request | Carpla Staff | Carpla CRM | UC-3.06 |
| SEQ: S-9.08 | 09 - Staff Review and Car Owner Preliminary Quote | [Package complete] Display car owner declared info (name of owner, phone, ODO, desired price), verified vehicle report (identification, condition, legal status) and market price with complete fields | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.09 | 09 - Staff Review and Car Owner Preliminary Quote | [Field missing or not verified] Display the same report, missing fields display "Chưa xác minh" with a banner | Carpla CRM | Carpla Staff | UC-3.06 |
| SEQ: S-9.10 | 09 - Staff Review and Car Owner Preliminary Quote | [List loaded] Evaluate preliminary price based on packaged report | Carpla Staff | Carpla Staff | UC-3.06 |
| SEQ: S-9.11 | 09 - Staff Review and Car Owner Preliminary Quote | [Request already quoted] Display read-only report and price quoted, no button to enter preliminary quote | Carpla CRM | Carpla Staff | UC-3.07 |
| SEQ: S-9.12 | 09 - Staff Review and Car Owner Preliminary Quote | [No quote yet] Input lowest price and highest price | Carpla Staff | Carpla CRM | UC-3.07 |
| SEQ: S-9.13 | 09 - Staff Review and Car Owner Preliminary Quote | [Input not valid] Display FE validate error, nothing is sent | Carpla CRM | Carpla Staff | UC-3.07 |
| SEQ: S-9.14 | 09 - Staff Review and Car Owner Preliminary Quote | [Input valid] Click Send quote | Carpla Staff | Carpla CRM | UC-3.07 |
| SEQ: S-9.15 | 09 - Staff Review and Car Owner Preliminary Quote | [Input valid] Store quote and set request status in request list to "Đã gửi báo giá" | Carpla CRM | Carpla CRM | UC-3.07 |
| SEQ: S-9.16 | 09 - Staff Review and Car Owner Preliminary Quote | [Input valid] Submit preliminary quote (after max 3 attempts, 5 seconds apart) | Carpla CRM | TASCO Mobility System | UC-3.07 |
| SEQ: S-9.17 | 09 - Staff Review and Car Owner Preliminary Quote | [Submit fails after max 3 retries] Display error popup with Retry and Close | Carpla CRM | Carpla Staff | UC-3.07 |
| SEQ: S-9.18 | 09 - Staff Review and Car Owner Preliminary Quote | [Staff taps Retry] Tap Retry | Carpla Staff | Carpla CRM | UC-3.07 |
| SEQ: S-9.19 | 09 - Staff Review and Car Owner Preliminary Quote | [Staff taps Retry] Submit preliminary quote again (after max 3 attempts, 5 seconds apart) | Carpla CRM | TASCO Mobility System | UC-3.07 |
| SEQ: S-9.20 | 09 - Staff Review and Car Owner Preliminary Quote | [Staff taps Close] Revert request status to "Chờ báo giá" | Carpla CRM | Carpla CRM | UC-3.07 |
| SEQ: S-9.21 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote received] Store quote | TASCO Mobility System | TASCO Mobility System | UC-3.07 |
| SEQ: S-9.22 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote received] Quote stored | TASCO Mobility System | Carpla CRM | UC-3.07 |
| SEQ: S-9.23 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote received] Display success popup, on close return to the list | Carpla CRM | Carpla Staff | UC-3.07 |
| SEQ: S-9.24 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote received] Push notification | TASCO Mobility System | Car Owner | UC-3.07 |
| SEQ: S-9.25 | 09 - Staff Review and Car Owner Preliminary Quote | Open app and tap Xem yêu cầu bán xe (or close the success popup of S-F03-01) | Car Owner | TASCO Mobility System | UC-3.08 |
| SEQ: S-9.26 | 09 - Staff Review and Car Owner Preliminary Quote | Display vehicle and sent request | TASCO Mobility System | Car Owner | UC-3.08 |
| SEQ: S-9.27 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote has been sent] Display price range, sent time and badge Đã có báo giá | TASCO Mobility System | Car Owner | UC-3.08 |
| SEQ: S-9.28 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote not sent yet] Display waiting banner and dash instead of the price | TASCO Mobility System | Car Owner | UC-3.08 |
| SEQ: S-9.29 | 09 - Staff Review and Car Owner Preliminary Quote | [Quote arrives while the car owner is on the screen] Display success popup Đã nhận báo giá | TASCO Mobility System | Car Owner | UC-3.08 |
| SEQ: S-9.30 | 09 - Staff Review and Car Owner Preliminary Quote | [System cannot read the quote after max 3 attempts, 5 seconds apart] Display error popup with Retry and Close | TASCO Mobility System | Car Owner | UC-3.08 |
