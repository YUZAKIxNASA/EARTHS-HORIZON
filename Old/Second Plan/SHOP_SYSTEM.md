# Separate Shop System

## Core rule
Every approved shop category must have its own distinct building. Do not combine all shops into one generic shop and do not omit a category discovered in the existing project requirements.

## Per-shop requirements
- Separate exterior/building identity and readable sign.
- Complete, navigable interior and assigned vendor NPC.
- Its own catalogue and clear item details/prices.
- Real purchase flow with server-side validation.
- Integration with existing inventory, currency and persistence architecture.
- Clear success/failure feedback; no fake buttons or placeholder purchases.

## Before implementation
Audit the repository and existing game design to identify exact shop categories, item lists, prices and dependencies. Record them here only when verified or approved. Do not invent categories, stock or prices.

## Acceptance checks
- [ ] One separate building per approved category.
- [ ] Every shop has a working vendor interaction and catalogue.
- [ ] Purchases validate ownership, price, stock and balance on the server.
- [ ] Inventory/economy updates are consistent and resistant to duplicate requests.
