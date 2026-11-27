# 2 · Vortex App ↔ Vortex Device — Direct (WebSocket)

> Status: draft

## Overview

<!-- When the App talks to the device directly (local network, setup/provisioning, offline mode, ...). -->

## Discovery & connection

| Item | Value |
|------|-------|
| Discovery | <!-- e.g. mDNS / SoftAP / fixed IP --> |
| WebSocket URL | `ws://<device-ip>:<port>/` |
| Auth / pairing | <!-- --> |

## Message envelope

```json
{ "type": "", "id": "", "data": {} }
```

## Messages

### App → Device

| Type | Description |
|------|-------------|

### Device → App

| Type | Description |
|------|-------------|

## Sequence flows

```mermaid
sequenceDiagram
    participant App
    participant Device as Vortex Device
    App->>Device: connect
    Device-->>App: hello
```

## Errors

| Code | Meaning |
|------|---------|

## Changelog

| Version | Date | Change |
|---------|------|--------|
