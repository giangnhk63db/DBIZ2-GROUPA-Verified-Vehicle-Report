# Context Diagram: Verified Vehicle Report

| Field | Value |
|---|---|
| Version | v2 |
| Built from | [CVCA](/docs/context/cvca.md) |


```mermaid
flowchart TB
   subgraph TASCO["TASCO CORPORATION"]
       direction LR
       VETC["VETC"]
       CARPLA_SV["Carpla Service"]
   end

   subgraph PARTNER["PARTNER"]
       direction LR
       EVCS["Electric Vehicle<br/>Charging Stations"]
       NEXTGEN["Nextgen Việt Nam"]
       CHOTOT["Chợ Tốt - Carousell Group"]
   end

   P(["<b>Verified Vehicle Report (Tasco Mobility System) </b>"])
   OWNER["Car Owner"]
   STAFF["Carpla Staff"]

   subgraph GOV["GOVERNMENT"]
       direction LR
       EINV["Electronic Invoice<br/>Portal"]
       FINE["Traffic Fine Lookup<br/>Portal"]
       STR["Secured Transaction<br/>Registry Portal"]
       INSP["Vehicle Inspection<br/>Portal"]
   end

   VETC -->|"Identification data &<br/>toll passage history"| P
   CARPLA_SV -->|"Maintenance &<br/>repair history"| P

   EVCS -->|"Charging session data"| P
   NEXTGEN -->|"Used-car listing data<br/>(Brand, model; Manufacturing year, mileage, price;<br/>Posting date, listing status, removal date)"| P
   CHOTOT -->|"Used-car listing data<br/>(Brand, model; Manufacturing year, mileage, price;<br/>Posting date, listing status, removal date)"| P

   OWNER -->|"Sale request<br/>(mileage, phone number, desired price)"| P
   OWNER -->|"VIN"| P
   OWNER -->|"External invoice (optional)"| P
   OWNER -->|"Refresh request"| P

   P -->|"Verified vehicle report"| OWNER
   P -->|"Pre-filled Carpla quote form"| OWNER
   P -->|"Preliminary quote"| OWNER
   P -->|"Market price & 12-week price chart"| OWNER

   P -->|"Sale request<br/>(mileage, phone number, desired price)"| STAFF
   P -->|"Verified vehicle report & market price<br/>(identification & vehicle status)"| STAFF
   STAFF -->|"Preliminary quote"| P

   P -->|"Seller tax code, invoice number,<br/>total amount, invoice date"| EINV
   EINV -->|"Invoice authenticity result"| P

   P -->|"License plate"| FINE
   FINE -->|"Traffic fine status"| P

   P -->|"VIN"| STR
   STR -->|"Mortgage status"| P

   P -->|"License plate, VIN"| INSP
   INSP -->|"Inspection status"| P

   classDef process fill:#fcefc7,stroke:#b8862b,stroke-width:2px,color:#000
   classDef tasco fill:#fdf1cf,stroke:#c9a227,color:#000
   classDef partner fill:#d9f7fb,stroke:#1a1aa6,color:#000
   classDef owner fill:#9fc5e8,stroke:#1a1aa6,color:#000
   classDef pink fill:#f4cccc,stroke:#cc4a6a,color:#000

   class P process
   class VETC,CARPLA_SV tasco
   class EVCS,NEXTGEN,CHOTOT partner
   class OWNER owner
   class STAFF,EINV,FINE,STR,INSP pink

   style TASCO fill:none,stroke:#555,stroke-dasharray:5 5
   style PARTNER fill:none,stroke:#555,stroke-dasharray:5 5
   ```
## Data crossing the boundary

These are the data groups of [W0 Table 4](/docs/function-list/w0-scope.md) in the function list.

| Data group | Kept by | Reaches TASCO Mobility System from |
|---|---|---|
| Vehicle identification and toll passage history | VETC (read only) | VETC |
| Maintenance and repair history | Carpla Service (read only) | Carpla Service |
| Charging session data | EV charging stations (read only) | EV charging stations |
| Used-car listings | TASCO Mobility System (cached copy) | Nextgen Việt Nam, Chợ Tốt |
| Vehicle lookup and refresh requests, external invoice | TASCO Mobility System | Car Owner |
| Sale requests | TASCO Mobility System | Car Owner |
| Preliminary quotes | TASCO Mobility System | Carpla Staff |
| Invoice authenticity result | Electronic invoice portal (read only) | Electronic invoice portal |
| Traffic fine status | Traffic fine lookup portal (read only) | Traffic fine lookup portal |
| Mortgage status | Secured transaction registry portal (read only) | Secured transaction registry portal |
| Inspection status | Vehicle inspection portal (read only) | Vehicle inspection portal |

## Change log

| Version | When | Change | Why |
|---|---|---|---|
| v1 | W0 | First version | |
| v2 | Lesson 6 | Added the 12-week price chart to the output flow to Car Owner | Extended F-02 Market Price so the owner sees the price trend over 12 weeks, not only the current price, and can choose when to sell |
