# Hardware

DrillBalancer uses a ready-made board and a LiPo cell. The firmware targets
exactly this board through Waveshare's board support package (BSP `waveshare/esp32_s3_touch_amoled_1_75` 3.0.1).

> **Status:** the firmware runs on this board. Facts measured on it say so
> (the IMU's sample rate and timestamp); the rest come from the
> firmware sources and the BSP and are still to be checked. See
> [Hardware bring-up](Hardware-Bring-Up).

## Parts list

| Part | Details | Used for |
|---|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75-B | ESP32-S3R8, 16 MB flash (QIO), 8 MB octal PSRAM | Everything |
| | CO5300 round AMOLED, 466x466, QSPI, driven in RGB565 | Level screens |
| | CST9217 capacitive touch | Tap, swipe, hold |
| | QMI8658 6-axis IMU (accelerometer + gyroscope) | Angles, wake-on-motion |
| | AXP2101 power management chip (charger, fuel gauge, PWR key, rails) | Battery, charging, power-off |
| | TCA9554 I/O expander | Used by the BSP |
| LiPo cell, 1000 mAh (Sunkoo 803040) | Single cell, 2-wire (no NTC), MX1.25 (Micro JST 1.25) plug | Battery |
| USB-C cable | Native USB of the ESP32-S3 | Flashing, serial console, charging |
| A mount for the back of the drill | Not in the repository | Holding board and cell on the drill |

The ES7210 microphone ADC and its two microphones are used only by the
training-data recorder (see [Training data](Training-Data)). The firmware
does not use the ES8311 audio codec and amplifier or the SD card slot.

## Battery

> **Warning: check the battery polarity before you plug the cell in.**
> LiPo plugs with the same shape are sold wired both ways. Reverse polarity
> destroys the AXP2101. Measure the cell's plug with a multimeter and compare
> it with the BAT+ / BAT- marking at the board's battery socket. This is
> step 1 of the [bring-up checklist](Hardware-Bring-Up).

How the firmware sets up the charger (`firmware/components/board/src/pmu.cpp`):

| Setting | Value | Note |
|---|---|---|
| Precharge current | 50 mA | REG 0x61 = 0x02 |
| Constant current | 400 mA | 0.4 C for the 1000 mAh cell (the code notes a 500 mA maximum for the cell) |
| Termination current | 25 mA | |
| Charge voltage | 4.2 V | |
| TS pin (cell thermistor) | Off | The cell has no NTC |
| Hardware cut-off voltage (VOFF) | 2900 mV | REG 0x24 |
| Fuel gauge low warning | 10 % | Raises an event only |
| Fuel gauge shutdown level | 5 % | Raises an event only; the firmware decides when to power off |

The charger is configured early in boot, so a cold start on USB does not
charge the cell with the AXP2101 defaults for long. A battery voltage below
2.5 V counts as "no battery". Battery percent is clamped to 0..100 %.

Charging current, termination and cell temperature on the real cell are
*to be measured*. Battery runtime is *to be measured*. See
[Power and sleep](Power-and-Sleep) for what the firmware does with the
battery level.

## Mounting and orientation

The device sits on the **back** of the drill with the screen facing you.
The bit points away from you, into the screen's back side.

The board frame used throughout the firmware (`fusion.h`, `level.h`):

| Axis | Direction |
|---|---|
| +X | right, as you look at the screen |
| +Y | up along the screen |
| +Z | out of the screen, towards you |
| Drill bit | along **-Z** |

```mermaid
flowchart LR
  you([You]) --- screen["Screen (+Z points to you)"]
  screen --- board[Board on the back of the drill]
  board --- bit["Bit (points along -Z)"]
```

A slightly crooked mount is fine. The [mount calibration](Calibration)
measures the real drill axis and accepts up to 15° between it and -Z. More
than that is rejected with "Mount is too crooked. Re-seat the device."

## Board facts used by the firmware

### I2C bus

One shared bus from the BSP: SCL GPIO14, SDA GPIO15.

| Device | Address | Speed |
|---|---|---|
| AXP2101 PMIC | 0x34 | 400 kHz |
| QMI8658 IMU | 0x6B | 400 kHz |
| CST9217 touch | 0x5A | 400 kHz (firmware's sleep command) |
| TCA9554 I/O expander | 0x20 | BSP |
| ES7210 microphone ADC | 0x40 | set by `esp_codec_dev` (recorder only, during a take with microphones) |

### GPIOs

| Signal | GPIO |
|---|---|
| LCD QSPI CS | 12 |
| LCD QSPI clock | 38 |
| LCD QSPI D0-D3 | 4, 5, 6, 7 |
| LCD reset | 39 |
| Touch reset | 40 (the BSP notes it is shared with the LCD reset) |
| Touch interrupt | 11 |
| IMU INT2 (wake-on-motion) | 21 |
| I2S MCLK / BCLK / WS / DIN (ES7210) | 42 / 9 / 45 / 10 |

IMU INT1 and the AXP2101 IRQ line only reach the TCA9554 expander, not an
ESP32 pin. Two things follow from that:

- The firmware polls the AXP2101 (events every 200 ms, status every 500 ms).
- The PWR key cannot wake the ESP32 from deep sleep. Only motion (IMU INT2
  on GPIO21) or the power-off timer can. See
  [Power and sleep](Power-and-Sleep).

### Power rails (AXP2101)

From the rail table in `pmu.cpp`, based on Waveshare's board schematic:

| Rail | Feeds | In deep sleep |
|---|---|---|
| DCDC1 | VCC3V3: ESP32, LCD, IMU, SD, codec | On |
| ALDO1 | A3V3: ES7210 microphone ADC | On (switching it off is a bring-up check) |
| ALDO2-4 | Test points | Off |
| BLDO1/2, CPUSLDO, DLDO1/2 | Not connected | Off |
| DCDC2-4 | No inductor fitted | - |
| DCDC5 | Not connected | - |
| RTCLDO | VCC-RTC | - |

### IMU settings

| Setting | Value |
|---|---|
| Accelerometer range | ±4 g |
| Gyroscope range | ±2048 dps (±512 dps in the recording profiles) |
| Output data rate | 448.4 Hz (6-axis) |
| On-chip low-pass filter | gyro about 24 Hz, accel about 12 Hz |
| FIFO | stream mode, 128 samples; read in batches of 64 every 20 ms |
| Wake-on-motion | 150 mg threshold on INT2 |

A hard shake reaches 2000 dps, so the level runs the gyro at ±2048 dps: a
clipped sample turns the estimate by too little.

On this board the IMU's TIMESTAMP registers read 0, so the sample rate cannot
be measured from them. Samples arrive at about 444 Hz and about 14 % are lost
while the FIFO is being read. The time each sample stands for comes from the
ESP32 timer instead: the time since the last batch, shared among the batch's
samples.

## Still to be checked on the real board

All of these are `TODO(hw)` markers in the code. The full list with steps is
in [Hardware bring-up](Hardware-Bring-Up).

- Battery polarity, charging current and termination, cell temperature.
- Rail voltages (VCC3V3 and A3V3 at 3.3 V).
- IMU byte order, FIFO burst reads, filter tuning on a running drill.
- Wake-on-motion polarity and threshold (does picking up the drill wake it,
  does a bump on the bench not?).
- The vibration detector's threshold for keeping the screen on while
  drilling (a running drill held still must count, handling and the bench
  must not).
- Sleep current with ALDO1, touch sleep and display sleep; power-off current.
- The visible circle of the panel (radius 233 px assumed) and touch
  alignment at the edge.
- The rollback when a new image fails its self-test (BLE pairing and OTA
  throughput work on the board).

## Related pages

- [Getting started](Getting-Started): build and flash.
- [Power and sleep](Power-and-Sleep): what the PMU and IMU do in sleep.
- [Architecture](Architecture): how the firmware uses these parts.
- [FAQ](FAQ)
