PixelJobs is a fully configurable jobs plugin for Paper/Spigot. Players join jobs, earn money and job XP for normal gameplay, level up, unlock milestone rewards and compete in leaderboards. Every job is a single YAML file built from triggers, effects, conditions and filters, so you can edit the 21 default jobs or create your own without writing any code.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixeljobs.141509/)

## Features

- 21 ready-to-use jobs: miner, lumberjack, farmer, fisherman, hunter, slayer, builder, smelter, toolsmith, enchanter, beekeeper, alchemist, archaeologist, breeder, crafter, explorer, glider, gourmet, runner, swimmer and tamer.
- Create your own jobs - one `.yml` file per job built from 35 triggers, 27 effects, 54 conditions, 24 filters and 13 mutators, with formulas everywhere.
- Two XP modes: `RESET` (XP starts from 0 every level) or `CUMULATIVE`.
- Levels from a list - every entry in `level-xp-requirements` is one level.
- Reward tiers and milestone rewards (commands, messages, titles, sounds) at chosen levels.
- Job requirements - e.g. the slayer can only be joined with hunter level 30.
- Dynamic rewards - the fewer active workers a job has, the more it pays.
- Job events - the rewards of one job, a few jobs or all jobs go up or down for a while, with a boss bar and announcements.
- Discord webhooks for joins, leaves, level ups and job events.
- Leaderboards - TOP 10 of every job in a GUI with player heads and a #1 announcement.
- Anti-exploit protection: placed blocks, cobblestone generators, spawners, AFK, PvP friends, alts and more.
- Permission multipliers for XP and money.
- 9 editable GUIs with sorting, pages and custom slots.
- Text formatting everywhere: legacy colours, hex, MiniMessage, gradients, rainbow, ItemsAdder / Nexo / Oraxen images.
- Language files: English, Polish, Czech, German, Spanish, French, Italian.
- SQLite and MySQL support.
- PlaceholderAPI support.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.3 |
| Java | 17 or newer |
| Required | Vault + an economy plugin (EssentialsX, CMI...) |

## Main Command

- Player command: `/jobs`
- Aliases: `/job`, `/praca`, `/prace`
- Leaderboard command: `/jobsleaderboard` (aliases: `/jtop`, `/jobslb`, `/jobstop`)
- Admin command: `/pixeljobs` (aliases: `/pjobs`, `/jobsadmin`)

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/jobs` | `pixeljobs.command.menu` | Opens the jobs menu. |
| `/jobs join <job>` | `pixeljobs.command.join` | Joins a job. |
| `/jobs leave <job>` | `pixeljobs.command.leave` | Leaves a job. |
| `/jobs switch <from> <to>` | `pixeljobs.command.switch` | Changes a job to another one. |
| `/jobs levels <job>` | `pixeljobs.command.levels` | Opens the level progression of a job. |
| `/jobs info <job>` | `pixeljobs.command.info` | Shows information about a job. |
| `/jobs list` | `pixeljobs.command.list` | Lists every job. |
| `/jobs stats [player]` | `pixeljobs.command.stats` | Shows your jobs (`.others` for other players). |
| `/jobs top [job\|total]` | `pixeljobs.command.leaderboard` | Opens the leaderboards (also `/jtop`). |
| `/jobs event` | `pixeljobs.command.event` | Shows the running job event. |
| `/jobs help` | `pixeljobs.command.help` | Shows help. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pixeljobs reload` | `pixeljobs.admin.reload` | Reloads every file. |
| `/pixeljobs version` | `pixeljobs.admin.version` | Shows the plugin version. |
| `/pixeljobs admin givexp <player> <job> <amount>` | `pixeljobs.admin.givexp` | Gives job XP. |
| `/pixeljobs admin takexp <player> <job> <amount>` | `pixeljobs.admin.takexp` | Takes job XP. |
| `/pixeljobs admin setxp <player> <job> <amount>` | `pixeljobs.admin.setxp` | Sets job XP. |
| `/pixeljobs admin setlevel <player> <job> <level>` | `pixeljobs.admin.setlevel` | Sets the level. |
| `/pixeljobs admin addlevel <player> <job> <amount>` | `pixeljobs.admin.addlevel` | Adds levels (negative = remove). |
| `/pixeljobs admin join <player> <job>` | `pixeljobs.admin.join` | Adds a player to a job. |
| `/pixeljobs admin leave <player> <job\|all>` | `pixeljobs.admin.leave` | Removes a player from a job. |
| `/pixeljobs admin switch <player> <from> <to>` | `pixeljobs.admin.switch` | Changes a player's job. |
| `/pixeljobs admin reset <player> <job\|all>` | `pixeljobs.admin.reset` | Resets progress. |
| `/pixeljobs admin resetall <job\|all>` | `pixeljobs.admin.resetall` | Resets the progress of every player. |
| `/pixeljobs admin unlock <player> <job>` | `pixeljobs.admin.unlock` | Unlocks a job. |
| `/pixeljobs admin lock <player> <job>` | `pixeljobs.admin.lock` | Locks a job. |
| `/pixeljobs admin info <player>` | `pixeljobs.admin.info` | Shows the jobs of a player (also offline). |
| `/pixeljobs admin open <player> [job]` | `pixeljobs.admin.open` | Opens the GUI for a player (NPCs). |
| `/pixeljobs refreshtop` | `pixeljobs.admin.refreshtop` | Refreshes the leaderboards. |
| `/pixeljobs event start [all\|job,job] [percent] [minutes]` | `pixeljobs.admin.event.start` | Starts a job event. |
| `/pixeljobs event stop` | `pixeljobs.admin.event.stop` | Ends the running job event. |
| `/pixeljobs event info` | `pixeljobs.admin.event.info` | Shows the running / next job event. |

