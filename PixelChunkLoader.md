PixelChunkLoader is a chunk loader plugin for Spigot / Paper / Purpur / Folia. Players place a chunk loader (a beacon), keep it running with experience levels or Vault money and upgrade it level by level to load a bigger area. Loaded chunks keep working **even when no player is online** - farms, redstone, furnaces and hoppers keep running.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelchunkloader.144341/)

## Features

- Chunk loader levels: level 1 loads 1x1 chunk, level 2 3x3, level 3 5x5 - add as many own levels as you like.
- Chunks stay loaded without any player on the server (plugin chunk tickets, no fake players).
- Fuel: refuel with experience levels or Vault money in the menu (left / right / shift click), a maximum time per level.
- Upgrades in the menu, only one level at a time (1 -> 2 -> 3, never 1 -> 3). Can be turned off completely.
- Only one chunk loader per chunk (optional).
- Hologram above every loader (text display): level, area and remaining time, live.
- Friends: the owner adds players in the menu; friends can open the menu, refuel and upgrade the loader.
- Chunk visualization: particle borders of the loaded chunks (`/pcl visualization`).
- Loaders are beacons that never work like a beacon - no beacon menu, no effects, no pyramid under a loader.
- The loader item keeps its level and the remaining time when it is picked up.
- Limits of placed loaders per permission, protection against explosions, pistons, fire and mobs.
- Interactive help pages: hover a command for its usage, click it to fill it in; only commands you may use are listed.
- Automatic reloads of config.yml, gui.yml and the language files when you save them.
- Auto config updater: options of a plugin update are added to your files with their comments, your values stay.
- Editable menus (titles, rows, slots, items, sounds), custom heads with `texture-url`.
- Text formatting everywhere: legacy colours, hex, gradients, rainbow, MiniMessage tags, emojis.
- ItemsAdder, Nexo, Oraxen and MythicCrucible items, blocks and font images / glyphs (`%img_x%`, `:x:`, `<glyph:x>`).
- Language files: English, Polish, Czech, German, Spanish, French, Italian.
- SQLite and MySQL / MariaDB support.
- PlaceholderAPI support.
- `/pcl version` with update checker.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Spigot, Bukkit (CraftBukkit), Paper, Purpur, Folia |
| Minecraft versions | 1.19.4 - 1.21.x, 26.1 - 26.3 |
| Java | 17 or newer |
| Required plugins | Vault + an economy plugin (EssentialsX, CMI ...) |
| Optional plugins | PlaceholderAPI, ItemsAdder, Nexo, Oraxen, MythicMobs, MythicCrucible |

## Installation

1. Put `PixelChunkLoader-<version>.jar` and **Vault** (plus an economy plugin) into `plugins/`.
2. Start the server - `plugins/PixelChunkLoader/` with `config.yml`, `gui.yml`, `lang/` and `database/` is created.
3. Choose the language in `config.yml` (`language: en`) - the change is applied as soon as you save the file.
4. **Minecraft 1.21.2+:** set `pause-when-empty-seconds=-1` in `server.properties`, otherwise the server stops ticking when nobody is online (the plugin warns about it in the console).
5. Give players a loader: `/pcl admin give <player> 1`.

## How It Works

1. A player gets a chunk loader item (`/pcl admin give`) and places it - a beacon with a hologram appears.
2. Right click opens the menu: refuel with experience or money, upgrade, friends, pick up.
3. While the loader has fuel, all chunks of its area (`size` x `size` around the chunk of the block) are force loaded.
4. When the time runs out the chunks are released (the owner gets a message) - refuel to start it again.
5. Breaking the loader (owner only) gives the item back with its level and remaining time.

## Main Command

