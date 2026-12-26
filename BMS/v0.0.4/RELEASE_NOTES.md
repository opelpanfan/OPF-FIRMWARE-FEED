# BMS v0.0.4 (0.0.4+VC304)

- OPF_WS_DASH display: the active page is now prepared before rendering, avoiding an initial stale render when switching screens. The screen fully redraws when changing screens or waking. Nearby dirty areas are merged. Substantial refreshes (from one eighth of the screen) synchronize once per refresh cycle to a frame boundary. The underlying page is repainted when the OTA overlay closes (VC304).

- Logging: the logs_loop task stack increased from 7168 to 12288 bytes of internal RAM, because it previously had only 380 bytes free at its lowest point (VC304).

- Boot fix: fixed the boot loop caused by loading the deye_hv 1.0.5 inverter profile, where profile parsing overflowed task stacks. Profile validation now allocates the profile engine on the heap, and profile boot and reload run in a dedicated task with a 16 KB stack. The USB profile and profile fetch task stacks increased from 9 KB to 12 KB. The boot failure counter is saved to NVS before the active profile is validated, so automatic rollback works if a profile still crashes at startup (VC303).

- Inverter profiles: signed inverter profiles load over WireGuard only, with a simple profile selector, signature verification and offline installation over USB (PROFILE PUT). Public profile downloads, automatic profile assignment, advanced profile settings and web profile uploads were removed (VC302).

- WireGuard: simplified client setup by uploading or pasting a .conf file (VC301).

- USB serial: added Bridge-compatible signed USB PROFILE commands (VC300).

- Serial logs: added UTF-8 icons to key serial log lines (VC299).

- Communication: MQTT telemetry is CBOR-only. RS485 polling backs off when the inverter is silent, and CAN receive processing is bounded (VC298).

- Stability: RS485 slot data is copied under a single lock, LVGL redraws are reduced, and reset diagnostics were added (VC297).

- Inverter profiles: simple inverter profile selector with an update indicator (VC296).

- OPF_WS_DASH: faster LVGL refresh (16 ms) and touch polling (10 ms), with display metrics in /diag (VC295).

- Inverter: support for profile 1.0.5, editable static inverter limits saved in NVS and restored at boot, simplified profile selection, collapsed telemetry table and preloaded control values (VC294).

- OPF_WS_DASH: faster screen changes and touch, home screen drawn before the backlight turns on, fewer redundant redraws, frame-synchronized large updates and serialized CH422G access. LCD PV Power shows live generation and never the deye_hv Max PV Power limit. Profile confirmation NVS write moved off the rs485_poll PSRAM stack; active-profile HTTP response keeps its buffer until sent (VC293).

- OPF_WS_DASH: home screen shows PV Power when RS485 inverter control is enabled and live PV telemetry is available, and shows the active Wi-Fi STA or AP IP address instead of battery chemistry (VC292).

- OPF_WS_DASH: restored master_dash active-low CH422G contactor polarity (DO_0 precharge and DO_1 positive). Both outputs initialize HIGH (off) at boot. OPF_WS and OPF_T2CAN are unchanged (VC291).

- Inverter control: Deye standby clears TOU (reg 172-177), sets max export power (reg 143) to 0 and arms the MQTT-loss failsafe lease, for MQTT commands, 15-min schedule slots and every inverter in individual parallel mode. idle, stop and failsafe restore the configured baseline max export (VC290).