## Permissions

### Groups

- `pixeljobs.*` — every PixelJobs permission.
- `pixeljobs.user` — every player command (default: everyone).
- `pixeljobs.admin` — every admin command (default: op).
- `pixeljobs.command.*` — every `/jobs` command, also `/jobs stats <player>`.
- `pixeljobs.admin.*` — every `/pixeljobs` command.

### General

- `pixeljobs.command.menu`
- `pixeljobs.command.join`
- `pixeljobs.command.leave`
- `pixeljobs.command.switch`
- `pixeljobs.command.levels`
- `pixeljobs.command.info`
- `pixeljobs.command.list`
- `pixeljobs.command.stats`
- `pixeljobs.command.stats.others`
- `pixeljobs.command.leaderboard`
- `pixeljobs.command.event`
- `pixeljobs.command.help`
- `pixeljobs.update.notify` — update notification on join.

### Admin

- `pixeljobs.admin.reload`
- `pixeljobs.admin.version`
- `pixeljobs.admin.givexp`
- `pixeljobs.admin.takexp`
- `pixeljobs.admin.setxp`
- `pixeljobs.admin.setlevel`
- `pixeljobs.admin.addlevel`
- `pixeljobs.admin.join`
- `pixeljobs.admin.leave`
- `pixeljobs.admin.switch`
- `pixeljobs.admin.reset`
- `pixeljobs.admin.resetall`
- `pixeljobs.admin.unlock`
- `pixeljobs.admin.lock`
- `pixeljobs.admin.info`
- `pixeljobs.admin.open`
- `pixeljobs.admin.refreshtop`
- `pixeljobs.admin.event`
- `pixeljobs.admin.event.start`
- `pixeljobs.admin.event.stop`
- `pixeljobs.admin.event.info`

### Dynamic Permissions

These permissions are read dynamically and are not given to operators automatically.

- `pixeljobs.limit.<number>` — max jobs at once, example: `pixeljobs.limit.5`.
- `pixeljobs.xpmultiplier.<percent>` — more job XP, example: `pixeljobs.xpmultiplier.50` = +50%.
- `pixeljobs.moneymultiplier.<percent>` — more job money, example: `pixeljobs.moneymultiplier.25` = +25%.
- `pixeljobs.job.<job>` — unlocks a job that is not unlocked by default.

