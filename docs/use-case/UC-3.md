# Use Case Diagram: Sale Request and Preliminary Quote

| Field | Value |
|---|---|
| Version | v4 |
| Actors | Car Owner, Vehicle Inspection Portal, Traffic Fine Lookup Portal, Secured Transaction Registry Portal, Carpla Staff |

Use Case 3 is drawn as two diagrams because the two sides have different actors, system boundaries and responsibilities. The TASCO Mobility System handles sale request submission, the legal status updates, the packaging and forwarding of the report, and the car owner's view of the preliminary quote (Diagram 3A). The Carpla CRM handles the report review and the preliminary quote sending (Diagram 3B). Both diagrams belong to the same business flow: the car owner submits a request (UC-3.01), the system updates the inspection, unpaid traffic fine and mortgage status (UC-3.02, UC-3.03, UC-3.04) and forwards the package to Carpla CRM (UC-3.05), the staff review the report (UC-3.06) and send a quote (UC-3.07), and the car owner selects to views the quote (UC-3.08).

## Use Case Diagram 3A: Car Owner System - Request Sale & Preliminary Quote
```mermaid
usecase-beta
    direction LR

    actor CarOwner("Car Owner")
    actor CarplaCRM("Carpla CRM")
    actor InspectionPortal("Vehicle Inspection Portal")
    actor TrafficFinePortal("Traffic Fine Lookup Portal")
    actor SecuredRegistry("Secured Transaction Registry Portal")

    systemBoundary CarOwnerApp["Verified Vehicle Report - Request Sale & View Preliminary Quote"]
        UC01("UC-3.01: Submit Sale Request")
        UC03("UC-3.03: Update Inspection Status")
        UC04("UC-3.04: Update Unpaid Traffic Fine Status")
        UC05("UC-3.05: Update Mortgage Status")
        UC06("UC-3.06: Package & Forward Verified Vehicle Report and Market Price to Carpla Staff")
        UC09("UC-3.09: View Preliminary Quote")
    end

    CarOwner -- UC01
    CarOwner -- UC09
    UC03 -- InspectionPortal
    UC04 -- TrafficFinePortal
    UC05 -- SecuredRegistry
    UC06 -- CarplaCRM

    UC01 ..> : include UC03
    UC01 ..> : include UC04
    UC01 ..> : include UC05
    UC01 ..> : include UC06
```
## Use Case Diagram 3B: Carpla Staff System - Review & Quote
```mermaid
usecase-beta
    direction LR

    actor CarplaStaff("Carpla Staff")
    actor TASCOSystem("Verified Vehicle Report System")

    systemBoundary StaffApp["Carpla CRM - Review & Quote"]
        UC07("UC-3.07: Review Verified Vehicle Report")
        UC08("UC-3.08: Send Preliminary Quote to Car Owner")
    end

    CarplaStaff -- UC07
    CarplaStaff -- UC08
    UC08 -- TASCOSystem
```

The full use case inventory, with features and login rules, is W0 Table 1 in
[w0-scope.md](../Functionlist/w0-scope.md).
