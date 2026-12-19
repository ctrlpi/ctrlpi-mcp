# Bridge config fields

The config files of the three ctrlPi smart home bridges, as `mcp_bridge_config_read` and `mcp_bridge_config_write` see them. `ctrlpi-matter` and `ctrlpi-homekit` share every device type and field of the Homebridge plugin `homebridge-ctrlpi`, with the differences listed below. Keep this file in step with the bridges' READMEs and `validation.js` / `validation.ts`.

Full documentation with examples: https://ctrlpi.com/readme/ctrlpi-matter, https://ctrlpi.com/readme/ctrlpi-homekit, https://ctrlpi.com/readme/homebridge-ctrlpi

## The files

| Bridge | Config | Applying a change | Pairing |
|---|---|---|---|
| `matter` | `matter-config.json` beside `mcp-config.json` (`~/.ctrlpi/`) | automatic: the bridge restarts about 20 s after the last save, if the file is valid JSON and differs from what runs | `matter.json`: `manualPairingCode`, `qrPairingCode` |
| `homekit` | `homekit-config.json`, same folder | automatic, as above | `homekit.json`: `manualPairingCode` (the HAP setup code), `qrPairingCode` (the `X-HM://` URI) |
| `homebridge` | the `"platform": "ctrlPi"` entry in Homebridge's `config.json` (`/var/lib/homebridge/config.json`, else `~/.homebridge/config.json`) | restart Homebridge (its UI, or `sudo hb-service restart`) | Homebridge's `bridge` block (`name`, `username`, `pin`), and the entry's own `_bridge` when the plugin runs as a child bridge |

Agents (`name`, `ip`, `port`, `api_key`) are never defined here: they live in the shared `agents-config.json` (`mcp_agents_list`). A bridge config only narrows that list.

**Bad devices are skipped, not guessed at.** Each bridge checks every device when it starts: one that breaks a rule (a missing `gpio`, an unknown device type, a duplicate `name`, a value out of range) is left out, with the reason in the bridge's log, and the rest load.

## Top-level fields

`matter` and `homekit`:

| Field | Type | Description |
|---|---|---|
| `name` | string | Bridge name in the apps (default `Matter` / `Homekit`). It seeds the bridge's identity: renaming a paired bridge drops the pairing. |
| `devices` | array | Required. The devices, see below. |
| `agents` | object | Optional filter: `{ "whitelist": [names], "blacklist": [names] }`, exact agent names. |
| `api-key` | string | Default agent key for agents without their own. Shown masked; send the mask back to keep it. |
| `webhook-port` | number | Listener port (default `8317` matter, `8316` homekit). |
| `webhook-host` | string | Address agents post events to (default: the LAN IP). |
| `sensor-interval` | number | Default seconds between sensor polls (default `900`). |
| `pin-check` | number | Minutes between reads of every watched pin, so a missed event still shows (default `10`, `0` off, up to `1440`). |

`homebridge` (the platform entry):

| Field | Default | Description |
|---|---|---|
| `platform` | `ctrlPi` | Always `ctrlPi`. |
| `name` | `ctrlPi` | The platform's name in the Homebridge log. |
| `devices` | `[]` | The devices, see below. |
| `agents` | no filter | `{ "mode": "none" \| "whitelist" \| "blacklist", "list": "pi5, shed" }`. |
| `rescan` | `60` | Minutes between agent sweeps, `0` off. |
| `pinCheck` | `10` | Minutes between reads of every watched pin, so a missed event still shows; `0` off, up to `1440`. |
| `sharedConfigPath` | `/home/pi/.ctrlpi/agents-config.json` | The shared agent list, read only. |
| `localConfigPath`, `webhookPort` | storage folder, `8318` | JSON only, rarely changed. |
| `_bridge` | none | Homebridge's child bridge settings. Kept as it is when a write leaves it out. |

## Device fields

The device type field is **`device`** in `matter` and `homekit`, **`accessory`** in `homebridge`. An entry with no `device` is inert in `matter` and `homekit` (listed at startup, builds nothing; the bridges add one for every named agent pin they find); an entry spelling it `type` is skipped. All field names are camelCase.

| Field | Type | Applies to | Description |
|---|---|---|---|
| `name` | string | all | Required, unique. The device's name in the apps and its identity: it is pushed to the agent as the pin's name, and renaming makes the apps see a new device. |
| `device` / `accessory` | string | all | The type, see the tables below. |
| `agent` | string | all | The agent's name. Required in `homebridge`; in `matter`/`homekit` a missing one falls back to the only agent, the `"default": true` one, or the first. |
| `gpio` | number | pin devices | The pin number (BCM on a Pi, GP on a Pico, GPIO on an ESP32). |
| `reversed` | boolean | pin devices | Active-low: invert the pin (default `false`). |
| `pullup` | string | inputs | `"up"` (default), `"down"` or `"none"`. |
| `pulse` | boolean | switch, fan, lightbulb, outlet, shades | Momentary: on drives the pin for `duration` seconds, then the agent reverts it. |
| `duration` | number | pulsed outputs | Pulse length in seconds (default `2`; `3` for a lock, `23` for a latching valve). |
| `tooLong` | number | outputs | Log a warning after this many minutes on. |
| `script` | string | pin devices | Optional (agents 0.9.50+): `"[on:\|off:]<file> [args]"`, a script in the agent's `scripts/` folder run when the pin changes. No prefix: runs on both, with `1` or `0` as its last argument. |
| `script` | string | temperature, humidity, lux | `"<file> [args]"`: the agent script that produces the reading. The bridge creates the sensor on the agent, named after the device (`Attic Temp` is `attic-temp`). |
| `field` | string | with a reading `script` | One field of a multi-field reading. |
| `interval` | number | sensor-backed | Seconds between polls (default `900`; `0` reads once at start). |
| `sensor` | string | `matter`/`homekit` only | Read an agent sensor that already exists instead of a pin or script: `"<name>[.<field>]"`, e.g. `"pi_stats.cpu"`. Also feeds inputs (`1`, `true`, `on`, `open` count as detected). |

