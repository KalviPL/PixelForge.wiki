ChunkLock is a chunk-based progression gamemode plugin for Paper/Spigot. Each player starts with a single home chunk in a dedicated ChunkLock world and expands outward by unlocking neighboring chunks through configurable costs, quests, progression, upgrades, warps, and team systems.

**Download:** [BuiltByBit](https://builtbybit.com/resources/chunklock-core.97731/)

## Features

- Personal or team-based Chunk Points.
- Locked chunk borders with live TextDisplay / ItemDisplay requirements.
- Configurable unlock costs using Chunk Points, Vault money, experience levels, and items.
- Linear or exponential unlock-cost scaling.
- Biome-based home creation.
- Friends / team system with detailed internal permissions.
- Public and private warps.
- Visit browser, reviews, bans, and top lists.
- Daily, weekly, and general quests.
- Per-player achievements with GUI rewards and advancement linking.
- Progression rewards from periodic points, statistics, and advancements.
- Upgrades for home progression.
- Player Shops created from containers inside your home.
- Per-chunk environment settings through the chunk-settings module.
- Nether Update: a generated `ChunkLock-nether` world where every home gets its own nether start chunk and unlocks nether chunks the same way as in the overworld.
- Every module can be enabled or disabled in `config.yml`.
- Editable GUIs, including head `texture-url` entries.
- Language files: English, Polish, Czech, German, Spanish, French, Italian.
- SQLite and MySQL support.
- PlaceholderAPI support.
- Soft integrations for Vault, PlaceholderAPI, ItemsAdder, Oraxen, Nexo, MythicMobs, MythicCrucible, ModelEngine, ExecutableItems, AdvancedItems, and EcoItems.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.x |
| Java | 17 or newer |

## Main Command

- Root command: `/chunklock`
- Alias: `/chunk`

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/chunk` | `chunklock.command.menu` | Opens the main ChunkLock menu. |
| `/chunk create` | `chunklock.command.create` | Opens biome selection and starts home creation. |
| `/chunk create stop` | `chunklock.command.create.stop` | Stops the active biome search. |
| `/chunk points` | `chunklock.command.points` | Shows your Chunk Points balance. |
| `/chunk points send <player> <amount>` | `chunklock.command.points.send` | Sends Chunk Points to another player or team storage. |
| `/chunk points top` | `chunklock.command.points.top` | Opens the top Chunk Points GUI. |
| `/chunk remove` | `chunklock.command.remove` | Removes your ChunkLock home. |
| `/chunk spawn` | `chunklock.command.spawn` | Teleports you to your home spawn. |
| `/chunk setspawn` | `chunklock.command.setspawn` | Sets the spawn point for your home. |
| `/chunk warp` | `chunklock.command.warp` | Opens the global warp browser. |
| `/chunk warp <name>` | `chunklock.command.warp` | Teleports to a visible warp by name. |
| `/chunk <warp-name>` | `chunklock.command.warp` | Shortcut for `/chunk warp <name>`. |
| `/chunk setwarp <name>` | `chunklock.command.setwarp` | Creates a warp at your current location. |
| `/chunk delwarp <name>` | `chunklock.command.delwarp` | Deletes one of your managed warps. |
| `/chunk quests` | `chunklock.command.quests` | Opens the quests menu. |
| `/chunk quests daily` | `chunklock.command.quests` | Opens daily quests. |
| `/chunk quests weekly` | `chunklock.command.quests` | Opens weekly quests. |
| `/chunk quests general` | `chunklock.command.quests` | Opens general quests. |
| `/chunk visit` | `chunklock.command.visit` | Opens the Visit ChunkLock browser. |
| `/chunk visit kick <player>` | `chunklock.command.visit.kick` | Kicks a visitor from your home. |
| `/chunk visit ban <player>` | `chunklock.command.visit.ban` | Bans a player from visiting your home. |
| `/chunk visit unban <player>` | `chunklock.command.visit.unban` | Removes a visitor ban. |
| `/chunk visit bans` | `chunklock.command.visit.bans` | Opens the banned visitors GUI. |
| `/chunk review` | `chunklock.command.review` | Opens the review GUI for the home you are visiting. |
| `/chunk top` | `chunklock.command.top` | Opens the top ChunkLock homes GUI. |
| `/chunk friend add <player>` | `chunklock.command.friend.add` | Sends a friend/team invite. |
| `/chunk friend remove <player>` | `chunklock.command.friend.remove` | Removes a friend from the home team. |
| `/chunk friends add <player>` | `chunklock.command.friend.add` | Alias for friend add. |
| `/chunk friends remove <player>` | `chunklock.command.friend.remove` | Alias for friend remove. |
| `/chunk friends accept <player>` | `chunklock.command.friend.accept` | Accepts a pending invite. |
| `/chunk friends decline <player>` | `chunklock.command.friend.decline` | Declines a pending invite. |
| `/chunk friend leave` | `chunklock.command.friend.leave` | Leaves the current home team. |
| `/chunk help` | `chunklock.command.help` | Shows help. |
| `/chunk info` | `chunklock.command.info` | Shows information about the current chunk. |
| `/chunk list` | `chunklock.command.list` | Lists unlocked chunks. |
| `/chunk playershop create` | `chunklock.command.playershop.create` | Creates a Player Shop from the targeted supported container. |
| `/chunk achievements` | `chunklock.command.achievements` | Opens the achievements GUI. |
| `/chunk upgrade` | `chunklock.command.upgrade` | Opens the upgrades GUI for your home. |
| `/chunk version` | `chunklock.command.version` | Shows the installed and latest public plugin versions. |
| `/chunk settings` | `chunklock.command.settings` | Displays the chunk settings GUI. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/chunk admin reload` | `chunklock.command.admin.reload` | Reloads runtime configuration. |
| `/chunk admin points give <player> <amount>` | `chunklock.command.admin.points.give` | Adds Chunk Points. |
| `/chunk admin points take <player> <amount>` | `chunklock.command.admin.points.take` | Removes Chunk Points. |
| `/chunk admin points check <player>` | `chunklock.command.admin.points.check` | Shows balance and recent point history. |
| `/chunk admin timeabsence <player> <days>` | `chunklock.command.admin.timeabsence` | Overrides inactivity-removal limit. |
| `/chunk admin unlock <player> <world> <x> <z>` | `chunklock.command.admin.unlock` | Unlocks a chunk for a player. |
| `/chunk admin lock <player> <world> <x> <z>` | `chunklock.command.admin.lock` | Locks a chunk for a player. |
| `/chunk admin reset <player>` | `chunklock.command.admin.reset` | Resets a player's home. |
| `/chunk admin setspawn` | `chunklock.command.admin.setspawn` | Sets the return location used after home removal, admin resets, and visit kicks / bans. |
| `/chunk admin regenerate requirements <player>` | `chunklock.command.admin.regenerate` | Regenerates pending unlock requirements for one player. |
| `/chunk admin regenerate requirements all` | `chunklock.command.admin.regenerate` | Regenerates pending unlock requirements for all homes. |
| `/chunk admin upgrade add <player> <upgrade> <level>` | `chunklock.command.admin.upgrade.add` | Adds upgrade levels. |
| `/chunk admin upgrade remove <player> <upgrade> <level>` | `chunklock.command.admin.upgrade.remove` | Removes upgrade levels. |
| `/chunk admin reaserch <size>` | `chunklock.command.admin.research` | Pre-researches biome chunks in an `NxN` area around spawn. |
| `/chunk admin reaserch stop` | `chunklock.command.admin.research.stop` | Stops the active research task. |
| `/chunk admin achievement <player> <add\|remove\|reset> [achievement]` | `chunklock.command.admin.achievement` | Changes a player's achievement progress. |
| `/chunk admin friends add <owner> <player>` | `chunklock.command.admin.friends.add` | Adds a player to another home team. |
| `/chunk admin friends remove <owner> <player>` | `chunklock.command.admin.friends.remove` | Removes a player from another home team. |

> The documented command spelling is `reaserch`; it is reproduced as published in the source documentation.

## Permissions

### General

- `chunklock.bypass` — bypasses all ChunkLock restrictions.
- `chunklock.command.menu`
- `chunklock.command.create`
- `chunklock.command.create.stop`
- `chunklock.command.points`
- `chunklock.command.points.send`
- `chunklock.command.points.top`
- `chunklock.command.remove`
- `chunklock.command.spawn`
- `chunklock.command.setspawn`
- `chunklock.command.warp`
- `chunklock.command.setwarp`
- `chunklock.command.delwarp`
- `chunklock.command.quests`
- `chunklock.command.visit`
- `chunklock.command.visit.kick`
- `chunklock.command.visit.ban`
- `chunklock.command.visit.unban`
- `chunklock.command.visit.bans`
- `chunklock.command.review`
- `chunklock.command.top`
- `chunklock.command.friend.add`
- `chunklock.command.friend.remove`
- `chunklock.command.friend.accept`
- `chunklock.command.friend.decline`
- `chunklock.command.friend.leave`
- `chunklock.command.help`
- `chunklock.command.info`
- `chunklock.command.list`
- `chunklock.command.achievements`
- `chunklock.command.upgrade`
- `chunklock.command.version`
- `chunklock.command.settings`
- `chunklock.command.playershop.create`
- `chunklock.update.notify`

### Admin

- `chunklock.command.admin`
- `chunklock.command.admin.reload`
- `chunklock.command.admin.timeabsence`
- `chunklock.command.admin.unlock`
- `chunklock.command.admin.lock`
- `chunklock.command.admin.reset`
- `chunklock.command.admin.setspawn`
- `chunklock.command.admin.regenerate`
- `chunklock.command.admin.upgrade`
- `chunklock.command.admin.upgrade.add`
- `chunklock.command.admin.upgrade.remove`
- `chunklock.command.admin.research`
- `chunklock.command.admin.research.stop`
- `chunklock.command.admin.achievement`
- `chunklock.command.admin.points`
- `chunklock.command.admin.points.give`
- `chunklock.command.admin.points.take`
- `chunklock.command.admin.points.check`
- `chunklock.command.admin.friends`
- `chunklock.command.admin.friends.add`
- `chunklock.command.admin.friends.remove`

### Player Shops

- `chunklock.playershop.use`
- `chunklock.playershop.create`
- `chunklock.playershop.edit`
- `chunklock.playershop.delete`

### Dynamic Permissions

These permissions are read dynamically from the player's effective permissions.

- `chunklock.limit.<value>` — example: `chunklock.limit.96`.
- `chunklock.limit.unlimited`
- `chunk.periodicpoints.<amount>` — example: `chunk.periodicpoints.5`.
- `chunklock.costchunk.reduction.<key>` — example: `chunklock.costchunk.reduction.vip`.
- `chunklock.upgrade.reduction.<key>` — example: `chunklock.upgrade.reduction.vip`.

## Internal Friend Permissions

These are not Bukkit permissions. They are managed inside the Friend Permissions GUI for each home team.

| Permission | Permission | Permission |
|---|---|---|
| `place_blocks` | `break_blocks` | `unlock_chunks` |
| `set_spawn` | `set_warps` | `delete_warps` |
| `edit_warps` | `create_player_shops` | `edit_player_shops` |
| `delete_player_shops` | `use_player_shops` | `buy_upgrades` |
| `manage_friends` | `manage_friend_permissions` | `manage_visitors` |
| `manage_visitor_permissions` | `manage_chunk_settings` | `send_chunk_points` |
| `interact` | `containers` | `doors` |
| `redstone` | `buckets` | `pickup_items` |
| `drop_items` | `kill_mobs` | `pvp` |
| `teleport` | | |

Default values for new team members are set in `community.yml`.

## PlaceholderAPI

- Expansion identifier: `chunklock`
- Placeholder format: `%chunklock_<placeholder>%`

### General / Chunk Points

- `%chunklock_points%`
- `%chunklock_chunk_points%`
- `%chunklock_home_chunk_points%`
- `%chunklock_team_chunk_points%`
- `%chunklock_current_home_chunk_points%`
- `%chunklock_unlocked%`
- `%chunklock_limit%`
- `%chunklock_current_unlocked%`

### Home Information

- `%chunklock_home_world%`
- `%chunklock_home_chunk_x%`
- `%chunklock_home_chunk_z%`
- `%chunklock_home_biome%`
- `%chunklock_home_created_at%`
- `%chunklock_home_friends%`
- `%chunklock_home_team_size%`
- `%chunklock_home_friend_limit%`
- `%chunklock_home_upgrades%`
- `%chunklock_home_warp_count%`
- `%chunklock_home_public_warp_count%`
- `%chunklock_home_private_warp_count%`
- `%chunklock_home_visits%`
- `%chunklock_home_votes_positive%`
- `%chunklock_home_votes_negative%`
- `%chunklock_home_bans%`
- `%chunklock_home_visits_enabled%`
- `%chunklock_home_spawn_world%`

### Current Chunk / Current Home

- `%chunklock_current_world%`
- `%chunklock_current_chunk_x%`
- `%chunklock_current_chunk_z%`
- `%chunklock_current_home_owner%`
- `%chunklock_current_home_owner_uuid%`
- `%chunklock_current_home_world%`
- `%chunklock_current_home_chunk_x%`
- `%chunklock_current_home_chunk_z%`
- `%chunklock_current_home_created_at%`
- `%chunklock_current_home_biome%`
- `%chunklock_current_home_friends%`
- `%chunklock_current_home_unlocked%`
- `%chunklock_current_home_upgrades%`
- `%chunklock_current_home_team_size%`
- `%chunklock_current_home_warp_count%`
- `%chunklock_current_home_public_warp_count%`
- `%chunklock_current_home_private_warp_count%`
- `%chunklock_current_home_visits%`
- `%chunklock_current_home_votes_positive%`
- `%chunklock_current_home_votes_negative%`
- `%chunklock_current_home_bans%`
- `%chunklock_current_home_visits_enabled%`
- `%chunklock_current_is_owner%`

### Quest Access / Overview

- `%chunklock_quests_has_access%`
- `%chunklock_quests_owner%`
- `%chunklock_quests_owner_uuid%`

### Quest Summary

Daily:
- `%chunklock_quests_daily_completed%`
- `%chunklock_quests_daily_total%`
- `%chunklock_quests_daily_remaining%`
- `%chunklock_quests_daily_percent%`
- `%chunklock_quests_daily_active%`
- `%chunklock_quests_daily_claimable%`
- `%chunklock_quests_daily_next_reset%`
- `%chunklock_quests_daily_next_reset_countdown%`
- `%chunklock_quests_daily_next_reset_unix%`

Weekly:
- `%chunklock_quests_weekly_completed%`
- `%chunklock_quests_weekly_total%`
- `%chunklock_quests_weekly_remaining%`
- `%chunklock_quests_weekly_percent%`
- `%chunklock_quests_weekly_active%`
- `%chunklock_quests_weekly_claimable%`
- `%chunklock_quests_weekly_next_reset%`
- `%chunklock_quests_weekly_next_reset_countdown%`
- `%chunklock_quests_weekly_next_reset_unix%`

General:
- `%chunklock_quests_general_completed%`
- `%chunklock_quests_general_total%`
- `%chunklock_quests_general_remaining%`
- `%chunklock_quests_general_percent%`
- `%chunklock_quests_general_active%`
- `%chunklock_quests_general_claimable%`

Per-quest pattern: `%chunklock_quest_<scope>_<key>_<field>%`

Scopes: `daily`, `weekly`, `general`.

Fields include: `unlocked`, `locked`, `permission`, `progress`, `required`, `remaining`, `progress_percent`, `completed`, `claimed`, `ready_to_claim`, `completed_at`, `completed_by`, `claimed_at`, `claimed_by`, `name`, `scope`, `type`, `target`, `target_kind`, `target_kind_name`, `target_is_custom`, `target_is_vanilla`, `target_reference`, `reward_money`, `reward_exp`, `reward_chunk_points`, `reward_items`, `reward_commands`, `random_reward`, `random_item`, `random_command`, `shared_progress`, and `shared_claim`.

Example: `%chunklock_quest_daily_break_stone_progress%`

### Progression

- `%chunklock_progression_enabled%`
- `%chunklock_progression_starting_points%`
- `%chunklock_progression_periodic_enabled%`
- `%chunklock_progression_periodic_amount%`
- `%chunklock_progression_periodic_reward%`
- `%chunklock_progression_periodic_interval%`
- `%chunklock_progression_periodic_interval_minutes%`
- `%chunklock_progression_periodic_next_payout%`
- `%chunklock_progression_periodic_next_payout_unix%`
- `%chunklock_progression_statistic_rewards%`
- `%chunklock_progression_statistic_count%`
- `%chunklock_progression_advancement_rewards%`
- `%chunklock_progression_advancement_count%`

### Top Chunk Points

Pattern: `%chunklock_top_points_<rank>_<field>%`

Fields: `name`, `uuid`, `points`, `joined_at`, `joined_unix`.

Examples:
- `%chunklock_top_points_1_name%`
- `%chunklock_top_points_3_points%`

### Top ChunkLock Homes

Patterns:
- `%chunklock_top_chunk_positive_<rank>_<field>%`
- `%chunklock_top_chunk_negative_<rank>_<field>%`

Fields: `owner`, `owner_uuid`, `world`, `chunk_x`, `chunk_z`, `created_at`, `created_unix`, `last_seen_at`, `last_seen_unix`, `visits`, `positive_votes`, `negative_votes`, `vote_score`, `visits_enabled`, `biome`, `friends`, `team_size`, `upgrades`, `unlocked`, `warp_count`, `public_warp_count`, `private_warp_count`.

Examples:
- `%chunklock_top_chunk_positive_1_owner%`
- `%chunklock_top_chunk_positive_3_warp_count%`
- `%chunklock_top_chunk_negative_5_negative_votes%`

### Player Shops

Home shop summary:
- `%chunklock_home_shop_count%`
- `%chunklock_home_public_shop_count%`
- `%chunklock_home_private_shop_count%`
- `%chunklock_home_shop_pending_claims%`
- `%chunklock_home_shop_pending_exp%`

The `pending_*` names are legacy; in version 1.1.0 they expose shared owner-bank item / EXP totals.

Current home shop summary:
- `%chunklock_current_home_shop_count%`
- `%chunklock_current_home_public_shop_count%`
- `%chunklock_current_home_private_shop_count%`

Looked-at player shop:
- `%chunklock_current_shop_name%`
- `%chunklock_current_shop_owner%`
- `%chunklock_current_shop_home_owner%`
- `%chunklock_current_shop_currency%`
- `%chunklock_current_shop_price%`
- `%chunklock_current_shop_sell_price%`
- `%chunklock_current_shop_buy_price%`
- `%chunklock_current_shop_trade_mode%`
- `%chunklock_current_shop_stock%`
- `%chunklock_current_shop_public%`
- `%chunklock_current_shop_payout_target%`
- `%chunklock_current_shop_pending_claims%`

### Action Bar

- `%percent%`
- `%progress_percent%`
- `%remaining%`
- `%progress_bar%`
- `%bar%`

## Modules

Every module can be turned on or off in `config.yml`.

```yaml
modules:
  menu: true
  chunk-points: true
  create: true
  remove: true
  spawn: true
  chunk-settings: true
  visits: true
  reviews: true
  friends: true
  warps: true
  playershop: true
  upgrades: true
  quests: true
  progression: true
  achievements: true
  inactivity-removal: true
  nether: true
```

## Nether

With `modules.nether: true`, ChunkLock generates a second world, `ChunkLock-nether`, next to `ChunkLock-world`.

- A nether portal built and lit inside your own unlocked chunk leads to `ChunkLock-nether` instead of the vanilla `world_nether`.
- The first portal trip of a home / team creates its nether start chunk near the portal position divided by 8 (vanilla scale).
- Nether chunks are unlocked exactly like in the overworld - glass walls, TextDisplay / ItemDisplay requirements, Chunk Points, money / EXP / item costs, limits, friends and visits.
- Portals are paired permanently (`nether.portal.persistent-links`): the first trip through a portal pairs it with the portal you arrive in, the pair is saved in the database and survives restarts, and the way back always uses that pair.
- A pair is dropped automatically when one of its portals is destroyed, its chunk is no longer accessible or the home is removed; the next trip creates a new pair (scaled position, nearest own nether chunk, or home spawn).
- Nether portals can only be lit inside chunks of your own home / team.
- Removing a home also resets all of its nether chunks.

```yaml
nether:
  name: ChunkLock-nether
  generate-structures: true
  seed: ""
  difficulty: NORMAL
  allocation:
    min-distance-chunks: 6        # minimum distance from other players' nether chunks
    max-search-radius-chunks: 64
  portal:
    search-radius: 6
    creation-radius: 2
    persistent-links: true      # permanent portal pairs saved in the database
```

### Nether Access Upgrade

The `nether_access` upgrade in `upgrades.yml` controls whether a home has to buy access to the nether first.

- `enabled: true` - a portal only lets players into the nether after their home bought the upgrade.
- `enabled: false` (or `modules.upgrades: false`) - a lit portal is enough.
- The upgrade belongs to the home (shared with friends), never blocks leaving the nether, and is ignored by bypass admins.

Unlock item groups in `unlock-items.yml` can be limited to a world type with `environments` (`NORMAL` / `NETHER` / `THE_END`).

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Core gameplay, modules, world, nether world, unlock system, protections, warps, promotions, inactivity removal, update checker, and debug logging |
| `database.yml` | SQLite / MySQL settings and autosave interval |
| `biomes.yml` | Selectable starting biomes for `/chunk create` |
| `chunks.yml` | Chunk unlocking, limits, remove settings, inactivity removal, and chunk action sounds |
| `playershop.yml` | Player Shop module configuration |
| `community.yml` | Friend invites, limits, and default internal permissions |
| `warps.yml` | Warp defaults, visibility, and costs |
| `achivments.yml` | Achievements, rewards, sounds, and advancement-linked achievements |
| `progression.yml` | Periodic, statistic, and advancement point rewards |
| `quests.yml` | Daily, weekly, and general quests |
| `unlock-items.yml` | Unlock item groups and detection rules, including per-group `environments` |
| `upgrades.yml` | Home upgrades |
| `lang/<language>.yml` | Language files (older versions: `messages/`, moved automatically) |
| `guis/*.yml` | Editable GUI layouts and items |

## Optional Integrations

ChunkLock uses soft dependencies. These plugins are supported but not required.

- Vault
- PlaceholderAPI
- ItemsAdder
- Oraxen
- Nexo
- MythicMobs
- MythicCrucible
- ModelEngine
- ExecutableItems
- AdvancedItems
- EcoItems

## Notes

- `/chunk` is a full alias of `/chunklock`.
- Some placeholders are designed for scoreboards, holograms, or other PlaceholderAPI consumers and are not necessarily used by the default GUI.
- Private warps are visible in the global warp browser, but only the owner and their team can use them.
- Public warps are visible and teleportable for everyone.
