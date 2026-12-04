<p align="center">
  <img src="./public/assets/aistudio/image_0b02346a.png" alt="ClearGate — Right Access. Safer Data." width="720">
</p>

<h1 align="center">ClearGate Access Governance MVP</h1>

<p align="center">A browser-based demonstration of role-based access to shared customer records.</p>

## Overview

ClearGate demonstrates how employees in different departments can use a shared customer record while seeing only the data needed for their role. The prototype shows access decisions, limited field views, clear restrictions, a session audit list, and unusual-activity warnings.

All customer records are fictional. This is a front-end demonstration, not an authentication or security product.

## Project files

| File | Purpose |
| --- | --- |
| index.html | Workspace structure, role/customer controls, domain tabs, audit table, policy summary, and activity counters. |
| style.css | Responsive layout, colors, typography, status indicators, and reduced-motion styling. |
| app.js | Synthetic customer records, sample role policy, access decisions, field selection, audit events, and anomaly counters. |
| assets/cleargate-logo.png | Logo supplied for the project and displayed above this README. |

## Run the demo

Open index.html in a modern browser. No build step, package installation, or server is required. The page uses Google Fonts when an internet connection is available and falls back to system fonts otherwise.

## Try these flows

1. Choose Support Agent, Billing Staff, Team Lead, or Systems Engineer from Preview role.
2. Choose one of the six fictional customer records.
3. Open Service history, Billing, Contact details, Identity documents, or System metadata.
4. Compare Full, Limited, and Restricted outcomes. Restricted domains show a reason and a demo access-request action.
5. Review the recent audit events and the session counters.
6. Open six distinct customer records or three distinct restricted domains to see an unusual-activity warning.
7. Use Reset session to start the demonstration over.

## Demo policy summary

| Role | Full access in the demo | Limited access in the demo |
| --- | --- | --- |
| Support Agent | Service history | Contact city and system routing metadata |
| Billing Staff | Billing | Service context and contact city |
| Team Lead | None | Service context, account balance, contact city, and routing metadata |
| Systems Engineer | System metadata | None |

Identity documents are restricted for every role. The matrix is illustrative and is not an approved production access policy.

## Anomaly behavior

The demo warns when a session views more than five distinct customer records, or opens three distinct restricted domains. A customer counts once even if the record is revisited. Restricted domains are counted once each in the current page session.

## Known limitations

- Role selection is a preview control and does not prove identity.
- All policy checks and audit events run in browser JavaScript and can be altered by the person using the browser.
- Audit events are temporary and are not submitted to a server.
- The access-request button records a local demo event; it does not contact a reviewer or grant access.
- Customer profile contact fields are shown in masked/sample form; no real customer data should be added.
- The source files auth.js and data.js and the original workspace page were not available in the referenced conversation. This implementation follows the supplied product copy where possible and marks the policy as a demo.

Do not connect this prototype to real customer data. A production implementation needs a trusted identity source, server-side authorization and field filtering, durable audit storage, reviewed role policies, and an operational review process.

## Project documents

- [Product Requirements Document](./DOCS/ClearGate_PRD.docx)
- [Prioritized MVP Plan](./DOCS/ClearGate_MVP_Plan.docx)
