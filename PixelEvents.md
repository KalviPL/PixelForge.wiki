PixelEvents is a multi-event plugin for Paper/Spigot. It bundles PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction and Bosses into one plugin with shared rewards, MiniMessage formatting, SQLite or MySQL storage, PlaceholderAPI support, update checking and soft integrations for protection, economy, vote, map and custom item / mob plugins.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelevents.98817/)

## Features

- Modular event suite: PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction and Bosses.
- Configurable auto-spawn timers, minimum online player requirements, manual summon commands, named spawn points and world selection.
- Shared reward system with commands, Vault money, items and experience.
- MiniMessage support for messages, holograms, pinata displays and boss names.
- Random spawns respect protection plugins (WorldGuard, GriefPrevention, RedProtect, Towny, Lands, KingdomsX, FunnyGuilds, Guilds).
- Vote parties for PinataParty and ItemRain (NuVotifier, VotifierPlus, Votifier).
- Custom items and mobs from ItemsAdder, Oraxen, Nexo, MythicMobs, MythicCrucible and ModelEngine.
- Language files: English, Polish, Czech, Spanish, German, French.
- SQLite and MySQL support (with a table prefix).
- PlaceholderAPI support.
- Update checker with a join notification.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 1.21.11, 26.3 |
| Java | 17 or newer (Minecraft 26.x servers run on Java 25) |

Legacy and modern names are both accepted in configs for particles, potion effects, enchantments and entity types (for example `REDSTONE` / `DUST`, `SLOW` / `SLOWNESS`, `DURABILITY` / `UNBREAKING`). Sounds accept enum names (`ENTITY_GENERIC_EXPLODE`) or namespaced keys (`minecraft:entity.generic.explode`, custom resource-pack sounds).

## Main Command

- Root command: `/pixelevents`
- Alias: `/pe`

## General Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents help` | `pixelevents.help` | Shows the main help page. |
| `/pixelevents reload` | `pixelevents.reload` | Reloads plugin configuration and all enabled modules. |

## PinataParty Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents pinata help` | `pixelevents.pinataparty.help` | Shows PinataParty help. |
| `/pixelevents pinata summon` | `pixelevents.pinataparty.summon` | Spawns a pinata at your current location. |
| `/pixelevents pinata spawn <location\|player>` | `pixelevents.pinataparty.summon` | Spawns a pinata at a saved spawn or player location. |
| `/pixelevents pinata setspawn <name>` | `pixelevents.pinataparty.setspawn` | Saves your current location as a named pinata spawn. |
| `/pixelevents pinata removespawn <name>` | `pixelevents.pinataparty.removespawn` | Removes a named pinata spawn. |
| `/pixelevents pinata killall` | `pixelevents.pinataparty.killall` | Removes all active pinatas. |
| `/pixelevents pinata list` | `pixelevents.pinataparty.list` | Lists active pinatas. |
| `/pixelevents pinata addvote <player> [amount]` | `pixelevents.pinataparty.vote` | Adds direct vote progress. |
| `/pixelevents pinata testvote <player> [amount\|site]` | `pixelevents.pinataparty.vote` | Simulates external vote-site progress. |
| `/pixelevents pinata modifyvote <player> <add\|remove\|set> <amount>` | `pixelevents.pinataparty.vote` | Changes queued vote progress directly. |
| `/pixelevents pinata pool [money]` | `pixelevents.pinataparty.pool` | Shows or adds to the money summon pool. |

