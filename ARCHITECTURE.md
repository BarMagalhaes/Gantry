# Architecture

## Implemented offline demo
```mermaid
flowchart LR
 A[Synthetic seed data] --> B[Static HTML / JS dashboard]
 B --> C[Quarter and director filters]
 B --> D[Update form]
 D --> E[Browser local storage]
 E --> B
 B --> F[CSV export]
```

## Proposed integrated Google Workspace deployment
```mermaid
flowchart TD
 D[Director] --> U[Authenticated update interface - planned]
 U --> A[Apps Script backend scaffold]
 A --> S[(Google Sheets)]
 S --> R[Executive dashboard - integration pending]
 A --> M[Gmail drafts for quarterly requests]
 O[Operations administrator] --> M
```
No live integration between static demo and Apps Script exists in this reconstruction. Gmail drafts must be reviewed manually; no automatic email is sent. A scheduled trigger is a future option requiring authorization and an idempotency mechanism.

## Data model
Directors: director_id, name, email. Goals: goal_id, director_id, title. Quarterly Progress: goal_id, quarter, progress, note. Submissions: timestamp, goal_id, quarter, progress, note. Future evidence tables link by goal_id and quarter.

## Security boundary
Local browser demo is not an authentication system. The backend must remain owner-operated until identity and per-goal authorization are implemented. Never deploy as a public write endpoint. No secrets, real email addresses or production data in the repository.
