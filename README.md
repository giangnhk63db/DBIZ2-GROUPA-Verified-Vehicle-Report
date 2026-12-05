# Verified Vehicle Report: design package (DBIZ2 - Group A)
 
> DBIZ2 Digital Business Project II, VJCBI College, Foreign Trade University.
> Client: Tasco Corporations. Group A, five members.
 
**Verified Vehicle Report** is a feature inside the TASCO Mobility app. A car owner creates a vehicle
profile from the VIN and sees one verified record of the car: identification, verified minimum
mileage, maintenance and repair history, battery state of health (electric vehicles only) and legal
status (inspection, unpaid traffic fines, mortgage). Every week the system collects listings from
partner marketplaces and shows the owner a market price with a 12-week trend chart, for reference.
When the owner wants to sell their car, the system updates the legal status, pre-fills the sale request and
sends the verified report and the market price to Carpla CRM (Carpla Staff system), who return a more accurate
preliminary quote.
Besides designing verified vehicle report system, we also design Carpla staff system integrated in Carpla CRM system for staffs to receive, review verified vehicle report and send preliminary quote to the Verified Vehicle Report system integrated in Tasco Mobility system.
 
This repository holds the **design package only**: requirements, analysis and external design,
written in DBIZ2. There is no code yet. In DBIZ3 the team and its AI coding agent build the product
from these files.
 
**This README is written for two readers.** People can start at section 8 (reading order). AI agents
read sections 1 to 7 before any task and follow them. Abbreviations and project terms are explained
in [glossary.md](docs/project/glossary.md); read it once, and look terms up there instead of guessing.
 
## At a glance
 
| | |
|---|---|
| Product | Verified Vehicle Report, inside the TASCO Mobility app |
| Client | Tasco Corporations |
| Actors with screens | Car Owner (mobile, Tasco Mobility app); Carpla Staff (web, Carpla CRM) |
| Features | 3: F-01 Vehicle Passport, F-02 Market Price, F-03 Sell Request & Preliminary Quote |
| Size of the design | 28 use cases, 9 sequence diagrams, 6 ADRs, 33 functions (L2) split into 64 work items (L3), 17 activity diagrams, 11 screens, 10 Screen Specs |
| Estimate (W2, W5) | Must only 197.2 person-hours; Must + Should 280.8 (the figure given to the client); full scope 373.0 |
| Language | Documents in English; Car Owner interface text in Vietnamese |
| Status | Design package for hand-over to DBIZ3. Gaps are listed in section 7 |
 
---
 
## 1. Rules for AI agents
 
1. **The files are the source of truth, not your general knowledge.** If a fact is not in this
   repository, it is not decided. Do not fill the gap with a typical solution.
2. **Every fact has one owning file** (section 3). Read the owner before you use a fact. To change
   a fact, change it in the owner first, then update the files that cite it.
3. **Refer by ID, never retell.** Write `FR-01-03`, `UC-1.05`, `S-F01-02`, `ADR-004`; do not copy
   the sentence. A retold sentence drifts from its source.
4. **Do not invent IDs.** A new item takes the next free number in its owning file (section 4).
   Never reuse or renumber an existing ID, even when the item is removed; mark it removed instead.
