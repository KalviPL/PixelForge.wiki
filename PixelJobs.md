PixelJobs is a fully configurable jobs plugin for Paper, Purpur and Spigot. Players join jobs, earn money and job XP
for normal gameplay, level up, unlock milestone rewards and compete in leaderboards. Every job is a single YAML file
built from triggers, effects, conditions and filters, so you can edit the 21 default jobs or create your own without
writing any code.

**Download:** <!-- add the BuiltByBit link here -->

Features
--------

- **21 ready-to-use jobs** - miner, lumberjack, farmer, fisherman, hunter, slayer, builder, smelter, toolsmith,
  enchanter, beekeeper, alchemist, archaeologist, breeder, crafter, explorer, glider, gourmet, runner, swimmer and tamer.
- **Create your own jobs** - one `.yml` file per job built from 35 triggers, 27 effects, 54 conditions, 24 filters
  and 13 mutators, with formulas everywhere.
- **Two XP modes** - `RESET` (XP starts from 0 every level) or `CUMULATIVE` (only the difference is needed).
- **Levels from a list** - every entry in `level-xp-requirements` is one level. Add an entry = +1 level, remove one = -1 level.
- **Reward tiers** - e.g. money every 10 blocks up to level 10, every 9 blocks up to level 20, and so on.
- **Milestone rewards** - commands, messages, titles and sounds at chosen levels (10, 25, 40...).
- **Job requirements** - e.g. the slayer can only be joined with hunter level 30. Shown automatically in the GUI.
- **Dynamic rewards** - the fewer active workers a job has, the more it pays (supply and demand).
- **Job events** - from time to time the rewards of one job, a few jobs or all jobs go up or down for a while, with a boss bar, chat announcements, a start title (on / off), a minimum of online players and admin commands.
- **Discord webhooks** - one webhook for joins, leaves and level ups, a separate one for job events.
- **Leaderboards** - TOP 10 of every job in a GUI with player heads, your exact position and a #1 announcement.
- **Anti-exploit protection** - player placed blocks, cobblestone generators, spawners, AFK, PvP friends, alts and more.
- **Permission multipliers** - `pixeljobs.xpmultiplier.<percent>` and `pixeljobs.moneymultiplier.<percent>` for ranks.
- **9 GUIs** - each in its own file, with sorting, pages, custom slots, slot numbers (`slot: 13`, `slots: [ "19-25" ]`) and full item / text customization.
- **Text formatting everywhere** - legacy colours, hex, MiniMessage, gradients, rainbow, ItemsAdder / Nexo / Oraxen images.
- **Custom items** - ItemsAdder, Nexo, Oraxen and MythicCrucible items in GUIs, job icons, rewards and filters.
- **PlaceholderAPI** - 50+ placeholders, including ready-made leaderboard lines for holograms.
- **SQLite or MySQL** - share jobs between servers with MySQL.
- **7 languages** - English, Polish, German, Czech, Spanish, French and Italian.
- **Update checker** - notifies admins about new versions.

Compatibility
-------------

| Platform | Versions      |
|----------|---------------|
| Paper    | 1.19.4 - 26.3 |
| Purpur   | 1.19.4 - 26.3 |
| Spigot   | 1.19.4 - 26.3 |
| Java     | 17 or newer   |

One jar works on every supported version. Item, block and entity names that do not exist on your version
(e.g. `pale_oak_log` on 1.19.4) are skipped automatically, so the same configs work everywhere.

Installation
------------