- Root command: `/pixelchunkloader`
- Aliases: `/pcl`, `/chunkloader`
- Times in commands: a number = minutes (`90`) or units (`1d12h30m10s`).

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/pcl help [page]` | `pixelchunkloader.help` | Interactive help: hover = usage, click = fills in the command. |
| `/pcl list` | `pixelchunkloader.list` | Your chunk loaders (ID, level, location, time). |
| `/pcl levels` | `pixelchunkloader.levels` | All levels, their areas, maximum times and upgrade costs. |
| `/pcl visualization` | `pixelchunkloader.visualization` | Shows the loaded chunks with particles (on / off). Aliases: `visualize`, `vis`. |
| `/pcl version` | `pixelchunkloader.version` | Plugin version, update status, server software, Minecraft and Java versions. |
| `/pcl reload` | `pixelchunkloader.reload` | Reloads config.yml, gui.yml and the language file (also runs the config updater). |
| place a loader | `pixelchunkloader.place` | Places a chunk loader. |
| right click a loader | `pixelchunkloader.use` | Opens the menu of your loader / a loader you are a friend of. |

## Admin Commands

Commands marked with * work on the chunk loader you are **looking at** (max. 6 blocks).

| Command | Permission | Description |
|---|---|---|
| `/pcl admin help [page]` | `pixelchunkloader.admin.help` | Interactive admin help. |
| `/pcl admin give <player> <level> [amount] [time]` | `pixelchunkloader.admin.give` | Gives chunk loaders, optionally with stored time. |
| `/pcl admin time set <time>` * | `pixelchunkloader.admin.time` | Sets the remaining time (limited to the maximum of the level). |
| `/pcl admin time give <time>` * | `pixelchunkloader.admin.time` | Adds time. |
| `/pcl admin time remove <time>` * | `pixelchunkloader.admin.time` | Takes time away. |
| `/pcl admin upgrade <level>` * | `pixelchunkloader.admin.upgrade` | Sets any level (also down, also when upgrades are turned off). |
| `/pcl admin friend add <player>` * | `pixelchunkloader.admin.friend` | Adds a friend (no friend limit, offline players that played before work too). |
| `/pcl admin friend remove <player>` * | `pixelchunkloader.admin.friend` | Removes a friend. |
| `/pcl admin friend list` * | `pixelchunkloader.admin.friend` | Owner and friends of the loader. |
| `/pcl admin remove [id]` * | `pixelchunkloader.admin.remove` | Removes the loader (looked at or by ID from `/pcl list`). |
| `/pcl admin info [id]` * | `pixelchunkloader.admin.info` | Owner, location, level, status, time, loaded chunks and friends. |
| `/pcl admin list <player>` | `pixelchunkloader.admin.list` | Chunk loaders of a player (also `/pcl list <player>`). |

## Permissions

### Groups

| Permission | Default | Contains |
|---|---|---|
| `pixelchunkloader.*` | op | everything |
| `pixelchunkloader.user` | everyone | `help`, `levels`, `visualization`, `use`, `place`, `list` |
| `pixelchunkloader.admin` | op | `pixelchunkloader.user` + every admin permission below |

### Players

- `pixelchunkloader.help` - `/pcl help`
- `pixelchunkloader.list` - `/pcl list`
- `pixelchunkloader.levels` - `/pcl levels`
- `pixelchunkloader.visualization` - `/pcl visualization` (own loaders and loaders you are a friend of)
- `pixelchunkloader.use` - open the menu of a loader
- `pixelchunkloader.place` - place chunk loaders

### Admin

- `pixelchunkloader.admin.help`
- `pixelchunkloader.admin.give`
- `pixelchunkloader.admin.time`
- `pixelchunkloader.admin.upgrade`
- `pixelchunkloader.admin.friend`
- `pixelchunkloader.admin.remove`
- `pixelchunkloader.admin.info`
- `pixelchunkloader.admin.list` - also `/pcl list <player>`
- `pixelchunkloader.reload`
- `pixelchunkloader.version`
- `pixelchunkloader.visualization.others` - `/pcl visualization` shows the loaders of every player
- `pixelchunkloader.bypass.owner` - open, refuel, upgrade, break and edit friends of every loader
- `pixelchunkloader.update.notify` - update notification on join

### Dynamic Permissions

- `pixelchunkloader.limit.<number>` - limit of placed loaders, the highest one counts. Example: `pixelchunkloader.limit.10`.
- `pixelchunkloader.limit.unlimited` - no limit.
- Without these permissions `loader.default-limit` from `config.yml` is used.

## Levels

Levels are set in `config.yml -> levels`. The numbers must be consecutive; upgrades always go to the next number.

```yaml
levels:
  1:
    name: "{lang:levels.1}"        # %level_name% - e.g. "Level I"
    # short-name: "&aI"            # %level_short% - without the word "Level" (default: lang level-short / roman numeral)
    size: 1                        # 1 = 1x1, 3 = 3x3, 5 = 5x5 ... (odd)
    block: "vanilla:BEACON"
    fallback-block: BEACON
    fuel:
      minutes-per-unit: 60         # one fuel unit = 60 minutes
      exp-levels: 5                # cost of one unit in experience levels (0 = off)
      money: 500                   # cost of one unit in money (0 = off)
      max-minutes: 4320            # highest storable time (3 days)
  2:
    name: "{lang:levels.2}"
    size: 3
    block: "vanilla:BEACON"
    fallback-block: BEACON
    fuel: { minutes-per-unit: 60, exp-levels: 10, money: 1500, max-minutes: 7200 }
    upgrade-cost:                  # cost of the upgrade TO this level
      money: 25000
      exp-levels: 0
    # gui-title: "%img_loader_level_2%"   # own menu title for this level
    # hologram: [ ... ]                   # own hologram lines
    # item: { ... }                       # own item look
