# BMS v0.0.4 (0.0.4+VC232)

Firmware **0.0.4+VC232** (`f6ae8b1d`, `version_code` 232). Tag `v0.0.4` on `master-grok`, moved to VC232 on 18 Dec 2026 (Europe/Vilnius); the previous tag was 0.0.4+VC229 (`1cffeea7`). VC230-VC232 are built and host-tested, not yet flashed to any board.

Assets are the GitHub Actions builds from run 50372858335 for `OPF_T2CAN`, `OPF_WS`, `OPF_ATOM_S3R` and `OPF_WS_DASH`. `OPF_T2CAN` is the unified T-2CAN / T-2CANFD image (separate `OPF_T2CANFD` assets are no longer built). App image flash offset 0x10000; full install: `.bootloader.bin` 0x0, `.partitions.bin` 0x8000, `.boot_app0.bin` 0xe000, app 0x10000.

## VC232
- MQTT health pulse no longer carries the `mdns_host` key (kept as an empty string since VC229). Consumers of the MQTT health JSON should not expect it.

## VC231
- Bridge-style API-token auth for HTTP OTA. While no token is stored, `/ota/start`, `/ota/upload`, `POST /api/ota-url`, `/ota-http` and `/firmware/update` stay open, so existing boards are not locked out after upgrade. Once a token is stored, those endpoints need `Authorization: Bearer <token>`; a missing token gets 401 `auth_required`, a wrong one 401 `auth_failed`. The upload is refused before any flash write.
- Token: 16 to 128 printable characters, stored in NVS `rtcfg` key `api_token`. `GET /api/api-token` returns only `set` / `not set`; `POST /api/api-token` `{"api_token":"..."}` sets it and `{"api_token":"clear"}` clears it. Changing or clearing a stored token needs the current token.
- Update tab: **API token** field (sent with the upload and Fetch URL, not saved in the page), stored-token state, Save API token and Clear API token.
- MQTT URL OTA is not gated (same as Bridge).

## VC230
- Fix `get_temperature_factor()` derating: temperatures at or below min-5 C and at or above max+5 C now return 0.0 (they returned 1.0), the hot side ramps from 1.0 at max to 0.0 at max+5 C, and a degenerate max < min returns 0.0. Charge and discharge requests are now actually reduced near the temperature limits.

## VC229 docs
- README and docs updated for the VC229 mDNS removal (`956b956c`).

## VC229
- mDNS removed entirely: ESPmDNS responder, mdns state/tick, `mdns_host` in `/diag`, slim `/health` and BLE `telem_get`, Status tab mDNS Name row, `opf_hostname` helper. `<name>.local` no longer resolves; use the STA IP or the SoftAP. DHCP hostname and SoftAP unchanged.

## VC228
- Bridge-style **Update** tab after Status: RUNNING version, firmware file (.bin) + Update, Firmware URL + SHA-256 + Fetch URL, progress bar, status/error line, reboot/reconnect watcher.
- New `POST /api/ota-url` {url, sha256}: 64-hex SHA-256 required for http://, optional for https://; uses the existing HTTP OTA path (TWDT pacing, app-header check, SHA-256 check before slot switch). Merged 0x0 images are rejected for upload.

## VC227
- Chemistry latch clear (web `POST /latches/clear` and `opf_clear_latches`) no longer requests contactor close; it keeps the manual-open hold so the contactors stay open until a manual Close.

## VC226
- OTA: writes paced 10 ms per 32 KB; Core 1 IDLE1 task watchdog paused only during an OTA session; Web UI OTA MD5 applied after Update.begin; HTTP 200 only after Update.end and boot slot switch; merged 0x0 images rejected; `ota_last_error` in `/diag`; hard reboot fallback.

## VC210-VC225
- VC210: remaining BLE support removed
- VC211: dead CAN-allowance current-limit helpers trimmed
- VC212: force-open on BMW pyro; voltage auto-reclose removed
- VC213: SoftAP and heap stability hardening
- VC214: BMW and PSA PID info table on Dashboard
- VC215: IVT and CAN addresses shown in 0x hex in Web UI
- VC216: Setup Wizard field persistence audited and hardened
- VC217: probed T-2CANFD profile kept through enum nz migration
- VC218: classic frames on T-2CANFD FD bus routed to CAN slave
- VC219: RS485 slave COM rejected on boards without RS485 hardware
- VC220: CAN slave count capped at 1 external slave
- VC221: valid active slave temperatures merged into Master pack summary and temp derating
- VC222: Setup Wizard Restart board saves all values first, then restarts
- VC223: TEMP FAILSAFE and STATUS tiles removed; active reason shown in Why this decision
- VC224: Master/Slave cleanup (RS485 cell-cache stamp, signed fallback summary, reject Slave id 0, /slave-data JSON guard)
- VC225: Status tab grouped like the Bridge (health banner, Device / Wi-Fi / MQTT broker / Battery & BMS / Stability cards)

## VC201-VC209
- VC201: Status Why-this-decision buttons for DTC read / clean and isolation / crash / contactor-error clears
- VC202: BMW SME DTC read/clear over UDS on 0x6F4/0x607
- VC203: PSA V1/Custom GPIO/I2C contactors get DTC read/clean and resets; coils-off gate when no IVT
- VC204: web partial save keeps stored shunt, Contactor control and wake
- VC205/VC206: Charge/Discharge Base editable; entered base always used, BMS CAN current request dropped
- VC207: wizard contactor control revert and second-save revert fixed
- VC208: cell-voltage contactor lockout latch (manual close only)
- VC209: T-2CAN/T-2CANFD unified with SPI auto-detect and CAN1/CAN2/CAN2-FD selector

## VC194-VC200
- VC194: PSA V1 0x125 invalid-sentinel guards; VC195: PSA CMP 0x205/0x5B5 bit shifts; VC196: MEB 104S pack detection
- VC197: web Setup Wizard; VC198: Dashboard message bar removed, PSA V2 cells >= 4096 mV
- VC199: `/diag` decision block and Why this decision panel; VC200: manual contactor Close / Open / Release buttons

