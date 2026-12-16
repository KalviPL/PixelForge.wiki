PixelEvents is a multi-event plugin for Paper/Spigot. It bundles PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction, Bosses, Blood Moon, Mob Hunt, Mining Rush and Fishing Frenzy into one plugin with shared rewards, MiniMessage formatting, SQLite or MySQL storage, PlaceholderAPI support, update checking and soft integrations for protection, economy, vote, map and custom item / mob plugins.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelevents.98817/)

## Features

- Modular event suite: PinataParty, ItemRain, Meteorites, Airdrops, ChatReaction, Bosses, Blood Moon, Mob Hunt, Mining Rush and Fishing Frenzy.
- Every event is a separate module with its own file, turned on / off in `config.yml` -> `modules`.
- Timed competitions (10 min by default) with a live BossBar, action bar score, rankings and rewards for the best places:
  - Blood Moon: night falls, more monsters spawn, they are stronger and drop double loot, animals can turn aggressive (optional), score = monsters killed.
  - Mob Hunt: kill as many of the target mob as you can, score = target mobs killed.
  - Mining Rush: mine ores for points, rare ores give more.
  - Fishing Frenzy: catch the most fish, any catch can be doubled.
- Per-event chat prefixes, for example `Boss » A boss has appeared` instead of `PixelEvents » Boss ...`.
- Framed start / end announcements with the event name in its own gradient.
- Customizable BossBars: color, segments, flags (darken screen, boss music, fog), progress direction, visibility and text; event names use the same gradient as in chat.
- ItemRain BossBar is shown only to players within a configurable distance, items left on the ground can be removed after a set time.
- Event conflicts: choose which events can not start while another event is running, or limit how many events run at once.
- Discord webhooks: every event can post its start, end and winner to a Discord channel, each notification can be turned on / off.
- Interactive help pages: hover over a command for its usage, click it to fill it in. Help only lists commands you have permission to use.
- Automatic reloads: edited files are reloaded on save, only the changed event is reloaded.
- Auto Config Updater: brings existing configs up to date with new options while keeping your values and comments.
- Hologram options: transparent background, visibility through walls and text shadow.
- Configurable auto-spawn timers, minimum online player requirements, manual summon commands, named spawn points and world selection.
- Optional duration in start / summon commands (`90s`, `10m`, `1h30m`) and `summon random` for a random boss, meteorite, airdrop or ItemRain.
- Chat and Discord messages show the display name of a template instead of its id.
- Shared reward system with commands, Vault money, items and experience.
- MiniMessage support for messages, holograms, pinata displays and boss names.
- Random spawns respect protection plugins (WorldGuard, GriefPrevention, RedProtect, Towny, Lands, KingdomsX, FunnyGuilds, Guilds).
- Vote parties for PinataParty and ItemRain (NuVotifier, VotifierPlus, Votifier).
- Custom items and mobs from ItemsAdder, Oraxen, Nexo, MythicMobs, MythicCrucible and ModelEngine.
- Language files: English, Polish, Czech, Spanish, German, French, Italian.
- SQLite and MySQL support (with a table prefix).
- PlaceholderAPI support, including live stats of the running event (leader, your score and place, points to the next place, progress), results of the last event (winner, top players, when it ended) and all-time statistics (wins, total score, best score, events played).
- Update checker with a join notification.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Purpur |
| Minecraft versions | 1.19.4 - 1.21.11, 26.3 - 26.4 |
| Java | 17 or newer (Minecraft 26.x servers run on Java 25) |

Legacy and modern names are both accepted in configs for particles, potion effects, enchantments and entity types (for example `REDSTONE` / `DUST`, `SLOW` / `SLOWNESS`, `DURABILITY` / `UNBREAKING`). Sounds accept enum names (`ENTITY_GENERIC_EXPLODE`) or namespaced keys (`minecraft:entity.generic.explode`, custom resource-pack sounds).

## Main Command

- Root command: `/pixelevents`
- Alias: `/pe`

