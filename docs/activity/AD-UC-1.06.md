# Activity Diagram: AD-UC-1.06 View Battery State of Health (SoH)

| Field | Value |
| :---- | :---- |
| AD ID | AD-UC-1.06 |
| Use case | UC-1.06 View Battery State of Health (SoH) |
| Feature | F-01 Vehicle Identification & Status |
| Primary actor | Car Owner (owner of an electric vehicle) |
| Lanes | Car Owner · TASCO Mobility System · Electric Vehicle Charging Stations |
| Inputs (L3-L5) | Context Diagram v1 (flow-14, flow-05) · Use Case Diagram v2 · Sequence: S-03 v3 (messages S-3.01 to S-3.18) · W1 rows (FR-01-08-FE, FR-01-08-BE, FR-01-08-BE2, FR-01-08-INT, FR-01-08-INT2) · Screens: S-F01-02 (entry link only), S-F01-05 (5 states) |
| Trigger | Car owner selects "Xem chi tiết" in the battery health section ("Sức khỏe pin") of the vehicle profile S-F01-02 |
| Preconditions | The vehicle is an electric vehicle, the vehicle profile exists in the system and the car owner is authenticated |
| Success end state | `stop1`: SoH is newly calculated and displayed with the success popup; the flow ends when the car owner closes the popup with "Đóng" (`a_ok`) and the screen is in the Default state. `stop3`: SoH is displayed from the cached result (Default state, no popup) |
| Alternative end state | `stop4`: fewer than 3 valid charging sessions (or no configured reference for the vehicle model), SoH is not calculated and the Empty state is displayed |
| Failure end state(s) | `stop2`: the charging station data retrieval fails on all 4 attempts (first attempt and 3 retries), the error popup is shown, and the car owner closes it with "Đóng"; the card keeps "—" in all values. If the car owner chooses "Thử lại" instead, the flow does not end: it loops back to `s_load` and a new cycle of up to 4 attempts starts |
| FRs covered | FR-01-08-FE, FR-01-08-BE, FR-01-08-INT. Used as inputs, not drawn as actions: FR-01-08-INT2 (background sync of the charging sessions read by `d0`), FR-01-08-BE2 (per-model V1, V2 and new-battery reference read by `d2` and `s3`) |
| Business rules applied | BR-RET-02 (Telemetry Data Retry & Fallback Rule) · BR-SOH-01 (SoH Grade Classification Rule) · BR-SOH-02 (Minimum Charging Sessions Rule) · BR-SOH-03 (SoH Rounding Rule) · BR-SOH-04 (SoH Calculation Frequency & Update Rule) · BR-SOH-05 (SoH Success Notification Trigger Rule) · BR-SOH-06 (SoH Reference Parameters Rule) |
| Version / status | v0.7 · Reviewed |
| Author | Đinh Thu Thảo |

## 1. Diagram

```mermaid

swimlane-beta TB
 subgraph CAR["Car Owner"]
   a_0start@{ shape: sm-circ }
   a1("Select 'Xem chi tiết' in battery health section (FR-01-08-FE)")
   d_retry{"Retry or close?"}
   a_close("Close popup, card keeps '—' (FR-01-08-FE)")
   a_ok("Close success popup (FR-01-08-FE)")
   stop1@{ shape: fr-circ }
   stop2@{ shape: fr-circ }
   stop3@{ shape: fr-circ }
   stop4@{ shape: fr-circ }
 end
 subgraph SYS["TASCO Mobility System"]
   d0{"Recalculation needed?"}
   s6("Display cached SoH, Default state, no popup (FR-01-08-FE)")
   s_load("Display Loading state on S-F01-05 (FR-01-08-FE)")
   s_load2("Display Loading state again on S-F01-06 (FR-01-08-FE)")
   m1{" "}
   s1("Request charging session data (FR-01-08-BE)")
   d1{"Data valid?"}
   d3{"Retries done < 3?"}
   s4("Wait 2 seconds, then retry (FR-01-08-BE)")
   d2{"At least 3 valid sessions?"}
   s3("Calculate, round and classify SoH, save result (FR-01-08-BE)")
   s5("Display SoH with success popup (FR-01-08-FE)")
   s7("Display Empty state with insufficient data banner (FR-01-08-FE)")
   s2("Log error (FR-01-08-BE)")
   s8("Display error popup with 'Đóng' and 'Thử lại' (FR-01-08-FE)")
 end
 subgraph STA["Electric Vehicle Charging Stations"]
   e1("Retrieve charging logs and data (FR-01-08-INT)")
 end

 a_0start --> a1 --> d0
 d0 -->|"[no]"| s6 --> stop3
 d0 -->|"[yes]"| s_load
 s_load --> m1
 m1 --> s1 --> e1 --> d1
 d1 -->|"[valid]"| d2
 d1 -->|"[not valid]"| d3
 d3 -->|"[yes]"| s4 --> m1
 d3 -->|"[no]"| s2 --> s8 --> d_retry
 d_retry -->|"[retry]"| s_load2 --> m1
 d_retry -->|"[close]"| a_close --> stop2
 d2 -->|"[yes]"| s3 --> s5 --> a_ok --> stop1
 d2 -->|"[no]"| s7 --> stop4

```

