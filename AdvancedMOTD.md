AdvancedMOTD is a cross-platform MOTD and server-icon plugin for Paper, Bungee / Waterfall and Velocity. It rotates multiple MOTD layouts, switches to seasonal MOTDs by date range, supports MiniMessage / legacy / hex formatting, renders built-in ping placeholders and can randomize the server icon from a configurable icons folder.

**Download:** [BuiltByBit](https://builtbybit.com/resources/advancedmotd.96770/)

## Features

- One shared core for Paper, Bungee / Waterfall and Velocity.
- Multiple MOTD entries with random or fixed selection.
- Seasonal MOTD overrides with inclusive date ranges (ranges can cross the year boundary).
- Built-in placeholders: `%online%`, `%max%`, `%server_name%`, `%time%`, `%date%`, `%tps%`.
- Text formatting: MiniMessage tags, legacy `&` colour and format codes, hex colours (`&#RRGGBB`, `#RRGGBB`).
- Optional random server-icon rotation from `plugins/AdvancedMOTD/icons/`.
- Configurable timezone and Java date / time formats.
- Live config reload with `/motd reload`.
- Automatic reloads: `config.yml` is reloaded as soon as it is saved, server icons refresh when the `icons` folder changes.
- Auto config updater: options added in new versions are written into an existing `config.yml` (values and comments are kept).
- Interactive help panel (`/motd help`) with clickable commands and hover descriptions.
- Paper TPS support for `%tps%`.
- Update checker with a chat notification.
- Server icons are loaded once and cached, so pings do not read files from disk.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Bungee / Waterfall, Velocity |
| Minecraft versions (Paper) | 1.19.4 - 26.4 |
| Velocity API | 3.3.0 |
| Java | 17 or newer (Minecraft 26.x servers require Java 25) |

## Main Command

- Root command: `/motd` (opens the help panel)
- Alias: `/advancedmotd` (Bungee / Waterfall)

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/motd help` | - | Interactive help panel; lists only the commands you have permission for. |
| `/motd reload` | `advancedmotd.reload` | Reloads `config.yml` and refreshes the MOTD, placeholders and icon settings. |
| `/motd version` | `advancedmotd.version` | Shows the plugin version, update status, server software, Minecraft and Java versions. |
| `/advancedmotd reload` | `advancedmotd.reload` | Bungee / Waterfall alias for `/motd reload`. |

## Permissions

- `advancedmotd.reload`
- `advancedmotd.version`
- `advancedmotd.update.notify` — chat notification when a new version is available.

## Placeholders

AdvancedMOTD does not register a PlaceholderAPI expansion. It replaces these built-in tokens inside the configured MOTD lines:

- `%online%`
- `%max%`
- `%server_name%`
- `%time%`
- `%date%`
- `%tps%`

## Text Formatting

| Format | Examples |
|---|---|
| MiniMessage | `<gradient:#a:#b>`, `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`, `<color:#RRGGBB>` |
| Legacy | `&a`, `&l`, `&n`, `&o`, `&m`, `&k`, `&r` |
| Hex | `&#RRGGBB`, `#RRGGBB` |

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | MOTD entries, seasonal entries, placeholders, icon rotation and command messages |
| `icons/*.png` | Optional server list icons loaded from `plugins/AdvancedMOTD/icons/` |
| `config.yml.bak` | Copy of the previous `config.yml`, created when the auto config updater adds new options |

## Notes

- With `motd.random: true` one entry is picked randomly on each ping.
- If a seasonal entry matches the current date, only seasonal entries are used; otherwise the plugin falls back to `motd.list`.
- `%tps%` is available on Paper; on Bungee / Waterfall and Velocity it resolves to `N/A`.
- The `icons` folder is created automatically; 64x64 PNG icons are recommended.
- If `config.yml` contains an error (on `/motd reload` or an automatic reload), the previous configuration stays active and the error is shown in the console.
- Automatic reloads and the config updater can be turned off with `auto-reload.enabled` and `config-updater.enabled`.
