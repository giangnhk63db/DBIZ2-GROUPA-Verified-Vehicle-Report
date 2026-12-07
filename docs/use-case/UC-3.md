# Use Case Diagram: Sale Request and Preliminary Quote

| Field | Value |
|---|---|
| Version | v3 |
| Actors | Car Owner, Vehicle Inspection Portal, Traffic Fine Lookup Portal, Secured Transaction Registry Portal, Carpla Staff |

Use Case 3 is drawn as two diagrams because the two sides have different actors, system boundaries and responsibilities. The TASCO Mobility System handles sale request submission, the legal status updates, the packaging and forwarding of the report, and the car owner's view of the preliminary quote (Diagram 3A). The Carpla CRM handles the report review and the preliminary quote sending (Diagram 3B). Both diagrams belong to the same business flow: the car owner submits a request (UC-3.01), the system updates the inspection, unpaid traffic fine and mortgage status (UC-3.02, UC-3.03, UC-3.04) and forwards the package to Carpla CRM (UC-3.05), the staff review the report (UC-3.06) and send a quote (UC-3.07), and the car owner views the quote (UC-3.08).

## Use Case Diagram 3A: Car Owner System (Tasco Mobility System) - Request Sale & Preliminary Quote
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
        UC02("UC-3.02: Update Inspection Status")
        UC03("UC-3.03: Update Unpaid Traffic Fine Status")
        UC04("UC-3.04: Update Mortgage Status")
        UC05("UC-3.05: Package & Forward Verified Vehicle Report and Market Price to Carpla Staff")
        UC08("UC-3.08: View Preliminary Quote")
    end

    CarOwner -- UC01
    CarOwner -- UC08
    UC02 -- InspectionPortal
    UC03 -- TrafficFinePortal
    UC04 -- SecuredRegistry
    UC05 -- CarplaCRM

    UC01 ..> : include UC02
    UC01 ..> : include UC03
    UC01 ..> : include UC04
    UC01 ..> : include UC05
```
## Use Case Diagram 3B: Carpla Staff System (Carpla CRM System) - Review & Quote
```mermaid
usecase-beta
    direction LR

    actor CarplaStaff("Carpla Staff")
    actor TASCOSystem("Verified Vehicle Report System")

    systemBoundary StaffApp["Carpla CRM - Review & Quote"]
        UC06("UC-3.06: Review Verified Vehicle Report")
        UC07("UC-3.07: Send Preliminary Quote to Car Owner")
    end

    CarplaStaff -- UC06
    CarplaStaff -- UC07
    UC07 -- TASCOSystem
```

The full use case inventory, with features and login rules, is W0 Table 1 in
[w0-scope.md](/docs/function-list/w0-scope.md).