Reading notes:

* Lanes: the Car Owner lane holds only what the owner does (select "Xem chi tiết", choose "Thử lại" or "Đóng" in the error popup, close the success popup). Everything the app shows ("Display …") and every calculation is done by the TASCO Mobility System, so those nodes sit in the system lane. Node IDs follow the lane: `a` for the Car Owner, `s` for the system, `e` for the charging stations. The charging stations are named in general: the system does not distinguish between the stations deployed by TASCO and the partner stations, and treats both through the same interface.
* Entry: the car owner selects "Xem chi tiết" in the battery health section of S-F01-02 and S-F01-06 opens. The section exists only for electric vehicles, and the link must stay visible in every state of S-F01-02, including Empty and Loading, so that the car owner can open S-F01-06.
* Session sync and cache check (`d0` "Recalculation needed?"): charging sessions are synced from the charging stations into the system's own records by a background sync, outside this use case (FR-01-08-INT2). `d0` reads only those stored records and the stored SoH result, so it never calls the stations (BR-SOH-04). It answers "yes" when there is no result yet, when at least one new valid charging session has been synced since the last calculation, or when 30 days have passed since the last calculation. Otherwise the cached SoH is displayed in the Default state without the success popup (BR-SOH-05), no Loading state is shown, and the flow ends at `stop3`.
* Why `s1` is still needed when `d0` is "yes": the synced records hold only the session summary (time, station, whether it is new), not the detailed voltage and time logs needed for the V1 to V2 charging time. `s1` requests those logs from the stations. The split is fixed in W1: FR-01-08-INT2 is the background sync, FR-01-08-INT is the request for the detailed logs (open question 2).
* Loading state: if recalculation is required, S-F01-06 shows the Loading state (`s_load`: info banner "Đang tính sức khỏe pin. Vui lòng chờ trong giây lát.", grey ring, "—" in the values) until the result is known. The "Thử lại" path shows the same Loading state through its own action `s_load2`, so that every action has exactly one incoming flow. Both loading actions lead into merge node `m1`, which also receives the automatic retry loop-back from `s4`.
* Data request: the system requests the charging session logs and battery metrics, and the request is forwarded to the Electric Vehicle Charging Stations, which retrieve the logs and data (`s1 → e1`).
* Response validation (`d1` "Data valid?"): `d1` is evaluated after every attempt and has two guards that never overlap. `[valid]` means the response arrived within the 5-second timeout and the charging logs and data are accessible and well-formed; it does not depend on the retry count. `[not valid]` applies only when the response is a timeout, a connection error or inaccessible or invalid data, and leads to the retry check `d3` (`Retries done < 3?`, `[yes]` or `[no]`). The retry check is a separate decision so that each decision has at most two outgoing flows with short guards and the labels do not overlap when rendered. Having too few sessions is not "not valid": it is decided later at `d2`.
* Retry loop (BR-RET-02): `retries done` counts the retries already made, not the attempts. After attempt 1, 2 or 3 fails, `retries done` is 0, 1 or 2 (below 3), so `d3` is `[yes]` and the system waits 2 seconds (`s4`, max 3 retries) and loops back via merge node `m1`, without showing the Loading state again. This gives 1 initial request plus 3 retries, 4 attempts in total. Each attempt times out after 5 seconds, so the worst case for one cycle is about 26 seconds (4 attempts of 5 seconds plus 3 waits of 2 seconds), the same as BR-RET-03 in AD-UC-1.05.
* Minimum sessions check (`d2`): when the data is valid, the system counts valid charging sessions (as defined in BR-SOH-06) in the standard voltage window V1 to V2 of the vehicle model, read from the per-model configuration (FR-01-08-BE2). If there are at least 3, SoH is computed against the new-battery reference of the model, rounded and classified (BR-SOH-01, BR-SOH-02, BR-SOH-03, BR-SOH-06), saved, and displayed with the success popup (BR-SOH-05). When the car owner closes the popup (`a_ok`) the screen is in the Default state and the flow ends at `stop1`. If there are fewer than 3, or the vehicle model has no configured window or reference value (BR-SOH-06), SoH is not calculated and the Empty state is displayed, ending at `stop4`.
* Error management and retry choice (`d_retry`): if all 4 attempts fail, a persistent error is logged and the error popup "Không kết nối được trạm sạc" is displayed with two choices. "Thử lại" closes the popup, shows the Loading state again and starts a new cycle of up to 4 attempts through `s_load2` and `m1`; the cache check `d0` is not repeated because no result exists. "Đóng" closes the popup, the card keeps "—" in all values, and the flow ends at `stop2`.

