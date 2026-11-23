PixelBattlepass is a fully configurable battle pass plugin for Paper, Purpur and Spigot. Players complete daily,
weekly and seasonal quests, earn battle pass XP, climb tiers and claim free and premium rewards. Run several passes at
once, unlock new quest weeks during the season, start XP boost events and send every important moment to Discord -
all from YAML files, without writing any code.

**Download:** <!-- add the BuiltByBit link here -->

Features
--------

- **Multiple passes at once** - one file per pass (e.g. a season pass and a summer event pass), each with its own
  tiers, dates, premium permission and price.
- **Automatic seasons** - prepare `season2` in advance; it takes over quests, `/bp` and placeholders on its start date.
- **Free and premium reward tracks** - any number of tiers, a free and / or premium reward on any tier (default: free
  every 3 tiers, premium every tier), claimed in the GUI, with `/bp claim` or automatically.
- **Premium pass** - by permission (store / LuckPerms), by admin command (Tebex) or bought in game with Vault money.
  Earlier premium rewards can be claimed right after buying.
- **Quest categories** - one file per category: daily, weekly, monthly or season-long quests, with random rotations
  (everyone gets the same quests), weighted chances and bonus rewards for finishing a whole category.
- **Season weeks** - categories unlock on a chosen day of the season (Week 1, Week 2, ... any number of weeks).
- **42 quest types** - blocks, mobs, fishing, crafting, smelting, enchanting, trading, breeding, movement, play time,
  advancements, raids, chat, commands and more.
- **Plugin quests** - MythicMobs (with mob level), NuVotifier / Votifier, mcMMO, AuraSkills, Citizens NPCs,
  PlaceholderAPI values and `custom` quests driven by commands from any plugin.
- **ItemsAdder / Nexo / Oraxen / MythicCrucible** - custom blocks and items as quest targets and tools, custom items as
  GUI icons and rewards, images (`%img_x%`, `:x:`, `<glyph:x>`) in every text and custom GUI textures in titles.
- **Boost events** - from time to time the XP of one category, a few categories or all quests goes up for a while,
  with chat announcements, a title, a boss bar, commands and admin controls.
- **Discord webhooks** - one webhook for progress (who completed which quest, category, tier, the whole pass, who
  unlocked premium), a separate one for the start and end of boost events and one for the start and end of seasons.
- **7 GUIs** - each in its own file: main menu, pass selection, reward track, categories, quests, leaderboard, premium.
- **Text formatting everywhere** - legacy colours, hex, MiniMessage tags, gradients, rainbow, bold and every other style.
- **Leaderboards** - TOP players of every pass in a GUI and as placeholders for holograms.
- **Anti-exploit protection** - player placed blocks, generators, place-break loops, AFK, creative mode, spawner mobs,
  alt accounts, thrown items and chat spam.
- **PlaceholderAPI** - 40+ placeholders for scoreboards, tab and holograms.
- **SQLite or MySQL** - share the battle pass between servers with MySQL.
- **7 languages** - English, Polish, German, Czech, Spanish, French and Italian.
- **Developer API** - `QuestCompleteEvent` and `TierUpEvent`.

Compatibility
-------------

| Platform | Versions      |
|----------|---------------|
| Paper    | 1.19.4 - 26.3 |
| Purpur   | 1.19.4 - 26.3 |
| Spigot   | 1.19.4 - 26.3 |
| Java     | 17 or newer   |

One jar works on every supported version. Blocks, items and mobs that do not exist on your version are simply never
matched, so the same quest files work everywhere.

Installation
------------

1. Put `PixelBattlepass.jar` into the `plugins` folder.
2. (Optional) Install Vault + an economy plugin (money rewards, premium price), PlaceholderAPI, ItemsAdder, Nexo,
   Oraxen, MythicMobs / MythicCrucible, NuVotifier, mcMMO, AuraSkills or Citizens.
3. Start the server. All files are created in `plugins/PixelBattlepass`.
4. Set your season dates in `passes/season1.yml`, your time zone in `config.yml` and edit the quests.
5. Run `/pixelbattlepass reload`.

> PixelBattlepass never overwrites files that already exist. To get the newest default `lang`, `gui`, `passes` or
> `quests` files after an update, delete the folder (or file) and restart. Missing texts and GUI options are always
> taken from the built-in defaults, so old files keep working.

Commands
--------

### Player Commands

