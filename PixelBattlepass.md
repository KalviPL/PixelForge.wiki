PixelBattlepass is a fully configurable battle pass plugin for Paper/Spigot. Players complete daily, weekly and seasonal quests, earn battle pass XP, climb tiers and claim free and premium rewards. Several passes can run at once, new quest weeks unlock during the season, XP boost events start by themselves and every important moment can be sent to Discord - all from YAML files, without writing any code.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelbattlepass.141745/)

## Features

- Multiple passes at once - one file per pass (e.g. a season pass and a summer event pass), each with its own tiers, dates, premium permission and price.
- Automatic seasons - prepare `season2` in advance; it takes over quests, `/bp` and placeholders on its start date.
- Free and premium reward tracks - any number of tiers, free and / or premium rewards on any tier, claimed in the GUI, with `/bp claim` or automatically.
- Premium pass by permission (store / LuckPerms), by admin command (Tebex) or bought in game with Vault money.
- Quest categories - one file per category: daily, weekly, monthly or season-long quests with random rotations, weighted chances and bonus rewards.
- Season weeks - categories unlock on a chosen day of the season (Week 1, Week 2...).
- 42 quest types - blocks, mobs, fishing, crafting, smelting, enchanting, trading, breeding, movement, play time, advancements, raids, chat, commands and more.
- Plugin quests - MythicMobs, NuVotifier / Votifier, mcMMO, AuraSkills, Citizens NPCs, PlaceholderAPI values and `custom` quests driven by commands.
- XP boost events for one category, a few categories or all quests, with chat, title, boss bar and commands.
- Discord webhooks for progress, boost events and seasons.
- 7 editable GUIs: main menu, pass selection, reward track, categories, quests, leaderboard, premium.
- Leaderboards in a GUI and as placeholders for holograms.
- Anti-exploit protection: placed blocks, generators, place-break loops, AFK, creative, spawner mobs, alt accounts, thrown items, spam.
- Text formatting everywhere: legacy colours, hex, MiniMessage, gradients, rainbow, ItemsAdder / Nexo / Oraxen images.
- Interactive help pages - hover a command for its usage and an example, click to write it in the chat; only commands you have permission to use are listed.
- Automatic reloads - settings, messages, GUIs, passes and quests are reloaded as you save the files.
- Auto Config Updater - new options are added to your existing files with their comments; your values, comments and formatting stay.
- Language files: English, Polish, Czech, German, Spanish, French, Italian.
- SQLite and MySQL support.
- PlaceholderAPI support.
- Developer API: `QuestCompleteEvent` and `TierUpEvent`.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur |
| Minecraft versions | 1.19.4 - 26.4 |
| Java | 17 or newer |

## Main Command

- Player command: `/battlepass`
- Aliases: `/bp`, `/pass`, `/battlepas`
- Admin command: `/pixelbattlepass` (aliases: `/pbp`, `/bpadmin`)

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/battlepass [pass]` | `pixelbattlepass.command.menu` | Opens the battle pass. |
| `/battlepass passes` | `pixelbattlepass.command.passes` | Shows every running pass (when more than one runs). |
| `/battlepass rewards [pass]` | `pixelbattlepass.command.rewards` | Opens the reward track. |
| `/battlepass quests [category]` | `pixelbattlepass.command.quests` | Opens the quests. |
| `/battlepass claim [pass]` | `pixelbattlepass.command.claim` | Claims every available reward. |
| `/battlepass top [pass]` | `pixelbattlepass.command.top` | Opens the leaderboard. |
| `/battlepass premium [pass]` | `pixelbattlepass.command.premium` | Opens the premium pass menu. |
| `/battlepass premium [pass] buy` | `pixelbattlepass.command.premium.buy` | Buys the premium pass with money. |
| `/battlepass info` | `pixelbattlepass.command.info` | Shows your progress in the chat. |
| `/battlepass info <player>` | `pixelbattlepass.command.info.others` | Shows the progress of another player. |
| `/battlepass event` | `pixelbattlepass.command.event` | Shows the running boost event. |
| `/battlepass help [page]` (also `/pixelbattlepass help [page]`) | `pixelbattlepass.command.help` | Interactive help with the player commands. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pbp reload` | `pixelbattlepass.admin.reload` | Reloads every file. |
| `/pbp version` | `pixelbattlepass.admin.version` | Shows the plugin version, update status, server software, Minecraft and Java versions. |
| `/pbp xp <give\|take\|set> <player> <pass> <amount>` | `pixelbattlepass.admin.xp` | Changes battle pass XP. |
| `/pbp tier <set\|add> <player> <pass> <tier>` | `pixelbattlepass.admin.tier` | Changes the tier. |
| `/pbp premium <give\|take> <player> <pass>` | `pixelbattlepass.admin.premium` | Gives or takes the premium pass (e.g. from Tebex). |
| `/pbp quest <progress\|complete\|reset> <player> <category:quest> [amount]` | `pixelbattlepass.admin.quest` | Changes quest progress (also for `custom` quests). |
| `/pbp reset <player> <pass\|all>` | `pixelbattlepass.admin.reset` | Resets a player. |
| `/pbp resetall <pass\|all> confirm` | `pixelbattlepass.admin.resetall` | Resets every player. |
| `/pbp info <player>` | `pixelbattlepass.admin.info` | Shows the progress of a player. |
| `/pbp open <player> [main\|rewards\|quests\|top\|premium] [pass]` | `pixelbattlepass.admin.open` | Opens a menu for a player (NPCs). |
| `/pbp refreshtop` | `pixelbattlepass.admin.refreshtop` | Refreshes the leaderboards. |
| `/pbp event start [all\|category,category] [percent] [minutes]` | `pixelbattlepass.admin.event.start` | Starts a boost event. |
| `/pbp event stop` | `pixelbattlepass.admin.event.stop` | Stops the running boost event. |
| `/pbp event info` | `pixelbattlepass.admin.event.info` | Shows the running / next boost event. |
| `/pbp admin help [page]` | `pixelbattlepass.admin.help` | Interactive help with the admin commands. |

