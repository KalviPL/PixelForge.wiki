PixelMessage is a combined messaging and UI plugin for Paper servers. It bundles chat announcements, tablist formatting, animated sidebars, join / quit messages, action bars, titles, boss bars, toast popups, prefixes above the head and chat formats into one plugin with shared formatting support and modular configuration.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelmessage.98772/)

## Features

- Chat announcements with manual send commands for chat, action bar, title and boss bar.
- AdvancedTABList module: header / footer profiles, formatted player names, sorting, player list objective values and animated placeholders.
- AdvancedScoreboard module: animated sidebar titles and lines, per-world scoreboard files and a player toggle command.
- JoinMessage module: personal and global join messages, title, action bar, toast popup, quit message and an optional pixel-rendered player head.
- PrefixHead module: prefix / suffix above the player's head, groups from LuckPerms groups or permissions with priorities, optional tab list sorting.
- ChatPrefix module: chat format with prefix / suffix around the nick, hover and click actions, per-group formats and a colour permission.
- Server-wide chat lock that survives restarts, with a bypass permission.
- LuckPerms prefix / suffix / group and Essentials nickname / AFK placeholders.
- PlaceholderAPI and ItemsAdder / Nexo / Oraxen / MythicCrucible icons in every module (`%img_x%`, `%nexo_x%`, `%oraxen_x%`, `<glyph:x>`, `<img:x>`, `<fontimage.x>`, `<shift:n>`).
- Legacy `&`, hex and MiniMessage formatting can be mixed in the same line.
- Every module can be enabled or disabled in `config.yml`.
- Interactive help with `/pixelmessage help` - hover over a command for its usage or click to fill it in. Only commands you have permission to use are listed.
- Automatic reloads - edited files are reloaded on save, only the module that uses the file is reloaded.
- Auto Config Updater - new options are added to existing files with their comments, your values and comments are kept.
- SQLite and MySQL support.
- Internal `%pixelmessage_*%` placeholders for the tablist / scoreboard.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper |
| Minecraft versions | 1.19.4 - 1.21.x, 26.1 - 26.4 |
| Java | 17 or newer (Minecraft 26.x servers require Java 25) |

## Main Command

- Root command: `/pixelmessage`

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelmessage help [page]` | - | Opens the interactive help. Hover over a command for details, click to fill it in. |
| `/pixelmessage sb` | `pixelmessage.scoreboard.toggle` | Toggles your personal sidebar scoreboard (saved in the database). |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelmessage reload` | `pixelmessage.reload` | Reloads the whole plugin and every enabled module. |
| `/pixelmessage version` | `pixelmessage.version` | Shows the plugin version, update status, server software, Minecraft and Java versions. |
| `/pixelmessage chat <on\|off\|toggle\|status>` | `pixelmessage.chat.toggle` | Disables / enables the whole server chat (saved in `config.yml`, survives restarts). |
| `/pixelmessage message [player]` | `pixelmessage.send.chat` | Sends one configured chat announcement immediately. |
| `/pixelmessage actionbar [player]` | `pixelmessage.send.actionbar` | Sends one configured action bar announcement immediately. |
| `/pixelmessage title [player]` | `pixelmessage.send.title` | Sends one configured title immediately. |
| `/pixelmessage bossbar [player]` | `pixelmessage.send.bossbar` | Sends one configured boss bar immediately. |

## Permissions

### General

- `pixelmessage.scoreboard.toggle`
- `pixelmessage.chat.bypass` — write in chat while it is disabled.
- `pixelmessage.chatprefix.color` — `&` colours in chat messages (ChatPrefix module).
- `pixelmessage.update.notify` — update notifications in the chat.

### Admin

- `pixelmessage.reload`
- `pixelmessage.version`
- `pixelmessage.chat.toggle`
- `pixelmessage.send.chat`
- `pixelmessage.send.actionbar`
- `pixelmessage.send.title`
- `pixelmessage.send.bossbar`

## PlaceholderAPI

PixelMessage does not register its own PlaceholderAPI expansion. It renders placeholders of installed expansions inside every supported text field and has built-in `%pixelmessage_*%` placeholders for the tablist / scoreboard systems.

### Internal Placeholders

- `%pixelmessage_player%`
- `%pixelmessage_prefix%`
- `%pixelmessage_suffix%`
- `%pixelmessage_online%`
- `%pixelmessage_max%`
- `%pixelmessage_world%`
- `%pixelmessage_ping%`
- `%pixelmessage_level%`
- `%pixelmessage_time%`
- `%pixelmessage_health%`
- `%pixelmessage_health_half%`
- `%pixelmessage_money%`
- `%pixelmessage_ram_used%`
- `%pixelmessage_ram_max%`
- `%pixelmessage_anim:<name>%`

## Modules

Every module can be turned on or off in `config.yml`.

| Module | File |
|---|---|
| ChatAnnouncements | `announcements.yml` |
| AdvancedTABList | `tablist.yml` |
| AdvancedScoreboard | `scoreboard.yml`, `scoreboards/*.yml` |
| JoinMessage | `joinmessage.yml` |
| PrefixHead | `headprefix.yml` |
| ChatPrefix | `chatprefix.yml` |

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Module toggles, update checker, automatic reloads, Auto Config Updater, chat lock and database (`SQLITE` / `MYSQL`, SQLite file in `database/database.db`) |
| `announcements.yml` | Chat / action bar / title / boss bar announcements |
| `tablist.yml` | Header / footer, tab name formatting, sorting, objective and placeholder animations |
| `scoreboard.yml` | Scoreboard runtime settings, placeholder refresh rate and board selection rules |
| `scoreboards/*.yml` | Editable sidebar layouts such as `default.yml` and `example.yml` |
| `joinmessage.yml` | Join / quit messages, title, action bar, toast and the personal head rendering |
| `headprefix.yml` | Prefix / suffix above the player's head, groups and per-player overrides |
| `chatprefix.yml` | Chat format, prefix / suffix around the nick, hover / click, groups and per-player overrides |

## Optional Integrations

PixelMessage uses soft dependencies. These plugins are supported but not required.

- PlaceholderAPI
- Vault
- LuckPerms
- Essentials / EssentialsX
- ItemsAdder
- Oraxen
- Nexo
- MythicCrucible
- Crucible

## Notes

- All major text outputs support MiniMessage, legacy `&` formatting and hex colours.
- `/pixelmessage sb` stores the scoreboard state in the database, so the toggle persists after reconnect.
- An existing `data.yml` is imported into the database automatically on the first start.
- PrefixHead uses scoreboard teams - only text before / after the nick can be changed, the nick itself stays the real player name.
- The JoinMessage player head applies only to the personal join message block.
- Files with a YAML error are never loaded by automatic reloads and never changed by the Auto Config Updater.
- Before the Auto Config Updater changes a file, a copy is saved in `plugins/PixelMessage/backups/`.
