# 3 · WebServer ↔ Vortex Devices (MQTT)

How the Vortex WebServer and Vortex devices talk through the MQTT broker. Devices publish their status, state and errors or logs. The WebServer publishes commands (`cmd_data`) and control configuration such as schedules and sensor rules (`control_data`).

> **Source of truth: the device firmware.** This doc describes what these branches actually do:
>
> | Device | Repo | Branch | Firmware version |
> |--------|------|--------|------------------|
> | WiFi Valve | [vortex_valve_esp](https://github.com/Vortex-Labs-git/vortex_valve_esp/tree/v3.3) | `v3.3` | 3.3.9 |
> | Sensor Unit | [vortex-sensor-unit](https://github.com/Vortex-Labs-git/vortex-sensor-unit/tree/v2.0) | `v2.0` | 2.0.8 |
> | Smart Plug | [vortex-multi-plug](https://github.com/Vortex-Labs-git/vortex-multi-plug/tree/v1.0) | `v1.0` | 1.0.7 |
>
> If the firmware changes, update this doc to match.

## Contents

- [Broker & connection](#broker--connection)
- [Topic overview](#topic-overview)
- [Rules for the WebServer](#rules-for-the-webserver)
- [Device 01: Vortex WiFi Valve](#device-01-vortex-wifi-valve)
- [Device 02: Vortex Sensor Unit](#device-02-vortex-sensor-unit)
- [Device 03: Vortex Smart MultiPlug](#device-03-vortex-smart-multiplug)
- [Message flow](#message-flow)
- [Changelog](#changelog)

## Broker & connection

| Item | Value (all devices) |
|------|---------------------|
| Broker URI | `CONFIG_MQTT_BROKER_URI` (default `mqtt://10.217.90.172`, plain MQTT) |
| TLS | A CA cert (`ca_cert.pem`) is bundled. It is used only if the URI is `mqtts://`. |
| Client ID | the device id, for example `VA202601001` |
| Username / password | none |
| Keep-alive | 60 s |
| QoS | **0** for every publish and subscribe |
| Retain | **no** |
| Last Will | **none.** Devices never publish `offline`. Treat a device as offline when no `status` has arrived for a while; it is published every 5 s. |
| Publish period | `status` and `state_data` every **5 s** |
| Device ID prefixes | `VA` valve · `SU` sensor unit · `SP` smart plug |

## Topic overview

```
vortex_device/{device_type}/{device_id}/{channel}
```

| `{device_type}` | Device |
|-----------------|--------|
| `wifi_valve` | Vortex WiFi Valve |
| `sensor_unit` | Vortex Sensor Unit |
| `smart_plug` | Vortex Smart MultiPlug |

| `{channel}` | Direction | Valve | Sensor Unit | Plug |
|-------------|-----------|:-----:|:-----------:|:----:|
| `status` | Device → Server | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s |
| `state_data` | Device → Server | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s |
| `error` | Device → Server | ✓ log entries, when they occur | ✓ every 5 s, only while errors exist | ✓ every 5 s, always |
| `cmd_data` | Server → Device | ✓ | ✓ | ✓ |
| `control_data` | Server → Device | ✓ | — | ✓ |

## Rules for the WebServer

1. **Routing is by topic, not by `event`.** Devices act on whatever arrives on `cmd_data` or `control_data`. They don't check the `event` or `device_id` fields, but send them anyway for logging.
2. **Always send the complete message.** The valve's `cmd_data` handler and the plug's `cmd_data` and `control_data` handlers start from an empty state, so **any field left out gets an undefined value**. Always include every block shown in the examples below. Send an empty `schedule_info: []` or `sensor_rule: {}` to clear them.
3. **Use real JSON arrays and objects**, never JSON-encoded strings.
4. **Key names are case-insensitive** on the device, but use the spelling shown.
5. **Timestamps.** The valve and plug send `YYYY-MM-DDTHH:MM:SS±hhmm` (for example `2026-11-27T10:30:00+0530`). The sensor unit sends local time with a literal `Z`. For `sensor_data.last_seen`, send `YYYY-MM-DDTHH:MM:SS` or `YYYY-MM-DD HH:MM:SS`.

---

## Device 01: Vortex WiFi Valve

Base topic: `vortex_device/wifi_valve/{device_id}/`. The valve subscribes to `cmd_data` and `control_data`. The valve angle range is **0 (closed) to 90 (fully open)**.

### `status`: device → server, every 5 s

```json
{
  "event": "valve_status",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "status": "online",
  "bin_version": "3.3.9"
}
```

`bin_version` is the running firmware version. Compare it with the version you are about to send in an OTA update.

### `state_data`: device → server, every 5 s

```json
{
  "event": "valve_basic_data",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "get_controller": {
    "schedule": true,
    "sensor": false
  },
  "get_valvedata": {
    "angle": 45,
    "is_open": false,
    "is_close": false
  },
  "get_limitdata": {
    "is_open_limit": true,
    "open_limit": false,
    "is_close_limit": true,
    "close_limit": false
  }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active. |
| `get_valvedata.angle` | number | Current angle, 0–90. |
| `get_valvedata.is_open` / `.is_close` | bool | Fully open or fully closed. |
| `get_limitdata.is_open_limit` / `.is_close_limit` | bool | The limit switch is fitted. |
| `get_limitdata.open_limit` / `.close_limit` | bool | The limit switch is currently pressed. |

There is no error field here. Errors go to the `error` topic.

### `error`: device → server, device log

The valve keeps a **device log** and sends each entry once on this topic:

```json
{
  "event": "valve_log",
  "timestamp": "2026-11-27T10:29:41+0530",
  "device_id": "VA202601001",
  "level": "error",
  "msg": "Failed to set angle to 45, error code: 2"
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `timestamp` | string | When the event **happened**, not when it was sent. |
| `level` | string | `"error"`, `"warn"` or `"info"` |
| `msg` | string | Up to 127 characters. |

- Up to 20 unsent entries are buffered, oldest dropped first. They survive a software restart and are sent once MQTT is connected.
- The same error is logged once; it is logged again only after it has cleared.
- Example messages: `Powered on (v3.3.9)`, `Restarted: <reason> (v3.3.9)`, `Firmware update started: v3.3.8 -> v3.3.9`, `Firmware update done: v3.3.9`, `Firmware update to v3.3.9 failed: <err>`, `Motor calibration updated: close 2000, open 3500`, `Schedule mode on`, `Schedule cleared`, `WiFi updated: SSID <ssid>`, `Pot not detected ! ....`, `Failed to set angle to 45, error code: 2`.

### `cmd_data`: server → device

```json
{
  "event": "set_valve_basic",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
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
    "version": "3.3.9",
    "url": "https://yourserver.com/firmware/wifi_valve/v3.3.9.bin"
  }
}
```

| Field | Required | Meaning |
|-------|:--------:|---------|
| `set_controller.schedule`, `.sensor` | **yes** (both bools) | Turn schedule or sensor control on or off. A change to `schedule` is saved to flash. |
| `valve_data.set_angle` | **yes** (bool) | `true` switches to manual mode and moves the valve to `angle`. |
| `valve_data.angle` | **yes** (number) | Target angle, 0–90. |
| `valve_data.name` | no | Read but **not used**. The valve doesn't store a name. |
| `ota_update` | no | Object with `version` and `url` (both strings) starts an OTA update. Leave it out, or send `false`, for no update. |

### `control_data`: server → device

```json
{
  "event": "set_valve_control",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "schedule": {
    "schedule_info": [
      { "day": "Monday", "08:00-08:20": "90" },
      { "day": "Every day", "18:00-18:20": "45" }
    ]
  },
  "sensor": {
    "sensor_rule": {
      "0-30": "90",
      "31-60": "45",
      "61-100": "0"
    },
    "sensor_data": {
      "unit_id": "SU202605001",
      "sensor_id": "S03",
      "sensor_name": "plant A",
      "last_seen": "2026-11-27T10:29:58",
      "sensor_type": "Moisture",
      "sensor_value": "45"
    }
  }
}
```

**Schedule:** `schedule.schedule_info`, up to 10 entries.

| Entry key | Format | Meaning |
|-----------|--------|---------|
| `day` | `"Sunday"` … `"Saturday"` or `"Every day"` | Day the entry applies to. |
| `"<open>-<close>"` | `"HH:MM-HH:MM"` (seconds optional) | The time window is the **key**. Its **value** is the target angle as a string, `"0"`–`"90"`. |

An entry with a bad angle (not a number, or outside 0–90) or no `day` is skipped. The schedule runs only while `set_controller.schedule` is `true`.

**Sensor rule:** `sensor.sensor_rule`, up to 10 ranges.

- The key is `"<low>-<high>"` (sensor value range) and the value is the target angle (string or number).
- `sensor.sensor_data` is the latest reading of the attached sensor. Resend it whenever a new reading arrives. `sensor_value` may be a string or a number.
- The rule runs only while `set_controller.sensor` is `true`:

| Condition | Valve action |
|-----------|--------------|
| `last_seen` older than **30 s**, or not parseable | Close (fail-safe, angle 0) |
| `sensor_value` ≤ 0 | Hold the current position |
| Value inside a rule's range | Move to that rule's angle |
| Value outside every range | Close (fail-safe) |

If `schedule` or `sensor` is left out, that part keeps its previous value on the valve.

---

## Device 02: Vortex Sensor Unit

Base topic: `vortex_device/sensor_unit/{device_id}/`. The sensor unit subscribes to `cmd_data` only.

### `status`: device → server, every 5 s

```json
{
  "event": "sensor_unit_status",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "status": "online"
}
```

### `state_data`: device → server, every 5 s

```json
{
  "event": "sensor_unit_info",
  "device_id": "SU202605001",
  "device_name": "device name",
  "timestamp": "2026-11-27T10:30:00Z",
  "no_sensors": 3,
  "data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "Inbuild Temp", "sensor_value": 25.4 },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "inbuild humidity", "sensor_value": 61.2 },
    { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A", "sensor_value": 30 }
  ]
}
```

| Field | Type | Notes |
|-------|------|-------|
| `device_name` | string | Always the literal `"device name"`. The unit doesn't store its own name. |
| `no_sensors` | **number** | Number of entries in `data`. |
| `data[].sensor_id` | string | `S00` built-in temperature, `S01` built-in humidity, `S02`–`S07` external. Plain ids, with no unit prefix. |
| `data[].sensor_type` | string | `Temperature`, `Humidity`, `Moisture`, `pH`, `Water Level 1`, `Water Level 2` |
| `data[].sensor_value` | **number** | |

`S00` and `S01` are always included. External sensors are included only when they are configured and working. External sensors are configured from the app over the direct WebSocket ([doc 2](../02-app-device/README.md#sensor-configuration)).

### `error`: device → server, every 5 s while errors exist

```json
{
  "event": "sensor_unit_error",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "error": [
    { "sensor_id": "S04", "error": "invalid ADC pin" }
  ]
}
```

- `error` lists **only the sensors that currently have an error**.
- The message isn't published at all when the list is empty.
- An AHT10 error is listed under both `S00` and `S01`.

### `cmd_data`: server → device

```json
{
  "event": "set_sensor_unit_basic",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "ota_update": {
    "version": "2.0.8",
    "url": "https://yourserver.com/firmware/sensor_unit/v2.0.8.bin"
  }
}
```

The only field the sensor unit acts on is `ota_update` (object with `version` and `url`), which starts an OTA update. Other fields, such as a unit name, are ignored, because the unit name exists only on the server.

---

## Device 03: Vortex Smart MultiPlug

Base topic: `vortex_device/smart_plug/{device_id}/`. The plug subscribes to `cmd_data` and `control_data`.

The plug has two outlets, `base_A` and `base_B`. On the **single-outlet** variant (set in the device's flash), `base_B` is still reported but is ignored in `cmd_data` and `control_data`.

### `status`: device → server, every 5 s

```json
{
  "event": "plug_status",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "status": "online"
}
```

### `state_data`: device → server, every 5 s

```json
{
  "event": "plug_basic_data",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "base_A": {
    "get_controller": {
      "schedule": true,
      "sensor": false
    },
    "get_data": {
      "name": "plug_1",
      "state": true
    },
    "get_current": 0.45
  },
  "base_B": {
    "get_controller": {
      "schedule": false,
      "sensor": false
    },
    "get_data": {
      "name": "plug_2",
      "state": false
    },
    "get_current": 0
  }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active on this outlet. |
| `get_data.name` | string | Outlet name stored on the plug. It is set only from the app over the direct WebSocket. |
| `get_data.state` | bool | Relay on or off. |
| `get_current` | number | Measured current. |

### `error`: device → server, every 5 s

```json
{
  "event": "plug_error",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "error": "baseA: , baseB: "
}
```

This message is **always** published. `error` is always in the form `"baseA: <msg>, baseB: <msg>"`, so a value with both parts empty means no error.

### `cmd_data`: server → device

```json
{
  "event": "set_plug_basic",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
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
    "version": "1.0.7",
    "url": "https://yourserver.com/firmware/smart_plug/v1.0.7.bin"
  }
}
```

| Field | Meaning |
|-------|---------|
| `base_X.set_controller.schedule` / `.sensor` (bool) | Turn schedule or sensor control on or off for that outlet. A change to `schedule` is saved to flash. |
| `base_X.set_data.state` (bool) | Relay on or off (manual control). |
| `base_X.set_data.name` | Read but **not used** over MQTT. |
| `ota_update` | Object with `version` and `url` starts an OTA update. Leave it out for no update. |

Always send both bases with all fields (see [Rules for the WebServer](#rules-for-the-webserver)).

### `control_data`: server → device

```json
{
  "event": "set_plug_control",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "base_A": {
    "schedule": {
      "schedule_info": [
        { "day": "Monday", "08:00:00": "08:30:00", "step": "30:0" },
        { "day": "Every day", "18:00:00": "18:10:00", "step": "5:5" }
      ]
    },
    "sensor": {
      "sensor_rule": {
        "0-30": "1",
        "31-100": "0"
      },
      "sensor_data": {
        "unit_id": "SU202605001",
        "sensor_id": "S03",
        "sensor_name": "plant A",
        "last_seen": "2026-11-27T10:29:58",
        "sensor_type": "Moisture",
        "sensor_value": "45"
      }
    }
  },
  "base_B": {
    "schedule": {
      "schedule_info": []
    },
    "sensor": {
      "sensor_rule": {},
      "sensor_data": {
        "unit_id": "",
        "sensor_id": "",
        "sensor_name": "",
        "last_seen": "",
        "sensor_type": "",
        "sensor_value": "0"
      }
    }
  }
}
```

**Schedule:** `base_X.schedule.schedule_info`, up to 10 entries per outlet.

| Entry key | Format | Meaning |
|-----------|--------|---------|
| `day` | `"Sunday"` … `"Saturday"` or `"Every day"` | Day the entry applies to. |
| `"<on time>"` | key `"HH:MM:SS"` (or `HH:MM`), value `"HH:MM:SS"` | The **key** is the ON time and the **value** is the OFF time. |
| `step` | `"ON:OFF"` in seconds | Cycles the relay ON for *ON* seconds, then OFF for *OFF* seconds, inside the window. If *OFF* is `0` or `step` is missing, the relay stays ON for the whole window. If *ON* is `0`, it stays OFF. |

The schedule runs only while `set_controller.schedule` is `true` for that outlet.

**Sensor rule:** `base_X.sensor.sensor_rule`, up to 10 ranges.

- The key is `"<low>-<high>"`. The value is `"1"` (relay ON) or `"0"` (relay OFF); any non-zero value means ON.
- `sensor_data` works as for the valve: resend it with every new reading.
- The rule runs only while `set_controller.sensor` is `true`:

| Condition | Outlet action |
|-----------|---------------|
| Plug clock not set yet, `last_seen` not parseable, older than **30 s**, or more than 60 s in the future | OFF (fail-safe) |
| `sensor_value` ≤ 0 | Hold the current state |
| Value inside a rule's range | That rule's state |
| Value outside every range | OFF (fail-safe) |

---

## Message flow

```mermaid
sequenceDiagram
    participant Device as Vortex Device
    participant Broker as MQTT Broker
    participant Server as WebServer

    Device->>Broker: CONNECT (client id = device_id, keep-alive 60 s)
    Device->>Broker: SUBSCRIBE .../cmd_data, .../control_data (QoS 0)
    loop every 5 s
        Device->>Broker: PUBLISH .../status
        Device->>Broker: PUBLISH .../state_data
        Device->>Broker: PUBLISH .../error (plug always, sensor unit only if errors)
    end
    Device->>Broker: PUBLISH .../error (valve_log, when logged)
    Broker->>Server: status / state_data / error

    Server->>Broker: PUBLISH .../cmd_data (full message)
    Broker->>Device: cmd_data
    Server->>Broker: PUBLISH .../control_data (full message, new sensor_data on each reading)
    Broker->>Device: control_data
```

## Changelog

| Date | Change |
|------|--------|
| 2026-11-27 | Rewritten to match the firmware (valve `v3.3`, sensor unit `v2.0`, plug `v1.0`). Added broker settings and rules for the server. Valve: `error` is now `valve_log`, `status` gains `bin_version`, `state_data` has no `Error`. Sensor unit: plain `S00` ids, numeric values, error list only while errors exist, `cmd_data` handles OTA only. Plug: `SP` id prefix, schedule and sensor-rule semantics. |
| 2026-11-27 | Converted from the Google Doc to Markdown. |
