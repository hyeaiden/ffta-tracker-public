# Architecture and boundaries

## Current published application

| Component | Responsibility |
| --- | --- |
| Browser application | Interface, current feature calculations, input validation, and device-local state. |
| Supabase authentication | Google/GitHub sign-in and verified account sessions. |
| Supabase PostgreSQL | Account-owned progress with row-level access policies and revision-checked writes. |
| Hostinger | Delivery of the website and its static assets. |
| Private development repository | Complete application source, tests, reference generation, and release tooling. |
| Public portfolio repository | Product and engineering documentation only. |

The browser receives frontend assets and the public connection configuration needed to use the application. Server credentials do not belong in those assets or in exported saves.

## Save boundaries

Guest state remains in browser storage. Signed-in state uses an account-specific cache and authenticated cloud persistence. A backup is a separate, user-controlled JSON file; importing one is an explicit replacement operation.

Database policies and authenticated operations enforce ownership on the server. Browser checks provide usability and early feedback, but do not substitute for server-side access control.

## Source visibility versus runtime visibility

The full repository is private. This public repository has a fresh history containing documentation only, rather than an application history with source files deleted from its latest revision.

That source-access change does not make browser-delivered JavaScript confidential. The current website still performs feature calculations in the browser. Visitors can inspect delivered assets and network responses.

## Planned server boundary

Selected feature decisions can move to an authenticated API whose implementation and credentials stay on the server. The browser would submit validated context and receive permitted results. The API would still need to enforce authorization and input constraints independently.

The desired boundary covers equipment recommendation decisions, job/training context decisions, and validation of recommendation-to-equip changes. The visible interface and interaction results will remain observable.

This is an architectural direction, not a claim that a new private backend has been deployed. Guest behavior and recoverable network failures must be addressed before that transition.
