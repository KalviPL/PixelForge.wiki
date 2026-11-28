UpdateChecker is a marketplace update scanner for Paper servers. It inspects installed plugin jars, matches them against marketplace entries on Modrinth, Polymart, SpigotMC, BuiltByBit and MythicCraft, and shows the latest results in a paged in-game GUI with an optional Discord webhook dashboard.

**Download:** [BuiltByBit](https://builtbybit.com/resources/updatechecker.97386/)

## Features

- Automatic and manual update scans.
- Paged in-game GUI with clickable marketplace links.
- Plugin status overview: up to date, update available, broken / disabled, not found.
- Scans loaded plugins and optionally unloaded jars from the `plugins` folder.
- Automatic plugin discovery from each jar `plugin.yml`.
- Provider matching for Modrinth, Polymart, SpigotMC, BuiltByBit and MythicCraft.
- Manual per-plugin marketplace overrides in `plugin-links.yml`.
- Configurable provider toggles, scan interval, timeout and ignore list.
- BuiltByBit API token from `config.yml`, the `UPDATECHECKER_BUILTBYBIT_API_TOKEN` environment variable or `-Dupdatechecker.builtbybit.api-token=...`.
- Discord webhook dashboard: latest scan summary, installed plugins, update / broken / not found lists, server software, Minecraft version, IP, players, TPS, RAM and CPU usage.
- Automatic webhook refresh every minute and an offline update when the server shuts down.
- Notification when a new UpdateChecker version is available.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 1.21.x, 26.1 - 26.3 |
| Java | 17 or newer |

## Main Command

- Root command: `/updatechecker`
- Aliases: `/uc`, `/updates`

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/updatechecker` | `updatechecker.use` | Opens the GUI. If no scan has finished yet, starts one and opens the GUI when it completes. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/updatechecker scan` | `updatechecker.scan` | Runs a manual update scan asynchronously. |
| `/updatechecker reload` | `updatechecker.reload` | Reloads `config.yml`, re-syncs `plugin-links.yml` and rebuilds the runtime state. |
| `/updatechecker version` | `updatechecker.version` | Shows the plugin version, update status, server software, Minecraft and Java versions. |

## Permissions

- `updatechecker.use` — opens the GUI.
- `updatechecker.scan` — runs a manual scan.
- `updatechecker.reload` — reloads UpdateChecker and `plugin-links.yml`.
- `updatechecker.version` — `/updatechecker version`.
- `updatechecker.update.notify` — chat notification when a new UpdateChecker version is available.

## Marketplace Providers

| Provider | Matching |
|---|---|
| Modrinth | automatic |
| Polymart | automatic |
| SpigotMC | automatic |
| BuiltByBit | exact resource URL in `plugin-links.yml` |
| MythicCraft | automatic |

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Scan interval, timeouts, provider toggles, ignored plugins, BuiltByBit token and Discord webhook settings |
| `plugin-links.yml` | Manual marketplace URLs for installed plugins; generated and synchronized automatically |
| `discord-state.yml` | Stored Discord webhook message id, used to keep updating the same message |

## Notes

- `/updatechecker` opens the GUI only for players; the console can use `scan`, `reload` and `version`.
- If no scan result exists yet, opening the GUI starts an asynchronous scan automatically.
- `plugin-links.yml` is rewritten to match the discovered plugins while keeping saved URLs.
- BuiltByBit automatic matching is disabled - use an exact BuiltByBit resource URL in `plugin-links.yml`.
- With `scan.include-disabled-jars` jars that exist on disk but were not loaded can still appear in the results.
- The Discord webhook edits one persistent message instead of posting a new message every refresh.
