# BMS v0.0.4 (0.0.4+VC193)

- One firmware for every board: all envs build the same features and differ only in board hardware. PSRAM stacks and memory management are unified across the PSRAM envs.
- Web UI: Dashboard / Settings / Status, a Network page (WiFi, MQTT, SoftAP, Advanced), On/Off selects for boolean settings, English only.
- Dashboard: live battery panels (MEB / BMW / PSA Stock) and CAN protocol / DID panels below the cell breakdown.
- Batteries: Battery family + Pack capacity selector. PSA V1 75 kWh readiness. PSA V1 modules shown as 18 x 6S (50 kWh) or 27 x 4S (75 kWh), and the LCD dash module max/min temperature reads each module's probes. BMW SE16 (iX3) 94S preset, Gen5 detects 88S. PSA3: 0x334 14-bit cells, 0x583 80..108S, 0x373 CAN current.
- SoC and limits: the cell voltage/SoC map is removed (SoC source 1 is linear from cell min/max). Data source selectors for SoC, current and pack V. Soft-start, taper, low-SoC protection and soft-stop settings are removed (fixed 2 A / 5 s / 15 s soft-stop).
- Settings: stored only in NVS. The device reboots only after every value is written to NVS and read back, and the Auto-restart checkbox defaults to off. Boot prunes legacy NVS namespaces and old BLE PIN/auth keys.
- Network: low-heap MQTTS (built-in root CA, bounded TLS timeouts), opt-in low-heap WireGuard tunnel, Hide SSID option, USB serial setup wizard (type `setup` or `wizard`).
- RS485: master-slave bus at 115200, starts on boards without CAN2, relays slave settings, reads Modbus exception replies. The whole bank goes to 0 A when any external slave is lost.
- Stability: fixes two internal heap leaks when the secondary SPI CAN restarts on a silent bus (the ISR handler task, ~1.5 KB/min, and the ACAN2517 callback array, ~22 B/min). The stack monitor covers more tasks. /diag shows NVS stats and import diagnostics. Restores the LittleFS reboot log. Larger OTA app partitions on 16 MB boards (NVS kept). Pack min/max temperature counts sub-zero probes.
- Catalog: adds the OPF_T2CANFD image (LilyGO T-2CAN FD) next to OPF_WS, OPF_T2CAN, OPF_ATOM_S3R and OPF_WS_DASH. Same features as every other board; only the board hardware differs.