## Permissions

### Groups

- `pixelbattlepass.*` — every PixelBattlepass permission.
- `pixelbattlepass.user` — every player command (default: everyone).
- `pixelbattlepass.admin` — every admin command (default: op).
- `pixelbattlepass.command.*` — every `/battlepass` command, also `/battlepass info <player>`.
- `pixelbattlepass.admin.*` — every `/pixelbattlepass` command.

### General

- `pixelbattlepass.command.menu`
- `pixelbattlepass.command.passes`
- `pixelbattlepass.command.rewards`
- `pixelbattlepass.command.quests`
- `pixelbattlepass.command.claim`
- `pixelbattlepass.command.top`
- `pixelbattlepass.command.premium`
- `pixelbattlepass.command.premium.buy`
- `pixelbattlepass.command.info`
- `pixelbattlepass.command.info.others`
- `pixelbattlepass.command.event`
- `pixelbattlepass.command.help`
- `pixelbattlepass.update.notify` — update notification on join.
- `pixelbattlepass.bypass.world` — use `/battlepass` in worlds from `disabled-in-worlds`.

### Admin

- `pixelbattlepass.admin.reload`
- `pixelbattlepass.admin.version`
- `pixelbattlepass.admin.xp`
- `pixelbattlepass.admin.tier`
- `pixelbattlepass.admin.premium`
- `pixelbattlepass.admin.quest`
- `pixelbattlepass.admin.reset`
- `pixelbattlepass.admin.resetall`
- `pixelbattlepass.admin.info`
- `pixelbattlepass.admin.open`
- `pixelbattlepass.admin.refreshtop`
- `pixelbattlepass.admin.help`
- `pixelbattlepass.admin.event`
- `pixelbattlepass.admin.event.start`
- `pixelbattlepass.admin.event.stop`
- `pixelbattlepass.admin.event.info`

### Dynamic Permissions

- `pixelbattlepass.premium.<pass>` — premium pass (the permission is set in the pass file), example: `pixelbattlepass.premium.season1`.
- `pixelbattlepass.multiplier.<percent>` — more quest XP, example: `pixelbattlepass.multiplier.50` = +50%.

## PlaceholderAPI

- Expansion identifier: `pixelbattlepass`
- Placeholder format: `%pixelbattlepass_<placeholder>%`
- Without a pass id the default pass is used (`config.yml -> default-pass`). Every pass placeholder also works as `%pixelbattlepass_<pass>_<placeholder>%`, e.g. `%pixelbattlepass_season1_tier%`.

### Pass

- `%pixelbattlepass_tier%`
- `%pixelbattlepass_next_tier%`
- `%pixelbattlepass_max_tier%`
- `%pixelbattlepass_xp%`
- `%pixelbattlepass_required_xp%`
- `%pixelbattlepass_remaining_xp%`
- `%pixelbattlepass_total_xp%`
- `%pixelbattlepass_max_xp%`
- `%pixelbattlepass_percent%`
- `%pixelbattlepass_progress_bar%`
- `%pixelbattlepass_premium%`
- `%pixelbattlepass_premium_status%`
- `%pixelbattlepass_unclaimed%`
- `%pixelbattlepass_position%`
- `%pixelbattlepass_time_left%`
- `%pixelbattlepass_name%`
- `%pixelbattlepass_id%`
- `%pixelbattlepass_season%`
- `%pixelbattlepass_active%`
- `%pixelbattlepass_premium_price%`
- `%pixelbattlepass_passes_active%`

