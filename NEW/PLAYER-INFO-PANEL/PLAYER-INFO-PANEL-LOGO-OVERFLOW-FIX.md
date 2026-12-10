# EARTH'S HORIZON — Player Information Panel Logo, Coordinates, Money, and Rank System Fix

## Objective

Correct the existing in-game Player Information Panel without rebuilding or redesigning the HUD. This update covers: (1) contain the complete approved EARTH HORIZON logo inside the panel; (2) use the existing world position X=611, Z=-11 as the panel's local coordinate origin, displaying X=0, Z=0 there; (3) add a persistent Money system initialized at 0; and (4) implement the complete Rank catalogue and badge appearance from the user's supplied reference image. Inspect before editing and preserve existing systems.

## 1. Logo Overflow / Clipping

- Inspect the existing panel hierarchy, scripts, constraints, and logo assets.
- Identify the ImageLabel/ImageButton or other object rendering the logo.
- Inspect Position, Size, AnchorPoint, SizeConstraint, AutomaticSize, ClipsDescendants, ZIndex, parent containers, and padding/layout constraints.
- Keep the complete logo inside the black panel, with balanced padding. It must not clip or overflow.
- Preserve aspect ratio; use proportional fitting such as ScaleType=Fit where appropriate. Never stretch, squash, or crop it.
- Make the layout responsive on supported screen sizes and aspect ratios.
- If a clearly identifiable latest approved logo exists, use it. Do not invent, redraw, recolor, or substitute one. Report if the approved asset cannot be identified.

## 2. Coordinate Origin Reset

The screenshot shows existing coordinates X=611, Z=-11. Treat that exact verified world position as the new local display origin. At that position, show X=0, Z=0. Do not move the player, SpawnLocation, map, terrain, or world objects.

Conversion:
- Local X = current world X - 611
- Local Z = current world Z - (-11), or current world Z + 11

Validation examples:
- World (611, -11) -> Display (0, 0)
- World (612, -11) -> Display (1, 0)
- World (611, -10) -> Display (0, 1)
- World (610, -12) -> Display (-1, -1)

Inspect the actual coordinate source, preserve axis/sign conventions, store the reference in one named configuration/module, update values as the player moves and after respawn, and leave altitude/height and heading unchanged. Do not modify the separate Spawn Plate/castle coordinate specification.

## 3. Money System — Start at Zero

- New players start with Money=0.
- Show the actual current balance in the panel, not a permanent Unavailable placeholder.
- Use the existing player-data and persistence architecture; do not create duplicate data stores or conflicting systems.
- Safely add Money=0 only when the field is missing from an existing profile; never overwrite existing balances or other data.
- The server is authoritative for every award/deduction. Validate amounts, permissions, and balance rules; do not trust client-provided values.
- Expose a reusable server-side API for legitimate game systems to award/deduct money.
- Save/load through existing persistence, handle failures safely, and update the UI with server-confirmed values.
- Do not add unrequested shops, rewards, or purchase flows. Do not use fake/demo balances.

## 4. Rank Field and Full Rank System

Implement the full rank system from the supplied image as specified in Section 8 below. Replace the old instruction to leave Rank unchanged: the user has now explicitly approved implementing all ranks shown in the reference. Rank must be server-authoritative, persistent, and displayed with its matching badge in the Player Information Panel. Do not let clients assign or spoof privileged ranks. Keep Rank separate from Money; no automatic money benefits unless separately requested.

## 5. Preserve Existing UI and Functionality

- Keep the existing Player Information Panel, black visual style, typography, spacing language, and overall placement.
- Preserve Profile, username, Rank, Money, server information, ping, online-player count, coordinates, altitude, and heading fields.
- Preserve collapse/expand behavior and all existing interactions.
- Do not alter unrelated HUD elements, Roblox default controls, game systems, map objects, or gameplay logic.
- Avoid duplicate scripts, duplicate data stores, conflicting coordinate sources, and unnecessary architecture changes.

## 6. Implementation Workflow

1. Inspect the complete panel hierarchy, related scripts, existing player data/persistence, and all relevant image assets.
2. Identify and correct the logo clipping cause.
3. Verify that X=611, Z=-11 is the intended reference position before applying the coordinate offset.
4. Implement Money in the existing data architecture with safe migration.
5. Inspect the supplied rank image and existing project assets. Confirm the rank names and reproduce each badge's visual design.
6. Implement server-authoritative rank assignment, permission checks, persistence, and panel display.
7. Test coordinates on both positive and negative sides of both axes.
8. Test Money initialization, migration, updates, and persistence after rejoin.
9. Test every rank, badge display, assignment authorization, and persistence.
10. Test desktop/mobile layouts and collapsed/expanded panel states in Roblox Studio.

## 7. Acceptance Criteria

### Logo
- Entire approved logo is visible, contained, and undistorted.

### Coordinates
- World position X=611, Z=-11 displays X=0, Z=0.
- Movement and sign direction are correct; altitude and heading still work.
- No world/player object is moved to force the display origin.

