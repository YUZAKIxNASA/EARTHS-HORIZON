# EARTH'S HORIZON — SECOND PLAN
## Central Castle, Spawn Hub, NPCs, Separate Shops, Bank & PvP Safe Zone

> Status: Planning baseline committed to the repository. This document does not claim that Roblox Studio assets or gameplay scripts have been implemented.

## Non-negotiable preservation
- Inspect the full repository and current Roblox place before editing.
- Preserve PLAN ONE and the existing Phase 1 live world map exactly; do not rebuild, overwrite, or relocate working files.
- Do not move runtime-required files into Old. Only archive superseded planning/reference documents after checking links and dependencies.
- Build the new work incrementally under this Second Plan folder and keep a clear task log.
- Do not fabricate the contents of the Claude document. Add it to Old only when the actual source document is available.

## Priority and quality bar
The castle may be scaled up as much as the layout needs. Correct placement, complete interiors, working interactions, clear navigation, and reliable systems matter more than minimizing size. Do not leave placeholder buildings, dummy NPCs, nonfunctional buttons, or disconnected economy systems.

## Required order
1. Audit repository, Roblox place, PLAN ONE, existing map, scripts, and asset dependencies.
2. Produce and review an accurate top-down 2D layout before 3D construction.
3. Build the central castle and circular spawn hub.
4. Build each shop as a separate, clearly signed building with its own interior, NPC/service interaction, catalogue and real purchase flow.
5. Build the bank with secure deposit/withdrawal and server-authoritative balances, integrated with the existing economy if present.
6. Add information and service NPCs with distinct roles, dialogue and interaction points.
7. Implement and test the safe-zone/PvP boundary and 20-second combat lock.
8. Run multiplayer, exploit-resistance, performance and mobile playtests; update the tracker with evidence.

## Castle and hub
- Place one large, explorable castle at the exact center of the main spawn region.
- Include a grand entrance, gates, towers, walls, courtyard, accessible interior rooms and sensible player circulation.
- Surround it with a spacious circular plaza, readable roads, lighting, signs and accessible paths.
- Make the castle size fit the functional layout; do not shrink required buildings or crowd the hub to meet an arbitrary scale.

## Separate shop buildings
Create a distinct building for every shop category identified during the project audit. Do not combine all categories into one generic shop. Each must have its own exterior identity, sign, interior layout, assigned NPC/vendor, catalogue, prices, purchase validation, feedback and inventory/economy integration. First document the shop categories and dependencies in SHOP_SYSTEM.md; do not invent categories or item prices without project/user approval.

## NPCs and services
Place NPCs at deliberate, mapped positions. Give each NPC a clear purpose, readable name/signage, interaction range and server-validated actions. Include information/help and shop/bank service NPCs as appropriate. Avoid decorative NPCs that appear interactive but do nothing.

## Bank
Create a dedicated bank building, counter/interior and bank NPC. Support deposit and withdrawal only through server-authoritative checks. Validate balances, amounts, ownership and persistence; prevent negative balances, duplicate transactions and client-side balance edits. Reuse existing currency/economy architecture; do not create a disconnected wallet.

## PvP and safe zone
- Mark the safe-zone perimeter clearly with a red circular boundary in the approved top-down map and in-world.
- PvP damage is disabled while both relevant players are within the safe zone; enforce this on the server, not just UI/client scripts.
- PvP is enabled outside the safe zone according to the existing combat design.
- Track both attacker and victim when valid PvP damage occurs. Refresh a 20-second combat tag on further combat.
- A combat-tagged player must not enter the safe zone until 20 seconds have elapsed without further PvP combat. Block or safely redirect entry and show a clear explanation/countdown.
- Validate teleport/respawn/character movement and all damage paths so players cannot bypass the restriction.
- Define and test edge cases: boundary crossing, simultaneous hits, disconnect/rejoin, death/respawn, NPC/environment damage, and safe-zone spawn protection. Do not tag non-PvP damage unless the existing game rules explicitly require it.

## Top-down 2D reference
The map must show the castle footprint and entrances, spawn point, circular plaza, each separate shop, bank, NPC/service positions, paths, safe-zone extent, red boundary, and PvP exterior. Include a legend, scale/orientation and labelled zones. The final 3D layout must follow the approved map.

## Engineering rules
Use Roblox Studio and Luau. Keep authoritative combat, purchases, banking, and persistence on the server. Reuse existing architecture and naming conventions. Optimize for large worlds and mobile devices. Never add unrequested monetization or unrelated systems. No destructive changes without explicit approval.

## Acceptance criteria
- PLAN ONE/Phase 1 map and its existing files remain intact.
- Approved top-down map matches the implemented 3D layout.
- Central castle and circular hub are explorable and navigable.
- Every documented shop is a separate complete building with a working purchase flow.
- Bank operations are secure, persistent and integrated with the existing economy.
- NPC roles and interactions work as documented.
- Safe-zone protection and outside PvP are server-enforced.
- Both attacker and victim receive a refreshed 20-second combat tag after valid PvP combat; tagged players cannot enter the safe zone.
- Tests, known limitations, screenshots and completion evidence are recorded in TASK_TRACKER.md.