## ItemRain Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents itemrain help` | `pixelevents.itemrain.help` | Shows ItemRain help. |
| `/pixelevents itemrain summon [template]` | `pixelevents.itemrain.summon` | Starts an ItemRain at your position. |
| `/pixelevents itemrain spawn <location\|player> [template]` | `pixelevents.itemrain.summon` | Starts an ItemRain at a saved spawn or player location. |
| `/pixelevents itemrain setspawn <name>` | `pixelevents.itemrain.setspawn` | Saves your current location as a named ItemRain spawn. |
| `/pixelevents itemrain removespawn <name>` | `pixelevents.itemrain.removespawn` | Removes a named ItemRain spawn. |
| `/pixelevents itemrain list` | `pixelevents.itemrain.list` | Lists active ItemRain events. |
| `/pixelevents itemrain start` | `pixelevents.itemrain.start` | Enables automatic ItemRain spawns. |
| `/pixelevents itemrain stop` | `pixelevents.itemrain.stop` | Disables automatic ItemRain spawns. |
| `/pixelevents itemrain addvote <player> [amount]` | `pixelevents.itemrain.vote` | Adds direct ItemRain vote progress. |
| `/pixelevents itemrain testvote <player> [amount\|site]` | `pixelevents.itemrain.vote` | Simulates external vote-site progress for ItemRain. |
| `/pixelevents itemrain modifyvote <player> <add\|remove\|set> <amount>` | `pixelevents.itemrain.vote` | Changes queued ItemRain vote progress directly. |
| `/pixelevents itemrain pool [money]` | `pixelevents.itemrain.pool` | Shows or adds to the ItemRain money pool. |

## Meteorites Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents meteorites help` | `pixelevents.meteorites.help` | Shows Meteorites help. |
| `/pixelevents meteorites start` | `pixelevents.meteorites.start` | Enables automatic meteorites. |
| `/pixelevents meteorites stop` | `pixelevents.meteorites.stop` | Disables automatic meteorites. |
| `/pixelevents meteorites list` | `none` | Lists available meteorite templates. |
| `/pixelevents meteorites summon [template]` | `pixelevents.meteorites.summon` | Spawns a meteorite at your crosshair target. |
| `/pixelevents meteorites summonrandom` | `pixelevents.meteorites.summonrandom` | Spawns a random meteorite in the configured world area. |

## Airdrops Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents airdrops help` | `pixelevents.airdrops.help` | Shows Airdrops help. |
| `/pixelevents airdrops clear` | `pixelevents.airdrops.clear` | Removes active airdrops. |
| `/pixelevents airdrops list` | `pixelevents.airdrops.list` | Lists available airdrop templates. |
| `/pixelevents airdrops start` | `pixelevents.airdrops.start` | Enables automatic airdrops. |
| `/pixelevents airdrops stop` | `pixelevents.airdrops.stop` | Disables automatic airdrops. |
| `/pixelevents airdrops summon [id]` | `pixelevents.airdrops.summon` | Spawns an airdrop at your crosshair target. |

## ChatReaction Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents reaction` | `pixelevents.reaction.help` | Shows ChatReaction help. |
| `/pixelevents reaction wins [player]` | `none` for your own stats, `pixelevents.reaction.wins.others` for another player | Shows your wins or another player's wins. |
| `/pixelevents reaction top [page]` | `pixelevents.reaction.top` | Shows the top ChatReaction winners. |
| `/pixelevents reaction status` | `pixelevents.reaction.status` | Shows the active or next round status. |
| `/pixelevents reaction start` | `pixelevents.reaction.start` | Starts a round manually. |
| `/pixelevents reaction stop` | `pixelevents.reaction.stop` | Stops the current round. |

## Bosses Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents bosses help` | `pixelevents.bosses.help` | Shows Bosses help. |
| `/pixelevents bosses start` | `pixelevents.bosses.start` | Enables automatic boss spawns. |
| `/pixelevents bosses stop` | `pixelevents.bosses.stop` | Disables automatic boss spawns. |
| `/pixelevents bosses list` | `pixelevents.bosses.list` | Lists active bosses. |
| `/pixelevents bosses summon [id]` | `pixelevents.bosses.summon` | Spawns a boss at your crosshair target. |
| `/pixelevents bosses summonrandom [id]` | `pixelevents.bosses.summonrandom` | Spawns a random boss in the configured world area. |

## Permissions

- `pixelevents.admin` — every PixelEvents admin permission.

