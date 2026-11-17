UpdateChecker is a marketplace update scanner for Paper servers.

It inspects installed plugin jars, matches them against supported marketplaces, and shows the results in a paged in-game GUI with optional Discord webhook reporting.

**Download:** [BuiltByBit](https://builtbybit.com/resources/updatechecker.97386/)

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
  - `UPDATECHECKER_BUILTBYBIT_API_TOKEN` environment variable
  - JVM property `-Dupdatechecker.builtbybit.api-token=...`
- Discord webhook dashboard containing:
  - Latest scan summary
  - Installed plugin overview
  - Update / broken / not found lists
  - Server software, Minecraft version, IP, players, TPS, RAM, and CPU usage
- Webhook refreshes automatically every minute.
- Sends an offline webhook update when the server shuts down.

## Compatibility

| Item | Supported |
| --- | --- |
| Server software | Paper, Spigot, Purpur, Folia |
| Minecraft versions | 1.19.4 - 26.x |
| Java | 17 or newer |

## Main Command

- Root command: `/updatechecker`
- Aliases: `/uc`, `/updates`

## Commands

| Command | Permission | Description |
|---|---|---|
| `/updatechecker` | `updatechecker.use` | Opens the UpdateChecker GUI. If no scan has completed yet, starts one and opens the GUI when it finishes. |

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/updatechecker scan` | `updatechecker.scan` | Runs a manual update scan asynchronously. |
| `/updatechecker reload` | `updatechecker.reload` | Reloads `config.yml`, re-syncs `plugin-links.yml`, and rebuilds runtime state. |

## Permissions

- `updatechecker.use` — allows opening the UpdateChecker GUI.
- `updatechecker.scan` — allows running a manual update scan.
- `updatechecker.reload` — allows reloading UpdateChecker and `plugin-links.yml`.

## Marketplace Providers

UpdateChecker can query these marketplaces directly. Each provider can be turned on or off in `config.yml`.

| Provider | Matching |
|---|---|
| Modrinth | Automatic |
| Polymart | Automatic |
| SpigotMC | Automatic |
| MythicCraft | Automatic |
| BuiltByBit | Exact resource URL in `plugin-links.yml` |

```yaml
providers:
  modrinth:
    enabled: true
  polymart:
    enabled: true
  builtbybit:
    enabled: true
    api-token: ''
  spigot:
    enabled: true
  mythiccraft:
    enabled: true
```

### BuiltByBit API Token

BuiltByBit uses only the official API. Automatic BuiltByBit matching is disabled, so add an exact BuiltByBit resource URL for each plugin in `plugin-links.yml`.

The token is read in this order:

1. `providers.builtbybit.api-token` in `config.yml`
2. JVM property `-Dupdatechecker.builtbybit.api-token=...`
3. Environment variable `UPDATECHECKER_BUILTBYBIT_API_TOKEN`

Raw tokens are treated as Private tokens automatically. If no token is set, a bundled Shared token is used, which is limited to the author's resources.

## Scan Settings

```yaml
scan:
  interval-hours: 1            # time between automatic scans
  timeout-seconds: 10          # HTTP timeout for marketplace requests
  include-disabled-jars: true  # include jars that are not loaded by the server
  auto-scan-on-startup: true   # scan automatically when the server starts
  ignore-plugins: []           # plugin names that are always skipped
```

## Discord Webhook

UpdateChecker can keep one Discord message updated with the latest scan results and server status.

```yaml
discord:
  enabled: false
  webhook-url: ''
  username: 'UpdateChecker'
  avatar-url: ''
  embed-color: ''      # #2ecc71, 0x2ecc71 or 3066993; empty = automatic status colors
  server-address: ''   # e.g. 0.0.0.0:25565; empty = automatic detection
```

- The webhook edits one persistent message instead of posting a new one every refresh.
- The message is refreshed automatically every minute.
- When the server shuts down, the message is updated to show the server as offline.

## Configuration Files

| File | Description |
|---|---|
| `config.yml` | Scan interval, timeouts, provider toggles, ignored plugins, BuiltByBit token, and Discord webhook settings |
| `plugin-links.yml` | Manual marketplace URLs for installed plugins - generated and synchronized automatically |
| `discord-state.yml` | Stored Discord webhook message id used to keep updating the same message |

## Notes

- `/updatechecker` can only open the GUI for players. The console can still use `/updatechecker scan` and `/updatechecker reload`.
- If no scan result exists yet, opening the GUI starts an async scan automatically.
- `plugin-links.yml` is rewritten to match the currently discovered plugin list while keeping existing saved URLs.
- If `scan.include-disabled-jars` is enabled, jars that exist on disk but were not loaded by the server can still appear in the results.
