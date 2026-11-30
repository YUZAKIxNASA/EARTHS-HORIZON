# PLAN 3 — Real-Time World Map System

## 1. Goal

Create an interactive map for the EARTH'S HORIZON companion website that represents the actual Roblox game world. The map must not remain an empty/blank panel when world data is available. It must reflect real changes made in the game, including small environmental edits.

## 2. Required live-change behaviour

The map/data layer must reflect supported world changes, including:

- A tree being cut down or removed.
- A new tree being planted or placed.
- Buildings, houses, villages, castles, roads, or other structures being created, moved, changed, or removed.
- Relevant terrain edits and changes to the explored/known world.
- Player positions and online state only where permitted by the game's privacy rules and the user-facing feature scope.

A change should appear after the game server has accepted and recorded it. Do not show an unconfirmed client-side action as authoritative world state.

## 3. Data flow and authority

1. Roblox server-side systems are the authoritative source for world state.
2. When a supported world mutation succeeds, the server records a structured change event or updates the authoritative world-state record.
3. A secure backend/API receives validated server-originated updates.
4. The website map consumes the latest authorized world state and change events.
5. The map updates the affected region/feature without requiring the visitor to manually reload the entire page.

Never trust arbitrary client-submitted coordinates or change events. Validate permissions, object types, coordinate bounds, event ordering, and ownership/authorization on the server/backend.

## 4. Real-time expectations

- Prefer push-based updates (for example, a secure WebSocket or another suitable real-time transport) when supported by the chosen architecture.
- A polling fallback may be used if push transport is unavailable; clearly document its refresh interval and resulting delay.
- Update only the changed map features/tiles/regions where practical rather than redrawing the entire world for every event.
- Handle reconnects, duplicate events, out-of-order events, and temporary network loss.
- Include a last-updated timestamp or live/stale connection indicator so users can distinguish current data from stale data.
- Do not promise zero latency. Define and test a realistic update target after the backend and Roblox constraints are inspected.

## 5. Map display requirements

- Show the real game-world representation and available geographic/terrain information.
- Provide a useful initial view, map bounds, zoom and pan controls, and sensible loading/empty/error states.
- An empty state must explain whether world data has not yet been published, is loading, or is unavailable. Never fill the map with fake trees, fake buildings, or fabricated player markers.
- Use distinct, readable map representations for terrain, vegetation, buildings/structures, roads, and permitted player markers.
- When a supported feature changes, update its corresponding map representation.
- If a visitor selects a map feature, show only verified information available for that feature.

## 6. Persistence and history

- World changes must persist according to the project's selected storage design.
- The system should be able to recover the latest map state after a website refresh or reconnect.
- Consider a change history/event log so the system can replay changes after temporary disconnection. Retention policy and storage design remain architecture decisions.
- Avoid creating duplicate objects when replaying events.

## 7. Performance and security

- Use spatial partitioning, region/tile loading, or another suitable approach for a large world.
- Avoid sending the entire world state on every small change.
- Authenticate server-to-backend updates. Keep API secrets and credentials out of Roblox client scripts and website bundles.
- Rate-limit and validate incoming updates.
- Apply privacy controls to player location display. Do not expose precise player positions unless the feature is explicitly approved and safe.

## 8. Failure states

The map must communicate:
- Initial loading.
- No published world data yet.
- Live connection established.
- Connection lost / reconnecting.
- Data stale, including last successful update time.
- Backend or map-data error.

Do not silently present cached data as live.

## 9. Acceptance checks

- Cutting a tree in the Roblox world causes the corresponding map feature to update after the server confirms the change.
- Planting/placing a tree updates the corresponding map feature.
- Creating or removing a structure (including a castle) updates the correct map region.
- Supported terrain changes are reflected at the documented level of map detail.
- A website refresh restores the latest persisted map state.
- Disconnect/reconnect does not permanently lose changes or duplicate map objects.
- No fabricated map objects, player markers, or live indicators are shown.
- Update latency and polling/push behaviour are measured and documented.

## 10. Open technical decisions

Do not guess these before repository and prototype inspection: map projection/coordinate mapping, world scale, map renderer/library, tile or region format, database, backend/API, event schema, update transport, retention, and target update latency.