```

### Block Look

| Format | Example |
|---|---|
| Vanilla block | `vanilla:BEACON` |
| ItemsAdder | `itemsadder:namespace:id` |
| Nexo | `nexo:id` |
| Oraxen | `oraxen:id` |
| MythicCrucible | `crucible:id` |
| Any block state | `blockdata:minecraft:note_block[instrument=banjo,note=3,powered=false]` |

`fallback-block` is used when the plugin of a custom block does not work.

## Fuel

- Every click in the menu buys fuel units: left click = `fuel-clicks.left` (1), right click = `fuel-clicks.right` (10), shift + click = as much as fits / as much as you can pay.
- The time is limited to `max-minutes` of the level.
- `loader.consume-fuel-when-owner-offline: false` pauses loaders of offline owners (they do not load chunks then).
- `loader.keep-fuel-on-pickup` keeps the remaining time in the item.

## Upgrades

- Only to the next level, paid with money and / or experience (`upgrade-cost` of the next level).
- `upgrades.enabled: false` removes the upgrade button from the menu; admins can still use `/pcl admin upgrade`.

## Friends

- The owner opens **Friends** in the menu: a list of friend heads (click = remove) and **Add friend** with the online players.
- Friends can open the menu, refuel and upgrade. Picking up / breaking and editing friends is for the owner only (`friends.can-pickup: true` allows friends to pick up).
- `friends.max` - highest number of friends per loader (not for admins). `friends.enabled: false` removes the button.
- Admins: `/pcl admin friend add|remove|list`.

## Beacon Protection

Chunk loaders are vanilla beacons but never work like one (`config.yml -> beacon`):

- The beacon menu never opens (right click opens the chunk loader menu), so no effect can be chosen.
- Effects are cleared regularly; on Paper the effect range is set to 0 and beacon effects are cancelled.
- `prevent-pyramid` - iron / gold / diamond / emerald / netherite blocks cannot be placed (or pushed by pistons) in the 4 layers under a loader - no pyramid, no beam.
- `deny-placing-on-pyramid` - a loader cannot be placed on top of an existing pyramid.

## Hologram

A text display above every loader, updated every second (`config.yml -> hologram`): height, billboard, shadow, background (DEFAULT / TRANSPARENT / ARGB colour), view range. Lines are in the language file (`hologram.lines`) or per level (`levels.<n>.hologram`).

Placeholders: `%level%` `%level_name%` `%level_short%` `%size%` `%time%` `%max_time%` `%status%` `%owner%` `%friends%`

## Chunk Visualization

`/pcl visualization` turns particle borders on / off (`config.yml -> visualization`):

- green border = loader with fuel, red border = loader without fuel,
- white lines between the chunks of bigger areas, orange outline of the chunk with the loader block,
- pillars in the corners; the lines follow the height of the player,
- turns off by itself after `duration-seconds`; `range`, `interval-ticks`, `particle` (DUST recommended), `size`, `step` and the colours are configurable.

## Menus

`gui.yml` has three menus: `main`, `friends` and `add-friend`. Everything is editable: title, rows, filler, slots (`slot: 4` or `slots: [ 10, "19-25" ]`), items, sounds.

| Action | Button |
|---|---|
| `NONE` | Just an icon |
| `FUEL_EXP` / `FUEL_MONEY` | Refuel with experience / money |
| `UPGRADE` | Upgrade (`max-level:` look at the highest level, hidden when upgrades are off) |
| `FRIENDS` / `ADD_FRIEND` | Friends menu / list of online players (owner only) |
| `PICKUP` | Pick the loader up |
| `BACK` / `PREVIOUS_PAGE` / `NEXT_PAGE` / `CLOSE` | Navigation |

Items: `material` or `custom-item` (`itemsadder:ns:id`, `nexo:id`, `oraxen:id`, `crucible:id`, `mythic:id`), `custom-model-data`, `glow`, `name`, `lore`, `amount`. Heads: `material: PLAYER_HEAD` + `texture-url: "<url, hash or base64>"` or `head-owner: "<player>"`.

Main menu placeholders: `%level%` `%level_name%` `%level_short%` `%next_level%` `%next_level_name%` `%next_level_short%` `%size%` `%next_size%` `%time%` `%max_time%` `%status%` `%owner%` `%friends%` `%max_friends%` `%balance%` `%exp%` `%unit_time%` `%fuel_exp_cost%` `%fuel_money_cost%` `%upgrade_money_cost%` `%upgrade_exp_cost%`

## Text Formatting

Works in every text: language files, `gui.yml`, item names, holograms.

| Format | Example |
|---|---|
| Legacy colours / styles | `&a`, `&l`, `&o`, `&r` |
| Hex | `&#FF8800`, `{#FF8800}`, `&x&F&F&8&8&0&0` |
| MiniMessage | `<red>`, `<#FF8800>`, `<bold>`, `<italic>`, `<underlined>`, `<reset>` |
| Gradient / rainbow | `<gradient:#FF0000:#FFFF00>Text</gradient>`, `<rainbow>Text</rainbow>` |
| New line | `<newline>` |
| Language token | `{lang:path}` |
| Own shortcuts | `:heart:` -> `❤` (`config.yml -> text.replacements`) |
| ItemsAdder images | `%img_name%`, `:name:` |
| Nexo / Oraxen / MythicCrucible glyphs | `:name:`, `<glyph:name>` |
| PlaceholderAPI | any placeholder (for the viewing player) |

