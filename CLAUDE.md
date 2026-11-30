# CLAUDE.md - ctrlpi-mcp

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## The README is locked

`README.md` is done. Do not edit it without the user's explicit confirmation, even for a small wording or formatting fix, and even to keep it in sync with another project's README.

## What This Is

An MCP (Model Context Protocol) server that controls one or more GPIO agents (`pi-gpio-api` Pis, `pico-gpio-api` Pico Ws or `esp32-gpio-api` ESP32s) by calling their REST API over HTTP.

It acts as an API proxy. Every agent tool targets an agent by name (from `agents-config.json`) and proxies the call to that agent's REST endpoints (`/gpio/*`, `/sensor/*`, `/script/*`, `/config/*`, `/logs`, `/restart`, `/upgrade`), forwarding the agent's own `Api-Key`. The two bridge tools are the exception: they read and write the config files of the smart home bridges on this host (see "Bridge config files").

Implemented in Node.js (`ctrlpi-mcp.js`) with **zero external dependencies**. The MCP protocol (JSON-RPC 2.0 over stdio / Streamable HTTP) is implemented directly using Node built-ins. `server.js` (the entry file's old name) is a one-line shim that loads `ctrlpi-mcp.js`, shipped so a PM2 or systemd setup that starts `server.js` keeps working after an upgrade.

## Configuration

Everything lives in **`~/.ctrlpi/`**:

| File | Owner | Contents |
|---|---|---|
| `~/.ctrlpi/agents-config.json` | shared | `agents[]` - `{name, ip, port, api_key, updated_at}` per agent. Read by all ctrlpi projects, updatable by any. |
| `~/.ctrlpi/mcp-config.json` | this server | `mcp` (its own HTTP-mode `api_key`, `ip`, `port`) and `agents` whitelist/blacklist. |

When reading `agents-config.json`, `ctrlpi-mcp` also checks if `/var/lib/homebridge/ctrlpi-agents-config.json` exists; if so, it reads it (read-only) and reconciles agents whose `updated_at` date/time is newer. It never writes to the Homebridge path.

**`--config <folder>`** overrides the directory for both files.

### Agent whitelist/blacklist

The shared `agents-config.json` defines agents. `mcp-config.json` may filter this list:

```json
{ "agents": { "whitelist": ["pi5", "z2w"], "blacklist": ["z2w"] } }
```

Tools only see agents that survive the filter. `mcp_agents_list` won't list others, preventing access.

## Setup & Running

Requires Node.js 20+ (uses the built-in `fetch`). No dependencies, nothing to install.

```bash
npm start                          # stdio MCP server (default)
npm start -- --mcp http            # Streamable HTTP at /mcp, bound to 0.0.0.0 (all interfaces), default port 8315
npm start -- --mcp http --host 127.0.0.1   # bound to loopback only
npm start -- --mcp http --host 0.0.0.0 --port 8315
```

A flag without a valid value (`--port`, `--host`, `--rescan`, `--config`) exits with code 2 and a message (`flagValue()` / `intFlag()`).

### Flags

| Flag | Applies to | Effect |
|---|---|---|
| _(none)_ | - | Runs the stdio MCP server. |
| `--mcp stdio\|http` | transport | `http` runs Streamable HTTP transport at `POST /mcp` instead of stdio (the default). The old `--http` is ignored; the old `--local` exits with code 2 (use `--host 127.0.0.1`). |
| `--host <ip>` | `--mcp http` | Explicit bind address (default `0.0.0.0`). |
| `--port <n>` | `--mcp http` | HTTP listen port (default `8315`). |
| `--no-scan` | setup | Disables the automatic LAN sweeps (startup and hourly). A first run with no `agents-config.json` still sweeps once; `mcp_agents_list(rescan=true)` still sweeps. |
| `--rescan <n>` | setup | Minutes between automatic sweeps (default 60); `0` turns them off like `--no-scan`. |
| `--rotate-keys` | setup | Re-keys an agent still on the shipped default key. |
| `--config <folder>` | config | Keep config files in this folder instead of `~/.ctrlpi/`. |

HTTP mode requires `Api-Key` header matching `mcp.api_key` from `mcp-config.json`. Stdio mode needs no auth. Besides `/mcp` (or `/mcp/`), HTTP mode serves `GET /hello` (no key: `{"service": "ctrlpi-mcp", "key": <true once a key other than the default is set>}`, how `ctrlpi-remote` finds it) and `POST /remote-config` (`Api-Key: <current>`, `{"api_key": "<new>"}`: `200 {key_set}`, `403` wrong key or foreign origin, `400` empty, default, over 128 or not printable ASCII, `405`, `413` over 4 KB, `500` not saved; it never claims a key). Every other path is a `404`; a request carrying an `Origin` header is accepted only from a `localhost` or IP-address origin (`originAllowed()`, against DNS rebinding).

## Architecture

Everything lives in **`ctrlpi-mcp.js`**:

1. **Agent discovery** - `sweep()` starts at launch and repeats hourly, in the background: the transport answers at once, `callAgent()` waits for a running sweep when it can't find the agent, and `mcp_agents_list` waits for one before listing. Concurrent callers share one sweep (`sweepPromise`). `scanForAgents()` probes the local /24 for an unauthenticated `/hello`, plus `127.0.0.1:9314-9319` for the mock agents used in self-testing. A new agent still on the default key keeps it, or gets a random one with `--rotate-keys`; one that refuses the default key is stored with an empty `api_key` for the user to fill in. Discovered agents are merged into `agents-config.json` without overwriting existing entries. Setup runs non-interactively.
2. **Config / agent lookup** - `loadConfig()` re-reads `agents-config.json` on every access. Agent names match case-insensitively (`sameName()`). When `mcp_config_write` or `mcp_config_load` changes an agent's `name` or `api_key`, `syncAgentEntry()` records it in `agents-config.json` (after any running sweep, so the sweep can't save over it).
3. **`callAgent()`** - The single HTTP proxy helper. Resolves the named agent, sends requests with the agent's `Api-Key`.
4. **MCP tools** - The `TOOLS` array defines 20 tools: `mcp_agents_list`, `mcp_gpio_read`, `mcp_gpio_write`, `mcp_gpio_scan`, `mcp_gpio_config`, `mcp_gpio_watched`, `mcp_sensor_config`, `mcp_sensor_read`, `mcp_script_list`, `mcp_script_read`, `mcp_script_write`, `mcp_script_run`, `mcp_config_read`, `mcp_config_write`, `mcp_config_load`, `mcp_agent_restart`, `mcp_agent_upgrade`, `mcp_agent_logs`, `mcp_bridge_config_read`, `mcp_bridge_config_write`.
5. **`dispatch(msg)`** - The JSON-RPC core. Handles `initialize`, `ping`, `tools/list`, and `tools/call`. Unknown methods return `-32601`.
6. **Transports** - `runStdio()` reads newline-delimited JSON on stdin and, when stdin closes, finishes the requests already read before exiting. `runHttp()` runs `http.createServer()` for POST `/mcp`.
7. **`main()`** - Starts the background sweep and timer, then the HTTP or stdio transport.

