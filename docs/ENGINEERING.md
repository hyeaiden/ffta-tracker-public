# Engineering case study

## From a personal tracking problem to a product

The starting point was a practical problem: remembering a clan's progress while trying to collect characters and master abilities. The workflow grew from conversation-based tracking into a hosted application that other players could use with their own saves.

My contribution includes defining the workflows, deciding what the tracker should and should not infer, reviewing successive implementations, and directing refinements with ChatGPT Codex. The project is AI-assisted; this case study documents the engineering problems and the validation used to assess the resulting behavior.

## Plans and evidence are different data

A planned job is not an unlocked job. Selecting an ability does not mean it has been mastered. A final equipment target does not reserve an inventory copy.

Keeping these concepts separate avoids a tracker that appears convenient while silently inventing progress. General training and specialist training also need different completion criteria: reaching an unlocking prerequisite is not the same as mastering a whole job.

## Inventory is a shared resource

Equipment ownership includes currently equipped copies. Availability must account for assignments across the clan, duplicate copies, and the character's existing loadout. An item displayed in a recommendation still needs validation when the player applies it, because availability can change.

The recommendation-to-equip interaction therefore uses the same validated save path as manual equipment choices. Its implementation is private; the product goal is to reduce repetitive editing without bypassing inventory or compatibility rules.

## Account and guest saves need clear boundaries

Guest progress belongs to one browser. Account progress belongs to the authenticated user. Signing in must not silently merge those datasets or replace one with the other.

The application presents explicit continue, new-save, and import choices. Import validation precedes replacement confirmation. Guest mode can resume across information-page navigation without becoming an authenticated cloud session.

## Failed writes must remain visible

A successful local edit is not proof of a successful cloud backup. The application retains a pending draft when synchronization fails and reports save status. Revision checks detect conflicting writes instead of accepting an older state over a newer one.

Automated scenarios cover retry, stale revisions, recovered drafts, and expired sessions. Real-device and production checks remain necessary; passing a mocked failure scenario does not prove every network condition is handled.

## Reproducible releases

Canonical Markdown documents generate the public information pages, keeping navigation and footer structure consistent. Release tooling assembles only the files needed for hosting, while excluding development notes, tests, and database setup scripts from the website package.

This makes a repository change, a release package, and a live deployment distinct events. Publishing portfolio documentation does not require modifying player accounts or redeploying the tracker.

## Tradeoffs and next direction

The initial browser-side implementation kept hosting simple and made guest operation possible. Its tradeoff is that logic delivered to the browser can be inspected. A private Git repository alone does not change that behavior.

The next architectural direction is a private, authenticated server boundary for selected application decisions. That work needs explicit decisions about guest access, network failures, latency, and deployment before it can replace the current implementation. It is not presented here as a completed migration.
