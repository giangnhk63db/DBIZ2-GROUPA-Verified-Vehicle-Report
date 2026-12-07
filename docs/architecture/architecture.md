# Architecture: Verified Vehicle Report

| Field | Value |
| ----- | ----- |
| Version | V3 Reviewed |
| Inputs | [CVCA](/docs/context/cvca.md), [Context Diagram](/docs/context/context-diagram.md), [Use Case Diagram](/docs/use-case) |

## 1. System requirements

| ID | Stakeholder | Stakeholder requirement | Problem | CVCA flow |
| ----- | ----- | ----- | ----- | ----- |
| StR-01 | Car Owner | Car owners shall be able to get a unified verified vehicle report app to manage all their car information. | P-1, P-2 | VETC, Carpla Service, EV charging stations, 3 lookup portals → Tasco Mobility; Car Owner → Tasco Mobility "request to create a verified vehicle report"; Tasco Mobility → Car Owner "unified verified vehicle report" |
| StR-02 | Car Owner | Car owners shall be able to see the market price of their car and its trend. | P-3 | Nextgen Việt Nam, Chợ Tốt → Tasco Mobility; Tasco Mobility → Car Owner "market price" |
| StR-03 | Car Owner | Car owners shall be able to send a sale request with most information already filled in from the report. | P-4 | Car Owner → Tasco Mobility "sale request"; Tasco Mobility → Car Owner "automatically filled selling form" |
| StR-04 | Car Owner | Car owners shall be able to receive a more accurate preliminary quote for their sale request. | P-5 | Tasco Mobility → Car Owner "more accurate preliminary quote" |

| ID | System requirement | From |
| ----- | ----- | ----- |
| SyR-01 | The system shall let a Car Owner create a vehicle record by entering the 17-character VIN. | StR-01 |
| SyR-02 | The system shall retrieve the identification data of the vehicle from VETC and show it to the Car Owner. | StR-01 |
| SyR-03 | The system shall retrieve the toll passage history from VETC, calculate the verified minimum mileage and show it to Car Owner. | StR-01 |
| SyR-04 | The system shall retrieve the maintenance and repair history from Carpla Service and show it to the Car Owner. | StR-01 |
| SyR-05 | The system shall retrieve charging session data and show the battery state of health to car owner, for electric vehicles only. | StR-01 |
| SyR-06 | The system shall let a Car Owner upload external maintenance and repair invoices. | StR-01 |
| SyR-07 | The system shall extract the key data field from each uploaded invoice. | StR-01 |
| SyR-08 | The system shall check the authenticity of each invoice through the Electronic Invoice Lookup Portal and add only valid invoices to the maintenance history. | StR-01 |
| SyR-09 | The system shall let a Car Owner refresh the legal status of the vehicle. | StR-01 |
| SyR-10 | The system shall retrieve the inspection status from the Vehicle Inspection Portal. | StR-01 |
| SyR-11 | The system shall retrieve the traffic fine status from the Traffic Fine Lookup Portal. | StR-01 |
| SyR-12 | The system shall retrieve the mortgage status from the Secured Transaction Registry Portal. | StR-01 |
| SyR-13 | The system shall synchronize used car price listings from Nextgen Việt Nam and Chợ Tốt every week. | StR-02 |
| SyR-14 | The system shall select comparable listings and remove invalid listings before pricing. | StR-02 |
| SyR-15 | The system shall calculate the weekly market price range and a confidence level for each tracked car. | StR-02 |
| SyR-16 | The system shall show the Car Owner the latest market price, its confidence level and the 12-week price trend. | StR-02 |
| SyR-17 | The system shall build the 12-week price history when a car model is tracked for the first time. | StR-02 |
| SyR-18 | The system shall block a sell request when the declared mileage is more than 20% below the minimum mileage from VETC, until the owner declares the mileage again. | StR-04 |
| SyR-19 | The system shall fill the selling form automatically from the vehicle record. | StR-03 |
| SyR-20 | The system shall let a Car Owner submit a sell request, re-check the legal status, and make the verified report and the latest market price available to Carpla staff. | StR-03, StR-04 |
| SyR-21 | The system shall let Carpla staff review the sell request with its verified report and market price. | StR-04 |
| SyR-22 | The system shall let Carpla staff send a preliminary quote for a sell request. | StR-04 |
| SyR-23 | The system shall show the preliminary quote to the Car Owner. | StR-04 |

## 2. Functional design

| Function | Serves |
| ----- | ----- |
| Create the vehicle record from a VIN | SyR-01 |
| Get identification data, toll passage history and verified minimum mileage from VETC | SyR-02, SyR-03 |
| Get maintenance and repair history from Carpla Service | SyR-04 |
| Calculate the battery condition from charging data | SyR-05 |
| Upload and keep external invoice files | SyR-06 |
| Extract data from invoices | SyR-07 |
| Verify invoice authenticity and merge valid invoices into the history | SyR-08 |
| Refresh legal status (inspection, unpaid traffic fines, mortgage status) from the three lookup portals | SyR-09, SyR-10, SyR-11, SyR-12 |
| Synchronize listings every week | SyR-13 |
| Select comparable listings and clean invalid listings | SyR-14 |
| Calculate the weekly market price and confidence level | SyR-15 |
| Show market price, confidence level and trend | SyR-16 |
| Build the 12-week price history | SyR-18 |
| Check the declared mileage against VETC | SyR-19 |
| Fill the selling form automatically | SyR-20 |
| Submit a sell request, update legal status, package the report and price | SyR-21 |
| Show the sell request to Carpla staff | SyR-22 |
| Store the preliminary quote and show it to the Car Owner | SyR-23, SyR-24 |
| Start weekly jobs on time | SyR-13, SyR-15 |
| Send notifications | SyR-21, SyR-23 |
| Call external data sources | SyR-02, 03, 04, 05, 08, 10, 11, 12, 13 |

