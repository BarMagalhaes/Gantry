# Deployment and review

## Static demo
Open index.html locally. GitHub Pages could host this static page after approval; it does not execute Apps Script or synchronize Google Sheets. Local storage is browser-specific.

## Optional Apps Script scaffold (not deployed)
1. Create a new private Google spreadsheet. Import CSVs into tabs named Directors, Goals, Quarterly Progress. Use exact headers. Replace synthetic emails only in a private authorized environment.
2. Open Extensions > Apps Script, paste Code.gs, save. Run initialize() as spreadsheet owner and authorize only necessary permissions.
3. Run readDashboard() and inspect logs or use the editor debugger. Test appendUpdate with synthetic data only. The scaffold appends records to Submissions; it does not update the static demo or calculate a live aggregate.
4. For quarterly outreach, run prepareQuarterlyDrafts('Q1') via a wrapper or editor debugger. Synthetic `.invalid` addresses are deliberately skipped. Review drafts before sending manually. No trigger is installed.
5. Before web deployment, implement authenticated director access, server-side authorization, validated update API, audit review and end-to-end testing. Do not expose scaffold as a public web app.

## GitHub publication checklist
Review all files; remove sensitive data; select license; confirm attribution; approve commit and public visibility; then verify repository contents and optionally enable GitHub Pages. No publication performed.
