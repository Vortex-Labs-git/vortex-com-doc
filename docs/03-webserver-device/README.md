# 3 · WebServer ↔ Vortex Devices (MQTT)

How the Vortex WebServer and Vortex devices talk through the MQTT broker. Devices publish their status, state and errors. The WebServer publishes commands and control configuration (schedules, sensor rules, OTA updates).

## Contents

- [Topic overview](#topic-overview)
- [Device 01: Vortex WiFi Valve](#device-01-vortex-wifi-valve)
- [Device 02: Vortex Sensor Unit](#device-02-vortex-sensor-unit)
- [Device 03: Vortex Smart MultiPlug](#device-03-vortex-smart-multiplug)
- [Message flow](#message-flow)
- [Open questions](#open-questions)
- [Changelog](#changelog)

## Topic overview

Every topic follows the pattern:

```
vortex_device/{device_type}/{device_id}/{channel}
```

| `{device_type}` | Device |
|-----------------|--------|
| `wifi_valve` | Vortex WiFi Valve |
| `sensor_unit` | Vortex Sensor Unit |
| `smart_plug` | Vortex Smart MultiPlug |

| `{channel}` | Published by | Subscribed by | Valve | Sensor Unit | Plug |
|-------------|--------------|---------------|:-----:|:-----------:|:----:|
| `status` | Device | WebServer | ✓ | ✓ | ✓ |
| `state_data` | Device | WebServer | ✓ | ✓ | ✓ |
| `error` | Device | WebServer | ✓ | ✓ | ✓ |
| `cmd_data` | WebServer | Device | ✓ | ✓ | ✓ |
| `control_data` | WebServer | Device | ✓ | | ✓ |

---

## Device 01: Vortex WiFi Valve

Base topic: `vortex_device/wifi_valve/{device_id}/`

```
vortex_device/wifi_valve/{device_id}/status
vortex_device/wifi_valve/{device_id}/state_data
vortex_device/wifi_valve/{device_id}/error
vortex_device/wifi_valve/{device_id}/cmd_data
vortex_device/wifi_valve/{device_id}/control_data
```

### 1. Status: `status`

| | |
|---|---|
| Topic | `vortex_device/wifi_valve/{device_id}/status` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "valve_status",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "status": "online"
}
```

The device publishes its online status here while it is running and connected to the MQTT broker.

### 2. Valve state data: `state_data`

| | |
|---|---|
| Topic | `vortex_device/wifi_valve/{device_id}/state_data` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "valve_basic_data",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "get_controller": {
    "schedule": true,
    "sensor": false
  },
  "get_valvedata": {
    "angle": 45,
    "is_open": true,
    "is_close": false
  },
  "get_limitdata": {
    "is_open_limit": true,
    "open_limit": false,
    "is_close_limit": false,
    "close_limit": true
  },
  "Error": ""
}
```

The device publishes its basic valve state here, either:

- periodically (for example every second), or
- only when the valve data changes.

### 3. Error: `error`

| | |
|---|---|
| Topic | `vortex_device/wifi_valve/{device_id}/error` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "valve_error",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "error": ""
}
```

When an error occurs on the device, the device publishes the error information here.

### 4. Command data: `cmd_data`

| | |
|---|---|
| Topic | `vortex_device/wifi_valve/{device_id}/cmd_data` |
| Published by | WebServer |
| Subscribed by | Device |

```json
{
  "event": "set_valve_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "set_controller": {
    "schedule": false,
    "sensor": false
  },
  "valve_data": {
    "name": "MainValve01",
    "set_angle": true,
    "angle": 45
  },
  "ota_update": {
    "version": "1.1.0",
    "url": "https://yourserver.com/firmware/wifi_valve/v1.1.0.bin"
  }
}
```

Basic valve commands, from the database or application logic, are published here. The device listens on this topic and carries out the commands it receives. `ota_update` gives the firmware version and download URL for an OTA update.

### 5. Control data: `control_data`

| | |
|---|---|
| Topic | `vortex_device/wifi_valve/{device_id}/control_data` |
| Published by | WebServer |
| Subscribed by | Device |

```json
{
  "event": "set_valve_control",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "schedule": {
    "schedule_info": [
      { "day": "Monday", "08:00-08:20": "90" },
      { "day": "Monday", "18:00-18:20": "90" }
    ]
  },
  "Sensor": {
    "sensor_rule": {
      "0-30": "0",
      "31-60": "75",
      "61-100": "0"
    },
    "sensor_data": {
      "unit_id": "SU202601003",
      "sensor_id": "S02",
      "sensor_name": "mois_1",
      "last_seen": "2026-03-08T18:01:11+00:00",
      "sensor_type": "Moisture",
      "sensor_value": "45"
    }
  }
}
```

Control data, from the database or user actions, is published here: the valve's schedule and its sensor rule along with the latest reading from the attached sensor.

---

## Device 02: Vortex Sensor Unit

Base topic: `vortex_device/sensor_unit/{device_id}/`

```
vortex_device/sensor_unit/{device_id}/status
vortex_device/sensor_unit/{device_id}/state_data
vortex_device/sensor_unit/{device_id}/error
vortex_device/sensor_unit/{device_id}/cmd_data
```

### 1. Status: `status`

| | |
|---|---|
| Topic | `vortex_device/sensor_unit/{device_id}/status` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "sensor_unit_status",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202604001",
  "status": "online"
}
```

The device publishes its online status here while it is running and connected to the MQTT broker.

### 2. Sensor unit data: `state_data`

| | |
|---|---|
| Topic | `vortex_device/sensor_unit/{device_id}/state_data` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "sensor_unit_info",
  "device_id": "SU202601003",
  "device_name": "garden 1",
  "timestamp": "2026-02-10T20:50:12+00:00",
  "no_sensors": "3",
  "data": [
    { "sensor_id": "SU202601003_S00", "sensor_type": "Temperature", "sensor_name": "Temp 1", "sensor_value": "25" },
    { "sensor_id": "SU202601003_S01", "sensor_type": "Humidity", "sensor_name": "Hum 1", "sensor_value": "25" },
    { "sensor_id": "SU202601003_S03", "sensor_type": "Moisture", "sensor_name": "plant A", "sensor_value": "30" }
  ]
}
```

The device publishes its sensor readings here periodically (for example every second).

### 3. Error: `error`

| | |
|---|---|
| Topic | `vortex_device/sensor_unit/{device_id}/error` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "sensor_unit_error",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202604001",
  "no_sensors": "3",
  "error": [
    { "sensor_id": "S00", "error": "" },
    { "sensor_id": "S01", "error": "" },
    { "sensor_id": "S03", "error": "sensor error" }
  ]
}
```

When an error occurs on the device, the device publishes one entry per sensor here.

### 4. Command data: `cmd_data`

| | |
|---|---|
| Topic | `vortex_device/sensor_unit/{device_id}/cmd_data` |
| Published by | WebServer |
| Subscribed by | Device |

```json
{
  "event": "set_sensor_unit_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202604001",
  "sensor_data": {
    "name": "MainSensor01"
  },
  "ota_update": {
    "version": "1.1.0",
    "url": "https://yourserver.com/firmware/sensor_unit/v1.1.0.bin"
  }
}
```

Sets the unit name and triggers OTA updates.

---

## Device 03: Vortex Smart MultiPlug

Base topic: `vortex_device/smart_plug/{device_id}/`

```
vortex_device/smart_plug/{device_id}/status
vortex_device/smart_plug/{device_id}/state_data
vortex_device/smart_plug/{device_id}/error
vortex_device/smart_plug/{device_id}/cmd_data
vortex_device/smart_plug/{device_id}/control_data
```

The plug has two outlets, `base_A` and `base_B`, and most messages carry one block for each.

### 1. Status: `status`

| | |
|---|---|
| Topic | `vortex_device/smart_plug/{device_id}/status` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "plug_status",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "PU202604001",
  "status": "online"
}
```

The device publishes its online status here while it is running and connected to the MQTT broker.

### 2. Smart Plug state data: `state_data`

| | |
|---|---|
| Topic | `vortex_device/smart_plug/{device_id}/state_data` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "plug_basic_data",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "PU202604001",
  "base_A": {
    "get_controller": {
      "schedule": true,
      "sensor": false
    },
    "get_data": {
      "name": "plug_1",
      "state": true
    },
    "get_current": 45
  },
  "base_B": {
    "get_controller": {
      "schedule": false,
      "sensor": false
    },
    "get_data": {
      "name": "sensor",
      "state": false
    },
    "get_current": 45
  }
}
```

The device publishes its basic state here, either:

- periodically (for example every second), or
- only when the data changes.

### 3. Error: `error`

| | |
|---|---|
| Topic | `vortex_device/smart_plug/{device_id}/error` |
| Published by | Device |
| Subscribed by | WebServer |

```json
{
  "event": "plug_error",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "PU202604001",
  "error": ""
}
```

When an error occurs on the device, the device publishes the error information here.

### 4. Command data: `cmd_data`

| | |
|---|---|
| Topic | `vortex_device/smart_plug/{device_id}/cmd_data` |
| Published by | WebServer |
| Subscribed by | Device |

```json
{
  "event": "set_plug_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "PU202604001",
  "base_A": {
    "set_controller": {
      "schedule": true,
      "sensor": false
    },
    "set_data": {
      "name": "plug_1",
      "state": true
    }
  },
  "base_B": {
    "set_controller": {
      "schedule": false,
      "sensor": false
    },
    "set_data": {
      "name": "plug_2",
      "state": false
    }
  },
  "ota_update": {
    "version": "1.1.0",
    "url": "https://yourserver.com/firmware/smart_plug/v1.1.0.bin"
  }
}
```

Basic plug commands, from the database or application logic, are published here. The device listens on this topic and carries out the commands it receives.

### 5. Control data: `control_data`

| | |
|---|---|
| Topic | `vortex_device/smart_plug/{device_id}/control_data` |
| Published by | WebServer |
| Subscribed by | Device |

```json
{
  "event": "set_plug_control",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "PU202604001",
  "base_A": {
    "schedule": {
      "schedule_info": [
        { "day": "Monday", "08:00:00": "08:00:30", "step": "30:0" },
        { "day": "Monday", "18:00:00": "18:00:30", "step": "5:5" }
      ]
    },
    "sensor": {
      "sensor_rule": {
        "0-30": "0",
        "31-60": "75",
        "61-100": "0"
      },
      "sensor_data": {
        "unit_id": "SU202601003",
        "sensor_id": "S02",
        "sensor_name": "mois_1",
        "last_seen": "2026-03-08T18:01:11+00:00",
        "sensor_type": "Moisture",
        "sensor_value": "45"
      }
    }
  },
  "base_B": {
    "schedule": {
      "schedule_info": [
        { "day": "Monday", "08:00:00": "08:00:30", "step": "20:0" },
        { "day": "Monday", "18:00:30": "18:01:00", "step": "5:5" }
      ]
    },
    "sensor": {
      "sensor_rule": {
        "0-30": "0",
        "31-60": "75",
        "61-100": "0"
      },
      "sensor_data": {
        "unit_id": "SU202601003",
        "sensor_id": "S02",
        "sensor_name": "mois_1",
        "last_seen": "2026-03-08T18:01:11+00:00",
        "sensor_type": "Moisture",
        "sensor_value": "45"
      }
    }
  }
}
```

Control data for each outlet, from the database or user actions, is published here: the outlet's schedule and its sensor rule.

---

## Message flow

```mermaid
sequenceDiagram
    participant Device as Vortex Device
    participant Broker as MQTT Broker
    participant Server as WebServer

    Server->>Broker: SUBSCRIBE vortex_device/+/+/status, state_data, error
    Device->>Broker: SUBSCRIBE .../{device_id}/cmd_data, control_data
    Device->>Broker: PUBLISH .../status ("online")
    loop periodically / on change
        Device->>Broker: PUBLISH .../state_data
        Broker->>Server: state_data
    end
    Server->>Broker: PUBLISH .../cmd_data (set_*_basic, ota_update)
    Broker->>Device: cmd_data
    Server->>Broker: PUBLISH .../control_data (schedule, sensor rule)
    Broker->>Device: control_data
```

---

## Open questions

**Fixed while converting.** JSON syntax only: trailing commas removed, missing commas added, and arrays written inside quotes (`schedule_info`, `data`) shown as real JSON arrays. Field names were kept exactly as in the source.

1. **Broker settings not stated:** host and port, TLS (the firmware repos include a `ca_cert.pem`), how devices authenticate, client ID format, keep-alive, and QoS and retain for each topic.
2. **Offline detection.** Only `"status": "online"` is described. Is there a Last Will message (for example `"offline"`) on the `status` topic?
3. **Smart Plug id prefix.** The MQTT examples use `PU…`, while docs 1 and 2 use `SP…`.
4. **Sensor id format.** `state_data` uses `SU202601003_S00`, but the `error` topic and docs 1 and 2 use plain `S00`.
5. **Plug schedule entry format** differs from the valve's. Valve: `"08:00-08:20": "90"`. Plug: `"08:00:00": "08:00:30"` plus `step`. And in REST (doc 1) the plug uses `"08:00-08:20": "90"` with `step`.
6. **Description mismatch.** The source said `control_data` "includes valve control operations such as open, close, or setting a specific angle" (and the same for the plug), but open, close and angle are carried in `cmd_data`. The description above was reworded to match the payload.
7. **OTA type.** `ota_update` is an object here, but `false` in docs 1 and 2. Confirm what the device accepts.
8. **Casing:** `Sensor` (valve) vs `sensor` (plug) in `control_data`.
9. **Arrays as strings?** Confirm whether `schedule_info` and `data` are real arrays or JSON-encoded strings.

## Changelog

| Date | Change |
|------|--------|
| 2026-11-27 | Converted from the Google Doc to Markdown. Added Smart MultiPlug, Sensor Unit `cmd_data`, OTA update object and the per-sensor error format. |
