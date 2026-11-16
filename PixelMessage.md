# PixelMessage

PixelMessage is a combined messaging and UI plugin for Paper servers.

[Download PixelMessage](https://builtbybit.com/resources/pixelmessage.98772/)

## Features

- Combines chat announcements, tablist formatting, animated sidebars, join / quit messages, actionbars, titles, bossbars, and toast popups into one plugin.
- Shared formatting support and modular configuration.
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
- JoinMessage module:
  - Personal join messages
  - Global join messages
  - Title
  - Actionbar
  - Toast popup
  - Quit message
  - Optional pixel-rendered player head in the personal chat message
- MiniMessage, legacy `&` colors, and hex color support.
- PlaceholderAPI support.
- Internal `%pixel_*%` placeholders for tablist / scoreboard formatting.
- Optional Vault support for money placeholders.
- Soft integrations for custom text / font ecosystems already present on the server.

## Compatibility

- Minecraft: `1.19.4 - 26.x`
- API: `Paper / Spigot`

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

## Permissions

- `pixelmessage.reload`
- `pixelmessage.send.chat`
- `pixelmessage.send.actionbar`
- `pixelmessage.send.title`
- `pixelmessage.send.bossbar`
- `pixelmessage.scoreboard.toggle`
- `pixelmessage.update.notify`

## PlaceholderAPI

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

## Text Formatting

PixelMessage supports MiniMessage and legacy formatting. Both styles can be used in supported message fields.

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

### Clickable Links

Chat messages sent by the plugin automatically detect links and make them clickable.

Supported examples:

- `https://yourwebsite.net`
- `http://yourwebsite.net`
- `www.yourwebsite.net`
- `yourwebsite.net`
- `discord.gg/yourinvite`