## PlaceholderAPI

- Expansion identifier: `pixeljobs`
- Placeholder format: `%pixeljobs_<placeholder>%`
- `<job>` = job id (file name in `jobs/`), e.g. `miner`. `<n>` = 1, 2, 3...

### Player

- `%pixeljobs_jobs_count%` (alias: `in_jobs`)
- `%pixeljobs_limit%` (alias: `max_jobs`)
- `%pixeljobs_free_slots%`
- `%pixeljobs_jobs%`
- `%pixeljobs_jobs_ids%`
- `%pixeljobs_has_job%`
- `%pixeljobs_job_<n>%`
- `%pixeljobs_job_<n>_id%` / `_level` / `_xp` / `_required_xp` / `_progress`
- `%pixeljobs_main_job%` (also `_id`, `_level`)
- `%pixeljobs_total_level%`
- `%pixeljobs_is_afk%`

### Job of the Player

- `%pixeljobs_<job>_level%`
- `%pixeljobs_<job>_next_level%`
- `%pixeljobs_<job>_xp%`
- `%pixeljobs_<job>_required_xp%`
- `%pixeljobs_<job>_remaining_xp%`
- `%pixeljobs_<job>_progress%`
- `%pixeljobs_<job>_progress_bar%`
- `%pixeljobs_<job>_total_xp%`
- `%pixeljobs_<job>_active%` (alias: `has`)
- `%pixeljobs_<job>_unlocked%`
- `%pixeljobs_<job>_rank%`
- `%pixeljobs_<job>_position%`
- `%pixeljobs_<job>_next_bonus_level%`

### Job

- `%pixeljobs_<job>_name%`
- `%pixeljobs_<job>_max_level%`
- `%pixeljobs_<job>_total%`
- `%pixeljobs_<job>_online%`
- `%pixeljobs_<job>_workers%`
- `%pixeljobs_<job>_multiplier%`
- `%pixeljobs_<job>_multiplier_percent%`
- `%pixeljobs_<job>_event_multiplier%`
- `%pixeljobs_<job>_event_active%`
- `%pixeljobs_jobs_available%`

### Job Events

- `%pixeljobs_event_active%`
- `%pixeljobs_event_jobs%`
- `%pixeljobs_event_change%`
- `%pixeljobs_event_percent%`
- `%pixeljobs_event_multiplier%`
- `%pixeljobs_event_time_left%`
- `%pixeljobs_event_next%`

### Leaderboard

Patterns:
- `%pixeljobs_top_<job>_<rank>_<field>%`
- `%pixeljobs_top_total_<rank>_<field>%`

Fields: `name`, `level`, `xp`, `uuid`, `line` (ready text like `1. Steve - Lvl. 50`, perfect for holograms).

Other:
- `%pixeljobs_top_<job|total>_size%`
- `%pixeljobs_top_<job|total>_name%`
- `%pixeljobs_total_position%`
- `%pixeljobs_total_rank%`

Examples:
- `%pixeljobs_top_miner_1_name%`
- `%pixeljobs_top_total_3_line%`

## Default Jobs

| Job | Earns for |
|---|---|
| `miner` | Mining ores and stone with a pickaxe (+10% money below Y 0) |
| `lumberjack` | Chopping logs |
| `farmer` | Harvesting fully grown crops |
| `fisherman` | Catching fish |
| `hunter` | Killing mobs |
| `slayer` | Killing players (requires hunter level 30, friends / alts / AFK give nothing) |
| `builder` | Placing blocks |
| `smelter` | Taking items out of furnaces |
| `toolsmith` | Crafting tools |
| `enchanter` | Enchanting items |
| `beekeeper` | Breeding bees |
| `alchemist` | Brewing potions |
| `archaeologist` | Brushing suspicious sand / gravel (1.20+) |
| `breeder` | Breeding animals |
| `crafter` | Crafting items |
| `explorer` | Entering newly generated chunks |
| `glider` | Flying with an elytra |
| `gourmet` | Eating food |
| `runner` | Sprinting |
| `swimmer` | Swimming |
| `tamer` | Taming animals |