- `pixelevents.help`
- `pixelevents.reload`
- `pixelevents.version`
- `pixelevents.update.notify`

- `pixelevents.pinataparty.admin`
- `pixelevents.pinataparty.help`
- `pixelevents.pinataparty.summon`
- `pixelevents.pinataparty.setspawn`
- `pixelevents.pinataparty.removespawn`
- `pixelevents.pinataparty.killall`
- `pixelevents.pinataparty.list`
- `pixelevents.pinataparty.pool`
- `pixelevents.pinataparty.vote`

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

- `pixelevents.meteorites.admin`
- `pixelevents.meteorites.help`
- `pixelevents.meteorites.start`
- `pixelevents.meteorites.stop`
- `pixelevents.meteorites.list`
- `pixelevents.meteorites.summon`
- `pixelevents.meteorites.summonrandom`

- `pixelevents.airdrops.admin`
- `pixelevents.airdrops.clear`
- `pixelevents.airdrops.list`
- `pixelevents.airdrops.start`
- `pixelevents.airdrops.stop`
- `pixelevents.airdrops.summon`
- `pixelevents.airdrops.help`

- `pixelevents.reaction.admin`
- `pixelevents.reaction.help`
- `pixelevents.reaction.wins`
- `pixelevents.reaction.wins.others`
- `pixelevents.reaction.top`
- `pixelevents.reaction.status`
- `pixelevents.reaction.start`
- `pixelevents.reaction.stop`

- `pixelevents.bosses.admin`
- `pixelevents.bosses.help`
- `pixelevents.bosses.start`
- `pixelevents.bosses.stop`
- `pixelevents.bosses.list`
- `pixelevents.bosses.summon`
- `pixelevents.bosses.summonrandom`

### Dynamic Permissions

These are read dynamically from the player's effective permissions.

- `pixelevents.pinataparty.hit.<amount>` — makes one hit count as more than one pinata hit, example: `pixelevents.pinataparty.hit.5`.

## PlaceholderAPI

- Expansion identifier: `pixelevents`
- Placeholder format: `%pixelevents_<placeholder>%`

### PinataParty

- `%pixelevents_pinata_votes_left%`
  - Votes missing until the next vote-pool pinata summon.

- `%pixelevents_pinata_votes_needed%`
  - Total votes required for the vote pool.

- `%pixelevents_pinata_current_votes%`
  - Current votes stored in the pool.

- `%pixelevents_pinata_is_active%`
  - `true` or `false` depending on whether any pinata is active.

- `%pixelevents_pinata_active_count%`
  - Number of active pinatas.

- `%pixelevents_pinata_money_left%`
  - Money missing until the money pool summons a pinata.

- `%pixelevents_pinata_money_needed%`
  - Total money required for the money pool.

- `%pixelevents_pinata_current_money%`
  - Current money stored in the pool.

- `%pixelevents_pinata_votes_total%`
- `%pixelevents_pinata_votes_queued%`
- `%pixelevents_pinata_votes_total_and_queued%`
- `%pixelevents_pinata_last_vote_time%`
- `%pixelevents_pinata_next_vote_time%`
- `%pixelevents_pinata_last_vote_time_formatted%`
- `%pixelevents_pinata_next_vote_time_formatted%`
- `%pixelevents_pinata_next_vote_time_countdown%`

### Spawn Timer Placeholders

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

Every ranking placeholder supports:

- base value -> `name: amount`
- `_name`
- `_amount`

Extra aliases are also accepted depending on ranking type, such as `_kills`, `_claims`, `_items`, or `_collected`.

Boss kills:

- `%pixelevents_boss_kill_<rank>%`
- `%pixelevents_boss_kill_<rank>_name%`
- `%pixelevents_boss_kill_<rank>_amount%`

Pinata kills:

- `%pixelevents_pinata_kill_<rank>%`
- `%pixelevents_pinata_kill_<rank>_name%`
- `%pixelevents_pinata_kill_<rank>_amount%`

Meteorite claims:

