# Use Case Diagram: Overview

| Field | Value |
|---|---|
| Version | v2 |
| Actors | Car owner |

```mermaid
usecase-beta
    direction LR

    actor Owner("Car owner")

    systemBoundary Overview["Verified Vehicle Report - Overview"]
        UC01("UC-0.01: Create Vehicle Report")
        UC02("UC-0.02: View Vehicle Identification & Status")
        UC03("UC-0.03: View Market Price")
        UC04("UC-0.04: Sale Request & Preliminary Quote")
    end

    Owner -- UC01
    Owner -- UC02
    Owner -- UC03
    Owner -- UC04

    UC02 ..> : include UC01
    UC03 ..> : include UC01
    UC04 ..> : include UC01
```
Use Case 0 is the overview of the Verified Vehicle Report system . It shows, in one diagram, the four main things the car owner can do (create a vehicle report, view vehicle identification and status, view the market price, and send a sale request to receive a preliminary quote). Three detailed use case diagrams: Use Case 1, Use Case 2 and Use Case 3 break these down into the individual use cases UC-1.xx, UC-2.xx and UC-3.xx. Every overview use case includes UC-0.01, because the vehicle report must exist before the other functions can be used.