Every job has 50 levels, reward tiers, milestone rewards and dynamic rewards. `enabled: false` in a job file turns it off without losing progress.

## Job Building Blocks

`jobs/_example.yml` explains every option.

Triggers: `mine_block`, `mine_block_cascade`, `place_block`, `kill`, `breed`, `tame`, `shear`, `milk`, `catch_fish`, `consume`, `craft`, `smelt`, `enchant_item`, `brew`, `harvest`, `explore`, `run`, `swim`, `glide`, `brush`, `plant_crop`, `bone_meal_crop`, `melee_attack`, `bow_attack`, `take_damage`, `smith_item`, `anvil`, `trade`, `fill_bucket`, `gain_xp`, `complete_advancement`, `leash_entity`, `pick_up_item`, `win_raid` and more.

Effects: `give_money`, `take_money`, `give_xp`, `give_job_xp`, `send_message`, `broadcast`, `run_command`, `player_command`, `play_sound`, `send_title`, `send_actionbar`, `give_item`, `potion_effect`, `money_multiplier`, `xp_multiplier`, `drop_item`, `give_random_item`, `multiply_drops`, `replant_crops`, `repair_item`, `give_food`, `give_saturation`, `give_health`, `drop_xp`, `remove_potion_effect`, `strike_lightning`, `spawn_particle`.

Conditions: `in_mainhand`, `in_world`, `in_biome`, `above_y`, `has_permission`, `min_level`, `is_day`, `in_gamemode`, `expression`, `placeholder_equals`, `placeholder_greater_than`, `placeholder_contains`, `above_health`, `above_hunger`, `above_xp_level`, `above_balance`, `has_potion_effect`, `in_water`, `is_flying`, `riding_entity`, `wearing_helmet`, `has_item`, `has_inventory_space`, `light_level_above`, `standing_on_block`, `near_block`, `near_entity`, `has_completed_advancement`, `is_hour_between`, `is_day_of_week`, `has_job`, `job_level_above`, `any_of` and more.

## Dynamic Rewards

The fewer active workers (online players with the job, not AFK) a job has, the more it pays.

```yaml
dynamic-rewards:
  enabled: true
  mode: COUNT              # COUNT or SHARE
  target-players: 5        # COUNT: normal number of workers
  target-share: 15.0       # SHARE: normal % of online players
  bonus-per-player: 5.0
  penalty-per-player: 3.0
  min-multiplier: 0.5
  max-multiplier: 2.0
```

## Job Events

From time to time the reward multiplier of one job, a few jobs or all jobs goes up or down by a random percent for a random time.

- Chat messages, a title at the start, a sound and a boss bar.
- A running event is shown on the job icons automatically.
- A random event waits for `events.min-online-players`; `/pixeljobs event start` always works.
- Discord webhook for the start and the end.

## Discord Webhooks

| Webhook | Messages |
|---|---|
| `jobs` | `join`, `leave`, `level-up` (with `min-level`, `every-levels`, `max-level-only`) |
| `events` | `start-up`, `start-down`, `end` |

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Language, database, leaderboards, job limit, XP mode, AFK, protection, movement, events, Discord, text shortcuts and the placeholder list |
| `jobs/<job>.yml` | One file per job (`_example.yml` explains every option and is not loaded) |
| `gui/*.yml` | Editable GUIs: `jobs`, `levels`, `leave`, `info`, `stats`, `leaderboard`, `leaderboard-job` |
| `lang/<language>.yml` | Language files |
| `data/` | Database files |

## Optional Integrations

PixelJobs requires Vault. These plugins are supported but not required.

- PlaceholderAPI
- ItemsAdder
- Nexo
- Oraxen
- MythicMobs
- MythicCrucible
- ChunkLock (friends are not counted for slayer rewards)

## Notes

- `/job` is a full alias of `/jobs`.
- XP only applies to jobs a player has joined.
- Disabled jobs keep the progress of players - enable them again and nothing is lost.
- `/pixeljobs reload` reloads everything: config, languages, GUIs and jobs. Open menus are closed.
