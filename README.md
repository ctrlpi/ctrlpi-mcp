# ctrlPi MCP

[![Platform: Cross-Platform](https://img.shields.io/badge/platform-Cross--Platform-006400.svg)](#requirements)
[![Version 0.9.71](https://img.shields.io/badge/version-0.9.71-blue.svg)](https://github.com/ctrlpi/ctrlpi-mcp/tags)
[![Node 20+](https://img.shields.io/badge/node-20%2B-blue.svg)](https://nodejs.org/)
[![Auth: Api-Key](https://img.shields.io/badge/auth-Api--Key-orange.svg)](#authentication)
[![Agents: Pi, Pico & ESP32](https://img.shields.io/badge/agents-Pi%2C%20Pico%20%26%20ESP32-006400.svg)](#requirements)
[![Protocol: MCP](https://img.shields.io/badge/protocol-MCP-006400.svg)](#tools)
[![License: MIT](https://img.shields.io/badge/license-MIT-188038.svg)](LICENSE)
![Status: Beta](https://img.shields.io/badge/status-Beta-red.svg)
[![Build Status](https://github.com/ctrlpi/ctrlpi-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/ctrlpi/ctrlpi-mcp/actions)

An MCP (Model Context Protocol) server that lets an AI agent (e.g. Claude Desktop) control one or more GPIO agents through an ordinary conversation. It is a thin API proxy: every agent tool targets an agent and calls its REST API, forwarding that agent's own `Api-Key`. Two more tools read and write the config files of the ctrlPi smart home bridges on the same machine. Runs on a Mac, a Raspberry Pi, or any Linux box, secured with API key authentication, zero npm dependencies.

> Looking for the GPIO servers themselves, or Apple HomeKit and Google Home? See the [Related projects](#related-projects) below.

Runs on a Mac, a Raspberry Pi, or any Linux box, secured with API key authentication, zero npm dependencies.

```
Claude Desktop · ctrlpi-remote · any MCP client
        │  MCP: STDIO or HTTP /mcp (:8315)
        ▼
  ctrlpi-mcp
        │  REST + Api-Key
        ▼
  Pi · Pico W · ESP32 agents (:8314)
```

## Quick start

Requires Node.js 20 or newer and at least one GPIO agent on your LAN ([`pi-gpio-api`](https://github.com/ctrlpi/pi-gpio-api), [`pico-gpio-api`](https://github.com/ctrlpi/pico-gpio-api) or [`esp32-gpio-api`](https://github.com/ctrlpi/esp32-gpio-api)).

In Claude Desktop, open **Plugins** in the sidebar, choose **Add > Add marketplace** and enter:

```
ctrlpi/claude-plugins
```

The marketplace appears as `ctrlpi`; install `ctrlpi-mcp` from it. Then ask "What agents do I have?".

The first launch finds your agents on the LAN by itself (see [Agent discovery](#agent-discovery)).

From source: `git clone https://github.com/ctrlpi/ctrlpi-mcp.git`, then `npm start` in the folder.

## Tools

Then just ask, for example:

- "What agents do I have?"
- "Turn on the garage relay for 5 seconds."
- "Read the temperature sensor on the shed Pico."
- "Which pins is garage-pi watching?"

Every tool except `mcp_agents_list` and the two bridge tools takes an `agent` argument naming an entry from the shared `~/.ctrlpi/agents-config.json`.

**Agents and pins**

| Tool | Description |
|------|-------------|
| `mcp_agents_list(rescan)` | List all configured agents with `name`, `ip`, `port`, `online` (live `/hello` probe), `type` (`pi` / `pico` / `esp32`), `version` (from `/config/read`) and `has_default_key` (still on the shipped agent key), plus `last_updated_at`: when the agent list was last saved, UTC `YYYY-MM-DD HH:MM:SS`. Unreachable agents are listed too, marked `online=false`. The LAN is swept automatically every hour to find new agents. Pass `rescan=true` to sweep it right now (it takes 10 seconds or more, so use it only when looking for new hardware). |
| `mcp_gpio_read(agent, name_or_gpio)` | Read a pin by number or name. Pass `"all"` to read every configured pin. |
| `mcp_gpio_write(agent, name_or_gpio, value, duration)` | Write `"0"`, `"1"`, `"on"`, `"off"` or `"toggle"`. Optional `duration` (seconds) pulses the pin and reverts it; a pin's configured `max` clamps that, and supplies it when no duration is given. |
| `mcp_gpio_config(agent, gpio, name, type, init, pullup, max, reversed, watched, script)` | Configure a pin. Same fields as the agent's REST config endpoint, `script` included: a script from the agent's `scripts/` folder to run when the pin's value changes, `[on:\|off:]<file> [args]` (agent 0.9.50 or later; an empty string clears it). |
| `mcp_gpio_watched(agent)` | List the GPIO pins that are currently being actively watched (emitting hardware interrupts/webhooks). |
| `mcp_gpio_scan(agent)` | Scan every hardware pin (BCM 2-27 on a Pi, GP0-GP28 on a Pico, every usable pin of the chip on an ESP32). |

**Sensors**

| Tool | Description |
|------|-------------|
| `mcp_sensor_config(agent, name, script, remove)` | Configure a named sensor. `script` is `"<file> [args...]"`: a bare filename in the agent's `scripts/` folder, letters/digits-only args. A shell script on a Pi, a `.py` the agent execs in-process on a Pico or ESP32. Pass `remove=true` to delete it. |
| `mcp_sensor_read(agent, name)` | Read one sensor by name, or every configured sensor merged into one object when `name` is omitted. |

**Scripts**

| Tool | Description |
|------|-------------|
| `mcp_script_list(agent)` | List the files in the agent's `scripts/` folder (`name`, `size`, `modified`), plus `write`: `enabled`, `default_key` (writes refused until the agent's key is changed) or `locked`. |
| `mcp_script_read(agent, name)` | Read one file from `scripts/`. |
| `mcp_script_write(agent, name, content, remove)` | Create or overwrite a file in `scripts/` (a bare filename of up to 32 characters), or delete it with `remove=true`. Refused while the agent has the default key or a `write.lock` file is there. Writing `write.lock` locks script writes, and this tool can't remove it; a script run with `mcp_script_run` can, as can a shell (Pi) or USB (Pico, ESP32). |
| `mcp_script_run(agent, name, args)` | Run a file from `scripts/` and return `exit_code` and `output`: its stdout on a Pi (`.py` with Python, anything else with `sh`, killed past the agent's `script_timeout`, 20 s by default), its `read(*args)` or `result` on a Pico or ESP32. On a Pico or ESP32 a run past `script_timeout` resets the board (agents 0.9.70 or later). Letters/digits-only args. Needs agents on 0.9.28 or later. |

**Config**

| Tool | Description |
|------|-------------|
| `mcp_config_read(agent)` | Read the agent's full config: `notifications`, `bridges`, `settings`, `sensors`, `gpios`, plus the live `agent` block. |
| `mcp_config_write(agent, name, api_key, webhook_url, webhook_key, docs_enabled, logs_enabled, log_days, script_timeout)` | Update config fields, named ungrouped (the agent routes each into its group). `script_timeout` (agents 0.9.70 or later) sets how many seconds a script may run (`0`-`600`, default `20`, `0` = no limit). Changing the agent's `api_key` takes effect immediately, and the bridge automatically updates its entry in the shared `agents-config.json` to match. |
| `mcp_config_load(agent, config)` | Load a whole config onto the agent. Pass `{}` to reset it, keeping only its API key. |

**Agent control**

| Tool | Description |
|------|-------------|
| `mcp_agent_restart(agent, reboot)` | Restart the agent's process. `reboot=true` reboots the whole device instead (a Pi, Pico or ESP32; an agent running on a Mac restarts the process). |
| `mcp_agent_upgrade(agent)` | Upgrade the agent to the latest release, then restart it. A Pi re-downloads the release and reinstalls dependencies; a Pico or ESP32 downloads the new files over WiFi and resets. |
| `mcp_agent_logs(agent)` | Read the last 50 lines of the agent's log. |

**Smart home bridges (on this machine)**

| Tool | Description |
|------|-------------|
| `mcp_bridge_config_read(bridge, what)` | Read the config of a bridge on the machine this server runs on: `matter` (`ctrlpi-matter`) or `homebridge` (the ctrlPi entry of Homebridge's `config.json`). `what`: `config` (default) returns the config with every key masked as `********`, a `hash` for the write, the bridge's README link and how a change applies; `pairing` returns the pairing codes; `fields` returns the field reference for every device type. |
| `mcp_bridge_config_write(bridge, config, hash)` | Replace the config (for Homebridge, only the ctrlPi entry) using the `hash` from the read; refused if the file changed since. Leave a masked key as `********` to keep it. The old file is kept as `<file>.bak`. Matter reloads by itself within about 20 seconds; Homebridge is never restarted, and the result says to restart it. |

A file this server can't read or write (Homebridge's `/var/lib/homebridge/config.json` belongs to the `homebridge` user) answers with its owner, its mode and the user `ctrlpi-mcp` runs as.

Tools return the agent's JSON response as text, or an `Error: ...` string flagged with `isError` when the agent is unknown, unreachable, or answers with an error status.

## Install & run on a Raspberry Pi or another machine

Use Streamable HTTP when the machine that can reach your agents is not the one running Claude, a Pi on the same LAN, say. Start it there:

```sh
npx ctrlpi-mcp --mcp http
```

Or install it, so it starts without fetching anything:

```sh
npm install ctrlpi-mcp
cd node_modules/ctrlpi-mcp
npm start -- --mcp http
```

An installed copy can be upgraded with `npm install ctrlpi-mcp@latest` in the same folder. The config lives in `~/.ctrlpi/`, so a reinstall keeps it.

It listens on port **8315** on every interface, so any client on the LAN reaches it at `http://<host>:8315/mcp`. `--host 127.0.0.1` keeps the listener on loopback instead.

On the desktop, install `ctrlpi-remote` from the `ctrlpi/claude-plugins` marketplace, or add [ctrlpi-remote](https://github.com/ctrlpi/ctrlpi-remote) to any MCP client:

```json
{
  "mcpServers": {
    "ctrlpi-mcp-remote": { "command": "npx", "args": ["-y", "ctrlpi-remote", "ctrlpi-mcp"] }
  }
}
```

ctrlpi-remote finds ctrlpi-mcp on your network and claims its key the first time. Nothing else to set.

Use the local plugin or the remote one, not both: they would control the same agents. To keep the local one, leave ctrlpi-mcp out of the remote one with `"targets"` in `~/.ctrlpi/remote-config.json`. Restart Claude Desktop after saving.

To keep it running, start it under [PM2](https://pm2.keymetrics.io) from the installed folder (`node_modules/ctrlpi-mcp`):

```sh
pm2 start ctrlpi-mcp.js -- --mcp http && pm2 save
```

If you need to install PM2, use:

```sh
npm install -g pm2 && pm2 startup
```

> **Key, no TLS:** `/mcp` accepts only the claimed key, and the first caller to connect with a key of its own claims it, so claim it right after you start the server (see [Authentication](#authentication)). The HTTP transport speaks plain HTTP, so the key travels as plaintext: use a trusted LAN, do not expose port 8315 directly to the internet, and tunnel it if you need remote access. The key is exclusively read from the `Api-Key` header, which keeps it out of shell history and proxy logs.

## Other clients

**Claude Desktop, without the plugin.** Open Claude Desktop's **Settings → Developer → Edit Config**, which opens `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS or the equivalent file on Windows or Linux, and add the server under `mcpServers`:

```json
{
  "mcpServers": {
    "ctrlpi": {
      "command": "npx",
      "args": ["-y", "ctrlpi-mcp"]
    }
  }
}
```

Restart Claude Desktop and the tools are there.

**Cursor.** Add the server under `mcpServers` in `~/.cursor/mcp.json` (or `.cursor/mcp.json` inside a project), with `npx` as the command and `-y ctrlpi-mcp` as its arguments; for a bridge in HTTP mode on another machine, use the `ctrlpi-remote` JSON under *Install & run on a Raspberry Pi or another machine*.

**Claude Code.** Claude Code speaks both transports directly, so it can also skip `ctrlpi-remote`. Pick one.

stdio, where Claude Code launches its own copy:

```bash
claude mcp add ctrlpi -- npx -y ctrlpi-mcp
```

Streamable HTTP, attaching to a bridge already running with `--mcp http`:

```bash
claude mcp add ctrlpi --transport http http://<host>:8315/mcp --header "Api-Key: your-mcp-key"
```

**Clients that only speak stdio.** Use [mcp-remote](https://github.com/geelen/mcp-remote) with `npx -y mcp-remote http://<host>:8315/mcp --allow-http --header "Api-Key:<your-mcp-key>"`. Unlike ctrlpi-remote, it does not find the server or claim its key for you.

## Options

Run it with `npx -y ctrlpi-mcp`, passing flags after the name (`npx ctrlpi-mcp --mcp http`), or from a clone with `npm start`, passing flags after `--` (`npm start -- --mcp http`). The flags below are identical either way, and one given without a valid value (say `--port` with no number) stops the server with an error.

**stdio** is the default and communicates directly over standard input/output: the transport is the process's own stdin and stdout, and the client that launched it owns both. Everything the server would print goes to stderr instead, because stdout is the protocol channel. This is the mode Claude Desktop uses.

**`--mcp http`** serves Streamable HTTP at `POST /mcp` on port **8315**, one above the agents' own 8314, for a client that cannot launch a local process or sits on another machine. It is a server: it stays up, holds a port, and requires `mcp.api_key` from every caller (see [Authentication](#authentication)).

No environment variables are needed: everything is set with the flags below or in the config files.

| Flag&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Effect |
|:---------------------|:-------|
| *(none)*             | Runs the stdio MCP server, the default transport. |
| `--mcp stdio\|http`  | `http` serves Streamable HTTP at `POST /mcp` instead of stdio, on all interfaces (`0.0.0.0`). |
| `--host <ip>`        | Explicit bind address, for example `127.0.0.1` for loopback only. |
| `--port <n>`         | Listen port (default `8315`). |
| `--rotate-keys`      | Replace the shipped default key on any agent still using it with a random one, and record the date under `key_set`. |
| `--no-scan`          | Turn off the automatic LAN sweeps, at startup and hourly. A first run with no config still sweeps once, since there would be no agents at all otherwise. An explicit `mcp_agents_list(rescan=true)` still sweeps. |
| `--rescan <n>`       | Minutes between the automatic sweeps (default `60`). `0` turns them off, like `--no-scan`. |
| `--config <folder>`  | Keep both config files in this folder instead of `~/.ctrlpi/`. |

## Requirements

- **Node.js 20 or newer**, with `node` and `npx` on your PATH (take the LTS build from [nodejs.org](https://nodejs.org/en/download) if you do not have it). Nothing else is needed: the MCP protocol (JSON-RPC 2.0 over stdio or Streamable HTTP) is hand-rolled on Node built-ins, so the package has zero dependencies.
- macOS, Windows, Linux or Raspberry Pi OS.
- **At least one GPIO agent** reachable on your LAN: a `pi-gpio-api` Pi, a `pico-gpio-api` Pico W, or an `esp32-gpio-api` ESP32. This bridge is a control plane that drives them remotely.

## Authentication

Two independent keys are in play, and they are never the same one:

| Key | Where it lives | What it does |
|---|---|---|
| `mcp.api_key` | `~/.ctrlpi/mcp-config.json` | Gates **this server** in `--mcp http` mode. Sent as an `Api-Key` header, the only form accepted. Starts as `your-mcp-key` and is claimed on first use, below. |
| `agents[].api_key` | `~/.ctrlpi/agents-config.json` | Each **agent's** own key, forwarded on every proxied REST call. Never sent to an MCP client. |

**stdio mode needs no key at all**: the transport is the process's own stdin/stdout, so whoever launched it already has that access.

### Claiming the HTTP key

While `mcp.api_key` is still the shipped `your-mcp-key`, the **first caller to present a different key claims it**: that key is written to `mcp-config.json` with the date under `mcp.key_set`, and from that moment it is the only key accepted. Just connect with the secret you want to use and it becomes the secret.

This is trust on first use, so the window is exactly as safe as your network during it: whoever reaches the port first sets the key. Set `mcp.api_key` by hand to skip the window, and keep `--http` off an untrusted LAN until a key is in place. Once claimed, the key changes only by editing the file, or through `POST /remote-config` (below).

`GET /hello` (no key) answers `{"service": "ctrlpi-mcp", "key": true|false}`; `key` is false while the server is still on the default. `POST /remote-config` with the current key and `{"api_key": "<new>"}` changes the key. [ctrlpi-remote](https://github.com/ctrlpi/ctrlpi-remote) uses both to reach a ctrlpi-mcp running on a Pi.


A request from a web browser is accepted only from a `localhost` or IP-address page (its `Origin` header), so a web page cannot reach the bridge through a domain pointed at your network (DNS rebinding). MCP clients that are not browsers send no `Origin` and are unaffected.

> **No TLS.** See the "Key, no TLS" warning under *Install & run on a Raspberry Pi or another machine*.

## Configuration

> **Where the config lives:** in `~/.ctrlpi/`, always - never next to `ctrlpi-mcp.js`, however you started it. Pass `--config <folder>` to keep both somewhere else; they are always named the same and always sit together.

Two files. Neither ships with the package: the first run builds both from a LAN scan, so there is no template to copy.

**`~/.ctrlpi/agents-config.json`** - the agents, shared with every other ctrlPi project:

```json
{
    "agents": [
        { "name": "garage-pi", "ip": "192.168.1.50", "port": 8314,
          "api_key": "a1b2c3d4e5f60718293a4b5c", "key_set": "2026-08-20 14:23:13", "updated_at": "2026-08-20 14:23:13" },
        { "name": "shed-pico", "ip": "192.168.1.51", "port": 8314,
          "api_key": "shed-pico-secret-key", "updated_at": "2026-08-20 14:25:00" }
    ]
}
```

When reading shared agents, `ctrlpi-mcp` also checks if `/var/lib/homebridge/ctrlpi-agents-config.json` exists; if so, it reads it (read-only) and reconciles agents whose `updated_at` date/time is newer. It never writes to the Homebridge config file.

**`~/.ctrlpi/mcp-config.json`** - what only this server owns:

```json
{
    "mcp": { "api_key": "your-mcp-key" },
    "agents": { "whitelist": [], "blacklist": [] }
}
```

| Field | File | Description |
|-------|------|-------------|
| `mcp.api_key` | `mcp-config.json` | Secret required to reach this server **in HTTP mode**. Ignored in stdio mode. Starts as `your-mcp-key` and is claimed on first use (see [Claiming the HTTP key](#claiming-the-http-key)). |
| `mcp.key_set` | `mcp-config.json` | When `mcp.api_key` was claimed, UTC `YYYY-MM-DD HH:MM:SS`. Absent if the key was set by hand. |
| `agents.whitelist` / `agents.blacklist` | `mcp-config.json` | Optional. Agent **names** this server may drive: a whitelist keeps only those, a blacklist drops those, both means whitelist minus blacklist, neither means all of them. Tools exclusively see agents permitted by the filter, ensuring only approved agents can be addressed. |
| `agents[].name` | `agents-config.json` | Unique name used to target the agent in every tool call. |
| `agents[].ip` | `agents-config.json` | LAN IP or hostname of the agent's REST server. |
| `agents[].port` | `agents-config.json` | REST port (optional, default `8314`). |
| `agents[].api_key` | `agents-config.json` | That agent's own `Api-Key`, forwarded on every proxied request. |
| `agents[].key_set` | `agents-config.json` | When `api_key` was last set by `--rotate-keys`, UTC `YYYY-MM-DD HH:MM:SS`. Absent on an agent whose key this app never set. Anything that changes an agent's key should update it. |
| `agents[].updated_at` | `agents-config.json` | Date and time the agent record was created or updated, UTC `YYYY-MM-DD HH:MM:SS`. |

Both files are re-read on every tool call, so adding, removing or re-keying an agent by hand takes effect without a restart. The filter is applied only to what tools see: discovery always saves the full shared list, so narrowing it here strictly preserves other projects' agents in the shared list.

The bridge tools also write, when asked, `matter-config.json` in the same folder and the ctrlPi entry of Homebridge's `config.json`, each with a `.bak` copy beside it.

## Agent discovery

The agent list keeps itself current. **Every start sweeps the local /24, and so does every hour after that**, so an agent switched on later is picked up without anyone restarting anything. The sweep runs in the background, so the server answers at once; a tool that names an agent the sweep has not filed yet waits for it. The first launch writes every agent it finds to `~/.ctrlpi/agents-config.json`, recorded on its shipped default key unless you run with `--rotate-keys` (see [Options](#options)). Once your setup has settled, `--no-scan` turns the sweeps off; take it out again the day something moves.

Each sweep is one scan feeding three passes, in this order:

1. **Repair** the address of any agent that moved. Agents take new DHCP leases (a Pico nearly always does on reset), which otherwise breaks every call to it.
2. **Rotate** the key of anything still on the shipped default, with `--rotate-keys` only.
3. **Add** whatever is left that isn't on record yet.

Repair runs first on purpose: an agent that merely moved is not a new agent, and adding it before its address is fixed would file it twice, the second time as `<name>-<octet>`.

Newly found agents are filed under whichever key applies. Setup decisions are made autonomously using command-line flags, accommodating MCP clients that launch the server without a console.

- It still accepts the shipped **default** key (`your-secret-key`). With `--rotate-keys`, a random key is written to the agent (`POST /config/update`), verified by reading back with it, then saved here with today's date in `key_set`. Without the flag the agent is recorded on the default key, untouched.
- The default key is **refused**, so the agent already has a key of its own that this app has no way to read. It is saved without a key, requiring manual configuration of `api_key`.

`--rotate-keys` also revisits agents **already on file** that are still on the default key, so adding the flag later secures a setup that was first discovered without it. It is safe to leave on permanently: an agent that already has a key of its own is never touched, which makes repeat runs a no-op.

An agent's key is only ever changed when this app can save the result, so a rotation that cannot be recorded never happens - the alternative locks that agent out of every other ctrlPi tool.

A moved agent is adopted only after the **old** address stops answering, and it is checked with the public default key first - its own key is only ever offered once the old address is confirmed dead, so a device that merely took a familiar name is never handed that agent's key.

If two devices answer to one name, that is reported as a possible **cyber attack**. When the configured address is still alive it is treated as genuine and the other is renamed on the device (only if it accepts the default key); when it is also dead, nothing is changed - there is no safe way to tell which is which.

## Why no webhook listener?

ctrlpi-mcp is an inbound control plane only; it never receives the agents' webhooks, by design:

- **Push can't wake the model.** MCP clients invoke the server, not the other way round; a webhook arriving here couldn't start a Claude conversation, so a listener wouldn't make the AI reactive. Reactive automation is the bridges' job (`ctrlpi-matter` :8317, `homebridge-ctrlpi` :8318).
- **Lifecycle.** In stdio mode the server only lives while the MCP client session is open, so events outside a session would be lost.

## Related projects

- **[`pi-gpio-api`](https://github.com/ctrlpi/pi-gpio-api)**: Raspberry Pi GPIO REST server that reads inputs and drives outputs (and named sensors) over an HTTP API.
- **[`pico-gpio-api`](https://github.com/ctrlpi/pico-gpio-api)**: Raspberry Pi Pico W port of the GPIO REST server, with the same endpoints, wire format, and auth.
- **[`esp32-gpio-api`](https://github.com/ctrlpi/esp32-gpio-api)**: ESP32 port of the GPIO REST server for MicroPython, with the same endpoints, wire format, and auth.
- **[`homebridge-ctrlpi`](https://github.com/ctrlpi/homebridge-ctrlpi)**: A Homebridge plugin that brings Raspberry Pi, Pico W, and ESP32 GPIO into Apple Home, by driving one or more GPIO agents over their REST API.
- **`ctrlpi-matter`** *(coming soon)*: Matter bridge that exposes GPIO pins and sensors to any Matter platform (Apple Home, Google Home, Alexa, Home Assistant), driven over the agents' REST API.
- **[`ctrlpi-cli`](https://github.com/ctrlpi/ctrlpi-cli)**: Command-line interface for interacting with ctrlPi agents, with shared agent configuration.
- **[`ctrlpi-lab`](https://github.com/ctrlpi/ctrlpi-lab)**: A local browser dashboard for your ctrlPi setup. Test GPIO and sensor endpoints, watch webhook events, and tail agent logs.
- **[`pico-bay`](https://github.com/ctrlpi/pico-bay)**: Web app and MCP server for managing MicroPython and CircuitPython boards, such as the Raspberry Pi Pico and ESP32, over USB.
- **[`pi-bay`](https://github.com/ctrlpi/pi-bay)**: A local web app and MCP server for Raspberry Pi boards over the network. Edit files, open a remote terminal, and manage your Pi remotely.

## Tests

The MCP server includes an integration test suite that runs against a mock agent. Note: running the tests requires Python 3 installed locally for the mock server (`mock_agent.py`).

Run the test suite with:

```bash
npm test
```

## License

[MIT](LICENSE)
