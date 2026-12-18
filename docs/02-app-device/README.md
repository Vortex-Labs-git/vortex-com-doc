# 2 · Vortex App ↔ Vortex Device — Direct (WebSocket)

How the Vortex mobile app talks to a Vortex device directly over the device's own Wi-Fi network, with no WebServer involved. It's used to control a device offline and to configure it (Wi-Fi credentials, motor calibration, sensor configuration).

> **Source of truth: the device firmware.** This doc describes what these branches actually do:
>
> | Device | Repo | Branch | Firmware version |
> |--------|------|--------|------------------|
> | WiFi Valve | [vortex_valve_esp](https://github.com/Vortex-Labs-git/vortex_valve_esp/tree/v3.3) | `v3.3` | 3.3.9 |
> | Sensor Unit | [vortex-sensor-unit](https://github.com/Vortex-Labs-git/vortex-sensor-unit/tree/v2.0) | `v2.0` | 2.0.8 |
> | Smart Plug | [vortex-multi-plug](https://github.com/Vortex-Labs-git/vortex-multi-plug/tree/v1.0) | `v1.0` | 1.0.7 |
> | Smart Switch | [vortex-switch](https://github.com/Vortex-Labs-git/vortex-switch) | `main` | 1.0.3 |
>
> If the firmware changes, update this doc to match.

## Contents

- [Connection (all devices)](#connection-all-devices)
- [Rules that apply to every message](#rules-that-apply-to-every-message)
- [Connecting a device to a Vortex Hub](#connecting-a-device-to-a-vortex-hub)
- [Device 01: Vortex WiFi Valve](#device-01-vortex-wifi-valve)
- [Device 02: Vortex Sensor Unit](#device-02-vortex-sensor-unit)
- [Device 03: Vortex Smart Plug](#device-03-vortex-smart-plug)
- [Device 04: Vortex Smart Switch](#device-04-vortex-smart-switch)
- [LED indicators](#led-indicators)
- [Quick reference](#quick-reference)
- [Changelog](#changelog)

---

## Connection (all devices)

| Item | Value |
|------|-------|
| Device Wi-Fi (AP) SSID | `Vortex_<device_id>`, for example `Vortex_VA202601001` |
| Device Wi-Fi password | `CONFIG_ESP_WIFI_AP_PASSWORD` (default `12345678`) |
| Device IP | `192.168.4.1` |
| WebSocket URL | `ws://192.168.4.1/ws` |
| Passkey | `CONFIG_WS_PASSKEY_VALUE` (default `12345`) |
| Device ID prefixes | `VA` valve · `SU` sensor unit · `SP` smart plug · `SW` smart switch |

The device runs as an access point (AP) and a Wi-Fi client (STA) at the same time, so it can be reached directly even while it is online.

> The device also serves a browser config page at `http://192.168.4.1/`. It is separate from the app protocol and not covered here.

> **Vortex Hub Wi-Fi is not a device.** A Vortex Hub's Wi-Fi is also called `Vortex_…`: `Vortex_VHUB<digits>`, for example `Vortex_VHUB202611001`. The hub has a WebSocket at `ws://192.168.4.1/ws` too, but it belongs to the hub's own web page: it ignores `request_device_info` and never answers it. The app must skip SSIDs that start with `Vortex_VHUB` when it looks for devices.

### 1. Identify the device

The user connects the phone to the device's Wi-Fi. The app recognises a Vortex device from the `Vortex_` SSID prefix, opens the WebSocket and sends:

```json
{
  "event": "request_device_info",
  "timestamp": "2026-11-27T10:30:00+0530",
  "user_id": "uid001",
  "passkey": "12345"
}
```

| Field | Checked by device |
|-------|-------------------|
| `passkey` | **Yes.** Must equal the configured passkey. |
| `user_id`, `timestamp` | No |

### 2. Device response

If the passkey matches, the connection is marked **authorized** and the device replies:

```json
{
  "event": "device_info",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001"
}
```

- If the passkey is wrong, the device **sends nothing back**.
- Every other event is ignored until a valid `request_device_info` has been received.
- `request_device_info` can be sent again at any time, for example after reconnecting.

The app already knows which device IDs belong to the user (it saves them at login, see [doc 1 § 2](../01-app-webserver/README.md#2-adding-devices)). On the Home screen, devices in offline mode are marked with a **red** line, and the connected device, if it belongs to the user, with a **green** line.

```mermaid
sequenceDiagram
    participant App as Vortex App
    participant Device as Vortex Device (192.168.4.1)
    Note over App,Device: Phone joins Wi-Fi "Vortex_<device_id>"
    App->>Device: WS connect ws://192.168.4.1/ws
    App->>Device: request_device_info (passkey)
    Device-->>App: device_info (device_id)
    App->>Device: device_basic_info
    Device-->>App: valve_data / sensor_unit_info / plug_basic_data / switch_basic_data
```

---

## Rules that apply to every message

- **No acknowledgements.** Apart from the replies documented below, the device never answers. A bad or rejected request is only logged on the device.
- **Key names are case-insensitive.** The firmware matches keys without regard to case (`cJSON_GetObjectItem`). Still use the exact spelling shown here.
- **Timestamps.** The valve, plug and switch send `YYYY-MM-DDTHH:MM:SS±hhmm`, for example `2026-11-27T10:30:00+0530`. The sensor unit sends local time with a literal `Z`, for example `2026-11-27T10:30:00Z`. The device ignores the `timestamp` the app sends.
- **`device_id` checks.** Where a table says *"must match"*, a message with a different `device_id` is ignored.
- **Changes that restart the device.** Changing Wi-Fi credentials, and saving a sensor configuration on the sensor unit, restart the device, so the WebSocket closes. The app must reconnect and send `request_device_info` again.

---

## Connecting a device to a Vortex Hub

A device can reach the server through a Vortex Hub instead of a router ([doc 3, Devices behind a Vortex Hub](../03-webserver-device/README.md#devices-behind-a-vortex-hub)). The app connects it with the normal Wi-Fi event of the device:

| Device | Event |
|--------|-------|
| WiFi Valve | [`set_valve_wifi`](#change-the-valves-wi-fi-sta-credentials) |
| Sensor Unit | [`set_device_wifi`](#change-the-units-wi-fi-sta-credentials) |
| Smart Plug | [`set_plug_wifi`](#change-the-plugs-wi-fi-sta-credentials) |
| Smart Switch | [`set_switch_wifi`](#change-the-switchs-wi-fi-sta-credentials) |

- `wifi_data.ssid` = the hub's Wi-Fi name, `Vortex_<hub_id>`, for example `Vortex_VHUB202611001`.
- `wifi_data.password` = the hub's Wi-Fi password (set on the hub page, default `12345678`).
- The device saves the credentials and restarts, as with any router. When it joins a Wi-Fi whose name starts with `Vortex_VHUB`, it uses the hub's broker by itself. Nothing else is sent.
- The device must also be in the hub's device list, which is set on the hub's own web page. Otherwise the hub doesn't pass its messages.
- To move the device back to a router, send the router's credentials the same way.
- The device keeps its own Wi-Fi (`Vortex_<device_id>`), so the app can still connect to it directly while it is on the hub.

Firmware with hub mode: valve 3.4.1, sensor unit `v2.0` from `374d538`, plug `v1.0` from `a45d3b9`, switch 1.0.2. Older firmware treats the hub like any router and tries to reach the server broker through it.

---

## Device 01: Vortex WiFi Valve

The valve angle range is **0 (closed) to 90 (fully open)**.

### Read valve data

**App → Device: `device_basic_info`**

```json
{
  "event": "device_basic_info",
  "timestamp": "2026-11-27T10:30:00+0530",
  "data": {
    "user_id": "uid001",
    "device_id": "VA202601001",
    "device_name": "home valve"
  }
}
```

`data.device_id` must match. The other fields are ignored.

**Device → App: `valve_data`**

```json
{
  "event": "valve_data",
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
  },
  "Error": ""
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active. |
| `get_valvedata.angle` | number | Current angle, 0–90. |
| `get_valvedata.is_open` / `.is_close` | bool | Valve is fully open or fully closed. |
| `get_limitdata.is_open_limit` / `.is_close_limit` | bool | The open or close limit switch is fitted. |
| `get_limitdata.open_limit` / `.close_limit` | bool | The open or close limit switch is currently pressed. |
| `Error` | string | The current error text, or `""`. |

The valve sends `valve_data` only in reply to `device_basic_info`. To refresh, send the request again.

### Set the valve angle

**App → Device: `set_valve_basic`**

```json
{
  "event": "set_valve_basic",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "valve_data": {
    "set_angle": true,
    "angle": 45
  }
}
```

| Field | Used by device |
|-------|----------------|
| `valve_data.set_angle` (bool) | `true` moves the valve to `angle`. `false` releases manual control. |
| `valve_data.angle` (number) | Target angle, 0–90. |

- Any `set_valve_basic` over the WebSocket **turns schedule and sensor control off**, because direct control is always manual.
- `device_id` isn't checked. Fields the server-side message carries (`name`, `set_controller`, `ota_update`) are **ignored** here.
- No reply. Send `device_basic_info` to read the new state.

### Change the valve's Wi-Fi (STA) credentials

**App → Device: `set_valve_wifi`**

```json
{
  "event": "set_valve_wifi",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

If the SSID or password is different from the stored one, the valve saves it and **restarts**. If both are the same, nothing happens.

### Motor calibration

When the Motor Calibration screen opens:

**App → Device: `get_motor_calibration`**

```json
{
  "event": "get_motor_calibration",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001"
}
```

**Device → App: `get_motor_calibration`** (the reply uses the same event name)

```json
{
  "event": "get_motor_calibration",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "encoder_data": {
    "value": 2500,
    "close_limit": 2000,
    "open_limit": 3500
  }
}
```

`value` is the current position-sensor reading. `close_limit` and `open_limit` are the stored calibration values.

Each tap on **Turn clockwise** or **Turn anticlockwise**:

**App → Device: `set_motor_rotation`**

```json
{
  "event": "set_motor_rotation",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "set_motor": {
    "turn_clkwise": true,
    "turn_anticlkwise": false
  }
}
```

- Exactly one of the two must be `true`. Anything else is ignored.
- Each message runs the motor for **200 ms**, then stops it and cancels manual angle control.
- The device then replies with a fresh `get_motor_calibration` (above), so the app can show the live `value`.

When the user taps **Save** after recording the close and open values:

**App → Device: `set_motor_calibration`**

```json
{
  "event": "set_motor_calibration",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "VA202601001",
  "encoder_data": {
    "close_limit": 2000,
    "open_limit": 3500
  }
}
```

- Both values must be numbers, with `0 < close_limit < open_limit`. Otherwise the message is ignored.
- Valid values are applied immediately and saved to flash. There is no reply.

| Event | `device_id` must match |
|-------|:----------------------:|
| `get_motor_calibration`, `set_motor_rotation`, `set_motor_calibration` | ✓ |

```mermaid
sequenceDiagram
    participant App as Vortex App
    participant Valve as WiFi Valve
    App->>Valve: get_motor_calibration
    Valve-->>App: get_motor_calibration (encoder_data)
    loop each button tap
        App->>Valve: set_motor_rotation
        Note right of Valve: motor runs 200 ms
        Valve-->>App: get_motor_calibration (encoder_data)
    end
    App->>Valve: set_motor_calibration (close_limit, open_limit)
    Note right of Valve: saved to flash, no reply
```

---

## Device 02: Vortex Sensor Unit

### Sensors

| `sensor_id` | Sensor | Editable |
|-------------|--------|----------|
| `S00` | Built-in temperature (AHT10) | No |
| `S01` | Built-in humidity (AHT10) | No |
| `S02`–`S07` | External sensor slots | Yes: type and name |

Valid `sensor_type` strings: `Temperature`, `Humidity`, `Moisture`, `pH`, `Water Level 1`, `Water Level 2`. A slot with no type configured is not reported.

### Read sensor data

**App → Device: `device_basic_info`**

```json
{
  "event": "device_basic_info",
  "timestamp": "2026-11-27T10:30:00Z",
  "data": {
    "user_id": "uid001",
    "device_id": "SU202605001",
    "device_name": "garden 1"
  }
}
```

`data.device_id` must match.

**Device → App: `sensor_unit_info`**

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
| `device_name` | string | Always the literal `"device name"`. The unit doesn't store its own name, so the app should use the name it saved locally. |
| `no_sensors` | **number** | Number of entries in `data`. |
| `data[]` | array | `S00` and `S01` always, then each external sensor that is configured and working. |
| `data[].sensor_value` | **number** | |

### Change the unit's Wi-Fi (STA) credentials

**App → Device: `set_device_wifi`**

```json
{
  "event": "set_device_wifi",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

If the credentials are different from the stored ones, the unit saves them and **restarts**.

### Sensor configuration

When the Sensor Configuration screen opens:

**App → Device: `get_sensor_config`**

```json
{
  "event": "get_sensor_config",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001"
}
```

**Device → App: `get_sensor_config`** (the reply uses the same event name)

```json
{
  "event": "get_sensor_config",
  "device_id": "SU202605001",
  "timestamp": "2026-11-27T10:30:00Z",
  "no_sensors": 3,
  "sensor_data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "In-build Temparature" },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "In-build Humidity" },
    { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A" }
  ]
}
```

The built-in `S00` and `S01` are always listed first, then every configured external slot. The configuration is listed whether or not the sensor is currently working.

The user picks a type for each external slot from a dropdown and can edit its name. On **Save**:

**App → Device: `set_sensor_config`**

```json
{
  "event": "set_sensor_config",
  "timestamp": "2026-11-27T10:30:00Z",
  "device_id": "SU202605001",
  "no_sensors": 2,
  "sensor_data": [
    { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A" },
    { "sensor_id": "S04", "sensor_type": "Temperature", "sensor_name": "Temp 2" }
  ]
}
```

- `device_id` must match.
- `no_sensors` (number or string) limits how many `sensor_data` entries are read.
- Each entry needs string `sensor_id`, `sensor_type` and `sensor_name`. Only `S02`–`S07` are applied, so `S00` and `S01` are ignored and can be sent or left out.
- **The message replaces the whole external configuration.** Any slot not in the list is cleared. Send every external sensor you want to keep.
- If at least one slot was applied, the configuration is saved and the unit **restarts**. If none were valid, nothing changes.

---

## Device 03: Vortex Smart Plug

The plug has two outlets, `base_A` and `base_B`. On the single-outlet variant, `base_B` is still present in replies but is ignored in commands.

### Read plug data

**App → Device: `device_basic_info`**

```json
{
  "event": "device_basic_info",
  "timestamp": "2026-11-27T10:30:00+0530",
  "data": {
    "user_id": "uid001",
    "device_id": "SP202601001",
    "device_name": "home plug"
  }
}
```

`data.device_id` must match.

**Device → App: `plug_basic_data`**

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
  },
  "Error": ""
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active on this outlet. |
| `get_data.name` | string | Outlet name, stored on the plug. |
| `get_data.state` | bool | Relay on or off. |
| `get_current` | number | Measured current. |
| `Error` | string | `""` when there are no errors. Otherwise `"baseA: <msg>, baseB: <msg>"`. |

### Switch outlets / rename

**App → Device: `set_plug_basic`**

```json
{
  "event": "set_plug_basic",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "base_A": {
    "set_data": {
      "name": "plug_1",
      "state": true
    }
  },
  "base_B": {
    "set_data": {
      "name": "plug_2",
      "state": false
    }
  }
}
```

- Each outlet is optional; only the bases included are changed.
- For each included base, **schedule and sensor control are turned off** (direct control is manual). Changing `state` also disables that outlet's saved schedule.
- `name` (string) renames the outlet. An empty `name` is ignored for `base_B`.
- `set_controller` is ignored here, and `device_id` isn't checked. There is no reply.

### Change the plug's Wi-Fi (STA) credentials

**App → Device: `set_plug_wifi`**

```json
{
  "event": "set_plug_wifi",
  "timestamp": "2026-11-27T10:30:00+0530",
  "device_id": "SP202601001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

If the credentials are different from the stored ones, the plug saves them and **restarts**.

---

## Device 04: Vortex Smart Switch

> **Firmware status:** [vortex-switch](https://github.com/Vortex-Labs-git/vortex-switch) `main`, 1.0.3 (`f289d87`). This section matches that firmware.

The switch drives a relay module with a variable number of switches, usually **8 or 16** (`switch_count`). Each switch is numbered `no` 1 to `switch_count`, as labelled on the relay board. There is no current measurement. The message layout is the same as on MQTT ([doc 3, Device 04](../03-webserver-device/README.md#device-04-vortex-smart-switch)).

### Read switch data

**App → Device: `device_basic_info`**

```json
{
  "event": "device_basic_info",
  "timestamp": "2026-12-14T10:30:00+0530",
  "data": {
    "user_id": "uid001",
    "device_id": "SW202601001",
    "device_name": "living room board"
  }
}
```

`data.device_id` must match.

**Device → App: `switch_basic_data`**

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
  ],
  "Error": ""
}
```

The example is shortened to 3 switches. The device always sends **every** switch, from `no` 1 to `switch_count`, in order. The app builds one switch card per entry.

| Field | Type | Meaning |
|-------|------|---------|
| `switch_count` | number | Number of switches on this unit (`8`, `16`, …). |
| `switches[].no` | number | Switch number, 1 to `switch_count`. |
| `switches[].get_controller.schedule` / `.sensor` | bool | Schedule or sensor control is active on this switch. Both `false` = manual. |
| `switches[].get_data.name` | string | Switch name, stored on the device (up to 19 bytes in UTF-8: 19 English letters, or about 6 Sinhala letters). |
| `switches[].get_data.state` | bool | Relay on or off. |
| `Error` | string | `""` when there are no errors. Otherwise only the switches with an error, for example `"sw3: <msg>, sw7: <msg>"`. The current firmware has no per-switch errors (GPIO relays), so it is always `""`. |

### Switch / rename

**App → Device: `set_switch_basic`**

```json
{
  "event": "set_switch_basic",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "switches": [
    { "no": 2, "set_data": { "state": true } },
    { "no": 5, "set_data": { "name": "Garden light" } }
  ]
}
```

- **Partial:** only the switches listed change. List just the switch the user touched.
- `no` must be 1 to `switch_count`; other entries are ignored.
- `set_data.state` (bool) switches the relay. That switch goes to **manual**: its schedule and sensor control are turned off, and its schedule mode is saved as off.
- `set_data.name` (string) renames the switch and saves it to flash. A rename alone doesn't change the mode or state. An empty name is ignored.
- `set_controller` is ignored here, and `device_id` isn't checked. There is no reply; send `device_basic_info` to read the new state.

### Change the switch's Wi-Fi (STA) credentials

**App → Device: `set_switch_wifi`**

```json
{
  "event": "set_switch_wifi",
  "timestamp": "2026-12-14T10:30:00+0530",
  "device_id": "SW202601001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

If the credentials are different from the stored ones, the switch saves them and **restarts**. The SSID can't be empty, and the SSID and password must fit the switch's buffers (31 and 63 characters); otherwise the message is ignored. To put the switch on a Vortex Hub, send the hub's Wi-Fi here ([Connecting a device to a Vortex Hub](#connecting-a-device-to-a-vortex-hub)).

---

## LED indicators

All devices use the same patterns. Blink times are *on / off*.

| Red LED | Green LED | State |
|---------|-----------|-------|
| — | Blinks 500 ms / 500 ms | **Discover mode.** Trying to connect to the router, with the device AP active. |
| — | Blinks 500 ms / 2 s | A phone or other client is connected to the device AP. |
| — | Blinks 500 ms / 5 s | Connected to the router and online. |
| Blinks 1 s / 1 s | (unchanged) | OTA firmware update in progress. |
| On | — | **Valve only:** a valve move failed. Turns off after the next successful move. The sensor unit, plug and switch don't use the red LED for errors. |

At power-on both LEDs light briefly during the self-test.

---

## Quick reference

| Event | Direction | Valve | Sensor Unit | Smart Plug | Smart Switch | Reply |
|-------|-----------|:-----:|:-----------:|:----------:|:------------:|-------|
| `request_device_info` | App → Device | ✓ | ✓ | ✓ | ✓ | `device_info` (only if the passkey is OK) |
| `device_basic_info` | App → Device | ✓ | ✓ | ✓ | ✓ | `valve_data` / `sensor_unit_info` / `plug_basic_data` / `switch_basic_data` |
| `set_valve_basic` | App → Device | ✓ | | | | — |
| `set_plug_basic` | App → Device | | | ✓ | | — |
| `set_switch_basic` | App → Device | | | | ✓ | — |
| `set_valve_wifi` | App → Device | ✓ | | | | — (restarts) |
| `set_device_wifi` | App → Device | | ✓ | | | — (restarts) |
| `set_plug_wifi` | App → Device | | | ✓ | | — (restarts) |
| `set_switch_wifi` | App → Device | | | | ✓ | — (restarts) |
| `get_motor_calibration` | App → Device | ✓ | | | | `get_motor_calibration` |
| `set_motor_rotation` | App → Device | ✓ | | | | `get_motor_calibration` |
| `set_motor_calibration` | App → Device | ✓ | | | | — |
| `get_sensor_config` | App → Device | | ✓ | | | `get_sensor_config` |
| `set_sensor_config` | App → Device | | ✓ | | | — (restarts) |

## Changelog

| Date | Change |
|------|--------|
| 2026-12-18 | Added "Connecting a device to a Vortex Hub": the app sends the hub's Wi-Fi (`Vortex_VHUB…`) with the device's normal Wi-Fi event. The app must not treat a `Vortex_VHUB…` network as a device. Smart Switch synced to the released firmware (`main`, 1.0.3) and no longer a specification. |
| 2026-12-14 | Smart Switch synced to the firmware: switch names are up to 19 bytes (UTF-8), and `Error` is always `""` for now. |
| 2026-12-14 | Added Device 04: Vortex Smart Switch (`SW`) as a specification: `switch_basic_data` with a dynamic `switches` array, partial `set_switch_basic`, `set_switch_wifi`. |
| 2026-11-27 | Rewritten to match the firmware (valve `v3.3`, sensor unit `v2.0`, plug `v1.0`). Added connection details, types, validation rules and restart behaviour. Updated the Wi-Fi events, the sensor unit's `no_sensors`/`sensor_value` (numbers) and `device_name`, the lowercase calibration keys and the LED patterns. |
| 2026-11-27 | Converted from the Google Doc to Markdown. |