### Quests

- `%pixelbattlepass_quests_completed_<category>%`
- `%pixelbattlepass_quests_total_<category>%`
- `%pixelbattlepass_reset_<category>%`

Per-quest pattern: `%pixelbattlepass_quest_<category>_<n>_<field>%`

Fields: `name`, `progress`, `required`, `percent`, `completed`, `points`, `bar`, `id`.

Example: `%pixelbattlepass_quest_daily_1_progress%`

### Boost Events

- `%pixelbattlepass_event_active%`
- `%pixelbattlepass_event_categories%`
- `%pixelbattlepass_event_change%`
- `%pixelbattlepass_event_percent%`
- `%pixelbattlepass_event_multiplier%`
- `%pixelbattlepass_event_time_left%`
- `%pixelbattlepass_event_duration%`
- `%pixelbattlepass_event_next%`

### Leaderboards

Patterns:
- `%pixelbattlepass_top_<rank>_<field>%`
- `%pixelbattlepass_top_<pass>_<rank>_<field>%`

Fields: `name`, `tier`, `xp`, `uuid`, `line` (ready text like `1. Steve - Tier 42`, perfect for holograms).

Examples:
- `%pixelbattlepass_top_1_name%`
- `%pixelbattlepass_top_season1_3_line%`

## Quest Types

| Type | Targets | Amount |
|---|---|---|
| `block_break` | block (also ItemsAdder / Nexo / Oraxen blocks) | blocks |
| `block_place` | block | blocks |
| `harvest` | fully grown crop | crops |
| `mob_kill` | entity type | kills |
| `player_kill` | - | kills |
| `damage_dealt` | entity type | damage |
| `death` | damage cause (`fall`, `lava`...) | deaths |
| `shoot` | projectile (`arrow`, `trident`...) | shots |
| `fish` | caught item | items |
| `craft` | item | crafted items |
| `smelt` | item | items taken out |
| `enchant` | item | enchants |
| `consume` | item | items |
| `pickup` | item | items |
| `trade` | result item | trades |
| `anvil` | item | uses |
| `fill_bucket` | bucket | buckets |
| `breed` / `tame` / `shear` / `milk` | entity type | animals |
| `walk` / `swim` / `elytra` | - | blocks |
| `ride` | vehicle / mount | blocks |
| `jump` | - | jumps |
| `play_time` | - | minutes (not AFK) |
| `login` | - | days |
| `chat` | - | messages |
| `command` | command name | uses |
| `gain_exp` / `level_up` | - | XP / levels |
| `advancement` | advancement key | advancements |
| `sleep` / `win_raid` | - | times |
| `mythicmobs_kill` | MythicMobs mob name (option `min-level`) | kills |
| `vote` | vote service name | votes |
| `mcmmo_level_up` | mcMMO skill | levels |
| `auraskills_level_up` | AuraSkills skill | levels |
| `citizens_interact` | NPC id or name | clicks |
| `placeholder` | - (option `placeholder: "%...%"`) | value of the placeholder |
| `custom` | - | `/pbp quest progress` |

Quests of plugins that are not installed are skipped automatically (also in the random rotation). `requires-plugin: [ ItemsAdder, Nexo ]` hides a quest unless one of the plugins is installed.

Any plugin that can run commands can drive a `custom` quest:

```
/pbp quest progress %player% weekly:open_crates 1
```

## Reward Actions

Used by tier rewards, quest `rewards`, category `complete-rewards`, `premium.on-unlock` and `on-complete`.

| Action | Description |
|---|---|
| `[item] <item>` | Gives an item (also `nexo:id`, `itemsadder:ns:id`, `oraxen:id`, `mythiccrucible:id`). |
| `[money] <amount>` | Vault money. |
| `[console] <command>` | Console command (also `[command]` or no prefix). |
| `[player] <command>` | Command run by the player. |
| `[message] <text>` | Chat message to the player. |
| `[broadcast] <text>` | Chat message to everyone. |
| `[title] <title>;<subtitle>;<in>;<stay>;<out>` | Title. |
| `[actionbar] <text>` | Action bar. |
| `[sound] <sound>;<volume>;<pitch>` | Sound. |
| `[exp] <amount>` | Vanilla experience. |
| `[points] <amount>` | Battle pass XP. |
| `[close]` | Closes the menu. |
| `[chance:<percent>] <action>` | Runs the action with a chance. |

## New Season

A new season is prepared in advance and starts by itself - no reload, no reset, no command on the start day:

1. Copy `passes/season1.yml` to `passes/season2.yml`.
2. Set the new `start` / `end`, `season: 2`, `premium.permission: "pixelbattlepass.premium.season2"` and change the rewards.
3. Add the new pass to `pass:` in the quest files: `pass: [ season1, season2 ]`.
4. Save the files - they are reloaded automatically (or `/pbp reload`), any time before the start.

- Until the start `season2` is shown in `/bp passes` with a countdown.
- The player head in the menus shows the season status (`%season_info%`, lang `gui.main.season-info`): time to the end, "Season ended" with the countdown to the next season, or the start of an upcoming season.
- When `season2` starts, quest XP, `/bp` and placeholders without a pass id switch to it.
- Rewards of the ended season can still be claimed in `/bp passes`.

## Boost Events

From time to time the battle pass XP of one category, a few categories or all quests goes up for a while.

- Chat messages, a title (start only), a sound and a boss bar with the time left.
- Boosted categories glow in the GUI, quests show the boosted XP.
- `start-commands` / `end-commands` and a Discord webhook.
- Locked weeks and `excluded` categories never get an event.
- A random event waits for `min-online-players`; `/pbp event start` always works.

```yaml
events:
  enabled: true
  delay-minutes: { min: 60, max: 180 }
  duration-minutes: { min: 15, max: 45 }
  change-percent: { min: 25, max: 100 }
  target-chances:
    one-category: 50
    several-categories: 25
    all-categories: 25
  min-online-players: 0
```

## Discord Webhooks

| Webhook | Messages |
|---|---|
| `progress` | `quest-complete`, `category-complete`, `tier-up`, `pass-complete`, `premium-unlock` |
| `events` | `start-up`, `start-down`, `end` |
| `seasons` | `season-start`, `season-end` (with the TOP 3) |

An empty `webhook-url` turns a webhook off; every message has `enabled: true/false`.

## Anti-Exploit Protection

| Protection | How it works |
|---|---|
| Player placed blocks | Never count for `block_break` (marks are saved in the chunks). |
| Generators | Cobblestone / stone / basalt / obsidian generators count as placed blocks. |
| Place-break loops | Placing where you broke your own block in the last 10 minutes does not count. |
| AFK | AFK players make no progress (except login, vote, placeholder, custom and death). |
| Creative / spectator | No progress. |
| Spawner mobs | Do not count (`quests.count-spawner-mobs`). |
| Alt accounts | `player_kill` ignores victims with the same IP and repeated kills. |
| Thrown items | Picking up items thrown by players does not count. |
| Spam | Chat, commands, beds and NPC clicks have cooldowns. |

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Language, storage, automatic reloads, auto config updater, help, rewards, events, Discord webhooks, protection, text formatting and the placeholder list |
| `passes/<pass>.yml` | One file per pass: dates, tiers, rewards, premium (`_example.yml` explains every option) |
| `quests/<category>.yml` | One file per quest category: `daily`, `weekly`, `week-1` - `week-4`, `goals` (`_example.yml` explains every option) |
| `gui/*.yml` | Editable GUIs: `main`, `passes`, `rewards`, `categories`, `quests`, `leaderboard`, `premium` |
| `lang/<language>.yml` | Language files |
| `data/` | SQLite database |

## Optional Integrations

PixelBattlepass uses soft dependencies. These plugins are supported but not required.

- Vault (money rewards, buying premium)
- PlaceholderAPI
- ItemsAdder
- Nexo
- Oraxen
- MythicMobs
- MythicCrucible
- Votifier / NuVotifier / VotifierPlus
- mcMMO
- AuraSkills
- Citizens

## Notes

- `/bp` is a full alias of `/battlepass`, `/pbp` of `/pixelbattlepass`.
- Use `/pbp premium give {username} season1` in your Tebex package.
- Quest rotations are recalculated after a reload (automatic or `/pbp reload`) - changing a quest file during a day may change today's quests.
- `config.yml`, `lang/`, `gui/`, `passes/` and `quests/` are reloaded a moment after you save them (`auto-reload` in `config.yml`). `/pbp reload` reloads everything by hand. Open battle pass menus are closed, a running boost event keeps running.
- While a file has a YAML error nothing is reloaded automatically - the console shows the error and the last working version stays active.
- Changes in the `storage` section need a server restart.
- After a plugin update, missing options are written into `config.yml`, `gui/*.yml` and `lang/*.yml` with their comments, on start and on `/pbp reload` (`auto-config-updater` in `config.yml`). Existing lines are not changed, pass and quest files are never edited.
- Developer API: listen to `pl.kalvi.pixelBattlepass.api.QuestCompleteEvent` and `TierUpEvent`; `PixelBattlepass.get()` gives access to `passService()`, `quests()` and `passes()`.