| Command                              | Permission                           | Description                                                          |
|--------------------------------------|--------------------------------------|----------------------------------------------------------------------|
| `/battlepass [pass]`                 | `pixelbattlepass.command.menu`       | Opens the main menu (of the default pass or of the given pass).      |
| `/battlepass passes`                 | `pixelbattlepass.command.passes`     | Every pass the player can see.                                       |
| `/battlepass rewards [pass]`         | `pixelbattlepass.command.rewards`    | Reward track. Aliases: `nagrody`, `tiers`.                           |
| `/battlepass quests [category]`      | `pixelbattlepass.command.quests`     | Quest categories, or the quests of one category. Alias: `zadania`.   |
| `/battlepass claim [pass]`           | `pixelbattlepass.command.claim`      | Claims every available reward. Alias: `odbierz`.                     |
| `/battlepass top [pass]`             | `pixelbattlepass.command.top`        | Leaderboard GUI. Aliases: `leaderboard`, `lb`, `ranking`.            |
| `/battlepass premium [pass] [buy]`   | `pixelbattlepass.command.premium`    | Premium menu; `buy` buys premium with money.                         |
| `/battlepass info [player]`          | `pixelbattlepass.command.info`       | Progress in the chat. Another player: `pixelbattlepass.command.info.others`. |
| `/battlepass event`                  | `pixelbattlepass.command.event`      | The running boost event (or when the next one starts).               |
| `/battlepass help`                   | `pixelbattlepass.command.help`       | Shows only the commands you can use.                                 |

`/battlepass` aliases: `/bp`, `/pass`, `/battlepas`, `/przepustka`.

### Admin Commands

Aliases: `/pbp`, `/bpadmin`. The word `admin` is optional (`/pbp admin xp ...` = `/pbp xp ...`).
Most commands work for offline players too.

| Command                                                         | Permission                         | Description                                                                 |
|-----------------------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------|
| `/pbp reload`                                                   | `pixelbattlepass.admin.reload`     | Reloads config, languages, GUIs, passes and quests.                         |
| `/pbp version`                                                  | `pixelbattlepass.admin.version`    | Plugin version and update status.                                           |
| `/pbp xp <give\|take\|set> <player> <pass> <amount>`            | `pixelbattlepass.admin.xp`         | Changes battle pass XP (tier rewards run for online players).               |
| `/pbp tier <set\|add> <player> <pass> <tier>`                   | `pixelbattlepass.admin.tier`       | Sets the tier (claimed rewards above the new tier become claimable again).  |
| `/pbp premium <give\|take> <player> <pass>`                     | `pixelbattlepass.admin.premium`    | Gives / takes premium - use it in your Tebex / store packages.              |
| `/pbp quest <progress\|complete\|reset> <player> <category:quest> [amount]` | `pixelbattlepass.admin.quest` | Quest progress (also for `custom` quests from other plugins).        |
| `/pbp reset <player> <pass\|all>`                               | `pixelbattlepass.admin.reset`      | Resets XP, premium, rewards and the quests of the pass.                     |
| `/pbp resetall <pass\|all> confirm`                             | `pixelbattlepass.admin.resetall`   | Resets every player (new season).                                           |
| `/pbp info <player>`                                            | `pixelbattlepass.admin.info`       | Progress of a player in every pass.                                         |
| `/pbp open <player> [main\|rewards\|quests\|top\|premium] [pass]` | `pixelbattlepass.admin.open`     | Opens a menu for a player - for NPCs and menus of other plugins.            |
| `/pbp refreshtop`                                               | `pixelbattlepass.admin.refreshtop` | Refreshes the leaderboards now.                                             |
| `/pbp event start [all\|category,category] [percent] [minutes]` | `pixelbattlepass.admin.event.start`| Starts a boost event. Without arguments = a random event from `config.yml`. |
| `/pbp event stop`                                               | `pixelbattlepass.admin.event.stop` | Ends the running event.                                                     |
| `/pbp event info`                                               | `pixelbattlepass.admin.event.info` | The running event / time to the next one.                                   |
| `/pbp help`                                                     | `pixelbattlepass.admin.help`       | Admin help.                                                                 |

Permissions
-----------

### Groups

| Permission                 | Default  | Description                                                      |
|----------------------------|----------|------------------------------------------------------------------|
| `pixelbattlepass.*`        | op       | Every permission.                                                |
| `pixelbattlepass.user`     | everyone | All player commands.                                             |
| `pixelbattlepass.admin`    | op       | All admin commands.                                              |
| `pixelbattlepass.command.*`| op       | Every player command, also `/bp info <player>`.                  |
| `pixelbattlepass.admin.*`  | op       | Every admin command.                                             |
| `pixelbattlepass.admin.event` | op    | All boost event commands (`event.start`, `event.stop`, `event.info`). |

### Other Permissions

| Permission                              | Description                                                                         |
|-----------------------------------------|-------------------------------------------------------------------------------------|
| `pixelbattlepass.premium.<pass>`        | Premium of a pass, e.g. `pixelbattlepass.premium.season1` (changeable in the pass file). |
| `pixelbattlepass.multiplier.<percent>`  | More battle pass XP, e.g. `pixelbattlepass.multiplier.50` = +50%. The highest counts. |
| `pixelbattlepass.command.premium.buy`   | Buy premium with money (default: everyone).                                         |
| `pixelbattlepass.command.info.others`   | `/bp info <player>` (default: op).                                                  |
| `pixelbattlepass.bypass.world`          | Open the battle pass in `disabled-in-worlds` (default: op).                         |
| `pixelbattlepass.update.notify`         | Update notification on join (default: op).                                          |

A pass (`permission:`), a quest category (`category.permission`) and a quest (`permission:`) can also need their own
permission.

Files
-----

