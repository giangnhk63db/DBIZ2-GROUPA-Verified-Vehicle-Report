# Traceability: Verified Vehicle Report
 
## Table 1. Context → Use Case → Sequence Diagram
 
| Sequence Diagram | CTX: flow-ID | USE CASE DIAGRAM: UC-ID | SEQUENCE DIAGRAM: SEQ: S-X.Y | Note |
|---|---|---|---|---|
| 01 - Vehicle Report | flow-02 | UC-1.01 | S-1.01 → S-1.04 |  |
| 01 - Vehicle Report | flow-12, flow-05 | UC-1.02 | S-1.05 → S-1.08 |  |
| 01 - Vehicle Report | flow-12, flow-05 | UC-1.03 | S-1.09 → S-1.12 |  |
| 02 - Maintenance & Repair History and Upload External Invoice | flow-13, flow-05 | UC-1.04 | S-2.01 → S-2.11 |  |
| 02 - Maintenance & Repair History and Upload External Invoice | flow-03, flow-17, flow-18, flow-05 | UC-1.05 | S-2.12 → S-2.45 |  |
| 03 - View Battery State of Health | flow-14, flow-05 | UC-1.06 | S-3.01 → S-3.18 |  |
| 04 - Refresh Legal Status | flow-04, flow-05 | UC-1.07 | S-4.01, S-4.08, S-4.09 |  |
| 04 - Refresh Legal Status | flow-23, flow-24 | UC-1.08 | S-4.02 → S-4.03 |  |
| 04 - Refresh Legal Status | flow-19, flow-20 | UC-1.09 | S-4.04 → S-4.05 |  |
| 04 - Refresh Legal Status | flow-21, flow-22 | UC-1.10 | S-4.06 → S-4.07 |  |
| 05 - View Market Price and 12 Week Chart | flow-08 | UC-2.01 | S-5.01 → S-5.14 |  |
| 05 - View Market Price and 12 Week Chart | flow-08 | UC-2.02 | S-5.01 → S-5.14 |  |
| 06 - Calculate Weekly Market Price | flow-12 | UC-2.03 | S-6.16 → S-6.19; S-7.11 → S-7.13 | Back-end, no screen |
| 06 - Calculate Weekly Market Price | - | UC-2.04 | S-6.01 | Triggered by the weekly timer, no screen |
| 06 - Calculate Weekly Market Price | flow-15, flow-16 | UC-2.05 | S-6.02 → S-6.10 | Back-end, no screen |
| 07 - 12-week Backfill and 180-day Sync | flow-15, flow-16 | UC-2.06 | S-7.06 → S-7.10 | Back-end, no screen |
| 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.07 | S-6.11 → S-6.15; S-7.14 → S-7.15 | Back-end, no screen |
| 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.08 | S-6.20 → S-6.24; S-7.16 → S-7.17 | Back-end, no screen |
| 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.09 | S-6.25 → S-6.27; S-7.18 → S-7.19 | Back-end, no screen |
| 07 - 12-week Backfill and 180-day Sync | flow-08, flow-12 | UC-2.10 | S-7.01 → S-7.05, S-7.20, S-7.21 |  |
| 08 - Submit Sale Request | flow-01 | UC-3.01 | S-8.01 → S-8.10 |  |
| 08 - Submit Sale Request | flow-23, flow-24 | UC-3.02 | S-8.11 → S-8.14 | Included by UC-3.01 |
| 08 - Submit Sale Request | flow-19, flow-20 | UC-3.03 | S-8.15 → S-8.18 | Included by UC-3.01 |
| 08 - Submit Sale Request | flow-21, flow-22 | UC-3.04 | S-8.19 → S-8.22 | Included by UC-3.01 |
| 08 - Submit Sale Request | flow-09, flow-10 | UC-3.05 | S-8.23 → S-8.31 | Included by UC-3.01 |
| 09 - Staff Review and Car Owner Preliminary Quote | flow-09, flow-10 | UC-3.06 | S-9.01 → S-9.10 | Carpla CRM (staff side) |
| 09 - Staff Review and Car Owner Preliminary Quote | flow-11, flow-07 | UC-3.07 | S-9.11 → S-9.24 | flow-07 is the push notification to the car owner (S-9.24); no AD (Should) |
| 09 - Staff Review and Car Owner Preliminary Quote | flow-07 | UC-3.08 | S-9.25 → S-9.30 | FR-03-09 is the trigger; no AD (Should) |
 
## Table 2. Use Case → Sequence → Function List → Activity Diagram → Screen
 