## General Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents help [page]` | `pixelevents.help` | Shows the interactive help with every command you can use. |
| `/pixelevents reload` | `pixelevents.reload` | Reloads plugin configuration and all enabled modules. |
| `/pixelevents version` | `pixelevents.version` | Shows plugin, server, Minecraft and Java versions. |

## PinataParty Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents pinata help [page]` | `pixelevents.pinataparty.help` | Shows PinataParty help. |
| `/pixelevents pinata summon [duration]` | `pixelevents.pinataparty.summon` | Spawns a pinata at your current location. Optional duration, for example `10m`: time until it is removed. |
| `/pixelevents pinata spawn <location\|player> [duration]` | `pixelevents.pinataparty.summon` | Spawns a pinata at a saved spawn or player location. Optional duration, for example `10m`: time until it is removed. |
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
| `/pixelevents itemrain help [page]` | `pixelevents.itemrain.help` | Shows ItemRain help. |
| `/pixelevents itemrain summon [template] [spawn] [duration]` | `pixelevents.itemrain.summon` | Starts an ItemRain at your position, or at the given saved spawn. Optional duration, for example `10m`: length of the rain. |
| `/pixelevents itemrain summon random [spawn] [duration]` | `pixelevents.itemrain.summon` | Starts a random ItemRain at your position, or at the given saved spawn. Optional duration, for example `10m`: length of the rain. |
| `/pixelevents itemrain spawn <location\|player> [template] [duration]` | `pixelevents.itemrain.summon` | Starts an ItemRain at a saved spawn or player location. Optional duration, for example `10m`: length of the rain. |
| `/pixelevents itemrain setspawn <name>` | `pixelevents.itemrain.setspawn` | Saves your current location as a named ItemRain spawn. |
| `/pixelevents itemrain removespawn <name>` | `pixelevents.itemrain.removespawn` | Removes a named ItemRain spawn. |
| `/pixelevents itemrain list` | `pixelevents.itemrain.list` | Lists active ItemRain events. |
| `/pixelevents itemrain start` | `pixelevents.itemrain.start` | Enables automatic ItemRain spawns. |
| `/pixelevents itemrain stop` | `pixelevents.itemrain.stop` | Ends all active ItemRain events and disables automatic ItemRain spawns. |
| `/pixelevents itemrain addvote <player> [amount]` | `pixelevents.itemrain.vote` | Adds direct ItemRain vote progress. |
| `/pixelevents itemrain testvote <player> [amount\|site]` | `pixelevents.itemrain.vote` | Simulates external vote-site progress for ItemRain. |
| `/pixelevents itemrain modifyvote <player> <add\|remove\|set> <amount>` | `pixelevents.itemrain.vote` | Changes queued ItemRain vote progress directly. |
| `/pixelevents itemrain pool [money]` | `pixelevents.itemrain.pool` | Shows or adds to the ItemRain money pool. |

## Meteorites Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents meteorites help [page]` | `pixelevents.meteorites.help` | Shows Meteorites help. |
| `/pixelevents meteorites start` | `pixelevents.meteorites.start` | Enables automatic meteorites. |
| `/pixelevents meteorites stop` | `pixelevents.meteorites.stop` | Removes all active meteorites (with loot and mobs) and disables automatic meteorites. |
| `/pixelevents meteorites list` | `none` | Lists available meteorite templates. |
| `/pixelevents meteorites summon [template] [duration]` | `pixelevents.meteorites.summon` | Spawns a meteorite at your crosshair target. Optional duration, for example `10m`: time until it despawns after landing. |
| `/pixelevents meteorites summon random [duration]` | `pixelevents.meteorites.summon` | Spawns a random meteorite at your crosshair target. Optional duration, for example `10m`: time until it despawns after landing. |

