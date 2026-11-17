AdvancedMOTD is a cross-platform MOTD and server-icon plugin for Paper, Bungee/Waterfall, and Velocity.

It lets you rotate multiple MOTD layouts, switch to seasonal MOTDs by date range, use MiniMessage / legacy / hex formatting, render built-in ping placeholders, and optionally randomize the server icon.

**Download:** [BuiltByBit](https://builtbybit.com/resources/advancedmotd.96770/)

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

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia, Bungee, Waterfall, Velocity |
| Minecraft versions | 1.19.4 - 26.x |
| Java | 17 or newer |

## Main Command

- Root command: `/motd`
- Alias: `/advancedmotd` (Bungee / Waterfall)

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/motd reload` | `advancedmotd.reload` | Reloads `config.yml` and refreshes MOTD, placeholders, and icon settings. |
| `/advancedmotd reload` | `advancedmotd.reload` | Bungee / Waterfall alias for `/motd reload`. |

## Permissions

- `advancedmotd.reload` — allows reloading the plugin.

## Placeholders

AdvancedMOTD does not register a PlaceholderAPI expansion. It replaces these built-in tokens inside MOTD lines.

| Placeholder | Description |
|---|---|
| `%online%` | Current online player count. |
| `%max%` | Maximum player slots. |
| `%server_name%` | Server name from `server.name` in `config.yml`. |
| `%time%` | Current time using the configured time format and timezone. |
| `%date%` | Current date using the configured date format and timezone. |
| `%tps%` | Current TPS on Paper / Purpur; on Velocity / Bungee this displays `N/A`. |

```yaml
server:
  name: "YourServer"

placeholders:
  timezone: "Europe/Warsaw"   # IANA timezone; empty or invalid = system default
  time-format: "HH:mm"        # Java time pattern
  date-format: "dd.MM"        # Java date pattern
  tps-decimals: 1             # Paper only
```

## MOTD List

Each entry is one MOTD (two lines). With `random: true` a random entry is picked on every ping, with `random: false` the first entry is always used.

```yaml
motd:
  enabled: true
  random: true
  list:
    - - "<gradient:#f5ed02:#ad090b><bold>%server_name%</bold></gradient> <gray>-</gray> <white>Towny</white>"
      - "<gray>Online:</gray> <green>%online%</green><dark_gray>/</dark_gray><green>%max%</green>"
    - - "&b&lAdvancedMOTD &7- &#00E5FFHex supported"
      - "&7Welcome! &fHave fun :) &8| &7TPS: &f%tps%"
```

The Minecraft client usually displays only 2 lines in the server list.

## Seasonal MOTD

Seasonal entries replace the normal list on selected dates.

```yaml
motd:
  seasonal:
    enabled: true
    entries:
      - name: "Christmas"
        from: "24.12"
        to: "26.12"
        lines:
          - "<gradient:#ff0000:#00ff00><bold>Merry Christmas!</bold></gradient>"
          - "<gold>Enjoy the holidays!</gold>"

      - name: "NewYear"
        from: "31.12"
        to: "01.01"     # ranges can cross the year
        lines:
          - "<gradient:#00e5ff:#ff00ff><bold>Happy New Year!</bold></gradient>"
          - "<yellow>New season, new adventures!</yellow>"
```

- Date format is `dd.MM` (no year). Ranges are inclusive.
- If any seasonal entry matches today, only seasonal entries are used (random if `motd.random: true`).
- If none match, the plugin falls back to `motd.list`.

## Server Icons

```yaml
icons:
  enabled: false
  random: true
  files:
    - "icon1.png"
    - "icon2.png"
```

- Icons are loaded from `plugins/AdvancedMOTD/icons/` - the folder is created automatically.
- 64x64 PNG files are recommended.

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

The `§` character is accepted as well.

### Hex Shortcuts

- `&#RRGGBB`
- `#RRGGBB` (outside of `<...>` tags)

## Messages

Command messages can be changed in `config.yml`:

```yaml
messages:
  prefix: "<gray>[</gray><aqua>AdvancedMOTD</aqua><gray>] </gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You don't have permission to do that.</red>"
  usage: "<yellow>Usage:</yellow> <white>/motd reload</white>"
```

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | MOTD entries, seasonal entries, placeholders, icon rotation, and command messages |
| `icons/*.png` | Optional server list icons |
