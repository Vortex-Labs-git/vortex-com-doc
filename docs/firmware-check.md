# Firmware check: docs vs device code

Checked on 2026-11-27. Compares [doc 2 (direct WebSocket)](02-app-device/README.md) and [doc 3 (MQTT)](03-webserver-device/README.md) against the device firmware. Doc 1 (App ↔ WebServer) isn't covered here, because it lives in the server and app repos.

## Branches checked

The `main` branches are behind. The sensor unit's `main` has no MQTT or WebSocket code at all. The newest MQTT-based branch of each repo was checked:

| Device | Repo | Branch checked | Commit | Notes |
|--------|------|----------------|--------|-------|
| WiFi Valve | `vortex_valve_esp` | `v3.3` | `e5ae9fb` (2026-11-25) | `main` is from 2026-03. `v4.1` replaces MQTT with ESP-NOW and a hub client, so it isn't covered by doc 3. |
| Sensor Unit | `vortex-sensor-unit` | `v2.0` | `361dc9a` (2026-11-18) | `main` is from 2026-06, with no MQTT or WebSocket code. |
| Smart Plug | `vortex-multi-plug` | `v1.0` | `1593506` (2026-11-04) | `main` (2026-09) is older. |

Legend: ✅ matches · ⚠️ works, but the doc and code differ in detail · ❌ mismatch: doc and code disagree · 🐞 firmware bug

---

## Facts confirmed from the code

These answer several of the docs' open questions:

| Item | Value in firmware (all three devices) |
|------|---------------------------------------|
| WebSocket path | `/ws` on the device's HTTP server (default port) |
| WebSocket auth | `request_device_info.passkey` must equal `CONFIG_WS_PASSKEY_VALUE` (default `"12345"`). `user_id` isn't checked. Unauthorized requests are silently ignored, with no error reply. |
| Arrays | Always sent and parsed as **real JSON arrays**, never as strings. The quoted arrays in the Google Doc are a doc typo. |
| JSON key matching | `cJSON_GetObjectItem` is **case-insensitive**, so `Sensor` and `sensor`, or `Close_limit` and `close_limit`, both work. |
| MQTT client ID | the device id |
| MQTT QoS / retain | QoS 0, not retained, for every publish and subscribe |
| MQTT Last Will | **none.** Nothing ever publishes `offline`, so the server must infer offline from missing messages. |
| MQTT keep-alive | 60 s |
| MQTT publish rate | `status`, `state_data` and `error` every **5 s** (the doc says "for example every second") |
| Broker URI | `CONFIG_MQTT_BROKER_URI`. The valve default is `mqtt://10.217.90.172`, which is plain MQTT even though a CA cert is bundled. |
| Device ID defaults | Valve `VA202601001`, Plug `SP202601001`. The plug uses **`SP`**, so the `PU…` ids in doc 3 are wrong. |

---

## Doc 2: direct WebSocket

### WiFi Valve (`v3.3`)

| Message | Status | Notes |
|---------|:------:|-------|
| `request_device_info` → `device_info` | ✅ | |
| `device_basic_info` → `valve_data` | ✅ | All fields match, including `Error`. |
| `set_valve_basic` | ⚠️ | Only `valve_data.set_angle` and `angle` are used. `name`, `set_controller` and `ota_update` are **ignored**, and any WebSocket `set_valve_basic` forces schedule and sensor control **off**. |
| `set_valve_wifi` | ✅ | The device saves the credentials and restarts. |
| `get_motor_calibration` (request and reply) | ✅ | |
| `set_motor_rotation` | ✅ | Replies with `get_motor_calibration` after each step. |
| `set_motor_calibration` | ⚠️ | The code reads `close_limit` / `open_limit` in lowercase, while the doc shows `Close_limit` / `Open_limit`. It works because matching is case-insensitive, but the doc should use lowercase. The values are rejected unless `0 < close < open`. |

### Sensor Unit (`v2.0`)

| Message | Status | Notes |
|---------|:------:|-------|
| `request_device_info` → `device_info` | ✅ | |
| `device_basic_info` → `sensor_unit_info` | ❌ | `device_name` is hard-coded to `"device name"`. `no_sensors` and `sensor_value` are **numbers**, while the doc shows strings. |
| `set_device_wifi` | ✅ | |
| `get_sensor_config` (request and reply) | ⚠️ | Built-in sensors are always `S00` "In-build Temparature" (misspelled) and `S01` "In-build Humidity". External sensor ids default to `S02`–`S07`. `no_sensors` is a number. |
| `set_sensor_config` | ✅ | |
| LED table | ⚠️ | The firmware has the same OTA pattern as the valve and plug (red blinks 1000/1000 ms), but the doc's Sensor Unit LED table is the older layout with no OTA row. Update the doc. |

### Smart Plug (`v1.0`)

| Message | Status | Notes |
|---------|:------:|-------|
| `request_device_info` → `device_info` | ✅ | |
| `device_basic_info` → `plug_basic_data` | ✅ | All fields match, including `get_current` and `Error`. |
| `set_plug_basic` | ⚠️ | Only `set_data.name` and `state` are used. `set_controller` is ignored, and schedule control is forced off. |
| `set_plug_wifi` | ✅ | |
| LEDs | ✅ | Green blinks 500 ms (Discover), 500/2000 ms (AP client connected), 500/5000 ms (online). Red blinks 1000/1000 ms during OTA. |

---

## Doc 3: MQTT

### WiFi Valve (`v3.3`)

