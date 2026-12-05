# Use Case Diagram: Vehicle Identification & Status

| Field | Value |
|---|---|
| Version | v2 |
| Actors | Car Owner, VETC, Carpla Service, Electronic Invoice Portal, Electric Vehicle Charging Stations, Vehicle Inspection Portal, Traffic Fine Lookup Portal, Secured Transaction Registry Portal |

```mermaid
flowchart LR
    %% Actors
    CarOwner(["👤<br/>Car Owner"])
    VETC(["👤<br/>VETC"])
    CarplaService(["👤<br/>Carpla Service"])
    EInvoicePortal(["👤<br/>Electronic Invoice<br/>Portal"])
    EVCharging(["👤<br/>Electric Vehicle<br/>Charging Stations"])
    InspectionPortal(["👤<br/>Vehicle Inspection<br/>Portal"])
    TrafficFinePortal(["👤<br/>Traffic Fine<br/>Lookup Portal"])
    SecuredRegistry(["👤<br/>Secured Transaction<br/>Registry Portal"])

    %% System Boundary
    subgraph VehicleIDStatus ["Verified Vehicle Report System - Vehicle Identification & Status"]
        direction TB
        UC01(["UC-1.01: Enter VIN to initialize Report"])
        UC02(["UC-1.02: View Vehicle Identification"])
        UC03(["UC-1.03: View Verified Minimum Mileage"])
        UC04(["UC-1.04: View Maintenance & Repair History in Carpla Service"])
        UC05(["UC-1.05: Upload External Maintenance & Repair Invoices"])
        UC06(["UC-1.06: View Battery State of Health (SoH)"])
        UC07(["UC-1.07: Refresh Legal Status"])
        UC08(["UC-1.08: View Inspection Status"])
        UC09(["UC-1.09: View Unpaid Traffic Fine Status"])
        UC10(["UC-1.10: View Mortgage Status"])

        UC05 -. "<<extend>>" .-> UC04
        UC07 -. "<<include>>" .-> UC08
        UC07 -. "<<include>>" .-> UC09
        UC07 -. "<<include>>" .-> UC10
    end

    %% Primary Actor Associations
    CarOwner --- UC01
    CarOwner --- UC02
    CarOwner --- UC03
    CarOwner --- UC04
    CarOwner --- UC05
    CarOwner --- UC06
    CarOwner --- UC07
    CarOwner --- UC08
    CarOwner --- UC09
    CarOwner --- UC10

    %% Secondary Actor Associations
    UC02 --- VETC
    UC03 --- VETC
    UC04 --- CarplaService
    UC05 --- EInvoicePortal
    UC06 --- EVCharging
    UC08 --- InspectionPortal
    UC09 --- TrafficFinePortal
    UC10 --- SecuredRegistry

    %% Styling
    style VehicleIDStatus fill:#FFFFE0,stroke:#999999,stroke-width:1px
    classDef uc fill:#ECECFF,stroke:#9370DB,stroke-width:1px,color:#161B2E
    classDef actor fill:none,stroke:none,color:#161B2E
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07,UC08,UC09,UC10 uc
    class CarOwner,VETC,CarplaService,EInvoicePortal,EVCharging,InspectionPortal,TrafficFinePortal,SecuredRegistry actor

```
The full use case inventory, with features and login rules, is W0 Table 1 in
[w0-scope.md](/docs/function-list/w0-scope.md).
