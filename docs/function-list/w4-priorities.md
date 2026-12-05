# W4 Priorities: Verified Vehicle Report
Cut by lowering priority, never by lowering effort. Every change names its rule.

| Rule | MoSCoW meaning | Test question |
|---|---|---|
| R1 · Must | The release has no viable use without it | If it is absent on delivery day, is the release unusable? |
| R2 · Should | Important, but a workaround exists | Painful to leave out, yet the solution still works? |
| R3 · Could | Desirable, low impact if dropped | Would anyone notice within the first month? |
| R4 · Won't | Agreed as out of scope for this release | Did the client accept deferring it, and is it in W0 Table 3? |

| Feature | L2 ID | L2 function name | Initial priority | Effective priority | Justification (required if changed) | Person-hours | Cost (VND) |
|---|---|---|---|---|---|---|---|
| F-01 | FR-01-01 | Enter VIN to initialize Report | Must | Must |  | 8.8 | 2.440.000 |
| F-01 | FR-01-02 | View Vehicle Identification | Must | Must |  | 6.6 | 1.780.000 |
| F-01 | FR-01-03 | View Verified Minimum Mileage | Must | Must |  | 11.2 | 3.160.000 |
| F-01 | FR-01-04 | View Maintenance and Repair History in Carpla Service | Must | Must |  | 5.4 | 1.420.000 |
| F-01 | FR-01-05 | Upload External Maintenance and Repair Invoices | Should | Should |  | 11.4 | 2.620.000 |
| F-01 | FR-01-06 | Extract invoice data via OCR or parsing | Could | Could |  | 13.6 | 4.080.000 |
| F-01 | FR-01-07 | Cross check invoice authenticity with Electronic Invoice Portal | Could | Could |  | 12.6 | 3.780.000 |
| F-01 | FR-01-08 | View Battery State of Health | Could | Could |  | 37.4 | 11.020.000 |
| F-01 | FR-01-09 | Trigger Refresh Legal Status | Must | Must |  | 2.0 | 400.000 |
| F-01 | FR-01-10 | Check Inspection Status | Must | Must |  | 11.2 | 3.360.000 |
| F-01 | FR-01-11 | Check Unpaid Traffic Fine Status | Should | Should |  | 9.2 | 2.760.000 |
| F-01 | FR-01-12 | Check Mortgage Status | Must | Must |  | 9.2 | 2.760.000 |
| F-01 | FR-01-13 | Display updated comprehensive legal status | Must | Must |  | 5.4 | 1.420.000 |
| F-02 | FR-02-01 | Calculate weekly market price | Must | Must |  | 3.4 | 1.020.000 |
| F-02 | FR-02-02 | Sync listings from partner marketplaces | Must | Must |  | 45.6 | 13.680.000 |
| F-02 | FR-02-03 | Select comparable vehicles | Must | Must |  | 6.8 | 2.040.000 |
| F-02 | FR-02-04 | Normalize and clean listings | Must | Must |  | 17.6 | 5.280.000 |
| F-02 | FR-02-05 | Calculate the confidence | Should | Should |  | 3.4 | 1.020.000 |
| F-02 | FR-02-06 | Calculate market price | Must | Must |  | 13.6 | 4.080.000 |
| F-02 | FR-02-07 | Sync 180-day listing history (firsttime signed-up car) | Could | Could |  | 12.6 | 3.780.000 |
| F-02 | FR-02-08 | Backfill 12-week price history | Could | Could |  | 16.0 | 4.800.000 |
| F-02 | FR-02-09 | View market price | Must | Must |  | 5.4 | 1.420.000 |
| F-02 | FR-02-10 | View 12-week price trend chart | Should | Should |  | 7.4 | 1.820.000 |
| F-03 | FR-03-01 | Enter sale request information and submit | Must | Must |  | 14.2 | 3.860.000 |
| F-03 | FR-03-02 | Update inspection status on sale request | Should | Should |  | 5.4 | 1.420.000 |
| F-03 | FR-03-03 | Update unpaid traffic fine status on sale request | Should | Should |  | 5.4 | 1.420.000 |
| F-03 | FR-03-04 | Update mortgage status on sale request | Should | Should |  | 5.4 | 1.420.000 |
| F-03 | FR-03-05 | Package and forward report and market price to Carpla CRM | Must | Must |  | 18.0 | 5.200.000 |
| F-03 | FR-03-06 | Display sale request list | Must | Must |  | 5.4 | 1.420.000 |
| F-03 | FR-03-07 | Review verified vehicle report | Must | Must |  | 7.4 | 1.820.000 |
| F-03 | FR-03-08 | Send preliminary quote | Should | Should |  | 21.4 | 6.220.000 |
| F-03 | FR-03-09 | Notify car owner of preliminary quote | Should | Should |  | 9.2 | 2.760.000 |
| F-03 | FR-03-10 | Receive and view preliminary quote | Should | Should |  | 5.4 | 1.420.000 |

No priority has been changed yet: the New priority column is empty, so every effective priority equals the initial priority.
