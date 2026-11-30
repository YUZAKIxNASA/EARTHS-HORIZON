# PLAN 3 — Master Implementation Guide

## 1. Mission

Implement the new EARTH'S HORIZON systems documented in this folder. These are new requirements, not permission to rebuild the whole project or replace existing architecture.

## 2. Required reading order

1. Read this guide.
2. Read `REAL_TIME_MAP_SYSTEM.md`.
3. Read `PLAYER_INFORMATION_PANEL.md`.
4. Read `LOGIN_WELCOME_MESSAGE.md`.
5. Read `BRANDING_AND_LOGO.md`.
6. Inspect the current repository, Roblox project structure, existing scripts/modules, UI, data services, backend and assets before proposing code changes.

## 3. Project constraints

- Target platform: Roblox.
- The world is a natural 3D open-world experience, not a Minecraft/block-by-block clone.
- The companion website live map must show real game-world state.
- The Pro End SMP screenshots are inspiration for the side information panel and login message layout only.
- Use EARTH'S HORIZON identity, not Pro End branding.
- Reuse existing systems where they already meet requirements. Do not create duplicate economy, rank, profile, chat, map, or data services.
- Preserve existing work, models, assets, configuration, and project architecture.
- Do not delete or overwrite unrelated files.
- Do not fabricate live values, world changes, player locations, server status, ping, money, ranks, addresses, or ports.
- Keep secrets and credentials out of client code, browser bundles, and committed documentation.
- Treat all technical choices not confirmed by the repository as open decisions.

## 4. Recommended implementation sequence

### Stage 0 — Inspect and report
Inventory the current codebase and assets. Identify the existing UI, world-change events, persistence, economy/rank/profile services, chat/message bar, backend and website map. Report reuse opportunities, gaps, risks and proposed file changes. Do not code until the inspection report is complete.

### Stage 1 — Data contract and live map
Define the authoritative world-change event/data contract and secure server-to-backend path. Prototype tree removal/placement and structure changes end-to-end. Then implement map rendering, live updates, persistence, reconnect and stale/error states.

### Stage 2 — Player information panel
Integrate the left-side panel with existing authoritative player/server services. Implement the slide-in/slide-out toggle and responsive layout.

### Stage 3 — Login welcome message
Integrate the one-time-per-join welcome notification with the existing chat/message bar and actual player data.

### Stage 4 — Verification and polish
Run the acceptance checks in each system document, test reconnect/respawn/resizing and report any unsupported fields honestly.

## 5. Required agent workflow

- Before changing files, explain the inspected architecture and list intended files.
- Make small, reviewable changes.
- Keep implementation notes and tests aligned with actual behaviour.
- Do not mark a feature complete until it has been tested in the Roblox environment and, for the map, through the website/backend flow.
- If an API, service, or asset is missing, document the blocker and propose the smallest safe next step. Do not invent it.

## 6. Completion report

For every stage, report:
- Files inspected and changed.
- Existing systems reused.
- New systems added.
- Tests performed and results.
- Known limitations and unresolved decisions.
- Whether the feature is implemented, partially implemented, or only specified.

PLAN 3 is a requirements package. A successful documentation upload does not mean the game systems themselves have been implemented.
