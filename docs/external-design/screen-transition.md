# Screen Transition: Tasco Mobility (Car Passport)

## 1. Car owner

```mermaid
---
config:
  layout: elk
  elk:
    mergeEdges: false
    nodePlacementStrategy: NETWORK_SIMPLEX
  flowchart:
    nodeSpacing: 120
    rankSpacing: 260
    padding: 50
---
flowchart LR
  entry(["Entry: Car owner signed in<br>to Tasco Mobility"])
  entry_quote(["Entry: Carpla staff<br>sent quote"])

  S00_01["S-F00-01<br>Home"]

  S01_01["S-F01-01<br>Create Vehicle Report<br>(Enter VIN)"]
  S01_02["S-F01-02<br>Vehicle Profile"]
  S01_03["S-F01-03<br>Verified Minimum Mileage"]
  S01_05["S-F01-05<br>Maintenance History"]
  S01_06["S-F01-06<br>Battery Health (SoH)"]

  S02_01["S-F02-01<br>Market Price &<br>12-Week Trend"]

  S03_01["S-F03-01<br>Submit Sale Request"]
  S03_04["S-F03-04<br>View Preliminary Quote"]

  entry --> S00_01

  S00_01 -->|"clicks Create Verified<br>Vehicle Report"| S01_01
  S00_01 -->|"selects an<br>existing vehicle"| S01_02
  S01_01 -->|"[VIN accepted,<br>profile created]"| S01_02
  S01_01 -.->|"back"| S00_01
  S01_02 -.->|"back"| S00_01

  S01_02 -->|"clicks View details<br>(Minimum mileage)"| S01_03
  S01_03 -.->|"back"| S01_02

  S01_02 -->|"clicks View all<br>(Maintenance and repair history)"| S01_05
  S01_05 -->|"uploads invoice<br>[timeline updated]"| S01_05
  S01_05 -.->|"back"| S01_02

  S01_02 -->|"clicks View all<br>(Battery health)"| S01_06
  S01_06 -.->|"back"| S01_02

  S01_02 -->|"clicks Refresh<br>[legal status updated]"| S01_02

  S01_02 -->|"clicks View trend"| S02_01
  S02_01 -.->|"back"| S01_02

  S01_02 -->|"clicks Submit<br>sale request"| S03_01
  S03_01 -.->|"back"| S01_02
  S03_01 -->|"enters current mileage, desired price,<br>phone number, clicks Submit<br>[sale request saved]"| S01_02

  entry_quote -->|"[quote sent]"| S03_04
  S03_04 -.->|"back"| S01_02

  classDef screen fill:#f2c9c9,stroke:#8b1a10,stroke-width:2px,color:#000;
  classDef entryNode fill:#fdf0b8,stroke:#c9a400,stroke-width:2px,color:#000;
  class S00_01,S01_01,S01_02,S01_03,S01_05,S01_06,S02_01,S03_01,S03_04 screen;
  class entry,entry_quote entryNode;
```

Main task "submit a sale request": S-F00-01 → S-F01-02 → S-F03-01 → success state (returns to S-F01-02). Two screens from the Vehicle Profile.

In-screen actions (they stay on the same screen, so they are not drawn as arrows):
- S-F01-05: uploads an invoice → [timeline updated] (UC-1.05).
- S-F01-02: Refresh → [legal status updated] (UC-1.07).

## 2. Carpla staff

```mermaid
mermaid  
flowchart TB
  entry_staff(["Entry: Carpla staff opens the<br>sale request list in Carpla CRM"])
  S03_02["S-F03-02<br>Sale Request List"]
  S03_03["S-F03-03<br>Sale Request Detail &<br>Preliminary Quote"]
  exit_staff(["Exit: Carpla CRM"])

  entry_staff -->|"opens the list"| S03_02
  S03_02 -->|"clicks Xem xét / Xem<br>on a request row"| S03_03
  S03_03 -.->|"back"| S03_02
  S03_03 -->|"sends quote,<br>closes success popup"| S03_02
  S03_02 -.->|"back"| exit_staff

  classDef screen fill:#f2c9c9,stroke:#8b1a10,stroke-width:2px,color:#000;
  classDef entryNode fill:#fdf0b8,stroke:#c9a400,stroke-width:2px,color:#000;
  class S03_02,S03_03 screen;
  class entry_staff,exit_staff entryNode;
```

## Checks

- Every screen in the Screen List appears: yes (11 of 11). The IDs skip S-F01-04, please confirm this is intended.
- Every screen reachable from an entry point: yes.
- No dead ends: yes. Every screen has a "back" arrow or a forward arrow.
- Usage-flow paths: every arrow of [usage-flow.md](usage-flow.md) has a path (table below).
- Every use case with a human actor appears on a screen (table "Use case to screen").
- Use cases triggered by the Weekly timer (UC-2.03 to UC-2.09) run in the background, have no screen and are not drawn.
- Cross-actor link: when Carpla staff send a quote (S-F03-03), the car owner gets the entry point "Carpla staff sent quote" → S-F03-04.
- The two actors share no screens, so one diagram per actor works. The car owner side has 9 screens, which is still readable on one diagram.