Custom GUI backgrounds: put an image in the title, e.g. `title: "&f%img_offset_-8%%img_loader_menu%"`.

## PlaceholderAPI

- Expansion identifier: `pixelchunkloader`
- Placeholder format: `%pixelchunkloader_<placeholder>%`

### Player

- `%pixelchunkloader_count%` - placed chunk loaders
- `%pixelchunkloader_limit%` - limit (`∞` = none)
- `%pixelchunkloader_left%` - loaders that can still be placed
- `%pixelchunkloader_active%` - loaders with fuel
- `%pixelchunkloader_chunks%` - chunks loaded by the player's loaders
- `%pixelchunkloader_next_expire%` - time of the loader that runs out first
- `%pixelchunkloader_next_expire_seconds%` - the same in seconds
- `%pixelchunkloader_friend_of%` - loaders the player is a friend of

### Loader of the Player

Pattern: `%pixelchunkloader_loader_<n>_<field>%` - `<n>` = 1, 2, 3 ... (1 = the oldest loader).

Fields: `id`, `level`, `level_name`, `level_short`, `size`, `time`, `seconds`, `max_time`, `status`, `active`, `world`, `x`, `y`, `z`, `friends`.

Example: `%pixelchunkloader_loader_1_time%`

### Global

- `%pixelchunkloader_total%` - all chunk loaders
- `%pixelchunkloader_total_active%` - loaders with fuel
- `%pixelchunkloader_total_chunks%` - force loaded chunks
- `%pixelchunkloader_max_level%` - highest level