```
plugins/PixelBattlepass/
├── config.yml                 settings, events, Discord webhooks, text formatting, placeholder list
├── passes/
│   ├── season1.yml            default pass: 50 tiers, a free reward every 3 tiers, a premium reward every tier
│   └── _example.yml           every pass option explained (not loaded)
├── quests/                    one file = one category (sub folders allowed)
│   ├── daily.yml              5 random daily quests (+ Votifier, MythicMobs)
│   ├── weekly.yml             weekly challenges: 4 random quests every week (+ Votifier, MythicMobs, mcMMO, AuraSkills...)
│   ├── week-1.yml             season week 1 - the basics (unlock-day 1, + a Citizens NPC quest)
│   ├── week-2.yml             season week 2 - the Nether (unlock-day 8)
│   ├── week-3.yml             season week 3 - the Ocean (unlock-day 15)
│   ├── week-4.yml             season week 4 - the End (unlock-day 22, + MythicMobs)
│   ├── goals.yml              season goals: big one-time goals (+ MythicMobs, PlaceholderAPI, a premium-only quest)
│   └── _example.yml           every quest option and type explained (not loaded)
├── gui/
│   ├── main.yml  passes.yml  rewards.yml  categories.yml  quests.yml  leaderboard.yml  premium.yml
├── lang/
│   ├── en.yml  pl.yml  de.yml  cs.yml  es.yml  fr.yml  it.yml
└── data/                      SQLite database
```

Passes
------

Every file in `passes/` is one pass; the file name is its id. Several passes can run at the same time.

```yaml
enabled: true
name: "<gradient:#FFB347:#FF5F6D><b>Season 1</b></gradient>"
icon: "nether_star"
season: 1                      # change it for a new season: quests with reset: NEVER start from 0
start: "2026-11-01"            # yyyy-MM-dd or yyyy-MM-dd HH:mm ("" = no limit)
end: "2027-02-28 23:59"
permission: ""                 # "" = everyone
max-tier: 50
tier-xp: "1100 + %tier% * 12"  # XP of ONE tier, formula with %tier%

premium:
  permission: "pixelbattlepass.premium.season1"
  price: 50000                 # Vault money, 0 = not for sale in game
  on-unlock:
    - "[message] &aThanks for supporting the server!"

on-complete:                   # when the last tier is reached
  - "[console] lp user %player% permission set title.champion"

tiers:
  1:
    free:
      item: "iron_ingot amount:8"
      rewards:
        - "[item] iron_ingot amount:8"
    premium:
      item: "nexo:ruby_sword"
      name: "<gradient:#FF416C:#FF4B2B>Ruby Sword</gradient>"
      lore: [ "&7A custom Nexo item" ]
      rewards:
        - "[item] nexo:ruby_sword"
  10:
    xp: 2000                   # own XP for this tier
    item: "beacon"             # own icon of the tier indicator
    premium:
      item: "tripwire_hook amount:3"
      name: "&e3x Crate Key"
      rewards:
        - "[console] crate key give %player% battlepass 3"
```

- Before `start` and after `end` quests give no XP. Reached rewards can still be claimed after the end.
- Reward names are optional - without `name` the GUI shows e.g. "8x Iron Ingot", translated through `lang -> names`.
- Premium players can claim the premium rewards of every tier they already reached.

#### Enchanted items, books, potions and custom items

The `item` icon and the `[item]` reward accept these options (also on `nexo:` / `itemsadder:` / `oraxen:` /
`mythiccrucible:` items). The reward icon in the GUI shows the enchantments and effects
(`gui/rewards.yml -> reward.show-enchantments`).

| Option                                    | Example                                              |
|-------------------------------------------|------------------------------------------------------|
| `enchant:<enchantment>:<level>`           | `diamond_sword enchant:sharpness:5 enchant:looting:3` |
| `enchants:<e>:<lvl>,<e>:<lvl>`            | `netherite_pickaxe enchants:efficiency:5,fortune:3`   |
| enchanted book (stored enchantments)      | `enchanted_book enchant:mending:1`                    |
| `potion:<effect>:<level>:<seconds>`       | `potion potion:strength:2:180 potion:speed:2:180` (`-1` = infinite) |
| `potion-type:<type>`                      | `splash_potion potion-type:strong_healing` (vanilla potion) |
| `color:#RRGGBB`                           | potion / leather armour colour                        |
| `unbreakable:true`                        | unbreakable item                                      |
| `lore:"line 1\|line 2"`                    | lore of the given item                                |
| custom items                              | `itemsadder:myitems:ruby_sword enchant:sharpness:5`, `nexo:mana_potion amount:3` |

```yaml
  16:
    premium:
      item: "enchanted_book enchant:mending:1"
      rewards:
        - "[item] enchanted_book enchant:mending:1"
  23:
    premium:
      item: "potion potion:strength:2:180 potion:speed:2:180 color:#FF5555 amount:2"
      name: "&cWarrior Potion"
      rewards:
        - "[item] potion potion:strength:2:180 potion:speed:2:180 color:#FF5555 amount:2 name:\"&cWarrior Potion\""
```

### Reward Actions

