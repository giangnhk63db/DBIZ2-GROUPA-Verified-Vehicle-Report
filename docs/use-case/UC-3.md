# Use Case Diagram: Sale Requests and Preliminary Quotes

| Field | Value |
|---|---|
| Version | v2 |
| Actors | Car Owner, Vehicle Inspection Portal, Traffic Fine Lookup Portal, Secured Transaction Registry Portal, Carpla Staff |

Use Case 3 is drawn as two diagrams because the two sides have different actors, system boundaries and responsibilities. The Car Owner System handles sale request submission and the reception of the preliminary quote (Diagram 3A). The Carpla Staff System handles report review and preliminary quote sending (Diagram 3B). Both diagrams belong to the same business flow: the car owner submits a request (UC-3.01, UC-3.06), the staff review it and send a quote (UC-3.07), and the car owner receives and views the quote (UC-3.08). All use case IDs keep the UC-3 numbering.

## Use Case Diagram 3A: Car Owner System - Request Sale & Preliminary Quote"
```mermaid
usecase-beta
    direction LR

    actor CarOwner("Car Owner")
    actor CarplaCRM("Carpla CRM (Staff System)")
    actor InspectionPortal("Vehicle Inspection Portal")
    actor TrafficFinePortal("Traffic Fine Lookup Portal")
    actor SecuredRegistry("Secured Transaction Registry Portal")

    systemBoundary CarOwnerApp["Verified Vehicle Report System - Request Sale & Preliminary Quote"]
        UC01("UC-3.01: Enter Sale Request Information and Submit")
        UC03("UC-3.03: Update Inspection Status")
        UC04("UC-3.04: Update Unpaid Traffic Fine Status")
        UC05("UC-3.05: Update Mortgage Status")
        UC06("UC-3.06: Package and Forward Verified Vehicle Report to Carpla CRM")
        UC08("UC-3.08: Receive Preliminary Quote from Carpla Staff and View Preliminary Quote")
    end

    CarOwner -- UC01
    CarOwner -- UC08
    UC03 -- InspectionPortal
    UC04 -- TrafficFinePortal
    UC05 -- SecuredRegistry
    UC06 -- CarplaCRM
    UC08 -- CarplaCRM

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
    actor CarOwnerSystem("Verified Vehicle Report System (Car Owner System)")

    systemBoundary StaffApp["Carpla Staff System - Review & Quote"]
        UC07("UC-3.07: Review Verified Vehicle Report and Send Preliminary Quote")
    end

    CarplaStaff -- UC07
    UC07 -- CarOwnerSystem
```

The full use case inventory, with features and login rules, is W0 Table 1 in
[w0-scope.md](../Functionlist/w0-scope.md).
