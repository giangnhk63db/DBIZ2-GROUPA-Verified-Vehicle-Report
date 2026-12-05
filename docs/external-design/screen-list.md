# Screen List: Verified Vehicle Report

Screen ID pattern: S-\<feature\>-\<nn\>, for example S-F01-02 is the second screen of feature F-01. Screens shared by every feature (sign in, settings) use S-F00-\<nn\>.

| Screen ID | Screen name | Actor | Feature | Shown when (purpose) | Entry points | Use cases / FRs served | Priority | Screen spec |
| :---: | :---: | :---: | :---: | ----- | ----- | ----- | :---: | ----- |
| S-F00-01 | Home | Car Owner | F-00 | Shown when the signed-in Car Owner is on the TASCO Mobility System home screen. Offers entry point "Tạo báo cáo xe" (Create Vehicle Report) to register a new vehicle or open an existing Verified vehicle report. | S-F00-00 (Sign In) | UC-1.01; FR-01-01-FE | Must | |
| S-F01-01 | Create Vehicle Report | Car Owner | F-01 | Shown after the Car Owner taps "Tạo báo cáo xe" (Create Vehicle Report) on S-F00-01. The Car Owner enters a 17-character VIN (BR-VFVR-01) to verify vehicle existence and initialize a new Verified vehicle report. A new vehicle enters the system exclusively through this screen. | S-F00-01 | UC-1.01; FR-01-01-FE, FR-01-01-BE | Must | screen-spec-S-F01-01.md |
| S-F01-02 | Vehicle Profile | Car Owner | F-01 | Shown after the VIN is accepted and the "Đã tạo báo cáo xe" confirmation popup on S-F01-01 is dismissed, and whenever the Car Owner opens an existing vehicle. The single scrolling screen displays vehicle identification (Thông tin định danh: VIN, model, paint color, license plate), verified status cards (Số km đã đi, Bảo dưỡng & sửa chữa, Sức khỏe pin (SoH) for EVs, Tình trạng pháp lý), and preliminary market price (Giá thị trường). | S-F01-01 (after "Đã tạo báo cáo xe" popup is closed); S-F00-01 (existing vehicle) | UC-1.01, UC-1.02, UC-1.03, UC-1.04, UC-1.05, UC-1.06, UC-1.07, UC-1.08, UC-1.09, UC-1.10; FR-01-01-FE, FR-01-02, FR-01-03-FE, FR-01-03-BE, FR-01-04-FE, FR-01-04-BE, FR-01-05-FE, FR-01-05-BE, FR-01-06-BE, FR-01-07-INT, FR-01-07-BE, FR-01-08-FE, FR-01-08-BE, FR-01-09-FE, FR-01-10-INT, FR-01-11-INT, FR-01-12-INT, FR-01-13-FE, FR-01-13-BE | Must | screen-spec-S-F01-02.md |
| S-F01-03 | Verified Minimum Mileage | Car Owner | F-01 | Shown when the car owner clicks “View details” in section “Minimum mileage” of S-F01-02. Displays the toll history timeline and the verified minimum mileage retrieved from VETC. If no passage record exists, it shows the “mileage unverified” status. | S-F01-02 (Section “Minimum mileage” | UC-1.03; FR-01-03-FE, FR-01-03-INT | Must | screen-spec-S-F01-03.md |
| S-F01-04 | Maintenance History | Car Owner | F-01 | Shown when the car owner clicks “View all” in section “Maintenance & repair history” of S-F01-02. Displays the full maintenance timeline from Carpla Service. The owner uploads an external invoice (PDF, XML or image) via the Upload invoice modal and sees the updated timeline. | S-F01-02 (section “Maintenance & repair history”) | UC-1.04, UC-1.05; FR-01-04-FE, FR-01-04-BE, FR-01-05-FE, FR-01-05-BE, FR-01-06-BE, FR-01-07-INT, FR-01-07-BE | Must | screen-spec-S-F01-04.md |
| S-F01-05 | Battery Health (SoH) | Car Owner | F-01 | Shown when the car owner of an electric vehicle clicks “Xem chi tiết” in the section “Sức khỏe pin” of S-F01-02. Displays the Battery State of Health (SoH) calculated from charging session history, recalculated only when needed (BR-SOH-04). If charging data is insufficient, it shows a warning banner (Empty state, not an error). | S-F01-02 (section “Sức khỏe pin”, electric vehicles only) | UC-1.06; FR-01-08-FE, FR-01-08-INT, FR-01-08-BE | Could | screen-spec-S-F01-05.md |
| S-F02-01 | Market Price & 12-Week Trend | Car Owner | F-02 | Shown when the car owner clicks “View trend” in section “Market data” of S-F01-02. Displays the latest weekly market price with its confidence level and the 12-week trend chart. Right after a new vehicle is added, it shows the “Calculating Price” message until the price history is ready. | S-F01-02 (“Market Price section”)  | UC-2.01, UC-2.02, UC-2.10; FR-02-09-FE, FR-02-09-BE, FR-02-10-FE, FR-02-10-BE | Must |  |
| S-F03-01 | Submit Sale Request | Car Owner | F-03 | Shown when the car owner taps the fixed bottom button "Gửi yêu cầu bán xe" at the end of the Verified Vehicle Report (S-F01-02). The sale request form is pre-filled from the verified vehicle report. The owner only enters current mileage, desired price and phone number, then taps Submit. After submission the screen shows the updating banner and the legal status  badges (inspection, unpaid traffic fines, mortgage) while they are being updated, then the success popup (or the error popup with Retry and Close if the package cannot be forwarded to Carpla CRM). | S-F01-02 | UC-3.01, UC-3.02, UC-3.03, UC-3.04, UC-3.05; FR-03-01, FR-03-02, FR-03-03, FR-03-04, FR-03-05 | Must |  |
| S-F03-02 | Sale Request List | Carpla Staff | F-03 | Shown when Carpla staff open the sale request list in Carpla CRM. Displays every sale request sent by car owners, newest first, with owner name, VIN, vehicle model, desired price and status ("Chờ báo giá" or "Đã gửi báo giá"). The staff selects a request to open its detail. | Carpla CRM menu; S-F03-03 (Quay lại, or after the quote is sent and the success popup is closed) | UC-3.06; FR-03-06 | Must |  |
| S-F03-03 | Sale Request Detail & Preliminary Quote | Carpla Staff | F-03 | Shown when Carpla staff select a sale request in S-F03-02. Displays the packaged report: the information declared by the car owner and the verified vehicle report (missing fields show "Chưa xác minh"). While the request has no quote, the staff enter a lowest and a highest price and send the quote to the car owner. Once a quote has been sent, the stored range is shown read-only and the send button is hidden. | S-F03-02 | UC-3.06, UC-3.07; FR-03-07, FR-03-08 | Must |  |
| S-F03-04 | View Preliminary Quote | Car Owner | F-03 | Shown when the car owner taps the fixed bottom button "Xem yêu cầu bán xe" of S-F01-02 (this button replaces "Gửi yêu cầu bán xe" once a sale request exists), or closes the success popup of S-F03-01 right after sending the request. The screen shows the vehicle, the request that the car owner sent and the preliminary quote from Carpla, or a waiting message when the quote has not been sent yet. | S-F01-02 (button "Xem yêu cầu bán xe"); S-F03-01 (closing the success popup); push notification "Carpla staff sent quote" (FR-03-09) | UC-3.08; FR-03-10 | Should |  |


## Modals and overlays

| Modal | Opened from screen | Purpose | Note |
| ----- | ----- | ----- | ----- |
| Error notification (Validate FE)  | S-F01-01, S-F01-05, S-F03-01, S-F03-03 | Tells the user that the input failed the client-side check (wrong format, missing or invalid field). The user fixes the input and retries. No request is sent to the server. | Error notification (FE) displays in the format in-line; right below the field  |
| Error notification (Validate BE / API) | S-F01-01, S-F01-03, S-F01-04, S-F01-05, S-F03-01, S-F03-02, S-F03-03, S-F03-04 | Tells the user that the system or an external service could not complete the request: either the service rejected the input (Validate BE, e.g. invoice not confirmed by the Portal on S-F01-04) or the call failed after the maximum retries (Error API, e.g. charging stations on S-F01-05, forwarding to Carpla CRM on S-F03-01, reading the list on S-F03-02, sending the quote on S-F03-03, reading the quote on S-F03-04). Shows a message and a Retry or Close button. | Error notification displays in the format popups |
| Success notification  | S-F01-01, S-F01-04, S-F01-05, S-F03-01, S-F03-03, S-F03-04 | Confirms that the system completed successfully and saved the action. Shows a message and a Close button. | Success notification displays in the format popups |

## **Use cases without a screen**

| Use case | Priority | Why there is no screen |
| ----- | ----- | ----- |
| UC-2.03 Check Verified Mileage Plausibility | Must | Step of the weekly market price job started by the Weekly Timer. |
| UC-2.04 Calculate Weekly Market Price | Must | Started by the Weekly Timer. |
| UC-2.05 Sync Listings from Partner Marketplaces | Must | Background job. |
| UC-2.06 Sync 180-Day Listing History | Could | Background job. |
| UC-2.07 Normalize and Clean Listings | Must | Background job. |
| UC-2.08 Select Comparable Vehicles | Must | Background job. |
| UC-2.09 Calculate Market Price and Confidence | Must | Background job. |
| UC-2.11 Stop Market Price Tracking | Could | Could priority, not designed in this release. |

## **Checks before you save**

* \[x\] Every Screen ID is unique. No ID is used for two different screens.  
* \[x\] No row is a state (error, empty, loading, success) or a confirmation modal.  
* \[x\] Every Must use case has at least one screen, or a note saying it has no user interface (for example a time-triggered activity).  
* \[x\] Every actor action in the activity diagrams maps to a screen in this list.  
* \[x\] Every screen serves at least one FR. A screen that serves none is out of scope or a missing FR.