## Airdrops Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents airdrops help [page]` | `pixelevents.airdrops.help` | Shows Airdrops help. |
| `/pixelevents airdrops clear` | `pixelevents.airdrops.clear` | Removes active airdrops. |
| `/pixelevents airdrops list` | `pixelevents.airdrops.list` | Lists available airdrop templates. |
| `/pixelevents airdrops start` | `pixelevents.airdrops.start` | Enables automatic airdrops. |
| `/pixelevents airdrops stop` | `pixelevents.airdrops.stop` | Disables automatic airdrops. |
| `/pixelevents airdrops summon [id] [duration]` | `pixelevents.airdrops.summon` | Spawns an airdrop at your crosshair target. Optional duration, for example `10m`: time until it despawns after landing. |
| `/pixelevents airdrops summon random [duration]` | `pixelevents.airdrops.summon` | Spawns a random airdrop at your crosshair target. Optional duration, for example `10m`: time until it despawns after landing. |

## ChatReaction Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents reaction help [page]` | `pixelevents.reaction.help` | Shows ChatReaction help. |
| `/pixelevents reaction wins [player]` | `none` for your own stats, `pixelevents.reaction.wins.others` for another player | Shows your wins or another player's wins. |
| `/pixelevents reaction top [page]` | `pixelevents.reaction.top` | Shows the top ChatReaction winners. |
| `/pixelevents reaction status` | `pixelevents.reaction.status` | Shows the active or next round status. |
| `/pixelevents reaction start` | `pixelevents.reaction.start` | Starts a round manually. |
| `/pixelevents reaction stop` | `pixelevents.reaction.stop` | Stops the current round. |

## Bosses Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents bosses help [page]` | `pixelevents.bosses.help` | Shows Bosses help. |
| `/pixelevents bosses start` | `pixelevents.bosses.start` | Enables automatic boss spawns. |
| `/pixelevents bosses stop` | `pixelevents.bosses.stop` | Removes all active bosses (with helpers) and disables automatic boss spawns. |
| `/pixelevents bosses list` | `pixelevents.bosses.list` | Lists active bosses. |
| `/pixelevents bosses summon [id] [duration]` | `pixelevents.bosses.summon` | Spawns a boss at your crosshair target. Optional duration, for example `10m`: time until it is removed. |
| `/pixelevents bosses summon random [duration]` | `pixelevents.bosses.summon` | Spawns a random boss at your crosshair target. Optional duration, for example `10m`: time until it is removed. |

## Blood Moon Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents bloodmoon help [page]` | `pixelevents.bloodmoon.help` | Shows Blood Moon help. |
| `/pixelevents bloodmoon start [duration]` | `pixelevents.bloodmoon.start` | Starts Blood Moon now, optionally with a duration such as `90s`, `10m` or `1h30m` (default: `duration-seconds`). |
| `/pixelevents bloodmoon stop` | `pixelevents.bloodmoon.stop` | Cancels the running event without rewards. |
| `/pixelevents bloodmoon end` | `pixelevents.bloodmoon.end` | Ends the running event now and gives rewards. |
| `/pixelevents bloodmoon status` | `pixelevents.bloodmoon.status` | Shows the event status, leader and next automatic start. |
| `/pixelevents bloodmoon top` | `pixelevents.bloodmoon.top` | Shows the current ranking. |

## Mob Hunt Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents mobhunt help [page]` | `pixelevents.mobhunt.help` | Shows Mob Hunt help. |
| `/pixelevents mobhunt start [target] [duration]` | `pixelevents.mobhunt.start` | Starts Mob Hunt now, optionally with a chosen target from `mobhunt.yml` and / or a duration such as `90s`, `10m` or `1h30m` (default: `duration-seconds`). |
| `/pixelevents mobhunt stop` | `pixelevents.mobhunt.stop` | Cancels the running event without rewards. |
| `/pixelevents mobhunt end` | `pixelevents.mobhunt.end` | Ends the running event now and gives rewards. |
| `/pixelevents mobhunt status` | `pixelevents.mobhunt.status` | Shows the event status, leader and next automatic start. |
| `/pixelevents mobhunt top` | `pixelevents.mobhunt.top` | Shows the current ranking. |

