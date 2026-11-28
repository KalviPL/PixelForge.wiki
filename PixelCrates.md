PixelCrates is a fully configurable crates plugin for Paper/Spigot. Players open crates with virtual or physical keys and win items, commands, money, XP, potion effects or keys of other crates. Every crate and every opening animation is a single YAML file - edit the defaults or create your own without writing any code. Crates can be normal blocks or models from ItemsAdder, Oraxen, Nexo or MythicCrucible, with holograms and particles and no hologram plugin needed.

**Download:** BuiltByBit (link will be added after the release)

## Features

- One file per crate in `crates/` (`_example.yml` explains every option).
- Virtual keys (database) and physical keys (items recognised by a hidden tag).
- Crate looks: any block, or a model from ItemsAdder / Oraxen / Nexo / MythicCrucible (or any vanilla item / custom model data / item model) with spin / float animations and an invisible hitbox. Crates keep the direction they face.
- Holograms without a hologram plugin - text displays with animated texts and a rotating preview of the rewards.
- 23 ready opening animations: 13 GUI animations, 9 world animations above the crate and instant.
- Your own animations - copy a file in `animations/`, or build one frame by frame.
- 16 animated hologram texts (wave, rainbow, shine, fade, glitch, bounce, blink, typewriter, marquee, own frames).
- Rewards: items with enchantments, books, potions, colours, flags, heads and custom model data; custom items from ItemsAdder, Nexo, Oraxen, MythicCrucible, MMOItems, eco and ExecutableItems; any item of any plugin with `/pixelcrates additem`.
- Reward actions: console / player commands, messages, broadcasts, titles, action bars, sounds, money, XP, levels, potion effects and keys.
- Rarities with broadcasts, fireworks, sounds and Discord webhooks.
- Win limits and permissions per reward, milestones for the 10th, 50th... opening.
- Mass opening, cooldowns, pay-to-open, key transfers and crate items (pouches).
- Editable GUIs (crates menu and preview) with masks, pages and custom buttons.
- Text formatting everywhere: legacy colours, hex, MiniMessage, gradients, rainbow, ItemsAdder / Nexo / Oraxen images.
- Language files: English, Polish, Czech, German, Spanish, French, Italian.
- SQLite and MySQL support.
- PlaceholderAPI support.
- Developer API: `CrateOpenEvent` (cancellable) and `CrateRewardEvent`.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.3 |
| Java | 17 or newer |

## Main Command

- Player command: `/crates` (aliases: `/crate`, `/skrzynie`, `/skrzynki`)
- Keys command: `/keys` (aliases: `/klucze`, `/cratekeys`)
- Admin command: `/pixelcrates` (aliases: `/pcrates`, `/pc`, `/cratesadmin`)

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/crates` | `pixelcrates.command.menu` | Opens the crates menu. |
| `/keys [player]` | `pixelcrates.command.keys` | Shows your keys (`.others` for other players). |
| `/crates keys [player]` | `pixelcrates.command.keys` | Same as `/keys`. |
| `/crates preview <crate>` | `pixelcrates.command.preview` | Shows the rewards of a crate. |
| `/crates open <crate>` | `pixelcrates.command.open` | Opens a crate with a virtual key (also from the menu). |
| `/crates massopen <crate>` | `pixelcrates.command.massopen` | Opens every virtual key at once. |
| `/crates transfer <player> <crate> [amount]` | `pixelcrates.command.transfer` | Sends your virtual keys to another player. |
| `/crates help` | `pixelcrates.command.help` | Shows help. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/pixelcrates reload` | `pixelcrates.admin.reload` | Reloads every file. |
| `/pixelcrates version` | `pixelcrates.admin.version` | Shows the plugin version. |
| `/pixelcrates list` | `pixelcrates.admin.list` | Lists every crate. |
| `/pixelcrates give <player\|all> <crate> [amount] [virtual\|physical]` | `pixelcrates.admin.give` | Gives keys. |
| `/pixelcrates giveall <crate> [amount] [virtual\|physical]` | `pixelcrates.admin.giveall` | Gives keys to everyone online. |
| `/pixelcrates take <player> <crate> [amount]` | `pixelcrates.admin.take` | Takes virtual keys. |
| `/pixelcrates setkeys <player> <crate> <amount>` | `pixelcrates.admin.setkeys` | Sets virtual keys. |
| `/pixelcrates keys <player>` | `pixelcrates.admin.keys` | Shows the keys of a player (also offline). |
| `/pixelcrates set <crate>` | `pixelcrates.admin.set` | Turns the block you look at into a crate. |
| `/pixelcrates remove` | `pixelcrates.admin.remove` | Removes the crate you look at (also sneak + break). |
| `/pixelcrates locations [crate]` | `pixelcrates.admin.locations` | Lists placed crates. |
| `/pixelcrates open <player> <crate> [nokey]` | `pixelcrates.admin.open` | Opens a crate for a player. |
| `/pixelcrates preview <player> <crate>` | `pixelcrates.admin.preview` | Opens the preview for a player (NPCs, menus). |
| `/pixelcrates givecrate <player\|all> <crate> [amount]` | `pixelcrates.admin.givecrate` | Gives the crate as an item (pouch). |
| `/pixelcrates additem <crate> [weight] [rarity]` | `pixelcrates.admin.additem` | Adds the held item (any plugin) as a reward. |
| `/pixelcrates create <crate>` | `pixelcrates.admin.create` | Creates a new crate file from a template. |
| `/pixelcrates test <crate> [animation]` | `pixelcrates.admin.test` | Plays an animation without keys and rewards. |
| `/pixelcrates resetstats <player> [crate]` | `pixelcrates.admin.resetstats` | Resets openings and win limits. |
| `/pixelcrates animations` | `pixelcrates.admin.animations` | Lists the animations. |
| `/pixelcrates help` | `pixelcrates.admin.help` | Shows admin help. |

