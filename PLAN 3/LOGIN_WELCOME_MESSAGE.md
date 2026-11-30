# PLAN 3 — Login Welcome Message

## 1. Goal

When a player successfully joins/logs into EARTH'S HORIZON, show a welcome notification in the in-game message/chat bar, following the supplied Pro End SMP screenshot as a layout/interaction reference while using original EARTH'S HORIZON branding.

## 2. Message content

The notification may include:
- A welcome phrase such as "Welcome back" for returning players or a suitable first-join welcome for new players.
- The player's actual Roblox username or display name.
- The player's actual rank/role, only when the rank system exists.
- The player's actual bank balance, only if the economy system exists and this value is intentionally approved for display.

Example layout (illustrative text only; never hardcode the example values):

```text
EARTH'S HORIZON
Welcome back, <actual player name>!
Rank: <actual rank, if available>
Bank: <actual balance, if available>
Welcome to the world!
```

## 3. Trigger and timing

- Trigger only after the server confirms a successful join and the player's required profile data is loaded.
- Avoid showing the same join notification multiple times because of UI reinitialization or character respawn.
- If optional rank/economy data is still loading or unavailable, omit that line or show a truthful loading/unavailable state without delaying the entire welcome message.
- Distinguish first-time joins from returning players only if reliable persisted data supports that distinction.

## 4. Message bar behaviour

- Display the welcome notification in the existing in-game message/chat bar or the project's established notification channel.
- Keep the message readable and visually consistent with the EARTH'S HORIZON UI.
- Do not replace or interfere with normal chat messages.
- Use the existing UI architecture and message APIs; do not build a duplicate chat system.
- If the notification auto-dismisses, use a reasonable duration and ensure it does not hide important gameplay messages.
- Do not spam the message on every character respawn.

## 5. Data integrity and privacy

- Username/display name must belong to the joining player.
- Rank and bank balance must come from authoritative systems, never screenshot/demo values.
- Follow the project's privacy and economy-display rules.
- Do not reveal secrets, account identifiers, private server data, or another player's balance.

## 6. Acceptance checks

- A successful first join displays the correct welcome message once.
- A returning player receives the appropriate returning-player message once.
- Actual identity data is used.
- Rank and balance appear only when supported and permitted.
- Respawn or UI reload does not duplicate the welcome message.
- Normal chat remains functional.
- Missing optional data does not cause fabricated values or break the notification.
