# Use Case Diagram: Vehicle Identification & Status

| Field | Value |
|---|---|
| Version | v2 |
| Actors | Car Owner, VETC, Carpla Service, Electronic Invoice Portal, Electric Vehicle Charging Stations, Vehicle Inspection Portal, Traffic Fine Lookup Portal, Secured Transaction Registry Portal |

```mermaid
usecase-beta
    direction LR

    actor CarOwner("Car Owner")
    actor VETC("VETC")
    actor CarplaService("Carpla Service")
    actor EInvoicePortal("Electronic Invoice<br/>Portal")
    actor EVCharging("Electric Vehicle<br/>Charging Stations")
    actor InspectionPortal("Vehicle Inspection<br/>Portal")
    actor TrafficFinePortal("Traffic Fine<br/>Lookup Portal")
    actor SecuredRegistry("Secured Transaction<br/>Registry Portal")

    systemBoundary VehicleIDStatus["Verified Vehicle Report System<br/>Vehicle Identification & Status"]
        UC01("UC-1.01: Enter VIN to initialize Report")
        UC02("UC-1.02: View Vehicle Identification")
        UC03("UC-1.03: View Verified Minimum Mileage")
        UC04("UC-1.04: View Maintenance & Repair History in Carpla Service")
        UC05("UC-1.05: Upload External Maintenance & Repair Invoices")
        UC06("UC-1.06: View Battery State of Health (SoH)")
        UC07("UC-1.07: Refresh Legal Status")
        UC08("UC-1.08: View Inspection Status")
        UC09("UC-1.09: View Unpaid Traffic Fine Status")
        UC10("UC-1.10: View Mortgage Status")
    end

    CarOwner -- UC01
    CarOwner -- UC02
    CarOwner -- UC03
    CarOwner -- UC04
    CarOwner -- UC05
    CarOwner -- UC06
    CarOwner -- UC07
    CarOwner -- UC08
    CarOwner -- UC09
    CarOwner -- UC10

    UC02 -- VETC
    UC03 -- VETC
    UC04 -- CarplaService
    UC05 -- EInvoicePortal
    UC06 -- EVCharging
    UC08 -- InspectionPortal
    UC09 -- TrafficFinePortal
    UC10 -- SecuredRegistry

    UC05 ..> : extend UC04
    UC07 ..> : include UC08
    UC07 ..> : include UC09
    UC07 ..> : include UC10

```
The full use case inventory, with features and login rules, is W0 Table 1 in
[w0-scope.md](/docs/function-list/w0-scope.md).
