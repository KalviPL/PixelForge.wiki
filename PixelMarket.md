PixelMarket is an all-in-one economy plugin: a server shop with dynamic prices, a player Auction House, buy orders, player vaults, safe player-to-player trades and duplication-proof cheques. Every menu is fully configurable, and custom items from ItemsAdder, Nexo, Oraxen, MMOItems and MythicCrucible are supported everywhere.

**Download:** [BuiltByBit](https://builtbybit.com/resources/pixelmarket.141343/)

Features
--------

- **Server Shop** (`/shop`) - categories, buy & sell, a Sell chest, Sell Hand, quick stack buying and an amount menu.
- **Dynamic prices** - popular items get more expensive, unpopular ones get cheaper, always between `min-price` and `max-price`.
- **Market events** - from time to time the prices of an item, a category or the whole shop go up or down for a while, with chat announcements, a start title (on / off), a boss bar and a minimum of online players.
- **Auction House** (`/ah`) - list items, sorting, item category filter, search, collection bin, listing fees, sales tax and per-rank limits.
- **Buy Orders** (`/orders`) - players order items for a price, others deliver them and get paid instantly. Sorting and an item category filter.
- **Vaults** (`/vault`) - numbered storage chests players can buy, with fixed, increasing or multiplied prices.
- **Trades** (`/trade`) - a safe two-sided trade window with money, a countdown and a blacklist.
- **Cheques** (`/cheque`) - turn money into an item. Every cheque is stored in the database, so copied or edited cheques are worthless.
- **Custom items** - ItemsAdder, Nexo, Oraxen, MMOItems and MythicCrucible items can be sold, ordered, traded and used as GUI icons.
- **Enchanted books & potions in the shop** - `enchantments:` and `potion:` options for shop items.
- **Fully configurable GUIs** - every button, slot, title, sound and click action can be changed, including invisible buttons for custom GUI textures.
- **Number shortcuts** - players can type `5k`, `2.5m`, `1b` or `5.000.000` on signs, in chat and in commands.
- **Discord webhooks** - purchases, sales, listings, orders, trades and cheques posted to your Discord.
- **Transaction history** - `/pixelmarket history` for players and admins.
- **SQLite or MySQL / MariaDB** storage.
- **7 languages** included: English, Polish, German, Spanish, French, Czech and Italian.
- **Folia support.**

Compatibility
-------------

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.x |
| Java | 17 or newer |
| Required | [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin (EssentialsX, CMI, XConomy, TheNewEconomy, ...) |

Items, enchantments and potions that do not exist on your Minecraft version (for example `MACE` on 1.19.4) are skipped automatically, so one configuration works on every version.

Installation
------------

1. Install **Vault** and an economy plugin.
2. Put `PixelMarket.jar` into the `plugins` folder.
3. Start the server. All configuration files are created in `plugins/PixelMarket/`.
4. Edit the files and run `/pixelmarket reload`.

> Vault is required - PixelMarket does not start without it.

> PixelMarket never overwrites files that already exist. After an update, new options from the default files can be copied over manually, or the file can be deleted so a fresh one is generated.

Commands
--------

### Player Commands

All player commands are given to everyone by default (permission group `pixelmarket.user`).

| Command | Permission | Description |
| --- | --- | --- |
| `/pixelmarket help` | `pixelmarket.help` | Shows the list of commands. Aliases: `/pmarket`, `/pxm`. |
| `/pixelmarket version` | `pixelmarket.version` | Shows the plugin version. |
| `/pixelmarket history [page]` | `pixelmarket.history` | Shows your own transactions. |
| `/shop` | `pixelmarket.shop` | Opens the main shop menu. |
| `/shop <category>` | `pixelmarket.shop.category.<id>` | Opens a category directly, e.g. `/shop ores`. |
| `/shop sellhand` | `pixelmarket.shop.sellhand` | Sells the item stack in your main hand. |
| `/shop sellall` | `pixelmarket.shop.sellall` | Sells every item from your inventory that the shop buys. |
| `/shop help` | `pixelmarket.shop.help` | Shows the shop help. |
| `/ah` | `pixelmarket.ah` | Opens the Auction House. Aliases: `/auction`, `/auctionhouse`. |
| `/ah sell` | `pixelmarket.ah.sell` | Lists the item in your hand: price and amount on a sign (or in chat), then the number of days in a menu. |
| `/ah sell <price> [days] [amount]` | `pixelmarket.ah.sell` | Lists the item in your hand directly, without the sign and the menu. |
| `/ah my` | `pixelmarket.ah.my` | Shows your active listings. |
| `/ah collect` | `pixelmarket.ah.collect` | Opens the collection bin (expired and cancelled items). |
| `/ah search <text>` | `pixelmarket.ah.search` | Searches listings by item name. |
| `/ah help` | `pixelmarket.ah.help` | Shows the Auction House help. |
| `/orders` | `pixelmarket.orders` | Browses buy orders and delivers items to them. Alias: `/order`. |
| `/orders create` | `pixelmarket.orders.create` | Creates a new buy order. |
| `/orders my` | `pixelmarket.orders.my` | Shows your orders. |
| `/orders collect` | `pixelmarket.orders.collect` | Picks up items delivered to your orders. |
| `/orders help` | `pixelmarket.orders.help` | Shows the orders help. |
| `/vault` | `pixelmarket.vault` | Opens the list of your vaults. Alias: `/vaults`. |
| `/vault <number>` | `pixelmarket.vault` | Opens a vault directly. |
| `/vault buy` | `pixelmarket.vault.buy` | Buys the next vault. |
| `/vault help` | `pixelmarket.vault.help` | Shows the vault help. |
| `/trade <player>` | `pixelmarket.trade` | Sends a trade request to a nearby player. |
| `/trade accept [player]` | `pixelmarket.trade` | Accepts a trade request. |
| `/trade deny [player]` | `pixelmarket.trade` | Denies a trade request. |
| `/trade cancel` | `pixelmarket.trade` | Cancels your trade or your sent requests. |
| `/trade toggle` | `pixelmarket.trade.toggle` | Turns incoming trade requests on or off. |
| `/trade help` | `pixelmarket.trade.help` | Shows the trade help. |
| Shift + Right-click a player | `pixelmarket.trade.shiftclick` | Sends a trade request. |
| `/cheque <amount>` | `pixelmarket.cheque` | Writes a cheque, e.g. `/cheque 1500` or `/cheque 2.5m`. |
| `/cheque check` | `pixelmarket.cheque.check` | Checks if the cheque in your hand is real. |
| `/cheque redeem` | `pixelmarket.cheque.redeem` | Cashes in the cheque in your hand (right-click works too). |
| `/cheque help` | `pixelmarket.cheque.help` | Shows the cheque help. |

### Admin Commands

Admin commands are sub-commands of `/pixelmarket`. Operators have all of them through the permission group `pixelmarket.admin`.

| Command | Permission | Description |
| --- | --- | --- |
| `/pixelmarket reload` | `pixelmarket.reload` | Reloads all configuration files (except `database` and `modules`). |
| `/pixelmarket history <player> [page]` | `pixelmarket.history.others` | Shows the transactions of another player. |
| `/pixelmarket admin open shop [category] <player>` | `pixelmarket.admin.open.shop` | Opens the shop (or a category) for a player. |
| `/pixelmarket admin open auction <player>` | `pixelmarket.admin.open.auction` | Opens the Auction House for a player. |
| `/pixelmarket admin open orders <player>` | `pixelmarket.admin.open.orders` | Opens the orders menu for a player. |
| `/pixelmarket admin open vault <player> [number]` | `pixelmarket.admin.open.vault` | Opens the vaults (or one vault) for a player. |
| `/pixelmarket admin price info <category:item>` | `pixelmarket.admin.price.info` | Shows the current and base prices of a shop item, its price change and how many units were bought and sold. |
| `/pixelmarket admin price set <category:item> <price>` | `pixelmarket.admin.price.set` | Sets the current price of a shop item. |
| `/pixelmarket admin price reset <category:item\|all>` | `pixelmarket.admin.price.reset` | Resets one item or all items to the base price. |
| `/pixelmarket admin event start [shop\|category\|category:item] [percent] [minutes]` | `pixelmarket.admin.event` | Starts a market event, e.g. `start ores -30 20`. Several targets with commas: `ores,wood` or `ores:diamond,ores:coal`. `item` / `category` = random targets (`several-items-amount` / `several-categories-amount`). Missing values are random (from `shop.yml`). |
| `/pixelmarket admin event stop` | `pixelmarket.admin.event` | Stops the running market event. |
| `/pixelmarket admin event info` | `pixelmarket.admin.event` | Shows the running event, or the time until the next one. |
| `/pixelmarket admin auction remove <id>` | `pixelmarket.admin.ah.remove` | Removes a listing. The item goes to the seller's collection bin. |
| `/pixelmarket admin orders remove <id>` | `pixelmarket.admin.orders.remove` | Removes an order. The unused money is refunded to the buyer. |
| `/pixelmarket admin vault give <player> [amount]` | `pixelmarket.admin.vault.give` | Gives vaults to a player. |
| `/pixelmarket admin vault take <player> [amount]` | `pixelmarket.admin.vault.take` | Takes vaults from a player. |
| `/pixelmarket admin vault view <player> [number]` | `pixelmarket.admin.vault.view` | Looks into (and edits) a player's vaults. |
| `/pixelmarket admin trade list` | `pixelmarket.admin.trade.list` | Lists running trades. |
| `/pixelmarket admin trade cancel <player>` | `pixelmarket.admin.trade.cancel` | Cancels a trade. All items go back to their owners. |
| `/pixelmarket admin trade view <player>` | `pixelmarket.admin.trade.view` | Watches a trade (read-only). |
| `/pixelmarket admin trade force <player1> <player2>` | `pixelmarket.admin.trade.force` | Starts a trade between two players, without a distance limit. |
| `/pixelmarket admin cheque info <id>` | `pixelmarket.admin.cheque.info` | Shows who wrote and cashed in a cheque, and when. |
| `/pixelmarket admin cheque active [page]` | `pixelmarket.admin.cheque.list` | Lists active cheques and their total value. |
| `/pixelmarket admin cheque list [page]` | `pixelmarket.admin.cheque.list` | Lists all cheques. |
| `/pixelmarket admin cheque history <player> [page]` | `pixelmarket.admin.cheque.history` | Shows the cheques of a player. |
| `/pixelmarket admin cheque void <id> [refund]` | `pixelmarket.admin.cheque.void` | Makes a cheque worthless, optionally refunding the writer. |
| `/pixelmarket admin cheque give <player> <amount>` | `pixelmarket.admin.cheque.give` | Gives a free cheque (e.g. as a reward). |

> Admins with `pixelmarket.admin.ah.remove` or `pixelmarket.admin.orders.remove` can also remove listings and orders with **Shift + Right-click** in `/ah` and `/orders`.

Permissions
-----------

### Groups

| Permission | Default | Description |
| --- | --- | --- |
| `pixelmarket.*` | op | Every PixelMarket permission. |
| `pixelmarket.user` | everyone | All player permissions listed below. |
| `pixelmarket.admin` | op | All admin permissions listed below. |

### Players

All of these are given to everyone by default (through `pixelmarket.user`).

| Permission | Description |
| --- | --- |
| `pixelmarket.shop` | `/shop` |
| `pixelmarket.shop.buy` | Buy items from the shop. |
| `pixelmarket.shop.sell` | Sell items in the shop GUI. |
| `pixelmarket.shop.sellhand` | `/shop sellhand` |
| `pixelmarket.shop.sellall` | `/shop sellall` and the Sell All button. |
| `pixelmarket.shop.help` | `/shop help` |
| `pixelmarket.ah` | `/ah` - browse the Auction House. |
| `pixelmarket.ah.buy` | Buy Auction House listings. |
| `pixelmarket.ah.sell` | `/ah sell` |
| `pixelmarket.ah.my` | `/ah my` |
| `pixelmarket.ah.collect` | `/ah collect` |
| `pixelmarket.ah.search` | `/ah search <text>` |
| `pixelmarket.ah.help` | `/ah help` |
| `pixelmarket.orders` | `/orders` - browse buy orders. |
| `pixelmarket.orders.create` | Create buy orders. |
| `pixelmarket.orders.deliver` | Deliver items to other players' orders. |
| `pixelmarket.orders.my` | `/orders my` |
| `pixelmarket.orders.collect` | `/orders collect` |
| `pixelmarket.orders.help` | `/orders help` |
| `pixelmarket.vault` | `/vault` and `/vault <number>` |
| `pixelmarket.vault.buy` | Buy new vaults. |
| `pixelmarket.vault.help` | `/vault help` |
| `pixelmarket.trade` | `/trade <player>`, `accept`, `deny`, `cancel` |
| `pixelmarket.trade.money` | Put money into a trade. |
| `pixelmarket.trade.toggle` | `/trade toggle` |
| `pixelmarket.trade.shiftclick` | Shift + Right-click a player to send a trade request. |
| `pixelmarket.trade.help` | `/trade help` |
| `pixelmarket.cheque` | `/cheque <amount>` - write a cheque. |
| `pixelmarket.cheque.redeem` | Cash in cheques. |
| `pixelmarket.cheque.check` | `/cheque check` |
| `pixelmarket.cheque.help` | `/cheque help` |
| `pixelmarket.help` | `/pixelmarket help` |
| `pixelmarket.version` | `/pixelmarket version` |
| `pixelmarket.history` | `/pixelmarket history` - own transactions. |

### Admin

Given to operators by default (through `pixelmarket.admin`).

| Permission | Description |
| --- | --- |
| `pixelmarket.reload` | `/pixelmarket reload` |
| `pixelmarket.history.others` | `/pixelmarket history <player>` |
| `pixelmarket.admin.open` | All `/pixelmarket admin open ...` commands. |
| `pixelmarket.admin.price` | All `/pixelmarket admin price ...` commands. |
| `pixelmarket.admin.event` | `/pixelmarket admin event ...` - market events. |
| `pixelmarket.admin.ah.remove` | Remove Auction House listings. |
| `pixelmarket.admin.orders.remove` | Remove buy orders. |
| `pixelmarket.admin.vault` | All `/pixelmarket admin vault ...` commands. |
| `pixelmarket.admin.trade` | All `/pixelmarket admin trade ...` commands. |
| `pixelmarket.admin.cheque` | All `/pixelmarket admin cheque ...` commands. |
| `pixelmarket.update.notify` | Update notification on join. |

### Bypasses

Given to operators by default (through `pixelmarket.admin`).

| Permission | Description |
| --- | --- |
| `pixelmarket.ah.unlimited` | No limit of active Auction House listings. |
| `pixelmarket.orders.unlimited` | No limit of active buy orders. |
| `pixelmarket.vault.unlimited` | May own every vault (up to `max-vaults`). |
| `pixelmarket.cheque.nofee` | No fee when writing cheques. |
| `pixelmarket.cheque.nocooldown` | No waiting time between cheques. |
| `pixelmarket.trade.bypass.distance` | Trade with players at any distance and in other worlds. |
| `pixelmarket.trade.bypass.blacklist` | Trade blacklisted items. |
| `pixelmarket.trade.bypass.world` | Trade in blocked worlds. |
| `pixelmarket.trade.bypass.toggle` | Send requests to players who turned trade requests off. |
| `pixelmarket.trade.bypass.cooldown` | No waiting time between trade requests. |

### Dynamic Permissions

These permissions are defined in the configuration files. You can add, change or remove them freely. The limit permissions are **not** given to operators automatically. A player gets the **highest** value of the limit permissions they have, or `default` without any of them.

| Permission | File | Description |
| --- | --- | --- |
| `pixelmarket.shop.category.<id>` | `shop.yml` | Open a shop category, e.g. `pixelmarket.shop.category.ores`. Given to everyone by default - take it away to hide a category, or set your own `permission:` in the category. |
| `pixelmarket.ah.limit.<n>` | `auctionhouse.yml` | Maximum number of active listings. |
| `pixelmarket.ah.quantitysell.<n>` | `auctionhouse.yml` | Maximum number of items in one listing. |
| `pixelmarket.orders.limit.<n>` | `orders.yml` | Maximum number of active orders. |
| `pixelmarket.vault.limit.<n>` | `vault.yml` | Maximum number of vaults a player may own. |

```yaml
# auctionhouse.yml
max-listings:
  default: 5
  permissions:
    pixelmarket.ah.limit.10: 10
    pixelmarket.ah.limit.20: 20
    pixelmarket.ah.limit.50: 50
```

Modules
-------

Every part of the plugin can be turned off in `config.yml`. A server restart is required.

```yaml
modules:
  shop: true
  auction-house: true
  orders: true
  vault: true
  trade: true
  cheque: true
```

Single command names can be turned off too, for example if another plugin already uses `/shop` or `/trade`. A disabled name is removed from the server and from tab completion. The menus stay available through GUI buttons and `/pixelmarket admin open ...`.

```yaml
commands:
  shop: true
  auction: true
  ah: true
  auctionhouse: true
  orders: true
  order: true
  vault: true
  vaults: true
  trade: true
  cheque: true
```

Shop
----

The shop is configured in `shop.yml`. The look of the menus is in `gui/guishop.yml`.

### Categories

Every key under `categories:` is a category. Its id is used in `/shop <id>` and in the permission `pixelmarket.shop.category.<id>`.

```yaml
categories:
  ores:
    aliases: [minerals]            # optional - extra names for /shop <alias>
    permission: ""                 # optional - own permission needed to open the category
    items:
      diamond:
        item: DIAMOND
        buy: true
        sell: true
        buy-price: 250
        sell-price: 70
        min-price: 125
        max-price: 625
```

**Adding a category:**

1. Add a new key under `categories:` in `shop.yml` with its items.
2. Add a button with the **same key** under `categories:` in `gui/guishop.yml`.
3. Run `/pixelmarket reload`.

```yaml
# gui/guishop.yml
categories:
  ores:
    slot: 14
    display-name: "Ores"
    title: "<gradient:#00F5FF:#00C6FF>&lOres</gradient> &8» &7{page}/{pages}"
    # hide-without-permission: true    # hide the button from players without the category permission
    icon:
      material: DIAMOND
      glow: true
      name: "<gradient:#00F5FF:#00C6FF>&lOres & Minerals</gradient>"
      lore:
        - "&7Items: &f{items}"
        - ""
        - "&e▶ Click to open"
```

A category without a button still works with `/shop <id>`. When a category is removed from `shop.yml`, its button is skipped automatically. Items fill the menu in the order they are written, without empty gaps.

The default configuration has 14 categories: `blocks`, `natural`, `colored`, `wood`, `ores`, `farming`, `mobs`, `food`, `combat`, `tools`, `potions`, `enchants`, `redstone` and `misc`.

### Items

| Option | Description |
| --- | --- |
| `item` | What the player gets - a vanilla material or a custom item (see [Item Sources](#item-sources)). |
| `amount` | Items per unit, e.g. `16` = prices are for 16 pieces. Default `1`. |
| `buy` / `sell` | Can players buy / sell this item. |
| `buy-price` / `sell-price` | Base price of one unit. |
| `min-price` / `max-price` | Limits of the dynamic price. |
| `dynamic` | `false` = the item always keeps its base price. |
| `name` | Name shown in the GUI only. |
| `lore` | Extra description shown in the GUI. |
| `enchantments` | Enchantments of the item (stored enchantments on `ENCHANTED_BOOK`). |
| `potion` | Potion type for `POTION`, `SPLASH_POTION`, `LINGERING_POTION` and `TIPPED_ARROW`. |

```yaml
      sharpness_5:
        item: ENCHANTED_BOOK
        enchantments: ["sharpness:5"]
        buy: true
        sell: false
        buy-price: 1500
        min-price: 750
        max-price: 3750
      swiftness_long:
        item: POTION
        potion: long_swiftness       # long_ = longer duration, strong_ = level II
        buy: true
        sell: false
        buy-price: 120
        min-price: 60
        max-price: 300
```

Potion names are the modern ones (`swiftness`, `healing`, `leaping`, `regeneration`, ...). Old Bukkit names (`speed`, `instant_heal`, `jump`, `regen`) work too.

The shop only buys back items that are exactly like the ones it sells. Damaged or enchanted tools and armor cannot be sold to the shop.

### Dynamic Prices

```yaml
dynamic-pricing:
  enabled: true
  buy-increase-percent: 0.25        # every unit bought raises the price by this percent
  sell-decrease-percent: 0.25       # every unit sold lowers the price by this percent
  update-interval-minutes: 15
  low-demand-threshold: 32          # fewer units bought in one interval = low demand ...
  low-demand-decrease-percent: 1.5  # ... and the price drops by this percent
  decay-target: MIN                 # MIN (towards min-price) or BASE (back to the base price)
  save-interval-minutes: 5
```

- The buy price always stays between `min-price` and `max-price`.
- The sell price moves by the same percent and can never be higher than the current buy price.
- With `enabled: false` every item always uses its base price.

### Sell Chest

The **Sell items** buttons (`[sell-all]`) in the main menu and in the categories open a small chest:

1. Players put the items they want to sell into the chest (Shift-click works, and the **Add all sellable items** button moves every sellable item from the inventory).
2. The **Sell** button shows how much money they will get, how many items the shop buys and how many it does not buy.
3. **Sell** sells everything the shop buys. Items the shop does not buy go back to the inventory, and the player returns to the menu they came from.
4. **Cancel**, closing the chest, leaving the server or a server stop always give every item back.

The chest is configured in `gui/guishop.yml -> sell-menu` (title, rows, item slots, buttons). With `enabled: false` the buttons sell every sellable item at once, without the chest. `/shop sellall` always sells everything at once.

```yaml
sell-menu:
  enabled: true
  title: "<gradient:#FF512F:#F09819>&lSell items</gradient>"
  rows: 3
  item-slots: ["0-17"]      # slots players put items into
```

Placeholders for the buttons: `{value}`, `{sellable}`, `{unsellable}`, `{balance}`, `{player}`.

### Market Events

From time to time the prices of **several random items**, **several random categories** or **the whole shop** go up or down by a random percent for a random time. How many items and categories one event changes is set with `several-items-amount` and `several-categories-amount` (e.g. `min: 1`, `max: 4`). Buy and sell prices change by the same percent, on top of the dynamic price. One event runs at a time.

- Only items that can be bought or sold and are not in `excluded` get an event (a "whole shop" event skips the excluded ones too).
- A chat message is sent to everyone when an event starts and ends.
- A title appears on the screen of every player when an event starts - never when it ends (`announce.title: true/false`).
- With fewer than `min-online-players` players online a random event does not start: it waits and starts as soon as
  enough players are online (`/pixelmarket admin event start` always works).
- A boss bar shows the event and the time left.
- Items affected by an event show an extra line in the shop, e.g. `Event: ▲ +25% (12m)`.

```yaml
# shop.yml
events:
  enabled: true
  delay-minutes:            # waiting time between two events
    min: 60
    max: 180
  duration-minutes:         # how long an event lasts
    min: 15
    max: 45
  change-percent:           # how much prices change (a drop is never bigger than 90%)
    min: 10
    max: 40
  increase-chance: 50       # chance (0-100) that prices go up, otherwise they go down
  weights:                  # how often each kind of event is chosen (0 = never)
    item: 60
    category: 30
    shop: 10
  several-items-amount:     # how many random items one "item" event changes
    min: 1
    max: 4
  several-categories-amount: # how many random categories one "category" event changes
    min: 1
    max: 2
  excluded: []              # categories (id) and items (category:item) without events
  min-online-players: 0     # a random event needs at least this many players online (0 = always)
  announce:
    chat-start: true
    chat-end: true
    title: true             # title at the START of an event (never at the end)
    sound: "block.note_block.pling"
  bossbar:
    enabled: true
    color-increase: GREEN   # PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
    color-decrease: RED
    style: SOLID            # SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
```

The texts of the messages, the title (`events.title`, `subtitle-up`, `subtitle-down`) and the boss bar are in `lang/<code>.yml -> events`. Admins can start and stop events with `/pixelmarket admin event` (see [Admin Commands](#admin-commands)).

### Other Shop Settings

```yaml
max-amount-per-transaction: 2304
after-transaction: STAY     # STAY, BACK (return to the category) or CLOSE
quick-buy-stack: true       # Shift + Left-click buys a full stack instantly
sell-all: true              # false = no Sell All buttons and no /shop sellall
```

Auction House
-------------

Configured in `auctionhouse.yml`, the menus are in `gui/guiauction.yml`.

- `/ah sell` opens a sign (or chat) for the **price** (line 1) and the **amount** (line 3, empty = whole stack), then a menu where the number of days is chosen.
- Listings can be sorted (newest, oldest, price low / high, ending soon) and searched.
- Expired and cancelled items go to the **collection bin**.

| Option | Default | Description |
| --- | --- | --- |
| `input.method` | `SIGN` | `SIGN` or `CHAT`. A sign falls back to chat when there is no free block next to the player. |
| `listing.default-days` / `listing.max-days` | `1` / `7` | Days a listing stays on the Auction House. |
| `listing.fee-per-day` | `10` | Listing fee for every day. `0` = free. |
| `sales-tax-percent` | `5` | Tax taken from the seller when an item is sold. |
| `min-price` / `max-price` | `1` / `1000000000` | Allowed listing prices. |
| `collection-bin.delete-after-days` | `7` | Unclaimed items are deleted after this many days. `0` = never. |
| `max-listings` | `5` | Active listings per player (see [Dynamic Permissions](#dynamic-permissions)). |
| `quantity-sell` | `64` | Items in one listing. |
| `broadcast-new-listings` | `false` | Announce new listings in chat. |
| `notify-collection-on-join` | `true` | Remind players about items in the collection bin. |
| `blacklist` | | Materials and name parts that cannot be listed. |

Buy Orders
----------

Configured in `orders.yml`, the menus are in `gui/guiorders.yml`.

- The buyer pays for the whole order when creating it (plus tax and the fee for the days).
- Sellers get the money **immediately** when they deliver items.
- Delivered items wait in the collection (ender chest in `/orders`, or `/orders collect`).
- When an order expires or is cancelled, the money for undelivered items is refunded. The tax and the day fee are not refunded.

| Option | Default | Description |
| --- | --- | --- |
| `input.method` | `SIGN` | `SIGN` or `CHAT` for the amount and the price. |
| `duration.default-days` / `duration.max-days` | `1` / `7` | How long an order stays active. |
| `duration.fee-per-day` | `10` | Fee for every day. |
| `create-tax-percent` | `3` | Tax paid when creating an order. |
| `max-amount` | `2304` | Maximum number of items in one order. |
| `min-price` / `max-price` | `0.1` / `1000000` | Price limits per item (can be overridden per item). |
| `max-orders` | `3` | Active orders per player (see [Dynamic Permissions](#dynamic-permissions)). |
| `collection.delete-after-days` | `7` | Unclaimed delivered items are deleted after this many days. |

### Orderable Items

Players can only order items listed under `items:` in `orders.yml`.

```yaml
items:
  diamond:
    item: DIAMOND
  god_pickaxe:
    item: DIAMOND_PICKAXE
    name: "&bEfficiency V Pickaxe"
    enchantments:
      - "efficiency:5"
      - "unbreaking:3"
  ruby:
    item: "itemsadder:iasurvival:ruby"
    min-price: 50
    max-price: 5000
```

- Vanilla items must be undamaged to be delivered.
- Enchanted books must have **exactly** the listed enchantments.
- Other items must have **at least** the listed enchantments. Without `enchantments` only items without enchantments are accepted.

Vaults
------

Configured in `vault.yml`, the menus are in `gui/guivault.yml`.

```yaml
max-vaults: 45
vault-rows: 6               # 1-6, 6 = double chest
first-vault-free: true
confirm-purchase: true

pricing:
  mode: INCREASING          # FIXED, INCREASING or MULTIPLY
  price: 1000               # 1000, 1500, 2000 ... (INCREASING)
  increase: 500
  multiplier: 1.5           # 1000, 1500, 2250 ... (MULTIPLY)
  custom:                   # exact price of chosen vaults (overrides the mode)
    10: 100000

max-vaults-per-player:
  default: 3
  permissions:
    pixelmarket.vault.limit.5: 5
    pixelmarket.vault.limit.10: 10
```

Vaults are saved when closed, when the server stops and every `autosave-seconds` while open. Making vaults smaller later never deletes items. Materials in `blacklist.materials` cannot be stored.

Trades
------

Configured in `trade.yml`, the window is in `gui/guitrade.yml`.

1. `/trade <player>` (or Shift + Right-click) sends a request. The other player clicks **[ACCEPT]** in chat or types `/trade accept`.
2. A window opens for both players: your offer on the left, the partner's offer on the right. Money can be added with the money button.
3. Both players click **Accept** and a countdown starts. Any change stops it, and both have to accept again.
4. After the countdown the items and money are exchanged. Closing the window, leaving, dying or walking away cancels the trade and everything goes back to its owner.

| Option | Default | Description |
| --- | --- | --- |
| `max-distance` | `5` | Maximum distance between the players. `0` = no limit. |
| `cross-world` | `false` | Allow trades between different worlds. |
| `cancel-when-too-far` | `true` | Cancel the trade when the players walk too far apart. |
| `request-timeout-seconds` | `60` | How long a request is valid. |
| `request-cooldown-seconds` | `5` | Waiting time between requests to the same player. |
| `countdown-seconds` | `5` | Countdown after both players accepted. `0` = instant. |
| `shift-right-click` | `true` | Shift + Right-click a player sends a request. |
| `money.enabled` / `money.max` | `true` / `0` | Money in trades. `0` = no limit. |
| `blocked-worlds` | `[]` | Worlds where trading is not possible. |
| `blacklist` | | Items, name parts and lore parts that cannot be traded (also checked inside shulker boxes and bundles). |

```yaml
blacklist:
  items:
    - BEDROCK
    - "itemsadder:iasurvival:ruby"
    - "nexo:mythril_sword"
  name-contains: []
  lore-contains:
    - "soulbound"
    - "untradeable"
```

Cheques
-------

Configured in `cheque.yml`.

- Every cheque has a unique ID stored in the database with its amount and writer.
- The item only points to that entry. A renamed paper, a copied cheque (creative, dupe glitch) or a cheque with an edited amount is worth **nothing**.
- A cheque can be cashed in only once. `/cheque check` shows if a cheque is real.

| Option | Default | Description |
| --- | --- | --- |
| `min-amount` / `max-amount` | `1` / `0` | Amount limits. `0` = no limit. |
| `fee.percent` / `fee.min` | `0` / `0` | Fee paid on top of the amount. |
| `cooldown-seconds` | `3` | Waiting time between two cheques. |
| `redeem.right-click` | `true` | Right-click cashes in the cheque. |
| `redeem.require-sneak` | `false` | Only Shift + Right-click cashes it in. |
| `block-crafting` | `true` | Cheques cannot be used in crafting. |
| `notify-creator` | `true` | Tell the writer who cashed in their cheque. |
| `item` | | Look of the cheque item (material, name, lore, glow, custom model data, custom items). |

Changing the cheque item later does not break old cheques.

Item Categories
---------------

The Auction House (`/ah`) and the orders menu (`/orders`) have a **category filter** button next to the sort button. Every listed or ordered item is put into a category **automatically** - players do not choose anything when listing.

The filter goes through: **All** -> Building Blocks -> Colored Blocks -> Natural Blocks -> Functional Blocks -> Redstone Blocks -> Tools & Utilities -> Combat -> Food & Drinks -> Ores & Minerals -> Enchanted Books -> Potions -> **Other**. Left-click shows the next category, Right-click the previous one. Every option shows how many items it has.

- **All** shows every item.
- **Other** contains every item that no category matches.

The categories and their rules are in `categories.yml`. Categories can be renamed, removed (`enabled: false`) or added - a new key appears in the filter automatically.

```yaml
categories:
  combat:
    name: "&4Combat"
    items:
      - "*_SWORD"                      # "*" = any text
      - BOW                            # exact material
      - "nexo:mythril_sword"           # one Nexo item
      - "itemsadder:iasurvival:*"      # every item of an ItemsAdder namespace
      - "oraxen:*_helmet"              # Oraxen items whose id ends with _helmet
      - "mythiccrucible:frost_blade"   # MythicCrucible item (also "crucible:...")
      - "mmoitems:SWORD:*"             # every MMOItems sword
```

| Rule | Matches |
| --- | --- |
| `DIAMOND` | One material (also `minecraft:diamond`). |
| `"*_ORE"`, `"RAW_*"`, `"*CORAL*"` | Materials that end with, start with or contain the text. |
| `"@edible"` | Every food item. |
| `"itemsadder:namespace:id"`, `"itemsadder:id"`, `"itemsadder:*"` | ItemsAdder items. |
| `"nexo:id"`, `"nexo:*"` | Nexo items. |
| `"oraxen:id"`, `"oraxen:*"` | Oraxen items. |
| `"mythiccrucible:id"`, `"mythiccrucible:*"` | MythicCrucible items. |
| `"mmoitems:TYPE:ID"`, `"mmoitems:TYPE:*"` | MMOItems items. |

An item goes into the category whose rule fits it **best**: an exact name beats a pattern, a longer pattern beats a shorter one, and `@edible` is the weakest rule. A custom item that no custom rule matches is sorted by the vanilla material it is made of.

The button is configured in `gui/guiauction.yml` and `gui/guiorders.yml` (`browse-menu -> items -> category`, action `[category]`, placeholders `{category}` and `{category_options}`).

Number Input
------------

Prices and amounts can be typed with shortcuts everywhere: on signs, in chat and in commands.

| Input | Value |
| --- | --- |
| `5k`, `5tys` | 5,000 |
| `5.5k`, `5,5k` | 5,500 |
| `5m`, `5kk`, `5mln` | 5,000,000 |
| `2.5m`, `2,5m` | 2,500,000 |
| `1b`, `1bn`, `1mld`, `1kkk` | 1,000,000,000 |
| `5.000.000`, `5,000,000`, `5 000 000`, `5_000_000` | 5,000,000 |
| `1.234.567,89`, `1,234,567.89` | 1,234,567.89 |

A single separator followed by exactly three digits (`5.000`, `1,500`) is a thousands separator. Otherwise it is the decimal point (`5.5`, `2,25`).

GUI Customization
-----------------

Every menu has its own file in the `gui/` folder: `guishop.yml`, `guiauction.yml`, `guiorders.yml`, `guivault.yml` and `guitrade.yml`. Each file also contains the sounds of its menus.

### Item Options

Every button, icon and filler supports these keys:

| Key | Description |
| --- | --- |
| `material` | Vanilla material or a custom item (`itemsadder:...`, `nexo:...`, `oraxen:...`, `mmoitems:...`, `mythiccrucible:...`). `AIR` = invisible, but clickable button. |
| `amount` | Stack size. |
| `name` / `lore` | Name and description. |
| `glow` | Enchantment glint. |
| `custom-model-data` | Resource pack model (all versions). |
| `item-model` | Item model component (1.21.2+). |
| `hide-tooltip` | No tooltip at all (1.20.5+). |
| `texture-url` | Custom head texture (`material: PLAYER_HEAD`). |
| `head-owner` | Head of a player, e.g. `"{player}"`. |
| `slot` / `slots` | One slot, or several: `[0, 8, "36-44"]` (slot numbers, see below). |
| `permission` | The button is only visible with this permission. |
| `enabled` | `false` hides the button without deleting it. |
| `actions` | What happens on click. |

Slot numbers (a menu has at most 6 rows = slots **0 - 53**, 9 per row):

```
row 1:   0   1   2   3   4   5   6   7   8
row 2:   9  10  11  12  13  14  15  16  17
row 3:  18  19  20  21  22  23  24  25  26
row 4:  27  28  29  30  31  32  33  34  35
row 5:  36  37  38  39  40  41  42  43  44
row 6:  45  46  47  48  49  50  51  52  53
```

### Actions

| Action | Description |
| --- | --- |
| `[close]` | Closes the menu. |
| `[open] shop` | Opens the shop. |
| `[open] category:<id>` | Opens a shop category. |
| `[open] auction` / `auction:my` / `auction:collection` | Opens the Auction House menus. |
| `[open] orders` / `orders:my` / `orders:collection` / `orders:create` | Opens the orders menus. |
| `[open] vault` | Opens "My Vaults". |
| `[player] <command>` | The player runs a command. |
| `[console] <command>` | The console runs a command (`{player}` = player name). |
| `[message] <text>` | Sends a message to the player. |
| `[sound] <key>` | Plays a sound. |
| `[sell-all]` | Opens the [Sell Chest](#sell-chest) (or sells every sellable item at once when `sell-menu.enabled` is `false`). |

Menus also have their own actions, such as `[previous-page]`, `[next-page]`, `[sort]`, `[search]`, `[refresh]`, `[confirm]`, `[cancel]`, `[add-all]`, `[category]`, `[days]` and `[amount]`. They are listed at the top of each GUI file.

### Text Formatting

| Format | Example |
| --- | --- |
| Colour codes | `&a`, `&l` |
| Hex colours | `&#00C6FF` or `<#00C6FF>` |
| Gradients | `<gradient:#00C6FF:#0072FF>Text</gradient>` |
| Rainbow | `<rainbow>Text</rainbow>` |
| Named colours | `<red>`, `<gold>`, `<bold>`, `<italic>` ... |
| ItemsAdder font images | `%img_name%`, `:name:` (titles) |
| Nexo / Oraxen glyphs | `<glyph:id>`, `%nexo_id%`, `%oraxen_id%` |
| Negative space | `<shift:-8>`, `%img_offset_-8%` |

Custom GUI textures can be placed in menu titles, and buttons drawn on the texture can be made invisible with `material: AIR` or a transparent resource pack item. Examples are in the header of `gui/guishop.yml`.

Discord Webhooks
----------------

Every module has its own webhook in `config.yml -> discord`. An empty `webhook-url` disables it, and `min-total` sends only transactions worth at least that much.

| Module | Messages |
| --- | --- |
| `shop` | `buy`, `sell`, `sell-all` |
| `auction-house` | `list`, `buy` |
| `orders` | `create`, `deliver` |
| `trade` | `complete` |
| `cheque` | `create`, `redeem`, `void` |
| `market-events` | `start-increase`, `start-decrease`, `end` (see [Market Events](#market-events)) |

```yaml
discord:
  username: "PixelMarket"
  avatar-url: ""
  footer: "PixelMarket"
  shop:
    webhook-url: "https://discord.com/api/webhooks/..."
    min-total: 0
    buy:
      enabled: true
      color: "#43E97B"
      title: "🛒 Shop purchase"
      message: "**{player}** bought **{amount}x {item}** for **{price}** ({unit_price} each)."
```

Every message can be turned off with `enabled: false`. The title, message and color can be changed freely. The available placeholders are listed above each message in `config.yml`.

Database
--------

```yaml
database:
  type: SQLITE                # SQLITE or MYSQL (MariaDB works too)
  table-prefix: "pixelmarket_"
  log-transactions: true      # save every purchase / sale / payment for /pixelmarket history
  sqlite:
    file: "pixelmarket.db"    # inside plugins/PixelMarket/database/
  mysql:
    host: "localhost"
    port: 3306
    database: "pixelmarket"
    username: "root"
    password: ""
    use-ssl: false
    properties: "useUnicode=true&characterEncoding=utf8&serverTimezone=UTC"
```

The database stores transactions, Auction House listings, orders, vaults, cheques and dynamic prices. Changes to the `database` section require a server restart.

Economy Display
---------------

```yaml
economy:
  currency-symbol: "$"
  symbol-position: BEFORE     # BEFORE -> $100.00 | AFTER -> 100.00$
  number-format: "#,##0.00"   # Java DecimalFormat pattern
  compact-numbers: false      # true -> 1.5k / 2.3M / 1B
```

Languages
---------

Messages are in the `lang/` folder. Choose the language in `config.yml`:

```yaml
language: en    # en, pl, de, es, fr, cs, it
```

You can add your own language, e.g. copy `lang/en.yml` to `lang/pt.yml` and set `language: pt`. Missing messages fall back to English.

Configuration Files
-------------------

| File | Description |
| --- | --- |
| `config.yml` | Language, modules, commands, database, economy display, Discord webhooks, update checker. |
| `shop.yml` | Shop settings, dynamic prices, categories, items and prices. |
| `auctionhouse.yml` | Auction House settings: days, fees, tax, limits, blacklist. |
| `orders.yml` | Order settings and the items players can order. |
| `categories.yml` | Item categories of the category filter in `/ah` and `/orders` (also custom items). |
| `vault.yml` | Number of vaults, prices and limits. |
| `trade.yml` | Distance, countdown, money and blocked items. |
| `cheque.yml` | Limits, fee and the cheque item. |
| `gui/guishop.yml` | Shop menus. |
| `gui/guiauction.yml` | Auction House menus. |
| `gui/guiorders.yml` | Orders menus. |
| `gui/guivault.yml` | Vault menus. |
| `gui/guitrade.yml` | Trade window. |
| `lang/<code>.yml` | Messages. |
| `database/` | SQLite database files. |

Item Sources
------------

Wherever an item is configured (shop items, orders, blacklists, GUI icons, the cheque item), these formats can be used:

| Plugin | Format | Example |
| --- | --- | --- |
| Vanilla | `MATERIAL` | `DIAMOND` or `minecraft:diamond` |
| ItemsAdder | `itemsadder:namespace:item_id` | `itemsadder:iasurvival:ruby` (or `itemsadder:ruby`) |
| Nexo | `nexo:item_id` | `nexo:ruby_sword` |
| Oraxen | `oraxen:item_id` | `oraxen:amethyst_helmet` |
| MMOItems | `mmoitems:TYPE:ITEM_ID` | `mmoitems:SWORD:CUTLASS` |
| MythicCrucible | `mythiccrucible:item_id` | `mythiccrucible:frost_blade` (or `crucible:item_id`) |

Custom items keep all their data (texture, stats, abilities) and are recognised through the API of their plugin, so only the real custom item can be sold, delivered or blocked.

Optional Integrations
---------------------

| Plugin | Usage |
| --- | --- |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | **Required** - economy. |
| EssentialsX, CMI, XConomy, TheNewEconomy | Economy providers through Vault. |
| ItemsAdder | Custom items, font images, GUI textures. |
| Nexo | Custom items, glyphs, GUI textures. |
| Oraxen | Custom items, glyphs, GUI textures. |
| MMOItems | Custom items. |
| MythicCrucible | Custom items. |

Notes
-----

- `/pixelmarket reload` reloads everything except the `database` section and `modules` - those need a server restart.
- Existing configuration files are never overwritten by updates.
- When a value is typed in chat (instead of on a sign), players can type `cancel` to stop.
- Admins with `pixelmarket.update.notify` are told about new versions when they join (`update-checker.enabled` in `config.yml`).
