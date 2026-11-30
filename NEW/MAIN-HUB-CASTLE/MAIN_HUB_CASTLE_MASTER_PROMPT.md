# EARTH'S HORIZON — MAIN HUB ISLAND, CENTRAL CASTLE & SAFE-ZONE MASTER PROMPT

**Repository:** https://github.com/YUZAKIxNASA/EARTHS-HORIZON  
**Target branch:** main  
**Target engine:** Roblox Studio  
**Priority:** Build this hub first, before unrelated systems.

## 1. Mission

Inspect the complete GitHub repository and the actual Roblox Studio project, then construct the Main Hub Island around the existing main spawn location. Build a large, visually impressive, explorable 3D castle at the center. Create the circular PvP safe-zone boundary and the separate shop area on the RIGHT side of the castle, with functional role-specific NPCs.

This is a real Roblox Studio world-building task. Do not stop at writing documentation, drawing a concept, or generating a prompt.

## 2. Repository audit — mandatory first step

Read every tracked file in the repository, not only the documents listed here. Inspect scripts, assets, configuration, project files, documentation, and references. At minimum, review:

- `Old/PLAN-ONE/PLAN_ONE_EARTH_WORLD_MAP.md`
- `Old/PLAN-ONE/README.md`
- `Old/PLAN-ONE/ROBLOX_SKILLS_INTEGRATION.md`
- `Old/PROJECT_MASTER_PLAN.md`
- `Old/README.md`
- All files under `Old/Second Plan/`, especially `CASTLE_DESIGN.md`, `MAP_LAYOUT.md`, `SPAWN_SYSTEM.md`, `NPC_SYSTEM.md`, `SHOP_SYSTEM.md`, `PVP_SYSTEM.md`, and `TASK_TRACKER.md`
- All files under `PLAN 3/`, especially `PLAN_3_MASTER_GUIDE.md`, `BRANDING_AND_LOGO.md`, and `REAL_TIME_MAP_SYSTEM.md`

Understand existing decisions and dependencies before editing. Identify the current main spawn's exact location, the existing island footprint, current safe-zone/PvP implementation, shop requirements, NPC architecture, logo asset, and any existing Roblox Studio integration.

Do not claim that GitHub documentation proves a feature exists in the Roblox place. Report missing Studio access or missing assets honestly.

## 3. Preserve existing work

- Do not delete, overwrite, or replace the existing Earth-scale world foundation.
- Preserve PLAN ONE and the existing Live World Map, including telemetry, movement updates, privacy handling, backend synchronization, reconnect and stale-session handling.
- Preserve existing scripts, models, assets, configuration, and working systems.
- Reuse existing spawn, NPC, shop, combat, and persistence architecture where possible.
- Do not create duplicate systems or unrelated new features.
- Do not move or rename existing files merely to make the folder structure look different. If a proposed move could break links, scripts, tooling, or project workflows, leave the original in place and document the reason.
- Never commit secrets, credentials, API keys, or private user data.

## 4. Exact hub layout

Use the EXISTING main spawn location as the center reference. Build the castle centered around that spawn area; do not move the spawn arbitrarily to an unrelated location.

Prepare a top-down orthographic 2D layout before construction. It must show:
- The large central castle and its footprint.
- The exact main spawn point at the castle's front/central arrival area.
- Castle entrance, courtyard, and approach path.
- The circular plaza and roads.
- The circular PvP safe-zone boundary and its radius.
- The shop district on the RIGHT side of the castle when viewed from the agreed map orientation.
- Individual shop buildings and their NPC positions.
- Other required service/NPC locations already defined in the repository.
- Clear paths and exits to the wider world.

Add a north arrow, legend, scale reference, and labels. State the map orientation explicitly so “right side” is unambiguous. Keep the castle as the dominant central landmark. Do not crowd the spawn or block the main entrance.

The approved 2D layout must guide the 3D build. Do not silently change the layout during implementation.

## 5. Large central castle

Construct a large, detailed, realistic medieval/fantasy-inspired castle that is clearly visible and recognizable from the hub approach.

Exterior requirements:
- Grand main entrance and substantial gates.
- Multiple tall towers and defensive walls.
- Main keep with coherent proportions.
- Roofs, windows, balconies, battlements, flags, and architectural detailing.
- A navigable courtyard and clear entrance approach.
- Appropriate lighting and environmental detailing.

Interior requirements:
- Large entrance hall and central hall.
- Accessible rooms and corridors.
- Multiple floors where practical.
- Walkable stairs, accessible towers, and balconies/viewpoints.
- Functional doors/passages and sensible collision.

Quality requirements:
- Realistic 3D Roblox construction, not a Minecraft block-by-block castle.
- Correct player-scale proportions.
- No floating parts, broken geometry, blocked routes, fake doors, or inaccessible decorative spaces.
- Use Terrain, Models, MeshParts, and approved assets appropriately.
- Inspect third-party assets for suspicious scripts before use.
- Optimize part count, draw calls, streaming, memory, and mobile performance.
- Do not use unapproved or unavailable assets. Do not invent the location of the project logo.

## 6. Circular safe zone and 20-second combat lockout

Implement the circular zone according to the existing `Old/Second Plan/PVP_SYSTEM.md` requirements.

