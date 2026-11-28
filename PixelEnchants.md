PixelEnchants is a custom enchantments plugin for Paper/Spigot with 695 ready enchantments in 6 rarity groups, enchantment books with success / destroy rates, magic dust, scrolls, armor sets, souls and enchanter / tinkerer / alchemist GUIs. Every enchantment is a YAML file built from triggers, effects and conditions, so you can edit the defaults or create your own without writing any code.

**Download:** BuiltByBit (link will be added after the release)

## Features

- 695 enchantments in 6 rarity groups (Common, Uncommon, Rare, Epic, Legendary, Mythic) for swords, axes, maces, bows, crossbows, tridents, armor, elytra, shields, pickaxes, shovels, hoes, shears and fishing rods.
- Create your own enchantments in YAML: 19 triggers, 45 effects, 40 conditions and math expressions (`enchants/_example.yml` documents everything).
- Books with success / destroy rates, applied by drag & drop; identical books combine into the next level.
- Magic dust, secret dust, white / holy white / black / transmog scrolls, slot increasers and randomization scrolls.
- StatTrak, MobTrak and FishTrak counters in the lore.
- Holy white scroll (the item is kept on death), transmog (enchantment count in the name), soulbound items.
- Armor sets with full set bonuses (`armor-sets.yml`).
- Souls: soul trackers collect souls for kills, enchantments can cost souls, `/withdrawsouls` into soul gems.
- Enchanter (books or mystery books for XP / Vault money / PlayerPoints + shop items), tinkerer and alchemist GUIs.
- Enchanting table support with weight and minimum XP cost per enchantment.
- Villager trades, loot chests and mob drops with custom books and items.
- mcMMO, Factions (FactionsUUID, SaberFactions) and PlaceholderAPI conditions, faction-aware effects.
- Anvil merging keeps custom enchantments.
- Editable GUIs with custom items and images.
- Text formatting everywhere: legacy colours, hex, MiniMessage, gradients, rainbow, ItemsAdder / Nexo / Oraxen images.
- Language files: English, Polish, Czech, German, Spanish, French, Italian (optional translations of every enchantment).
- No database - everything is stored on the items.
- PlaceholderAPI support.
- Developer API: `EnchantApplyEvent` and `EnchantTriggerEvent`.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur |
| Minecraft versions | 1.19.4 - 26.3 |
| Java | 17 or newer |

## Main Command

- Player command: `/enchants`
- Aliases: `/ce`, `/customenchants`, `/pe`, `/enchanty`, `/zaklecia`
- Shop commands: `/enchanter`, `/tinkerer` (`/tinker`), `/alchemist` (`/alchemy`), `/withdrawsouls` (`/souls`)
- Admin command: `/pixelenchants` (aliases: `/pen`, `/peadmin`, `/pea`)

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/enchants` | `pixelenchants.command.menu` | Opens the main menu. |
| `/enchants list [group]` | `pixelenchants.command.list` | Shows every enchantment. |
| `/enchants info [enchant]` | `pixelenchants.command.info` | Shows details of an enchantment / of the held item. |
| `/enchants item` | `pixelenchants.command.item` | Shows the enchantments of the held item (GUI). |
| `/enchants help` | `pixelenchants.command.help` | Shows help. |
| `/enchanter` | `pixelenchants.command.enchanter` | Buys random enchantment books. |
| `/tinkerer` | `pixelenchants.command.tinkerer` | Trades unwanted books and enchanted items. |
| `/alchemist` | `pixelenchants.command.alchemist` | Combines books and dust. |
| `/withdrawsouls <amount\|all>` | `pixelenchants.command.withdrawsouls` | Takes souls of the held item out into a soul gem. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelenchants admin give <player> <enchant> [level] [success] [destroy] [amount]` | `pixelenchants.admin.give` | Gives an enchantment book. |
| `/pixelenchants admin randombook <player> <group\|any> [amount]` | `pixelenchants.admin.randombook` | Gives random books. |
| `/pixelenchants admin giveitem <player> <item> [options] [amount]` | `pixelenchants.admin.giveitem` | Gives dust, scrolls, StatTrak, FishTrak, souls or mystery books. |
| `/pixelenchants admin giveset <player> <set> [helmet\|chestplate\|leggings\|boots\|all]` | `pixelenchants.admin.giveset` | Gives armor set pieces. |
| `/pixelenchants admin enchant <enchant> [level] [player]` | `pixelenchants.admin.enchant` | Adds an enchantment to the held item without chances. |
| `/pixelenchants admin unenchant <enchant\|all> [player]` | `pixelenchants.admin.unenchant` | Removes enchantments from the held item. |
| `/pixelenchants admin info <enchant>` | `pixelenchants.admin.info` | Shows an enchantment. |
| `/pixelenchants admin list [group]` | `pixelenchants.admin.list` | Lists every enchantment in the chat. |
| `/pixelenchants admin open <player\|all> <main\|enchanter\|tinkerer\|alchemist\|list\|item> [group]` | `pixelenchants.admin.open` | Opens a menu for a player (NPCs). |
| `/pixelenchants admin refresh [player\|all]` | `pixelenchants.admin.refresh` | Rebuilds the lore of enchanted items. |
| `/pixelenchants admin reload` | `pixelenchants.admin.reload` | Reloads every file. |
| `/pixelenchants version` | `pixelenchants.admin.version` | Shows the plugin, server software, Minecraft and Java versions. |
| `/pixelenchants help` | `pixelenchants.admin.help` | Shows admin help. |

## Permissions

### Groups

