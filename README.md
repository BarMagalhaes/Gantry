# Gantry | Executive Goal & Performance Management

A portfolio prototype by Bárbara Magalhães, M.S., PMP®. Gantry centralizes strategic goals, quarterly progress and executive reporting for directors and leadership teams.

**Status:** reconstructed demonstration, December 2026. Synthetic data only. Not a production deployment or a verified copy of the earlier source archive.

## Quick start
Open `index.html` in a modern browser. Filter by director and quarter, inspect the dashboard, and enter a quarterly update. Demo updates are kept in browser local storage. Export the current view as CSV. No network, email or credentials are required. Use Reset to restore synthetic records.

## Optional Google Workspace integration
See [deployment guide](docs/DEPLOYMENT.md). The Apps Script scaffold provides a separate, owner-operated backend for Google Sheets and email drafts. It is not wired to the static demo; deployment and integration testing remain pending.

## Repository contents
- `index.html`: offline interactive dashboard and update form.
- `data/`: synthetic directors, goals and quarterly progress CSVs.
- `apps-script/Code.gs`: optional Sheets backend and quarterly email draft workflow.
- `docs/`: product requirements, architecture, deployment, test plan and portfolio narrative.
- `tests/`: local dataset and logic checks.

## Product scope
10 fictional directors, 50 goals, four quarterly records per goal (200 records). Progress is a 0–100 percentage; status is derived using demonstration thresholds, not validated corporate targets. Revenue/operational evidence and submission history are proposed extensions; no corporate information is included.

## Ownership and limitations
Product concept and requirements: Bárbara Magalhães. AI-assisted implementation prepared as a portfolio reconstruction. Original source archive could not be retrieved; no line-by-line review of the original was possible. No live Google deployment, external email delivery or authentication test has been performed. No license is granted by this draft; select a license before public distribution.
