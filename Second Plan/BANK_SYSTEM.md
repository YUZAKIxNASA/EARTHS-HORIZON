# Bank System

## Building and interaction
Create a dedicated bank building, distinct from shops, with a complete interior, service counter and bank NPC.

## Functional requirements
- Deposit and withdraw through a clear player interface.
- Validate amount, player identity, available funds and transaction limits on the server.
- Prevent negative balances, client-side balance manipulation and duplicate/replayed transactions.
- Persist balances safely using the existing project data/economy architecture.
- Provide clear success and failure feedback.

## Architecture rule
Inspect and reuse the existing currency, profile and persistence systems. Do not create a disconnected currency or parallel save system. If no compatible economy exists, document the gap and request an approved design before implementing one.

## Acceptance checks
- [ ] Bank building and NPC are accessible.
- [ ] Deposit/withdraw operations work in multiplayer.
- [ ] Persistence survives rejoin and failure cases are handled safely.
- [ ] Server is authoritative for all balance changes.