Used by tier rewards, quest `rewards`, category `complete-rewards`, `premium.on-unlock` and `on-complete`.
Placeholders: `%player%`, `%uuid%`, `%pass%`, `%tier%` and every PlaceholderAPI placeholder.

| Action                                 | Description                                                                          |
|----------------------------------------|--------------------------------------------------------------------------------------|
| `[item] <item>`                        | Gives an item - any item lookup, also `nexo:id`, `itemsadder:ns:id`, `oraxen:id`, `mythiccrucible:id`. |
| `[money] <amount>`                     | Vault money.                                                                         |
| `[console] <command>`                  | Console command (also `[command]` or no prefix at all).                              |
| `[player] <command>`                   | Command run by the player.                                                           |
| `[message] <text>`                     | Chat message to the player (`\n` = new line).                                        |
| `[broadcast] <text>`                   | Chat message to everyone.                                                            |
| `[title] <title>;<subtitle>;<in>;<stay>;<out>` | Title (times in ticks, optional).                                            |
| `[actionbar] <text>`                   | Action bar.                                                                          |
| `[sound] <sound>;<volume>;<pitch>`     | Sound.                                                                               |
| `[exp] <amount>`                       | Vanilla experience points.                                                           |
| `[points] <amount>`                    | Battle pass XP.                                                                      |
| `[close]`                              | Closes the menu.                                                                     |
| `[chance:<percent>] <action>`          | Runs the action with a chance, e.g. `[chance:10] [item] diamond`.                    |

Items that do not fit into the inventory are dropped at the player's feet (`rewards.drop-if-inventory-full`).

Quests
------

Every file in `quests/` (sub folders allowed) is one **category**. The file name is the category id.

```yaml
category:
  name: "{lang:categories.daily.name}"
  description: [ "{lang:categories.daily.description}" ]
  item: "clock"
  slot: 11                          # slot in gui/categories.yml, 0 - 53 (optional)
  reset: DAILY                      # DAILY, WEEKLY, MONTHLY, NEVER (= season)
  amount: 5                         # random quests at once (0 = all)
  pass: [ season1, season2 ]        # XP goes to the pass that runs now ([ ] = every running pass)
  unlock-day: 1                     # day of the pass when it unlocks
  premium: false                    # premium-only category
  permission: ""
  requires-plugin: [ ]             # e.g. [ ItemsAdder, Nexo ] - at least one must be installed
  complete-rewards:                 # every active quest done
    - "[points] 250"

quests:
  mine_ores:
    type: block_break
    targets: [ "*_ore", "!copper_ore", "itemsadder:myitems:ruby_ore", "nexo:ruby_ore" ]
    amount: 32
    points: 200
    item: "iron_ore"
    tools: [ "*_pickaxe" ]
    worlds: [ "world" ]
    weight: 1                       # chance in the random selection
    premium: false
    rewards:
      - "[chance:10] [item] diamond"
```

- **Resets** happen at `time.reset-time` in `time.timezone` (`config.yml`); weekly ones on `time.week-start`.
  Progress is stored per period, so nothing has to run at midnight and restarts never break it.
- **Random quests** (`amount`) are the same for every player (and on every server with MySQL).
  Change `time.rotation-seed` to get a different selection.
- **Weekly challenges vs season weeks** - `weekly.yml` gives 4 new random quests every week of the whole season and
  unfinished ones expire; `week-1` ... `week-4` are fixed quest sets that unlock once and stay until the season ends.
- **Season weeks** - `week-1` ... `week-4` unlock on day 1, 8, 15 and 22. Add as many weeks as you want: copy a
  week file to `week-5.yml`, `week-6.yml`, `week-7.yml` ... and change its quests - that is all. A `week-<number>` file
  gets automatically:
  - the name and description "Week 5" (lang `categories.week`, `%week%` / `%day%`; your own text: a
    `categories.week-5` section in the lang file or `name` / `description` in the quest file),
  - `unlock-day` = 1 + (week - 1) * 7 (week 5 = day 29, week 6 = day 36 ...; set `unlock-day` to change it),
  - a place in `/bp quests`: without a `slot` (or with a slot already taken by another week) it gets the next free
    place of `gui/categories.yml` - week 5-7 next to week 4, week 8-14 in the row below.
  Files are sorted by number, so `week-10` comes after `week-9`. A locked week shows **when it unlocks** (day, date and countdown) in its lore; a click
  sends the same in the chat (`category-locked`). When it unlocks, online players get a chat message and a sound
  (`config.yml -> quests.announce-unlock`, `quests.unlock-sound`, lang `category-unlocked`) - once, also after a restart.
- **Names** - quests without `name` get an automatic, translated name from `lang -> quest-types`
  ("Break 32 ores", "Wykop 32: rudy"...). Target names come from `lang -> names`.
- **Targets** - `*` is a wildcard (`*_log`, `diamond_*`), `!` excludes, an empty list = everything.

### Quest Types

