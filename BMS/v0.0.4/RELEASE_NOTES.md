# BMS v0.0.4 (0.0.4+VC200)

Firmware **0.0.4+VC200** (`e7a87b6`, `version_code` 200). Tag `v0.0.4` on `master-grok`, published 17 Dec 2026 (Europe/Vilnius); the earlier v0.0.4 was 0.0.4+VC193 (`822ce51`). VC200 verified on the live .158 pack.

## VC200

- Status page "Why this decision" graph: manual **Close contactors**, **Open contactors** and **Release / Auto** buttons. They use the existing manual contactor open/close path (same as the web `/contactors/open|close` routes, MQTT `cmd/contactor`, dash CAN and BLE) for GPIO, I2C and CAN contactor control. Every action asks for confirmation. Release / Auto appears while a manual hold is active and returns to automatic control.
- New `POST /contactors/release?confirm=1`. `/diag` `decision.contactor` adds `ctc_type`, `manual_ok`, `manual_override` and `delayed_open`.
- Safety unchanged: a web close is refused while a chemistry, temperature, comms-loss or min-cell failsafe is active; open/close are refused during OTA. No MQTT, BLE, settings or enum changes.

## VC194-VC199

- VC194: PSA V1 0x125 invalid-sentinel guards (SoC 0x3FE, voltage 0x1FE)
- VC195: PSA CMP 0x205 state/fault/charging-status and 0x5B5 preheating bit shifts
- VC196: MEB 104S pack detection, 312 V floor instead of the 108S 324 V fallback
- VC197: web Setup Wizard for virgin devices and WebUI usability polish
- VC198: Dashboard message bar (health strip) removed; PSA V2 cells >= 4096 mV (14-bit 0x334 overlay beside the frozen 12-bit decode)
- VC199: `/diag` decision block and WebUI "Why this decision" panel