## Mining Rush Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents miningrush help [page]` | `pixelevents.miningrush.help` | Shows Mining Rush help. |
| `/pixelevents miningrush start [duration]` | `pixelevents.miningrush.start` | Starts Mining Rush now, optionally with a duration such as `90s`, `10m` or `1h30m` (default: `duration-seconds`). |
| `/pixelevents miningrush stop` | `pixelevents.miningrush.stop` | Cancels the running event without rewards. |
| `/pixelevents miningrush end` | `pixelevents.miningrush.end` | Ends the running event now and gives rewards. |
| `/pixelevents miningrush status` | `pixelevents.miningrush.status` | Shows the event status, leader and next automatic start. |
| `/pixelevents miningrush top` | `pixelevents.miningrush.top` | Shows the current ranking. |

## Fishing Frenzy Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelevents fishingfrenzy help [page]` | `pixelevents.fishingfrenzy.help` | Shows Fishing Frenzy help (alias: `/pixelevents fishing`). |
| `/pixelevents fishingfrenzy start [duration]` | `pixelevents.fishingfrenzy.start` | Starts Fishing Frenzy now, optionally with a duration such as `90s`, `10m` or `1h30m` (default: `duration-seconds`). |
| `/pixelevents fishingfrenzy stop` | `pixelevents.fishingfrenzy.stop` | Cancels the running event without rewards. |
| `/pixelevents fishingfrenzy end` | `pixelevents.fishingfrenzy.end` | Ends the running event now and gives rewards. |
| `/pixelevents fishingfrenzy status` | `pixelevents.fishingfrenzy.status` | Shows the event status, leader and next automatic start. |
| `/pixelevents fishingfrenzy top` | `pixelevents.fishingfrenzy.top` | Shows the current ranking. |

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

- `pixelevents.bloodmoon.admin`
- `pixelevents.bloodmoon.help`
- `pixelevents.bloodmoon.start`
- `pixelevents.bloodmoon.stop`
- `pixelevents.bloodmoon.end`
- `pixelevents.bloodmoon.status`
- `pixelevents.bloodmoon.top`

- `pixelevents.mobhunt.admin`
- `pixelevents.mobhunt.help`
- `pixelevents.mobhunt.start`
- `pixelevents.mobhunt.stop`
- `pixelevents.mobhunt.end`
- `pixelevents.mobhunt.status`
- `pixelevents.mobhunt.top`

- `pixelevents.miningrush.admin`
- `pixelevents.miningrush.help`
- `pixelevents.miningrush.start`
- `pixelevents.miningrush.stop`
- `pixelevents.miningrush.end`
- `pixelevents.miningrush.status`
- `pixelevents.miningrush.top`

- `pixelevents.fishingfrenzy.admin`
- `pixelevents.fishingfrenzy.help`
- `pixelevents.fishingfrenzy.start`
- `pixelevents.fishingfrenzy.stop`
- `pixelevents.fishingfrenzy.end`
- `pixelevents.fishingfrenzy.status`
- `pixelevents.fishingfrenzy.top`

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
- `%pixelevents_bloodmoon_spawn_time%`
- `%pixelevents_mobhunt_spawn_time%`
- `%pixelevents_miningrush_spawn_time%`
- `%pixelevents_fishingfrenzy_spawn_time%`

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

### Blood Moon, Mob Hunt, Mining Rush, Fishing Frenzy

`<event>` is `bloodmoon`, `mobhunt`, `miningrush` or `fishingfrenzy`.
Ranking placeholders accept `_name`, `_score` (or `_amount`), without a suffix they return `name: score`.

Current event:

- `%pixelevents_<event>_status%`
  - `active` or `waiting`.
- `%pixelevents_<event>_active%`
  - `true` or `false`.