## 2. Node trace

| Node | Kind | Text | Traces to |
| :---- | :---- | :---- | :---- |
| a1 | Action | Select 'Xem chi tiết' in battery health section | FR-01-08-FE |
| d0 | Decision | Recalculation needed? (no result yet, new valid charging session synced, or 30 days since last calculation; reads stored records only) | FR-01-08-BE (reads the sessions synced by FR-01-08-INT2) / BR-SOH-04 |
| s_load | Action (system) | Display Loading state on S-F01-06 (info banner, grey ring, '—' placeholders) | FR-01-08-FE |
| s_load2 | Action (system) | Display Loading state again on S-F01-06 after the car owner chooses 'Thử lại' (info banner, grey ring, '—' placeholders) | FR-01-08-FE / BR-RET-02 |
| m1 | Merge | Control node merging the first request path (s_load), the 'Thử lại' path (s_load2) and the automatic retry loop-back path (s4) | N/A (Control Node) |
| s1 | Action | Request charging session data (detailed logs of the sessions needed for the V1 to V2 calculation) | FR-01-08-BE |
| e1 | Action | Retrieve charging logs and data | FR-01-08-INT |
| d1 | Decision | Data valid? (response within 5 seconds, data accessible and well-formed) | FR-01-08-BE / BR-RET-02 |
| d3 | Decision | Retries done < 3? (counts the retries already made; [yes] retry, [no] stop retrying) | FR-01-08-BE / BR-RET-02 |
| s4 | Action | Wait 2 seconds, then retry (max 3 retries) | FR-01-08-BE / BR-RET-02 |
| d2 | Decision | At least 3 valid sessions in V1 to V2 window? (and model configuration available) | FR-01-08-BE (reads the model configuration of FR-01-08-BE2) / BR-SOH-02, BR-SOH-06 |
| s3 | Action | Calculate, round and classify SoH, save result: <br>$\text{SoH} = \frac{\text{Charging time from } V_1 \to V_2 \text{ (current)}}{\text{Charging time from } V_1 \to V_2 \text{ (new battery)}} \times 100\%$ | FR-01-08-BE (reference from FR-01-08-BE2) / BR-SOH-01, BR-SOH-03, BR-SOH-04, BR-SOH-06 |
| s5 | Action | Display SoH with success popup 'Đã tính xong sức khỏe pin' | FR-01-08-FE / BR-SOH-01, BR-SOH-05 |
| a_ok | Action | Close success popup, screen is in Default state | FR-01-08-FE / BR-SOH-05 |
| s6 | Action | Display cached SoH, Default state, no popup | FR-01-08-FE / BR-SOH-01, BR-SOH-04, BR-SOH-05 |
| s7 | Action | Display Empty state with insufficient data banner and '—' placeholders | FR-01-08-FE / BR-SOH-02, BR-SOH-06 |
| s2 | Action | Log error (max retries reached) | FR-01-08-BE / BR-RET-02 |
| s8 | Action | Display error popup 'Không kết nối được trạm sạc' with 'Đóng' and 'Thử lại' | FR-01-08-FE / BR-RET-02 |
| d_retry | Decision | Retry or close? | FR-01-08-FE / BR-RET-02 |
| a_close | Action | Close popup, card keeps '—' | FR-01-08-FE / BR-RET-02 |
| stop1 | Final | End: SoH newly calculated, displayed, success popup closed | N/A (Control Node) |
| stop2 | Final | End: error after max retries, popup closed | N/A (Control Node) |
| stop3 | Final | End: cached SoH displayed | N/A (Control Node) |
| stop4 | Final | End: Empty state (insufficient valid sessions or no model configuration) | N/A (Control Node) |

