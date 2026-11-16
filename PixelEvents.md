PixelEvents is a multi-event plugin for Paper and Purpur servers.

It bundles PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction, and Bosses into one plugin with shared rewards, MiniMessage formatting, SQL or MySQL storage, PlaceholderAPI support, and soft integrations for protection, economy, vote, map, and custom item or mob plugins.

[Download PixelEvents](https://builtbybit.com/resources/pixelevents.98817/)

## Features

- Six event modules: PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction, and Bosses.
- Configurable automatic spawn timers, minimum online-player requirements, manual summon commands, named spawn points, and world selection.
- Shared reward system supporting commands, Vault money, items, and experience.
- Every module can be enabled or disabled in `config.yml`.
- MiniMessage support for messages, holograms, pinata displays, and boss names.
- Legacy `&` colors, hex colors, PlaceholderAPI, ItemsAdder font images and Nexo / Oraxen glyphs in every message, hologram, item name and mob name.
- Built-in PlaceholderAPI expansion using `%pixelevents_*%`.
- SQL storage with a fixed local SQLite database and optional MySQL support with table prefix.
- Vote support through NuVotifier, VotifierPlus, or Votifier for PinataParty and ItemRain.
- Random meteorite, airdrop, and boss spawns respect supported protection plugins.
- Language files: English, Polish, Czech, Spanish, German, French.
- Update checker with join notification permission.

## Compatibility

- Minecraft: `1.19.4 - 1.21.11`, `26.3`
- API: `Paper / Purpur`
- Java: `17+` (Minecraft 26.x servers require Java 25)
- Legacy and modern names are both accepted in configs for particles, potion effects, enchantments and entity types (for example `REDSTONE` / `DUST`, `SLOW` / `SLOWNESS`, `DURABILITY` / `UNBREAKING`).
- Sounds accept enum names (`ENTITY_GENERIC_EXPLODE`) or namespaced keys (`minecraft:entity.generic.explode`, custom resource-pack sounds).

## Main Command

- Root command: `/pixelevents`
- Alias: `/pe`

## Commands

### General

| Command | Permission | Description |
|---|---|---|
| `/pixelevents help` | `pixelevents.help` | Shows the main help page. |
| `/pixelevents reload` | `pixelevents.reload` | Reloads plugin configuration and all enabled modules. |

### PinataParty

| Command | Permission | Description |
|---|---|---|
| `/pixelevents pinata help` | `pixelevents.pinataparty.help` | Shows PinataParty help. |
| `/pixelevents pinata summon` | `pixelevents.pinataparty.summon` | Spawns a pinata at your current location. |
| `/pixelevents pinata spawn <location\|player>` | `pixelevents.pinataparty.summon` | Spawns at a saved spawn or player location. |
| `/pixelevents pinata setspawn <name>` | `pixelevents.pinataparty.setspawn` | Saves your current location as a named spawn. |
| `/pixelevents pinata removespawn <name>` | `pixelevents.pinataparty.removespawn` | Removes a named spawn. |
| `/pixelevents pinata killall` | `pixelevents.pinataparty.killall` | Removes all active pinatas. |
| `/pixelevents pinata list` | `pixelevents.pinataparty.list` | Lists active pinatas. |
| `/pixelevents pinata addvote <player> [amount]` | `pixelevents.pinataparty.vote` | Adds direct vote progress. |
| `/pixelevents pinata testvote <player> [amount\|site]` | `pixelevents.pinataparty.vote` | Simulates external vote-site progress. |
| `/pixelevents pinata modifyvote <player> <add\|remove\|set> <amount>` | `pixelevents.pinataparty.vote` | Changes queued vote progress. |
| `/pixelevents pinata pool [money]` | `pixelevents.pinataparty.pool` | Shows or adds to the money summon pool. |

### ItemRain

| Command | Permission | Description |
|---|---|---|
| `/pixelevents itemrain help` | `pixelevents.itemrain.help` | Shows ItemRain help. |
| `/pixelevents itemrain summon [template]` | `pixelevents.itemrain.summon` | Starts ItemRain at your position. |
| `/pixelevents itemrain spawn <location\|player> [template]` | `pixelevents.itemrain.summon` | Starts at a saved spawn or player location. |
| `/pixelevents itemrain setspawn <name>` | `pixelevents.itemrain.setspawn` | Saves a named spawn. |
| `/pixelevents itemrain removespawn <name>` | `pixelevents.itemrain.removespawn` | Removes a named spawn. |
| `/pixelevents itemrain list` | `pixelevents.itemrain.list` | Lists active ItemRain events. |
| `/pixelevents itemrain start` | `pixelevents.itemrain.start` | Enables automatic ItemRain spawns. |
| `/pixelevents itemrain stop` | `pixelevents.itemrain.stop` | Disables automatic ItemRain spawns. |
| `/pixelevents itemrain addvote <player> [amount]` | `pixelevents.itemrain.vote` | Adds direct ItemRain vote progress. |
| `/pixelevents itemrain testvote <player> [amount\|site]` | `pixelevents.itemrain.vote` | Simulates external vote-site progress. |
| `/pixelevents itemrain modifyvote <player> <add\|remove\|set> <amount>` | `pixelevents.itemrain.vote` | Changes queued ItemRain vote progress. |
| `/pixelevents itemrain pool [money]` | `pixelevents.itemrain.pool` | Shows or adds to the ItemRain money pool. |

### Meteorites

| Command | Permission | Description |
|---|---|---|
| `/pixelevents meteorites help` | `pixelevents.meteorites.help` | Shows Meteorites help. |
| `/pixelevents meteorites start` | `pixelevents.meteorites.start` | Enables automatic meteorites. |
| `/pixelevents meteorites stop` | `pixelevents.meteorites.stop` | Disables automatic meteorites. |
| `/pixelevents meteorites list` | None | Lists available meteorite templates. |
| `/pixelevents meteorites summon [template]` | `pixelevents.meteorites.summon` | Spawns at your crosshair target. |
| `/pixelevents meteorites summonrandom` | `pixelevents.meteorites.summonrandom` | Spawns a random meteorite in the configured world area. |

### Airdrops

| Command | Permission | Description |
|---|---|---|
| `/pixelevents airdrops help` | `pixelevents.airdrops.help` | Shows Airdrops help. |
| `/pixelevents airdrops clear` | `pixelevents.airdrops.clear` | Removes active airdrops. |
| `/pixelevents airdrops list` | `pixelevents.airdrops.list` | Lists available airdrop templates. |
| `/pixelevents airdrops start` | `pixelevents.airdrops.start` | Enables automatic airdrops. |
| `/pixelevents airdrops stop` | `pixelevents.airdrops.stop` | Disables automatic airdrops. |
| `/pixelevents airdrops summon [id]` | `pixelevents.airdrops.summon` | Spawns an airdrop at your crosshair target. |

### ChatReaction

| Command | Permission | Description |
|---|---|---|
| `/pixelevents reaction` | `pixelevents.reaction.help` | Shows ChatReaction help. |
| `/pixelevents reaction wins [player]` | Own stats: none; other player: `pixelevents.reaction.wins.others` | Shows your wins or another player's wins. |
| `/pixelevents reaction top [page]` | `pixelevents.reaction.top` | Shows top ChatReaction winners. |
| `/pixelevents reaction status` | `pixelevents.reaction.status` | Shows active or next-round status. |
| `/pixelevents reaction start` | `pixelevents.reaction.start` | Starts a round manually. |
| `/pixelevents reaction stop` | `pixelevents.reaction.stop` | Stops the current round. |

### Bosses

| Command | Permission | Description |
|---|---|---|
| `/pixelevents bosses help` | `pixelevents.bosses.help` | Shows Bosses help. |
| `/pixelevents bosses start` | `pixelevents.bosses.start` | Enables automatic boss spawns. |
| `/pixelevents bosses stop` | `pixelevents.bosses.stop` | Disables automatic boss spawns. |
| `/pixelevents bosses list` | `pixelevents.bosses.list` | Lists active bosses. |
| `/pixelevents bosses summon [id]` | `pixelevents.bosses.summon` | Spawns a boss at your crosshair target. |
| `/pixelevents bosses summonrandom [id]` | `pixelevents.bosses.summonrandom` | Spawns a random boss in the configured world area. |

## Permissions

- `pixelevents.admin`
- `pixelevents.reload`
- `pixelevents.help`
- `pixelevents.update.notify`

### PinataParty

- `pixelevents.pinataparty.admin`
- `pixelevents.pinataparty.help`
- `pixelevents.pinataparty.summon`
- `pixelevents.pinataparty.setspawn`
- `pixelevents.pinataparty.removespawn`
- `pixelevents.pinataparty.killall`
- `pixelevents.pinataparty.list`
- `pixelevents.pinataparty.pool`
- `pixelevents.pinataparty.vote`

### ItemRain

- `pixelevents.itemrain.admin`
- `pixelevents.itemrain.help`
- `pixelevents.itemrain.summon`
- `pixelevents.itemrain.setspawn`
- `pixelevents.itemrain.removespawn`
- `pixelevents.itemrain.list`
- `pixelevents.itemrain.start`
- `pixelevents.itemrain.stop`
- `pixelevents.itemrain.vote`
- `pixelevents.itemrain.pool`

### Meteorites

- `pixelevents.meteorites.admin`
- `pixelevents.meteorites.help`
- `pixelevents.meteorites.start`
- `pixelevents.meteorites.stop`
- `pixelevents.meteorites.list`
- `pixelevents.meteorites.summon`
- `pixelevents.meteorites.summonrandom`

### Airdrops

- `pixelevents.airdrops.admin`
- `pixelevents.airdrops.clear`
- `pixelevents.airdrops.list`
- `pixelevents.airdrops.start`
- `pixelevents.airdrops.stop`
- `pixelevents.airdrops.summon`
- `pixelevents.airdrops.help`

### ChatReaction

- `pixelevents.reaction.admin`
- `pixelevents.reaction.help`
- `pixelevents.reaction.wins`
- `pixelevents.reaction.wins.others`
- `pixelevents.reaction.top`
- `pixelevents.reaction.status`
- `pixelevents.reaction.start`
- `pixelevents.reaction.stop`

### Bosses

- `pixelevents.bosses.admin`
- `pixelevents.bosses.help`
- `pixelevents.bosses.start`
- `pixelevents.bosses.stop`
- `pixelevents.bosses.list`
- `pixelevents.bosses.summon`
- `pixelevents.bosses.summonrandom`

## Dynamic Permissions

These permissions are read dynamically from the player's effective permissions.

- `pixelevents.pinataparty.hit.<amount>` — example: `pixelevents.pinataparty.hit.5`; makes one hit count as more than one pinata hit.

## PlaceholderAPI

- Expansion identifier: `pixelevents`
- Placeholder format: `%pixelevents_<placeholder>%`

### PinataParty

- `%pixelevents_pinata_votes_left%` — votes missing until the next vote-pool pinata summon.
- `%pixelevents_pinata_votes_needed%` — total votes required for the vote pool.
- `%pixelevents_pinata_current_votes%` — current votes stored in the pool.
- `%pixelevents_pinata_is_active%` — `true` or `false` depending on whether any pinata is active.
- `%pixelevents_pinata_active_count%` — number of active pinatas.
- `%pixelevents_pinata_money_left%` — money missing until the money pool summons a pinata.
- `%pixelevents_pinata_money_needed%` — total money required for the money pool.
- `%pixelevents_pinata_current_money%` — current money stored in the pool.
- `%pixelevents_pinata_votes_total%`
- `%pixelevents_pinata_votes_queued%`
- `%pixelevents_pinata_votes_total_and_queued%`
- `%pixelevents_pinata_last_vote_time%`
- `%pixelevents_pinata_next_vote_time%`
- `%pixelevents_pinata_last_vote_time_formatted%`
- `%pixelevents_pinata_next_vote_time_formatted%`
- `%pixelevents_pinata_next_vote_time_countdown%`

### Spawn Timers

- `%pixelevents_itemrain_spawn_time%`
- `%pixelevents_airdrops_spawn_time%`
- `%pixelevents_meteorites_spawn_time%`
- `%pixelevents_bosses_spawn_time%`

### ChatReaction

- `%pixelevents_reaction_status%`
- `%pixelevents_reaction_current_winner%`
- `%pixelevents_reaction_current_word%`
- `%pixelevents_reaction_time_left%`
- `%pixelevents_reaction_wins%`

Top pattern:
- `%pixelevents_reaction_top_<rank>_name%`
- `%pixelevents_reaction_top_<rank>_wins%`

Examples:
- `%pixelevents_reaction_top_1_name%`
- `%pixelevents_reaction_top_3_wins%`

### Ranking Placeholders

Every ranking placeholder supports a base value (`name: amount`), `_name`, and `_amount`. Depending on ranking type, aliases such as `_kills`, `_claims`, `_items`, or `_collected` are also accepted.

- Boss kills: `%pixelevents_boss_kill_<rank>%`, `%pixelevents_boss_kill_<rank>_name%`, `%pixelevents_boss_kill_<rank>_amount%`
- Pinata kills: `%pixelevents_pinata_kill_<rank>%`, `%pixelevents_pinata_kill_<rank>_name%`, `%pixelevents_pinata_kill_<rank>_amount%`
- Meteorite claims: `%pixelevents_meteorite_claim_<rank>%`, `%pixelevents_meteorite_claim_<rank>_name%`, `%pixelevents_meteorite_claim_<rank>_amount%`
- Airdrop claims: `%pixelevents_airdrop_claim_<rank>%`, `%pixelevents_airdrop_claim_<rank>_name%`, `%pixelevents_airdrop_claim_<rank>_amount%`
- ItemRain collected items: `%pixelevents_itemrain_item_<rank>%`, `%pixelevents_itemrain_item_<rank>_name%`, `%pixelevents_itemrain_item_<rank>_amount%`

Compatibility aliases:
- `%pixelevents_boss_top_kill_<rank>%`
- `%pixelevents_airdrops_claim_<rank>%`
- `%pixelevents_meteorites_claim_<rank>%`
- `%pixelevents_itemrain_collect_<rank>%`
- `%pixelevents_itemrain_collected_<rank>%`

## Modules

Every module can be turned on or off without deleting its config file.

```yaml
modules:
  pinata-party: true
  item-rain: true
  meteorites: true
  airdrops: true
  chat-reaction: true
  bosses: true
```

Each module has its own `minimum-online-players` setting for automatic starts.

## Database

```yaml
database:
  type: SQL          # SQL = local SQLite, MYSQL = external MySQL server
  mysql:
    host: 127.0.0.1
    port: 3306
    database: pixelevents
    username: root
    password: change-me
    ssl: false
    prefix: pixelevents_   # table prefix, MySQL only
```

- `SQL` mode always stores data in `plugins/PixelEvents/storage/pixelevents.db`.
- `MYSQL` mode supports an optional table prefix.

## Language

```yaml
language: en
```

Available files in `plugins/PixelEvents/lang/`: `en`, `pl`, `cs`, `es`, `de`, `fr`. Every language file starts with a short formatting guide.

## Text Formatting

All messages, holograms, item names and mob names support:

- MiniMessage: `<gradient:#FF6A00:#EE0979>Text</gradient>`, `<rainbow>`, `<bold>`, `<#FF8800>`
- Hover and click: `<hover:show_text:'Tooltip'>`, `<click:run_command:'/spawn'>`
- Legacy colors: `&c`, `&l`, `&#FF8800`
- PlaceholderAPI placeholders, filled in for the player who receives the message
- ItemsAdder font images: `%img_name%` (also without PlaceholderAPI)
- Nexo / Oraxen glyphs: `<glyph:name>` (Nexo also `<g:name>`), spacing with `<shift:N>`

Reward and display examples in the YAML files already include commented usage for ItemsAdder, Oraxen, Nexo, Crucible, MythicMobs and ModelEngine.

## Spawn Points

PinataParty and ItemRain ship without any spawn point. Add them with:

```text
/pixelevents pinata setspawn <name>
/pixelevents itemrain setspawn <name>
```

Without a spawn point, automatic / vote / money events are skipped with a console warning - they never fall back to the world spawn.

## Protection Plugins

Random meteorite, airdrop, and boss spawns respect protection plugins when they are installed: WorldGuard, GriefPrevention, RedProtect, Towny, Lands, KingdomsX, FunnyGuilds, Guilds (guild claims are WorldGuard regions).

- `protection.margin` keeps random spawns at least that many blocks away from any claim border.
- If no safe place is found after `protection.attempts` tries, the spawn is skipped (it never falls back to world spawn).
- Bosses and their helpers are teleported back when they walk into protected land (`protection.keep-out` in `bosses.yml`).
- Meteorites never build or destroy blocks inside protected land.
- If a protection plugin is installed but cannot be hooked, a warning is logged and every location is treated as protected until it is fixed.
- Manual `summon` at your crosshair only checks the target block itself.

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Language, module toggles, database mode, MySQL settings, and update checker |
| `pinataparty.yml` | PinataParty gameplay, rewards, vote pool, money pool, BossBar, sounds, displays, spawn points |
| `itemrain.yml` | ItemRain templates, weighted drop items, particles, sounds, vote pool, money pool, spawn points |
| `meteorites.yml` | Meteorite templates, structures, mobs, loot, protection-aware spawning, destruction, particles, sounds |
| `airdrops.yml` | Airdrop templates, falling containers, loot, particles, claim settings, protection-aware spawning, sounds |
| `chatreaction.yml` | Word rounds, math rounds, timing, and rewards |
| `bosses.yml` | Boss templates, helpers, combat settings, particles, sounds, auto-remove, protection-aware spawning |
| `lang/<language>.yml` | Editable language files |

## Optional Integrations

PixelEvents uses soft dependencies. These plugins are supported but not required.

- Vault
- PlaceholderAPI
- NuVotifier
- VotifierPlus
- Votifier
- WorldGuard
- GriefPrevention
- RedProtect
- Towny
- Lands
- KingdomsX
- FunnyGuilds
- Guilds
- dynmap
- Oraxen
- Nexo
- ItemsAdder
- MythicMobs
- MythicCrucible
- Crucible
- ModelEngine
