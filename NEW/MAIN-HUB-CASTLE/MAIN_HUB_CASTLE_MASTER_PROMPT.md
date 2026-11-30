# EARTH'S HORIZON — CENTRAL CASTLE 3D REBUILD MASTER SPECIFICATION

Repository: https://github.com/YUZAKIxNASA/EARTHS-HORIZON
Branch: main
Engine: Roblox Studio / Luau
Priority: Main Hub Castle milestone only.

## 0. Required outcome
Rebuild the castle at the EXISTING Main Hub spawn as a large, impressive, fully playable 3D landmark. The previous result looked small, crude and box-shaped. That is NOT an acceptable final castle. Create a coherent medieval-fantasy fortress with a strong silhouette, layered architecture, designed geometry, varied rooflines, tall towers, a monumental gatehouse and accessible interiors.

The supplied image is only a visual reference. Improve its scale, proportions, geometry, materials, detail and composition. Never paste a flat image into the world or present a pile of plain rectangular Parts as a finished castle.

## 1. Inspect first
Inspect the complete tracked repository and actual Roblox Studio project before changing anything. Read:
- Old/Second Plan/CASTLE_DESIGN.md
- Old/Second Plan/MAP_LAYOUT.md
- Old/Second Plan/SPAWN_SYSTEM.md
- Old/Second Plan/NPC_SYSTEM.md
- Old/Second Plan/SHOP_SYSTEM.md
- Old/Second Plan/PVP_SYSTEM.md
- Old/Second Plan/Roblox Game Development Skills List.md
- PLAN 3/PLAN_3_MASTER_GUIDE.md
- PLAN 3/REAL_TIME_MAP_SYSTEM.md
- PLAN 3/BRANDING_AND_LOGO.md

Inspect all other files, scripts, assets, terrain, models, meshes, map pipeline, spawn objects, zones, combat, NPCs, shops, bank, logo and Studio integrations too. Identify the exact existing spawn transform, island bounds, orientation, scale, coordinate convention and dependencies. Report the audit and intended changes before editing.

### 3D-object skill requirement
Locate and use the actual installed 3D object/model creation skill supplied to the project. Read its instructions and follow its modelling workflow. Also use relevant available Roblox skills from the project skill pack:
- roblox-world-level-design
- roblox-asset-pipeline
- roblox-studio-workflow
- roblox-performance-optimization
- roblox-mobile-playtest
- roblox-playtest-qa
- roblox-creator-store-security-audit
- roblox-luau-architecture and roblox-debugging-bugfix where code is required.

Do not assume a skill is installed merely because its name appears in documentation. If the 3D-object skill is missing or inaccessible, state that exact blocker and use the best available Roblox 3D modelling workflow. Never falsely claim the skill was used.

## 2. Preserve existing work
Preserve PLAN ONE, the Earth-scale world, Main Hub Island, Live World Map, player information panel, bank interaction and all working systems. Do not replace the world with an empty baseplate. Do not delete or move existing files just for tidiness. Reuse existing spawn, zone, combat, NPC, shop, bank, economy, persistence and map architecture. Do not create duplicate services. Keep changes reversible. Never commit secrets, credentials, API keys or private player data.

## 3. Top-down map before building
Create a measured orthographic top-down hub layout before 3D construction. Use the actual world coordinates and scale; do not guess. Show:
- Existing main spawn and facing direction.
- Large central castle footprint, gate, courtyard, towers and paths.
- Circular plaza and roads.
- Separate shops on the RIGHT side of the castle; explicitly state north/orientation so right is unambiguous.
- Separate bank building and Banker Thorne / Central Bank Teller NPC location, preserving the existing E interaction.
- All approved service/shop NPCs and their documented roles.
- Circular safe-zone perimeter, radius and PvP exterior.
- Exits to the wider world.