Units: `duration`, `timeToOpen`, `timeToClose` and `interval` are seconds; `valveDuration`, a zone's `duration` and `tooLong` are minutes.

**Relays are active-low.** When a device drives a relay, set `reversed: true` on its pin, `closeReversed: true` on a close relay, and `reversed: true` on each irrigation zone, unless the user says the relay is active-high.

### Compound devices

| Type | Field | Description |
|---|---|---|
| `outlet` | `inUseGpio`, `inUseReversed` | Input saying something draws power (ignored by `matter`). |
| `garagedoor` | `openSensor`, `closeSensor` (+ `openSensorReversed`, `closeSensorReversed`) | Inputs high when fully open / fully closed. Use at least one. |
| | `timeToOpen`, `timeToClose` | Travel seconds (default `18`). |
| `lock` | `lockType` | `0` fail-secure strike (default), `1` fail-safe maglock, `2` motorized (`closeGpio` locks, `gpio` unlocks). |
| | `closeGpio`, `closeReversed` | Type 2: the lock relay. |
| | `lockedSensor`, `doorSensor` (+ `Reversed`) | Bolt-thrown input; door-closed input (locking is refused while open). |
| `valve` | `valveType` | `0` normally closed (default), `1` normally open, `2` latching (`gpio` pulses open, `closeGpio` pulses closed). |
| | `closeGpio`, `closeReversed` | Type 2: the close relay. |
| | `displayType` | `0` generic, `1` irrigation, `2` shower head, `3` faucet (not used by `matter`). |
| | `valveDuration` | Minutes until it closes itself (`0` none; default `20` in `matter`/`homekit`, `0` in `homebridge`; at most `60`). |
| | `inUseGpio`, `inUseReversed` | Position or flow sensor. |
| `shades` | `closeGpio`, `closeReversed` | The down relay; `gpio` is up. Required unless `pulse` is `true`. |
| | `pulse` | `matter`/`homekit`: `true` by default (pulse controller); `homebridge`: `false` by default (relays held while moving). |
| | `timeToOpen`, `timeToClose`, `openSensor`, `closeSensor` | Travel seconds (default `18`) and optional limit sensors. |
| `irrigation` | `zones` | `[{ "name", "gpio", "duration", "reversed" }]`, each zone a valve; `duration` in minutes (default `20`, at most `60`). No `gpio` of its own. |

## Device types

| Type | Kind | `matter` | `homekit` | `homebridge` |
|---|---|---|---|---|
| `switch`, `lightbulb`, `outlet`, `fan` | output | yes | yes | yes |
| `shades`, `valve`, `irrigation`, `lock`, `garagedoor` | compound output | yes | yes | yes |
| `contact`, `motion`, `occupancy`, `smoke`, `monoxide`, `dioxide`, `leak`, `indicator` | input | yes | yes | yes |
| `button` (aliases `onoff`, `touch` in `matter`/`homekit`) | input: single, double, long press | yes | yes | yes |
| `rain`, `freeze` | input | yes | no | no |
| `temperature` (alias `cpu_temp` in `matter`/`homekit`), `humidity`, `lux` | reading (`script` or `sensor`) | yes | yes | yes (`script` only) |
| `pressure` | reading in hPa | yes | no | no |
| `node_reset`, `sys_reboot` | switch: restart the bridge / reboot its host, no agent or `gpio` | yes | yes | no |

An input reads high as detected (a `contact`: high is open); set `reversed` for one that pulls low when triggered. An `indicator` shows an input as a read-only light.

## Examples

```json
{ "name": "Porch Light", "device": "lightbulb", "gpio": 17, "agent": "house" }
{ "name": "Front Door", "device": "contact", "gpio": 5, "pullup": "up", "agent": "house" }
{ "name": "Attic Temp", "device": "temperature", "script": "cpu-temp.sh", "interval": 60, "agent": "house" }
{ "name": "Garage", "device": "garagedoor", "gpio": 22, "closeSensor": 23, "agent": "house" }
{ "name": "Garden", "device": "irrigation", "agent": "house", "zones": [{ "name": "Lawn", "gpio": 5 }, { "name": "Beds", "gpio": 6, "duration": 10 }] }
```

In `homebridge` the same devices use `"accessory"` in place of `"device"`.
