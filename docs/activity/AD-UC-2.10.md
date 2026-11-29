# Activity Diagram: AD-UC-2.10 Back-calculate 12-week Market Price History

| Field | Value |
| :---- | :---- |
| AD ID | AD-UC-2.10 |
| Use case | UC-2.10 Back-calculate 12-Week Market Price History |
| Feature | F-02 Market Price |
| Primary actor | Car Owner |
| Lanes | Car Owner · TASCO Mobility System |
| Inputs (L3-L5) | Context Diagram (Figure 3\) · Use Case Diagram (Figure 6\) · Sequence: Figure 14, first-sign-up back-calculation (S-7.01 → S-7.21) · W1 rows (FR-02-07-INT, FR-02-08-INT, FR-02-08-BE, FR-02-06-BE, FR-02-04-BE, FR-02-09-FE, FR-02-10-FE, FR-02-11-FE) · UC-2.03, UC-2.06, UC-2.07, UC-2.08 and UC-2.09 |
| Trigger | A car owner adds a vehicle for the first time and the system needs to generate its 12-week market-price history |
| Preconditions | The car owner can add a vehicle; the vehicle's model can be identified; the system can access the historical marketplace listings and the relevant weekly checkpoints |
| Success end state | The system displays the vehicle's market price and 12-week trend chart. Each checkpoint with sufficient data has an estimated/back-calculated price record; checkpoints without sufficient data are recorded as INSUFFICIENT\_DATA |
| Failure end state(s) | For a checkpoint, mileage is missing or implausible, or fewer than 30 comparable listings remain; the system records INSUFFICIENT\_DATA with the back-calculation flag and continues to the next checkpoint. The supplied flow does not define a separate terminal failure that prevents the chart from being displayed |
| FRs covered | FR-02-07, FR-02-08, FR-02-06, FR-02-04, FR-02-09, FR-02-10, FR-02-11 |
| Business rules applied | UC-2.10 / Figure 14: a first-time vehicle model triggers a 180-day listing-history sync; each of the 12 weekly checkpoints uses verified mileage, listing cleaning, comparable-listing selection and price/confidence calculation; each generated price record is flagged as back-calculated; insufficient checkpoints are recorded as INSUFFICIENT\_DATA with the back-calculation flag |
| Version / status | v0.5 · Reviewed |
| Author | Nguyễn Hà Phương |

## 

