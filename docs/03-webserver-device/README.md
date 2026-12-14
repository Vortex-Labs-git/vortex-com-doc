# 3 · WebServer ↔ Vortex Devices (MQTT)

How the Vortex WebServer and Vortex devices talk through the MQTT broker. Devices publish their status, state and errors or logs. The WebServer publishes commands (`cmd_data`) and control configuration such as schedules and sensor rules (`control_data`).

> **Source of truth: the device firmware.** This doc describes what these branches actually do:
>
> | Device | Repo | Branch | Firmware version |
> |--------|------|--------|------------------|
> | WiFi Valve | [vortex_valve_esp](https://github.com/Vortex-Labs-git/vortex_valve_esp/tree/v3.3) | `v3.3` | 3.3.9 |
> | Sensor Unit | [vortex-sensor-unit](https://github.com/Vortex-Labs-git/vortex-sensor-unit/tree/v2.0) | `v2.0` | 2.0.8 |
> | Smart Plug | [vortex-multi-plug](https://github.com/Vortex-Labs-git/vortex-multi-plug/tree/v1.0) | `v1.0` | 1.0.7 |
> | Smart Switch | [vortex-switch](https://github.com/Vortex-Labs-git/vortex-switch) | in development | — |
>
> If the firmware changes, update this doc to match.
>
> **Smart Switch:** no release yet. Its section is the **specification** the firmware is built to.
>
> **One exception:** the [`error` topic](#error-topic-device-log-standard-for-all-devices) is a **standard** for all devices, taken from the valve firmware. The sensor unit and plug firmware don't follow it yet. Each device section says what its firmware currently does.

## Contents

- [Broker & connection](#broker--connection)
- [Topic overview](#topic-overview)
- [Rules for the WebServer](#rules-for-the-webserver)
- [`error` topic: device log (standard for all devices)](#error-topic-device-log-standard-for-all-devices)
- [Device 01: Vortex WiFi Valve](#device-01-vortex-wifi-valve)
- [Device 02: Vortex Sensor Unit](#device-02-vortex-sensor-unit)
- [Device 03: Vortex Smart MultiPlug](#device-03-vortex-smart-multiplug)
- [Device 04: Vortex Smart Switch](#device-04-vortex-smart-switch)
- [Message flow](#message-flow)
- [Changelog](#changelog)

## Broker & connection

| Item | Value (all devices) |
|------|---------------------|
| Broker URI | `CONFIG_MQTT_BROKER_URI` (default `mqtt://10.217.90.172`, plain MQTT). **Smart Switch:** default `mqtts://82.29.161.52:8882` (TLS). |
| TLS | A CA cert (`ca_cert.pem`) is bundled. It is used only if the URI is `mqtts://`. |
| Client ID | the device id, for example `VA202601001` |
| Username / password | none |
| Keep-alive | 60 s · **Smart Switch: 30 s** |
| QoS | **0** for every publish and subscribe |
| Retain | **no** |
| Last Will | **none.** Devices never publish `offline`. Treat a device as offline when no `status` has arrived for a while; it is published every 5 s. |
| Publish period | `status` and `state_data` every **5 s** |
| Device ID prefixes | `VA` valve · `SU` sensor unit · `SP` smart plug · `SW` smart switch |

## Topic overview

```
vortex_device/{device_type}/{device_id}/{channel}
```

| `{device_type}` | Device |
|-----------------|--------|
| `wifi_valve` | Vortex WiFi Valve |
| `sensor_unit` | Vortex Sensor Unit |
| `smart_plug` | Vortex Smart MultiPlug |
| `smart_switch` | Vortex Smart Switch |

| `{channel}` | Direction | Valve | Sensor Unit | Plug | Switch |
|-------------|-----------|:-----:|:-----------:|:----:|:------:|
| `status` | Device → Server | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s |
| `state_data` | Device → Server | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s | ✓ every 5 s |
| `error` | Device → Server | ✓ device log ([standard](#error-topic-device-log-standard-for-all-devices)) | ✓ device log ([standard](#error-topic-device-log-standard-for-all-devices)) | ✓ device log ([standard](#error-topic-device-log-standard-for-all-devices)) | ✓ device log ([standard](#error-topic-device-log-standard-for-all-devices)) |
| `cmd_data` | Server → Device | ✓ | ✓ | ✓ | ✓ (partial) |
| `control_data` | Server → Device | ✓ | — | ✓ | ✓ (partial) |

## Rules for the WebServer

1. **Routing is by topic, not by `event`.** Devices act on whatever arrives on `cmd_data` or `control_data`. They don't check the `event` or `device_id` fields, but send them anyway for logging.
2. **Always send the complete message** (valve and plug). The valve's `cmd_data` handler and the plug's `cmd_data` and `control_data` handlers start from an empty state, so **any field left out gets an undefined value**. Always include every block shown in the examples below. Send an empty `schedule_info: []` or `sensor_rule: {}` to clear them. **The Smart Switch is the exception:** it takes [partial updates](#partial-updates-smart-switch), and the server sends only the switches that change.
3. **Use real JSON arrays and objects**, never JSON-encoded strings.
4. **Key names are case-insensitive** on the device, but use the spelling shown.
5. **Timestamps.** The valve, plug and switch send `YYYY-MM-DDTHH:MM:SS±hhmm` (for example `2026-11-27T10:30:00+0530`). The sensor unit sends local time with a literal `Z`. For `sensor_data.last_seen`, send `YYYY-MM-DDTHH:MM:SS` or `YYYY-MM-DD HH:MM:SS`.

## `error` topic: device log (standard for all devices)

All devices use the **same topic and the same message format** for errors and events. The method below is taken from the WiFi Valve firmware (`v3.3`, commit `bac1074`), which is the reference implementation.

```
vortex_device/{device_type}/{device_id}/error
```

The topic name is unchanged, so the WebServer's subscriptions stay as they are.

### Message

```json
{
  "event": "valve_log",
  "timestamp": "2026-11-29T10:29:41+0530",
  "device_id": "VA202601001",
  "level": "error",
  "msg": "Failed to set angle to 45, error code: 2"
}
```

| Field | Type | Value |
|-------|------|-------|
| `event` | string | `valve_log` (valve) · `sensor_unit_log` (sensor unit) · `plug_log` (smart plug) · `switch_log` (smart switch) |
| `timestamp` | string | When the event **happened**, not when it was sent. Format as in [Rules for the WebServer](#rules-for-the-webserver). |
| `device_id` | string | The device id |
| `level` | string | **Exactly one of `"info"`, `"warn"` or `"error"`** (see below) |
| `msg` | string | Human-readable text, at most 127 characters |

### `level` values

| `level` | Meaning | Valve examples |
|---------|---------|----------------|
| `"info"` | A normal event worth recording, including a return to normal | `Powered on (v3.3.9)` · `Valve opened` · `Schedule mode on` · `Firmware update done: v3.3.9` · `Sensor value back inside the rules` |
| `"warn"` | Something unusual, but the device keeps working or recovers by itself | `Using default calibration (1500 - 2500)` · `NTP Time sync failed, using default system time` · `WiFi offline ~3 min, restarting WiFi stack` · `OTA to v3.4.0 deferred: valve not closed` |
| `"error"` | Something failed | `Failed to set angle to 45, error code: 2` · `Schedule save failed` · `Sensor offline -> closing valve (fail safe)` · `Restarted after crash (v3.3.9)` |

### How the device sends the log

1. **One message per event.** An entry is published once. It is **not repeated** while a condition lasts.
2. **State changes, not state.** A fault is logged when it **starts**. Where the firmware tracks recovery, the end of the fault is logged as a separate `info` entry. For example, `Sensor offline -> closing valve (fail safe)` (error) is later followed by `Sensor value back inside the rules` (info). If a fault clears and comes back, it is logged again.
3. **Duplicate filter.** If an entry has the same text as the previous entry and is less than 1 hour later, it is dropped.
4. **Nothing is lost while offline.**
   - Entries wait in a buffer of 20, and the oldest is dropped when it is full.
   - The buffer is kept in RTC memory, so it survives a restart or crash, but not a power cut.
   - While MQTT is connected, the buffer is checked every 1 s and up to 5 entries are sent per check.
   - An entry is removed only after it has been handed to MQTT.
5. **Restart reason.** After every boot the device logs why it started: `Powered on`, `Restarted: <reason>` (for a planned restart, for example `WiFi updated`) or `Restarted after crash` / `watchdog` / `low power` (error).
6. **Which part has the error.** The sensor unit starts `msg` with the sensor id (`"S04: …"`). The plug starts it with the outlet (`"baseA: …"`, `"baseB: …"`). The switch starts it with the switch number (`"sw3: …"`). The valve has no prefix.

### WebServer handling

- The log is an **event history**. Store entries in arrival order and sort them by `timestamp`; buffered entries can arrive late, after a reconnect.
- The log doesn't report "error still active" by itself. A fault is over when a later entry says so, for example a recovery `info` entry or a successful `Valve opened` / `Valve closed` / `Valve set to …`.
- How much to store, and for how long, will be designed later.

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

Uses the [standard device log](#error-topic-device-log-standard-for-all-devices) with `"event": "valve_log"`. Everything the valve logs:

| Level | Area | `msg` |
|-------|------|-------|
| `info` | Boot | `Powered on (v3.3.9)` · `Restarted (v3.3.9)` · `Restarted: <reason> (v3.3.9)`, where the reason is `WiFi updated`, `WiFi offline 20 min`, `deep sleep` or `reset pin` |
| `error` | Boot | `Restarted after <crash \| watchdog \| low power \| unknown> (v3.3.9)` |
| `info` | Valve moved | `Valve opened` (angle ≥ 88) · `Valve closed` (angle ≤ 2) · `Valve set to 45°` |
| `error` | Valve fault, logged once when the fault text first appears | `Failed to set angle to 45, error code: 2` · `Invalid feedback (calib?)` · `End-stop before target 45` · `Valve stalled mid-travel` · `Move timeout` · `Pot not detected ! ....` · `Pot out of range: 4095` · `Angle invalid: 95.00` |
| `error` | Sensor control | `Sensor offline -> closing valve (fail safe)` · `Sensor value 72.00 matches no rule (3 rule(s)) -> closing valve` |
| `info` | Sensor control | `Sensor value back inside the rules`, logged when the reading is valid again after either error above |
| `info` | Settings saved | `Schedule mode on` / `off` · `Schedule cleared` · the saved schedule, for example `Mon 08:00-08:20 90°, Daily 18:00-18:20 45°` (with `(+N more)` if it is long) · `WiFi updated: SSID <ssid>` · `WiFi reset to default: SSID <ssid>` · `Motor calibration updated: close 2000, open 3500` |
| `error` | Saving settings failed | `Schedule save failed` · `Schedule mode save failed` · `WiFi save failed: Failed to open NVS` / `Failed to write blob` / `NVS commit failed` · `NVS open failed, Calibration save failed` · `Failed to write blob, Calibration save failed` · `Commit failed, Calibration save failed` |
| `warn` | Defaults used | `Using default calibration (1500 - 2500)` · `No stored identity, seeding from menuconfig` · `Identity key missing, seeding defaults` · `Stored device_id empty, seeding defaults` |
| `warn` | Clock | `RTC read failed` · `NTP Time sync failed, using default system time` |
| `warn` | Wi-Fi | `WiFi offline ~3 min, restarting WiFi stack` · `WiFi offline ~20 min, reboot deferred — valve is active`. If the valve is idle, it restarts instead, and the next boot logs `Restarted: WiFi offline 20 min`. |
| `info` | Firmware update | `Firmware update started: v3.3.8 -> v3.3.9` · `Firmware update done: v3.3.9` |
| `warn` | Firmware update | `OTA to v3.4.0 deferred: valve not closed`, logged once per version. OTA runs only while the valve is closed. |
| `error` | Firmware update | `Firmware update to v3.3.9 failed: <reason>` |

> **Firmware status (`v3.3`, `bac1074`):** ✅ implements this standard. It is the reference implementation.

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
| `ota_update` | no | Object with `version` and `url` (both strings) starts an OTA update. Leave it out, or send `false`, for no update. The update runs only if `version` is **newer** than the running firmware **and the valve is closed**. Otherwise it is dropped, not retried, with a `warn` log `OTA to v… deferred: valve not closed`. The server must send it again later. |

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

### `error`: device → server, device log

Uses the [standard device log](#error-topic-device-log-standard-for-all-devices) with `"event": "sensor_unit_log"`. `msg` starts with the sensor id:

```json
{
  "event": "sensor_unit_log",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "level": "error",
  "msg": "S04: invalid ADC pin"
}
```

An error on the built-in AHT10 is reported for `S00` (temperature) and `S01` (humidity).

> **Firmware status (`v2.0`):** **not implemented yet.** The firmware still sends the old format: every 5 s, only while an error exists, with one entry per faulty sensor and no `level`.
>
> ```json
> {
>   "event": "sensor_unit_error",
>   "timestamp": "2026-11-27T10:30:00Z",
>   "device_id": "SU202605001",
>   "error": [
>     { "sensor_id": "S04", "error": "invalid ADC pin" }
>   ]
> }
> ```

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

### `error`: device → server, device log

Uses the [standard device log](#error-topic-device-log-standard-for-all-devices) with `"event": "plug_log"`. `msg` starts with the outlet:

```json
{
  "event": "plug_log",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "level": "error",
  "msg": "baseA: overcurrent"
}
```

> **Firmware status (`v1.0`):** **not implemented yet.** The firmware still sends the old format: every 5 s, always, with both outlets in one string and no `level`. A value with both parts empty means no error.
>
> ```json
> {
>   "event": "plug_error",
>   "timestamp": "2026-11-27T10:30:00+0530",
>   "device_id": "SP202601001",
>   "error": "baseA: , baseB: "
> }
> ```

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

## Device 04: Vortex Smart Switch

Base topic: `vortex_device/smart_switch/{device_id}/`. The switch subscribes to `cmd_data` and `control_data`.

> **Firmware status:** **in development** ([vortex-switch](https://github.com/Vortex-Labs-git/vortex-switch)). This section is the **specification** the firmware is built to. Once a release branch exists, it becomes the source of truth like the other devices.

The Smart Switch drives a relay module with a **variable number of switches**, usually **8 or 16**. It has no current measurement. Each switch has its own name, state, schedule and sensor rule.

| Item | Value |
|------|-------|
| `switch_count` | Number of switches on this unit. Stored in the device's flash at the factory; OTA never changes it. Reported in every `state_data`. |
| `no` | Switch number, **1 to `switch_count`**. It matches the label on the relay board. |
| `name` | Up to **19 bytes** in UTF-8 (19 English letters, or about 6 Sinhala letters), stored in flash. The default is `Switch <no>`. |
| Schedule | Up to **5 entries** per switch. |
| Sensor rule | Up to **5 ranges** per switch, plus one linked sensor. |

**Switches are a list, not fixed keys.** Every message carries a `switches` array. Each entry names its switch with `no`. The device reports **all** switches. The server sends **only the switches it wants to change** (see [Partial updates](#partial-updates-smart-switch)).

### `status`: device → server, every 5 s

```json
{
  "event": "switch_status",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "status": "online",
  "bin_version": "1.0.0"
}
```

`bin_version` is the running firmware version. Compare it with the version you are about to send in an OTA update.

### `state_data`: device → server, every 5 s

```json
{
  "event": "switch_basic_data",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "switch_count": 8,
  "switches": [
    {
      "no": 1,
      "get_controller": { "schedule": false, "sensor": false },
      "get_data": { "name": "Hall light", "state": true }
    },
    {
      "no": 2,
      "get_controller": { "schedule": true, "sensor": false },
      "get_data": { "name": "Pump", "state": false }
    },
    {
      "no": 3,
      "get_controller": { "schedule": false, "sensor": true },
      "get_data": { "name": "Fan", "state": true }
    }
  ]
}
```

The example is shortened to 3 switches. The device always sends **every** switch, from `no` 1 to `switch_count`, in order.

| Field | Type | Meaning |
|-------|------|---------|
| `switch_count` | number | Number of switches on this unit (`8`, `16`, …). |
| `switches[].no` | number | Switch number, 1 to `switch_count`. |
| `switches[].get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active on this switch. Both `false` = manual. |
| `switches[].get_data.name` | string | Switch name stored on the device. |
| `switches[].get_data.state` | bool | Relay on or off, as driven now. |

A 16-switch `state_data` is about 1.8 KB.

### `error`: device → server, device log

Uses the [standard device log](#error-topic-device-log-standard-for-all-devices) with `"event": "switch_log"`. A message about one switch starts with `sw<no>: `. The switch keeps up to **30** entries in its buffer while offline (the standard says 20).

```json
{
  "event": "switch_log",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "level": "info",
  "msg": "sw3: on (schedule)"
}
```

What the switch logs:

| Level | Area | `msg` |
|-------|------|-------|
| `info` | Boot | `Powered on (v1.0.0)` · `Restarted (v1.0.0)` · `Restarted: <reason> (v1.0.0)`, where the reason is for example `WiFi updated`, `WiFi offline 20 min` or `Server unreachable 60 min` |
| `error` | Boot | `Restarted after <crash \| watchdog \| low power \| unknown> (v1.0.0)` |
| `info` | Network | `Online 12s after boot, AP …` (once per boot) |
| `warn` | Network | `Offline 340s. wifi drop r200 beacon_lost; …` (one summary when it is back online) · `WiFi offline ~3 min (…), restarting WiFi stack` · `WiFi offline ~20 min, reboot deferred (switch in use)` · `Server unreachable ~…` |
| `info` | Switch changed | `sw3: on (manual)` · `sw3: off (schedule)` · `sw3: on (sensor)`. Logged only when the relay really changes. |
| `info` | Schedule cycling | `sw3: schedule cycling 5s on / 5s off (Mon 08:00-08:30)` · `sw3: schedule cycling ended`. A `step` cycle is logged once at its start and end, not on every switch. |
| `error` | Sensor control | `sw3: linked sensor offline -> off (fail safe)` · `sw3: sensor value 72 matches no rule -> off` |
| `info` | Sensor control | `sw3: sensor back to normal`, after either error above |
| `info` | Settings saved | `sw3: schedule mode on` / `off` · `sw3: schedule updated: Mon 08:00-08:30 (30:0), Daily 18:00-18:10 (5:5)` · `sw3: schedule cleared` · `sw3: renamed to Pump` · `WiFi updated: SSID <ssid>` |
| `error` | Saving settings failed | `Schedule save failed (…)` · `Schedule mode save failed (…)` · `Switch names save failed (…)` · `Switch names save failed: open NVS (…)` · `Failed to open NVS (…)` · `Failed to write WiFi blob (…)` · `Invalid WiFi data: SSID empty` |
| `warn` | Defaults used | `Switch names reset to default` · `Switch count reset to default: 8` |
| `info` | Defaults used | `WiFi reset to default: SSID <ssid>` |
| `warn` | Clock | `RTC read failed, cannot set system time` · `NTP Time sync failed, using default system time` |
| `warn` | Memory | `Low memory: min free heap … bytes` |
| `info` | Firmware update | `Firmware update started: v1.0.0 -> v1.0.1` · `Firmware update done: v1.0.1` |
| `warn` | Firmware update | `OTA to v1.0.1 deferred: sw3 is on` (the first switch that is on), logged once per version |
| `error` | Firmware update | `Firmware update to v1.0.1 failed: <reason>` |
| `error` | Relay driver | `sw3: <driver error>`. **Not used yet:** the relays are driven by GPIO and the firmware has no per-switch error, so this entry never appears. |

### Partial updates (Smart Switch)

`cmd_data` and `control_data` for the switch are **partial**, unlike the plug:

1. **Only the switches listed in `switches` change.** The others keep their current settings.
2. **Inside a listed switch, a block that is left out keeps its current value.** For example, `{ "no": 5, "set_data": { "state": false } }` changes only the state of switch 5.
3. **To clear a list, send it empty:** `"schedule_info": []` or `"sensor_rule": {}`.
4. An entry with a `no` outside 1 to `switch_count`, or without `no`, is ignored. If the same `no` appears twice, the last one wins.
5. **Payload limit: 4096 bytes.** The device drops larger messages. One switch with 5 schedule entries and a sensor block is about 600 bytes, so send at most **6 full switches per message** and split larger updates over several messages.

### `cmd_data`: server → device

```json
{
  "event": "set_switch_basic",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "switches": [
    {
      "no": 2,
      "set_controller": { "schedule": false, "sensor": false },
      "set_data": { "name": "Pump", "state": true }
    },
    {
      "no": 5,
      "set_data": { "state": false }
    }
  ],
  "ota_update": {
    "version": "1.0.1",
    "url": "https://yourserver.com/firmware/smart_switch/v1.0.1.bin"
  }
}
```

| Field | Meaning |
|-------|---------|
| `switches[].no` (number) | Which switch. Required. |
| `switches[].set_controller.schedule` / `.sensor` (bool) | Turn schedule or sensor control on or off for that switch. Each one is optional. A change to `schedule` is saved to flash. Set at most one of them to `true`; if both are `true`, the switch holds its current state. |
| `switches[].set_data.state` (bool) | Relay on or off (manual control). Used only while both controllers are `false`. |
| `switches[].set_data.name` (string) | Renames the switch and **saves it to flash**. An empty name is ignored. Longer than 19 bytes (UTF-8) is cut. |
| `ota_update` | Object with `version` and `url` starts an OTA update. Leave it out for no update. OTA waits until every switch is off. |

`switches` can be left out, for example in a message that only carries `ota_update`.

### `control_data`: server → device

```json
{
  "event": "set_switch_control",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "switches": [
    {
      "no": 2,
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
          "last_seen": "2026-12-14T10:29:58",
          "sensor_type": "Moisture",
          "sensor_value": "45"
        }
      }
    },
    {
      "no": 3,
      "sensor": {
        "sensor_data": {
          "unit_id": "SU202605001",
          "sensor_id": "S01",
          "sensor_name": "room",
          "last_seen": "2026-12-14T10:29:58",
          "sensor_type": "Temperature",
          "sensor_value": "31"
        }
      }
    }
  ]
}
```

Switch 2 gets a new schedule, sensor rule and reading. Switch 3 only gets a new sensor reading; its schedule and rule stay as they are.

**Schedule:** `switches[].schedule.schedule_info`, up to **5** entries per switch. Entries beyond 5 are ignored. The format is the same as the plug's:

| Entry key | Format | Meaning |
|-----------|--------|---------|
| `day` | `"Sunday"` … `"Saturday"` or `"Every day"` | Day the entry applies to. |
| `"<on time>"` | key `"HH:MM:SS"` (or `HH:MM`), value `"HH:MM:SS"` | The **key** is the ON time and the **value** is the OFF time. |
| `step` | `"ON:OFF"` in seconds | Cycles the relay ON for *ON* seconds, then OFF for *OFF* seconds, inside the window. If *OFF* is `0` or `step` is missing, the relay stays ON for the whole window. If *ON* is `0`, it stays OFF. |

The schedule is saved in flash and runs only while `set_controller.schedule` is `true` for that switch. Outside every window the switch is OFF.

**Sensor rule:** `switches[].sensor.sensor_rule`, up to **5** ranges per switch (more are ignored). Otherwise the same as the plug:

- The key is `"<low>-<high>"`. The value is `"1"` (relay ON) or `"0"` (relay OFF); any non-zero value means ON.
- `sensor_data` works as for the valve and plug: **resend it with every new reading**. A message that holds only the `sensor_data` of one switch is enough.
- The rule runs only while `set_controller.sensor` is `true`:

| Condition | Switch action |
|-----------|---------------|
| Switch clock not set yet, `last_seen` not parseable, older than **30 s**, or more than 60 s in the future | OFF (fail-safe) |
| `sensor_value` ≤ 0 | Hold the current state |
| Value inside a rule's range | That rule's state |
| Value outside every range | OFF (fail-safe) |

### After a restart

Names and schedules are kept in flash. Controller flags, manual state, sensor rules and sensor data are not. After a restart (`Powered on` / `Restarted…` in the log), every switch starts **OFF in manual mode**, the same as the plug. The server should resend `cmd_data`, and `control_data` with the sensor rules, for every switch that isn't simply off and manual.

---

## Message flow

```mermaid
sequenceDiagram
    participant Device as Vortex Device
    participant Broker as MQTT Broker
    participant Server as WebServer

    Device->>Broker: CONNECT (client id = device_id, keep-alive 60 s, switch 30 s)
    Device->>Broker: SUBSCRIBE .../cmd_data, .../control_data (QoS 0)
    loop every 5 s
        Device->>Broker: PUBLISH .../status
        Device->>Broker: PUBLISH .../state_data
    end
    Device->>Broker: PUBLISH .../error (device log: one entry per event, buffered while offline)
    Broker->>Server: status / state_data / error

    Server->>Broker: PUBLISH .../cmd_data (full message)
    Broker->>Device: cmd_data
    Server->>Broker: PUBLISH .../control_data (full message, new sensor_data on each reading)
    Broker->>Device: control_data
```

## Changelog

| Date | Change |
|------|--------|
| 2026-12-14 | Smart Switch synced to the firmware: keep-alive 30 s, TLS broker default, 5 sensor rule ranges per switch, names up to 19 bytes, a log buffer of 30, and the actual log texts (save failures, `WiFi reset to default`, `OTA … deferred: sw3 is on`). The relay driver error is marked as not used yet. |
| 2026-12-14 | Added Device 04: Vortex Smart Switch (`SW`, `smart_switch`) as a specification. A dynamic `switches` array (`no` 1 to `switch_count`), partial `cmd_data` / `control_data`, up to 5 schedule entries per switch in the plug format, names saved from MQTT, `switch_log` device log. |
| 2026-11-29 | `error` topic standard synced to the valve firmware (`v3.3`, `bac1074`). Every entry is sent once and never repeated, faults are logged when they start and recovery as `info`, and `warn` is now used. Removed the 5 s repeat and the 15 s "solved" rule. Valve section lists every log message.|
| 2026-11-28 | `error` topic standardised as the device log (`*_log` with `level` = `info` / `warn` / `error`) for all devices. Active errors are repeated every 5 s, and the server treats an error as solved after 15 s without a repeat. Topic name unchanged. Firmware status noted per device. |
| 2026-11-27 | Rewritten to match the firmware (valve `v3.3`, sensor unit `v2.0`, plug `v1.0`). Added broker settings and rules for the server. Valve: `error` is now `valve_log`, `status` gains `bin_version`, `state_data` has no `Error`. Sensor unit: plain `S00` ids, numeric values, error list only while errors exist, `cmd_data` handles OTA only. Plug: `SP` id prefix, schedule and sensor-rule semantics. |
| 2026-11-27 | Converted from the Google Doc to Markdown. |
