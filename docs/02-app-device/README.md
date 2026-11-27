# 2 · Vortex App ↔ Vortex Device — Direct (WebSocket)

How the Vortex mobile app talks to a Vortex device directly over the device's own Wi-Fi network, with no WebServer involved. It's used to control a device offline and to configure it (Wi-Fi credentials, motor calibration, sensor configuration).

## Contents

- [Connection establishment (all devices)](#connection-establishment-all-devices)
- [Device 01: Vortex WiFi Valve](#device-01-vortex-wifi-valve)
- [Device 02: Vortex Sensor Unit](#device-02-vortex-sensor-unit)
- [Device 03: Vortex Smart Plug](#device-03-vortex-smart-plug)
- [Quick reference](#quick-reference)
- [Open questions](#open-questions)
- [Changelog](#changelog)

---

## Connection establishment (all devices)

This handshake is the same for every device. Only the returned `device_id` prefix differs (`VA`, `SU`, `SP`).

### 1. Identify the device

While the Vortex device is in **Discover** mode, the user first connects their phone to the device's Wi-Fi network.

Then the user opens the Vortex app. The app checks the SSID of the connected Wi-Fi to see whether it belongs to a Vortex device. If it does, the app asks the device for its information:

```json
{
  "event": "request_device_info",
  "timestamp": "2025-01-15T10:30:00Z",
  "user_id": "uid001",
  "passkey": "key"
}
```

### 2. Device response

The device reads the request and, if the request is authorized, responds with its information:

```json
{
  "event": "device_info",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202505001"
}
```

The app already knows which device IDs belong to the user, because it saves the user's devices locally at login (see [doc 1 § 2](../01-app-webserver/README.md#2-adding-devices)). On the Home screen:

- devices in offline mode are marked with a **red** line;
- the connected device, if it belongs to the user, is marked with a **green** line.

After this the user can control the device in offline mode.

```mermaid
sequenceDiagram
    participant App as Vortex App
    participant Device as Vortex Device (AP)
    Note over App,Device: Phone joins the device's Wi-Fi
    App->>Device: request_device_info (user_id, passkey)
    Device-->>App: device_info (device_id)
    App->>Device: device_basic_info
    Device-->>App: valve_data / sensor_unit_info / plug_basic_data
```

---

## Device 01: Vortex WiFi Valve

### User indicators (LEDs)

| Red LED | Green LED | State |
|---------|-----------|-------|
| — | Blinks every 1 s | **Discover mode.** The device tries to connect to the Wi-Fi router and acts as a Wi-Fi source (AP) at the same time. |
| — | Blinks every 3 s | An external device is connected to the device's Wi-Fi source. |
| — | Blinks every 5 s | Connected to the internet through the Wi-Fi router and working. |
| On for a while, then off | — | An error was detected. |
| Blinks every 1 s | Blinks every 5 s | OTA update mode. |

### Details screen: viewing data

#### 1. User opens the valve

When the user taps a valve on the Home screen, the app requests the valve's data:

```json
{
  "event": "device_basic_info",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "user_id": "uid001",
    "device_id": "VA202505001",
    "device_name": "home valve"
  }
}
```

#### 2. Device response

The valve responds with its current data:

```json
{
  "event": "valve_data",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202505001",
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

### Details screen: editing data

#### 1. Valve basic data

The same Valve Details screen is used, but the user can only control the connected valve:

- fully open / fully close;
- set a specific angle.

When the user edits the nickname or changes the angle, the app sends:

```json
{
  "event": "set_valve_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202505001",
  "set_controller": {
    "schedule": false,
    "sensor": false
  },
  "valve_data": {
    "name": "MainValve01",
    "set_angle": true,
    "angle": 45
  },
  "ota_update": false
}
```

#### 2. STA-mode Wi-Fi credentials

**Change Wi-Fi Connection** opens a popup asking for Wi-Fi details. When the user taps **Save**, the app sends:

```json
{
  "event": "set_valve_wifi",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202505001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

#### 3. Motor calibration

Tapping the motor calibration button opens the **Motor Calibration** screen. On opening, the app sends:

```json
{
  "event": "get_motor_calibration",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001"
}
```

The device responds with its encoder data, which fills in the Motor Calibration screen:

```json
{
  "event": "get_motor_calibration",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "encoder_data": {
    "value": 2500,
    "close_limit": 2000,
    "open_limit": 3500
  }
}
```

The **Turn motor clockwise** and **Turn motor anticlockwise** buttons turn the valve. The user keeps tapping the button to keep the motor turning, and the app sends this on each tap:

```json
{
  "event": "set_motor_rotation",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "set_motor": {
    "turn_clkwise": true,
    "turn_anticlkwise": false
  }
}
```

The device answers each rotation with the same `get_motor_calibration` message as above, so the app can show the live encoder value.

**Set close value** and **Set open value** record the current encoder value as the close or open limit in the app and show it in a text field. When the user taps **Save**, the app sends the recorded values:

```json
{
  "event": "set_motor_calibration",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202604001",
  "encoder_data": {
    "Close_limit": 2000,
    "Open_limit": 3500
  }
}
```

```mermaid
sequenceDiagram
    participant App as Vortex App
    participant Valve as WiFi Valve
    App->>Valve: get_motor_calibration
    Valve-->>App: get_motor_calibration (encoder_data)
    loop each button tap
        App->>Valve: set_motor_rotation
        Valve-->>App: get_motor_calibration (encoder_data)
    end
    App->>Valve: set_motor_calibration (Close_limit, Open_limit)
```

---

## Device 02: Vortex Sensor Unit

### User indicators (LEDs)

| LED | Pattern | State |
|-----|---------|-------|
| Green | Blinks every 1 s | **Discover mode.** The device tries to connect to the Wi-Fi router and acts as a Wi-Fi AP at the same time. |
| Green | Blinks every 3 s | An external device is connected to the device's Wi-Fi AP. |
| Green | Blinks every 5 s | Connected to the internet through Wi-Fi and working. |
| Red | On for a while, then off | An error was detected. |

### Details screen: viewing data

#### 1. User opens the sensor unit

When the user taps a sensor unit on the Home screen, the app requests its data:

```json
{
  "event": "device_basic_info",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "user_id": "uid001",
    "device_id": "SU202505001",
    "device_name": "garden 1"
  }
}
```

#### 2. Device response

The sensor unit responds with its current data:

```json
{
  "event": "sensor_unit_info",
  "device_id": "SU202601003",
  "device_name": "garden 1",
  "timestamp": "2026-02-10T20:50:12+00:00",
  "no_sensors": "3",
  "data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "Temp 1", "sensor_value": "25" },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "Hum 1", "sensor_value": "25" },
    { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A", "sensor_value": "30" }
  ]
}
```

### Details screen: editing data

#### 1. STA-mode Wi-Fi credentials

**Change Wi-Fi Connection** opens a popup asking for Wi-Fi details. When the user taps **Save**, the app sends:

```json
{
  "event": "set_device_wifi",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202505001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

#### 2. Sensor configuration

Tapping **Sensor Configuration** opens the Sensor Configuration screen. On opening, the app sends:

```json
{
  "event": "get_sensor_config",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202505001"
}
```

The sensor unit responds with its configuration, which fills in the screen:

```json
{
  "event": "get_sensor_config",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202505001",
  "no_sensors": "3",
  "sensor_data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "In-build Temp" },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "In-build Humidity" },
    { "sensor_id": "S03", "sensor_type": "Temperature", "sensor_name": "Temp 2" }
  ]
}
```

The user can change each sensor's type from a dropdown and edit its name. The first two sensors are built in and can't be edited. After the changes, the user taps **Save** and the app sends:

```json
{
  "event": "set_sensor_config",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202505001",
  "no_sensors": "3",
  "sensor_data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "In-build Temp" },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "In-build Humidity" },
    { "sensor_id": "S03", "sensor_type": "Temperature", "sensor_name": "Temp 2" }
  ]
}
```

---

## Device 03: Vortex Smart Plug

### User indicators (LEDs)

| Red LED | Green LED | State |
|---------|-----------|-------|
| — | Blinks every 1 s | **Discover mode.** The device tries to connect to the Wi-Fi router and acts as a Wi-Fi source (AP) at the same time. |
| — | Blinks every 3 s | An external device is connected to the device's Wi-Fi source. |
| — | Blinks every 5 s | Connected to the internet through the Wi-Fi router and working. |
| On for a while, then off | — | An error was detected. |
| Blinks every 1 s | Blinks every 5 s | OTA update mode. |

### Details screen: viewing data

#### 1. User opens the plug

When the user taps a plug on the Home screen, the app requests the device's data:

```json
{
  "event": "device_basic_info",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "user_id": "uid001",
    "device_id": "SP202505001",
    "device_name": "home plug"
  }
}
```

#### 2. Device response

The plug responds with its current data for both outlets (`base_A`, `base_B`):

```json
{
  "event": "plug_basic_data",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SP202604001",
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
  },
  "Error": ""
}
```

### Details screen: editing data

#### 1. Switch basic data

The same Details screen is used, but the user can only control the connected device:

- ON / OFF control;
- set schedule.

When the user edits the nickname or changes an outlet's state, the app sends:

```json
{
  "event": "set_plug_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SP202604001",
  "base_A": {
    "set_controller": {
      "schedule": false,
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
  }
}
```

#### 2. STA-mode Wi-Fi credentials

**Change Wi-Fi Connection** opens a popup asking for Wi-Fi details. When the user taps **Save**, the app sends:

```json
{
  "event": "set_plug_wifi",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SP202505001",
  "wifi_data": {
    "ssid": "myNetWork",
    "password": "1234"
  }
}
```

---

## Quick reference

| Event | Direction | Valve | Sensor Unit | Smart Plug |
|-------|-----------|:-----:|:-----------:|:----------:|
| `request_device_info` | App → Device | ✓ | ✓ | ✓ |
| `device_info` | Device → App | ✓ | ✓ | ✓ |
| `device_basic_info` | App → Device | ✓ | ✓ | ✓ |
| `valve_data` | Device → App | ✓ | | |
| `sensor_unit_info` | Device → App | | ✓ | |
| `plug_basic_data` | Device → App | | | ✓ |
| `set_valve_basic` | App → Device | ✓ | | |
| `set_plug_basic` | App → Device | | | ✓ |
| `set_valve_wifi` / `set_device_wifi` / `set_plug_wifi` | App → Device | ✓ | ✓ | ✓ |
| `get_motor_calibration` | both ways | ✓ | | |
| `set_motor_rotation` | App → Device | ✓ | | |
| `set_motor_calibration` | App → Device | ✓ | | |
| `get_sensor_config` | both ways | | ✓ | |
| `set_sensor_config` | App → Device | | ✓ | |

---

## Open questions

**Fixed while converting.** JSON syntax only: trailing commas removed, missing commas and quotes added, and arrays written inside quotes shown as real JSON arrays. Field names were kept exactly as in the source.

1. **Connection details not stated:** the device's AP IP address, WebSocket port and path, the SSID pattern the app looks for, and how `passkey` is generated and checked.
2. **Arrays as strings?** `sensor_unit_info.data` and `sensor_data` were quoted in the source. Confirm whether they're sent as real arrays or as JSON-encoded strings.
3. **Wi-Fi event names differ per device:** `set_valve_wifi`, `set_device_wifi`, `set_plug_wifi`.
4. **Sensor Unit LED table** uses the older layout (no OTA row). Is the OTA pattern the same as on the valve and plug?
5. **Replies not stated:** what the device sends back after `set_valve_basic`, `set_plug_basic`, the `set_*_wifi` messages, `set_motor_calibration` and `set_sensor_config`, and the error format when a request is not authorized.
6. **Casing:** `Close_limit` / `Open_limit` in `set_motor_calibration` vs `close_limit` / `open_limit` in `get_motor_calibration`; also `Error` with a capital E.
7. **Plug device IDs:** `SP…` is used here, but the MQTT doc uses `PU…`.
8. **Example IDs:** the `sensor_unit_info` example uses `SU202601003`, while the request was for `SU202505001`.

## Changelog

| Date | Change |
|------|--------|
| 2026-11-27 | Converted from the Google Doc to Markdown. Added Smart Plug and the new LED table. |