1. **Diagram:**
```mermaid
---
config:
  flowchart:
    nodeSpacing: 80
    rankSpacing: 90
    curve: linear
---
flowchart TB
subgraph OWNER["Car Owner"]
  start1@{ shape: f-circ }
  a1("Add a new vehicle")
  start2@{ shape: f-circ }
  a2("Click 'Xem xu hướng' in the Market data section")
  d6{"Car Owner selects?"}
  a3("Click 'Thử lại'")
  a4("Click 'Đóng'")
  stop1@{ shape: fr-circ }
  stop2@{ shape: fr-circ }
  stop3@{ shape: fr-circ }
  stop4@{ shape: fr-circ }
end
subgraph SYS["TASCO Mobility System"]
  direction TB
  d1{"Validate in the Listing Store: listings of this make and model already stored?"}
  s1("Display banner 'Đang tính giá thị trường cho xe của bạn. Vui lòng quay lại sau.' (FR-02-09-FE)")
  s2("Sync 180-day listing history of the model from Nextgen VN and Chợ Tốt into the Listing Store; if a partner returns no history, continue with the other partner and record the gap (UC-2.06, FR-02-07-INT)")
  m2{" "}
  s10("Set week = 1, the oldest of the 12 previous weeks (FR-02-08-BE)")
  m6{" "}
  s3("Retrieve the minimum verified mileage up to the end of the week from VETC toll passage history (UC-2.03, FR-02-08-INT)")
  d2{"Validate mileage in the system: VETC mileage record found, and minimum mileage divided by max(vehicle age in years, 1) at least 2,000 km per year?"}
  s4("Clean the listings active at the end of the week (UC-2.07, FR-02-04-BE, FR-02-08-BE)")
  s5("Select comparable vehicles at that mileage (UC-2.08, FR-02-03-BE, FR-02-08-BE)")
  d3{"Validate sample size in the Listing Store: at least 30 comparable listings?"}
  s6("Calculate median, P25-P75 and confidence of the week (UC-2.09, FR-02-06-BE, FR-02-05-BE)")
  s7("Save the weekly price record with back-calculation flag (FR-02-08-BE)")
  m4{" "}
  s8("Leave the week without a price and record INSUFFICIENT_DATA with back-calculation flag (FR-02-08-BE, FR-02-06-BE)")
  m3{" "}
  s11("Update week = week + 1 (FR-02-08-BE)")
  d4{"Is week at most 12?"}
  d8{"Is the Car Owner on the screen 'Giá thị trường'?"}
  s15("Display popup 'Đã cập nhật giá thị trường. Giá và biểu đồ 12 tuần đã sẵn sàng.' (FR-02-09-FE)")
  m7{" "}
  s13("Read the latest weekly price, its confidence level and the 12 latest weekly prices of the vehicle from the Weekly Price DB (FR-02-09-BE, FR-02-10-BE)")
  d5{"Validate the server response: data read successfully within the maximum retries?"}
  s14("Display popup 'Hệ thống chưa lấy được dữ liệu giá thị trường. Vui lòng bấm Thử lại, hoặc đóng và quay lại sau.' with buttons 'Thử lại' and 'Đóng' (FR-02-09-FE, FR-02-10-FE)")
  d7{"Validate in the Weekly Price DB: all 12 weeks of this vehicle processed (price or INSUFFICIENT_DATA recorded)?"}
  s12("Display banner 'Đang tính giá thị trường cho xe của bạn. Vui lòng quay lại sau.' (FR-02-09-FE)")
  m5{" "}
  d9{"Validate in the Weekly Price DB: latest weekly price exists?"}
  s17("Display price '—', empty confidence bar and message 'Chưa có dữ liệu giá thị trường cho xe này. Bạn có thể quay lại hồ sơ xe và xem lại sau.' (FR-02-09-FE, FR-02-10-FE)")
  d10{"Validate in the Weekly Price DB: 12 weekly prices exist?"}
  s18("Display latest price with confidence level and, in place of the chart, message 'Chưa có dữ liệu giá thị trường cho xe này. Bạn có thể quay lại hồ sơ xe và xem lại sau.' (FR-02-09-FE, FR-02-10-FE)")
  s9("Display latest price with confidence level 'Thấp', 'Trung bình' or 'Cao' and the 12-week trend chart (FR-02-09-FE, FR-02-10-FE)")
end
start1 --> a1 --> d1
d1 -->|"[no]"| s1 --> s2 --> m2
d1 -->|"[yes]"| m2
m2 --> s10 --> m6
m6 --> s3 --> d2
d2 -->|"[yes]"| s4 --> s5 --> d3
d2 -->|"[no]"| m4
d3 -->|"[yes]"| s6 --> s7 --> m3
d3 -->|"[no]"| m4
m4 --> s8 --> m3
m3 --> s11 --> d4
d4 -->|"[yes]"| m6
d4 -->|"[no]"| d8
d8 -->|"[yes]"| s15 --> m5
d8 -->|"[no]"| stop1
start2 --> a2 --> m7
m7 --> s13 --> d5
d5 -->|"[no]"| s14 --> d6
d6 -->|"[Thử lại]"| a3 --> m7
d6 -->|"[Đóng]"| a4 --> stop3
d5 -->|"[yes]"| d7
d7 -->|"[no]"| s12 --> stop2
d7 -->|"[yes]"| m5
m5 --> d9
d9 -->|"[no]"| s17 --> stop4
d9 -->|"[yes]"| d10
d10 -->|"[no]"| s18 --> stop4
d10 -->|"[yes]"| s9 --> stop4
```
**Reading notes**

