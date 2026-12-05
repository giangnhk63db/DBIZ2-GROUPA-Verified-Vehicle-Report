# Traceability: Context → Use Case → Sequence → FR → Activity Diagram → Screen → Business Rule
 
One row per use case. Read a row from left to right: the context flows that cross the system boundary, the use case, the messages that realise it in the sequence diagram, the L2 requirements it satisfies, its activity diagram, the screens that show it and the business rules that constrain it.
 
Sources: context-diagram.md, list-of-flows-in-context-diagram.md, list-of-use-cases-in-use-case-diagrams.md, list-of-messages-in-sequence-diagram.md, w1-function-list.md, activity-index.md, screen-list.md, w0-scope.md (Table 5. Business rules).
 
| Feature | Sequence Diagram | CTX: flow-ID | UC-ID | SEQ: S-X.Y | FR (L2) | AD | Screen | BR | Note |
|---|---|---|---|---|---|---|---|---|---|
| F-01 | 01 - Vehicle Report | flow-02 | UC-1.01 | S-1.01 → S-1.04 | FR-01-01 | AD-UC-1.01 | S-F00-01, S-F01-01, S-F01-02 | BR-VFVR-01 |  |
| F-01 | 01 - Vehicle Report | flow-12, flow-05 | UC-1.02 | S-1.05 → S-1.08 | FR-01-02 | - | - | - | W1 lists only flow-05 for FR-01-02; Screen List maps no screen to UC-1.02 |
| F-01 | 01 - Vehicle Report | flow-12, flow-05 | UC-1.03 | S-1.09 → S-1.12 | FR-01-03 | AD-UC-1.03 | S-F01-03 | BR-RET-01, BR-DIST-01 |  |
| F-01 | 02 - Maintenance & Repair History and Upload External Invoice | flow-13, flow-05 | UC-1.04 | S-2.01 → S-2.11 | FR-01-04 | - | S-F01-04 | - |  |
| F-01 | 02 - Maintenance & Repair History and Upload External Invoice | flow-03, flow-17, flow-18, flow-05 | UC-1.05 | S-2.12 → S-2.45 | FR-01-05, FR-01-06, FR-01-07 | AD-UC-1.05 | S-F01-04 | BR-FILE-01, BR-OCR-01, BR-INV-01, BR-RET-03 | FR-01-07 cites BR-RET-03 for the invoice retry; W0 defines BR-RET-03 for marketplace sync |
| F-01 | 03 - View Battery State of Health | flow-14, flow-05 | UC-1.06 | S-3.01 → S-3.18 | FR-01-08 | AD-UC-1.06 | S-F01-05 | BR-RET-02, BR-SOH-01 → BR-SOH-05 | FR-01-08 also cites BR-SOH-06, which W0 does not define |
| F-01 | 04 - Refresh Legal Status | flow-04, flow-05 | UC-1.07 | S-4.01, S-4.08, S-4.09 | FR-01-09, FR-01-13 | AD-UC-1.07 | S-F01-02 | BR-REF-01, BR-ERR-01 |  |
| F-01 | 04 - Refresh Legal Status | flow-23, flow-24 | UC-1.08 | S-4.02 → S-4.03 | FR-01-10 | - | S-F01-02 | BR-REF-01, BR-ERR-01 (via UC-1.07) |  |
| F-01 | 04 - Refresh Legal Status | flow-19, flow-20 | UC-1.09 | S-4.04 → S-4.05 | FR-01-11 | - | S-F01-02 | BR-REF-01, BR-ERR-01 (via UC-1.07) |  |
| F-01 | 04 - Refresh Legal Status | flow-21, flow-22 | UC-1.10 | S-4.06 → S-4.07 | FR-01-12 | - | S-F01-02 | BR-REF-01, BR-ERR-01 (via UC-1.07) |  |
| F-02 | 05 - View Market Price and 12 Week Chart | flow-08 | UC-2.01 | S-5.01 → S-5.15 | FR-02-09 | - | S-F02-01 | - |  |
| F-02 | 05 - View Market Price and 12 Week Chart | flow-08 | UC-2.02 | S-5.16 → S-5.22 | FR-02-10 | - | S-F02-01 | - |  |
| F-02 | 06 - Calculate Weekly Market Price | flow-12 | UC-2.03 | S-6.16 → S-6.19; S-7.11 → S-7.13 | FR-02-01, FR-02-08 | - | - | BR-MIL-01 (via UC-2.04) | Back-end, no screen |
| F-02 | 06 - Calculate Weekly Market Price | - | UC-2.04 | S-6.01 | FR-02-01 | AD-UC-2.04 | - | BR-MIL-01, BR-COM-01 | Triggered by the weekly timer, no screen |
| F-02 | 06 - Calculate Weekly Market Price | flow-15, flow-16 | UC-2.05 | S-6.02 → S-6.10 | FR-02-02 | AD-UC-2.05 | - | BR-RET-03, BR-PRI-01 | Back-end, no screen |
| F-02 | 07 - 12-week Backfill and 180-day Sync | flow-15, flow-16 | UC-2.06 | S-7.06 → S-7.10 | FR-02-07 | - | - | - | Back-end, no screen |
| F-02 | 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.07 | S-6.11 → S-6.15; S-7.14 → S-7.15 | FR-02-04, FR-02-08 | AD-UC-2.07 | - | - | Back-end, no screen |
| F-02 | 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.08 | S-6.20 → S-6.24; S-7.16 → S-7.17 | FR-02-03, FR-02-05, FR-02-08 | AD-UC-2.08 | - | BR-COM-01 | Back-end, no screen |
| F-02 | 06 - Calculate Weekly Market Price; 07 - 12-week Backfill and 180-day Sync | - | UC-2.09 | S-6.25 → S-6.27; S-7.18 → S-7.19 | FR-02-06, FR-02-08 | AD-UC-2.09 | - | BR-PRC-01, BR-CONF-01, BR-COM-01 | Back-end, no screen |
| F-02 | 07 - 12-week Backfill and 180-day Sync | flow-08, flow-12 | UC-2.10 | S-7.01 → S-7.05, S-7.20, S-7.21 | FR-02-07, FR-02-08 | AD-UC-2.10 | S-F01-01, S-F02-01 |  |  |
| F-03 | 08 - Submit Sale Request | flow-01 | UC-3.01 | S-8.01 → S-8.10 | FR-03-01 | AD-UC-3.01 | S-F03-01 | BR-ODO-01, BR-RET-04 |  |
| F-03 | 08 - Submit Sale Request | flow-23, flow-24 | UC-3.02 | S-8.11 → S-8.14 | FR-03-02 | AD-UC-3.02 | S-F03-01 | BR-LEG-01, BR-RET-04 | Included by UC-3.01 |
| F-03 | 08 - Submit Sale Request | flow-19, flow-20 | UC-3.03 | S-8.15 → S-8.18 | FR-03-03 | AD-UC-3.03 | S-F03-01 | BR-LEG-01, BR-RET-04 | Included by UC-3.01 |
| F-03 | 08 - Submit Sale Request | flow-21, flow-22 | UC-3.04 | S-8.19 → S-8.22 | FR-03-04 | AD-UC-3.04 | S-F03-01 | BR-LEG-01, BR-RET-04 | Included by UC-3.01 |
| F-03 | 08 - Submit Sale Request | flow-09, flow-10 | UC-3.05 | S-8.23 → S-8.31 | FR-03-05 | AD-UC-3.05 | S-F03-01 | BR-RET-04 | Included by UC-3.01 |
| F-03 | 09 - Staff Review and Car Owner Preliminary Quote | flow-09, flow-10 | UC-3.06 | S-9.01 → S-9.10 | FR-03-06, FR-03-07 | AD-UC-3.06 | S-F03-02, S-F03-03 | BR-LEG-01, BR-RET-04 | Carpla CRM (staff side) |
| F-03 | 09 - Staff Review and Car Owner Preliminary Quote | flow-11, flow-07 | UC-3.07 | S-9.11 → S-9.24 | FR-03-08, FR-03-09 | - | S-F03-03 | BR-QUO-01, BR-RET-04 | flow-07 is the push notification to the car owner (S-9.24); no AD (Should) |
| F-03 | 09 - Staff Review and Car Owner Preliminary Quote | flow-07 | UC-3.08 | S-9.25 → S-9.30 | FR-03-10 | - | S-F03-04 | BR-RET-04 | FR-03-09 is the trigger; no AD (Should) |
 
