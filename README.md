# Business Process Automation Hub

An independent AI-assisted portfolio prototype for designing and validating business workflows. It demonstrates conditional routing, human approval gates and auditable execution without connecting to a production system.

## Run locally
Open `index.html` with `engine.js` in the same folder. No dependencies, API credentials or server required. To publish on GitHub Pages, select `main` / root.

## Features
- Create, rename, reorder and remove workflow steps.
- Choose automatic actions or manual approval gates.
- Apply always-run, amount-threshold or request-type conditions.
- Start a sample request, approve or reject pending steps, inspect an ordered execution log.
- Save a workflow definition locally and export definitions and execution logs as JSON.
- Start with purchase approval or access authorization templates.

## Example
The purchase workflow validates a request, requires Finance approval for amounts of at least USD 1,000, requires Manager approval for all requests, and simulates preparation of a purchase order. Try amounts of 999 and 1,000 and compare skipped and waiting steps. Reject an approval and verify downstream actions are not executed. Editing the workflow does not change the snapshot of an already running request.

## Architecture and tests
`engine.js` is a deterministic workflow interpreter. `index.html` provides the editor and execution monitor. `test.js` tests 48 scenarios and six edge checks. Run `node test.js` (Node.js 18+).

## Boundaries
Automatic actions are simulated events, not actual email, ERP or purchase-order calls. Approval buttons do not enforce identity, role-based access or segregation of duties. Local storage holds one definition; execution logs are in memory until exported. Logs are illustrative, not immutable compliance records. No live AI model or employer data is used. Production deployment would require authentication, authorization, durable queues, transactional persistence, idempotency, retry handling and tamper-resistant audit logs.
