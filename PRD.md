# Product requirements | Gantry
Version 0.1 — review draft

## Problem and audience
Executive goals and quarterly progress can be scattered across individual spreadsheets and messages. Gantry proposes one place to collect updates and give leadership a consolidated view. Users: directors (goal owners), executive leadership (reviewers), and an operations administrator (configuration and follow-up).

## Objectives
- Make goal ownership, progress and quarter visible.
- Reduce repetitive manual consolidation (hypothesis, not a measured outcome).
- Enable repeatable quarterly updates and decision-oriented reporting.

## Requirements and acceptance criteria
| ID | User story | Acceptance criterion | Status |
|---|---|---|---|
| G01 | As a leader I can see all goals | Dashboard displays counts and selected-quarter average | Demo implemented |
| G02 | As a leader I can filter goals | Director and quarter filters update rows and summary | Demo implemented |
| G03 | As a director I can record progress | Valid 0–100 value and note persist locally | Demo implemented; no real authentication |
| G04 | As a reviewer I can identify goal status | Consistent threshold labels displayed | Demo implemented |
| G05 | As a reviewer I can export a view | CSV includes filtered records | Demo implemented |
| G06 | As an administrator I can store updates centrally | Sheets backend appends dated updates; invalid values rejected | Scaffold; not deployed |
| G07 | As an administrator I can prepare quarterly requests | One email draft per configured director; no automatic send | Scaffold; not deployed |
| G08 | As a director I can submit from a secure link | Identity, ownership, expiry and replay prevention verified | Planned |
| G09 | As a reviewer I can audit changes | Original record and timestamped changes retained | Planned for integrated UI; backend append scaffold |
| G10 | As a leader I can inspect supporting evidence | Revenue and operational evidence linked to goal and quarter | Planned |

## Data and rules
10 synthetic directors, five goals each, four quarters. Progress status: below 50 = Behind; 50–79 = In progress; 80–99 = On track; 100 = Complete. These are demonstration rules, not schedule-aware indicators. Average progress is unweighted. No inference about actual business performance.

## Nonfunctional requirements for production
Role-based access, authenticated identity, server-side ownership checks, audit trail, least-privilege access, data retention, backups, accessibility and review of email permissions. No actual corporate records or credentials in public repository.

## Success measures (proposed)
Quarterly submission completion, reporting turnaround, data completeness, and stakeholder satisfaction. Establish baselines before claiming improvement.