## Gaps found while building this table
 
| # | Gap | Where to fix |
|---|---|---|
| 1 | CTX: flow-06 "Pre-filled Carpla quote form" is not used by any use case, FR or sequence message | Context diagram and flow list, or add it to UC-3.01 |
| 2 | BR-RET-03 has two meanings: W0 defines it for the marketplace sync (6 hours apart); FR-01-07 uses it for the invoice retry (2 seconds apart) | W0 Table 5 or W1 FR-01-07 |
| 3 | FR-01-08 cites BR-SOH-06, which is not in W0 Table 5 | W0 Table 5 |
| 4 | W1 FR-01-02 lists flow-05 only; identification data comes from VETC (flow-12), as in FR-01-03 | W1 FR-01-02 |
| 5 | Screen List maps no screen to UC-1.02 | Screen List (S-F01-02 likely) |
| 6 | W1 maps FR-02-05 (confidence) to UC-2.08, but confidence is assigned in UC-2.09 (S-6.26) | W1 FR-02-05 |
| 7 | W1 gives FR-02-03 as S-6.11 → S-6.13, which are listing retrieval and normalisation; comparable-vehicle selection is S-6.20 → S-6.24 | W1 FR-02-03 |
| 8 | W1 SEQ column for FR-03-01 to FR-03-10 says "S-08 (...)" or "S-09 (...)" instead of S-8.xx ranges; these ranges are now available above | W1 FR-03 rows |
| 9 | UC-2.11 Stop Tracking and its sequence diagram no longer exist in the use case and sequence files, so they are removed from this table | Confirm with Feature 2 owners |
 