### Money
- New-player balance is exactly 0.
- Missing Money fields migrate to 0 without overwriting other saved data.
- Server-authorized changes update and persist correctly.
- Client cannot set or inflate balances.

### Rank
- All confirmed ranks from the image exist with exact names and matching badges.
- Rank assignment, display, and persistence work.
- Privileged ranks and actions are protected by server-side authorization.
- Unreadable labels or unavailable original icons are reported, not guessed.

### Preservation
- Existing panel fields, appearance, controls, and unrelated game systems remain intact.

## 8. Full Rank System — Match the Supplied Reference Image

The user explicitly confirmed that the Rank System must match the supplied rank-chart image as closely and exactly as possible. Treat that image as the visual source of truth. This is an approved requirement, not optional.

### Visual Match Requirements

- Reproduce the pixel-art / block-style badge language shown in the reference.
- Match each badge's displayed name, fill/background color, border/outline, text color, icon/symbol, icon placement, proportions, and overall treatment.
- Preserve the reference's six-column grouping and order.
- Do not replace the badge icons with generic emojis or unrelated Roblox icons.
- Do not simplify the catalogue into plain colored text, invent a new palette, or redesign the badges.
- Reuse original project badge assets if available. Otherwise recreate each badge individually and compare visually with the reference.
- Some small labels/icons in the screenshot are low-resolution. Inspect/enlarge the source image and confirm unclear text/symbols; do not silently guess.

### Rank Catalogue — Working Transcription in Reference Column Order

**Column 1 — Staff / Community:** OWNER, ADMIN, MANAGER, MOD, DEV, HELPER, STAFF, FAMOUS, DONATOR, SUPPORTER, TWITCH, YOUTUBE, PLAYER, VILLAGER.

**Column 2 — VIP Tiers:** MVP+, SVIP, WVIP+, WVIP, MVIP+, MVIP, VIP+, VIPS. Verify the last small label against the original image before finalizing.

**Column 3 — Resource / Material Tiers:** NETHERITE, EMERALD, DIAMOND, GOLD, IRON, LAPIS, REDSTONE, COAL.

**Column 4 — Sky Tiers:** SKYGOD, SKYEMPEROR, SKYLORD, SKYZEUS, SKYDUKE, SKYKING, SKYTITAN, SKYELITE, SKYLEGEND, SKYETERNAL, SKYEMPIRE, SKYKNIGHT, SKYPRINCE, SKYNOOB.

**Column 5 — General Prestige Tiers:** HERO, KING, LORD, NOOB, ZEUS, ROYAL, TITAN, MINER, GUEST, MASTER, LEGEND, KNIGHT, HUNTER, WARRIOR.

**Column 6 — Special / Prestige Tiers:** GOD, DUKE, EPIC, ELITE, BARON, DEATH, ANGEL, ARCHER, EMPIRE, FISHER, FARMER, EMPEROR, PALADIN, AMATEUR, CHAMPION, ULTIMATE.

This is a working transcription of the supplied screenshot. Verify every spelling against the source image during implementation; do not silently normalize or rename a rank.

### Rank Assignment and Authority

1. Create one authoritative server-side rank catalogue with stable internal IDs, exact display names, visual badge definitions, and permission levels/flags where needed.
2. Never trust client-supplied rank, ownership, permissions, or assignment requests.
3. Only the authorized OWNER/admin authority configured by the project owner may grant, change, or revoke privileged ranks.
4. Prevent self-assignment of OWNER, ADMIN, or other privileged ranks through LocalScripts, RemoteEvents, client commands, or edited UI.
5. Enforce permissions on the server; displaying a badge must not itself grant privileges.
6. Persist rank assignment using the existing player-data architecture. Safely migrate missing rank data without overwriting other profile fields.
7. Reuse the existing admin architecture if present; do not create an insecure public rank editor.
8. Show the actual server-authoritative rank and its matching badge in the Player Information Panel.
9. Reuse the same rank definitions wherever ranks are displayed to avoid inconsistent copies.
10. Keep Rank separate from Money. Do not automatically award money or benefits based on rank unless separately approved.

### Rank System Acceptance Tests

- Every confirmed rank exists with exact spelling.
- Every badge matches its reference icon, colors, outline, text, and proportions as closely as possible.
- All six groups retain their reference order.
- The actual assigned rank appears in the panel.
- Rank survives leaving and rejoining.
- Unauthorized clients cannot grant or spoof privileged ranks.
- Server-side permission checks protect privileged actions.
- Money, coordinates, logo, profile, ping, online count, altitude, heading, and collapse/expand behavior remain functional.
- Unreadable labels or missing source assets are explicitly reported, not guessed.

## 9. Completion Report

After implementation, report the inspected UI objects/scripts/assets; whether the logo asset is current; logo layout changes; coordinate reference and test results; Money storage, initialization, migration, updates and persistence; rank catalogue, badge assets/recreation, assignment permissions and persistence; tested screen sizes and Roblox Studio conditions; and any blockers.

Do not claim any feature is fixed or complete until it has been implemented and verified in Roblox Studio. A documentation update alone is not proof of an in-game fix.
