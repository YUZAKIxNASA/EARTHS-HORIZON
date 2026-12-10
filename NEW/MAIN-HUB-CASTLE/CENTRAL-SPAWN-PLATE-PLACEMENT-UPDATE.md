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

## 2. Place all hub elements relative to the centre

Use the existing Spawn Plate and a measured top-down layout as the reference for the castle, paths, entrance approach, courtyard and all approved hub elements. Keep the approved shops, bank, NPCs, roads and zones in their documented locations relative to the castle. Do not create duplicate land/islands, duplicate spawn points or unrelated scattered objects. Do not relocate existing working structures without approval.

Before construction, create/update a measured top-down layout showing the Spawn Plate, castle footprint, entrance direction and approved hub elements. The layout must match actual Studio coordinates.

## 3. Preserve existing work

This is an update to the existing project, not a rebuild. Inspect the repository and Studio place first. Preserve the existing world, PLAN ONE, Live World Map, player information panel, bank, shops, NPC systems, spawn logic, scripts, assets and all working features. Reuse existing architecture. Do not replace the map with a blank baseplate or delete working content. A documentation update is not proof that a model was placed in Studio.

## 4. Safely organize old repository folders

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

## 5. Required workflow

1. Inspect the complete repository tree and current branch.
2. Inspect the actual Roblox Studio place and locate the existing Spawn Plate.
3. Record its exact transform; confirm it is the centre reference.
4. Audit folders and classify each as active, historical, runtime-critical or uncertain.
5. Prepare the measured top-down layout around the Spawn Plate.
6. Build/place the castle at the Spawn Plate and align approved hub elements to the layout.
7. Test spawn position/orientation, collision, entrance access and navigation.
8. Run regression checks on existing systems.
9. Make only necessary, reviewed, dependency-safe folder organization changes.
10. Update documentation with actual coordinates, folder changes, implementation details and test evidence.
11. Review the complete Git diff before committing to main, following repository permissions and workflow.

## 6. Acceptance checklist

- [ ] Existing central Spawn Plate located in Studio.
- [ ] Spawn Plate not moved, duplicated or replaced.
- [ ] Castle centred and aligned to the existing Spawn Plate.
- [ ] Previous unsuitable location not used.
- [ ] Entrance faces the player arrival direction.
- [ ] Measured layout matches actual Studio placement.
- [ ] No duplicate islands, land, spawn points or unrelated objects.
- [ ] Existing world systems and Live World Map preserved.
- [ ] Every repository folder inspected and classified.
- [ ] Historical folders preserved under Old/ where safe.
- [ ] Active/runtime-critical files not mistakenly archived.
- [ ] Castle work organized under NEW/MAIN-HUB-CASTLE/.
- [ ] Tests and implementation evidence recorded.
- [ ] GitHub changes reviewed before commit.

## 7. Truthful completion report

Report separately: repository inspection; Roblox Studio inspection and actual changes; Spawn Plate and castle transforms; folders archived and folders retained with reasons; tests and observed results; incomplete/blocked work; and exact commit/file paths if a commit succeeds.

Do not claim the castle is built or placed in Roblox Studio without direct Studio verification.
