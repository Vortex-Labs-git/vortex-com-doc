# 1 · Vortex App ↔ WebServer (REST / WebSocket)

> Status: draft

## Overview

<!-- What this channel is used for, and when the App uses REST vs WebSocket. -->

## Connection

| Item | Value |
|------|-------|
| REST base URL | `https://<host>/api/v1` |
| WebSocket URL | `wss://<host>/ws` |
| Auth | <!-- e.g. Bearer token / JWT --> |

## Authentication

<!-- Login flow, token lifetime, refresh. -->

## REST API

### `METHOD /path`

<!-- Description -->

**Request**

```json
{}
```

**Response `200`**

```json
{}
```

## WebSocket events

### Message envelope

```json
{ "type": "", "id": "", "data": {} }
```

### Events

| Type | Direction | Description |
|------|-----------|-------------|
|      | Server → App |         |

## Sequence flows

```mermaid
sequenceDiagram
    participant App
    participant Server as WebServer
    App->>Server: request
    Server-->>App: response
```

## Errors

| Code | Meaning |
|------|---------|

## Changelog

| Version | Date | Change |
|---------|------|--------|