- BMS MQTT: optional CBOR v1 on rt, cell_data, temp_data, health, cmd/ack and inverter cmd_ack. Setting bms_telemetry_format json (default) | cbor | both via GET/POST /api/settings and the English MQTT Settings section. The default keeps the original JSON and CSV payloads unchanged; both also publishes CBOR to <topic>/cbor. See docs/CBOR-BMS-TELEMETRY-V1.md (VC289).
- Inverter MQTT: optional CBOR v1 telemetry like Bridge VC173 and OPF X300RS. Setting telemetry_format json (default) | cbor | both via GET/POST /api/inv/parallel and the English Inverter MQTT client section. json keeps the unchanged JSON on <inv_mqtt_base>/<id>/telemetry, cbor sends raw CBOR v1 there, both sends JSON there and CBOR v1 on <inv_mqtt_base>/<id>/telemetry/cbor. BMS pack MQTT topics and payloads are unchanged (VC288).
- Inverter control: X300RS parallel inverters like Bridge VC172/VC174/VC175. Settings inverter_count (1..16, default 1) and parallel_control_mode (master default | individual) via GET/POST /api/inv/parallel and the English Inverter MQTT client section. Consecutive Modbus slave IDs are polled and inverter telemetry always carries inverters[] sorted by slave_id. Individual mode splits import/export by SoC with water-filling and an equal-split fallback, and applies self-use and failsafe to every inverter. Persistent 15-min future slots on <base>/<id>/cmd/schedule (and key schedule on cmd) with dispatcher-agent cmd_ack (cmd_id, slot_count, valid_until), stored in NVS across reboots; 15-min import recalc re-dispatches the last import (VC287).
- Web UI: Inverter limits fields are grouped by meaning like Bridge VC177, with English labels: Max grid import | Max grid export, Max PV power | Max inverter power, Max battery charge | Max battery discharge, Battery capacity | Grid charging allowed (two per row), then Shutdown SoC | Low SoC | Recovery SoC on one row. Field IDs and the limits API are unchanged (VC286).
- LCD dash: the Settings CONSOLE tab is renamed DETAILS and lists chip and firmware details (board, chip, CPU, firmware, ID, MAC, uptime, reset reason, heap and PSRAM), network and comms (Wi-Fi, IP, RSSI, MQTT, broker, role, link, slaves, inverter) and pack and contactor state; RESET now needs a second tap within 5 s, and OPEN CONTACTORS / CLOSE CONTACTORS (also two-tap) and AUTO control the contactors through the same logic as BLE (VC285).
- USB serial: new read-only CFG TELEM command returns one CFG telem <json> line with the same live data as GET /slave-data (pack, cells, temperatures, S-Box, contactors, slaves, PSA DTCs), sent with the paced USB writer, for the OPF USB Lite Live Telemetry page; CFG CAPS advertises telem=1 (VC284).
- LCD dash: full-screen LVGL draw buffer with the LVGL heap in PSRAM (VC265). Tapping the gauge opens the inverter TOU control page (reserve, Import, Export) (VC266), and the combined inverter control page shows telemetry and controls together (VC268). The Settings BATTERY tab keeps only the Type selector (VC270).
- Web UI: the Settings tab is renamed BMS, with new tab icons (VC272). The Inverter page is in English (VC271) and uses single-page collapsible sections laid out like the BMS tab (VC273, VC274). Inverter Control and Inverter limits are separate sections (VC278). Expanded sections have a content background and card border (VC276), input fields are white like the Bridge (VC277), every file input uses the same Select button (VC279), and the gap below an expanded section matches the collapsed headers (VC280).
- Module cards show the per-module temperature sensors; PSA V1 75 kWh keeps 27 module cards with 2 temperatures each (VC267, VC269).
- USB serial configuration: all 88 BMS Web UI settings can be read and written over USB serial (CFG CAPS, CFG KEYS, CFG GET, CFG SET, CFG CLEAR, CFG BEGIN/APPLY), with CFG APPEND for multi-line mqtt_ca certificates, for the OPF USB Lite tablet/phone app (VC238, VC281).
- USB serial configuration: Ctrl+C (0x03) sent without a newline no longer prefixes the next CFG command, and USB CFG replies are written in 64-byte chunks with bounded pacing and a 4096-byte USB TX buffer, so the long CFG CAPS line and CFG KEYS / CFG GET lists arrive complete on Android USB-OTG hosts (VC283).
- Feed metadata: BMS/<version>/index.json and BMS/latest/index.json record source.version_code (integer) and source.fw_version (the VERSION string, for example 0.0.4+VC282), so OPF USB Lite shows the VC number (VC282).
- Build: the opf-dash environment is removed; the catalog boards are OPF_WS, OPF_T2CAN, OPF_ATOM_S3R and OPF_WS_DASH (VC275).