- `%pixelevents_<event>_time_left%`, `%pixelevents_<event>_time_left_formatted%`
- `%pixelevents_<event>_elapsed%`, `%pixelevents_<event>_elapsed_formatted%`
- `%pixelevents_<event>_duration%`, `%pixelevents_<event>_duration_formatted%`
- `%pixelevents_<event>_progress%`
  - Elapsed part of the event in percent (0 - 100).
- `%pixelevents_<event>_next_start%`, `%pixelevents_<event>_next_start_formatted%`
  - Time until the next automatic start.
- `%pixelevents_<event>_auto_start%`
  - `true` when automatic starts are on.
- `%pixelevents_<event>_participants%`
- `%pixelevents_<event>_total_score%`
  - Points of all players together.
- `%pixelevents_<event>_leader%`, `%pixelevents_<event>_leader_score%`
- `%pixelevents_<event>_score%`, `%pixelevents_<event>_place%`
  - Score and place of the player.
- `%pixelevents_<event>_points_to_leader%`
- `%pixelevents_<event>_points_to_next%`
  - Points the player needs to pass the player one place higher.
- `%pixelevents_<event>_top_<rank>%`
- `%pixelevents_mobhunt_target%`, `%pixelevents_mobhunt_target_type%`
  - Current Mob Hunt target.

Last finished event (kept after restarts in `storage/results/<event>.yml`):

- `%pixelevents_<event>_last_winner%`, `%pixelevents_<event>_last_winner_score%`
- `%pixelevents_<event>_last_top_<rank>%`
- `%pixelevents_<event>_last_participants%`
- `%pixelevents_<event>_last_total_score%`
- `%pixelevents_<event>_last_score%`, `%pixelevents_<event>_last_place%`
  - Score and place of the player in the last event.
- `%pixelevents_<event>_last_end_ago%`
  - Time since the last event ended, for example `1h 5m`.
- `%pixelevents_<event>_last_end_date%`
  - Date format is set in `<event>.yml` -> `placeholders.date-format`.
- `%pixelevents_<event>_last_end%`
  - Unix timestamp in seconds.
- `%pixelevents_mobhunt_last_target%`, `%pixelevents_mobhunt_last_target_id%`
- `%pixelevents_<event>_events_played%`
  - Number of finished events.

All-time statistics:

- `%pixelevents_<event>_player_wins%`
  - First places of the player.
- `%pixelevents_<event>_player_total%`
  - Total score of the player.
- `%pixelevents_<event>_player_played%`
  - Events in which the player scored at least one point.
- `%pixelevents_<event>_player_best%`
  - Best score of the player in a single event.
- `%pixelevents_<event>_player_wins_rank%`, `%pixelevents_<event>_player_total_rank%`
- `%pixelevents_<event>_wins_<rank>%`
- `%pixelevents_<event>_total_<rank>%`
- `%pixelevents_<event>_best_<rank>%`
- `%pixelevents_<event>_played_<rank>%`
  - Database values are refreshed at most every 30 seconds.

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
| `config.yml` | Global language, module toggles, event conflicts, shared Discord webhook settings, hologram style, help, automatic reloads, Auto Config Updater, database mode, MySQL settings, and update checker |
| `pinataparty.yml` | PinataParty gameplay, rewards, vote pool, money pool, BossBar (title, color, segments, flags), sounds, displays, spawn points, minimum online players for automatic and money starts and Discord notifications |
| `itemrain.yml` | ItemRain templates with display names, weighted drop items, removal of old items, BossBar (distance, color, segments, flags), particles, sounds, vote pool, money pool, spawn points, minimum online players for automatic and money starts and Discord notifications |
| `meteorites.yml` | Meteorite templates with display names, structures, mobs, loot, protection-aware spawning, destruction, particles, sounds, minimum online players for automatic starts and Discord notifications |
| `airdrops.yml` | Airdrop templates with display names, falling containers, loot, particles, claim settings, protection-aware spawning, sounds, minimum online players for automatic starts and Discord notifications |
| `chatreaction.yml` | Word rounds, math rounds, timing, rewards, minimum online players for automatic rounds and Discord notifications |
| `bosses.yml` | Boss templates with display names, helpers, combat settings, particles, sounds, auto-remove, protection-aware spawning, minimum online players for automatic starts and Discord notifications |
| `bloodmoon.yml` | Blood Moon timing, worlds, night time, monster spawn limit / spawn speed, monster health / damage / loot / exp multipliers and effects, aggressive animals, points per monster, BossBar, sounds, place rewards, the date format of the last-event placeholders and Discord notifications |
| `mobhunt.yml` | Mob Hunt timing, worlds, target mobs with points and weights, spawner-mob filter, BossBar, sounds, place rewards, the date format of the last-event placeholders and Discord notifications |
| `miningrush.yml` | Mining Rush timing, worlds, points per ore, placed-block and Silk Touch filters, BossBar, sounds, place rewards, the date format of the last-event placeholders and Discord notifications |
| `fishingfrenzy.yml` | Fishing Frenzy timing, worlds, points per catch, double-catch chance, BossBar, sounds, place rewards, the date format of the last-event placeholders and Discord notifications |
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
- every event has its own chat prefix in the language file (`<event>.prefix`), `general.prefix` is used for general messages
- optional `[duration]` in start / summon commands:
  - formats: `90s`, `10m`, `1h30m`, a plain number means seconds, the maximum is 24 hours; Tab suggests common values
  - it applies only to that one event and does not change the config
  - Pinata and Bosses: it also works with `auto-remove.enabled: false`
