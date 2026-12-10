# EARTH'S HORIZON — CENTRAL SPAWN PLATE & REPOSITORY ORGANIZATION UPDATE

Repository: https://github.com/YUZAKIxNASA/EARTHS-HORIZON
Branch: main
Project: Roblox / Earth’s Horizon

## 1. Authoritative spawn location

The project owner has already moved the Spawn Plate to the exact centre of the map. This existing Spawn Plate is the single authoritative placement reference for the castle and central hub.

- Inspect the actual Spawn Plate in the current Roblox Studio place.
- Build/place the castle directly at the Spawn Plate's current world position and orientation.
- Do not use the previous unsuitable spawn/build location.
- Do not create, duplicate, replace or arbitrarily reposition the Spawn Plate.
- Do not move the Spawn Plate to fit the castle. Fit and align the castle to it.
- Position the castle entrance so arriving players face the intended entrance naturally and safely.
- Read the actual position, rotation, dimensions and elevation in Studio; never guess coordinates.
- If the model pivot is misaligned, correct the model pivot/placement transform rather than moving the Spawn Plate.
- Keep the Spawn Plate clear and ensure players do not spawn inside geometry.

## 2. Coordinate origin: Spawn Plate = (0, 0, 0)

Use the centre of the existing Spawn Plate as the local coordinate origin for planning and placing the central hub.

- Define the centre point of the Spawn Plate as local **X = 0, Y = 0, Z = 0**.
- For a top-down 2D layout, use the Spawn Plate centre as **(X = 0, Z = 0)**.
- All castle parts, roads, courtyard elements, shops, bank, NPCs and other approved hub objects must be measured and documented as offsets relative to this origin.
- The castle's intended centre/reference pivot must align with this local origin, unless the approved measured layout explicitly defines a different castle pivot offset.
- Record each object's relative X, Y and Z offset and rotation. State the axis convention clearly: X and Z are horizontal map directions; Y is vertical height.
- Keep the Spawn Plate's actual Roblox world CFrame/position as the transform that maps this local coordinate system into the existing world.
- Convert local offsets to world positions using the Spawn Plate's actual transform. Do not assume that Roblox world position (0, 0, 0) is the Spawn Plate.
- Do not move the entire map, reset terrain, or relocate the Spawn Plate to Roblox world origin just to make its displayed coordinates zero.
- Do not force the Spawn Plate's vertical world height to zero. Local Y = 0 is the Spawn Plate's reference level; objects above or below it use measured local Y offsets.
- Preserve the Spawn Plate's orientation when defining the local X/Z directions, and document which direction is forward.
- Verify the local-to-world conversion in Roblox Studio with test markers or measured reference points before placing the complete castle.

This is a local planning coordinate system centred on the player's spawn, not a command to shift the existing world or terrain to global world coordinates (0, 0, 0).

## 3. Place all hub elements relative to the centre

Use the existing Spawn Plate and its local coordinate origin as the reference for the castle, paths, entrance approach, courtyard and all approved hub elements. Keep the approved shops, bank, NPCs, roads and zones in their documented locations relative to the castle. Do not create duplicate land/islands, duplicate spawn points or unrelated scattered objects. Do not relocate existing working structures without approval.

Before construction, create/update a measured top-down layout showing the Spawn Plate origin (0,0), axis directions, castle footprint, entrance direction and approved hub elements. Include a coordinate table with local offsets and rotations. The layout must match actual Studio coordinates after conversion through the Spawn Plate transform.

## 4. Preserve existing work

This is an update to the existing project, not a rebuild. Inspect the repository and Studio place first. Preserve the existing world, PLAN ONE, Live World Map, player information panel, bank, shops, NPC systems, spawn logic, scripts, assets and all working features. Reuse existing architecture. Do not replace the map with a blank baseplate or delete working content. A documentation update is not proof that a model was placed in Studio.

## 5. Safely organize old repository folders

Inspect every folder and file before reorganizing.

- Keep historical, obsolete or superseded planning material together under the existing `Old/` archive structure where safe.
- Preserve historical files and their contents; do not discard information.
- Keep active/current work in its current designated locations, including `PLAN 3/` and `NEW/`.
- Keep castle work under `NEW/MAIN-HUB-CASTLE/`.
- Never move active runtime code, website files, Live World Map assets, required configuration or dependencies into `Old/` merely because they are older.
- Check script references, build/deployment workflows, links and dependencies before moving anything.
- Update references if a move is necessary and safe.
- Do not create duplicate copies just to make the folder tree look organized.
- If a file's status is uncertain, leave it in place and document the uncertainty.
- Preserve Git history where possible; never delete files just for tidiness.

Expected organization:
- `Old/`: safely archived historical/superseded planning material.
- `PLAN 3/`: active current plan and Live World Map documentation/assets.
- `NEW/MAIN-HUB-CASTLE/`: current castle specifications, layout, implementation notes and evidence.
- Other active project folders: remain where they are unless a verified dependency-safe reason requires a move.

## 6. Required workflow

1. Inspect the complete repository tree and current branch.
2. Inspect the actual Roblox Studio place and locate the existing Spawn Plate.
3. Record its exact world transform and define its centre as local (0,0,0).
4. Verify local X/Z axis directions and local-to-world coordinate conversion.
5. Audit folders and classify each as active, historical, runtime-critical or uncertain.
6. Prepare the measured top-down layout and coordinate table around the Spawn Plate origin.
7. Build/place the castle at the Spawn Plate and align approved hub elements using measured local offsets.
8. Test spawn position/orientation, collision, entrance access and navigation.
9. Run regression checks on existing systems.
10. Make only necessary, reviewed, dependency-safe folder organization changes.
11. Update documentation with actual world transform, local coordinates, folder changes, implementation details and test evidence.
12. Review the complete Git diff before committing to main, following repository permissions and workflow.

## 7. Acceptance checklist

- [ ] Existing central Spawn Plate located in Studio.
- [ ] Spawn Plate not moved, duplicated or replaced.
- [ ] Spawn Plate centre defined as local (0,0,0).
- [ ] Local X/Y/Z axis directions documented.
- [ ] Local-to-world conversion verified against the real Spawn Plate transform.
- [ ] Roblox world origin and existing terrain were not shifted unnecessarily.
- [ ] Castle centred and aligned to the existing Spawn Plate.
- [ ] Previous unsuitable location not used.
- [ ] Entrance faces the player arrival direction.
- [ ] Measured layout and coordinate table match actual Studio placement.
- [ ] No duplicate islands, land, spawn points or unrelated objects.
- [ ] Existing world systems and Live World Map preserved.
- [ ] Every repository folder inspected and classified.
- [ ] Historical folders preserved under Old/ where safe.
- [ ] Active/runtime-critical files not mistakenly archived.
- [ ] Castle work organized under NEW/MAIN-HUB-CASTLE/.
- [ ] Tests and implementation evidence recorded.
- [ ] GitHub changes reviewed before commit.

## 8. Truthful completion report

Report separately: repository inspection; Roblox Studio inspection and actual changes; Spawn Plate's actual world transform; its local (0,0,0) origin and axis convention; castle and hub local coordinates; folders archived and folders retained with reasons; tests and observed results; incomplete/blocked work; and exact commit/file paths if a commit succeeds.

Do not claim the castle is built or placed in Roblox Studio without direct Studio verification.
