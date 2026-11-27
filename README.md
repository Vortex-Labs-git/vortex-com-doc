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
