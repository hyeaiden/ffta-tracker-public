# Testing evidence and limits

## Recorded checkpoint

On **5 December 2026**, all eight automated suites passed against the application snapshot being synchronized with the published website source. JavaScript syntax checks, local HTML link checks, release packaging, and file-tree verification also passed.

The application source and executable tests are kept in the private development repository. This page records the scope of that checkpoint without distributing their implementation.

| Suite | Behavior covered |
| --- | --- |
| Storage | Save/export/import round trips, input validation, stale tabs, equipment ownership, and seeded new saves. |
| Cloud | Guest/account separation, failed-write retry, revision conflicts, pending drafts, session expiry, save choices, and guest continuation. |
| Job unlocks | Prerequisite counts, blocked job changes, action-only requirements, recruitment access, and clan constraints. |
| Equipment display | Stock-aware choices, teaching-item availability, alternate sources, and existing equipped copies. |
| Recommendations | Training-related behavior, stat fallback, shared stock, equipment restrictions, and source provenance. |
| Recommendation application | Slot placement/replacement, validation, persistence, and unavailable-item rejection. |
| Ability slots | General/Specialist scope, usable abilities, support-dependent equipment, secondary actions, and backup compatibility. |
| Avatars | Reference availability, job-dependent selection, and protagonist handling. |

The recommendation suite included 89 race/job/support configurations checked against the application's save validator. These are tested configurations, not proof that every possible battle situation is optimal.

## What this does not establish

- Automated cloud scenarios use isolated fixtures and simulated failures; they are not a substitute for every real OAuth, browser, or network condition.
- Earlier setup checks exercised provider sign-in and database ownership rules, but this checkpoint was not an independent security audit.
- Catalogue values retain their source-confidence limits. Automated consistency checks do not independently verify every game fact.
- Real mobile/cross-device behavior and offline/conflict recovery remain part of release validation.
- The last recorded production limitation was a blocked embedded Ko-fi panel despite a prepared header allowance. The direct donation link remained available; no newer successful widget verification is claimed here.

## Release discipline

Validation, packaging, and publishing are separate steps. A documentation-only portfolio update does not change the hosted application or player saves. Application releases should recheck affected behavior and production configuration before claiming a fix is live.