- Flow 1 (a1) builds the 12 weekly prices. Flow 2 (a2) is the Car Owner opening the screen "Giá thị trường" (S-F02-01); its decisions d5, d7, d9, d10 are the states of that screen: error, loading, empty, and default.
- week = 1 is the oldest of the 12 previous weeks and week = 12 the most recent. s11 raises week by 1 after every week, so d4 becomes [no] after week 12.
- A week without a price (INSUFFICIENT_DATA, from d2 [no] or d3 [no]) means fewer than 12 weekly prices, so d10 [no] shows the message instead of the chart (FR-02-10, SR-009).
- The success popup (s15) is shown only when the backfill ends while the Car Owner is on the screen. After "Thử lại" the screen shows the loading placeholders ("—") while the request is sent again (m7), then goes straight to the default state, with no success popup.
- Every text in quotes in the system lane is copied from the screen spec S-F02-01 (elements 15, 16 and 17). A text is changed in the screen spec first, then here, in W1 and in S-05 and S-07.
- Backfilled records are flagged and shown as "Estimated"; backfilling does not trigger notifications (not drawn).
- s2 (UC-2.06) runs only for the first sign-up of a car model. Confidence values are stored as High, Medium, Low and shown as Cao, Trung bình, Thấp.
- The case "latest synchronization failed across all marketplaces" of S-05 (S-5.13, S-5.14: the previous record is displayed) is not drawn: the screen shows the Default state with the older data.
  
## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| a1 | Action (Car Owner) | Add a new vehicle | UC-2.10 trigger; S-7.01 |
| a2 | Action (Car Owner) | Click "Xem xu hướng" in the Market data section | UC-2.01, UC-2.02; FR-02-09, FR-02-10; S-5.01; screen S-F01-02 to S-F02-01 |
| a3 | Action (Car Owner) | Click "Thử lại" | UC-2.01, UC-2.02; screen S-F02-01 (Retry, element 19) |
| a4 | Action (Car Owner) | Click "Đóng" | UC-2.01, UC-2.02; screen S-F02-01 (Close, element 20) |
| d1 | Decision | Validate in the Listing Store whether listings of the make and model are stored | FR-02-07-BE (detect first sign-up); S-7.03 |
| s1 | Action | Display banner "Đang tính giá thị trường cho xe của bạn. Vui lòng quay lại sau." | FR-02-09-FE ("Calculating" message); screen S-F02-01 Loading, element 15; S-7.04, S-7.05 |
| s2 | Action | Sync 180-day listing history; if a partner returns no history, continue with the other and record the gap | FR-02-07-INT; S-7.06 to S-7.10; extend relation |
| s10 | Action | Set week = 1 | FR-02-08-BE (rebuild 12 weekly prices); S-7 loop "each of the latest 12 weekly checkpoints" |
| s3 | Action | Retrieve the minimum verified mileage up to the end of the week from VETC | FR-02-08-INT; S-7.11, S-7.12; include relation |
| d2 | Decision | Validate VETC mileage record found and mileage per year at least 2,000 | FR-02-08-INT (no VETC record: week without a price); FR-02-01-BE (plausibility, UC-2.03); S-7.13 |
| s4 | Action | Clean the listings active at the end of the week | FR-02-04-BE, FR-02-08-BE; S-7.14, S-7.15; include relation |
| s5 | Action | Select comparable vehicles at that mileage | FR-02-03-BE, FR-02-08-BE; S-7.16; include relation |
| d3 | Decision | Validate sample size: at least 30 comparable listings | FR-02-06-BE, FR-02-05-BE; S-7.17 |
| s6 | Action | Calculate median, P25-P75 and confidence | FR-02-06-BE, FR-02-05-BE; S-7.18 |
| s7 | Action | Save the weekly price record with back-calculation flag | FR-02-08-BE; S-7.19 |
| s8 | Action | Leave the week without a price, record INSUFFICIENT_DATA with back-calculation flag | FR-02-08-BE, FR-02-06-BE; S-7.13 and S-7.17 |
| s11 | Action | Update week = week + 1 | FR-02-08-BE; S-7 loop (no message) |
| d4 | Decision | Is week at most 12? | FR-02-08-BE (previous 12 weeks); S-7 loop (no message) |
| d8 | Decision | Is the Car Owner on the screen "Giá thị trường"? | Screen S-F02-01 Success state; S-7.20; assumption, to confirm |
| s15 | Action | Display success popup | FR-02-09-FE; screen S-F02-01 Success, element 17; S-7.21 |
| s13 | Action | Read the latest price, confidence and the 12 latest weekly prices | FR-02-09-BE, FR-02-10-BE; S-5.02 to S-5.04 |
| d5 | Decision | Validate the server response within the maximum retries | FR-02-09-BE, FR-02-10-BE; S-5.07; screen S-F02-01 Error state; assumption, to confirm |
| s14 | Action | Display error popup with "Thử lại" and "Đóng" | FR-02-09-FE, FR-02-10-FE; S-5.08; screen S-F02-01 Error, elements 17 to 20 |
| d6 | Decision (Car Owner) | Car Owner selects "Thử lại" or "Đóng" | Screen S-F02-01 interactions 3 to 5 |
| d7 | Decision | Validate that all 12 weeks of the vehicle are processed | FR-02-09 ("no weekly price exists yet"); S-5.11; screen S-F02-01 Loading; assumption, to confirm |
| s12 | Action | Display banner "Đang tính giá thị trường…" | FR-02-09-FE; S-5.12; screen S-F02-01 Loading, element 15 |
| d9 | Decision | Validate that the latest weekly price exists | FR-02-09; S-5.09; screen S-F02-01 Empty |
| s17 | Action | Display "—" and the empty message | FR-02-09-FE, FR-02-10-FE; S-5.10; screen S-F02-01 Empty, elements 5, 13, 16 |
| d10 | Decision | Validate that 12 weekly prices exist | FR-02-10 (IF fewer than 12 weekly prices); screen S-F02-01 SR-009; not in S-05 |
| s18 | Action | Display latest price and the empty message in place of the chart | FR-02-09-FE, FR-02-10-FE; screen S-F02-01 SR-009 |
| s9 | Action | Display latest price, confidence level and 12-week trend chart | FR-02-09-FE, FR-02-10-FE; S-5.05, S-5.06; S-7.21; screen S-F02-01 Default |
| m2 | Merge | Joins d1 [yes] and s2 | N/A |
| m6 | Merge | Joins s10 and d4 [yes] (loop back) | N/A |
| m4 | Merge | Joins d2 [no] and d3 [no] | N/A |
| m3 | Merge | Joins s7 and s8 | N/A |
| m7 | Merge | Joins a2 and a3 (first read and retry) | N/A |
| m5 | Merge | Joins s15 and d7 [yes] | N/A |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] | The owner adds a Mazda CX-5 2021 and no Mazda CX-5 listing is stored | The owner submits the vehicle | The banner "Đang tính giá thị trường cho xe của bạn. Vui lòng quay lại sau." is displayed and 180 days of listings are synced |
| d1 [yes] | Mazda CX-5 listings are already stored | The owner submits the vehicle | The run goes to week 1 without syncing |
| d2 [yes] | VETC minimum mileage 38,000 km at week 5, vehicle age 4 years (9,500 km per year) | The run reaches d2 | Listings are cleaned (s4), comparables selected (s5) |
| d2 [no] | No VETC record at week 5, or 3,000 km for a 4-year-old car (750 km per year) | The run reaches d2 | Week 5 is left without a price and INSUFFICIENT_DATA is recorded with the flag |
| d3 [yes] | 34 comparable listings at week 5 | The run reaches d3 | The price is calculated (s6) and saved with the flag (s7) |
| d3 [no] | 14 comparable listings at week 5 | The run reaches d3 | Week 5 is left without a price and INSUFFICIENT_DATA is recorded with the flag |
| d4 [yes] | Week 5 finished, week becomes 6 | The run reaches d4 | The run returns to s3 for week 6 |
| d4 [no] | Week 12 finished, week becomes 13 | The run reaches d4 | The run goes to d8 |
| d8 [yes] | The backfill ends while the owner is on "Giá thị trường" | The run reaches d8 | The popup "Đã cập nhật giá thị trường. Giá và biểu đồ 12 tuần đã sẵn sàng." is displayed, then the data |
| d8 [no] | The backfill ends while the owner is on another screen | The run reaches d8 | The flow ends; the data is shown when the owner opens the screen |
| d5 [yes] | The server returns the price data | The run reaches d5 | The run goes to d7 |
| d5 [no] | The server does not answer after the maximum retries | The run reaches d5 | The error popup "Hệ thống chưa lấy được dữ liệu giá thị trường. Vui lòng bấm Thử lại, hoặc đóng và quay lại sau." is displayed |
| d6 [Thử lại] | The error popup is open | The owner clicks "Thử lại" | The popup closes and the data is requested again (back to m7) |
| d6 [Đóng] | The error popup is open | The owner clicks "Đóng" | The popup closes; the screen keeps "—" in place of data |
| d7 [no] | New vehicle, week 7 of 12 being processed | The owner opens the screen | The banner "Đang tính giá thị trường cho xe của bạn. Vui lòng quay lại sau." is displayed |
| d7 [yes] | All 12 weeks of the vehicle are processed | The owner opens the screen | The run goes to d9 |
| d9 [no] | Week 12 is INSUFFICIENT_DATA, so no latest price exists | The run reaches d9 | Price "—" and the message "Chưa có dữ liệu giá thị trường cho xe này. Bạn có thể quay lại hồ sơ xe và xem lại sau." are displayed |
| d9 [yes] | Latest price 850,000,000 VND with confidence "Trung bình" | The run reaches d9 | The run goes to d10 |
| d10 [no] | Only 9 of 12 weekly prices exist | The run reaches d10 | The latest price is displayed and the chart is replaced by the empty message |
| d10 [yes] | 12 of 12 weekly prices exist | The run reaches d10 | The latest price, the confidence level and the 12-week trend chart are displayed |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Price record status | saved with back-calculation flag (s7), INSUFFICIENT_DATA with back-calculation flag (s8) | INSUFFICIENT_DATA, API_FAILED (S-06); saved record with back-calculation flag (S-07) |
| Confidence | Cao, Trung bình, Thấp (shown) | High, Medium, Low (stored) |
| Screen state of S-F02-01 | Loading (s1, s12), Error (s14), Success (s15), Empty (s17, s18), Default (s9) | Default, Empty, Loading, Error (API), Success |
| Status returned by Market Price Service (S-05) | Calculating (s1, s12), Error API (s14), INSUFFICIENT_DATA (s17), OK (s9) | OK, Error API, INSUFFICIENT_DATA, Calculating, previous record |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| a1 Add a new vehicle | `S-F01-01` |
| a2 Click "Xem xu hướng" | `S-F02-01` |
| a3 Click "Thử lại", a4 Click "Đóng" | `S-F02-01` |


## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | Does the 180-day listing-history sync happen only when the model is absent from the Listing Store, or whenever a user adds a vehicle? W1 FR-02-08 starts the backfill "WHEN the 180-day history ... has been retrieved", while this diagram backfills every newly added vehicle (affects d1, s2) | Yes | Follow the diagram: the sync (s2) runs only when the model is absent (d1 [no]); the 12-week backfill runs for every new vehicle. Reword the W1 FR-02-08 trigger |
| 2 | Is the 12-week back-calculation based on 12 historical weekly checkpoints in addition to the current week, or does the 12-week period include the current week? The date boundaries of week 1 and week 12 are not defined in W1, S-07 or the screen spec (x-axis "Tuần 01" to "Tuần 12") (affects s10, d4) | Yes | The diagram treats week = 1 as the oldest of the 12 previous weeks and week = 12 as the most recent; confirm the boundaries before implementation |
| 3 | What is the exact rule for deriving the verified mileage at each historical checkpoint from UC-2.03 (S-7.11, S-7.12: "historical toll passage records")? (affects s3, d2) | No | Reuse the UC-2.03 minimum verified mileage up to the end of the checkpoint week; do not invent an interpolation or estimation method |
| 4 | If the mileage is missing or implausible (d2 [no]), or the comparable sample is insufficient (d3 [no]) at one checkpoint, should the system continue with the remaining checkpoints? (affects m4, s8, m3) | No | Yes, following the loop in S-07 (S-7.13, S-7.17): record INSUFFICIENT_DATA with the back-calculation flag, merge and continue with the next week |
| 5 | When some weeks are INSUFFICIENT_DATA, does the chart show gaps, or is the chart replaced by the message of FR-02-10 ("fewer than 12 weekly prices")? (affects d10, s18; same question as the screen spec S-F02-01 question 3) | No | Follow FR-02-10 and screen spec SR-009: the chart is not drawn and the message is shown in place of the chart; no gaps and no interpolation |
| 6 | W1 FR-02-08 does not mention the back-calculation flag, but S-07 saves and records every backfilled week with it (S-7.13, S-7.17, S-7.19). Which FR owns the flag and which owns saving the record? (affects s7, s8) | No | Cite FR-02-08-BE on s7 and s8 (FR-02-08-INT only on s3, the VETC read). Add the flag to the W1 FR-02-08 criterion |
| 7 | Does the back-calculation flag imply the "Estimated" label (S-07: "displayed as Estimated"), or is "Estimated" a separate status from saved? The screen spec S-F02-01 has no element that shows "Estimated" (affects s7, s9) | No | Keep "saved with back-calculation flag" as the action outcome; do not equate the flag with a status until the data model confirms. Add the label to the screen spec or remove it from S-07 |
| 8 | In flow 1 the backfill ends with a system display (success popup s15 when the owner is on the screen, then the data), and the owner viewing the result is not drawn as a separate action. In flow 2, a2 is the owner's action. Should the owner's viewing after the backfill be shown as a separate actor action? (affects a2, s15, s9) | No | No separate action in flow 1; the owner action a2 exists only in flow 2 (S-5.01). Add one only if the sequence diagram distinguishes it |
| 9 | S-05 (header) and the screen spec (section 7) use FR-02-10 for "View market price" and FR-02-11 for the chart, while W1 has FR-02-09 View market price, FR-02-10 View 12-week price trend chart and FR-02-11 Stop market price tracking. Which FRs own the display? (affects s1, s9, s12, s14, s15, s17, s18) | No | Follow W1: FR-02-09 (price, banner, popups) and FR-02-10 (chart). FR-02-11 is not used in this diagram. Update S-05 and the screen spec |