Include north arrow, scale, legend, building footprints, entrances and NPC labels. Check overlaps and clear paths. The castle must be the dominant landmark. The 3D build must follow the map; document any measured revision.

## 4. Castle modelling and visual quality
Create a monumental central keep with a strong silhouette. Include:
- Grand gatehouse, large gates and a clear approach road/bridge/stair suited to terrain.
- Multiple tall defensive towers with varied heights and designed roof silhouettes.
- Thick curtain walls, corner transitions, battlements, parapets and wall-walks.
- Main keep, courtyard and coherent front, rear and side elevations.
- Designed roof forms, eaves, ridge details and roof materials.
- Arched windows, recessed openings, stone frames, columns, buttresses, cornices and stone courses.
- Balconies, terraces, stairs, landings and railings.
- Gate details such as arches, doors, hinges, metal bands and heraldic accents.
- Interior floors, ceilings, supports, doors, corridors and lighting.

Use actual 3D modelling techniques, meshes and modular architectural assets for visible geometry. Roblox Parts may be used for collision, hidden supports and sensible structural modules, but the visible final architecture must not look like oversized cubes. Avoid identical repeated towers, flat rooflines, primitive geometry, floating parts, fake doors, inaccessible decorative rooms, broken stairs or blocked paths.

### Playable interior
Provide a grand entrance hall, central hall, reception/navigation point, accessible side rooms, corridors, upper level where practical, walkable stairs, accessible tower interiors/viewpoints and clear exits to courtyard/plaza. All intended spaces must be reachable by a normal player.

### Visual quality gate
Inspect the result from:
1. Long-distance island approach.
2. Player eye-level at spawn.
3. Front three-quarter view.
4. Both side elevations and rear.
5. Top-down view.
6. Interior navigation route.

If it still looks like a boxy blockout, toy fort, pile of cubes or placeholder, do not accept it. Refine silhouette, scale, roof forms, arches, wall depth, materials, lighting and detail. Capture evidence screenshots from these views.

## 5. Materials and branding
Follow the existing EARTH'S HORIZON world art direction. Do not use the PlayCode purple palette or unrelated UI styling. Use a restrained believable mix of stone, timber, roof material and metal. Use the approved EARTH'S HORIZON logo asset only if it is actually found; do not invent a path, redraw or distort it. Ensure readable lighting and mobile-friendly contrast.

## 6. Spawn
Centre the castle around the existing spawn; do not arbitrarily move the spawn. Position the arrival point safely and orient players toward the grand entrance. Connect the existing /spawn command to the actual configured castle spawn object, not an unrelated hardcoded coordinate. Validate on the server; handle missing character/root part, respawn and repeated requests. Never place players in water or inside geometry. Preserve normal chat behaviour.

## 7. Circular PvP safe zone and 20-second combat tag
Follow Old/Second Plan/PVP_SYSTEM.md and reuse existing combat/zone services:
- Visible circular red boundary matching the approved map.
- PvP damage disabled inside the safe zone.
- Valid PvP combat outside the zone tags BOTH attacker and victim for 20 seconds.
- Further valid hits refresh the timer.
- A tagged player cannot enter until 20 seconds have elapsed since their latest valid PvP hit.
- Deny entry server-side and show a clear warning/countdown.
- Enforce damage, zone membership, movement/teleport edge cases, respawn and reconnect on the server.
- A visual timer alone is not enforcement.
- NPC/environment damage is not PvP unless existing rules explicitly say so.

## 8. Right-side shops, bank and NPCs
Build distinct buildings for each shop category already approved in repository documents. Do not invent categories, stock, items or prices. Put them on the castle's right side in the agreed map orientation. Keep the bank separate and preserve Banker Thorne / Central Bank Teller and the existing E prompt flow.

Every NPC must have a verified distinct job, name, building/location, interaction range, prompt/dialogue and real action. Do not create decorative NPCs that imply unavailable features. Purchases, bank actions, currency and inventory changes must use existing systems and server validation. If a backend is missing, document the dependency; do not fake transactions or buttons.

