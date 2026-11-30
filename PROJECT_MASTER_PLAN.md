# EARTH'S HORIZON — Master Project Plan

> **Project name:** EARTH'S HORIZON  
> **Repository:** `YUZAKIxNASA/EARTHS-HORIZON`  
> **GitHub link:** https://github.com/YUZAKIxNASA/EARTHS-HORIZON  
> **Game platform:** Roblox  
> **Project type:** Large-scale, realistic Earth-inspired open-world survival experience  
> **Project status:** Planning / pre-development

---

## 1. Project Vision

EARTH'S HORIZON is an ambitious, persistent-feeling, Earth-scale open-world survival experience built in Roblox. The goal is to create one expansive, natural 3D world that players can explore, survive in, build within, and experience together.

The experience should feel like a living world rather than a collection of disconnected mini-games. Its world should be geographically broad and inspired by the layout and variety of the real Earth.

The project also includes a connected website that will provide a live view of the game world and useful community/game information.

**Optional tagline previously discussed:** “A WORLD BEYOND LIMITS” (not yet confirmed as the official tagline).

## 2. Core Design Direction

- Build for **Roblox**, not Minecraft.
- Create a natural 3D environment, not a block-by-block world.
- Aim for an Earth-scale geographic experience, as expansive as Roblox technology and practical performance allow.
- Use terrain, natural landscapes, trees, forests, villages, towns, cities, roads, and structures to make the world feel inhabited and believable.
- The world should be explored as one coherent large-scale experience, not presented as a small collection of unrelated mini-games.
- Survival gameplay may take inspiration from LifeSteal-style multiplayer survival mechanics, while remaining its own original experience. Specific mechanics are not finalized.
- Existing models/assets are available and can be used as part of world creation. Their exact inventory and organization still need to be inspected in the repository or supplied project files.

## 3. World and Environment

The intended world is based on the broad geographic arrangement of the real Earth.

Planned environment elements include:

- Large natural terrain and varied landscapes.
- Forests, individual trees, and vegetation.
- Villages, towns, and cities.
- Roads and connected travel routes.
- Buildings, landmarks, and other structures.
- A sense of distance, scale, and geographic continuity.

World generation and placement will be developed progressively with AI-assisted workflows. The AI development environment (planned: Antigravity) may help organize, place, generate, and refine world elements using the available models and project assets.

The exact map scale, coordinate system, geographic data source, and world partitioning strategy remain open technical decisions. Do not assume that a literal 1:1 Earth replica is feasible before prototyping Roblox performance and streaming constraints.

## 4. Live Multiplayer World

The intended experience is a shared multiplayer world where players can be present in the same broader world and interact through the survival experience.

Potential live information to support the experience includes:

- Which players are currently online.
- Their approximate or permitted in-world locations.
- Current server status and player counts.
- Player profiles and public statistics.
- Economy information and leaderboards.
- Death history or other survival records, if those mechanics are implemented.

The precise multiplayer architecture, persistence model, data permissions, and update frequency have not yet been finalized. Any public-facing player information must be designed with privacy and abuse prevention in mind.

## 5. Connected Website — Live World Map

A companion website is planned as part of EARTH'S HORIZON.

A key feature is an **interactive live map** connected to the Roblox experience. The intention is for visitors to open the website and see the game world represented on a map, with live information when the game/backend provides it.

Planned website capabilities:

- Interactive world map.
- Live or near-live player markers/locations, subject to privacy and technical feasibility.
- Online player list or player counts.
- Player profiles and statistics.
- Economy information and leaderboards.
- Death history or survival records, if implemented.
- Game/server status.

The website must not display fabricated live data. Live map markers and status indicators must be driven by actual game/server data through a suitable backend or approved integration.

The map's visual style, website framework, hosting provider, backend, authentication, and exact feature scope are still to be decided.

## 6. Technical Direction — Preliminary, Not Final

The following are ideas for investigation and prototyping, not locked architecture decisions:

### Roblox world technology
- Roblox Studio is the target development environment.
- Investigate Roblox Terrain and suitable terrain/model workflows.
- Investigate streaming and world-partitioning approaches, including Roblox StreamingEnabled, to manage large environments and client performance.
- Evaluate procedural or AI-assisted generation for terrain, roads, settlements, and object placement.
- Profile memory, network use, loading time, and performance early. Do not promise an Earth-scale world until a representative prototype proves the approach.

### Website and live data
- A secure backend/data service will likely be needed to receive and serve game state to the website.
- Roblox server-side systems should be the trusted source for authoritative player/world information.
- The website should consume validated backend data; it should not trust arbitrary client-submitted positions or statistics.
- Decide later on the database, API design, update transport (polling or real-time connection), hosting, and deployment.

### Important separation
The game world is built and run in Roblox. The website is a companion interface that visualizes permitted game data. Do not use Minecraft-specific tools or assume Minecraft server integrations; this is a Roblox project.

## 7. Development Workflow

- The GitHub repository is the central place for project documentation and source files.
- The repository is currently private. Keep it private unless the owner explicitly chooses to make it public.
- Antigravity Pro is the planned AI-assisted development environment, with GitHub integration and direct MCP capabilities intended to reduce manual setup.
- Use repository inspection before making structural or architectural changes.
- Preserve existing user-created assets and work. Do not overwrite, delete, or replace files without first understanding their purpose.
- Build in clear phases. Inspect the repository and available assets before deciding implementation details.
- Keep project documentation updated as decisions are confirmed.

## 8. Current Repository State

At the time this document was prepared:

- Repository: `YUZAKIxNASA/EARTHS-HORIZON`
- Default branch: `main`
- Visibility: `private`
- The connected GitHub integration reports access with administrative, pull, and push permissions.
- Repository metadata reported a size of 0 at the time of inspection. This suggests the repository was empty at that check; verify its contents before beginning implementation.

## 9. Working Rules for AI Development Agents

Any AI agent working on EARTH'S HORIZON should follow these rules:

1. Read this master plan before making project changes.
2. Inspect the repository, current branch, files, and existing assets before coding.
3. Do not assume missing requirements; mark uncertain items as open questions.
4. Do not silently change the project's name, Roblox target, core vision, or world direction.
5. Do not turn the project into a Minecraft/block-based game or a mini-game collection.
6. Do not invent live player data, fake server status, or placeholder statistics presented as real.
7. Do not expose secrets, API keys, credentials, private player data, or sensitive server information in source code or public website output.
8. Prefer small, verifiable development phases and test each major system before expanding.
9. Explain major architecture choices and their trade-offs before committing to a direction that affects the whole project.
10. Preserve existing work and assets; avoid destructive changes without explicit approval.

## 10. Decisions Still To Be Made

These topics are intentionally not finalized:

- Exact world scale and how closely the map follows real-world geography.
- Which real-world geographic data or map sources may be used, including their licensing.
- Terrain generation method and world partitioning strategy.
- How existing models/assets are organized and placed.
- Exact survival mechanics and any LifeSteal-inspired systems.
- Multiplayer server architecture and persistence.
- What player location information can safely be shown on the website.
- Backend, database, API, hosting, and website technology.
- Live update frequency and whether updates are near-real-time or periodic.
- Website design, branding details, and public profile/privacy controls.
- Development phases, milestones, and release plan.

## 11. Immediate Next Steps

1. Inspect the repository contents and confirm the current starting point.
2. Inventory any existing Roblox models, assets, scripts, and reference material.
3. Create a small representative Roblox world prototype to test terrain, streaming, travel distance, and performance.
4. Define the first playable survival loop only after the world and multiplayer constraints are understood.
5. Design the data flow required for a trustworthy website live map.
6. Build the companion website incrementally after its data contract and security model are clear.

---

## Project Summary

EARTH'S HORIZON is a Roblox-based, large-scale, natural 3D open-world survival project inspired by the geography and variety of the real Earth. It aims to combine an expansive shared game world with a companion website featuring an interactive live map and real game-connected information such as online players, permitted player locations, profiles, statistics, economy, leaderboards, history, and server status. The world scale and implementation architecture must be proven through practical Roblox prototypes before being finalized.