**Business rule description**

| Rule ID | Description | Applied Node |
| :---- | :---- | :---- |
| BR-RET-02 | Telemetry Data Retry & Fallback Rule: When requesting charging session data and battery metrics from the charging stations, if one attempt gets no valid response within the 5-second timeout, or the data is inaccessible or invalid, or a connection error occurs, the system must automatically execute a retry mechanism up to a maximum of 3 retries (maximum 4 attempts in total), with a 2-second delay between consecutive attempts. The worst case wait for one cycle is about 26 seconds (4 attempts of 5 seconds plus 3 waits of 2 seconds). A valid response with too few charging sessions is not a failure and is never retried (see BR-SOH-02). If all 4 attempts fail, the system halts the retry loop, logs an error, shows the error popup "Không kết nối được trạm sạc" and offers two choices: **Thử lại** shows the Loading state and starts a new cycle of up to 4 attempts; **Đóng** closes the popup and the card keeps "—" in all values. | d1, d3, s4, s2, s8, d_retry, s_load2, a_close |
| BR-SOH-01 | SoH Grade Classification Rule: Based on the rounded SoH percentage, the system classifies battery health into three levels: **Tốt (Good)** when $\text{SoH} \ge 80\%$ (green `#1B7A43`); **Trung bình (Average)** when $65\% \le \text{SoH} < 80\%$ (amber `#8A5300`); and **Thấp (Low)** when $\text{SoH} < 65\%$ (red `#B42318`). The grade is shown as text in a status badge without an icon, and the ring chart uses the colour of the same grade. | s3, s5, s6 |
| BR-SOH-02 | Minimum Charging Sessions Rule: A minimum of **3 valid charging sessions** (as defined in BR-SOH-06) within the standard voltage window ($V_1 \to V_2$) at charging stations is required to compute SoH. If fewer than 3 valid sessions exist, SoH is not calculated and the UI enters the Empty state showing an insufficient data banner and `—` placeholders. | d2, s7 |
| BR-SOH-03 | SoH Rounding Rule: The computed SoH percentage is rounded to the nearest whole integer using the **Round Half Up** rule (e.g., `91.5%` rounds to `92%`, `91.4%` rounds to `91%`) and formatted without a space before `%`. | s3 |
| BR-SOH-04 | SoH Calculation Frequency & Update Rule: Charging sessions are synced from the charging stations into the system's records by a background sync. When the car owner opens the screen, SoH is recalculated only if (1) no SoH result exists yet for the vehicle, or (2) at least **one new valid charging session** has been synced since the last calculation, or (3) 30 days have passed since the last calculation. Otherwise, the system returns the latest cached SoH result without calling the charging stations. The "Ngày cập nhật" (Updated date) reflects the date of the latest calculation (`dd/MM/yyyy`). | d0, s3, s6 |
| BR-SOH-05 | SoH Success Notification Trigger Rule: The success popup ("Đã tính xong sức khỏe pin") is displayed **only when SoH is newly calculated** (on the first successful calculation for the vehicle, when recalculated after new charging sessions, or when recalculated at the 30-day re-evaluation). On subsequent routine views with no new calculation, the screen opens directly in the Default state without the popup. | s5, a_ok, s6 |
| BR-SOH-06 | SoH Reference Parameters Rule: The inputs of the SoH formula are defined by the system configuration and are not hard-coded. (1) **Voltage window:** the standard window $V_1 \to V_2$ (lower and upper voltage) is configured per vehicle model. (2) **New-battery reference:** the charging time from $V_1 \to V_2$ of a new battery (the denominator of the formula) is the reference value of the vehicle model, taken from the battery specification of the manufacturer and stored in the same configuration. (3) **Valid charging session:** a charging session counts only if it was made at a charging station connected to the system, its log covers the whole window from $V_1$ to $V_2$ without interruption, and its charging time and voltage data are complete. If the vehicle model has no configured window or reference value, SoH is not calculated and the Empty state is displayed. | d2, s3 |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
| :---- | :---- | :---- | :---- |
| d0 [no] | A cached SoH result exists, no new valid charging session has been synced since the last calculation, and the 30-day re-evaluation is not due | Car owner selects "Xem chi tiết" in the battery health section | System skips the station request, displays the cached SoH in Default state without the Loading state and without the success popup, and ends at stop3 |
| d0 [yes] | No SoH result exists yet, or at least one new valid charging session has been synced since the last calculation, or the 30-day re-evaluation is due | Car owner selects "Xem chi tiết" in the battery health section | System shows the Loading state (s_load), enters merge node m1 and requests the charging session logs and battery metrics |
| d1 [not valid] | Charging data request sent to the charging stations (attempt 1, 2, 3 or 4) | Stations return a timeout (no response within 5 seconds), a connection error, or inaccessible or invalid data | System checks the number of retries already made at d3 |
| d1 [valid] | Charging data request sent to the charging stations (any attempt 1 to 4) | Stations return accessible and valid charging logs and battery metrics within 5 seconds | System proceeds to check the number of valid charging sessions at d2 |
| d3 [yes] | Attempt 1, 2 or 3 failed (retries done is 0, 1 or 2) | Retries done is below 3 | System waits 2 seconds (s4), then loops back via merge node m1 to request data again (max 3 retries); the Loading state stays on screen |
| d3 [no] | Attempts 1, 2, 3 and 4 failed (3 retries have been made) | Retries done is 3 | System stops retrying, logs the error, displays the error popup 'Không kết nối được trạm sạc' with 'Đóng' and 'Thử lại', and waits for the car owner's choice (d_retry) |
| d_retry [retry] | Error popup is shown after all 4 attempts failed | Car owner chooses "Thử lại" | System closes the popup, shows the Loading state again (s_load2), enters merge node m1 and starts a new cycle of up to 4 attempts with a fresh retry count |
| d_retry [close] | Error popup is shown after all 4 attempts failed | Car owner chooses "Đóng" or the X | System closes the popup, the card keeps "—" in all values, and the flow ends at stop2 |
| d2 [yes] | Valid charging data was retrieved | At least 3 valid charging sessions (BR-SOH-06) exist in the V1 to V2 window and the vehicle model has a configured window and reference value | System calculates SoH against the new-battery reference of the vehicle model (BR-SOH-06), rounded Round Half Up, classifies the grade, saves the result and the calculation date, and displays the report with the success popup (s5) |
| a_ok | Success popup is shown after a new calculation | Car owner chooses "Đóng" or the X | System closes the popup, the screen is in Default state with the same values, and the flow ends at stop1 |
| d2 [no] | Valid charging data was retrieved | Fewer than 3 valid charging sessions exist in the V1 to V2 window, or the vehicle model has no configured window or reference value | System does not calculate SoH, displays the Empty state with the insufficient data banner and `—` placeholders (no success popup), and ends at stop4 |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
| :---- | :---- | :---- |
| Charging Data | Requested -> Retrieved -> Validated -> Processed (success path); Requested -> Failed (max retries exceeded; Failed -> Requested again when the car owner chooses "Thử lại"); Requested -> Retrieved -> Validated (insufficient sessions, not processed) | Initial, Requested, Retrieved, Validated, Processed, Failed |
| Battery Health Report | Initial -> Loading -> Computed -> Displayed (new calculation); Initial -> Displayed (cached result); Initial -> Loading -> Empty (fewer than 3 valid sessions); Initial -> Loading -> Error -> Loading (retry, s_load2); the report stays Error when the popup is closed (the card keeps "—") | Initial, Loading, Computed, Displayed, Empty, Error |