| Topic / message | Status | Notes |
|-----------------|:------:|-------|
| Topic layout `vortex_device/wifi_valve/{id}/…` | ✅ | Subscribes to `cmd_data` and `control_data`. |
| `status` · `valve_status` | ⚠️ | Has an extra field, `"bin_version"` (the running firmware version). Add it to the doc. |
| `state_data` · `valve_basic_data` | ❌ | The firmware **does not send `Error`**. Remove it from the doc, or add it to the firmware. |
| `error` · `valve_error` | ❌ | The firmware publishes **`valve_log`** with `level` and `msg` instead: `{"event":"valve_log","timestamp","device_id","level","msg"}`. |
| `cmd_data` · `set_valve_basic` | ✅ | `set_controller`, `valve_data` and the `ota_update` `{version, url}` object are all handled. `valve_data.name` is read but not used. |
| `control_data` · `set_valve_control` | ✅ | `schedule.schedule_info[]` with `{ "day", "HH:MM-HH:MM": "<angle>" }`, at most 10 entries. The `sensor.sensor_rule` value is the angle. `sensor_value` is parsed as a string. The firmware key is `sensor` in lowercase. |

### Sensor Unit (`v2.0`)

| Topic / message | Status | Notes |
|-----------------|:------:|-------|
| Topic layout `vortex_device/sensor_unit/{id}/…` | ✅ | |
| `status` · `sensor_unit_status` | ✅ | |
| `state_data` · `sensor_unit_info` | ❌ | `sensor_id` is plain `S00`, not `SU202601003_S00` as in the doc. `device_name` is hard-coded `"device name"`. `no_sensors` and `sensor_value` are numbers. |
| `error` · `sensor_unit_error` | ⚠️ | No `no_sensors` field. Only sensors that currently have an error are listed, and the message is published only when at least one error exists. |
| `cmd_data` · `set_sensor_unit_basic` | ❌ | Only `ota_update` is handled. **`sensor_data.name` is ignored**, so the unit name can't be set over MQTT. |

### Smart Plug (`v1.0`)

| Topic / message | Status | Notes |
|-----------------|:------:|-------|
| Topic layout `vortex_device/smart_plug/{id}/…` | ✅ | |
| `status` · `plug_status` | ✅ | (`bin_version` is commented out in the code.) |
| `state_data` · `plug_basic_data` | ✅ | |
| `error` · `plug_error` | ✅ | |
| `cmd_data` · `set_plug_basic` | ✅ | Per-base `set_controller` and `set_data`, plus the `ota_update` object. |
| `control_data` · `set_plug_control` | ✅ | `schedule_info[]` with `{ "day", "<on time>": "<off time>", "step" }`. The key is the ON time and the value is the OFF time. `sensor` is lowercase. |
| Device id | ❌ (doc) | The firmware uses `SP…`, while doc 3 shows `PU…`. |

---

## Firmware bugs found

| # | Repo · file | Problem | Impact |
|---|-------------|---------|--------|
| 1 | `vortex-sensor-unit` `v2.0` · `main/mqtt_fn/mqtt_state_fn.c:234-237` | When the built-in AHT10 reports an error, the **same `err` object is added to `error_array` twice**: the humidity entry reuses the temperature object instead of calling `cJSON_CreateObject()`. | Breaks cJSON's linked list. This can loop forever or crash during `cJSON_Print`, or double-free during `cJSON_Delete`, so an AHT10 fault may **reboot or hang the device**. |
| 2 | `vortex-multi-plug` `v1.0` · `main/mqtt_fn/mqtt_state_fn.c:361, 389, 455` and `main/websocket_fn/websocket_state_fn.c:33` | `char timestamp[20]` is used with format `%Y-%m-%dT%H:%M:%S%z`, which needs 25 bytes. `strftime` fails and leaves the buffer undefined. | The `timestamp` in plug `status`, `state_data`, `error` and `device_info` is garbage or empty. |
| 3 | `vortex-sensor-unit` `v2.0` · `main/time_fn/time_func.c` | Formats **local** time with a literal `Z` suffix, which claims UTC. The valve and plug use `%z` (for example `+0530`). | Sensor timestamps are off by the time-zone offset when read as UTC. |
| 4 | `vortex-sensor-unit` `v2.0` · `main/mqtt_fn/mqtt_state_fn.c` `mqtt_handle_topic` | Checks for `set_valve_basic`, a copy-paste from the valve code. It's harmless today, because `cmd_data` is routed directly. | Dead code that would mislead anyone reading it. |

---

## Decisions needed

For each ❌, decide whether **the doc or the firmware** is the source of truth:

1. Valve `error` topic: `valve_error {error}` (doc) or `valve_log {level, msg}` (firmware)?
2. Valve `state_data`: keep `Error` (doc) or drop it (firmware)?
3. Sensor `state_data` `sensor_id`: `SU…_S00` (doc) or `S00` (firmware)?
4. Numbers vs strings for `no_sensors` and `sensor_value` (the firmware sends numbers).
5. Sensor unit name: implement `sensor_data.name` in `cmd_data` and send the real `device_name`.
6. WebSocket `set_valve_basic` / `set_plug_basic`: should they honour `set_controller` and `name`, as the doc implies?
7. Add a Last Will (`status: "offline"`) so the server can detect devices dropping off.
8. Smart Plug id prefix: confirm `SP` everywhere.
9. Merge the release branches (`v3.3`, `v2.0`, `v1.0`) back to `main`, so `main` reflects what's shipped.