- `stop` commands:
  - ItemRain, Meteorites, Bosses: active events are removed and automatic starts are turned off until `start`, a reload or a restart
  - Airdrops: only automatic starts are turned off, active airdrops are removed with `/pixelevents airdrops clear`
  - Blood Moon, Mob Hunt, Mining Rush, Fishing Frenzy: the running event is cancelled without rewards, `end` finishes it with rewards
- `minimum-online-players` (every event file) applies to automatic starts and to the money pool of PinataParty / ItemRain, not to vote starts and admin commands
- `worlds` in `bloodmoon.yml`, `mobhunt.yml`, `miningrush.yml` and `fishingfrenzy.yml`:
  - world folder names, for example `world` (normal overworld), `world_nether`, `world_the_end`
  - `overworld`, `nether` and `end` select every world of that type, an empty list means every world
- Blood Moon `spawning`: `limit-multiplier` raises the monster limit of the event worlds, `ticks-per-spawn` sets how often monsters spawn (0 = do not change); both are restored when the event ends
- Blood Moon `aggressive-animals` (off by default): `passive-mobs` (cows, sheep...) and `neutral-mobs` (wolves, bees...) make existing animals attack players until the event ends; tamed animals stay peaceful with `ignore-tamed: true`
- Blood Moon removes its endless monster effects before a creeper explodes, so the creeper cloud never gives players those effects
- shared Blood Moon / Mob Hunt / Mining Rush / Fishing Frenzy messages are in the `competition` section of the language file, any of them can be overridden per event (for example `bloodmoon.start-broadcast`)
- chat announcements:
  - start / end messages are framed blocks; the frame is `general.frame`, the event name is `<event>.display-name` (`{display_name}`)
  - change the gradient of an event in both `<event>.prefix` and `<event>.display-name`
- ItemRain `item-despawn`: items that lie on the ground longer than `seconds` (default 30) are removed while the rain is still running; `enabled: false` keeps them until the rain ends
- template names in chat and Discord messages (`{name}`, the raw template id is still available as `{id}`):
  - Airdrops, ItemRain, Meteorites: `display-name` of the template
  - Bosses: `display-name` of the template, or `boss.name` when it is not set
  - without any name the id is made readable, for example `builder_pack` -> `Builder Pack`