## **7\. Verification log**

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Mermaid code supplied; external rendering not independently verified | Nguyễn Hà Phương | 2026-11-30 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass: d1-d4 each have yes/no guards | Nguyễn Hà Phương | 2026-11-30 |
| No action has two incoming flows (merge used instead) | Pass: m1, m2 and m3 handle converging paths | Nguyễn Hà Phương | 2026-11-30 |
| Every fork has a matching join | Pass: no fork is used | Nguyễn Hà Phương | 2026-11-30 |
| Every system action cites an FR | Pass: s1-s9 cite one or more FRs; actor action a1 is traced to UC-2.10 trigger | Nguyễn Hà Phương | 2026-11-30 |
| Every FR of this use case appears in the diagram | 7 FR groups represented: FR-02-03, FR-02-04, FR-02-05, FR-02-06, FR-02-07, FR-02-08, FR-02-09 and FR-02-10; FR-02-11 remains an actor-viewing trace/open question | Nguyễn Hà Phương | 2026-11-30 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Car Owner and TASCO Mobility System follow the supplied diagram; Context Diagram naming still requires confirmation | Nguyễn Hà Phương | 2026-11-30 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Figure 14 S-7.01-S-7.21 is represented; confirm exact alt labels and whether the chart-viewing actor step is separate | Nguyễn Hà Phương | 2026-11-30 |
| AI critic prompt run, findings resolved or logged as open questions | Draft self-check completed; independent critic review remains outstanding | Nguyễn Hà Phương | 2026-11-30 |

