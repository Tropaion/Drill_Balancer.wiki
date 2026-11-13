# Roadmap

Where the project stands, what comes next, and ideas for later.

## Current status

- **The firmware runs on the board** (since 2026-10-29) together with the app on a real phone: display and touch, the level screens, the BOOT key, pairing, live values, settings and the battery readout. Hardware bring-up is in progress.
- The firmware (version 0.2.1) builds and passes its host tests (20 suites, 444 cases); the UI preview renders 34 screens with 88 checks.
- The Android app (version 0.2.1) passes its JVM tests (819 in the last local run, including 108 screenshot tests; 6 opt-in tests skipped).
- The PC [simulator](Simulator) runs the firmware's own logic and passes its 172 tests; the Python BLE client passes 20, the dataset tools (`dbdata`) 207.
- The app's level part has been tested end to end on a real phone against the simulator: scan, pairing, live values, settings and their conflicts, both calibrations, OTA (about 100 KiB/s at MTU 517; the board uses 247) and the fault cases. The bugs it found are fixed.
- The [training-data recorder](Training-Data) is written in the firmware, the simulator, the app and the dataset tools. It ran end to end against the simulator: record (the app's engine in a JVM test), then auto-label, review and upload to a private data repo in the Android emulator. It also ran on the real board with a real phone (2026-11-09): BLE control, the soft-AP join, takes streamed at about 72 kB/s with no lost records. The review and upload of board takes are next.
- CI on GitHub Actions runs on every push: firmware host tests and UI preview, the firmware build, the simulator tests, the simulator's OTA of the built image, the dataset tools, the BLE client, the CI scripts' own tests and the app (tests, lint, screenshots).
- A version tag publishes the firmware image and a signed APK as a GitHub release, with hand-written notes, and the app offers both updates and shows the notes. The current release is 0.2.1, the first whose firmware takes updates over BLE on the board (1.6 MB in 18 s).

<p>
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-overview.png" width="720" alt="Device UI preview renders">
</p>

*Renders of the real UI code from the host preview, not photos of the device.*

## Milestones

"Written" means the code exists. "Tested off-hardware" lists what has run without the board. "Still needs the board" lists the open [bring-up](Hardware-Bring-Up) steps.

| Milestone | Written | Tested off-hardware | Still needs the board |
|---|---|---|---|
| **M0 Skeleton**: BSP, LVGL, OTA partitions, flashing over USB-C | yes | `idf.py build` produces `drillbalancer.bin` | flash and boot log (step 2) |
| **M1 Power**: PMU init, battery %, voltage, charging, PWR key | yes | `test_pmu_events` (12), `test_power_fsm` (58), simulator | rails, charging at 400 mA / 25 mA / 4.2 V, gauge at boot, power-off, PWR key (steps 3-7) |
| **M2 IMU and fusion** | yes | `test_imu_frame` (42), `test_fusion` (14), `test_level_math` (7) | byte order, FIFO, axis map, gap filling, LPF tuning, noise on the bench and with the drill running (steps 8-15) |
| **M3 Level UI, settings, NVS, calibrations** | yes | `test_level` (38), `test_accel_cal` (24), `test_settings` (22), `test_ui_logic` (39), UI preview (34 screens, 88 checks), simulator panel | visible area and touch alignment (step 22), NVS persistence on the device |
| **M4 Auto-off**: dim, deep sleep, wake-on-motion, AXP2101 off, a running drill keeps the screen on | yes | `test_power_fsm`, `test_vibration` (15), `test_turn` (11), simulator | vibration detector threshold (step 14), WoM polarity and threshold (150 mg now), ALDO1, display and touch sleep, IRQ lines, current per state (steps 16-21) |
| **M5 BLE GATT** | yes | `test_ble_codec` (45), `db_client.py` tests, simulator over BlueZ | pairing on the board, 60 s idle drop, repeated pairing (step 23) |
| **M6 BLE OTA** | yes | `test_ota_proto` (38), `test_db_client` (20), simulator OTA with a real image, app `OtaClientTest` and `FakeOtaDeviceTest` | throughput and NACKs (step 24), rollback (step 25), stack high-water marks (step 26) |
| **M7 Android app** | yes | 801 JVM tests incl. 106 screenshot tests; phone against the simulator done | the app's first-run checklist (16 items) |

### Training-data recorder

The recorder for the [training data](Training-Data), built in eight
milestones after M7.

| Milestone | Written | Tested off-hardware | Still needs the board |
|---|---|---|---|
| **R1 Dataset contract**: taxonomy, JSON schemas, `dbdata` (read, validate, index, windows, `Dataset`), data repo template and its `validate` Action | yes | `dbdata` tests (207), the Action on a data repo | |
| **R2 Recorder core**: stream format, ring, session state machine, timestamps, IMU raw runs, the recorder BLE service | yes | `test_rec_stream` (11), `test_rec_ring` (13), `test_rec_fsm` (28), `test_rec_ts` (6), `test_rec_golden` (3), `test_rec_util` (7), `test_ble_codec`, `dbdata.dbrec` against the golden stream | |
| **R3 Simulator recorder and auto-detector**: LAN stream, `--rec-ap` hotspot, `DrillScenario`, audio, ground truth, panel controls; `dbdata.autodetect`, `synth` | yes | simulator tests (158), the detector against synthetic takes (detector `dbauto/1.2.0`) | the detector on real takes |
| **R4 Firmware glue**: soft-AP and TCP stream, both microphones (ES7210, 16 kHz), IMU profiles RAW448 / RAW448_16G / RAW897, a software low-pass for the level under the raw profiles, REC pill, sleep / OTA / calibration blocked during a session | yes | `idf.py build`, `test_lpf` (9), `test_power_fsm`, `test_ui_logic`, UI preview | microphone order and gain, audio clock, IMU-audio offset, raw profiles, soft-AP join, throughput and coexistence, heap, current (steps 27-36) |
| **R5 App stream and recording** | yes | JVM tests, `SimulatorEndToEndTest` (opt-in, also `recordsTheScenarioTakes`) | the app's item 15 (join dialog, mobile data, 20 min take, range) |
| **R6 App finalize, auto-label, review** | yes | `FinalizerCrossCheckTest` against `dbrec`, `AutoDetectVectorsTest`, `PhasesCrossCheckTest`, `ReviewValidatorExportTest` (opt-in) | |
| **R7 App upload**: Git Data API, WorkManager, Keystore token, mute | yes | MockWebServer tests, `MuteValidatorExportTest` (opt-in), `GitHubLiveTest` (opt-in, a real repo) | the app's item 16 (upload on a phone) |
| **R8 Data repo and end to end** | yes | takes recorded by the app's engine (JVM), then review, upload and the Action in the emulator | a real phone against the simulator (BLE, `--rec-ap` join), then the board |

```mermaid
flowchart LR
  W[Written<br/>M0-M7, R1-R8] --> H[Host-tested<br/>and simulated]
  H --> P[Phone against<br/>simulator<br/>level done,<br/>recorder next]
  P --> B[Board bring-up<br/>36 steps]
  B --> M[Measurements<br/>written down]
  M --> D[Real takes<br/>recorded]
  D --> O[On-device<br/>model]
```

## Next: hardware bring-up

Work through [Hardware bring-up](Hardware-Bring-Up) in order; it records what is done.

Then measure and write down (see the [record table](Hardware-Bring-Up#measurements-to-record)):

- current per state (ACTIVE at 100 % with and without BLE, DIM at 20 %, deep sleep, power-off) and from that the battery runtime;
- the wake-on-motion threshold (tune it: a tap or pick-up wakes, a bench bump does not);
- accuracy against a spirit level at 0° and 90° after a mount calibration (target: error at most 0.2°);
- steadiness with the drill held still and the motor at full speed (target: the reading stays within ±0.3°);
- the vibration detector's duty (the drill held still at least 0.8, handling and the bench at most 0.2), the turn detector (the drill held still while it runs stays below 0.3 rad/s, carrying and repositioning it passes), that a move straight after the motor stops counts, and that a device put away in a running vehicle sleeps within 3 min + `sleep_s` (and how it behaves on a drive with turns);
- OTA throughput over the real radio;
- stack high-water marks of the sensor, control and NimBLE tasks;
- for the recorder: microphone order, gain and clipping on a running drill, the IMU-audio offset (tap test), the stream's throughput at 1, 5 and 10 m and BLE next to the soft-AP, current and heat while recording.

Every `TODO(hw)` constant gets confirmed or changed from these results.

Also on the list:

- Confirm that the post-OTA rollback works on the board (the simulator does not cover it).
- An IMU sample counter for recordings: the IMU's timestamp reads 0 on this board, so takes from it carry no chip time.
- The microphones: both meters respond to sound on the board; their order, gain and clipping on a running drill are still to check.

## Next goal: the on-device model

With the board running, record real takes (several materials, drills and
modes) and review them. Then:

- check the auto-detector on real takes; its thresholds and numbers come
  from the simulator so far;
- train a model for the drilling phases (and later material, tool and
  problems) on the data, with `dbdata.Dataset`;
- run it on the device. The recorder's software low-pass already feeds the
  level from raw IMU frames, which is what such a model needs too.

None of the model exists yet.

## Later

**Out of scope for version 1**

- Voice commands. The microphones (ES7210) are used only for training-data recordings.

There is no iOS client. The [BLE protocol](BLE-Protocol) is documented, and `db_client.py` shows a complete client in Python.

## History

| Date | Change |
|---|---|
| 2026-10-24 | Firmware for the Waveshare AMOLED 1.75 board |
| 2026-10-25 | OTA: resend a lost ACK when the client retransmits |
| 2026-10-25 | Android companion app |
| 2026-10-25 | A running drill counts as activity for up to 3 min after the last touch or movement ([Power and sleep](Power-and-Sleep#vibration-while-drilling)) |
| 2026-10-26 | Training-data contract and `dbdata`; the recorder's core, simulator and firmware glue; the app's recording, finalize, auto-label and review |
| 2026-10-27 | CI on GitHub Actions; upload of reviewed takes to a private data repo; fixes from the end-to-end run in the emulator |

## Related pages

- [Hardware bring-up](Hardware-Bring-Up): the detailed checklist
- [Development and testing](Development-and-Testing): the test suites listed above
- [Training data](Training-Data)
- [Simulator](Simulator)
- [FAQ](FAQ)
