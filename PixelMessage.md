PixelMessage is a combined messaging and UI plugin for Paper servers.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelmessage.98772/)

## Features

- Combines chat announcements, tablist formatting, animated sidebars, join / quit messages, actionbars, titles, bossbars, toast popups, nametag prefixes and chat formatting into one plugin.
- Shared formatting support and modular configuration - every module can be enabled or disabled in `config.yml`.
- Chat announcements with manual send commands for chat, actionbar, title, and bossbar.
- AdvancedTABList module:
  - Header / footer profiles
  - Formatted player names
  - Sorting
  - Player-list objective values
  - Animated placeholders
- AdvancedScoreboard module:
  - Animated sidebar titles and lines
  - Per-world scoreboard file selection
  - Player toggle command
  - HEX colors, gradients and custom font icons in lines
- JoinMessage module:
  - Personal join messages
  - Global join messages
  - Title
  - Actionbar
  - Toast popup
  - Quit message
  - Optional pixel-rendered player head in the personal chat message
- HeadPrefix module:
  - Prefix and suffix above the player's head (e.g. `[ADMIN] Nick`)
  - Groups with priorities, assigned by LuckPerms group or permission
  - Per-player overrides
  - Nick color (`AUTO` takes the last color of the prefix)
  - Optional tab list sorting by group priority
  - Nametag visibility and player collision options
- ChatPrefix module:
  - Chat format with a prefix before and a suffix after the nick (e.g. `[ADMIN] Nick » message`)
  - Groups with priorities, assigned by LuckPerms group or permission
  - Per-player overrides and per-group chat formats
  - Nick color and message color per group
  - Hover text and click action on the nick
  - Permission to use colors in chat messages
- Server-wide chat lock - turn the whole chat off / on with one command, saved after restart.
- Database support - SQLite (default) or MySQL.
- MiniMessage, legacy `&` colors, and hex color support - all styles can be mixed in one line.
- PlaceholderAPI support in every module.
- ItemsAdder, Nexo, Oraxen and MythicCrucible icons in every module.
- LuckPerms and Essentials integration (prefix, suffix, group, nickname, AFK).
- Internal `%pixelmessage_*%` placeholders for tablist / scoreboard formatting.
- Optional Vault support for money placeholders and chat prefixes.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.x |
| Java | 17 or newer |

## Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelmessage sb` | `pixelmessage.scoreboard.toggle` | Toggles your personal sidebar scoreboard on or off. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelmessage reload` | `pixelmessage.reload` | Reloads the whole PixelMessage plugin and all enabled modules. |
| `/pixelmessage message [player]` | `pixelmessage.send.chat` | Sends one configured chat announcement immediately. |
| `/pixelmessage actionbar [player]` | `pixelmessage.send.actionbar` | Sends one configured actionbar announcement immediately. |
| `/pixelmessage title [player]` | `pixelmessage.send.title` | Sends one configured title immediately. |
| `/pixelmessage bossbar [player]` | `pixelmessage.send.bossbar` | Sends one configured bossbar immediately. |
| `/pixelmessage chat <on\|off>` | `pixelmessage.chat.toggle` | Disables or enables the whole server chat. The state is kept after a restart. |
| `/pixelmessage chat toggle` | `pixelmessage.chat.toggle` | Switches the chat state. |
| `/pixelmessage chat status` | `pixelmessage.chat.toggle` | Shows whether the chat is enabled. |

## Permissions

- `pixelmessage.reload`
- `pixelmessage.send.chat`
- `pixelmessage.send.actionbar`
- `pixelmessage.send.title`
- `pixelmessage.send.bossbar`
- `pixelmessage.scoreboard.toggle`
- `pixelmessage.update.notify`
- `pixelmessage.chat.toggle` - use `/pixelmessage chat on|off|toggle|status`
- `pixelmessage.chat.bypass` - write in chat while the chat is disabled
- `pixelmessage.chatprefix.color` - use `&` colors and `&#hex` in chat messages (ChatPrefix)

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Module toggles, update checker, chat lock and database settings |
| `announcements.yml` | Chat / actionbar / title / bossbar announcements |
| `tablist.yml` | Header / footer, tab names, sorting, objective, animations |
| `scoreboard.yml` | Scoreboard settings and per-world board selection |
| `scoreboards/*.yml` | Sidebar layouts (`default.yml`, `example.yml`) |
| `joinmessage.yml` | Join / quit messages, title, actionbar, toast, player head |
| `headprefix.yml` | Prefix / suffix above the player's head |
| `chatprefix.yml` | Chat format, prefix / suffix around the nick |
| `database/database.db` | SQLite database (created automatically) |

### Module Toggles

```yaml
announcements: true
tablist: true
scoreboard: true
joinmessage: true
prefixhead: true   # headprefix.yml
chatprefix: true
```

## PlaceholderAPI

Any PlaceholderAPI placeholder works in every module, for example `%player_name%`, `%luckperms_prefix%` or `%vault_eco_balance%`.

You can also use the tag form, which is handy inside MiniMessage:

```text
<papi:player_name>
```

Internal placeholders (tablist / scoreboard):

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

### Built-in Placeholders (HeadPrefix / ChatPrefix)

These work without PlaceholderAPI.

| Placeholder | Description |
|---|---|
| `{player}` | Player name |
| `{displayname}` | Display name |
| `{world}` | World name |
| `{luckperms_prefix}` | LuckPerms prefix (Vault chat prefix without LuckPerms) |
| `{luckperms_suffix}` | LuckPerms suffix (Vault chat suffix without LuckPerms) |
| `{luckperms_group}` | LuckPerms primary group |
| `{luckperms_group_display}` | LuckPerms group display name |
| `{essentials_nickname}` | Essentials `/nick` (player name when not set) |
| `{essentials_afk}` | AFK text when the player is AFK, otherwise empty |