## 9. Live World Map integration
The actual castle and hub structures must appear in the existing PLAN 3 Live World Map:
- Use the existing authoritative world-change pipeline and coordinate/projection conventions.
- After Roblox server acceptance and recording, publish validated castle/building/road/boundary changes through the existing backend contract.
- Show the real castle footprint/structure in the correct map region.
- Preserve persistence, reconnect, event ordering, stale/live states and player privacy.
- Do not fabricate map markers or claim live sync without evidence.
- Verify after website refresh/reconnect and record measured update delay.
- If Studio-to-backend access is unavailable, report the precise blocker; do not claim the website map changed.

## 10. Performance and security
Target desktop and mobile. Use streaming where appropriate, modular models, sensible collision, reasonable part count and memory. Avoid unanchored parts, expensive per-frame loops, huge textures and unnecessary physics. Audit third-party assets for suspicious scripts. Keep gameplay authority server-side; validate remote calls, positions, purchases and combat state. Keep secrets out of client code and website bundles.

## 11. Execution stages
A. Audit repository, Studio place, skills and current systems; report exact spawn/map architecture.
B. Produce measured top-down layout and visual direction.
C. Build correct 3D footprint, scale, circulation and silhouette; review all camera angles.
D. Complete detailed 3D modelling: meshes/modular architecture, materials, roofs, arches, battlements, gatehouse, interiors and lighting.
E. Integrate safe-zone boundary, right-side shops, bank and role-specific NPC placements.
F. Connect /spawn and server-side 20-second combat lockout; reuse existing systems.
G. Publish accepted world changes through existing Live Map pipeline and verify website.
H. Run multiplayer, mobile/desktop, collision, navigation, performance, security, persistence and regression tests; update docs with evidence.

Do not start unrelated commands, regions or future systems before this milestone passes review.

## 12. Acceptance checklist
- [ ] Complete repository and Studio audit.
- [ ] Actual 3D-object skill located and used, or absence explicitly reported.
- [ ] Measured top-down map matches the built world.
- [ ] Large central castle centred on existing spawn.
- [ ] Castle is not a crude box/cube blockout.
- [ ] Designed towers, varied roofs, gatehouse, battlements, arches, materials and architectural depth.
- [ ] Intended interiors, stairs, towers and routes are accessible.
- [ ] Correct player scale and collision.
- [ ] Separate right-side shops and bank unobstructed.
- [ ] NPC roles/interactions match approved systems.
- [ ] Red circular safe-zone boundary matches map.
- [ ] Server-side 20-second combat lockout passes tests.
- [ ] /spawn reaches the real castle spawn safely.
- [ ] Live Map reflects accepted castle/building changes from real world data.
- [ ] PLAN ONE, existing Live Map, player panel and bank still work.
- [ ] Desktop/mobile performance results recorded.
- [ ] Evidence screenshots captured from approach, front, sides, rear, top-down and interior.
- [ ] Docs/task tracker updated with actual status.

## 13. GitHub and truthful completion report
Update existing castle/map/task documents in place. Preserve historical decisions; append actual implementation details, measured coordinates, model/script names, tests, screenshots/evidence and remaining dependencies. Review the full diff, avoid unrelated changes/secrets, and commit to main only if the repository workflow and permissions allow it.

Final report must separate: (1) designed, (2) actually built in Roblox Studio, (3) committed to GitHub, (4) verified in Live World Map, (5) tested and observed results, (6) blocked/incomplete.

A prompt, screenshot, 2D plan, code file or documentation update is NOT proof that the Roblox castle is built.

FINAL SUCCESS CONDITION: a large, high-quality, fully modelled playable 3D central castle at the existing Main Hub spawn, with the approved hub layout, right-side shops/NPCs, functional safe-zone rules and verified Live World Map integration.
