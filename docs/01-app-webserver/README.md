# 1 · Vortex App ↔ WebServer (REST / WebSocket)

How the Vortex mobile app talks to the Vortex WebServer.

- **REST** is used for login, password changes and every edit the user makes.
- **WebSocket** is used for live data. The app subscribes to the data for the screen it is showing, and the server pushes updates every 2 seconds.

## Contents

- [Quick reference](#quick-reference)
- [1. User authentication & Home page](#1-user-authentication--home-page)
- [2. Adding devices](#2-adding-devices)
- [3. Device detail screen](#3-device-detail-screen)
  - [A. WiFi Valve](#a-wifi-valve)
  - [B. Sensor Unit](#b-sensor-unit)
  - [C. Smart Plug](#c-smart-plug)
- [Message flow](#message-flow)
- [Open questions](#open-questions)
- [Changelog](#changelog)

## Quick reference

### REST endpoints

| Endpoint | Method | Auth | Events / purpose |
|----------|--------|------|------------------|
| `login.php` | POST | none | Login |
| `change_password.php` | POST | Bearer JWT | Change password |
| `control_device.php` | POST | not stated | `set_valve_basic`, `set_valve_schedule`, `set_valve_sensor` |
| `control_sensor_unit.php` | POST | not stated | `set_device_basic` (Sensor Unit) |
| `control_plug.php` | POST | not stated | `set_plug_basic`, `set_plug_schedule`, `set_plug_sensor` |
| not stated | — | — | `get_user_sensors` |

### WebSocket subscriptions

| App sends | Server pushes every 2 s |
|-----------|-------------------------|
| `subscribe` · `device_list` | `devices_data` |
| `subscribe` · `device_detail` with a `VA…` id | `device_basic_detail` + `device_schedule` |
| `subscribe` · `device_detail` with a `SU…` id | `device_basic_detail` (sensor unit layout) |
| `subscribe` · `device_detail` with a `SP…` id | `device_basic_detail` + `device_schedule` (plug layout) |

Only one subscription runs at a time. Sending a new `subscribe` replaces the current one, and the pushes stop when the WebSocket closes.

### Device ID prefixes

The app identifies a device's type from the first two characters of its id.

| Prefix | Device | Example |
|--------|--------|---------|
| `VA` | WiFi Valve | `VA202601001` |
| `SU` | Sensor Unit | `SU202601001` |
| `SP` | Smart Plug | `SP202601001` |

---

## 1. User authentication & Home page

### 1.1 User credential provisioning

- The Vortex Network Admin creates the initial username and password. The username is always the user's email address.
- The credentials are sent to the user by email.
- The mobile app uses these credentials to log in.

### 1.2 Mobile app login (REST)

When the user enters their username and password and taps **Sign In**, the app sends:

`POST login.php`

```json
{
  "username": "testuser",
  "password": "mypassword123"
}
```

If the credentials are valid, the server responds:

```json
{
  "success": true,
  "message": "Login successful",
  "access_token": "<jwt_token_here>",
  "refresh_token": "no_refresh",
  "user": {
    "id": "<user_id>",
    "name": "<user_name>",
    "email": "<user_email>",
    "contact": null
  }
}
```

- `access_token` is used for authenticated API calls.
- `refresh_token` is used to get a new access token without logging in again.

### 1.3 WebSocket connection & authentication (Bearer JWT)

The WebSocket handshake is authenticated with the JWT. Once login has succeeded, the app connects to the server over WebSocket. The WebSocket layer identifies the user from the token (typically through headers, token authentication or parameters), so later messages don't carry credentials.

### 1.4 Device data push (WebSocket)

When the Home page (device list) is shown, the app sends:

```json
{
  "event": "subscribe",
  "process": "device_list"
}
```

The server:

1. Works out which devices belong to the authenticated user, by querying the device info table with the user from the JWT.
2. Sends the device data to the app:

```json
{
  "event": "devices_data",
  "user_id": "uid001",
  "devices": 2,
  "device_list": [
    {
      "id": "VA202601001",
      "name": "MainValve01",
      "version": "WiFi Valve v1.0",
      "last_seen": "2026/05/24/35"
    },
    {
      "id": "SU202601002",
      "name": "sensors_2",
      "version": "Sensor unit v1.0",
      "last_seen": "2026/05/24/35"
    }
  ],
  "timestamp": "2026-02-10T20:27:59+00:00"
}
```

- The app shows the user's device list on the Home page from `device_list`.
- The device type comes from the id prefix (see [Device ID prefixes](#device-id-prefixes)).
- The server sends this message every 2 seconds. It starts only after the app sends the `device_list` subscribe, and continues until the WebSocket closes or another subscribe (for example `device_detail`) is sent.

### 1.5 Change password (REST)

The **Change Password** option lets the user change their account password. The app sends this with the Bearer token (JWT):

`POST change_password.php`

```json
{
  "old_password": "mypassword123",
  "new_password": "mynewpassword"
}
```

If the password is saved, the server responds:

```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

---

## 2. Adding devices

- In the current design, end users can't add or register Vortex devices to their accounts. Device assignment is managed only by the Vortex Network Admin, through the admin interface or backend tools.
- When the app receives the device list, it must save it locally so the user's devices can be shown while offline. The saved list is also used later to work with devices directly in ESP32 AP mode (see [doc 2](../02-app-device/README.md)).

---

## 3. Device detail screen

When the user taps a device on the Home screen, the app sends a WebSocket request for that device's details. The app routes to the matching details page from the device id prefix:

| Prefix | Details page |
|--------|--------------|
| `VA` | WiFi Valve details |
| `SU` | Sensor Unit details |
| `SP` | Smart Plug details |

All detail subscriptions behave the same way. After the `device_detail` subscribe, the server sends the detail messages every 2 seconds until the WebSocket closes or the app sends the `device_list` subscribe. So from the moment the WebSocket opens, the app is always receiving one of the two data sets (device list or device detail).

### A. WiFi Valve

#### A.1 User opens a valve

```json
{
  "event": "subscribe",
  "process": "device_detail",
  "device_id": "VA202601003"
}
```

#### A.2 Server response messages

The server checks the user and device, then sends two messages.

**Basic valve data**

```json
{
  "event": "device_basic_detail",
  "device_id": "VA202601003",
  "data": {
    "id": "VA202601003",
    "user_id": "VA202601001",
    "vwv_name": "valve_1",
    "vwv_version": "v_1.0",
    "vwv_last_seen": null,
    "vwv_is_close": 0,
    "vwv_is_open": 0,
    "vwv_pos": 0,
    "user_set_pos": 0,
    "user_vwv_pos": 0,
    "user_schedule_ctrl": 0,
    "user_sensor_ctrl": 0,
    "vwv_ol_active": 0,
    "vwv_ol_state": 0,
    "vwv_cl_active": 0,
    "vwv_cl_state": 0
  },
  "timestamp": "2026-02-10T20:50:12+00:00"
}
```

**Valve control data (schedule & sensor)**

```json
{
  "event": "device_schedule",
  "device_id": "VA202601001",
  "schedule": {
    "schedule": [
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
      "unit_id": "SU200001001",
      "sensor_id": "S02",
      "sensor_name": "moisture 1",
      "sensor_type": "Moisture",
      "sensor_value": 8,
      "last_seen": "2026-08-01 17:02:32",
      "status": "ok"
    }
  },
  "timestamp": "2026-03-08T18:01:11+00:00"
}
```

#### A.3 UI rendering logic

- **Case 1, control method.** Switch how the device is controlled: Manual or Schedule.
- **Case 2, control by.** Set up the control method, create schedules, and connect sensor data.

#### A.4 Edit basic valve data (REST)

| Item | Behaviour |
|------|-----------|
| Valve nickname | Edited with an **Edit** button in the details section. |
| Control method | Manual or schedule. Choosing schedule hides the manual control part. |
| Control by | Three options: manual, schedule, sensor. |
| Valve control | Fully open, fully close, or set a specific angle. |

When the user edits the nickname or changes the angle, the app sends:

`POST control_device.php`

```json
{
  "event": "set_valve_basic",
  "timestamp": "2025-01-15T10:30:00Z",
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
  "ota_update": false
}
```

#### A.5 Edit schedule and sensor attachment (REST)

Editable sections:

- **Schedule:** add, edit or delete schedule entries (day, time).
- **Sensor:** update sensor IDs and the upper and lower limit thresholds.

When the user changes schedule or sensor settings and taps **Save**, the app sends one of the following to `POST control_device.php`.

Schedule:

```json
{
  "event": "set_valve_schedule",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202601001",
  "set_sheduledata": {
    "schedule_info": [
      { "day": "Monday", "08:00-08:20": "90" },
      { "day": "Monday", "18:00-18:20": "90" }
    ]
  }
}
```

Sensor:

```json
{
  "event": "set_valve_sensor",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202601001",
  "set_sensordata": {
    "sensor_rule": {
      "0-30": "0",
      "31-60": "75",
      "61-100": "0"
    },
    "sensor_data": {
      "unit_id": "SU202601003",
      "unit_name": "unit_1",
      "sensor_id": "S02",
      "sensor_name": "moist",
      "sensor_type": "Moisture"
    }
  }
}
```

If the update succeeds, the server responds:

```json
{
  "success": true,
  "message": "Valve control configuration updated"
}
```

#### A.6 Request the user's available sensors (REST)

To attach a sensor to a valve, the user must first pick one of their sensor units and one of its sensors. To get the available sensors, the app sends:

```json
{
  "event": "get_user_sensors",
  "user_id": "uid002",
  "device_id": "VA202601003"
}
```

The server responds:

```json
{
  "event": "user_sensor_units",
  "user_id": "uid002",
  "device_id": "VA202601003",
  "No_sensor_units": "2",
  "sensor_units": [
    {
      "unit_id": "SU202601003",
      "unit_name": "garden 1",
      "unit_last_seen": "20:50:12",
      "no_sensors": "3",
      "sensor_data": [
        { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "Temp 1" },
        { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "Hum 1" },
        { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A" }
      ]
    },
    {
      "unit_id": "SU202601003",
      "unit_name": "garden 1",
      "unit_last_seen": "20:50:12",
      "no_sensors": "2",
      "sensor_data": [
        { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "Temp 1" },
        { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "Hum 1" }
      ]
    }
  ]
}
```

### B. Sensor Unit

#### B.1 User opens a sensor unit

```json
{
  "event": "subscribe",
  "process": "device_detail",
  "device_id": "SU202601003"
}
```

#### B.2 Server response message

The server checks the user and device, then sends:

```json
{
  "event": "device_basic_detail",
  "id": "SU202601003",
  "user_id": "uid002",
  "unit_name": "garden 1",
  "unit_version": "Sensor unit v1.0",
  "unit_last_seen": "20:50:12",
  "timestamp": "2026-02-10T20:50:12+00:00",
  "no_sensors": "3",
  "sensor_data": [
    { "sensor_id": "S00", "sensor_type": "Temperature", "sensor_name": "Temp 1", "sensor_value": "25" },
    { "sensor_id": "S01", "sensor_type": "Humidity", "sensor_name": "Hum 1", "sensor_value": "25" },
    { "sensor_id": "S03", "sensor_type": "Moisture", "sensor_name": "plant A", "sensor_value": "30" }
  ]
}
```

> The valve, sensor unit and plug all use the event name `device_basic_detail`, but each has a different layout. The app tells them apart by the device id prefix.

#### B.3 Edit sensor unit data (REST)

The unit nickname is edited with an **Edit** button in the details section. When the user changes it, the app sends:

`POST control_sensor_unit.php`

```json
{
  "event": "set_device_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SU202601001",
  "unit name": "sensor unit",
  "ota_update": false
}
```

### C. Smart Plug

The Smart Plug has two outlets, `base_A` and `base_B`. Each one is controlled separately and has its own schedule and sensor rule.

#### C.1 User opens a plug

```json
{
  "event": "subscribe",
  "process": "device_detail",
  "device_id": "SP202601003"
}
```

#### C.2 Server response messages

The server checks the user and device, then sends two messages.

**Basic plug data**

```json
{
  "event": "device_basic_detail",
  "device_id": "SP202601003",
  "timestamp": "2026-02-10T20:50:12+00:00",
  "data": {
    "id": "SP202601003",
    "user_id": "SP202601001",
    "plug_name": "plug_1",
    "plug_version": "v_1.0",
    "plug_last_seen": "",
    "base_A": {
      "name": "base 1",
      "state": false,
      "usr_state": false,
      "sch_ctrl": false,
      "sen_ctrl": false
    },
    "base_B": {
      "name": "base 2",
      "state": false,
      "usr_state": false,
      "sch_ctrl": false,
      "sen_ctrl": false
    },
    "wattage": {
      "base_A": 0,
      "base_B": 0
    }
  }
}
```

**Plug control data (schedule & sensor)**

```json
{
  "event": "device_schedule",
  "device_id": "SP202601001",
  "timestamp": "2026-03-08T18:01:11+00:00",
  "base_A": {
    "schedule": {
      "schedule_info": [
        { "day": "Monday", "08:00-08:20": "90", "step": "20:0" },
        { "day": "Monday", "18:00-18:20": "90", "step": "5:5" }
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
  },
  "base_B": {
    "schedule": {
      "schedule_info": [
        { "day": "Monday", "08:00-08:20": "90", "step": "20:0" },
        { "day": "Monday", "18:00-18:20": "90", "step": "5:5" }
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
}
```

#### C.3 UI rendering logic

- **Case 1, control method.** Switch how the device is controlled: Manual or Schedule.
- **Case 2, control by.** Set up the control method, create schedules, and connect sensor data.

#### C.4 Edit basic plug data (REST)

| Item | Behaviour |
|------|-----------|
| Plug nickname | Edited with an **Edit** button in the details section. |
| Control method | Manual or schedule. Choosing schedule hides the manual control part. |
| Control by | Three options: manual, schedule, sensor. |
| Plug control | Turn each outlet ON or OFF. |

When the user edits the nickname or changes the state, the app sends:

`POST control_plug.php`

```json
{
  "event": "set_plug_basic",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SP202601001",
  "plug_name": "plug 1",
  "base_A": {
    "set_controller": {
      "schedule": true,
      "sensor": false
    },
    "set_data": {
      "name": "plug_1",
      "usr_state": true
    }
  },
  "base_B": {
    "set_controller": {
      "schedule": false,
      "sensor": false
    },
    "set_data": {
      "name": "plug_2",
      "usr_state": false
    }
  }
}
```

#### C.5 Edit schedule and sensor attachment (REST)

Editable sections:

- **Schedule:** add, edit or delete schedule entries (day, time).
- **Sensor:** update sensor IDs and the upper and lower limit thresholds.

When the user changes schedule or sensor settings and taps **Save**, the app sends one of the following to `POST control_plug.php`.

Schedule:

```json
{
  "event": "set_plug_schedule",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "SP202601001",
  "set_sheduledata": {
    "base_A": {
      "schedule_info": [
        { "day": "Monday", "08:00-08:20": "90", "step": "20:0" },
        { "day": "Monday", "18:00-18:20": "90", "step": "5:5" }
      ]
    },
    "base_B": {
      "schedule_info": [
        { "day": "Monday", "08:00-08:20": "90", "step": "20:0" },
        { "day": "Monday", "18:00-18:20": "90", "step": "5:5" }
      ]
    }
  }
}
```

Sensor:

```json
{
  "event": "set_plug_sensor",
  "timestamp": "2025-01-15T10:30:00Z",
  "device_id": "VA202601001",
  "set_sensordata": {
    "base_A": {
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
    },
    "base_B": {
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

If the update succeeds, the server responds:

```json
{
  "success": true,
  "message": "Plug control configuration updated"
}
```

#### C.6 Request the user's available sensors (REST)

To attach a sensor to a plug, the user must first pick one of their sensor units and one of its sensors. The request and response are the same as for the valve ([A.6](#a6-request-the-users-available-sensors-rest)), with the plug's id in `device_id`:

```json
{
  "event": "get_user_sensors",
  "user_id": "uid002",
  "device_id": "PU202601003"
}
```

---

## Message flow

```mermaid
sequenceDiagram
    participant App as Vortex App
    participant Server as WebServer

    App->>Server: POST login.php
    Server-->>App: access_token (JWT)
    App->>Server: WebSocket connect (Bearer JWT)

    App->>Server: subscribe · device_list
    loop every 2 s
        Server-->>App: devices_data
    end

    App->>Server: subscribe · device_detail (device_id)
    loop every 2 s
        Server-->>App: device_basic_detail
        Server-->>App: device_schedule (valve / plug)
    end

    App->>Server: POST control_device.php / control_plug.php / control_sensor_unit.php
    Server-->>App: { success, message }
```

---

## Open questions

Notes from converting the source document. Nothing below changes how the protocol behaves; these items need a decision or a check against the server code.

**Fixed while converting.** JSON syntax only: trailing commas removed, missing commas added, and arrays that were written inside quotes (for example `"sensor_data": "[ {...} ]"`) shown as real JSON arrays. Field names were kept exactly as in the source, including `set_sheduledata`, `No_sensor_units`, `Sensor` and `unit name`.

1. **Arrays as strings?** Several arrays (`schedule`, `schedule_info`, `sensor_units`, `sensor_data`) were quoted in the source. If the server really sends them as JSON-encoded strings, the app must parse them twice. Confirm which.
2. **Smart Plug id prefix.** `SP` is used in most places, but the `get_user_sensors` example uses `PU202601003`.
3. **`user_id` examples.** The valve and plug `device_basic_detail` examples show a device id as `user_id` (`VA202601001`, `SP202601001`).
4. **`set_plug_sensor` example** uses a valve id (`VA202601001`).
5. **`get_user_sensors` example** lists the same `unit_id` twice with different sensors.
6. **Refresh token.** The server returns `"refresh_token": "no_refresh"`, but the text says it is used to get new access tokens. Is refresh implemented?
7. **Undocumented details:** the base URL; the WebSocket URL; how the JWT is passed in the handshake (header or query parameter); whether `control_*.php` need the Bearer token; the endpoint for `get_user_sensors`; the responses to `set_valve_basic`, `set_plug_basic` and `set_device_basic`; and error responses for every call.
8. **Formats.** `last_seen` is `"2026/05/24/35"` in `devices_data` and `"20:50:12"` (time only) in sensor unit messages. Counts such as `no_sensors` are strings (`"3"`).
9. **Schedule entry format.** The time range is used as the key (`"08:00-08:20": "90"`). The meaning of the value (`"90"`) and of the plug's `step` (`"20:0"`) isn't described.
10. **Sensor rule format.** `sensor_rule` maps value ranges (`"0-30"`) to an output (`"0"`, `"75"`). The text still talks about "upper/lower limit thresholds", which the new format replaced.
11. **Field naming.** The same idea is spelled differently in different messages: `Sensor` vs `sensor`; `usr_state` (REST) vs `state` (device); `"unit name"` (with a space) vs `unit_name`.

## Changelog

| Date | Change |
|------|--------|
| 2026-11-27 | Converted from the Google Doc to Markdown. Added Smart Plug and sensor attachment. |
