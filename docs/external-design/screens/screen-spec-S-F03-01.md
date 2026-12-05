# Screen Spec: S-F03-01 Submit sale request
 
## 1. Purpose
 
| Field | Value |
| ----- | ----- |
| Screen ID | S-F03-01 |
| Screen name | Sale Request (Vietnamese UI title in Top bar: "Yêu cầu bán xe") |
| Actor | Car Owner |
| Priority | Must |
| Feature | F-03 Sale Request |
| Activity diagrams | AD-UC-3.01 Submit sale request <br> AD-UC-3.02 Update inspection status <br> AD-UC-3.03 Update unpaid traffic fine status <br> AD-UC-3.04 Update mortgage status <br> AD-UC-3.05 Package and forward verified vehicle report and market price to Carpla staff |
| Linked requirements | FR-03-01 Enter sale request information and submit (Must) <br> FR-03-02 Update inspection status (Should) <br> FR-03-03 Update unpaid traffic fine status (Should) <br> FR-03-04 Update mortgage status (Should) <br> FR-03-05 Package and forward report and market price to Carpla CRM (Must) <br> see section 7 |
| Mockup images | img/S-F03-01-default.png, img/img-numbered/S-F03-01-default-numbered.png, six state images (section 2) |
| Frame width | 360px |
| Figma frame | [Verified Vehicle Report \- S-F03-01](https://www.figma.com/design/C0hM92cku1UhbITMOXxvgD/Verified-Vehicle-Report---S-F03-01--S-F03-03--5-states-?node-id=28-118&t=aMNUfKIg1lxemCVq-0), page S-F03-01 |
| Status | Reviewed |
 
**Shown when:** the car owner taps the fixed bottom button "Gửi yêu cầu bán xe" of S-F01-02 to sell the car. The screen shows the verified vehicle data and the legal status automatically updated, and collects the current mileage, the desired price and the phone number to create the sale request.
 
**The user leaves this screen when:** the car owner goes back to S-F01-02 with the Back arrow of the Top bar, or closes the success popup after the sale request has been sent, which takes the car owner to S-F03-04 (View preliminary quote).
 
## 2. Mockup
 
![S-F03-01](img/S-F03-01-default.png)
 
| Default, numbered | Loading, numbered | Error validate FE, numbered | Error validate BE, numbered | Error API, numbered | Success, numbered |
|---|---|---|---|---|---|
| ![S-F03-01-default-numbered](img/img-numbered/S-F03-01-default-numbered.png) | ![S-F03-01-loading-numbered](img/img-numbered/S-F03-01-loading-numbered.png) | ![S-F03-01-error-validate-FE-numbered](img/img-numbered/S-F03-01-error-validate-FE-numbered.png) | ![S-F03-01-error-validate-BE-numbered](img/img-numbered/S-F03-01-error-validate-BE-numbered.png) | ![S-F03-01-error-API-numbered](img/img-numbered/S-F03-01-error-API-numbered.png) | ![S-F03-01-success-numbered](img/img-numbered/S-F03-01-success-numbered.png) |
 
| State | Image |
| ----- | ----- |
| Default | `img/S-F03-01-default.png` |
| Loading | `img/S-F03-01-loading.png` |
| Error (validate FE) | `img/S-F03-01-error-validate-FE.png` |
| Error (validate BE) | `img/S-F03-01-error-validate-BE.png` |
| Error API | `img/S-F03-01-error-validate-API.png` |
| Success | `img/S-F03-01-success.png` |
 
Each number is the # of the element inventory in section 3. Element 23 (banner) appears only in the Loading state; elements 24, 28 and 30 (popup) appear only in the Error validate BE, Error API and Success states, and element 29 only in the Error API state. All colours, fonts and corners come from the design tokens in [ui-conventions-car-owner](../ui-conventions-car-owner.md).
 
## 3. Element inventory
 
The sections "Thông tin xe đã xác minh" and "Tình trạng pháp lý" are read-only. The section "Thông tin bạn cần nhập" has 3 textboxes. The screen has no Upload, Date time or Security element.
 
| \# | Element | Category | Type | Content / data source | Required | Validation |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 1 | Back | Selection | Top bar, back arrow (button) | static | Yes | none |
| 2 | Title | Display | Read-only text (Top bar screen name) | static: "Yêu cầu bán xe" | Yes | none |
| 3 | Vehicle card title | Display | Read-only text (Section card title) | static: "Thông tin xe đã xác minh" | Yes | none |
| 4 | VIN | Display | Label \+ read-only text | label "VIN"; value vehicle.vin(for example "RLHJC6101PY000123") | Yes | none |
| 5 | Vehicle name | Display | Label \+ read-only text | label "Xe";  value vehicle.make, vehicle.model, vehicle.variant (for example "Toyota Vios 1.5G") | Yes | none |
| 6 | Manufacturing year | Display | Label \+ read-only text | label "Năm sản xuất";  value vehicle.manufacturing\_year (for example "2022") | Yes | none |
| 7 | Verified minimum mileage | Display | Label \+ read-only text | label "Số km tối thiểu"; value vehicle.verified\_min\_mileage (FR-01-03); format 45.230 km | Yes | none |
| 8 | Legal card title | Display | Read-only text (Section card title) | static: "Tình trạng pháp lý" | Yes | none |
| 9 | Inspection status | Display | Label \+ Status badge (icon \+ text) | label "Đăng kiểm"; legal\_status.inspection\_status (FR-01-10); the badge shows "Còn hạn" (check icon) or "Hết hạn" (warning icon); "—" in the loading state | Yes | none |
| 10 | Unpaid fines status | Display | Label \+ Status badge (icon \+ text) | label "Phạt nguội chưa nộp"; legal\_status.fine\_status (FR-01-11);  the badge shows "Không có" (check icon) or "Có" (warning icon); "—" in the loading state | Yes | none |
| 11 | Mortgage status | Display | Label \+ Status badge (icon \+ text) | label "Thế chấp"; legal\_status.mortgage\_status (FR-01-12);  the badge shows "Không có" (check icon) or "Đang thế chấp" (warning icon); "—" in the loading state | Yes | none |
| 12 | Input card title | Display | Read-only text (Section card title) | static: "Thông tin bạn cần nhập" | Yes | none |
| 13 | Current mileage label | Display | Read-only text | static: "Số km hiện tại" | Yes | none |
| 14 | Current mileage | Input | Textbox (numeric) | sale\_request.current\_mileage; placeholder "Nhập số km hiện tại"; example value 45.500 km | Yes | Rule: not empty; digits only. FE validation: pass (together with elements 17 and 20) → enable button 22; not pass or not entered → show inline error (element 25) and keep button 22 inactive.<br>BE validate (FR-03-01-BE2): the declared mileage must not be more than 20% below element 7. If it is, show the popup (element 24, Error validate BE) and create no sale request  |
| 15 | Current mileage hint | Display | Helper text | Hint: "Chỉ nhập chữ số, ví dụ 45.500".  | Yes | none |
| 16 | Desired price label | Display | Read-only text | static: "Giá mong muốn" | Yes | none |
| 17 | Desired price | Input | Textbox (numeric) | sale\_request.desired\_price; placeholder "Nhập giá mong muốn"; example value 850.000.000 ₫ | Yes | Rule: not empty; digits only, greater than 0. FE validation: pass (together with elements 14 and 20) → enable button 22; not pass or not entered → show inline error (element 26) and keep button 22 inactive. |
| 18 | Desired price hint | Display | Helper text | Hint: "Chỉ nhập chữ số, ví dụ 850.000.000". Error text replaces the hint when element 17 is invalid | Yes | none |
| 19 | Phone number label | Display | Read-only text | static: "Số điện thoại" | Yes | none |
| 20 | Phone number | Input | Textbox (numeric) | sale\_request.phone\_number; placeholder "Nhập số điện thoại"; example value 0901234567 | Yes | Rule: not empty; digits only, exactly 10 digits, starts with 0, no space between. FE validation: pass (together with elements 14 and 17) → enable button 22; not pass or not entered → show inline error (element 27) and keep button 22 inactive.  |
| 21 | Phone number hint | Display | Helper text | Hint: "10 chữ số, bắt đầu bằng 0".  | Yes | none |
| 22 | Submit | Selection | Primary button | static: "Gửi yêu cầu bán xe";  in the loading state the label is "Đang gửi yêu cầu…" and the button cannot be tapped; the button is inactive until all three inputs pass FE validation (including the Default state, when the inputs are empty) | Yes | none |
| 23 | Re-check banner | Feedback | Banner (info, icon \+ read-only text) | static: "Đang kiểm tra lại tình trạng pháp lý. Vui lòng chờ trong giây lát." (FR-03-02); sits at the top of the content; visible only in the loading state | No | none |
| 24 | Notification message | Dialogue | Modal (popup), title \+ read-only text | Success: title "Đã gửi yêu cầu", text "Đã gửi yêu cầu bán xe. Tasco sẽ gửi báo giá sơ bộ đến bạn trong thời gian sớm nhất" with check icon. Error validate BE: title "Số km chưa phù hợp", text "Số km bạn nhập thấp hơn quá 20% so với số km tối thiểu đã xác minh (45.230 km). Vui lòng kiểm tra và nhập lại." (the km value is element 7), with warning icon. Error API: title "Chưa gửi được yêu cầu", text "Hệ thống chưa gửi được yêu cầu bán xe. Vui lòng bấm Thử lại, hoặc đóng và quay lại sau." with warning icon | No | none |
| 25 | Current mileage error | Feedback | Inline error text | Red error text: “Vui lòng nhập số km hiện tại” when the field is empty; “Số km chưa hợp lệ” when the format is wrong. | No | None |
| 26 | Desired price error | Feedback | Inline error text | Red error text: “Vui lòng nhập giá mong muốn” when the field is empty; “Giá mong muốn chưa hợp lệ” when the format is wrong or the value is 0. | No | None |
| 27 | Phone number error | Feedback | Inline error text | Red error text: “Vui lòng nhập số điện thoại” when the field is empty; “Số điện thoại chưa hợp lệ” when the format is wrong. | No | None |
| 28 | Close popup | Selection | Icon button (X) in the Modal | static | No | none |
| 29 | Retry | Selection | Primary button in the Modal | static: "Thử lại"; error API popup only | No | none |
| 30 | Close | Selection | Button in the Modal | static: "Đóng"; primary style in the success popup and the Error validate BE popup, secondary outlined style in the Error API popup | No | none |
 
**Note**: `vehicle.`, `legal_status.`, `sale_request.` are the fields sourced from tables in the data source. The field names are proposed and will be finalized with the data dictionary.
 
## 4. States
 
This screen is a form, so there is no Empty state. 
 
| State | What the user sees | Trigger |
| ----- | ----- | ----- |
| Default | Vehicle card (3 to 7\) and legal card (8 to 11\) filled; input card (12 to 21\) with the three textboxes and their hints; button "Gửi yêu cầu bán xe" (22) inactive because the three inputs are empty. No banner, no popup, no inline error. | The car owner taps the fixed bottom button "Gửi yêu cầu bán xe" of S-F01-02. The verified vehicle data and the most recently updated legal status of the vehicle profile are loaded (FR-03-01). |
| Loading | Banner (23) at the top of the content. The legal badges (9, 10, 11\) show "—". The button (22) shows "Đang gửi yêu cầu…" and cannot be tapped again. The banner disappears when the request is sent. | The car owner taps "Gửi yêu cầu bán xe", FE validation passes; the system creates the request and re-checks the legal status (FR-03-02 to FR-03-04).  |
| Error validate FE | Inline error text (25, 26 or 27, red) under each invalid field, replacing its hint. The button (22) is inactive. Nothing is sent to the server. | An input does not pass the rule of element 14, 17 or 20 (empty or wrong format). Moment of validation: see section 9, question 3. |
| Error validate BE | Popup (24 with warning icon, 28, 30) with title "Số km chưa phù hợp", the message and one button "Đóng" (and X). No inline error and no banner. The three inputs keep their values. The content behind cannot be used. | FE passes, the car owner taps "Gửi yêu cầu bán xe", and the system finds the declared mileage more than 20% below the verified minimum mileage (element 7). No sale request is created (FR-03-01-BE2). |
| Error API | Error popup (24 with warning icon, 28, 29, 30\) with title "Chưa gửi được yêu cầu", buttons "Thử lại" and "Đóng" (and X).  | The system could not create or send the sale request after the maximum retries (3 attempts in total, 5 seconds apart) to create the request or forward it to Carpla CRM (FR-03-01, FR-03-05). |
| Success  | Success popup (24 with check icon, 28, 30\) with title "Đã gửi yêu cầu", the message and button "Đóng" (and X). The content behind it cannot be used. | The sale request is created and the package is forwarded to Carpla CRM (FR-03-05). A legal status with no record, or whose portal does not respond, is attached as "Chưa xác minh" and does not cause an error (FR-03-02 to FR-03-04). |
 
## 5. Interactions and navigation
 
| \# | Element | User action | System response | Goes to screen |
| ----- | ----- | ----- | ----- | ----- |
| 1 | Back (1) | tap | Returns without sending the request | S-F01-02 |
| 2 | Current mileage (14) | type digits | Accepts digits only; validates FE rule; shows inline error (25) if not valid | stays |
| 3 | Desired price (17) | type digits | Accepts digits only; validates FE rule; shows inline error (26) if not valid | stays |
| 4 | Phone number (20) | type digits | Accepts digits only; validates FE rule; shows inline error (27) if not valid | stays |
| 5 | Submit (22) | tap | FE pass: shows the loading state, sends the request, then shows the success popup, the Error validate BE popup or the Error API popup. FE not pass: the button stays inactive and the inline errors are shown. | stays (loading, then success or error) |
| 6 | Retry (29) | tap (error popup) | Closes the popup, shows the loading state and sends the request again | stays (loading, then success or error) |
| 7 | Close (30) | tap (error or success popup) | Closes the popup. After an error the entered values are kept. After a success the screen closes and the car owner sees the sent request and its quote status (see section 9, question 1). | stays after error; after success: S-F03-04 |
| 8 | Close popup (28) | tap (error or success popup) | Same as Close (30) | same as Close (30) |
 
## 6. Screen-level rules
 
| Rule ID | Rule | Source |
| :---- | :---- | :---- |
| SR-001 | The vehicle card and the legal card are read-only. Only the three inputs (14, 17, 20\) can be edited. | FR-03-01 |
| SR-002 | The three inputs are validated on FE first. If FE does not pass, nothing is sent and the button (22) is inactive. After FE passes, the system checks the declared mileage against the verified minimum mileage (element 7): if it is more than 20% below, the system shows the Error validate BE popup and creates no sale request. Any other failure after the request is sent is shown as the system error popup (Error API) | FR-03-01 |
| SR-003 | Mileage and desired price accept digits only. Phone number accepts digits only, exactly 10 digits, no space between. Desired price must be greater than 0\. | FR-03-01 |
| SR-004 | An inline error is red text that only states that the field is empty or not valid (for example “Số km chưa hợp lệ”). It does not explain the expected format; the hint of the field does. Colour is never the only signal: the error is written as text. ui-conventions §4 asks for a longer message ending with "Vui lòng ...": see section 9, question 5. | ui-conventions §4 |
| SR-005 | Each legal status badge is an icon \+ text (check icon for a good status, warning icon for a risk). Information is never carried by colour alone. | FR-01-10, FR-01-11, FR-01-12 |
| SR-006 | The legal re-check runs when the request is submitted. If a portal has no record or does not respond, that check is attached as "Chưa xác minh" and the request is still forwarded: this is not an error and does not open the error popup. | FR-03-02, FR-03-03, FR-03-04 |
| SR-007 | Loading (updates) is shown as a Banner, not a popup. The banner has no button and disappears when the request is sent. | FR-03-02, ui-conventions §4 |
| SR-008 | A system error is shown as a popup only after the maximum retries, with the buttons "Thử lại" and "Đóng". A BE validation popup (mileage) has one button "Đóng". A success popup has one button "Đóng". The popup buttons can trigger an action (retry sending the request) or navigation (closing the success popup leaves the screen). | ui-conventions §3, §4 |
| SR-009 | While a popup is open, the controls behind it cannot be used. | ui-conventions §3 (Modal) |
| SR-010 | Formats: mileage 45.230 km; price 850.000.000 ₫; phone number 10 digits, for example 0901234567. | ui-conventions §2 |
| SR-011 | The latest market price is not shown or sent from this screen. The system packages it for Carpla staff by itself; if no market price exists, the package is forwarded with the price marked as unavailable. | FR-03-05 |
 
## 7. Linked requirements
 
| FR ID (L2) | What this screen does for it | L3 work items (IDs as written in the Function List) |
| ----- | ----- | ----- |
| FR-03-01 Enter sale request information and submit | Shows the form (current mileage, desired price, phone number), validates it on FE, shows the loading state, creates the request, and shows the BE validation popup (declared mileage) and the error popup | FR-03-01-FE: display the form; FR-03-01-BE, FR-03-01-BE2 (not part of this screen) |
| FR-03-02 Update inspection status on sale request | Shows the updating banner and the "—" inspection badge while updating | FR-03-02-FE; FR-03-02-BE (not part of this screen) |
| FR-03-03 Update unpaid traffic fine status on sale request | Shows the updating banner and the "—" unpaid fine badge while updating | FR-03-03-FE; FR-03-03-BE (not part of this screen) |
| FR-03-04 Update mortgage status on sale request | Shows the updating banner and the "—" mortgage badge while updating | FR-03-04-FE; FR-03-04-BE (not part of this screen) |
| FR-03-05 Package and forward report and market price to Carpla CRM | Shows the success popup and the error popup (Retry / Close) after forwarding; closing the success popup opens S-F03-04 | FR-03-05-FE; FR-03-05-BE, FR-03-05-INT (not part of this screen) |
| FR-01-03 View Verified Minimum Mileage | Source of the value of element 7 | FR-01-03-FE, FR-01-03-INT (not part of this screen) |
| FR-01-10, FR-01-11, FR-01-12 (legal checks) | Source of the status values of elements 9, 10, 11 | FR-01-10-INT, FR-01-11-INT, FR-01-12-INT (not part of this screen) |
 
## 8. Responsive and accessibility notes
 
* Smallest supported width: 360px, single column, vertical scroll only; no horizontal scroll.  
* On a narrow screen the cards and textboxes take the full card width. The button "Gửi yêu cầu bán xe" is full width.  
* Information is never carried by colour alone: the legal badges have an icon and text; inline errors have text; popups have an icon and text.  
* Text contrast at least 4.5:1; body text at least 14 px; layout must not break when the system font is enlarged.  
* Tap targets at least 44 x 44 px: Back arrow (1), the three textboxes (14, 17, 20), "Gửi yêu cầu bán xe" (22), popup X (28), "Thử lại" (29), "Đóng" (30).  
* The numeric textboxes open the numeric keyboard on a phone.  
* Each textbox has its label (13, 16, 19\) linked to it for the screen reader; the inline error (25, 26, 27\) is announced when it appears.  
* The loading banner and the popups must be readable by a screen reader (loading icon, check icon and warning icon have a text alternative).
 
## 9. Open questions
 
| \# | Question | Blocking? | Status |
| ----- | ----- | ----- | ----- |
| 1 | \[NEEDS CLARIFICATION: after the success popup is closed, which screen does the car owner see? The Screen List, FR-03-05-FE and S-F03-04 say S-F03-04; screen-transition.md still says S-F01-02.\] | No | Open. Default: closing the success popup goes to S-F03-04. Later the owner comes back through the button of S-F01-02, which changes to “Xem yêu cầu bán xe” once a request exists. screen-transition.md to be updated. |
| 2 | \[NEEDS CLARIFICATION: the rule says "digits only", but the hints and examples use dots (45.500, 850.000.000) and the phone example has spaces (0901 234 567\) while the rule says "no space between". Does the textbox add the dots while typing, and is the phone example meant to be 0901234567?\] | No | Open. Default: the user types digits only, the textbox shows the dots for mileage and price |
| 3 | \[NEEDS CLARIFICATION: when is FE validation triggered (on leaving the field, on typing, or on tap of Submit)? The button is inactive while errors are shown, so empty fields need to be checked before the first tap.\] | No | Open. Default: on leaving the field  
| 4 | \[NEEDS CLARIFICATION: what do the legal badges (9, 10, 11\) show when a portal returns "No data" (FR-03-02)? The mockup only defines "—" for loading.\] | No | Open. Default: the car owner’s screen never displays “No data” value. Badges 9, 10, 11 show “—” only while updating; after that they return to the last retrieved value in the car owner screen. “No data” is only attached to the vehicle report package sent to Tasco staff. |
 
| 5 | \[NEEDS CLARIFICATION: ui-conventions §4 says an inline FE error states what is wrong and how to fix it, ending with "Vui lòng ...". The mockup errors (for example “Số km chưa hợp lệ”) are shorter. Align the mockup or the convention?\] | No | Open. Default: keep the short errors; the hint under the field gives the format. |
 
## Completion checklist
 
* \[x\] The mockup is a separate cropped image file, named with the Screen ID, at the frame width.   
* \[x\] The numbered image exists, and its numbers match the \# column of the element inventory.  
* \[x\] Every visible element in the mockup appears in the element inventory.  
* \[x\] Every colour in the mockup is a design token from ui-conventions-car-owner.md.  
* \[x\] Every input element has a validation rule or an explicit "none".  
* \[x\] All six states are filled in (Empty is not applicable for a form).  
* \[x\] Every navigation target is a Screen ID that exists in the Screen List. (Pending section 9, question 1.)  
* \[x\] Every element that displays data names the field it displays.  
* \[x\] Every linked FR exists in the Function List (FR-03-01 to FR-03-05, FR-01-03, FR-01-10, FR-01-11, FR-01-12).  
* \[x\] Every action of this screen in AD-UC-3.01 to AD-UC-3.05 is covered.
 