| Type                  | Targets                                   | Amount            |
|-----------------------|-------------------------------------------|-------------------|
| `block_break`         | block (also ItemsAdder / Nexo / Oraxen blocks) | blocks       |
| `block_place`         | block                                     | blocks            |
| `harvest`             | fully grown crop                          | crops             |
| `mob_kill`            | entity type                               | kills             |
| `player_kill`         | -                                         | kills             |
| `damage_dealt`        | entity type                               | damage            |
| `death`               | damage cause (`fall`, `lava`...)          | deaths            |
| `shoot`               | projectile (`arrow`, `trident`...)        | shots             |
| `fish`                | caught item                               | items             |
| `craft`               | item                                      | crafted items     |
| `smelt`               | item                                      | items taken out   |
| `enchant`             | item                                      | enchants          |
| `consume`             | item                                      | items             |
| `pickup`              | item                                      | items             |
| `trade`               | result item                               | trades            |
| `anvil`               | item                                      | uses              |
| `fill_bucket`         | bucket (`water_bucket`, `milk_bucket`...) | buckets           |
| `breed` / `tame` / `shear` / `milk` | entity type                 | animals           |
| `walk` / `swim` / `elytra` | -                                    | blocks            |
| `ride`                | vehicle / mount (`horse`, `boat`...)      | blocks            |
| `jump`                | -                                         | jumps             |
| `play_time`           | -                                         | minutes (not AFK) |
| `login`               | -                                         | days              |
| `chat`                | -                                         | messages          |
| `command`             | command name (`warp`, `spawn`...)         | uses              |
| `gain_exp` / `level_up` | -                                       | XP / levels       |
| `advancement`         | advancement key (`story/mine_diamond`)    | advancements      |
| `sleep` / `win_raid`  | -                                         | times             |
| `mythicmobs_kill`     | MythicMobs internal mob name (option `min-level`) | kills     |
| `vote`                | vote service name                         | votes             |
| `mcmmo_level_up`      | mcMMO skill                               | levels            |
| `auraskills_level_up` | AuraSkills skill                          | levels            |
| `citizens_interact`   | NPC id or name                            | clicks            |
| `placeholder`         | - (option `placeholder: "%...%"`)         | value of the placeholder |
| `custom`              | -                                         | `/pbp quest progress` |

Plugin quest types (MythicMobs, Votifier, mcMMO, AuraSkills, Citizens, PlaceholderAPI) are normal quest types - put
them into any category file next to vanilla quests. Quests of plugins that are not installed are skipped automatically
(also in the random daily / weekly selection). `requires-plugin: [ ItemsAdder, Nexo, Oraxen ]` hides a quest unless at
least one of the listed plugins is installed.

### XP Balance

The default files are balanced for the default 17 week season (`passes/season1.yml`, 50 tiers, 70 300 XP):

| Source                  | XP                                                  |
|-------------------------|-----------------------------------------------------|
| Daily quests            | 5 x ~76 XP + 100 XP bonus = ~480 XP a day           |
| Weekly quests           | 4 x ~320 XP + 300 XP bonus = ~1 580 XP a week       |
| Week 1 - 4              | ~1 450 XP + 500 XP bonus each = ~7 850 XP once      |
| Season goals            | ~10 000 XP once (+ plugin and premium quests)       |

Playing every day completes the pass after ~12 weeks; playing every second day reaches ~tier 35-40.
To make the pass faster or slower change only `tier-xp` in the pass file.

### MythicMobs

`mythicmobs_kill` is a normal quest type - put it into any quest file (daily, weekly, season, your own category).
The default `daily.yml`, `weekly.yml`, `week-4.yml` and `goals.yml` contain examples; without MythicMobs they are skipped
automatically (also in the random rotation).

```yaml
quests:
  skeleton_king:
    type: mythicmobs_kill
    targets: [ SkeletonKing ]          # internal names from plugins/MythicMobs/Mobs
    min-level: 5                       # only mobs with at least this level
    tools: [ "mythiccrucible:KingsSword" ]   # only with this MythicCrucible weapon
    amount: 1
    points: 800
```

### Connecting Any Plugin

`custom` quests only progress through a command, so any plugin that can run commands can drive a quest:

```
/pbp quest progress %player% weekly:open_crates 1
```

New Season
----------

A new season is prepared in advance and starts by itself - no reload, no reset, no command on the start day:

1. Copy `passes/season1.yml` to `passes/season2.yml`.
2. Set the new `start` / `end`, `season: 2`, `premium.permission: "pixelbattlepass.premium.season2"` (otherwise season 1
   premium players get season 2 premium for free) and change the rewards.
3. Add the new pass to `pass:` in the quest files: `pass: [ season1, season2 ]`.
4. `/pbp reload` (any time before the start).

What happens:

- Until the start `season2` is shown in `/bp passes` with a countdown; quests still give XP to `season1`.
- The main menu (`/bp`) shows the season status in the lore of the player head (`%season_info%`, lang
  `gui.main.season-info`): time to the end while it runs; after the end **"Season ended"** with
  the rewards still to claim and the countdown to the next season. Between two seasons `/bp` keeps showing the ended
  season, so players can claim its rewards before the new one starts.
- When `season2` starts, quest XP goes to `season2`, `/bp` and placeholders without a pass id switch
  to `season2` (also when `default-pass` is still `season1`).
