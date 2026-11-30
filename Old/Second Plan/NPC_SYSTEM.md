# NPC System

## NPC roles
Define the actual roster during the project audit. Expected service roles include information/help, individual shop vendors and bank service. Do not create decorative NPCs that imply unavailable interactions.

## Requirements
- Every NPC has a mapped location, role, display name and interaction range.
- Interactions are clear, accessible and validated by the server when they change player state or currency.
- NPC dialogue and prompts explain their service without obstructing movement.
- NPCs must connect to the actual shop, bank or help functionality.

## Acceptance checks
- [ ] All NPCs match the approved map and roster.
- [ ] Each interaction works and handles invalid requests safely.
- [ ] No duplicate, unreachable or nonfunctional service NPCs.