## Permissions

### Groups

- `pixelcrates.*` — every PixelCrates permission.
- `pixelcrates.user` — every player command (default: everyone).
- `pixelcrates.admin` — every admin command (default: op).
- `pixelcrates.command.*` — every `/crates` command, also `/keys <player>`.
- `pixelcrates.admin.*` — every `/pixelcrates` command.

### General

- `pixelcrates.command.menu`
- `pixelcrates.command.keys`
- `pixelcrates.command.keys.others`
- `pixelcrates.command.preview`
- `pixelcrates.command.open`
- `pixelcrates.command.massopen`
- `pixelcrates.command.transfer`
- `pixelcrates.command.help`
- `pixelcrates.bypass.cooldown` — no crate cooldowns.
- `pixelcrates.update.notify` — update notification on join.

### Admin

- `pixelcrates.admin.help`
- `pixelcrates.admin.reload`
- `pixelcrates.admin.version`
- `pixelcrates.admin.list`
- `pixelcrates.admin.give`
- `pixelcrates.admin.giveall`
- `pixelcrates.admin.take`
- `pixelcrates.admin.setkeys`
- `pixelcrates.admin.keys`
- `pixelcrates.admin.set`
- `pixelcrates.admin.remove`
- `pixelcrates.admin.locations`
- `pixelcrates.admin.open`
- `pixelcrates.admin.preview`
- `pixelcrates.admin.givecrate`
- `pixelcrates.admin.additem`
- `pixelcrates.admin.create`
- `pixelcrates.admin.test`
- `pixelcrates.admin.resetstats`
- `pixelcrates.admin.animations`

### Dynamic Permissions

- Any permission written in a crate file (`permission: pixelcrates.open.vip`) or a reward (`permission` / `exclude-permission`).

## PlaceholderAPI

- Expansion identifier: `pixelcrates`
- Placeholder format: `%pixelcrates_<placeholder>%`
- `<crate>` = crate id (file name in `crates/`), e.g. `legendary`.

### Keys

- `%pixelcrates_keys_<crate>%`
- `%pixelcrates_keys_total%`
- `%pixelcrates_physical_keys_<crate>%`

### Openings

- `%pixelcrates_opened_<crate>%`
- `%pixelcrates_opened_total%`
- `%pixelcrates_milestone_<crate>%`
- `%pixelcrates_next_milestone_<crate>%`
- `%pixelcrates_cooldown_<crate>%`

### Crates

- `%pixelcrates_name_<crate>%`
- `%pixelcrates_rewards_<crate>%`
- `%pixelcrates_crates%`

## Animations