### Levels

Pattern: `%pixelchunkloader_level_<level>_<field>%`

Fields: `name`, `short`, `size`, `max_time`, `unit_time`, `fuel_money`, `fuel_exp`, `upgrade_cost`, `upgrade_exp`.

Example: `%pixelchunkloader_level_2_upgrade_cost%`

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Language, update checker, auto reload, config updater, database, loader rules, upgrades, friends, beacon protection, visualization, fuel clicks, hologram, text shortcuts, levels, loader item, command / placeholder / permission reference |
| `gui.yml` | Main menu, friends menu, add-friend menu and sounds |
| `lang/<language>.yml` | Messages, help pages, hologram lines, level names, item and menu texts (`cs`, `de`, `en`, `es`, `fr`, `it`, `pl` or your own file) |
| `database/pixelchunkloader.db` | SQLite database (older versions: `database.db`, moved automatically) |

### Automatic Reloads & Config Updater

```yaml
auto-reload:
  enabled: true
  check-interval-seconds: 3     # config.yml, gui.yml and lang/*.yml are reloaded a moment after you save them

auto-config-updater:
  enabled: true                 # new options of an update are added to your files with their comments
```

- Only the edited part is reloaded; placed chunk loaders keep working.
- A file with a YAML error is skipped (the console says where) and the last working version stays active.
- The config updater never changes your values; levels, text shortcuts and menu buttons you deleted do not come back.

## Storage

```yaml
database:
  type: SQLITE                  # SQLITE or MYSQL (MariaDB works with MYSQL)
  table-prefix: "pcl_"          # tables: pcl_loaders, pcl_friends
  sqlite:
    file: "pixelchunkloader.db" # inside plugins/PixelChunkLoader/database/
  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: ""
  save-interval-seconds: 60
```

The SQLite and MySQL drivers of the server are used. Changing the database needs a restart.

## Optional Integrations

PixelChunkLoader uses soft dependencies through reflection - nothing breaks without them.

- PlaceholderAPI - placeholders in every text + the `pixelchunkloader` expansion
- ItemsAdder - items, blocks, font images
- Nexo - items, blocks, glyphs
- Oraxen - items, blocks, glyphs
- MythicMobs / MythicCrucible - items, blocks, glyphs

## Notes

- Vanilla Minecraft does not do random ticks (crop growth) and mob spawning far from players - redstone, furnaces, hoppers and mobs already in the chunks work.
- Spigot / Paper `entity-activation-range` makes mobs far from players tick slower.
- Holograms are not saved in the world; they are created again when their chunk is loaded.
- `/pcl` and `/chunkloader` are full aliases of `/pixelchunkloader`.

## Building From Source

```bash
mvn clean package          # target/PixelChunkLoader-<version>.jar (Java 17 bytecode, paper-api 1.19.4)
mvn -Pmc26 clean compile   # compatibility check against the 26.3 API (needs JDK 25)
java -cp <snakeyaml.jar> tools/ValidateResources.java   # checks all .yml files and the 7 languages
```
