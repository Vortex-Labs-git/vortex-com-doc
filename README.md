# Vortex Communication Docs

Reference documentation for how the Vortex App, the Vortex WebServer and Vortex Devices talk to each other.

## System overview

```mermaid
flowchart LR
    App["Vortex App"]
    Server["Vortex WebServer"]
    Device["Vortex Device"]

    App <-->|"1 · REST / WebSocket"| Server
    App <-->|"2 · WebSocket (direct)"| Device
    Server <-->|"3 · MQTT"| Device
```

## Documents

| # | Link | Between | Protocol |
|---|------|---------|----------|
| 1 | [App ↔ WebServer](docs/01-app-webserver/README.md) | Vortex App and WebServer | REST / WebSocket |
| 2 | [App ↔ Device (direct)](docs/02-app-device/README.md) | Vortex App and Vortex Device | WebSocket |
| 3 | [WebServer ↔ Device](docs/03-webserver-device/README.md) | WebServer and Vortex Devices | MQTT |

Docs 2 and 3 are written from the device firmware branches listed below, which are the source of truth. The Smart Switch has no release yet, so its sections are the specification its firmware is built to. See [firmware notes](docs/firmware-check.md) for known firmware issues and the impact on doc 1.

## Devices

| Device | ID prefix | Firmware repo |
|--------|-----------|---------------|
| Vortex WiFi Valve | `VA` | [vortex_valve_esp](https://github.com/Vortex-Labs-git/vortex_valve_esp/tree/v3.3) (`v3.3`) |
| Vortex Sensor Unit | `SU` | [vortex-sensor-unit](https://github.com/Vortex-Labs-git/vortex-sensor-unit/tree/v2.0) (`v2.0`) |
| Vortex Smart (Multi)Plug | `SP` | [vortex-multi-plug](https://github.com/Vortex-Labs-git/vortex-multi-plug/tree/v1.0) (`v1.0`) |
| Vortex Smart Switch | `SW` | [vortex-switch](https://github.com/Vortex-Labs-git/vortex-switch) (in development) |

## Messages shared across channels

The same payload often travels over more than one channel. For example, a valve edit goes App → WebServer over REST, then WebServer → Device over MQTT.

| Payload | 1 · App ↔ Server | 2 · App ↔ Device | 3 · Server ↔ Device |
|---------|------------------|------------------|---------------------|
| `set_valve_basic` | REST `control_device.php` | WebSocket | `wifi_valve/…/cmd_data` |
| `set_plug_basic` | REST `control_plug.php` | WebSocket | `smart_plug/…/cmd_data` |
| `set_switch_basic` | REST `control_switch.php` | WebSocket | `smart_switch/…/cmd_data` |
| Valve state (`get_controller`, `get_valvedata`, `get_limitdata`) | — | `valve_data` | `valve_basic_data` on `state_data` |
| Plug state (`base_A`/`base_B` · `get_data`) | — | `plug_basic_data` | `plug_basic_data` on `state_data` |
| Switch state (`switches[]` · `get_data`) | `device_basic_detail` (switch layout) | `switch_basic_data` | `switch_basic_data` on `state_data` |
| Sensor readings | `device_basic_detail` | `sensor_unit_info` | `sensor_unit_info` on `state_data` |
| Schedule + sensor rule | `set_valve_schedule` / `set_valve_sensor`, `set_plug_schedule` / `set_plug_sensor`, `set_switch_schedule` / `set_switch_sensor` | — | `set_valve_control` / `set_plug_control` / `set_switch_control` on `control_data` |
| Device errors | — | `Error` in `valve_data` / `plug_basic_data` / `switch_basic_data` | Device log on `error`: `valve_log` / `sensor_unit_log` / `plug_log` / `switch_log`, with `level` = `info` / `warn` / `error` |

## Repository layout

```
.
├── README.md                     # this index
└── docs/
    ├── 01-app-webserver/         # REST endpoints + WebSocket events
    ├── 02-app-device/            # direct WebSocket protocol
    └── 03-webserver-device/      # MQTT topics + payloads
```

Each folder has a `README.md` as its entry point. Large docs can be split into extra files in the
same folder (for example `endpoints.md`, `messages.md`, `errors.md`) and linked from that README.

## Conventions

- Write docs in Markdown. Use fenced `json` blocks for payload examples.
- Keep field names, types and units in tables: `| Field | Type | Required | Description |`.
- Use Mermaid `sequenceDiagram` blocks for message flows; GitHub renders them.
- Record breaking protocol changes in the Changelog section of the affected doc.
- Each doc ends with **Open questions**: gaps or inconsistencies found in the spec that still need a decision.
- UI screenshots will be added later, under `docs/<doc>/images/`.