5. **Stay inside scope.** Build or design only what W1 lists. Everything in W0 Table 3
   (Won't-have: Sale Alert, Maintenance Alert) stays out, even if it seems useful. The priority
   that counts is the **effective priority** in W4, not the initial priority in W1.
6. **When something is missing or unclear, ask; do not guess.** Add a row to the Open questions
   table of the file you are working on, written as `[NEEDS CLARIFICATION: <question>]`, and mark
   whether it blocks the work. A guess written as a decision is the most expensive kind of error.
7. **Screens follow the external design exactly.** Elements, states and navigation come from the
   Screen Spec; colours, fonts, spacing, corners and frame width come only from the design tokens
   in the UI conventions file of the matching actor (section 3). The Element names in the element
   inventory of a Screen Spec are the component names; the numbers on `*-numbered.png` match its
   `#` column.
8. **Use the project's words.** Terms and abbreviations are defined in [glossary.md](docs/project/glossary.md).
   Do not introduce a synonym for a defined term. When a new term or abbreviation enters any file,
   add it to the glossary in the same change.
9. **Do not edit history.** Accepted ADRs are not rewritten: a new ADR supersedes an old one.
   Change log rows, verification log rows and `ai-log.md` rows are only appended.
10. **Do not edit images by hand.** Images in `docs/external-design/screens/img/` are exports from
    the team's drawing tool. If a screen changes, say which image must be redrawn.
11. **Keep the traceability files in step.** Any change to a use case, a sequence diagram message
    or a context flow must also be reflected in `docs/project/traceability/`(section 3).
12. **Do not fix the gaps of section 7 on your own.** Work around them, record them as open
    questions, and report them.
13. **Report what you changed and what you could not check**, file by file, at the end of the task.
 
## 2. Repository map
 
All documents live in `docs/`. Folder and file names contain no spaces; words are joined by hyphens (-). Names are lowercase, except files named after an ID (`UC-1.md`, `S-01.md`, `AD-UC-1.01.md`, `ADR-001-...md`, `screen-spec-S-F01-01.md`), which keep the ID's capital letters.
 
```text
README.md                          this file
docs/
  project/                         Lessons 1-2   project-brief.md, ai-log.md, glossary.md
     traceability/                 Lessons 3-4   list-of-flows-in-context-diagram.md,
                                                 list-of-use-cases-in-use-case-diagrams.md,
                                                 list-of-messages-in-sequence-diagram.md,
                                                 traceability.md
  context/                         Lesson 3      cvca.md, context-diagram.md
  use-case/                Lesson 4      overview-verified-vehicle-report-system-use-case-diagram.md,
                                                 UC-1.md, UC-2.md, UC-3.md (one per feature)
     sequence-diagram/             Lesson 4      S-01.md ... S-09.md
  architecture/                    Lesson 4      architecture.md
    adr/                                         ADR-001 ... ADR-006 (decision records)
  function-list/                   Lessons 5-6   w0-scope.md, w1-function-list.md, w2-cost.md,
                                                 w4-priorities.md, w5-handover.md, w6-cash-flow.md
  activity/                Lesson 7      activity-index.md, AD-UC-<n.nn>.md
  external-design/                 Lesson 8      screen-list.md, screen-transition.md,
                                                 usage-flow-*.md, ui-conventions-*.md
    screens/                                     one Screen Spec per screen (see section 7 for names)
      img/                                       state images drawn by the team
        img-numbered/                            the same images with numbered elements
```
 
Note: Two actors have screens, so there are two usage-flow files and two UI-conventions files:
 
| Actor | Platform | Usage flow | UI conventions |
|---|---|---|---|
| Car Owner | Mobile, TASCO Mobility app | `usage-flow-tasco-verified-vehicle-report-system.md` | `ui-conventions-car-owner.md` |
| Carpla Staff | Web, Carpla CRM | `usage-flow-carpla-crm.md` | `ui-conventions-carpla-staff.md` |
 
## 3. Which file owns which fact
 
| Fact | Owning file | Cited by |
|---|---|---|
| Product name, client, team, roles, milestones, problems, goals | `docs/project/project-brief.md` | every file |
| Abbreviations and project terms explanation | `glossary.md` | every file |
| Stakeholders, value flows, problems `P-n`, stakeholder requirements `StR-nn` | `docs/context/cvca.md` | architecture |
| System boundary and external entities | `docs/context/context-diagram.md` | use-case-diagram, AD lanes |
| List of all context flows `CTX: flow-nn` | `docs/project/traceability/list-of-flows-in-context-diagram.md` | traceability, sequence diagrams |
| Actors and use cases (diagrams) | `docs/use-case/` | W0, AD, usage flows |
| List of all use cases `UC-f.nn` in the diagrams | `docs/project/traceability/list-of-use-cases-in-use-case-diagrams.md` | use case diagrams, W0 |
| How the system's parts talk for one use case | `docs/use-case/sequence-diagram/S-nn.md` | W1 source trace, AD |
| List of all messages `S-X.YY` in the sequence diagrams | `docs/project/traceability/list-of-messages-in-sequence-diagrams.md` | Traceability |
| Mapping context flow to use case to sequence message | `docs/project/traceability/traceability.md` | review, tests |
| System requirements `SyR-nn` (from `StR-nn`), functional and physical design | `docs/architecture/architecture.md`, sections 1 to 3 | ADRs, W1 |
| Technical decisions `ADR-nnn` | `docs/architecture/adr/` | W1, Architecture |
| Use case inventory `UC-f.nn` and its feature | `docs/function-list/w0-scope.md`, Table 1 | AD index, usage flows, screens |
| Features `F-nn` | W0 Table 2 | W1, screen IDs |
| Won't-have (out of scope) | W0 Table 3 | everyone: never build these |
| Data groups, ILF and EIF (what is stored, what is read) | W0 Table 4 | Screen Spec data sources |
| Functions `FR-ff-nn` with the EARS acceptance criterion, and work items `FR-ff-nn-FE/BE/INT` | `docs/function-list/w1-function-list.md` | AD, Screen Spec, tests |
| Effective priority (Must, Should, Could) | `docs/function-list/w4-priorities.md` | Screen List, build order |
| Cost, scenarios, baseline for DBIZ3 | `w2-cost.md`, `w5-handover.md`, `w6-cash-flow.md` | project decisions |
| Behaviour of one use case, its branches, object states, business rules `BR-<topic>-nn` | `docs/activity/AD-UC-<f.nn>.md` | Screen Spec states and rules, tests |
| Which use cases have a diagram, and why not; object state lists | `docs/activity/activity-index.md` | data model in DBIZ3 |
| Order in which an actor uses the use cases | `usage-flow-*.md` in `docs/external-design/` | screen transition |
| Screens `S-Fxx-nn` | `docs/external-design/screen-list.md` | everything about screens |
| Navigation between screens | `docs/external-design/screen-transition.md` | screen spec, navigation section |
| Language, formats, components, messages, design tokens | `ui-conventions-car-owner.md`, `ui-conventions-carpla-staff.md` | every screen of that actor |
| One screen: elements, states, interactions, screen rules `SR-nnn` | `docs/external-design/screens/` | build and test |
| Mistakes AI made and what the team decided | `docs/project/ai-log.md` | |
 
## 4. IDs
 
| ID | Pattern | Example | Defined in |
|---|---|---|---|
| Problem | `P-n` | P-3 | CVCA section 3 |
| Stakeholder requirement | `StR-nn` | StR-01 | CVCA section 4, Architecture section 1 |
| System requirement | `SyR-nn` | SyR-01 | Architecture section 1 |
| Decision | `ADR-nnn` | ADR-004 | `docs/architecture/adr/` |
| Context flow | `CTX: flow-nn` | CTX: flow-02 | `list-of-flows-in-context-diagram.md` |
| Use case | `UC-f.nn` (f = feature number) | UC-1.05 | W0 Table 1, `list-of-use-cases-in-use-case-diagrams.md` |
| Feature | `F-nn` (`F-00` = platform and access) | F-01 | W0 Table 2 |
| Function (L2) | `FR-<ff>-<nn>` | FR-01-02 | W1 |
| Work item (L3) | `FR-<ff>-<nn>-FE`, `-BE` or `-INT`, with a digit when one function has several of the same layer | FR-01-02-INT, FR-02-02-INT1 | W1 |
| Sequence diagram | `S-nn` (file) and `S-X.YY` (message) | S-01, S-1.03 | `list-of-messages-in-sequence-diagram.md` |
| Activity diagram | `AD-UC-<f.nn>` | AD-UC-1.05 | `docs/activity/` |
| Business rule | `BR-<TOPIC>-nn` | BR-VFVR-01, BR-SOH-02 | the business rules table of the AD that applies it |
| Screen | `S-F<ff>-<nn>` (`S-F00-nn` = shared) | S-F01-02 | Screen List |
| Screen rule | `SR-nnn`, numbered inside one Screen Spec | SR-004 | that Screen Spec |
 
Notes: `S-nn`, `S-X.YY` and `S-Fxx-nn` look alike but are three different things (sequence diagram,
sequence message, screen).
 
The chain that every change must keep intact:
 
```text
P -> StR -> SyR -> UC -> F -> FR (EARS) -> AD (cites FR on each system action) -> S (cites UC and FR)
 
CTX flow -> UC -> SD message      (kept in docs/project/traceability/traceability.md)
```
 
## 5. How to do common tasks
 
**Before any task:** read this README, `glossary.md`, `project-brief.md`, then the owning files of
the facts the task touches (section 3).
 
**Change or add a function.** Edit W1 (ID, EARS criterion, source trace), then W4 (effective
priority and justification), then W2 and W5 if the cost changes. Then update every AD and Screen
Spec that cites the FR.
 
**Add a use case.** Add it to the use case diagram of its feature and to `list-of-use-cases-in-use-case-diagrams.md`,
then W0 Table 1 with its feature, then its functions in W1, then the sequence messages and a row
in `traceability.md`, then a row in `activity-index.md`, then its place in the usage flow.
 
**Add or change a screen.** Add the row to `screen-list.md`, the node and arrows to
`screen-transition.md`, the screen to the matching usage-flow step, and the Screen ID to the
"Screens touched" section of each AD it serves. Then write the Screen Spec, using a finished one
(for example `screen-spec-S-F01-05.md`) as the model, and list the images the team must draw.
 
**Add or change a business rule.** Edit the business rules table of the AD that owns it, give it
the next free number for its topic, and cite the ID (not the text) in the Screen Spec rules that
depend on it.
 
**Build a screen (DBIZ3).** Read in this order: the Screen Spec, the FRs it lists, the AD whose
actions it covers, the UI conventions file of that actor. Build every state in the Screen Spec.
The acceptance tests are the EARS criteria of the FRs and the branches in the AD.
 
**Add a term or abbreviation.** Add one row to `glossary.md` in the right group: what it stands
for, what it means in this project, and where it is used. If two meanings collide, add a row to
the look-alike table too.
 
**Check traceability.** Report five lists, with file and ID, and write "none" when a list is
empty. Do not change files while checking.
 
- A. FRs with a user-visible effect that no Screen Spec lists.
- B. Screens or elements that serve no FR.
- C. Actor actions in an AD with no Screen ID.
- D. "Goes to" targets in a Screen Spec that are not in `screen-transition.md`.
- E. Usage-flow steps with no screen, screens in no usage-flow step, usage-flow arrows with no path
  in the transition diagram.
 
## 6. Notation
 
- Diagrams are Mermaid code blocks inside the `.md` files. The use case diagrams use
  `usecase-beta` and the activity diagrams use `swimlane-beta`, which need a recent Mermaid
  version; if a block does not render, paste it into [mermaid.live](https://mermaid.live).
- Car Owner and Carpla Staff interface text is in Vietnamese only, addressing the user as "bạn"
  (`ui-conventions-car-owner.md`). Documents are written in English; proper names such as VIN,
  VETC, Carpla Service and SoH stay as they are.
- Dates `dd/MM/yyyy`, times `HH:mm` (24-hour), money in VND with dots for thousands and the suffix
  `₫` (`850.000.000 ₫`), mileage as `45.230 km`, percentages as whole numbers (`92%`).
- Person-hours, rates and thresholds follow the class Parameters of the Lesson 5 workbook. The
  benefit figures in W6 are team estimates for teaching.
- `[NEEDS CLARIFICATION: ...]` marks a question nobody has answered yet. It is never a decision.
 
## 7. State of this package
 
An agent must not treat the gaps below as decided, and must not fix them silently. The team should
update this list before each milestone.
 
**Scope and coverage**
 
- External systems the product reads (VETC, Carpla Service, the electronic invoice portal, EV
  charging stations, the inspection, traffic fine and secured transaction portals, partner
  marketplaces) are read-only data sources (W0 Table 4). Do not design writes to them.
- `docs/activity/` has 17 diagrams (`AD-UC-1.01`, `1.03`, `1.05`, `1.06`, `1.07`, `2.04`,
  `2.05`, `2.07` to `2.10`, `3.01` to `3.06`). The other 11 use cases of the 28 in W0 Table 1
  are recorded in `activity-index.md` with the reason they have no diagram.
- Screen Specs exist for `S-F01-01`, `S-F01-02`, `S-F01-03`, `S-F01-04`, `S-F01-05`, `S-F02-01`,
  `S-F03-01`, `S-F03-02`, `S-F03-03` and `S-F03-04`. `S-F00-01` (Home) has no Screen Spec yet.
 
**Known inconsistencies** (each should become a `[NEEDS CLARIFICATION: ...]` row where it blocks work)
 
| # | Where | Inconsistency | Source of truth |
|---|---|---|---|
| 1 | `traceability.md`, `glossary.md`, `usage-flow-tasco-verified-vehicle-report-system.md`, `screen-list.md` | Still mention UC-2.11 Stop Tracking, which is not in W0, the use case diagram or the sequence diagrams | W0 Table 1 (28 use cases) |
| 2 | `usage-flow-tasco-verified-vehicle-report-system.md` | Calls View Preliminary Quote UC-3.09; it is UC-3.08 | W0 Table 1 |
| 3 | `S-05.md`, `screen-spec-S-F02-01.md` | Cite FR-02-10 for View market price and FR-02-11 for the trend chart; W1 has FR-02-09 View market price and FR-02-10 trend chart, and no FR-02-11 | W1 |
| 4 | `overview-verified-vehicle-report-system-use-case-diagram.md` | Uses UC-0.01 to UC-0.04 as overview labels; they are not use cases of W0 Table 1 | W0 Table 1 |
| 5 | W2 / W5 | Full scope (373.0 person-hours) is above the team capacity of 300 person-hours, so the W2 capacity check is FAIL (Must + Should, 280.8, fits); the function point cross-check is REVIEW | W2 threshold checks |
 
**Open questions** marked `[NEEDS CLARIFICATION: ...]` are listed in the AD and Screen Spec files;
those with an answer show it in the last column.
 
## 8. Reading order for people
 
| Step | Lesson | File | What it shows |
|---|---|---|---|
| 0 | | [glossary.md](docs/project/glossary.md) | Every abbreviation and project term, in one place |
| 1 | L1-L2 | [project-brief.md](docs/project/project-brief.md) | Client, problems, goals, team roles, milestones |
| 2 | L3 | [cvca.md](docs/context/cvca.md) | Stakeholders, value flows, problems, stakeholder requirements |
| 3 | L3 | [context-diagram.md](docs/context/context-diagram.md), [list-of-flows-in-context-diagram.md](docs/project/traceability/list-of-flows-in-context-diagram.md) | The system as a black box, the entities around it, every flow |
| 4 | L4 | [overview-verified-vehicle-report-system-use-case-diagram](docs/use-case/overview-verified-vehicle-report-system-use-case-diagram.md),[UC-1](docs/use-case/UC-1.md), [UC-2](docs/use-case/UC-2.md), [UC-3](docs/use-case/UC-3.md), [list-of-use-cases-in-use-case-diagrams.md](docs/project/traceability/list-of-use-cases-in-use-case-diagrams.md) | Who wants the system to do what, per feature |
| 5 | L4 | [sequence-diagram.md](docs/use-case/sequence-diagram), [list-of-messages-in-sequence-diagrams.md](docs/project/traceability/list-of-messages-in-sequence-diagram.md) | How the parts talk for each use case |
| 6 | L4 | [traceability.md](docs/project/traceability/traceability.md) | Context flow, use case and sequence messages in one table |
| 7 | L4 | [architecture.md](docs/architecture/architecture.md), [adr/](docs/architecture/adr/) | System requirements, design, six decisions |
| 8 | L5 | [w0-scope.md](docs/function-list/w0-scope.md) | Use case inventory, features, Won't-have, data functions |
| 9 | L5 | [w1-function-list.md](docs/function-list/w1-function-list.md) | Every function with its EARS criterion, split into work items |
| 10 | L5 | [w2-cost.md](docs/function-list/w2-cost.md), [w4-priorities.md](docs/function-list/w4-priorities.md), [w5-handover.md](docs/function-list/w5-handover.md) | Cost, priorities, threshold checks, scenarios |
| 11 | L6 | [w6-cash-flow.md](docs/function-list/w6-cash-flow.md) | Cash flow, NPV, IRR, payback |
| 12 | L7 | [activity-index.md](docs/activity/activity-index.md), [activity](docs/activity) | Inputs check, then activity diagrams with business rules |
| 13 | L8 | [car-owner-usage-flow](docs/external-design/usage-flow-tasco-verified-vehicle-report-system.md), [carpla-crm-usage-flow](docs/external-design/usage-flow-carpla-crm.md) | One usage flow per actor |
| 14 | L8 | [screen-list.md](docs/external-design/screen-list.md) | Screens and how users move between them |
| 15 | L8 | [ui-conventions-car-owner.md](docs/external-design/ui-conventions-car-owner.md), [ui-conventions-carpla-staff.md](docs/external-design/ui-conventions-carpla-staff.md) | Language, formats, components, design tokens |
| 16 | L8 | [screens](docs/external-design/screens) | Screen Specs with state images |
| all | all | [ai-log.md](docs/project/ai-log.md) | Where AI suggested something wrong, and what the team did |
 
