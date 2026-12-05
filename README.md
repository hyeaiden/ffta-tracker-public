# FFTA Clan Tracker

**A gaming journal built around the way I play: collect, plan, learn, and pick up where I left off.**

[Try the live tracker](https://ffta.hyeaiden.com/) · [Engineering case study](docs/ENGINEERING.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

FFTA Clan Tracker is my independent HyeAiden project for **Final Fantasy Tactics Advance on Game Boy Advance**. It turns clan planning, ability training, and equipment management into one connected workflow.

This repository is a **documentation-only portfolio**. Application source, frontend files, artwork, database scripts, and deployment configuration are maintained privately. The live website is the product demonstration.

## The problem

I enjoy collecting characters and mastering abilities, but returning to a game after a break often means reconstructing what I was doing. A reference wiki explains the game; it does not remember my clan, equipment, or training goals.

I started tracking progress in ChatGPT, then developed a web application with assistance from ChatGPT Codex. I defined the player workflows, refined the behavior through iteration, and worked through authentication, persistence, validation, and deployment decisions.

## What players can do

| Area | Player experience |
| --- | --- |
| Clan planning | Create a clan, recruit members, and choose broad or specialist training goals. |
| Jobs and abilities | Track learned abilities and understand which job prerequisites remain unmet. |
| Equipment | Manage owned stock, current loadouts, and inventory-aware recommendations. |
| Connected interactions | Review relevant jobs after choosing ability goals, and click recommended gear to equip it. |
| Saves | Use Google or GitHub sign-in for cloud saves, or choose a separate browser-only guest save. |
| Backups | Export progress to JSON and validate an import before replacing an active save. |

The reference catalogue currently contains five races, 34 regular jobs, 387 ability entries, and 361 equipment entries. These counts describe the implemented catalogue, not a guarantee that every game fact has been independently verified.

## Engineering focus

- Preserve player progress across account, guest, import, and recovery flows.
- Model equipment availability across the whole clan without allocating the same copy twice.
- Separate a player's plans from confirmed mastery and currently equipped jobs.
- Detect conflicting saves instead of silently overwriting newer progress.
- Keep game-reference provenance and third-party artwork rights separate from original application code.

The application uses HTML, CSS, JavaScript, Supabase authentication and PostgreSQL storage, Hostinger hosting, Python release tools, and Node.js tests. The documentation describes the current implementation and its limits; it does not claim the browser-side feature logic has already moved to a private backend.

## Evidence and development approach

Eight automated test suites passed during the source synchronization on **5 December 2026**. They cover persistence, cloud failure and account isolation, job prerequisites, equipment behavior, ability slots, and related regressions. See [testing evidence and limits](docs/TESTING.md).

This is a personal project developed with AI coding assistance. The case study explains the decisions and checks behind the product without presenting AI-assisted implementation as unaided work or claiming independent security certification.

## Project status

The tracker is published at [ffta.hyeaiden.com](https://ffta.hyeaiden.com/). On **6 December 2026**, the complete source repository was made private and this fresh documentation-only repository became the public portfolio. Future work includes moving selected browser-side logic behind an authenticated server boundary.

## About and contact

Created by **Aiden / HyeAiden**. [GitHub](https://github.com/hyeaiden) · [Instagram](https://www.instagram.com/hye.aiden/) · [Email](mailto:hello@hyeaiden.com)

This is an unofficial fan project, not affiliated with or endorsed by Square Enix. Final Fantasy names and third-party materials belong to their respective rights holders. See [rights and repository scope](RIGHTS.md).
