# AdvancedMOTD

AdvancedMOTD is a cross-platform MOTD and server-icon plugin for Paper, Bungee/Waterfall, and Velocity.

[Download AdvancedMOTD](https://builtbybit.com/resources/advancedmotd.96770/)

## Features

- Shared core for Paper, Bungee / Waterfall, and Velocity.
- Multiple MOTD entries with random or fixed selection.
- Seasonal MOTD overrides with inclusive date ranges.
- Seasonal date ranges can cross the year boundary.
- Built-in ping placeholders:
  - `%online%`
  - `%max%`
  - `%server_name%`
  - `%time%`
  - `%date%`
  - `%tps%`
- MiniMessage tags, legacy `&` color / format codes, and hex colors (`&#RRGGBB` and `#RRGGBB`).
- Optional random server-icon rotation from `plugins/AdvancedMOTD/icons/`.
- Configurable timezone and Java date/time formats.
- Live configuration reload through `/motd reload`.
- Paper TPS support for `%tps%`.

## Compatibility

- Minecraft: `1.19.4 - 26.x`
- API: `Paper / Bungee / Waterfall / Velocity`

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/motd reload` | `advancedmotd.reload` | Reloads `config.yml` and refreshes MOTD, placeholders, and icon settings. |
| `/advancedmotd reload` | `advancedmotd.reload` | Bungee / Waterfall alias for `/motd reload`. |

## Permissions

- `advancedmotd.reload`

## Placeholders

| Placeholder | Description |
|---|---|
| `%online%` | Current online player count. |
| `%max%` | Maximum player slots. |
| `%server_name%` | Server name configured in the plugin. |
| `%time%` | Current time using the configured time format and timezone. |
| `%date%` | Current date using the configured date format and timezone. |
| `%tps%` | Current TPS on Paper/Purpur; on Velocity/Bungee this displays `N/A`. |

## Text Formatting

AdvancedMOTD supports these formatting styles inside MOTD and message text.

### MiniMessage

Examples include:

```text
<gradient:#a:#b>Gradient text</gradient>
<bold>Bold text</bold>
<italic>Italic text</italic>
<underlined>Underlined text</underlined>
<strikethrough>Strikethrough text</strikethrough>
<color:#RRGGBB>Hex-colored text</color>
```

### Legacy Formatting

Examples:

- `&a` — color
- `&l` — bold
- `&n` — underline
- `&o` — italic
- `&m` — strikethrough
- `&k` — obfuscated
- `&r` — reset

### Hex Shortcuts

- `&#RRGGBB`
- `#RRGGBB`

---

**Configuration examples are intentionally omitted**, as requested.
