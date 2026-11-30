# PvP Boundary and Safe-Zone Rules

## Zones
- Inside the designated circular safe zone: player-versus-player damage is disabled and players cannot attack one another.
- Outside the safe zone: PvP follows the existing combat rules.
- The red circular perimeter must be visible and match the approved top-down map.

## 20-second combat tag
- On valid PvP combat, tag both attacker and victim.
- Set/refresh each participant's timer to 20 seconds after every further valid PvP hit.
- A tagged player cannot enter the safe zone until 20 seconds have elapsed since their latest valid PvP combat.
- Deny entry server-side and show a clear warning/countdown.
- Remove the tag only after the full timer expires without further combat.

## Security requirements
- Server validates all damage, zone membership, entry denial and timer state.
- Do not trust client-provided positions, damage or timer values.
- Cover teleport/movement exploits, respawn, disconnect/rejoin and boundary-edge cases.
- Distinguish PvP damage from NPC/environment damage according to existing combat rules.

## Test matrix
- [ ] Attack is blocked inside safe zone.
- [ ] PvP works outside safe zone.
- [ ] Attacker and victim both receive a 20-second tag.
- [ ] Additional hits refresh the timer.
- [ ] Tagged player cannot enter safe zone.
- [ ] Entry is allowed after expiry.
- [ ] Teleport, respawn, reconnect and boundary edge cases cannot bypass enforcement.