## Agent discovery & reconciliation

Discovery handles three jobs:

| Job | When | What it does |
|---|---|---|
| **reconcile** | 1st | Repairs `ip` for agents that moved on the network (e.g., new DHCP lease). Adds nothing. |
| **rotate** | 2nd | Re-keys an agent still on the shipped default key (`--rotate-keys` only). |
| **search** | 3rd | Adds agents not on file. Runs after reconcile. |

An agent's stored key only goes on the wire to a new address once the old address is confirmed dead. Adopting a moved agent tries the default key first.
The timer repeats `sweep()` hourly (`--rescan <n>`) to pick up agents switched on later.

**Trust on first use (HTTP key):** `adoptHttpKey()` takes the first different key any caller presents when `mcp.api_key` is still the default `your-mcp-key`, sets it in `mcp-config.json`, and accepts only it afterwards.

## Bridge config files

`mcp_bridge_config_read` and `mcp_bridge_config_write` handle the config of the three smart home bridges **on this host only** (a bridge on another machine is reached through a ctrlpi-mcp running there, over `ctrlpi-remote`). `bridge` picks the file, always a fixed path, never one a client gives:

| `bridge` | File | Applies |
|---|---|---|
| `matter` | `matter-config.json` beside `mcp-config.json` (follows `--config`); pairing in `matter.json` | the bridge's own `reload.js` restarts it about 20 s after the last change |
| `homekit` | `homekit-config.json`, same folder; pairing in `homekit.json` | same |
| `homebridge` | only the `"platform": "ctrlPi"` entry (or `homebridge-ctrlpi.ctrlPi`) of Homebridge's `config.json`: `/var/lib/homebridge/config.json`, else `~/.homebridge/config.json` when only that exists, `MCP_HOMEBRIDGE_CONFIG` for the tests. Pairing: the file's `bridge` block and the entry's `_bridge` (name, username, pin, port only) | never restarted: the result tells the user to restart Homebridge |

- **Read** (`what`: `config`, `pairing`, `fields`): `config` returns the config with every `api-key` / `api_key` / `apiKey` masked as `********` (`maskKeys()`), a 16-hex `hash` of the file text, the `readme` URL on ctrlpi.com and how a change applies. `fields` returns `bridge-fields.md`, the field reference shipped in the package (`files` in `package.json`).
- **Write**: the whole config (for Homebridge, the whole ctrlPi entry; every other part of that file is kept). The `hash` from the read is required whenever the file exists (a stale one is refused, since the bridges and the Homebridge UI write these files too). A masked key takes the stored one back (`unmaskKeys()`; a mask with nothing behind it is refused), text fields are stored as text (`bridgeTextFields()`), and only the outline is checked (`bridgeConfigError()`: an object, `devices` an array of objects, ports 1-65535): the per-device rules are each bridge's own, and it skips and logs a bad device. The old file is copied to `<file>.bak` (mode 0600) first; a failed backup stops the write. Matter and HomeKit files are written through a temp file and a rename, keeping the file's mode; **Homebridge's is written in place**, so it keeps Homebridge's owner and mode (a rename would leave it owned by this server's user, and Homebridge could no longer save it). An entry sent back without `_bridge` keeps the stored one (it holds the child bridge's pairing).
- **Permissions**: a refused read or write (`EACCES`, `EPERM`, `EROFS`) answers `permissionMessage()`: the file or folder, its owner and mode, the user ctrlpi-mcp runs as, and what to change.
- **`bridge-fields.md`** is a summary of the bridges' READMEs and `validation.js` / `validation.ts`: a device type or field change in `ctrlpi-matter`, `ctrlpi-homekit` or `homebridge-ctrlpi` updates it too.

## Tests

`npm test` runs `test/ctrlpi-mcp.test.js` against `mock_agent.py` (Python 3). The bridge tool tests use a temporary `--config` folder and `MCP_HOMEBRIDGE_CONFIG`, never the real files. The discovery tests set `MCP_BRIDGE_SCAN_LAN=0`, which limits a sweep to the localhost mock agents on 9314-9319, so they never probe the real /24 (on a Mac or on CI). Tool errors come back with `isError: true` (`toolResult()`). Keys, names, URLs and scripts in tool arguments are sent as text (`asText()` / `textFields()`), so an AI that passes `api_key: 4242` sets `"4242"`.