Every file in `animations/` is one opening animation; the file name is its id (`animation: csgo` in a crate file). Test any of them with `/pixelcrates test <crate> <animation>`.

| Type | Animations |
|---|---|
| GUI | `csgo`, `vertical`, `wheel`, `roulette`, `mystery`, `flash`, `snake`, `vortex`, `reels`, `twin`, `elimination`, `lottery`, `sweep` |
| World (items above the crate) | `rise`, `spiral`, `orbit`, `halo`, `tornado`, `carousel`, `fountain`, `pulse`, `meteor` |
| None | `instant` |

GUI modes: `SCROLL`, `SHUFFLE`, `PICK`, `FRAMES`, `REELS`, `ELIMINATE`.
World modes: `RISE`, `ORBIT`, `CAROUSEL`, `FOUNTAIN`, `PULSE`, `METEOR`.

### Hologram Texts

`animations/hologram-text.yml` holds animated texts used as `{anim:<name>}` in hologram lines.

Types: `FRAMES`, `RAINBOW`, `WAVE`, `BLINK`, `TYPEWRITER`, `SCROLL`, `SHINE`, `FADE`, `GLITCH`, `BOUNCE`.

Ready texts: `legendary-title`, `epic-title`, `rare-title`, `rainbow-title`, `shine-legendary`, `shine-epic`, `fade-rare`, `fade-key`, `glitch-mystery`, `click-blink`, `preview-blink`, `open-me`, `ticker`, `arrows`, `sparkle`, `bounce-click`.

## Crate Appearance

```yaml
appearance:
  type: MODEL                      # BLOCK or MODEL
  block: keep                      # BLOCK: the block set by /pixelcrates set (keep = keep the block)
  model:
    item: "itemsadder:mypack:legendary_crate"   # or nexo:id, oraxen:id, mythiccrucible:id, a vanilla item
    scale: 1.0
    offset-y: 0.5
    rotation: 0                    # extra turn from the direction of the crate
    display: NONE                  # NONE, FIXED, GROUND, HEAD, GUI
    animation: FLOAT               # NONE, SPIN, FLOAT, SPIN_FLOAT
  hitbox-block: barrier            # none = invisible interaction hitbox
```

## Reward Actions

Lines in `commands` / `player-commands` / `open-commands` may start with an action:

| Action | Description |
|---|---|
| `[console] <command>` | Console command (default for `commands`). |
| `[player] <command>` | Command run by the player. |
| `[message] <text>` | Chat message to the player. |
| `[broadcast] <text>` | Chat message to everyone. |
| `[actionbar] <text>` | Action bar. |
| `[title] <title>;<subtitle>` | Title. |
| `[sound] <sound>:<volume>:<pitch>` | Sound. |

Other reward options: `items`, `xp`, `xp-levels`, `money`, `effects`, `keys`, `title`, `subtitle`, `sound`, `permission`, `exclude-permission`, `max-wins`.

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Language, storage, clicks, keys, holograms, particles, rarities, Discord, text formatting, placeholders and permissions |
| `crates/<crate>.yml` | One file per crate: `common`, `rare`, `legendary`, `mystery-pouch` (`_example.yml` explains every option) |
| `animations/<animation>.yml` | Opening animations |
| `animations/hologram-text.yml` | Animated hologram texts |
| `gui/crates.yml` | Crates menu (`/crates`) |
| `gui/preview.yml` | Rewards preview |
| `lang/<language>.yml` | Language files |
| `data/` | Database, placed crates (`locations.yml`) and the openings log |

## Optional Integrations

PixelCrates uses soft dependencies. These plugins are supported but not required.

- Vault (money rewards, pay-to-open)
- PlaceholderAPI
- ItemsAdder
- Nexo
- Oraxen
- MythicMobs / MythicCrucible
- MMOItems
- eco (EcoItems, Talismans...)
- ExecutableItems

## Notes

- Left click on a crate = preview, right click = open, shift + right click = open every key (configurable in `config.yml -> crates.clicks`).
- Crates keep the direction of the block they are set on; blocks without a direction face the admin who used `/pixelcrates set`.
- Rewards of a running animation are always given - also when the player closes the GUI, quits or the server stops.
- New default animations are added to `animations/` with updates; animations you delete stay deleted (`animations/.installed`).