- `%pixelevents_meteorite_claim_<rank>%`
- `%pixelevents_meteorite_claim_<rank>_name%`
- `%pixelevents_meteorite_claim_<rank>_amount%`

Airdrop claims:

- `%pixelevents_airdrop_claim_<rank>%`
- `%pixelevents_airdrop_claim_<rank>_name%`
- `%pixelevents_airdrop_claim_<rank>_amount%`

ItemRain collected items:

- `%pixelevents_itemrain_item_<rank>%`
- `%pixelevents_itemrain_item_<rank>_name%`
- `%pixelevents_itemrain_item_<rank>_amount%`

Compatibility aliases currently supported:

- `%pixelevents_boss_top_kill_<rank>%`
- `%pixelevents_airdrops_claim_<rank>%`
- `%pixelevents_meteorites_claim_<rank>%`
- `%pixelevents_itemrain_collect_<rank>%`
- `%pixelevents_itemrain_collected_<rank>%`

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Global language, module toggles, database mode, MySQL settings, and update checker |
| `pinataparty.yml` | PinataParty gameplay, rewards, vote pool, money pool, BossBar, sounds, displays, spawn points, and minimum online players for automatic and money starts |
| `itemrain.yml` | ItemRain templates, weighted drop items, particles, sounds, vote pool, money pool, spawn points, and minimum online players for automatic and money starts |
| `meteorites.yml` | Meteorite templates, structures, mobs, loot, protection-aware spawning, destruction, particles, sounds, and minimum online players for automatic starts |
| `airdrops.yml` | Airdrop templates, falling containers, loot, particles, claim settings, protection-aware spawning, sounds, and minimum online players for automatic starts |
| `chatreaction.yml` | Word rounds, math rounds, timing, rewards, and minimum online players for automatic rounds |
| `bosses.yml` | Boss templates, helpers, combat settings, particles, sounds, auto-remove, protection-aware spawning, and minimum online players for automatic starts |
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

## Notes

- all major text outputs support MiniMessage formatting, including gradients, rainbow, hex colors, and bold
- every message, hologram, item name and mob name also supports:
  - legacy color codes: `&c`, `&l`, `&#FF8800`
  - PlaceholderAPI placeholders, filled in for the player who receives the message
  - ItemsAdder font images: `%img_name%` (also without PlaceholderAPI)
  - Nexo / Oraxen glyphs: `<glyph:name>` (Nexo also `<g:name>`), spacing with `<shift:N>`
  - every `lang/*.yml` file starts with a short formatting guide
- reward and display examples in the YAML files already include commented usage for:
  - ItemsAdder
  - Oraxen
  - Nexo
  - Crucible
  - MythicMobs
  - ModelEngine
- local SQL mode always stores data in `plugins/PixelEvents/storage/pixelevents.db`
- MySQL mode supports an optional table prefix
- random meteorite, airdrop, and boss spawns respect supported protection plugins when those plugins are installed:
  - supported: WorldGuard, GriefPrevention, RedProtect, Towny, Lands, KingdomsX, FunnyGuilds, Guilds (guild claims are WorldGuard regions)
  - `protection.margin` keeps random spawns at least that many blocks away from any claim border
  - if no safe place is found after `protection.attempts` tries, the spawn is skipped (it never falls back to world spawn)
  - bosses and their helpers are teleported back when they walk into protected land (`protection.keep-out` in `bosses.yml`)
  - meteorites never build or destroy blocks inside protected land
  - if a protection plugin is installed but cannot be hooked (API change), a warning is logged and every location is treated as protected until it is fixed
  - manual `/summon` at your crosshair only checks the target block itself
- PinataParty and ItemRain ship without any spawn point; add them with `/pixelevents pinata setspawn <name>` / `/pixelevents itemrain setspawn <name>`
  - without a spawn point, automatic / vote / money events are skipped with a console warning (they never fall back to the world spawn)
- pinata and ItemRain vote-site support can use NuVotifier, VotifierPlus, or Votifier without requiring them
