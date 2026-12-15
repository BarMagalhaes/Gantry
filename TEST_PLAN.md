# Verification plan
| Test | Expected | Status |
|---|---|---|
| Dataset counts and referential integrity | 10 directors, 50 goals, 200 unique goal-quarter rows | Local automated check |
| Status boundaries | 0–49 Behind; 50–79 In progress; 80–99 On track; 100 Complete | Local automated check |
| Filter and export | Rows and totals reflect selected quarter and director | Browser manual test pending |
| Update and reset | Valid updates persist locally, reset restores baseline | Browser manual test pending |
| Apps Script setup and append | Valid update appends history; invalid update rejected | Google runtime test pending |
| Email drafts | Invalid synthetic addresses skipped; no send | Google runtime test pending |
| Authentication, authorization and live synchronization | Secure end-to-end flow | Not implemented |