## Usage-flow paths

| Actor | Usage-flow arrow | Path on this diagram |
|---|---|---|
| Car Owner | UC-1.01 to UC-1.02 | S-F01-01 Create Vehicle Report → S-F01-02 Vehicle Profile ("[VIN accepted, profile created]") |
| Car Owner | UC-1.02 to UC-1.03 | S-F01-02 → S-F01-03 Verified Minimum Mileage ("View details") |
| Car Owner | UC-1.02 to UC-1.04 | S-F01-02 → S-F01-05 Maintenance History ("View all") |
| Car Owner | UC-1.04 to UC-1.05 | Same screen: S-F01-05 (uploads invoice → [timeline updated]) |
| Car Owner | UC-1.02 to UC-1.06 | S-F01-02 → S-F01-06 Battery Health (SoH) ("View all") |
| Car Owner | UC-1.02 to UC-1.07 | Same screen: S-F01-02 (Refresh → [legal status updated]) |
| Car Owner | UC-1.07 to UC-1.08 / UC-1.09 / UC-1.10 | Same screen: S-F01-02 (inspection, unpaid fine and mortgage status are shown in the legal status section) |
| Car Owner | UC-1.02 to UC-2.01 | Same screen: S-F01-02 (market price summary) |
| Car Owner | UC-2.01 to UC-2.02 | S-F01-02 → S-F02-01 Market Price & 12-Week Trend ("View trend") |
| Car Owner | UC-1.02 to UC-3.01 | S-F01-02 → S-F03-01 Submit Sale Request ("Submit sale request") |
| Car Owner | UC-3.01 to UC-3.02 / UC-3.03 / UC-3.04 | Same screen: S-F03-01 (inspection, unpaid fine and mortgage status are updated in the form) |
| Car Owner | UC-3.01 to UC-3.05 | S-F03-01 → S-F01-02 ("[sale request saved] Submit"); the report is packaged and forwarded in the background |
| Carpla Staff | UC-3.05 to UC-3.06 | Entry "Opens the sale request list in Carpla CRM" → S-F03-02 Sale Request List → S-F03-03 ("Xem xét / Xem") |
| Carpla Staff | UC-3.06 to UC-3.07 | Same screen: S-F03-03 Sale Request Detail & Preliminary Quote |
| Carpla Staff | UC-3.07 to UC-3.08 | S-F03-03 → S-F03-02 ("[quote sent] closes success popup"); the car owner then enters through "Carpla staff sent quote" → S-F03-04 |

## Use case to screen

| Use case | Actor | Screen |
|---|---|---|
| UC-1.01 Enter VIN to initialize Report | Car Owner | S-F01-01 |
| UC-1.02 View Vehicle Identification | Car Owner | S-F01-02 |
| UC-1.03 View Verified Minimum Mileage | Car Owner | S-F01-03 |
| UC-1.04 View Maintenance & Repair History in Carpla Service | Car Owner | S-F01-05 |
| UC-1.05 Upload External Maintenance & Repair Invoices | Car Owner | S-F01-05 |
| UC-1.06 View Battery State of Health (SoH) | Car Owner | S-F01-06 |
| UC-1.07 Refresh Legal Status | Car Owner | S-F01-02 |
| UC-1.08 View Inspection Status | Car Owner | S-F01-02 |
| UC-1.09 View Unpaid Traffic Fine Status | Car Owner | S-F01-02 |
| UC-1.10 View Mortgage Status | Car Owner | S-F01-02 |
| UC-2.01 View Market Price | Car Owner | S-F01-02, S-F02-01 |
| UC-2.02 View 12-Week Price Trend Chart | Car Owner | S-F02-01 |
| UC-2.03 to UC-2.09 (Weekly timer) | Weekly timer | No screen (background) |
| UC-2.10 Backfill 12-Week Price History | Car Owner | S-F02-01 (data shown on the trend chart) |
| UC-3.01 Enter Sale Request Information and Submit | Car Owner | S-F03-01 |
| UC-3.02 Update Inspection Status | Car Owner | S-F03-01 |
| UC-3.03 Update Unpaid Traffic Fine Status | Car Owner | S-F03-01 |
| UC-3.04 Update Mortgage Status | Car Owner | S-F03-01 |
| UC-3.05 Package and Forward Verified Vehicle Report to Carpla Staff | Car Owner | S-F03-01 (submit), then S-F03-02 for staff |
| UC-3.06 Review Verified Vehicle Report | Carpla Staff | S-F03-02, S-F03-03 |
| UC-3.07 Send Preliminary Quote to Car Owner | Carpla Staff | S-F03-03 |
| UC-3.08 View Preliminary Quote | Car Owner | S-F03-04 |