- BossBars (`bossbar` section of `pinataparty.yml`, `itemrain.yml`, `bloodmoon.yml`, `mobhunt.yml`, `miningrush.yml`, `fishingfrenzy.yml`):
  - `color`: PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE (Pinata also `color-mode: RAINBOW`)
  - `overlay` (segments): PROGRESS, 6, 10, 12, 20
  - `flags`: DARKEN_SCREEN, PLAY_BOSS_MUSIC, CREATE_WORLD_FOG
  - competition events also have `progress` (TIME_LEFT, TIME_ELAPSED, FULL), `show-to` (EVENT_WORLDS, ALL, PARTICIPANTS) and `text` (own text instead of the language file)
  - ItemRain also has `distance` (blocks from the rain center, 0 = the whole world), `progress` and `text`; every nearby rain has its own BossBar
- Discord notifications (`discord` section at the end of every event file):
  - `enabled: true` and a `webhook-url` (or `config.yml` -> `discord.default-webhook-url` for all events)
  - `start`, `end` and `winner` can each be turned on / off and have their own `content` (for example `@everyone`), `title`, `description`, `color` and `thumbnail-url`
  - single-winner events (Pinata, Meteorites, Airdrops, Bosses, ChatReaction): `winner` = who broke / claimed / killed / answered, `end` = the event ended without a winner
  - ItemRain: `end` when the rain ends, `winner` = the player that collected the most items
  - Blood Moon, Mob Hunt, Mining Rush, Fishing Frenzy: `end` has the ranking (`{ranking}`, `ranking-line`), `winner` = first place; cancelled events send nothing
  - Pinata, ItemRain, Meteorites, Airdrops, Bosses: `show-coordinates: false` hides the coordinates in Discord (replaced with `hidden-location`)
  - webhook name, avatar, footer and timestamp are set in `config.yml` -> `discord`
- event conflicts (`config.yml` -> `event-conflicts`):
  - `rules`: while the event on the left is running, the listed events can not start (`*` = every event)
  - `max-running-events`: limit of events running at the same time (0 = no limit)
  - a blocked automatic event waits for its next timer; admin commands are blocked only with `block-manual-starts: true`
  - vote and money-pool starts of PinataParty / ItemRain are never blocked, so paid / voted events are not lost
  - by default Blood Moon, Mob Hunt, Mining Rush and Fishing Frenzy can not run at the same time
- hologram style is set in `config.yml` -> `holograms`:
  - `transparent-background: true` removes the black background
  - `see-through-walls: false` hides holograms behind blocks
  - `text-shadow: true` adds a shadow to the text
- automatic reloads (`config.yml` -> `auto-reload`):
  - editing an event file reloads only that event, a language file reloads messages, `config.yml` reloads the whole plugin
  - saves made by the plugin itself (for example `setspawn`) do not trigger a reload
- Auto Config Updater (`config.yml` -> `config-updater`):
  - runs on startup and on `/pixelevents reload`, adds new options with their comments and keeps your values and comments
  - a copy of every changed file is saved in `plugins/PixelEvents/backups/`
  - deleted templates, spawn points, Mob Hunt targets and place rewards are not added back
  - old 1.0.0 event labels in language files are moved to the new per-event prefixes
  - default messages that showed the template id (`{id}`) are changed to the display name (`{name}`), messages you edited stay as they are
- competition rewards are given only to online players
- competition statistics:
  - first places, total score, best single-event score and events played are stored in the database (SQLite / MySQL) for the ranking and player placeholders
  - the result of the last finished event is kept in `plugins/PixelEvents/storage/results/<event>.yml`, so the "last winner" placeholders survive restarts
  - an event cancelled with `stop` does not change the last result or the statistics, `end` does
  - placeholders read database values from a cache refreshed at most every 30 seconds (and right after an event ends)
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
  - manual `summon` commands at your crosshair only check the target block itself
- PinataParty and ItemRain ship without any spawn point; add them with `/pixelevents pinata setspawn <name>` / `/pixelevents itemrain setspawn <name>`
  - without a spawn point, automatic / vote / money events are skipped with a console warning (they never fall back to the world spawn)
- pinata and ItemRain vote-site support can use NuVotifier, VotifierPlus, or Votifier without requiring them