## Icons

ItemsAdder, Nexo, Oraxen and MythicCrucible icons work in every module - announcements, tablist, scoreboard, join messages, head prefix and chat prefix.

| Plugin | Usage | Example |
|---|---|---|
| ItemsAdder | `%img_<name>%` or `<img:<name>>` | `%img_coin% &eCoins` |
| Nexo | `%nexo_<glyph>%`, `<glyph:<glyph>>` or `<nexo:<glyph>>` | `<glyph:heart> &cHealth` |
| Oraxen | `%oraxen_<glyph>%`, `<glyph:<glyph>>` or `<oraxen:<glyph>>` | `%oraxen_crown% &6VIP` |
| MythicCrucible | `<fontimage.<name>>` or `<font.<name>>` | `<fontimage.logo>` |
| Space / offset | `<shift:<amount>>` (Nexo / Oraxen) | `<shift:-8>` |

- Icons keep their original texture colors. To let the text color tint an icon, add `:colorable`, e.g. `<glyph:heart:colorable>`.
- `%...%` icons and `<glyph>` / `<img>` tags require PlaceholderAPI. ItemsAdder, Nexo and Oraxen register their placeholders automatically.

## HeadPrefix

Shows a prefix and suffix above the player's head. Configured in `headprefix.yml`.

```text
[ADMIN] Kalvi
```

The matching group with the **highest priority** is used.

```yaml
groups:
  admin:
    priority: 900
    luckperms-group: "admin"   # player is in the LuckPerms group "admin"
    permission: ""             # or a required permission
    prefix: "&c&l[ADMIN] &r"
    suffix: "{essentials_afk}"
    name-color: RED            # AUTO, RED, GOLD, &c, #ff5555 ...

  default:
    priority: 0
    luckperms-group: ""
    permission: ""
    prefix: "{luckperms_prefix}"
    suffix: "{essentials_afk}"
    name-color: AUTO
```

- `luckperms-group` respects inheritance, and OP players do not match automatically.
- Minecraft only allows changing the text before and after the nick - the nick itself is always the real player name.
- The nick color can only be one of the 16 Minecraft colors. HEX is mapped to the nearest one.

## ChatPrefix

Formats the chat with a prefix before and a suffix after the nick. Configured in `chatprefix.yml`.

```text
[ADMIN] Kalvi [AFK] » hello
```

### Chat Format

```yaml
settings:
  format: "{prefix}{name_color}{name}{suffix} &8» {message_color}{message}"
  name: "{player}"              # or {essentials_nickname} / {displayname}
  name-hover:
    - "&7Player: &f{player}"
    - "&7Rank: &f{luckperms_group}"
  name-click: "/msg {player} "
  color-permission: "pixelmessage.chatprefix.color"
  event-priority: HIGH
```

| Placeholder | Description |
|---|---|
| `{prefix}` / `{suffix}` | Prefix / suffix of the player's group |
| `{name}` | Player nick (with hover / click) |
| `{name_color}` | Nick color of the group |
| `{message}` | The chat message |
| `{message_color}` | Message color of the group |

### Groups

Groups decide how a player's chat message looks, based on their rank. The matching group with the **highest priority** is used - for example an admin who also has VIP gets the admin prefix.

```yaml
groups:
  admin:
    priority: 900
    luckperms-group: "admin"
    permission: ""
    prefix: "&c&l[ADMIN] &r"
    suffix: "{essentials_afk}"
    name-color: "&c"
    message-color: "&f"

  vip:
    priority: 100
    luckperms-group: ""
    permission: "pixelmessage.chatprefix.vip"
    prefix: "&6[VIP] "
    suffix: ""
    name-color: "&e"
    message-color: "&7"
```

You can also set prefixes in LuckPerms and use one `default` group with `prefix: "{luckperms_prefix}"`:

```text
/lp group vip meta setprefix "&6[VIP] "
```

## Chat Lock

Turns the whole server chat off or on.

```text
/pixelmessage chat off
/pixelmessage chat on
```

- The state is saved in `config.yml` (`chat-lock.enabled`) and kept after a restart.
- Players with `pixelmessage.chat.bypass` can still write while the chat is disabled.
- All messages can be changed in `config.yml` -> `chat-lock.messages`.

## Database

Player data, such as the `/pixelmessage sb` toggle, is stored in a database.

```yaml
database:
  type: SQLITE        # SQLITE or MYSQL
  table-prefix: "pixelmessage_"

  sqlite:
    file: "database.db"   # plugins/PixelMessage/database/database.db

  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: ""
    use-ssl: false
    pool-size: 10
```

- `SQLITE` works without any setup.
- `MYSQL` can be shared between multiple servers.
- An old `data.yml` is imported automatically on the first start.
- Changing database settings requires a server restart.

## Text Formatting

PixelMessage supports MiniMessage and legacy formatting. Both styles can be used in supported message fields - and can be mixed in the same line.

### MiniMessage

```text
<red>Hello</red>
<bold><green>Server</green></bold>
<gradient:#00c6ff:#0072ff>Gradient Text</gradient>
<rainbow>Rainbow</rainbow>
```

### Legacy

```text
&aGreen text
&cRed text
&#ff00ffHex text
```

### Mixed

```text
&8[<gradient:#ffaa00:#ff5500>EVENT</gradient>&8] &7Starts in &e5 min
%img_star% <bold>&6TOP PLAYER</bold> &f%player_name%
```

### Clickable Links

Chat messages sent by the plugin automatically detect links and make them clickable.

Supported examples:

- `https://yourwebsite.net`
- `http://yourwebsite.net`
- `www.yourwebsite.net`
- `yourwebsite.net`
- `discord.gg/yourinvite`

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