## 3. Physical design

``` mermaid
flowchart TB
  subgraph P["Presentation layer"]
    direction LR
    APP["TASCO Mobility app (Verified Vehicle Report): Car Owner screens"]
    STAFF["Carpla CRM (Carpla staff screens entering preliminary price): Carpla staff screens"]
  end
  subgraph B["Business layer"]
    direction LR
    VR["Vehicle report service"]
    INV["Invoice service"]
    LEG["Legal status update service"]
    MP["Market price service"]
    SELL["Sell request service"]
    SCH["Scheduler"]
    NOT["Notification service"]
  end
  subgraph D["Data access layer"]
    direction LR
    DB[("Vehicle Report database")]
  end
  subgraph X["External systems and Tasco group systems"]
    direction LR
    VETC["VETC"]
    CS["Carpla Service"]
    EVC["EV charging stations"]
    INSP["Vehicle Inspection Portal"]
    FINE["Traffic Fine Lookup Portal"]
    REG["Secured Transaction Registry Portal"]
    EINV["Electronic Invoice Lookup Portal"]
    NEXT["Nextgen Việt Nam"]
    CHO["Chợ Tốt"]
  end
  P --> B
  B --> D
  SCH --> MP
  INV --> VR
  VR --> LEG
  SELL --> LEG
  SELL --> NOT
  SELL --> VR
  SELL --> MP
  VR -.-> VETC
  VR -.-> CS
  VR -.-> EVC
  INV -.-> EINV
  LEG -.-> INSP
  LEG -.-> FINE
  LEG -.-> REG
  MP -.-> NEXT
  MP -.-> CHO
```

Solid arrows run from layer to layer; dotted arrows go to external systems. Inside the business layer, the Scheduler starts the Market price service every week, the Invoice service merges valid invoices into the vehicle record, and the Sell request service asks the Legal status service to update and uses the Notification service to notify the the Carpla staff about the sell request. Each service calls its own external systems directly.

| Function | Element | Layer |
| ----- | ----- | ----- |
| Create the vehicle record from a VIN | Vehicle report service | Business |
| Get identification data, toll passage history and verified minimum mileage from VETC | Vehicle report service, calls VETC | Business, external |
| Get maintenance and repair history from Carpla Service | Vehicle report service, calls Carpla Service | Business, external |
| Calculate the battery condition from charging data | Vehicle report service, calls EV charging stations | Business, external |
| Upload and keep external invoice files | Invoice service, Vehicle Report database | Business, Data access |
| Extract data from invoices | Invoice service | Business |
| Verify invoice authenticity and merge valid invoices into the history | Invoice service, calls Electronic Invoice Lookup Portal, merges through Vehicle report service | Business, external |
| Refresh legal status including inspection, unpaid traffic fines, mortgage from the three lookup portals | Vehicle report service starts the refresh, Legal status update service calls Vehicle Inspection Portal, Traffic Fine Lookup Portal and Secured Transaction Registry Portal | Business, external |
| Synchronize listings every week | Market price service, calls Nextgen Việt Nam and Chợ Tốt | Business, external |
| Select comparable listings and clean invalid listings | Market price service | Business |
| Calculate the weekly market price and confidence level | Market price service | Business |
| Show market price, confidence level and trend | Market price service | Business |
| Stop price tracking | Market price service | Business |
| Build the 12-week price history | Market price service | Business |
| Check the declared mileage against VETC | Sell request service, reads from Vehicle report service | Business |
| Fill the selling form automatically | Sell request service, reads from Vehicle report service | Business |
| Submit a sell request, update legal status, package the report and price | Sell request service, calls Legal status update service, reads from Vehicle report service and Market price service | Business |
| Show the sell request to Carpla staff | Carpla CRM screens (ADR-003) | Presentation |
| Store the preliminary quote and show it to the Car Owner | Sell request service, Carpla CRM screens (ADR-003) | Business, Presentation |
| Start weekly jobs on time | Scheduler starts Market price service (ADR-002) | Business |
| Send notifications | Notification service | Business |
| Keep vehicle records, invoices and invoice files, legal status, listings, price records, sell requests, quotes | Vehicle Report database | Data access |

## 4. Decisions

| ADR | Decision | Status |
| ----- | ----- | ----- |
| [ADR-001](/docs/architecture/adr/ADR-001-inside-tasco-mobility-app.md) | Build the feature inside the existing TASCO Mobility app, no separate app | Accepted |
| [ADR-002](/docs/architecture/adr/ADR-002-scheduler.md) | Add a scheduler for the weekly listing synchronization and price calculation | Accepted |
| [ADR-003](/docs/architecture/adr/ADR-003-carpla-crm-for-staff.md) | Carpla staff review the sell request and enter the preliminary quote in Carpla’s existing CRM (Customer Relationship Management), no new staff website in this system. These functions for staff is integrated in Carpla CRM. We also design screens and documents for this in this project scope. | Accepted |
| [ADR-004](/docs/architecture/adr/ADR-004-direct-external-calls.md) | Each service calls its own external systems directly, with no shared connector | Accepted |
| [ADR-005](/docs/architecture/adr/ADR-005-invoice-files-in-database.md) | Keep invoice files in the Vehicle Report database | Accepted |
| [ADR-006](/docs/architecture/adr/ADR-006-legal-status-update-service.md) | Put the legal status check in its own service, used by both the Vehicle report service and the Sell request service | Accepted |

