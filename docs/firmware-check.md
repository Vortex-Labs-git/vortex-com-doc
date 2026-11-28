# Firmware notes

Docs [2 (direct WebSocket)](02-app-device/README.md) and [3 (MQTT)](03-webserver-device/README.md) are written **from the device firmware**, which is the source of truth:

| Device | Repo | Branch | Commit | Version |
|--------|------|--------|--------|---------|
| WiFi Valve | [vortex_valve_esp](https://github.com/Vortex-Labs-git/vortex_valve_esp/tree/v3.3) | `v3.3` | `e5ae9fb` | 3.3.9 |
| Sensor Unit | [vortex-sensor-unit](https://github.com/Vortex-Labs-git/vortex-sensor-unit/tree/v2.0) | `v2.0` | `361dc9a` | 2.0.8 |
| Smart Plug | [vortex-multi-plug](https://github.com/Vortex-Labs-git/vortex-multi-plug/tree/v1.0) | `v1.0` | `1593506` | 1.0.7 |

When one of these branches changes, re-check docs 2 and 3 against it and update the commit above.

> The `main` branches of all three repos are older than these branches. The valve's `v4.1` branch replaces MQTT with ESP-NOW and a hub, and is not covered by these docs.

---

## `error` topic migration

Doc 3 defines one [standard device log](03-webserver-device/README.md#error-topic-device-log-standard-for-all-devices) for the `error` topic. Firmware status:

| Device | `event` | Current firmware | Still to do |
|--------|---------|------------------|-------------|
| WiFi Valve `v3.3` | `valve_log` | ✅ Format, levels and `info` events. Buffered while offline. | Repeat an active `error` every 5 s, sent directly and not buffered. Let active errors bypass the 1-hour duplicate filter. |
| Sensor Unit `v2.0` | `sensor_unit_log` | ❌ Old `sensor_unit_error` with an `error[]` list, every 5 s while errors exist | Implement the device log. Prefix `msg` with the sensor id (`S04: …`). |
| Smart Plug `v1.0` | `plug_log` | ❌ Old `plug_error` with an `error` string, every 5 s, always | Implement the device log. Prefix `msg` with the outlet (`baseA: …`). |

The topic name stays `…/error`, so the WebServer's subscriptions don't change. The server's handler for that topic must read `level` and `msg` instead of `error`. Until the sensor unit and plug are updated, it must handle both the old and the new format.

---

## Known firmware issues

These were found while reading the code. The docs describe the intended behaviour; these are the places where the code doesn't achieve it.

| # | Repo · location | Problem | Impact |
|---|-----------------|---------|--------|
| 1 | sensor unit · `main/mqtt_fn/mqtt_state_fn.c:234-237` | When the built-in AHT10 reports an error, the **same `err` object is added to the error array twice**. The humidity entry reuses the temperature object instead of calling `cJSON_CreateObject()`. | Breaks cJSON's linked list. It can loop or crash during print, or double-free during delete. **An AHT10 fault can hang or reboot the unit.** |
| 2 | valve · `main/mqtt_fn/mqtt_state_fn.c` `mqtt_handle_cmd_data`; plug · `main/mqtt_fn/mqtt_state_fn.c` `mqtt_handle_cmd_data`, `mqtt_handle_control_data` | `localCopy` is declared but **never initialised**, then copied into the live state. | Any field the server leaves out gets a random value: an angle, a controller flag, or a schedule count of up to 10 entries of garbage. Doc 3 tells the server to always send full messages as a workaround. Fix: start from the current state (`localCopy = serverData…`), as the valve's `control_data` handler already does. |
| 3 | plug · `main/mqtt_fn/mqtt_state_fn.c:361, 389, 455`, `main/websocket_fn/websocket_state_fn.c:33` | `char timestamp[20]` is used with the format `%Y-%m-%dT%H:%M:%S%z`, which needs 25 bytes. | `strftime` fails, so the `timestamp` in plug `status`, `state_data`, `error` and `device_info` is garbage or empty. Fix: use `char timestamp[32]`. |
| 4 | sensor unit · `main/time_fn/time_func.c` | Formats **local** time with a literal `Z` suffix, which claims UTC. The valve and plug use `%z`. | Sensor-unit timestamps are wrong by the time-zone offset. Fix: use `%z`, as the valve and plug do. |
| 5 | sensor unit · `main/mqtt_fn/mqtt_state_fn.c` `mqtt_handle_topic` | Checks for `set_valve_basic`, a copy-paste from the valve code. | Harmless, because `cmd_data` is routed directly, but misleading dead code. |

---

## Impact on doc 1 (App ↔ WebServer) and the server

The server sits between the app's REST/WebSocket messages and the devices' MQTT messages, and must convert between the two. Points to check when doc 1 is reviewed against the server code:

| Topic | App ↔ Server (doc 1) | Server ↔ Device (doc 3) |
|-------|----------------------|-------------------------|
| Plug schedule entry | `{ "day", "08:00-08:20": "90", "step" }` | `{ "day", "<on HH:MM:SS>": "<off HH:MM:SS>", "step" }` |
| Plug sensor rule value | `"0"` / `"75"` (copied from the valve) | `"0"` = OFF, non-zero = ON |
| Plug relay state | `set_data.usr_state` | `set_data.state` |
| Valve sensor attachment | `set_valve_sensor.set_sensordata` | `control_data.sensor` (also needs `sensor_data` resent with **every** new reading, or the valve closes after 30 s) |
| Valve errors | — | `valve_log` entries (`level`, `msg`) on `error` |
| Unit and outlet names | Edited over REST | Sensor unit and valve don't store names. The plug stores outlet names, but only accepts them over the direct WebSocket. |
| Device id prefix | `SP` (plus one `PU` example) | `SP` |
| Device offline | `last_seen` | No Last Will. Infer offline from the 5 s `status` messages stopping. |
