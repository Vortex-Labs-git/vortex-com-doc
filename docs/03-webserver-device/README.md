# 3 · WebServer ↔ Vortex Devices (MQTT)

> Status: draft

## Overview

<!-- What flows over MQTT: telemetry, commands, status, OTA, ... -->

## Broker & connection

| Item | Value |
|------|-------|
| Broker | `mqtts://<host>:8883` |
| Client ID | <!-- e.g. device serial --> |
| Auth | <!-- username/password, client certs --> |
| Keep-alive | <!-- seconds --> |
| Last Will | <!-- topic + payload --> |

## Topic structure

```
vortex/<device-id>/<channel>
```

| Topic | Direction | QoS | Retained | Description |
|-------|-----------|-----|----------|-------------|
|       | Device → Server |   |   |             |
|       | Server → Device |   |   |             |

## Payloads

### `<topic>`

```json
{}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|

## Sequence flows

```mermaid
sequenceDiagram
    participant Server as WebServer
    participant Broker as MQTT Broker
    participant Device as Vortex Device
    Device->>Broker: CONNECT
    Server->>Broker: PUBLISH command
    Broker->>Device: command
```

## Errors

| Code | Meaning |
|------|---------|

## Changelog

| Version | Date | Change |
|---------|------|--------|
