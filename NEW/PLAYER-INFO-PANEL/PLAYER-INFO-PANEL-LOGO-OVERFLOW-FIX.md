# EARTH'S HORIZON — Player Information Panel Logo, Coordinates, and Money System Fix

## Objective

Correct the existing in-game Player Information Panel without rebuilding or redesigning the HUD. This update covers three specific requirements:

1. Keep the complete EARTH HORIZON logo inside the panel.
2. Make the player's current position, previously shown as X = 611 and Z = -11, the new local coordinate origin displayed as X = 0 and Z = 0.
3. Add a working Money system and initialize each player's money balance at 0.

Inspect the existing project and implementation before making changes. Preserve all working systems.

## 1. Logo Overflow / Clipping

### Observed Problem

- The logo at the top of the Player Information Panel is partially cut off.
- Part of the artwork extends outside the black panel boundary.
- The displayed logo may be an older asset; verify it against the latest approved logo in the project.

### Required Fix

1. Inspect the existing Player Information Panel hierarchy, scripts, layout constraints, and image assets.
2. Identify the exact ImageLabel/ImageButton or other UI object rendering the logo.
3. Inspect its parent container, Position, Size, AnchorPoint, SizeConstraint, AutomaticSize, ClipsDescendants, ZIndex, and layout/padding constraints.
4. Keep the complete logo visible inside the panel. It must not protrude above, below, or beyond either side of the black panel.
5. Preserve the original aspect ratio. Use proportional scaling (such as ScaleType = Fit where appropriate); never stretch, squash, crop, or distort the artwork.
6. Give the logo a dedicated header area with balanced internal padding. Change the header/container dimensions only as much as necessary.
7. Make the placement responsive across supported screen sizes and aspect ratios, including desktop and mobile. Do not rely on one screenshot's fixed pixel offsets.
8. If a clearly identifiable latest approved EARTH HORIZON logo exists in the project, use it. Do not invent, redraw, recolor, or substitute a logo. If the correct asset cannot be identified, leave the artwork unchanged and report that confirmation is needed.

## 2. Coordinate Origin Reset

### Required Reference

The coordinate values visible in the supplied screenshot are:

- Existing X: 611
- Existing Z: -11

Treat that exact existing in-world position as the new local coordinate origin for the Player Information Panel.

At that reference position, the panel must display:

- X: 0
- Z: 0

This is a coordinate-display/reference-system change. Do not move the player, SpawnLocation, map, terrain, or any world objects just to make the displayed values zero.

### Coordinate Conversion

Use the verified existing world position as the fixed reference:

- Reference world X = 611
- Reference world Z = -11
- Displayed local X = current world X - 611
- Displayed local Z = current world Z - (-11), equivalently current world Z + 11

Therefore, at world position (611, -11), the displayed local coordinates are (0, 0).

Examples for validation:

- World X 611, Z -11 -> Display X 0, Z 0
- World X 612, Z -11 -> Display X 1, Z 0
- World X 611, Z -10 -> Display X 0, Z 1
- World X 610, Z -12 -> Display X -1, Z -1

Keep the existing coordinate axis convention and sign direction. Confirm the actual Roblox coordinate source and ensure the conversion is applied consistently. Do not accidentally swap X and Z or invert an axis.

### Coordinate Requirements

1. Inspect the current coordinate calculation and the exact source of the displayed X/Z values.
2. Store the reference origin in one clearly named configuration/module location rather than scattering magic numbers through scripts.
3. Calculate the displayed local coordinates relative to (611, -11).
4. Keep altitude/height and heading behavior unchanged. This request changes only the displayed X/Z origin unless the existing implementation requires a clearly documented supporting adjustment.
5. Ensure coordinates update as the player moves and remain accurate after respawn.
6. Keep the coordinate display stable and readable in the existing panel.
7. Do not modify the actual world position or the separate Spawn Plate / castle local-coordinate specification.

## 3. Money System — Start at Zero

### Required Behavior

Add a real, functional Money system for the existing player profile panel.

- Every player's initial Money balance must be 0.
- The panel must display the player's actual current balance instead of permanently showing "Unavailable".
- The value must update when valid game systems award or deduct money.
- The balance must persist between sessions using the project's existing data-saving architecture.

### Implementation Requirements

