# UpdateChecker

UpdateChecker is a marketplace update scanner for Paper servers.

[Download UpdateChecker](https://builtbybit.com/resources/updatechecker.97386/)

## Features

- Automatic and manual update scans.
- Paged in-game GUI with clickable marketplace links.
- Plugin status overview:
  - Up to date
  - Update available
  - Broken / disabled
  - Not found
- Scans loaded plugins and optionally unloaded JAR files from the server `plugins` folder.
- Automatically discovers plugins from each JAR's `plugin.yml`.
- Provider matching for Modrinth, Polymart, SpigotMC, BuiltByBit, and MythicCraft.
- Manual per-plugin marketplace overrides through `plugin-links.yml`.
- Configurable provider toggles, scan interval, timeout, and ignore list.
- BuiltByBit API token can be supplied through:
  - `config.yml`
  - `UPDATECHECKER_BUILDBYBIT_API_TOKEN`
  - JVM property `-Dupdatechecker.builtbybit.api-token=...`
- Discord webhook dashboard containing:
  - Latest scan summary
  - Installed plugin overview
  - Update / broken / not found lists
  - Server software, Minecraft version, IP, players, TPS, RAM, and CPU usage
- Webhook refreshes automatically every minute.
- Sends an offline webhook update when the server shuts down.

## Compatibility

- Minecraft: `1.19.4 - 26.x`
- API: `Paper / Spigot`

## Commands

| Command | Permission | Description |
|---|---|---|
| `/updatechecker` | `updatechecker.use` | Opens the UpdateChecker GUI. If no scan has completed yet, starts one and opens the GUI when it finishes. |
| `/updatechecker scan` | `updatechecker.scan` | Runs a manual update scan asynchronously. |
| `/updatechecker reload` | `updatechecker.reload` | Reloads `config.yml`, re-syncs `plugin-links.yml`, and rebuilds runtime state. |

## Permissions

- `updatechecker.use` — allows opening the UpdateChecker GUI.
- `updatechecker.scan` — allows running a manual update scan.
- `updatechecker.reload` — allows reloading UpdateChecker and `plugin-links.yml`.