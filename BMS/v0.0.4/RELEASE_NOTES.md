# BMS v0.0.4 (0.0.4+VC226)

Firmware **0.0.4+VC226** (`54f50ec`, `version_code` 226). Tag `v0.0.4` on `master-grok`, published 18 Dec 2026 (Europe/Vilnius); the earlier v0.0.4 was 0.0.4+VC200 (`e7a87b6`). VC226 verified on the live .158 pack.

Catalog: OPF_T2CAN is the unified LilyGO T-2CAN / T-2CANFD image (boot-time SPI probe, VC209); the separate OPF_T2CANFD image is no longer built.

## VC226

- OTA: writes paced 10 ms per 32 KB (Web UI and HTTP OTA); only the Core 1 IDLE1 task watchdog is paused while an OTA session is active, and resumed at session end, on an ElegantOTA stall, or after a 180 s guard timeout. Fixes the Core 1 task watchdog crash seen on .158 during OTA.
- Web UI OTA: the MD5 check is applied after Update.begin (previously wiped, so never checked); /ota/start no longer answers OK on a stale Update; HTTP 200 only after Update.end and the boot slot switch; merged 0x0 images are rejected; /diag records ota_last_error; hard reboot fallback.

## VC210-VC225

- VC210: remaining BLE support removed
- VC211: dead CAN-allowance current-limit helpers trimmed
- VC212: force-open on BMW pyro; voltage auto-reclose removed
- VC213: SoftAP and heap stability hardened
- VC214: BMW and PSA PID info table on Dashboard
- VC215: IVT and CAN addresses shown in 0x hex in Web UI
- VC216: Setup Wizard field persistence audited; settings saved during PENDING_VERIFY now write the migrated keys
- VC217: probed T-2CANFD profile kept through enum nz migration
- VC218: classic frames on the T-2CANFD FD bus routed to CAN slave
- VC219: RS485 slave COM rejected on boards without RS485 hardware
- VC220: CAN slave count capped at 1 external slave
- VC221: valid active slave temperatures merged into Master pack summary and temp derating
- VC222: Setup Wizard Restart board saves all values first, then restarts
- VC223: TEMP FAILSAFE and STATUS tiles removed; active reason shown in Why this decision
- VC224: Master/Slave cleanup
- VC225: Status tab grouped like the Bridge

## VC201-VC209

- VC201: Status Why-this-decision buttons for DTC read / clean and isolation / crash / contactor-error clears
- VC202: BMW SME DTC read/clear over UDS
- VC203: PSA V1/Custom GPIO/I2C contactors get DTC read/clean and resets; coils-off gate when no IVT
- VC204: web partial save keeps stored shunt, Contactor control and wake
- VC205: Charge/Discharge Base editable with current source BMS CAN
- VC206: always use entered charge/discharge base, drop BMS CAN current request
- VC207: wizard no longer reverts contactor control to CAN
- VC208: cell-voltage contactor lockout latch (manual close only)
- VC209: unify T-2CAN/T-2CANFD with SPI auto-detect and CAN1/CAN2/CAN2-FD selector
