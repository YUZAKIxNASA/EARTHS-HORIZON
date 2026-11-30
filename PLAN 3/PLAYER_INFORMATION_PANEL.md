# PLAN 3 — Player Information Side Panel

## 1. Reference and intent

Use the supplied Pro End SMP screenshots as a reference for the information hierarchy and compact pixel/game-server presentation. Recreate the general concept for EARTH'S HORIZON; do not copy Pro End branding, logo, exact proprietary assets, or private backend. The EARTH'S HORIZON version must use its own branding and existing game UI conventions.

## 2. Placement and visibility

- Place the information panel on the **left side** of the game display/HUD.
- The panel should be visible in the intended gameplay/menu state without covering essential controls or obstructing play.
- Add a small, clearly visible toggle button at the panel edge.
- When pressed, the panel should smoothly slide inward/off-canvas and become hidden/collapsed.
- When pressed again, it should smoothly slide outward into its original left-side position.
- The button must remain reachable in both expanded and collapsed states.
- Use a short, smooth slide animation; respect reduced-motion/accessibility preferences where applicable.
- Maintain correct layout on supported screen sizes and aspect ratios.

## 3. Information hierarchy

The reference shows these groups. Display only values that the real game/backend can provide:

### A. Server identity
- EARTH'S HORIZON logo/wordmark.
- Server or experience name.

### B. Player profile
- Current player's actual Roblox username/display name, according to the selected identity convention.
- Player rank/role, only if a real rank/permission system exists.
- Current money/bank balance, only if the project's economy system exists and returns an authoritative value.

### C. Server information
- Current ping/latency, measured from a real connection where technically available.
- Current online player count and maximum capacity, sourced from the actual server/service.
- Server/experience status, if available.
- Server address/port only if Roblox exposes a meaningful, safe value for this experience. Do not invent an address or port, and do not expose private infrastructure details or secrets.

## 4. Data and refresh behaviour

- Bind every displayed value to the existing authoritative Roblox/game services or approved backend.
- Do not hardcode screenshot values such as OWNER, money amounts, 10ms, 1/10, an address, or a port.
- Update values when their underlying data changes, using the existing state/event architecture.
- Show a clear unavailable state when a value cannot be retrieved; do not substitute fake values.
- Ensure the panel does not leak another player's private information.

## 5. Visual direction

- Use the EARTH'S HORIZON text logo/branding supplied for this project.
- Preserve a compact, readable, game-style information layout inspired by the reference's grouped labels and high-contrast text.
- Use typography and colors compatible with the established EARTH'S HORIZON interface; do not import Pro End SMP's logo, server name, or identity.
- Maintain clear spacing, alignment, and contrast. Avoid unnecessary decoration that reduces readability.

## 6. Integration and resilience

- Integrate with the existing HUD and UI architecture after inspecting the project.
- Do not create a second competing profile, rank, or economy system if one already exists.
- The panel should not block movement, camera controls, chat, or other critical input.
- Handle respawn, reconnect, missing data, and screen resizing.
- The expanded/collapsed state may persist during a session if compatible with existing UI state conventions; do not add cross-session persistence unless required.

## 7. Acceptance checks

- Panel appears on the left side and shows the correct EARTH'S HORIZON identity.
- Username, rank, and balance reflect the logged-in player and authoritative systems.
- Ping and online count reflect real measurements/service data when available.
- Unsupported address/port values are omitted or clearly marked unavailable.
- First toggle press slides the panel inward; second press slides it outward.
- Toggle remains accessible in both states.
- Panel works across supported screen sizes and does not obstruct essential gameplay.
- No Pro End branding or fabricated values remain.