- The Discord `seasons` webhook announces the end of `season1` (with the TOP 3 and the start of the next season) and
  the start of `season2` - also when the server was offline at that moment (sent once, after the next start).
- Week quests and season goals (`reset: NEVER`) start from 0 and `unlock-day` counts from the start of `season2`.
- Every pass keeps its own XP, tiers, claimed rewards, premium and leaderboard. Rewards of `season1` can still be
  claimed in `/bp passes` after it ended.
- If both seasons overlap, quests give XP to both while they both run.

Rewards & Premium
-----------------

- Rewards are claimed by clicking them in `/bp rewards`, with **Claim all** or `/bp claim`.
  `rewards.auto-claim: true` gives them right away.
- Premium comes from the permission in the pass file, `/pbp premium give <player> <pass>` or the in-game purchase
  (`premium.price` + Vault). Use the command in your Tebex package: `pbp premium give {username} season1`.
- `pixelbattlepass.multiplier.<percent>` gives ranks more XP from quests.

Boost Events
------------

From time to time an **XP boost event** starts: the battle pass XP of **one category**, **a few categories** or
**all quests** goes up by a random percent for a random time (same system as the job events of PixelJobs and the
market events of PixelMarket).

While an event runs:

- every player gets a chat message, a title (only at the start, `events.announce.title: true/false`) and a sound,
- a boss bar shows the categories, the boost and the time left,
- boosted categories glow in the GUI and quests show the boosted XP,
- `start-commands` / `end-commands` run (e.g. a server-wide announcement plugin),
- the Discord `events` webhook announces the start and the end.

**Locked weeks never get an event.** Only categories that are active right now can be boosted: a week that is not
unlocked yet (e.g. `week-3` before day 15), a category without a running season and the `excluded` categories are
skipped - also by an "all categories" event (a week that unlocks while it runs is not boosted). `/pbp event start week-3`
on a locked week is refused (`event-category-locked`).

With fewer than `min-online-players` players online a random event does not start: it waits and starts as soon as
enough players are online (`/pbp event start` always works).

```yaml
events:
  enabled: true
  delay-minutes: { min: 60, max: 180 }
  duration-minutes: { min: 15, max: 45 }
  change-percent: { min: 25, max: 100 }
  increase-chance: 100            # 100 = only boosts
  target-chances:
    one-category: 50
    several-categories: 25
    all-categories: 25
  excluded: [ ]
  min-online-players: 0           # a random event needs at least this many players online (0 = always)
  affect-points: true             # quest XP
  affect-progress: false          # quest progress (1 block counts as 1.5...)
  announce:
    chat-start: true
    chat-end: true
    title: true                   # title at the START of an event (never at the end)
    sound: "ui.toast.challenge_complete"
```

Admins: `/pbp event start [all|daily,weekly] [percent] [minutes]`, `/pbp event stop`, `/pbp event info`.

Discord Webhooks
----------------

Three **separate** webhooks in `config.yml -> discord`:

| Webhook    | Messages                                                                                          |
|------------|---------------------------------------------------------------------------------------------------|
| `progress` | `quest-complete` (who completed which quest), `category-complete`, `tier-up` (who unlocked which tier), `pass-complete`, `premium-unlock` |
| `events`   | `start-up`, `start-down`, `end` - a boost event starts / ends                                     |
| `seasons`  | `season-start`, `season-end` (with the TOP 3 and the start of the next season) - a season starts / ends |