- `pixelenchants.*` — every PixelEnchants permission.
- `pixelenchants.user` — every player command and applying books / dust / scrolls (default: everyone).
- `pixelenchants.admin` — every admin command (default: op).
- `pixelenchants.command.*` — every `/enchants` command.
- `pixelenchants.admin.*` — every `/pixelenchants` command.

### General

- `pixelenchants.command.menu`
- `pixelenchants.command.list`
- `pixelenchants.command.info`
- `pixelenchants.command.item`
- `pixelenchants.command.enchanter`
- `pixelenchants.command.tinkerer`
- `pixelenchants.command.alchemist`
- `pixelenchants.command.withdrawsouls`
- `pixelenchants.command.help`
- `pixelenchants.apply` — apply books, dust and scrolls by drag & drop.
- `pixelenchants.enchanter.*` — buy books of every group in the enchanter.
- `pixelenchants.update.notify` — update notification on join.
- `pixelenchants.bypass.world` — use PixelEnchants in worlds from `disabled-in-worlds`.
- `pixelenchants.bypass.disabled-commands` — use player commands turned off in `commands.disabled`.

### Admin

- `pixelenchants.admin.give`
- `pixelenchants.admin.randombook`
- `pixelenchants.admin.giveitem`
- `pixelenchants.admin.giveset`
- `pixelenchants.admin.enchant`
- `pixelenchants.admin.enchant.unsafe` — `/pixelenchants admin enchant` also on items the enchantment does not fit.
- `pixelenchants.admin.unenchant`
- `pixelenchants.admin.info`
- `pixelenchants.admin.list`
- `pixelenchants.admin.open` (`.main`, `.enchanter`, `.tinkerer`, `.alchemist`, `.list`, `.item`)
- `pixelenchants.admin.refresh`
- `pixelenchants.admin.reload`
- `pixelenchants.admin.version`
- `pixelenchants.admin.help`

### Dynamic Permissions

- `pixelenchants.enchanter.<group>` — buy books of one group in the enchanter, example: `pixelenchants.enchanter.legendary`.

## PlaceholderAPI

- Expansion identifier: `pixelenchants`
- Placeholder format: `%pixelenchants_<placeholder>%`
- `<id>` = enchantment id (e.g. `lifesteal`), `<group>` = group id (e.g. `epic`).

### Global

- `%pixelenchants_total%`
- `%pixelenchants_groups%`
- `%pixelenchants_total_<group>%`

Group pattern: `%pixelenchants_group_<group>_<field>%` — fields: `name`, `color`, `count`, `enchanter_cost`, `enchanter_money`.

Enchantment pattern: `%pixelenchants_enchant_<id>_<field>%` — fields: `name`, `description`, `max_level`, `group`, `applies`, `triggers`.

### Held Item

- `%pixelenchants_held_count%`
- `%pixelenchants_held_list%`
- `%pixelenchants_held_slots%`
- `%pixelenchants_held_slots_free%`
- `%pixelenchants_held_protected%`
- `%pixelenchants_held_holy%`
- `%pixelenchants_held_stattrak%`
- `%pixelenchants_held_kills%`
- `%pixelenchants_held_player_kills%`
- `%pixelenchants_held_mob_kills%`
- `%pixelenchants_held_mobtrak%`
- `%pixelenchants_held_mobtrak_kills%`
- `%pixelenchants_held_fishtrak%`
- `%pixelenchants_held_fish%`
- `%pixelenchants_held_souls%`
- `%pixelenchants_held_level_<id>%`
- `%pixelenchants_held_has_<id>%`

### Worn / Held Items

- `%pixelenchants_souls%`
- `%pixelenchants_set%`
- `%pixelenchants_set_id%`
- `%pixelenchants_active_count%`
- `%pixelenchants_armor_count%`
- `%pixelenchants_level_<id>%`
- `%pixelenchants_has_<id>%`
- `%pixelenchants_cooldown_<id>%`

## Enchantment Files

Every file in `enchants/` holds the enchantments of one item type:

`axes`, `boots`, `bows`, `chestplates`, `crossbows`, `elytra`, `fishing`, `helmets`, `hoes`, `leggings`, `maces`, `pickaxes`, `shields`, `shovels`, `swords`, `tools`, `tridents`, `universal`.

`enchants/_example.yml` explains every trigger, effect, condition and option and is not loaded.

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Settings, rarity groups, items (books, dust, scrolls), lore, enchanter, text formatting, placeholders and permissions |
| `enchants/*.yml` | Enchantments, one file per item type |
| `armor-sets.yml` | Armor sets and their bonuses |
| `villager-trades.yml` | Books and items sold by villagers and wandering traders |
| `loot.yml` | Extra items in loot chests per loot table |
| `mob-drops.yml` | Item drops per mob type, random books from mobs and fishing |
| `gui/*.yml` | Editable GUIs: `main`, `enchanter`, `groups`, `list`, `tinkerer`, `alchemist`, `item` |
| `lang/<language>.yml` | Language files |

## Optional Integrations

PixelEnchants uses soft dependencies. These plugins are supported but not required.

- Vault
- PlaceholderAPI
- ItemsAdder
- Nexo
- Oraxen
- MythicMobs
- MythicCrucible
- PlayerPoints
- mcMMO
- Factions (FactionsUUID, SaberFactions)

## Notes

- `/ce` and `/pe` are full aliases of `/enchants`.
- Images like `:coin:` from other plugins (e.g. the CMI currency symbol with ItemsAdder) are shown in GUIs when the ItemsAdder font image exists.
- The bundled enchantments are generated by `tools/generate_enchants.py` (development only - server owners edit the YAML files).
- Build: `mvn clean package` -> `target/PixelEnchants-1.0.0.jar`.