- The designated circular area around the Main Hub/Castle is a PvP safe zone.
- Make its circular perimeter clearly visible using the project's specified red boundary treatment.
- Inside the safe zone, player-versus-player damage is disabled.
- When a valid PvP hit occurs outside the safe zone, apply/refresh a 20-second combat tag to BOTH attacker and victim.
- A combat-tagged player must NOT be allowed to enter the safe zone until 20 full seconds have passed since their latest valid PvP hit.
- Further valid hits refresh the 20-second timer.
- Show a clear remaining-time indicator or warning when entry is denied.
- Enforce all damage, zone membership, tag state, timer expiry, and entry denial on the server. Never trust client-supplied timer or position values.
- Handle teleport attempts, respawn, disconnect/rejoin, boundary-edge cases, and movement exploits.
- Do not confuse a visual timer with the actual server-authoritative restriction.

The boundary must be a real gameplay boundary, not merely a decorative ring.

## 7. Shop district on the RIGHT side

Build the shop area on the right-hand side of the central castle according to the approved top-down layout.

- Each approved shop category must have its own distinct building; do not combine all shops into one generic building.
- Give each building a readable sign, recognizable exterior, accessible interior, and clear entrance.
- Keep enough space between buildings and maintain clear walking paths.
- Follow the exact shop categories and item requirements already documented in the repository. Do not invent categories, stock, or prices.

### Role-specific NPCs

Place NPCs inside or immediately at their assigned shop/service locations. Each NPC must have a distinct, documented job. Examples only where supported by the existing design:
- A vendor assigned to a specific shop category.
- A bank service NPC assigned to the bank.
- An information/help NPC assigned to an information point.

For every NPC, define its display name, role, assigned building/location, interaction range, prompt/dialogue, and actual action. NPCs must not all perform the same generic interaction.

Reuse the existing NPC and economy architecture. Any purchase, deposit, withdrawal, inventory, or player-state change must be validated by the server and connected to the actual existing systems. Do not create fake buttons, placeholder purchases, disconnected currencies, or NPCs that imply unavailable functionality.

If a required backend/system does not exist yet, build only the approved environment/NPC placement that can safely be completed, document the dependency, and do not fake the missing feature.

## 8. Main spawn behaviour

The main spawn must be positioned at the designated castle arrival/spawn point.

Integrate the existing or planned `/spawn` command:
- Running `/spawn` teleports the player directly to the Main Hub Island castle spawn point.
- It must never send the player to a random location or into water.
- Use the actual configured spawn object/position, not an unrelated hardcoded coordinate.
- Validate the request on the server.
- Handle missing character/root part, respawn, and repeated requests safely.
- Preserve normal chat behaviour.

Do not implement unrelated slash commands in this construction task.

## 9. Branding and simple presentation

Use the approved EARTH'S HORIZON logo/wordmark found in the repository. Preserve the original asset and proportions. Do not invent a replacement logo or use another game's branding.

Keep the world presentation clean and readable. Do not apply an unrelated purple palette or excessive decorative UI. Any UI should follow the existing EARTH'S HORIZON design references.

## 10. Implementation workflow

1. Repository and Roblox place audit.
2. Baseline report with exact existing spawn, island and relevant system locations.
3. Top-down 2D hub layout.
4. Review layout against existing castle/map/PvP/shop/NPC documents.
5. Build the central castle around the existing spawn.
6. Build the circular safe-zone boundary and implement/test its server-side 20-second combat lockout.
7. Build the right-side separate shop buildings and place role-specific NPCs.
8. Connect `/spawn` to the actual castle spawn point.
9. Test multiplayer, navigation, collision, mobile/desktop performance, and existing system compatibility.
10. Update documentation and provide evidence.

Work in small, reversible steps. Do not begin unrelated world regions or later plans before this hub milestone is reviewed.

## 11. Acceptance checklist

- [ ] The castle is actually built in the Roblox place.
- [ ] The castle is large, central, visually clear, and centered on the existing main spawn area.
- [ ] The top-down map accurately matches the built environment.
- [ ] Castle interiors, floors, stairs, towers, and courtyard are accessible.
- [ ] Circular safe-zone boundary is visible and matches the approved layout.
- [ ] PvP damage is disabled inside the safe zone.
- [ ] Both participants receive a server-authoritative 20-second combat tag after valid PvP combat.
- [ ] A tagged player cannot enter the safe zone until the timer expires; additional hits refresh it.
- [ ] Separate shop buildings are located on the right side of the castle.
- [ ] Each placed NPC has its own documented role and working interaction, or a clearly documented system dependency.
- [ ] `/spawn` reaches the real castle spawn point.
- [ ] No player is sent into water or obstructed geometry by spawn.
- [ ] Existing Live World Map and PLAN ONE functionality remain intact.
- [ ] Desktop and mobile checks have been performed and results recorded.
- [ ] Changed files, screenshots/evidence, tests, and remaining work are documented.

## 12. GitHub and final report

Update the existing castle, map, spawn, NPC, shop, PvP, and task-tracker documentation in place where appropriate. Keep historical requirements intact; add implementation status and evidence rather than deleting old decisions.

Before committing:
- Review the complete diff.
- Confirm no unrelated files were changed.
- Confirm no secrets were added.
- Confirm all reported tests were actually run.
- Commit to the existing `main` branch only if repository permissions and project workflow allow it.

Final report must distinguish:
1. What was designed.
2. What was actually built in Roblox Studio.
3. What was uploaded/committed to GitHub.
4. What was tested and the observed results.
5. What remains blocked or incomplete.

Do not mark the castle, safe zone, NPCs, shops, or spawn complete based on documentation alone.

**FINAL PRIORITY: Build the large central castle at the existing spawn, create the circular 20-second combat-lockout safe zone, and build the separate NPC-operated shop district on the castle's right side.**