| UC-ID | SEQUENCE DIAGRAM: SEQ: S-X.Y | FUNCTION LIST: FR (L2) | ACTIVITY DIAGRAM: AD | SCREEN: Screen ID |
|---|---|---|---|---|
| UC-1.01 | S-1.01 → S-1.04 | FR-01-01 | AD-UC-1.01 | S-F00-01, S-F01-01, S-F01-02 |
| UC-1.02 | S-1.05 → S-1.08 | FR-01-02 | - | - |
| UC-1.03 | S-1.09 → S-1.12 | FR-01-03 | AD-UC-1.03 | S-F01-03 |
| UC-1.04 | S-2.01 → S-2.11 | FR-01-04 | - | S-F01-04 |
| UC-1.05 | S-2.12 → S-2.45 | FR-01-05, FR-01-06, FR-01-07 | AD-UC-1.05 | S-F01-04 |
| UC-1.06 | S-3.01 → S-3.18 | FR-01-08 | AD-UC-1.06 | S-F01-05 |
| UC-1.07 | S-4.01, S-4.08, S-4.09 | FR-01-09, FR-01-13 | AD-UC-1.07 | S-F01-02 |
| UC-1.08 | S-4.02 → S-4.03 | FR-01-10 | - | S-F01-02 |
| UC-1.09 | S-4.04 → S-4.05 | FR-01-11 | - | S-F01-02 |
| UC-1.10 | S-4.06 → S-4.07 | FR-01-12 | - | S-F01-02 |
| UC-2.01 | S-5.01 → S-5.15 | FR-02-09 | - | S-F02-01 |
| UC-2.02 | S-5.16 → S-5.22 | FR-02-10 | - | S-F02-01 |
| UC-2.03 | S-6.16 → S-6.19; S-7.11 → S-7.13 | FR-02-01, FR-02-08 | - | - |
| UC-2.04 | S-6.01 | FR-02-01 | AD-UC-2.04 | - |
| UC-2.05 | S-6.02 → S-6.10 | FR-02-02 | AD-UC-2.05 | - |
| UC-2.06 | S-7.06 → S-7.10 | FR-02-07 | - | - |
| UC-2.07 | S-6.11 → S-6.15; S-7.14 → S-7.15 | FR-02-04, FR-02-08 | AD-UC-2.07 | - |
| UC-2.08 | S-6.20 → S-6.24; S-7.16 → S-7.17 | FR-02-03, FR-02-05, FR-02-08 | AD-UC-2.08 | - |
| UC-2.09 | S-6.25 → S-6.27; S-7.18 → S-7.19 | FR-02-06, FR-02-08 | AD-UC-2.09 | - |
| UC-2.10 | S-7.01 → S-7.05, S-7.20, S-7.21 | FR-02-07, FR-02-08 | AD-UC-2.10 | S-F01-01, S-F02-01 |
| UC-3.01 | S-8.01 → S-8.10 | FR-03-01 | AD-UC-3.01 | S-F03-01 |
| UC-3.02 | S-8.11 → S-8.14 | FR-03-02 | AD-UC-3.02 | S-F03-01 |
| UC-3.03 | S-8.15 → S-8.18 | FR-03-03 | AD-UC-3.03 | S-F03-01 |
| UC-3.04 | S-8.19 → S-8.22 | FR-03-04 | AD-UC-3.04 | S-F03-01 |
| UC-3.05 | S-8.23 → S-8.31 | FR-03-05 | AD-UC-3.05 | S-F03-01 |
| UC-3.06 | S-9.01 → S-9.10 | FR-03-06, FR-03-07 | AD-UC-3.06 | S-F03-02, S-F03-03 |
| UC-3.07 | S-9.11 → S-9.24 | FR-03-08, FR-03-09 | - | S-F03-03 |
| UC-3.08 | S-9.25 → S-9.30 | FR-03-10 | - | S-F03-04 |
 
## Gaps found while building these tables
 
| # | Gap | Where to fix |
|---|---|---|
| 1 | CTX: flow-06 "Pre-filled Carpla quote form" is not used by any use case, FR or sequence message | Context diagram and flow list, or add it to UC-3.01 |
| 2 | W1 FR-01-02 lists flow-05 only; identification data comes from VETC (flow-12), as in FR-01-03 | W1 FR-01-02 |
| 3 | Screen List maps no screen to UC-1.02 | Screen List (S-F01-02 likely) |
| 4 | W1 maps FR-02-05 (confidence) to UC-2.08, but confidence is assigned in UC-2.09 (S-6.26) | W1 FR-02-05 |
| 5 | W1 gives FR-02-03 as S-6.11 → S-6.13, which are listing retrieval and normalisation; comparable-vehicle selection is S-6.20 → S-6.24 | W1 FR-02-03 |
| 6 | W1 SEQ column for FR-03-01 to FR-03-10 says "S-08 (...)" or "S-09 (...)" instead of S-8.xx and S-9.xx ranges | W1 FR-03 rows |
| 7 | UC-2.11 Stop Tracking and its sequence diagram no longer exist in the use case and sequence files, so they are removed from both tables | Confirm with Feature 2 owners |
 
