# Roadmap

Where the project stands, what comes next, and ideas for later.

## Current status

- **The board has not arrived yet. Nothing has run on real hardware.**
- The firmware (version 0.1.0) is written, builds locally and passes its host tests (13 suites, 308 cases).
- The Android app (version 0.1.0) is written and passes its JVM tests (314 in the last local run, including 56 screenshot tests).
- The PC [simulator](Simulator) runs the firmware's own logic and passes its 106 tests. The app has been tested end to end on a real phone against the simulator: scan, pairing, live values, settings and their conflicts, both calibrations, OTA (about 100 KiB/s at MTU 517; the board will use 247) and the fault cases. The bugs it found are fixed.
- There is no CI, no release APK and no published firmware binary yet.

<p>
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-overview.png" width="720" alt="Device UI preview renders">
</p>

*Renders of the real UI code from the host preview, not photos of the device.*

## Milestones

"Written" means the code exists. "Tested off-hardware" lists what has run without the board. "Still needs the board" lists the open [bring-up](Hardware-Bring-Up) steps.

| Milestone | Written | Tested off-hardware | Still needs the board |
|---|---|---|---|
| **M0 Skeleton**: BSP, LVGL, OTA partitions, flashing over USB-C | yes | `idf.py build` produces `drillbalancer.bin` | flash and boot log (step 2) |
| **M1 Power**: PMU init, battery %, voltage, charging, PWR key | yes | `test_pmu_events` (12), `test_power_fsm` (56), simulator | rails, charging at 400 mA / 25 mA / 4.2 V, gauge at boot, power-off, PWR key (steps 3-7) |
| **M2 IMU and fusion** | yes | `test_imu_frame` (20), `test_fusion` (9), `test_level_math` (7) | byte order, FIFO, axis map, gap filling, LPF tuning, noise on the bench and with the drill running (steps 8-15) |
| **M3 Level UI, settings, NVS, calibrations** | yes | `test_level` (36), `test_accel_cal` (24), `test_settings` (20), `test_ui_logic` (31), UI preview (31 screens, 49 checks), simulator panel | visible area and touch alignment (step 22), NVS persistence on the device |
| **M4 Auto-off**: dim, deep sleep, wake-on-motion, AXP2101 off, a running drill keeps the screen on | yes | `test_power_fsm`, `test_vibration` (15), `test_turn` (11), simulator | vibration detector threshold (step 14), WoM polarity and threshold (150 mg now), ALDO1, display and touch sleep, IRQ lines, current per state (steps 16-21) |
| **M5 BLE GATT** | yes | `test_ble_codec` (29), `db_client.py` tests, simulator over BlueZ | pairing on the board, 60 s idle drop, repeated pairing (step 23) |
| **M6 BLE OTA** | yes | `test_ota_proto` (38), `test_db_client` (17), simulator OTA with a real image, app `OtaClientTest` and `FakeOtaDeviceTest` | throughput and NACKs (step 24), rollback (step 25), stack high-water marks (step 26) |
| **M7 Android app** | yes | 314 JVM tests incl. 56 screenshot tests; phone against the simulator done | the app's 14-item first-run checklist |

```mermaid
flowchart LR
  W[Written<br/>M0-M7] --> H[Host-tested<br/>and simulated]
  H --> P[Phone against<br/>simulator<br/>done]
  P --> B[Board bring-up<br/>26 steps]
  B --> M[Measurements<br/>written down]
  M --> R[First release]
```

## Next: hardware bring-up

When the board arrives, work through [Hardware bring-up](Hardware-Bring-Up) in order. The first step is the battery polarity check, before the cell is plugged in.

Then measure and write down (see the [record table](Hardware-Bring-Up#measurements-to-record)):

- current per state (ACTIVE at 100 % with and without BLE, DIM at 20 %, deep sleep, power-off) and from that the battery runtime;
- the wake-on-motion threshold (tune it: a tap or pick-up wakes, a bench bump does not);
- accuracy against a spirit level at 0° and 90° after a mount calibration (target: error at most 0.2°);
- steadiness with the drill held still and the motor at full speed (target: the reading stays within ±0.3°);
- the vibration detector's duty (the drill held still at least 0.8, handling and the bench at most 0.2), the turn detector (the drill held still while it runs stays below 0.3 rad/s, carrying and repositioning it passes), that a move straight after the motor stops counts, and that a device put away in a running vehicle sleeps within 3 min + `sleep_s` (and how it behaves on a drive with turns);
- OTA throughput over the real radio;
- stack high-water marks of the sensor, control and NimBLE tasks.

Every `TODO(hw)` constant gets confirmed or changed from these results.

Also on the list:

- Confirm that the post-OTA rollback works on the board (the simulator does not cover it).

## Later

**Planned**

- A release APK. `./gradlew assembleRelease` builds an unsigned APK today; there is no signing config and no release channel yet.

**Ideas (not decided)**

- Detect the drilling state from logged sensor data.
- CI. Candidates are the suites that already run without hardware: the firmware host tests, the simulator tests, the `db_client.py` tests, and the app's `testDebugUnitTest` and `verifyRoborazziDebug` (the screenshots are rendered on Linux, so a Linux runner). The host tests and the simulator need an ESP-IDF tree (Unity, cJSON, mbedtls), and the UI preview needs the managed components.

**Out of scope for version 1**

- Audio and voice commands. The board has audio parts (for example the ES7210 microphone ADC), but the firmware does not use them.

There is no iOS client. The [BLE protocol](BLE-Protocol) is documented, and `db_client.py` shows a complete client in Python.

## History

| Date | Change |
|---|---|
| 2026-10-24 | Firmware for the Waveshare AMOLED 1.75 board |
| 2026-10-25 | OTA: resend a lost ACK when the client retransmits |
| 2026-10-25 | Android companion app |
| 2026-10-25 | A running drill counts as activity for up to 3 min after the last touch or movement ([Power and sleep](Power-and-Sleep#vibration-while-drilling)) |

## Related pages

- [Hardware bring-up](Hardware-Bring-Up): the detailed checklist
- [Development and testing](Development-and-Testing): the test suites listed above
- [Simulator](Simulator)
- [FAQ](FAQ)