- An empty or invalid `webhook-url` turns that webhook off; every message has `enabled: true/false`.
- `title`, `message`, `color` and `thumbnail` (e.g. the player's head) are free to change. `**bold**`, `\n` = new line.
- `quest-complete` can be limited to some categories (`categories`) and to bigger quests (`min-points`).
- `tier-up` can be limited with `min-tier` and `every-tiers` (e.g. only every 5 tiers).
- Messages are sent in the background with Discord rate limits respected - the server never waits for Discord.

GUIs
----

Every GUI has its own file in `gui/` with `rows`, `title`, `mask`, buttons (`item`, `name`, `lore`, `slot` / `slots`,
`enabled`) and `custom-slots` (your own buttons with player / console commands).

Buttons are placed with **slot numbers** - `slot: 13` or several at once `slots: [ 10, 11, "19-25" ]`
A menu has at most 6 rows = slots **0 - 53**:

```
row 1:   0   1   2   3   4   5   6   7   8
row 2:   9  10  11  12  13  14  15  16  17
row 3:  18  19  20  21  22  23  24  25  26
row 4:  27  28  29  30  31  32  33  34  35
row 5:  36  37  38  39  40  41  42  43  44
row 6:  45  46  47  48  49  50  51  52  53
```

| File              | Menu                                                                                   |
|-------------------|----------------------------------------------------------------------------------------|
| `main.yml`        | Main menu: progress + season status / countdown (player head), rewards, quests, leaderboard, premium, claim all, event, passes. |
| `passes.yml`      | Pass selection (active / upcoming / ended).                                            |
| `rewards.yml`     | Reward track - pattern with `f` (free), `t` (tier) and `p` (premium) slots, paged.     |
| `categories.yml`  | Quest categories with progress, reset timers and unlock countdowns.                    |
| `quests.yml`      | Quests with progress bars, boosted XP and icons per quest type.                        |
| `leaderboard.yml` | TOP 10 players with heads.                                                              |
| `premium.yml`     | Premium information, buy button or a link to your store.                               |

Texts in GUI files are `{lang:path}` tokens, so one GUI file works in every language.

### Custom GUI Textures

Resource pack images work in titles and every text:

```yaml
# ItemsAdder
title: "&f%img_offset_-8%%img_battlepass_menu%"
# Nexo / Oraxen
title: "<white><glyph:shift_-8><glyph:battlepass_menu>"
mask:
  materials: [ "air" ]          # let the texture show through
```

Custom items can be used as icons everywhere: `item: "itemsadder:mypack:bp_button"`, `item: "nexo:bp_arrow"`.

Text Formatting
---------------

Every message, GUI text, reward and quest name supports:

| Format                                          | Example                                          |
|-------------------------------------------------|--------------------------------------------------|
| Legacy colours / styles                         | `&a`, `&l` (bold), `&o`, `&n`, `&m`, `&k`, `&r`  |
| Hex                                             | `&#FF8800`, `{#FF8800}`, `&x&F&F&8&8&0&0`        |
| MiniMessage                                     | `<red>`, `<#FF8800>`, `<bold>` / `<b>`, `<italic>`, `<underlined>`, `<strikethrough>`, `<reset>` |
| Gradients                                       | `<gradient:#FF0000:#FFFF00>Text</gradient>` (2+ colours) |
| Rainbow                                         | `<rainbow>Text</rainbow>`                        |
| New line (chat)                                 | `<newline>`                                      |
| ItemsAdder images                               | `%img_name%`, `:name:`                           |
| Nexo / Oraxen glyphs                            | `<glyph:name>`                                   |
| Own shortcuts                                   | `config.yml -> text.replacements` (`:xp:` -> `✦`) |
| PlaceholderAPI                                  | any placeholder                                  |

Output of web gradient generators (e.g. Birdflop) can be pasted directly.

Custom Items
------------

| Plugin          | Format                                       |
|-----------------|----------------------------------------------|
| ItemsAdder      | `itemsadder:namespace:id` (or `ia:namespace:id`) |
| Nexo            | `nexo:id`                                    |
| Oraxen          | `oraxen:id`                                  |
| MythicCrucible  | `mythiccrucible:id` (or `crucible:id`, `mythic:id`) |

They work as GUI icons, reward icons, `[item]` rewards, quest `targets` (blocks and items) and `tools`.
Vanilla items support `name:"..."`, `amount:<n>`, `glow:true`, `model:<custom model data>`,
`player_head texture:<base64>`, `head:<player>` and `uuid:<uuid>`, and every item also `enchant:`, `potion:`,
`potion-type:`, `color:`, `unbreakable:` and `lore:` (see [Enchanted items, books, potions and custom items](#enchanted-items-books-potions-and-custom-items)).

Placeholders
------------

Without `<pass>` the default pass (`config.yml -> default-pass`) is used. Every pass placeholder also works as
`%pixelbattlepass_<pass>_<placeholder>%`, e.g. `%pixelbattlepass_season1_tier%`.

### Pass

| Placeholder                              | Description                                   |
|------------------------------------------|-----------------------------------------------|
| `%pixelbattlepass_tier%`                 | Current tier.                                 |
| `%pixelbattlepass_next_tier%`            | Next tier.                                    |
| `%pixelbattlepass_max_tier%`             | Number of tiers.                              |
| `%pixelbattlepass_xp%`                   | XP inside the current tier.                   |
| `%pixelbattlepass_required_xp%`          | XP of the next tier.                          |
| `%pixelbattlepass_remaining_xp%`         | XP missing to the next tier.                  |
| `%pixelbattlepass_total_xp%`             | All XP in the pass.                           |
| `%pixelbattlepass_max_xp%`               | XP of the last tier.                          |
| `%pixelbattlepass_percent%`              | Progress of the tier in %.                    |
| `%pixelbattlepass_progress_bar%`         | Progress bar (`config.yml -> progress-bar`).  |
| `%pixelbattlepass_premium%`              | `true` / `false`.                             |
| `%pixelbattlepass_premium_status%`       | Coloured text (Premium / Free).               |
| `%pixelbattlepass_unclaimed%`            | Rewards waiting to be claimed.                |
| `%pixelbattlepass_position%`             | Place in the leaderboard.                     |
| `%pixelbattlepass_time_left%`            | Time until the end of the pass.               |
| `%pixelbattlepass_name%` / `_id` / `_season` / `_active` / `_premium_price` | Pass information. |
| `%pixelbattlepass_passes_active%`        | Number of running passes.                     |

### Quests

| Placeholder                                                     | Description                              |
|-----------------------------------------------------------------|------------------------------------------|
| `%pixelbattlepass_quests_completed_<category>%`                 | Completed quests of the category.        |
| `%pixelbattlepass_quests_total_<category>%`                     | Active quests of the category.           |
| `%pixelbattlepass_reset_<category>%`                            | Time until the category resets.          |
| `%pixelbattlepass_quest_<category>_<n>_<field>%`                | n-th active quest; field = `name`, `progress`, `required`, `percent`, `completed`, `points`, `bar`, `id`. |

### Boost Events

| Placeholder                              | Description                               |
|------------------------------------------|-------------------------------------------|
| `%pixelbattlepass_event_active%`         | `true` / `false`.                         |
| `%pixelbattlepass_event_categories%`     | Boosted categories.                       |
| `%pixelbattlepass_event_change%`         | `+50%`.                                   |
| `%pixelbattlepass_event_percent%`        | `50`.                                     |
| `%pixelbattlepass_event_multiplier%`     | `1.5`.                                    |
| `%pixelbattlepass_event_time_left%`      | Time left.                                |
| `%pixelbattlepass_event_duration%`       | Duration of the event.                    |
| `%pixelbattlepass_event_next%`           | Time until the next event.                |

### Leaderboards

| Placeholder                                          | Description                                          |
|------------------------------------------------------|------------------------------------------------------|
| `%pixelbattlepass_top_<rank>_<field>%`               | Default pass; field = `name`, `tier`, `xp`, `uuid`, `line`. |
| `%pixelbattlepass_top_<pass>_<rank>_<field>%`        | Chosen pass.                                         |

`line` is a ready text (`1. Steve - Tier 42`, `lang -> words.top-line`) - perfect for holograms:

```yaml
- "&6&lTOP Battle Pass"
- "%pixelbattlepass_top_1_line%"
- "%pixelbattlepass_top_2_line%"
- "%pixelbattlepass_top_3_line%"
```

Anti-Exploit Protection
-----------------------

| Protection                 | How it works                                                                         |
|----------------------------|--------------------------------------------------------------------------------------|
| Player placed blocks       | Never count for `block_break` (marks are saved in the chunks, pistons move them).    |
| Generators                 | Cobblestone / stone / basalt / obsidian generators count as placed blocks.           |
| Place-break loops          | Placing where you broke your own block in the last 10 minutes does not count.        |
| AFK                        | AFK players make no progress (except login, vote, placeholder, custom and death).    |
| Creative / spectator       | No progress.                                                                         |
| Spawner mobs               | Do not count (`quests.count-spawner-mobs`).                                          |
| Alt accounts               | `player_kill` ignores victims with the same IP and repeated kills of one victim.     |
| Thrown items               | Picking up items thrown by players does not count.                                   |
| Spam                       | Chat (3 s), commands (1 s), beds (5 min), NPC clicks (configurable) have cooldowns.  |
| Teleports                  | Movement quests ignore teleports, flying in creative and moving while AFK.           |
| Logins                     | `login` counts once per day.                                                         |

Database
--------

```yaml
storage:
  type: SQLITE        # or MYSQL
  table-prefix: "pixelbattlepass_"
  save-interval-seconds: 300
```

Tables: `pixelbattlepass_passes` (XP, premium, claimed rewards) and `pixelbattlepass_quests` (progress per period).
Use MySQL to share progress between servers. Only changed rows are saved; everything runs on its own thread.

Languages
---------

`language:` in `config.yml` - `en`, `pl`, `de`, `cs`, `es`, `fr`, `it`. Create your own (e.g. `lang/nl.yml`) and set
`language: nl`. Missing keys always fall back to the built-in file.

Developer API
-------------

```java
@EventHandler
public void onQuest(pl.kalvi.pixelBattlepass.api.QuestCompleteEvent event) {
    event.getPlayer(); event.getQuest().key(); event.getPoints();
}

@EventHandler
public void onTier(pl.kalvi.pixelBattlepass.api.TierUpEvent event) {
    event.getPlayer(); event.getPass().id(); event.getPreviousTier(); event.getTier();
}
```

`PixelBattlepass.get()` gives access to `passService()` (XP, premium, rewards), `quests()` and `passes()`.

Optional Integrations
---------------------

| Plugin                  | Used for                                                       |
|-------------------------|----------------------------------------------------------------|
| Vault + economy plugin  | `[money]` rewards, buying premium.                             |
| PlaceholderAPI          | Placeholders in texts, `%pixelbattlepass_...%`, `placeholder` quests. |
| ItemsAdder              | Custom items / blocks, `%img_x%` and `:x:` images.             |
| Nexo / Oraxen           | Custom items / blocks, `<glyph:x>` images.                     |
| MythicMobs / MythicCrucible | `mythicmobs_kill` quests, Crucible items.                  |
| NuVotifier / Votifier   | `vote` quests.                                                 |
| mcMMO                   | `mcmmo_level_up` quests.                                       |
| AuraSkills              | `auraskills_level_up` quests.                                  |
| Citizens                | `citizens_interact` quests, `/pbp open` for NPCs.              |

Notes
-----

- New season: see [New Season](#new-season) - the next pass takes over by itself on its start date.
- Quest rotations are recalculated after `/pbp reload` - changing a quest file during a day may change today's quests.
- `/pbp reload` reloads everything; a running boost event keeps running.