1. Install [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin (e.g. EssentialsX or CMI).
2. Put `PixelJobs.jar` into the `plugins` folder.
3. (Optional) Install PlaceholderAPI, ItemsAdder, Nexo, Oraxen or MythicCrucible.
4. Start the server. All files are created in `plugins/PixelJobs`.
5. Edit the files and run `/pixeljobs reload`.

> Vault is required - PixelJobs does not start without it. Vault alone does not store money, you also need an
> economy plugin. A clear message in the console tells you when one of them is missing.

> PixelJobs never overwrites files that already exist. To get the newest default `lang`, `gui` or `jobs` files after
> an update, delete the folder (or file) and restart. Missing texts and GUI options are always taken from the
> built-in defaults, so old files keep working.

Commands
--------

### Player Commands

| Command                         | Permission                       | Description                                                                                                    |
|---------------------------------|----------------------------------|----------------------------------------------------------------------------------------------------------------|
| `/jobs`                         | `pixeljobs.command.menu`         | Opens the jobs menu.                                                                                           |
| `/jobs join <job>`              | `pixeljobs.command.join`         | Joins a job.                                                                                                   |
| `/jobs leave <job>`             | `pixeljobs.command.leave`        | Opens the leave confirmation menu.                                                                             |
| `/jobs switch <old> <new>`      | `pixeljobs.command.switch`       | Changes one job to another. Both prices are checked first, so you never end up without a job. Alias: `change`. |
| `/jobs levels <job>`            | `pixeljobs.command.levels`       | Level progression of a job. Alias: `level`.                                                                    |
| `/jobs info <job>`              | `pixeljobs.command.info`         | Job information menu (chat for the console).                                                                   |
| `/jobs list`                    | `pixeljobs.command.list`         | List of all jobs in the chat.                                                                                  |
| `/jobs stats`                   | `pixeljobs.command.stats`        | Your job statistics (GUI).                                                                                     |
| `/jobs stats <player>`          | `pixeljobs.command.stats.others` | Statistics of another player.                                                                                  |
| `/jobs top [job\|total]`        | `pixeljobs.command.leaderboard`  | Leaderboards (GUI). Aliases: `leaderboard`, `lb`, `ranking`.                                                   |
| `/jobsleaderboard [job\|total]` | `pixeljobs.command.leaderboard`  | Same as `/jobs top`. Aliases: `/jtop`, `/jobslb`, `/jobstop`.                                                  |
| `/jobs event`                   | `pixeljobs.command.event`        | Shows the running job event (or when the next one starts).                                                     |
| `/jobs help`                    | `pixeljobs.command.help`         | Shows only the commands you can use.                                                                           |

`/jobs` aliases: `/job`, `/praca`, `/prace`.

### Admin Commands

The word `admin` is optional: `/pixeljobs admin givexp ...` and `/pixeljobs givexp ...` do the same.
Most commands also work for offline players. Aliases: `/pjobs`, `/jobsadmin`.

| Command                                                     | Permission                    | Description                                                                                                       |
|-------------------------------------------------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `/pixeljobs reload`                                         | `pixeljobs.admin.reload`      | Reloads config, languages, GUIs and jobs.                                                                         |
| `/pixeljobs version`                                        | `pixeljobs.admin.version`     | Plugin version and update status.                                                                                 |
| `/pixeljobs givexp <player> <job> <amount>`                 | `pixeljobs.admin.givexp`      | Gives job XP.                                                                                                     |
| `/pixeljobs takexp <player> <job> <amount>`                 | `pixeljobs.admin.takexp`      | Takes job XP (can lower the level).                                                                               |
| `/pixeljobs setxp <player> <job> <amount>`                  | `pixeljobs.admin.setxp`       | Sets job XP.                                                                                                      |
| `/pixeljobs setlevel <player> <job> <level>`                | `pixeljobs.admin.setlevel`    | Sets the level.                                                                                                   |
| `/pixeljobs addlevel <player> <job> <amount>`               | `pixeljobs.admin.addlevel`    | Adds levels (negative = remove).                                                                                  |
| `/pixeljobs join <player> <job>`                            | `pixeljobs.admin.join`        | Adds a player to a job (ignores prices, limits and requirements).                                                 |
| `/pixeljobs leave <player> <job\|all>`                      | `pixeljobs.admin.leave`       | Removes a player from a job.                                                                                      |
| `/pixeljobs switch <player> <old> <new>`                    | `pixeljobs.admin.switch`      | Changes a player's job.                                                                                           |
| `/pixeljobs reset <player> <job\|all>`                      | `pixeljobs.admin.reset`       | Resets progress.                                                                                                  |
| `/pixeljobs resetall <job\|all>`                            | `pixeljobs.admin.resetall`    | Resets the progress of every player.                                                                              |
| `/pixeljobs unlock <player> <job>`                          | `pixeljobs.admin.unlock`      | Unlocks a locked job.                                                                                             |
| `/pixeljobs lock <player> <job>`                            | `pixeljobs.admin.lock`        | Locks a job again.                                                                                                |
| `/pixeljobs info <player>`                                  | `pixeljobs.admin.info`        | Jobs of a player (also offline).                                                                                  |
| `/pixeljobs open <player> [job]`                            | `pixeljobs.admin.open`        | Opens the jobs menu (or the level menu of a job) for a player - useful for NPCs.                                  |
| `/pixeljobs refreshtop`                                     | `pixeljobs.admin.refreshtop`  | Refreshes the leaderboards right away.                                                                            |
| `/pixeljobs event start [all\|job,job] [percent] [minutes]` | `pixeljobs.admin.event.start` | Starts a job event now. Without arguments = a random event from `config.yml`. Percent: `25` = +25%, `-20` = -20%. |
| `/pixeljobs event stop`                                     | `pixeljobs.admin.event.stop`  | Ends the running job event.                                                                                       |
| `/pixeljobs event info`                                     | `pixeljobs.admin.event.info`  | Running job event / time until the next one.                                                                      |

Permissions
-----------

### Groups

| Permission              | Default  | Description                                                         |
|-------------------------|----------|---------------------------------------------------------------------|
| `pixeljobs.*`           | op       | Every permission.                                                   |
| `pixeljobs.user`        | everyone | All player commands.                                                |
| `pixeljobs.admin`       | op       | All admin commands.                                                 |
| `pixeljobs.command.*`   | -        | Every player command.                                               |
| `pixeljobs.admin.*`     | -        | Every admin command.                                                |
| `pixeljobs.admin.event` | op       | All job event commands (`event.start`, `event.stop`, `event.info`). |

### Other Permissions

| Permission                            | Description                                                                                       |
|---------------------------------------|---------------------------------------------------------------------------------------------------|
| `pixeljobs.command.stats.others`      | `/jobs stats <player>` (default: op).                                                             |
| `pixeljobs.update.notify`             | Update notification on join (default: op).                                                        |
| `pixeljobs.limit.<n>`                 | Maximum number of jobs at once, e.g. `pixeljobs.limit.5`. The highest one counts.                 |
| `pixeljobs.job.<job>`                 | Unlocks a job that is not unlocked by default, e.g. `pixeljobs.job.slayer`.                       |
| `pixeljobs.xpmultiplier.<percent>`    | More job XP in every job, e.g. `pixeljobs.xpmultiplier.50` = +50% (x1.5). The highest one counts. |
| `pixeljobs.moneymultiplier.<percent>` | More job money in every job, e.g. `pixeljobs.moneymultiplier.100` = x2. The highest one counts.   |

A job can also need its own permission with `permission:` in the job file.

Default Jobs
------------

| Job             | Earns for                            | Notes                                                                                                               |
|-----------------|--------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `miner`         | Mining ores and stone with a pickaxe | +10% money below Y 0.                                                                                               |
| `lumberjack`    | Chopping logs                        |                                                                                                                     |
| `farmer`        | Harvesting fully grown crops         | Sugar cane / cactus / bamboo columns count block by block.                                                          |
| `fisherman`     | Catching fish                        |                                                                                                                     |
| `hunter`        | Killing mobs                         | Killing players never counts.                                                                                       |
| `slayer`        | Killing players only                 | Requires hunter level 30. Friends, alts, AFK players and kill trading give nothing.                                 |
| `builder`       | Placing blocks                       | Place - break - place loops give nothing.                                                                           |
| `smelter`       | Taking items out of furnaces         |                                                                                                                     |
| `toolsmith`     | Crafting tools                       |                                                                                                                     |
| `enchanter`     | Enchanting items                     | Value = levels spent.                                                                                               |
| `beekeeper`     | Breeding bees                        | Drinking honey costs money.                                                                                         |
| `alchemist`     | Brewing potions                      | Rare ingredients pay double from level 15. Drinking potions costs money.                                            |
| `archaeologist` | Brushing suspicious sand / gravel    | Requires a brush. Player placed suspicious blocks give nothing. Lucky emerald finds from level 20. Minecraft 1.20+. |
| `breeder`       | Breeding animals                     |                                                                                                                     |
| `crafter`       | Crafting items                       | Reversible crafts (iron block <-> ingots, nuggets...) and cheap bulk items are excluded.                            |
| `explorer`      | Entering newly generated chunks      | Every chunk pays once, to the first explorer.                                                                       |
| `glider`        | Flying with an elytra                |                                                                                                                     |
| `gourmet`       | Eating food                          | Cooked dishes give more. Food that can be eaten when full is excluded.                                              |
| `runner`        | Sprinting                            |                                                                                                                     |
| `swimmer`       | Swimming                             |                                                                                                                     |
| `tamer`         | Taming animals                       | Animals born from breeding give nothing.                                                                            |

Every job has 50 levels, reward tiers, milestone rewards at levels 10 / 25 / 40 / 50 and dynamic rewards.
Set `enabled: false` in a job file to turn it off - it disappears from the GUI and the next job takes its slot,
so there are no empty gaps.

Creating a Job
--------------

1. Copy `jobs/_example.yml` (it explains every option and is not loaded).
2. Rename it - the file name is the job ID, e.g. `hunter.yml` = `hunter`.
3. Edit it and run `/pixeljobs reload`.

Jobs can be placed in sub folders. Files starting with `_` are skipped. Jobs appear in the GUI in the order of the
file names (A-Z); players can change the order with the sort button.

```yaml
enabled: true
name: "<gradient:#FFD700:#FF8C00><b>Miner</b></gradient>"
description: "&8&oLevel up by mining ores"
icon: diamond_pickaxe              # vanilla item, player head or custom item (nexo:id, itemsadder:ns:id...)
unlocked-by-default: true
permission: ""                     # optional permission to join
reset-on-quit: false               # true = leaving the job resets the progress (warning shown in the GUI)

requirements:                      # optional - levels of other jobs needed to join
  jobs:
    hunter: 30

join-price:
  value: 0
  type: coins                      # coins (Vault) or levels (vanilla XP levels)
  display: "&a$%value%"

level-xp-requirements:             # one entry = one level
  - 100
  - 120
  - 150

xp-gain-methods:
  - trigger: mine_block
    multiplier: 0.5
    filters:
      blocks: [ "*_ore" ]

level-placeholders:
  - id: "money"
    value: "0.4 * %level%"
  - id: "every"
    value:
      1: 10                        # levels 1-10: every 10 blocks
      11: 9                        # levels 11-20: every 9 blocks
      21: 8                        # levels 21+: every 8 blocks

effects:
  - id: give_money
    args:
      every: "%every%"
      amount: "%money%"
    triggers:
      - mine_block
    filters:
      blocks: [ "*_ore" ]
```

### Levels

Every entry in `level-xp-requirements` is one level. With `starting-level: 1`, entry #1 is the XP for level 2,
entry #2 for level 3, and so on. Insert `110` between `100` and `120` and the job gets one more level; remove an
entry and it has one level less. The level GUI shows one tile per entry automatically, and players above the new
maximum are moved down to it.

Instead of a list you can use `xp-formula` (e.g. `"100 * %level%"`) with `max-level`.

How the numbers are used depends on `jobs.xp-mode` in `config.yml`:

| Mode         | With 100, 120, 150                                                                           |
|--------------|----------------------------------------------------------------------------------------------|
| `RESET`      | 100 XP for the 1st level up, then another 120 XP, then another 150 XP.                       |
| `CUMULATIVE` | 100 XP for the 1st level up, then only 20 XP (to reach 120), then only 30 XP (to reach 150). |

You can switch modes at any time - progress is stored as "level + XP inside the level".

### Formulas

Every number can be a plain number, a formula or level tiers.

| Variable             | Description                                                  |
|----------------------|--------------------------------------------------------------|
| `%level%`            | Job level of the player.                                     |
| `%v%`                | Value of the trigger (see Triggers).                         |
| `%workers%`          | Active players with this job.                                |
| `%online%`           | Online players.                                              |
| `%<id>%`             | Any `level-placeholders` entry of this job (e.g. `%money%`). |
| any PAPI placeholder | Numeric PlaceholderAPI placeholders.                         |

Functions: `ceil`, `floor`, `round`, `abs`, `sqrt`, `min`, `max`, `pow`, `log`, `ln`, `clamp(x, min, max)`,
`random(min, max)`. Operators: `+ - * / % ^` and `> < >= <= == != && || !`.

### Triggers

| Trigger                        | Value (`%v%`)            | Description                                                                                    |
|--------------------------------|--------------------------|------------------------------------------------------------------------------------------------|
| `mine_block`                   | 1                        | Breaking a block.                                                                              |
| `mine_block_cascade`           | 1 per block              | Sugar cane / cactus / bamboo / kelp columns.                                                   |
| `place_block`                  | 1                        | Placing a block.                                                                               |
| `kill`                         | Max health of the victim | Killing a mob or a player.                                                                     |
| `breed`                        | 1                        | Breeding two animals.                                                                          |
| `tame`                         | 1                        | Taming an animal.                                                                              |
| `shear`                        | 1                        | Shearing a sheep / mooshroom / snow golem.                                                     |
| `milk`                         | 1                        | Milking a cow / goat.                                                                          |
| `catch_fish`                   | Amount caught            | Fishing.                                                                                       |
| `consume`                      | 1                        | Eating or drinking.                                                                            |
| `craft`                        | Amount crafted           | Crafting (shift-click supported).                                                              |
| `smelt`                        | Amount taken out         | Furnace / smoker / blast furnace.                                                              |
| `enchant_item`                 | Level cost               | Enchanting table.                                                                              |
| `brew`                         | Potions brewed           | Brewing stand (the player that used it last).                                                  |
| `harvest`                      | 1                        | Right-click harvesting (sweet / glow berries).                                                 |
| `explore`                      | 1                        | Entering a newly generated chunk first.                                                        |
| `run`                          | Blocks (10 per trigger)  | Sprinting on land.                                                                             |
| `swim`                         | Blocks (10 per trigger)  | Sprint-swimming in water.                                                                      |
| `glide`                        | Blocks (10 per trigger)  | Flying with an elytra.                                                                         |
| `brush`                        | 1                        | Finishing brushing suspicious sand / gravel with a brush (archaeology).                        |
| `plant_crop`                   | 1                        | Planting a crop, nether wart or berry bush. Re-planting where you just broke it gives nothing. |
| `bone_meal_crop`               | 1                        | Using bone meal on a block.                                                                    |
| `melee_attack`                 | Damage dealt             | Hitting a mob or player in melee (never more than the health it had left).                     |
| `bow_attack`                   | Damage dealt             | Hitting with an arrow or trident.                                                              |
| `take_damage`                  | Damage taken             | Text = damage cause (`fall`, `lava`, `entity_attack`...).                                      |
| `smith_item`                   | 1                        | Taking the result out of a smithing table.                                                     |
| `anvil`                        | 1                        | Taking a repaired / renamed item out of an anvil (only when the XP levels were paid).          |
| `trade`                        | Number of trades         | Villager / wandering trader trades (shift-click counts every trade).                           |
| `fill_bucket` / `empty_bucket` | 1                        | Buckets. Infinite water is free - use filters.                                                 |
| `gain_xp`                      | XP amount                | Picking up vanilla experience.                                                                 |
| `complete_advancement`         | 1                        | Text = advancement key (e.g. `story/mine_diamond`). Recipe unlocks never count.                |
| `leash_entity`                 | 1                        | Putting an animal on a lead (the same animal once per 10 minutes).                             |
| `pick_up_item`                 | Amount                   | Picking up an item. Items thrown by players never count.                                       |
| `win_raid`                     | 1                        | Winning a raid.                                                                                |

### Effects

| Effect                 | Args                                               | Description                                                                                  |
|------------------------|----------------------------------------------------|----------------------------------------------------------------------------------------------|
| `give_money`           | `amount`                                           | Money via Vault (affected by dynamic rewards and `money_multiplier`).                        |
| `take_money`           | `amount`                                           | Takes money.                                                                                 |
| `give_xp`              | `amount`                                           | Vanilla XP points.                                                                           |
| `give_job_xp`          | `amount`, `job`                                    | Job XP (only for joined jobs).                                                               |
| `send_message`         | `message`                                          | Chat message (text or list).                                                                 |
| `broadcast`            | `message`                                          | Message to everyone.                                                                         |
| `run_command`          | `command`                                          | Console command, `%player%` supported.                                                       |
| `player_command`       | `command`                                          | Command run by the player.                                                                   |
| `play_sound`           | `sound`, `volume`, `pitch`, `category`             | Plays a sound.                                                                               |
| `send_title`           | `title`, `subtitle`, `fade-in`, `stay`, `fade-out` | Title on the screen.                                                                         |
| `send_actionbar`       | `message`                                          | Action bar message.                                                                          |
| `give_item`            | `item`, `amount`                                   | Gives an item (custom items supported).                                                      |
| `potion_effect`        | `effect`, `level`, `duration`, `particles`         | Potion effect.                                                                               |
| `money_multiplier`     | `multiplier`                                       | Passive - multiplies the money of this job.                                                  |
| `xp_multiplier`        | `multiplier`                                       | Passive - multiplies the XP of this job.                                                     |
| `drop_item`            | `item`, `amount`                                   | Drops an item at the trigger location.                                                       |
| `give_random_item`     | `items`                                            | Gives one random item of the list. Add `::weight` to an entry, e.g. `"emerald amount:3::5"`. |
| `multiply_drops`       | `multiplier`                                       | Mining: drops the block's drops again (2 = double, 1.5 = 50% chance).                        |
| `replant_crops`        | -                                                  | Farming: plants the crop again right after it is harvested.                                  |
| `repair_item`          | `amount`                                           | Repairs the item in the main hand.                                                           |
| `give_food`            | `amount`                                           | Food points (20 = full).                                                                     |
| `give_saturation`      | `amount`                                           | Saturation.                                                                                  |
| `give_health`          | `amount`                                           | Heals the player (2 = one heart).                                                            |
| `drop_xp`              | `amount`                                           | Vanilla experience orbs.                                                                     |
| `remove_potion_effect` | `effect`                                           | Removes a potion effect.                                                                     |
| `strike_lightning`     | -                                                  | Lightning visual only - never hurts or burns.                                                |
| `spawn_particle`       | `particle`, `amount`                               | Particles, e.g. `happy_villager`, `flame`, `totem_of_undying`.                               |

Extra args available on every effect:

| Arg                       | Description                                                   |
|---------------------------|---------------------------------------------------------------|
| `every: 10`               | Runs once every 10 triggers (number, formula or level tiers). |
| `chance: 25`              | % chance to run.                                              |
| `require: "%level% >= 5"` | Formula that must be true.                                    |
| `every-levels: 5`         | (`level-up-effects`) only every 5th level.                    |
| `at-level: 20`            | (`level-up-effects`) only at level 20.                        |

### Conditions

Add `inverse: true` to any condition to negate it.

| Condition                                                                      | Args                   | Description                                                |
|--------------------------------------------------------------------------------|------------------------|------------------------------------------------------------|
| `in_mainhand` / `in_offhand`                                                   | `items`                | Item in hand.                                              |
| `in_world`                                                                     | `worlds`               | Player world.                                              |
| `in_biome`                                                                     | `biomes`               | Biome of the trigger location.                             |
| `above_y` / `below_y`                                                          | `y`                    | Height of the trigger location.                            |
| `has_permission`                                                               | `permission`           | Player permission.                                         |
| `min_level` / `max_level`                                                      | `level`                | Job level.                                                 |
| `is_day` / `is_night` / `is_storm` / `is_sneaking`                             | -                      | World / player state.                                      |
| `in_gamemode`                                                                  | `gamemodes`            | Player gamemode.                                           |
| `expression`                                                                   | `expression`           | Any formula, e.g. `"%level% >= 10 && %workers% < 5"`.      |
| `placeholder_equals`                                                           | `placeholder`, `value` | Compares a PlaceholderAPI placeholder.                     |
| `placeholder_greater_than` / `placeholder_less_than`                           | `placeholder`, `value` | Numeric placeholder.                                       |
| `placeholder_contains`                                                         | `placeholder`, `value` | Placeholder contains a text.                               |
| `above_health` / `below_health`                                                | `health`               | Health (20 = 10 hearts).                                   |
| `above_hunger` / `below_hunger`                                                | `hunger`               | Food level (20 = full).                                    |
| `above_xp_level` / `below_xp_level`                                            | `level`                | Vanilla XP level.                                          |
| `above_balance` / `below_balance`                                              | `amount`               | Vault balance.                                             |
| `has_potion_effect`                                                            | `effect`               | Active potion effect.                                      |
| `in_water` / `in_air` / `on_ground`                                            | -                      | Where the player is.                                       |
| `is_flying` / `is_gliding` / `is_swimming` / `is_sprinting` / `on_fire`        | -                      | Player state.                                              |
| `riding_entity`                                                                | `entities`             | Riding an entity (empty list = any vehicle).               |
| `wearing_helmet` / `wearing_chestplate` / `wearing_leggings` / `wearing_boots` | `items`                | Armor (empty list = anything).                             |
| `has_item`                                                                     | `items`, `amount`      | Items in the inventory.                                    |
| `has_inventory_space`                                                          | `slots`                | Free inventory slots.                                      |
| `light_level_above` / `light_level_below`                                      | `level`                | Light level at the player (0-15).                          |
| `standing_on_block`                                                            | `blocks`               | Block under the player.                                    |
| `near_block`                                                                   | `blocks`, `radius`     | Block nearby (radius up to 8).                             |
| `near_entity`                                                                  | `entities`, `radius`   | Entity nearby (radius up to 32).                           |
| `has_completed_advancement`                                                    | `advancement`          | E.g. `story/mine_diamond`.                                 |
| `is_hour_between`                                                              | `from`, `to`           | Real server clock, also over midnight (e.g. 22 -> 6).      |
| `is_day_of_week`                                                               | `days`                 | E.g. `[ saturday, sunday ]`, also `weekend` and `weekday`. |
| `has_job`                                                                      | `jobs`                 | The player has one of these jobs.                          |
| `job_level_above`                                                              | `job`, `level`         | Level of another job, e.g. hunter 30.                      |
| `any_of`                                                                       | `conditions`           | At least one of the nested conditions passes.              |

Example - an extra reward on weekend evenings (18:00 - 23:00):

```yaml
effects:
  - id: give_money
    args:
      amount: "%money%"
    triggers: [ mine_block ]
    conditions:
      - id: is_day_of_week
        args:
          days: [ weekend ]
      - id: is_hour_between
        args:
          from: 18
          to: 23
```

### Filters

Filters narrow down which trigger occurrences count. They work on `xp-gain-methods` and `effects`.

| Filter                                                  | Description                                                                                     |
|---------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| `blocks: [ stone, "#logs", "*_ore" ]`                   | Block of the trigger - names, vanilla tags (`#`) or wildcards (`*`).                            |
| `items: [ diamond_pickaxe ]`                            | Tool used, crafted / smelted / eaten / caught item, brewing ingredient. Custom items supported. |
| `entities: [ zombie, player ]`                          | Entity killed / bred / tamed / sheared / milked.                                                |
| `fully_grown: true`                                     | Crops must be fully grown.                                                                      |
| `player_placed: true / false`                           | `true` = only player placed blocks, `false` = only natural blocks.                              |
| `exclude_blocks` / `exclude_items` / `exclude_entities` | The opposite - these never count, everything else does.                                         |
| `from_spawner: true / false`                            | Mob from a spawner.                                                                             |
| `bosses: true / false`                                  | Ender dragon, wither, elder guardian, warden.                                                   |
| `hostile: true / false`                                 | Hostile mob (zombie, slime, ghast, phantom...).                                                 |
| `baby: true / false`                                    | Baby animal / mob.                                                                              |
| `tamed: true / false`                                   | Tamed animal.                                                                                   |
| `npc: true / false`                                     | Citizens (and similar) NPCs.                                                                    |
| `sheep_colors: [ white ]`                               | Colour of the sheep (shear / kill).                                                             |
| `value_above` / `value_below` / `value_equals`          | The value (`%v%`) of the trigger.                                                               |
| `text: [ fall, lava ]`                                  | The text of the trigger (damage cause, advancement key...) is one of these.                     |
| `text_contains: [ "story/" ]`                           | The text of the trigger contains one of these.                                                  |
| `enchants` / `exclude_enchants`                         | The item has (or has none of) these enchantments, e.g. `[ silk_touch ]`.                        |
| `durability_above_percent` / `durability_below_percent` | Durability left of the item (tool).                                                             |

### Mutators

Mutators change the data of a trigger **before** filters, conditions and effects see it - only for the effect or
`xp-gain-method` they are written in. They run in the order they are listed.

| Mutator                                     | Args         | Description                                                        |
|---------------------------------------------|--------------|--------------------------------------------------------------------|
| `set_value`                                 | `value`      | `%v%` = a formula (`%v%` inside = the old value).                  |
| `multiply_value`                            | `multiplier` | `%v%` x multiplier.                                                |
| `add_value`                                 | `amount`     | `%v%` + amount (negative = minus).                                 |
| `round_value`                               | `mode`       | `round`, `floor` or `ceil`.                                        |
| `clamp_value`                               | `min`, `max` | Keeps `%v%` between min and max.                                   |
| `location_to_player`                        | -            | Location (for `in_biome`, `above_y`, `drop_item`...) = the player. |
| `location_to_victim`                        | -            | Location = the entity of the trigger.                              |
| `location_to_block`                         | -            | Location = the block of the trigger.                               |
| `item_to_mainhand` / `item_to_offhand`      | -            | Item (for the `items` filter) = the item in that hand.             |
| `set_text`                                  | `text`       | Text (for `text` / `text_contains`).                               |
| `text_to_block_type` / `text_to_world_name` | -            | Text = the block type / the world name.                            |

Example - XP for melee damage, at most 10 per hit, only for hostile mobs:

```yaml
xp-gain-methods:
  - trigger: melee_attack
    multiplier: 1
    mutators:
      - id: clamp_value
        args:
          max: 10
    filters:
      hostile: true
```

### Milestone Rewards

```yaml
level-rewards:
  enabled: true
  rewards:
    10:
      commands:
        - "[console] give %player% minecraft:diamond 3"
      display:
        - "&b3x Diamond"
    40:
      commands:
        - "[console] give %player% minecraft:netherite_scrap 2"
        - "[broadcast] <gradient:#FFD700:#FF8C00>%player%</gradient> &freached &eLevel 40 &fin %job%&f!"
        - "[title] <b>LEVEL 40!</b>;%job%"
        - "[sound] entity_player_levelup 1 0.8"
      display:
        - "&52x Netherite Scrap"
```

Change, add or remove levels freely. Prefixes: `[console]` (default), `[player]`, `[message]`, `[broadcast]`,
`[actionbar]`, `[title] title;subtitle`, `[sound] sound volume pitch`. Placeholders: `%player%`, `%uuid%`,
`%level%`, `%job%`, `%job_id%` and PlaceholderAPI. `display` lines are shown in the level GUI, on the job icon
(next bonus) and in the chat.

### Requirements

```yaml
requirements:
  jobs:
    hunter: 30
    miner: 15
```

The player must have reached these job levels before joining. The level counts even if the player has left that job.
Requirements are shown automatically on the job icon, in the info menu and in `/jobs info` - one line per
requirement with ✔ / ✖. Admins can bypass them with `/pixeljobs join`.

Dynamic Rewards
---------------

The fewer active workers (online players with the job, not AFK) a job has, the more it pays. The result is a
multiplier applied to the money and / or XP of the job.

```yaml
dynamic-rewards:
  enabled: true
  mode: COUNT              # COUNT or SHARE
  target-players: 5        # COUNT: normal number of workers
  target-share: 15.0       # SHARE: normal % of online players
  bonus-per-player: 5.0    # +% for every missing worker
  penalty-per-player: 3.0  # -% for every worker above the normal amount
  min-multiplier: 0.5
  max-multiplier: 2.0
  affect-money: true
  affect-xp: true
```

How it is calculated (every `dynamic-rewards.update-interval-seconds` from `config.yml`):

1. **Normal amount** - `target-players` (COUNT) or `online players * target-share / 100` (SHARE).
2. **Difference** - normal amount minus active workers.
3. **Percent** - missing workers x `bonus-per-player`, or extra workers x `penalty-per-player`.
4. **Multiplier** - `1 + percent / 100`, kept between `min-multiplier` and `max-multiplier`.

| Active workers (normal = 5) | Result                   |
|-----------------------------|--------------------------|
| 0                           | +25% -> x1.25            |
| 2                           | +15% -> x1.15            |
| 5                           | x1.00                    |
| 9                           | -12% -> x0.88            |
| 30                          | -75% -> limited to x0.50 |

With `enabled: false` rewards are always x1 and nothing about workers or the multiplier is shown in the GUI or messages.

Job Events
----------

From time to time a **job event** starts: the reward multiplier of **one job**, **a few jobs** or **all jobs** goes up
or down by a random percent for a random time. It works on top of the dynamic rewards - the "Reward multiplier"
on the job icon shows both together (e.g. dynamic x1.25 and an event +20% = x1.50) - and also for jobs with
dynamic rewards disabled. Nothing has to be added to the job files. One event runs at a time.

While an event runs:

- **Chat** - a message to everyone when it starts and ends.
- **Title** - on the screen of every player, only when the event starts (`announce.title: true/false`).
- **Sound** - played to everyone at the start.
- **Boss bar** - the event and the time left, green when rewards go up, red when they go down.
- **Job icons** - the affected jobs show the event in their lore automatically (`%event_lore%`).

```yaml
events:
  enabled: true
  delay-minutes:          # time between two events (random between min and max)
    min: 60
    max: 180
  duration-minutes:       # how long one event lasts
    min: 15
    max: 45
  change-percent:         # how much the multiplier changes (a drop is never bigger than 90%)
    min: 10
    max: 40
  increase-chance: 50     # chance (0-100) that rewards go UP, otherwise they go DOWN
  target-chances:         # chance (%) of each kind of event
    one-job: 60
    several-jobs: 25
    all-jobs: 15
  several-jobs-amount:    # how many jobs a "several-jobs" event picks
    min: 2
    max: 4
  excluded: [ ]           # jobs that never get an event
  min-online-players: 0   # a random event needs at least this many players online (0 = always)
  affect-money: true      # what the event changes
  affect-xp: true
  announce:
    chat-start: true
    chat-end: true
    title: true                        # title at the START of an event (never at the end)
    sound: "block.note_block.pling"    # "" = no sound
  bossbar:
    enabled: true
    color-increase: GREEN              # PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
    color-decrease: RED
    style: SOLID                       # SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
```

| Command                        | Example                                   |
|--------------------------------|-------------------------------------------|
| Random event from the config   | `/pixeljobs event start`                  |
| +25% for the miner, 30 minutes | `/pixeljobs event start miner 25 30`      |
| -20% for two jobs, random time | `/pixeljobs event start miner,farmer -20` |
| +50% for every job, 1 hour     | `/pixeljobs event start all 50 60`        |
| End the event                  | `/pixeljobs event stop`                   |

- **Which jobs** - only enabled jobs that are not in `excluded` get an event; an "all jobs" event skips the excluded ones too.
- **Minimum players** - with fewer than `min-online-players` players online a random event does not start: it waits
  and starts as soon as enough players are online. `/pixeljobs event start` always works.

The texts of the messages, the title (`events.title`, `subtitle-up`, `subtitle-down`) and the boss bar are in the
language files (`events` section). A running event is not saved on restart - after a restart the waiting time starts again.

Discord Webhooks
----------------

Two **separate** webhooks in `config.yml -> discord`:

| Webhook  | Messages                                                 |
|----------|----------------------------------------------------------|
| `jobs`   | A player joins a job, leaves a job, reaches a new level. |
| `events` | A job event starts (rewards up / down) and ends.         |

Get a webhook URL in Discord: channel settings -> Integrations -> Webhooks -> New Webhook -> Copy Webhook URL.
An empty or invalid `webhook-url` turns that webhook off. Every message can be turned off with `enabled: false`
and changed freely. Messages are sent in the background, so the server never waits for Discord.

```yaml
discord:
  enabled: true
  username: "PixelJobs"
  avatar-url: ""
  footer: "PixelJobs"
  jobs:
    webhook-url: "https://discord.com/api/webhooks/..."
    join:
      enabled: true
      color: "#43E97B"
      title: "💼 New worker"
      message: "**%player%** joined the job **%job%** (level %level%)."
    leave:
      enabled: true
      color: "#F7971E"
      title: "👋 Job left"
      message: "**%player%** left the job **%job%** (level %level%)."
    level-up:
      enabled: true
      color: "#FFD200"
      title: "⬆ Level up"
      message: "**%player%** reached **level %level%** in **%job%**!"
      min-level: 1          # only from this level
      every-levels: 1       # only every X levels (5 = 5, 10, 15...)
      max-level-only: false # only when the max level is reached
  events:
    webhook-url: "https://discord.com/api/webhooks/..."
    start-up:
      enabled: true
      color: "#43E97B"
      title: "📈 Job event started!"
      message: "Rewards for **%jobs%** go **UP %change%** (x%multiplier%).\nEnds in **%duration%** - get to work!"
    start-down:
      enabled: true
      color: "#FF416C"
      title: "📉 Job event started!"
      message: "Rewards for **%jobs%** go **DOWN %change%** (x%multiplier%).\nEnds in **%duration%**."
    end:
      enabled: true
      color: "#9AA0A6"
      title: "⏹ Job event ended"
      message: "The job event **%jobs% %change%** has ended - rewards are back to normal."
```

| Message                                     | Placeholders                                                              |
|---------------------------------------------|---------------------------------------------------------------------------|
| `jobs` -> `join`, `leave`                   | `%player%`, `%job%`, `%job_id%`, `%level%`, `%max_level%`                 |
| `jobs` -> `level-up`                        | The same + `%previous_level%`                                             |
| `events` -> `start-up`, `start-down`, `end` | `%jobs%`, `%change%`, `%percent%`, `%multiplier%`, `%duration%`, `%time%` |

Use `**text**` for bold and `\n` for a new line. Names are sent without colour codes and cannot break the message
(Discord formatting in player names is escaped, mentions are disabled).

Leaderboards
------------

`/jobs top` opens a GUI with every job and the total ranking (sum of all levels). Each icon previews the TOP 3
and your position. Clicking a job shows its TOP 10 on a podium with player heads (also offline players).

- **Your position** - always visible, also outside the TOP (e.g. #57), with the player right above you and how many levels you need.
- **Free places** - shown as "this place can be yours!".
- **Switching** - arrows to the previous / next ranking.
- **New leader** - a broadcast when somebody takes #1 (`leaderboard.announce-new-leader`).
- **Into the top** - a broadcast when somebody gets into the TOP 10 of a job (`leaderboard.announce-new-top`,
  `announce-top-places`). Normal level ups are only shown to the player.
- **Places** - every entry of `positions` in `gui/leaderboard-job.yml` is one place (a slot number, e.g. `[ 13, 21, 23 ]`). Add entries to show more players.

```yaml
leaderboard:
  enabled: true
  refresh-interval-seconds: 300
  size: 10
  announce-new-leader: true
  announce-new-top: true
  announce-top-places: 10
```

Example hologram (DecentHolograms, FancyHolograms...):

```yaml
- "&6&lTOP Miners"
- "%pixeljobs_top_miner_1_line%"
- "%pixeljobs_top_miner_2_line%"
- "%pixeljobs_top_miner_3_line%"
```

Anti-Exploit Protection
-----------------------

| Protection           | Option                                                          | Description                                                                                                                                        |
|----------------------|-----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Player placed blocks | `protection.placed-blocks`                                      | Placed blocks give no mining rewards. Saved in the chunks, survives restarts. Planted crops still count when grown.                                |
| Block generators     | `protection.block-generators`                                   | Cobblestone / stone / basalt / obsidian from lava + water count as placed.                                                                         |
| Place - break loops  | `protection.place-break-cooldown-seconds`                       | Builder gets nothing for re-placing blocks it just broke.                                                                                          |
| Spawner mobs         | `protection.spawner-mobs-multiplier`                            | Reward multiplier for spawner mobs (default 0).                                                                                                    |
| Creative             | `protection.ignore-creative`                                    | Creative / spectator players get nothing.                                                                                                          |
| AFK                  | `afk`, `jobs.prevent-*-while-afk`                               | No XP / money while AFK. Being pushed by water or pistons is not activity.                                                                         |
| PvP friends          | `protection.player-kills.friends`                               | ChunkLock friends, same scoreboard team, same party / town / faction / clan / land (PlaceholderAPI).                                               |
| PvP alts             | `protection.player-kills.ignore-same-ip`                        | Victim with the same IP.                                                                                                                           |
| PvP AFK victims      | `protection.player-kills.ignore-afk-victims`                    | AFK victims give nothing.                                                                                                                          |
| Kill trading         | `protection.player-kills.same-victim-cooldown-minutes`          | Same victim again within X minutes.                                                                                                                |
| Bred tames           | `protection.ignore-bred-tames`                                  | Animals born from breeding give nothing for taming.                                                                                                |
| Movement             | `movement.min-straight-ratio`                                   | Circles, pools, AFK machines, vehicles, creative flight, riptide and teleports give nothing.                                                       |
| Explore              | `movement.explore-enabled`                                      | Only newly generated chunks, each pays once.                                                                                                       |
| Archaeology          | `protection.placed-blocks`                                      | Suspicious sand / gravel placed by players gives nothing; every block can be brushed once.                                                         |
| Attacks              | `protection.player-kills`, `protection.spawner-mobs-multiplier` | `melee_attack` / `bow_attack`: armor stands, friends, alts and spawner mobs are handled like kills; damage never counts above the victim's health. |
| Planting             | `protection.place-break-cooldown-seconds`                       | Re-planting where you just broke your own crop gives nothing.                                                                                      |
| Leashing             | -                                                               | The same animal pays once per 10 minutes.                                                                                                          |
| Picking up           | -                                                               | Items thrown by players never count.                                                                                                               |
| Anvil / trades       | -                                                               | Only counted when the levels were paid / the items really arrived.                                                                                 |

GUIs
----

Every GUI has its own file in `plugins/PixelJobs/gui`.

| File                  | Opened with                                   | Description                                                  |
|-----------------------|-----------------------------------------------|--------------------------------------------------------------|
| `jobs.yml`            | `/jobs`                                       | Job selection, player info, sort button, leaderboard button. |
| `levels.yml`          | Click a joined job, `/jobs levels <job>`      | Level progression - one tile per level.                      |
| `leave.yml`           | Right-click a joined job, `/jobs leave <job>` | Leave confirmation.                                          |
| `info.yml`            | Shift + left-click a job, `/jobs info <job>`  | Job information with join / leave button.                    |
| `stats.yml`           | `/jobs stats [player]`                        | Statistics of a player.                                      |
| `leaderboard.yml`     | `/jobs top`                                   | All leaderboards.                                            |
| `leaderboard-job.yml` | `/jobs top <job>`                             | TOP 10 of one job.                                           |

### Sorting

The sort button in `/jobs` changes the order per player (remembered after restarts). Left-click = next mode,
right-click = previous mode.

| Mode                           | Description                                            |
|--------------------------------|--------------------------------------------------------|
| `default`                      | Order of the job files (A-Z).                          |
| `level`                        | Highest level of the player first.                     |
| `total-most` / `total-least`   | Most / fewest players with the job (online + offline). |
| `online-most` / `online-least` | Most / fewest online players with the job.             |
| `joined`                       | Jobs the player has joined first.                      |

### Item Options

Every `item`, `icon`, `item-inactive` and mask material uses the item lookup format.
Each line below is one example of a value you can write there:

```yaml
item: diamond                                       # plain vanilla item
icon: arrow name:"&fNext Page"                      # item with a name
item-inactive: player_head texture:eyJ0ZXh0dXJlcyI6...   # head with a texture (minecraft-heads.com value)
materials:                                          # (mask materials are a list of the same format)
  - player_head head:%player%                       # head of an online player
  - player_head uuid:%uuid%                         # head of any player, also offline
  - diamond amount:3 glow:true model:1001           # amount, glint, custom model data
  - "nexo:arrow_right name:\"<gradient:#55FF55:#00AA00>Next Page</gradient>\""   # custom item
```

| Option             | Description                                    |
|--------------------|------------------------------------------------|
| `name:"..."`       | Display name.                                  |
| `texture:<base64>` | Head texture (value from minecraft-heads.com). |
| `head:<player>`    | Head of an online player.                      |
| `uuid:<uuid>`      | Head of any player, also offline.              |
| `amount:<n>`       | Amount.                                        |
| `glow:true`        | Enchantment glint.                             |
| `model:<n>`        | Custom model data.                             |

### Buttons and Custom Slots

Buttons are placed with **slot numbers**: `slot: 13`, or several at once `slots: [ 10, 11, "19-25" ]`
The jobs area of `jobs.yml`, `leaderboard.yml` and `stats.yml` is
`job-area: slots: [ "19-25", "28-34", "37-43" ]` - jobs fill these slots in this order. A menu has at most 6 rows =
slots **0 - 53**:

```
row 1:   0   1   2   3   4   5   6   7   8
row 2:   9  10  11  12  13  14  15  16  17
row 3:  18  19  20  21  22  23  24  25  26
row 4:  27  28  29  30  31  32  33  34  35
row 5:  36  37  38  39  40  41  42  43  44
row 6:  45  46  47  48  49  50  51  52  53
```

Navigation buttons use arrow heads:
green for pages, orange for "back", red X for close. Every GUI supports `custom-slots`:

```yaml
custom-slots:
  - item: "emerald name:\"&aShop\""
    lore: [ "&7Click to open the shop" ]
    slot: 45
    commands: [ "shop" ]            # run by the player
    console-commands: [ ]           # run by the console, %player% supported
    close: true
```

Text Formatting
---------------

All formats can be mixed in language files, GUIs and jobs - including output copied from web gradient editors.

| Format         | Example                                                                                  |
|----------------|------------------------------------------------------------------------------------------|
| Legacy         | `&a &l &o &n &m &k &r`                                                                   |
| Hex            | `&#FF8800`, `{#FF8800}`, `&x&F&F&8&8&0&0`                                                |
| MiniMessage    | `<red>`, `<#FF8800>`, `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`, `<reset>` |
| Gradient       | `<gradient:#FF0000:#FFFF00>Text</gradient>`                                              |
| Rainbow        | `<rainbow>Text</rainbow>`                                                                |
| Language text  | `{lang:gui.jobs.title}`                                                                  |
| Shortcuts      | `:star:`, `:heart:`... from `text.replacements` in `config.yml`                          |
| PlaceholderAPI | `%vault_eco_balance%`                                                                    |

### Images and Emojis

| Plugin        | Format                                                          |
|---------------|-----------------------------------------------------------------|
| ItemsAdder    | `%img_name%` or `:name:`                                        |
| Nexo / Oraxen | `<glyph:name>` (`<glyph:name:colorable>` keeps the text colour) |

```yaml
title: "%img_offset_-8%%img_jobs_menu%"          # custom GUI background (ItemsAdder)
name: "%img_pickaxe_icon% <gradient:#FFD700:#FF8C00><b>Miner</b></gradient>"
```

Your own shortcuts:

```yaml
text:
  replacements:
    ":money:": "%img_money_icon%"      # ItemsAdder
    ":coin:": "<glyph:coin>"           # Nexo / Oraxen
    ":star:": "★"                      # plain unicode, no resource pack needed
```

Custom Items
------------

Custom items work in GUI icons, job icons, the mask, the `give_item` effect, `items` filters and the
`in_mainhand` / `in_offhand` conditions.

| Plugin                      | Format                                            | Example                     |
|-----------------------------|---------------------------------------------------|-----------------------------|
| ItemsAdder                  | `itemsadder:namespace:id` or `ia:namespace:id`    | `itemsadder:myitems:ruby`   |
| Nexo                        | `nexo:id`                                         | `nexo:gold_trophy`          |
| Oraxen                      | `oraxen:id`                                       | `oraxen:ruby_pickaxe`       |
| MythicCrucible / MythicMobs | `mythiccrucible:id`, `crucible:id` or `mythic:id` | `mythiccrucible:fire_sword` |

Custom items keep their own name and lore unless you set `name` / `lore` in the GUI file.

Placeholders
------------

Requires PlaceholderAPI. `<job>` = job ID (file name), e.g. `miner`. `<n>` = 1, 2, 3...

### Player

| Placeholder                                                | Description                                            |
|------------------------------------------------------------|--------------------------------------------------------|
| `%pixeljobs_jobs_count%`                                   | Number of jobs the player has (alias: `in_jobs`).      |
| `%pixeljobs_limit%`                                        | Max jobs the player can have (alias: `max_jobs`).      |
| `%pixeljobs_free_slots%`                                   | Jobs the player can still join.                        |
| `%pixeljobs_jobs%`                                         | Names of the player's jobs.                            |
| `%pixeljobs_jobs_ids%`                                     | IDs of the player's jobs.                              |
| `%pixeljobs_has_job%`                                      | `true` / `false`.                                      |
| `%pixeljobs_job_<n>%`                                      | Name of the n-th job of the player.                    |
| `%pixeljobs_job_<n>_id\|level\|xp\|required_xp\|progress%` | Details of the n-th job.                               |
| `%pixeljobs_main_job%`                                     | Job with the highest level (also `_id`, `_level`).     |
| `%pixeljobs_total_level%`                                  | Sum of the levels of all joined jobs.                  |
| `%pixeljobs_total_position%`                               | Exact position in the total ranking.                   |
| `%pixeljobs_total_rank%`                                   | Place in the cached TOP of the total ranking (or `-`). |
| `%pixeljobs_is_afk%`                                       | `true` / `false`.                                      |

### Job of the Player

| Placeholder                          | Description                           |
|--------------------------------------|---------------------------------------|
| `%pixeljobs_<job>_level%`            | Level.                                |
| `%pixeljobs_<job>_next_level%`       | Next level.                           |
| `%pixeljobs_<job>_xp%`               | XP in the current level.              |
| `%pixeljobs_<job>_required_xp%`      | XP needed for the next level.         |
| `%pixeljobs_<job>_remaining_xp%`     | XP still missing.                     |
| `%pixeljobs_<job>_progress%`         | Progress in %.                        |
| `%pixeljobs_<job>_progress_bar%`     | Progress bar.                         |
| `%pixeljobs_<job>_total_xp%`         | All XP ever earned in the job.        |
| `%pixeljobs_<job>_active%`           | `true` / `false` (alias: `has`).      |
| `%pixeljobs_<job>_unlocked%`         | `true` / `false`.                     |
| `%pixeljobs_<job>_rank%`             | Place in the TOP list (or `-`).       |
| `%pixeljobs_<job>_position%`         | Exact position, also outside the TOP. |
| `%pixeljobs_<job>_next_bonus_level%` | Next level with a milestone reward.   |

### Job (Global)

| Placeholder                            | Description                                                              |
|----------------------------------------|--------------------------------------------------------------------------|
| `%pixeljobs_<job>_name%`               | Display name.                                                            |
| `%pixeljobs_<job>_max_level%`          | Max level.                                                               |
| `%pixeljobs_<job>_total%`              | Players that have the job (online + offline).                            |
| `%pixeljobs_<job>_online%`             | Online players with the job.                                             |
| `%pixeljobs_<job>_workers%`            | Active workers (online, not AFK).                                        |
| `%pixeljobs_<job>_multiplier%`         | Dynamic reward multiplier, e.g. `1.25`.                                  |
| `%pixeljobs_<job>_multiplier_percent%` | Multiplier in %, e.g. `+25%`.                                            |
| `%pixeljobs_jobs_available%`           | Number of enabled jobs.                                                  |
| `%pixeljobs_<job>_event_multiplier%`   | Multiplier of the running job event for this job (`1` without an event). |
| `%pixeljobs_<job>_event_active%`       | `true` / `false` - a job event runs for this job.                        |

### Job Events

| Placeholder                    | Description                                                                   |
|--------------------------------|-------------------------------------------------------------------------------|
| `%pixeljobs_event_active%`     | `true` / `false`.                                                             |
| `%pixeljobs_event_jobs%`       | Jobs of the running event (`Miner, Farmer` / `all jobs`).                     |
| `%pixeljobs_event_change%`     | `+25%` / `-20%` (coloured).                                                   |
| `%pixeljobs_event_percent%`    | `25` / `-20`.                                                                 |
| `%pixeljobs_event_multiplier%` | `1.25`.                                                                       |
| `%pixeljobs_event_time_left%`  | Time left, e.g. `12m 30s`.                                                    |
| `%pixeljobs_event_next%`       | Time until the next event (empty while one runs or when events are disabled). |

### Leaderboards

| Placeholder                                          | Description                                             |
|------------------------------------------------------|---------------------------------------------------------|
| `%pixeljobs_top_<job>_<rank>_name\|level\|xp\|uuid%` | Player on a place, e.g. `%pixeljobs_top_miner_1_name%`. |
| `%pixeljobs_top_total_<rank>_name\|level\|xp\|uuid%` | Total ranking (sum of all levels).                      |
| `%pixeljobs_top_<job\|total>_<rank>_line%`           | Ready line `1. Steve - Lvl. 50` for holograms.          |
| `%pixeljobs_top_<job\|total>_size%`                  | Players in the ranking.                                 |
| `%pixeljobs_top_<job\|total>_name%`                  | Name of the ranking.                                    |

Database
--------

```yaml
storage:
  type: SQLITE                 # SQLITE or MYSQL
  table-prefix: "pixeljobs_"
  save-interval-seconds: 300
  sqlite:
    file: "data.db"            # inside plugins/PixelJobs/data/
  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: ""
    use-ssl: false
    properties: "useUnicode=true&characterEncoding=utf8&autoReconnect=true"
```

All database files are kept in `plugins/PixelJobs/data/`. Use MySQL / MariaDB to share jobs between servers.
Data is saved every `save-interval-seconds`, on quit and on shutdown.

Languages
---------

Language files are in `plugins/PixelJobs/lang`: `en`, `pl`, `de`, `cs`, `es`, `fr`, `it`. Set the language with
`language:` in `config.yml`. You can create your own file (e.g. `lang/nl.yml`) and set `language: nl` - missing
texts fall back to English.

The prefix can be changed or removed in the language file. Use `%prefix%` anywhere to place it yourself.

Configuration Files
-------------------

| File         | Description                                                                                                        |
|--------------|--------------------------------------------------------------------------------------------------------------------|
| `config.yml` | Language, database, leaderboards, job limit, XP mode, AFK, protection, movement, text shortcuts, placeholder list. |
| `jobs/*.yml` | One file per job. `_example.yml` explains every option.                                                            |
| `gui/*.yml`  | One file per GUI.                                                                                                  |
| `lang/*.yml` | Translations.                                                                                                      |
| `data/`      | Database files.                                                                                                    |

Main options of `config.yml`:

| Option                                    | Default | Description                                                        |
|-------------------------------------------|---------|--------------------------------------------------------------------|
| `language`                                | `en`    | Language file.                                                     |
| `update-checker.enabled`                  | `true`  | Checks for new versions.                                           |
| `disabled-in-worlds`                      | `[ ]`   | Worlds without jobs.                                               |
| `jobs.limit`                              | `3`     | Jobs at once (more with `pixeljobs.limit.<n>`).                    |
| `jobs.starting-level`                     | `1`     | Level every job starts at.                                         |
| `jobs.xp-mode`                            | `RESET` | `RESET` or `CUMULATIVE`.                                           |
| `jobs.prevent-levelling-while-afk`        | `true`  | No XP while AFK.                                                   |
| `jobs.prevent-rewards-while-afk`          | `true`  | No money / effects while AFK.                                      |
| `jobs.reset-on-quit-relocks`              | `false` | `reset-on-quit` locks jobs that are not unlocked by default again. |
| `afk.timeout-seconds`                     | `300`   | Time without activity before a player is AFK.                      |
| `dynamic-rewards.update-interval-seconds` | `10`    | How often active workers are counted.                              |
| `dynamic-rewards.count-afk-players`       | `false` | Count AFK players as workers.                                      |
| `events.enabled`                          | `true`  | Job events (see Job Events).                                       |
| `events.min-online-players`               | `0`     | A random event waits until this many players are online (0 = always). |
| `events.announce.title`                   | `true`  | Title on the screen when an event starts (never when it ends).     |
| `discord.enabled`                         | `true`  | Discord webhooks (see Discord Webhooks).                           |
| `movement.distance-per-trigger`           | `10`    | Blocks per run / swim / glide trigger.                             |
| `movement.min-straight-ratio`             | `0.5`   | Anti-circle protection.                                            |
| `notifications.xp-actionbar`              | `true`  | XP in the action bar.                                              |
| `notifications.money-actionbar`           | `true`  | Money in the action bar.                                           |
| `level-up.*`                              |         | Level up message, title and sound.                                 |

Optional Integrations
---------------------

| Plugin                                                   | Used for                                                                                           |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | **Required** - money rewards and job prices.                                                       |
| PlaceholderAPI                                           | Placeholders in PixelJobs texts and PixelJobs placeholders in other plugins, PvP friend detection. |
| ItemsAdder                                               | Custom items and images (`%img_name%`, `:name:`).                                                  |
| Nexo                                                     | Custom items and glyphs (`<glyph:name>`).                                                          |
| Oraxen                                                   | Custom items and glyphs.                                                                           |
| MythicCrucible / MythicMobs                              | Custom items.                                                                                      |
| ChunkLock                                                | Friends are not counted for slayer rewards.                                                        |

Notes
-----

- XP only applies to jobs a player has joined. Giving XP for a job the player has not joined does nothing and logs a warning.
- Disabled jobs keep the progress of players - enable them again and nothing is lost.
- `/pixeljobs reload` reloads everything: config, languages, GUIs and jobs. Open menus are closed.