1. Inspect the current player data, profile, server scripts, and persistence system before implementation.
2. Reuse the existing data architecture and avoid creating a duplicate or conflicting player-data system.
3. Add a Money field to the existing player data schema with a default value of 0 for new players.
4. For existing saved profiles that do not yet contain the Money field, safely initialize only the missing field to 0. Do not reset or overwrite existing saved balances or other player data.
5. The server must be authoritative for balance changes. Do not trust client-provided amounts or allow the client to set its own balance.
6. Provide a clear, reusable server-side method/API for legitimate game systems to award or deduct money. Validate amounts and reject invalid values, unintended negative balances, and unauthorized requests according to the game's economy rules.
7. Save and load Money through the existing persistence system. Handle load/save failures safely and avoid falsely displaying an unsaved balance as permanently stored.
8. Update the Player Information Panel when the server-confirmed balance changes.
9. Format the displayed amount consistently with the existing UI. Do not add a shop, purchase flow, rewards, or other economy features unless they already exist or are separately requested.
10. Do not use fake/demo balances or hardcoded changing values.

### Rank Field

Keep the existing Rank field and its current data/display behavior intact. Do not invent ranks, assign arbitrary ranks, or create an unrequested ranking progression system as part of this Money update. If Rank is still unavailable because its system has not been implemented, report that separately.

## 4. Preserve Existing UI and Functionality

- Keep the existing Player Information Panel, black visual style, typography, spacing language, and overall placement.
- Preserve Profile, username, Rank, Money, server information, ping, online-player count, coordinates, altitude, and heading fields.
- Preserve the panel's collapse/expand control and all existing interactions.
- Do not change how unrelated profile/server values are retrieved or updated.
- Do not alter unrelated HUD elements, Roblox default controls, game systems, map objects, or gameplay logic.
- Do not add decorative elements, animations, or extra information.
- Avoid duplicate scripts, duplicate data stores, conflicting coordinate sources, or unnecessary architecture changes.

## 5. Implementation Workflow

1. Inspect the full existing Player Information Panel hierarchy and related scripts.
2. Locate and verify the logo asset and identify the cause of its clipping/overflow.
3. Inspect the current coordinate source and confirm that the screenshot's X=611, Z=-11 is the intended reference location before applying the offset.
4. Inspect existing player-data loading, saving, and update patterns before adding Money.
5. Implement the smallest safe changes within the existing architecture.
6. Test coordinate conversion at the reference point and at positions on both positive and negative sides of each axis.
7. Test new-player Money initialization at 0, existing-profile migration when Money is missing, balance updates, and persistence across rejoin.
8. Test the panel at supported screen sizes, including desktop and mobile, and verify collapsed/expanded states.
9. Run the experience in Roblox Studio and inspect the actual in-game result.

## 6. Acceptance Criteria

### Logo
- The complete approved EARTH HORIZON logo is visible.
- No part is clipped or outside the panel.
- The logo is not stretched or distorted.
- The latest approved asset is used when it can be verified.

### Coordinates
- At the reference world position X=611, Z=-11, the panel displays X=0, Z=0.
- Movement updates local coordinates correctly on both axes.
- Axis directions and signs are correct.
- Altitude and heading remain functional.
- The world and player positions are not moved to force the displayed origin.

### Money
- A new player's initial balance is exactly 0.
- An existing profile missing Money is safely migrated to 0 without erasing other data.
- Valid server-authorized awards/deductions update the displayed balance.
- The balance persists after leaving and rejoining.
- Client exploits cannot arbitrarily set or inflate the balance.
- No fake balance or demo value is displayed.

### Preservation
- Rank and all unrelated panel information remain intact.
- Existing panel interactions and visual design are preserved.
- No unrelated gameplay or world systems are changed.

## 7. Completion Report

After implementation, report:

- Which UI objects, scripts, and assets were inspected.
- Whether the logo asset was confirmed as current or outdated.
- The exact layout/property changes made for the logo.
- The coordinate reference and conversion implemented, with test positions and displayed results.
- Where Money is stored, how it is initialized, updated, and persisted.
- How existing player data was migrated safely.
- Which screen sizes and Roblox Studio play-test conditions were verified.
- Any incomplete feature, failure, or blocker.

Do not claim any part is fixed or complete until it has been implemented and verified in Roblox Studio. A documentation update alone is not proof of an in-game fix.