## 5. Screens touched

| Action | Screen ID |
| :---- | :---- |
| Select 'Xem chi tiết' in the battery health section (a1) | S-F01-02 → S-F01-05 |
| Display Loading state: info banner, grey ring and placeholders (s_load) | S-F01-05 (Loading state) |
| Display Loading state again after choosing "Thử lại" (s_load2) | S-F01-05 (Loading state) |
| Display SoH metrics & reports with success popup (s5) | S-F01-05 (Success state: success popup over the filled card) |
| Close the success popup (a_ok) | S-F01-05 (Success state → Default state) |
| Display SoH metrics & reports in Default state, no popup (s6) | S-F01-05 (Default state) |
| Display Empty state: insufficient data banner (s7) | S-F01-05 (Empty state) |
| Display error notification popup: 'Không kết nối được trạm sạc' (s8) | S-F01-05 (Error API state: Error notification (BE) popup) |
| Choose to retry or close (d_retry) | S-F01-05 (Error API popup): "Thử lại" goes to s_load2 (Loading state); "Đóng" goes to a_close |
| Close the popup, the card keeps placeholders (a_close) | S-F01-05 (Error API state content behind the popup) |
| Back arrow (any state) | S-F01-05 → S-F01-02 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
| :---- | :---- | :---- | :---- |
| 1 | Standard time interval delay between automated retry requests, and the timeout of one attempt? | No | 2-second delay between consecutive retries and 5-second timeout per attempt, shown in the diagram as action s4 and in BR-RET-02 (same values as BR-RET-03 in AD-UC-1.05) |
| 2 | Where do the synced charging sessions come from, and does the sync hold the detailed logs? | No | A background sync outside this use case stores the session summary; d0 reads only the stored records; s1 requests the detailed logs only when recalculation is needed |
| 3 | Should the Empty state (stop4) be treated as a success variant or a failure variant in the use case end states? | No | Treated as an alternative end state, separate from the success and failure end states |
| 4 | Where is the Loading state shown while SoH is recalculated: on S-F01-02 or on S-F01-05? | No (for the diagram), needed before build | On S-F01-05, right after the screen opens (s_load). S-F01-02 only navigates and must keep the "Xem chi tiết" link visible in every state |
| 5 | What are the voltage values V1 and V2 of the standard window, and where does the charging time of a new battery (the denominator of the SoH formula) come from? | No | Defined by BR-SOH-06: both are configured per vehicle model, and the new-battery reference comes from the manufacturer's battery specification. The configured values themselves are entered by the system administrator, not fixed in this document |
| 6 | BR-RET-02 had no timeout per attempt, while BR-RET-03 has 5 seconds. | No | A 5-second timeout per attempt was added to BR-RET-02, so both rules have the same shape (3 retries, 2 seconds apart, 5 seconds per attempt, about 26 seconds worst case). Confirm the value with the integration team |

7. ## **Verification log** ##

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Pass | Đinh Thu Thảo | |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass | Đinh Thu Thảo | 2026-11-28 |
| No action has two incoming flows | Pass | Đinh Thu Thảo | 2026-11-28 |
| Every fork has a matching join | Pass | Đinh Thu Thảo | 2026-11-28 |
| Every system action cites an FR | Pass | Đinh Thu Thảo | 2026-11-28 |
| Every FR of this use case appears in the diagram | Pass | Đinh Thu Thảo | 2026-11-28 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Pass | Đinh Thu Thảo | 2026-11-28 |
| Related sequence diagram SD-UC-1.06 uses the same names and FR IDs; its alt fragments appear here as decisions | Pass | Đinh Thu Thảo | 2026-11-28 |
| Every business rule in the header is applied to at least one node | Pass | Đinh Thu Thảo | 2026-11-28 |
| AI critic prompt run, findings resolved or logged as open questions | Pass | Đinh Thu Thảo | 2026-11-28 |
