# Firmware update (OTA)

The DrillBalancer updates its firmware over BLE. You can send an image from the [Android app](Android-App) or from the PC client `db_client.py`. The first flash, and any recovery, goes over USB-C instead (see [Getting started](Getting-Started)).

> Status: the protocol is host-tested (`test_ota_proto`, 38 cases). The app's `OtaClientTest` and `FakeOtaDeviceTest` and the Python client's `test_db_client` test the senders against simulated devices. The [simulator](Simulator) accepts a real `drillbalancer.bin` end to end. An OTA from the app ran on the real board (2026-11-13): 1.6 MB in 18 s, no NACK, no resend (step 24 of [Hardware bring-up](Hardware-Bring-Up)). A rollback after a failed self-test is still to be checked (step 25).

## In short

1. Build the firmware: `idf.py build` writes `firmware/build/drillbalancer.bin`.
2. Send it from the app (*Device* → *Firmware update*) or with `./db_client.py ota ../../build/drillbalancer.bin`.
3. The device checks size, SHA-256 and the app descriptor, sets the new boot partition and reboots.
4. The new image runs a self-test. If it passes, the image is confirmed. If not, the bootloader goes back to the old image.

> **Update order for the one-level-screen firmware:** install the new
> [Android app](Android-App) first, then update the firmware from it. An older
> app can't connect to the new firmware, because it requires the `mode` and
> `target` settings. The stored settings and both calibrations survive the
> update, and an automatic rollback keeps them too.

## Flash layout

From `firmware/partitions.csv`:

| Name | Type | Offset | Size |
|---|---|---|---|
| nvs | data/nvs | `0x9000` | 24 KB |
| otadata | data/ota | `0xF000` | 8 KB |
| phy_init | data/phy | `0x11000` | 4 KB |
| ota_0 | app | `0x20000` | 6 MB |
| ota_1 | app | after ota_0 | 6 MB |

There is no factory partition. The device always runs from one OTA slot and writes the update into the other. The largest accepted image is the slot size, 6 MB. A local build of version 0.1.0 was about 1.2 MB (a local build artifact, not a CI figure).

Rollback is enabled in the bootloader (`CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y`).

## Updating from the app

When GitHub has newer firmware, the app says so after connecting, and
*Download* opens this screen with the image loaded: see
[Android app](Android-App#updates-from-github).

<p>
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.picked.png" width="180" alt="Firmware file picked">
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.sending.png" width="180" alt="Sending the image">
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/app/src/test/screenshots/dev.drillbalancer.ui.firmware.FirmwareScreenshotTest.done.png" width="180" alt="Update complete">
<img src="https://raw.githubusercontent.com/Tropaion/Drill_Balancer/main/docs/images/device-ota.png" width="200" alt="Device OTA overlay">
</p>

*App images are screenshot-test baselines; the version numbers and the speed shown in them are test values, not measurements. The device image is a render of the real UI code from the host preview.*

1. Copy `drillbalancer.bin` to the phone.
2. Open the *Device* tab and tap *Firmware update*. The screen shows "Device runs <version>".
3. Tap *Choose file* and pick the image in the system file picker.
4. The app checks the file before anything is sent:
   1. first byte `0xE9` (ESP image magic);
   2. size at most 6 MiB;
   3. chip id `0x0009` (ESP32-S3);
   4. app descriptor magic `0xABCD5432` at offset 32;
   5. project name `drillbalancer`;
   6. the file is at least as long as its segment table says (segments, padding, checksum and the appended SHA-256). A file cut off in copying gets "The file is cut off: it has N bytes, but the image needs at least M." and cannot be installed.

   It then shows version, project, build date and time, ESP-IDF version, size and the start of the SHA-256. If the device already runs that version, it warns you.
5. Tap *Install <version>*. The app pairs first if needed (see [BLE protocol](BLE-Protocol#security-pairing-and-bonding)).
6. The transfer runs: "Starting the update…", then "Sending <version>" with percent, bytes sent, speed and time left, then "The device checks the image…". The phone screen stays on. The device shows an "Updating NN %" overlay with "Do not switch off".
7. *Cancel* or Back asks "Stop the update?". Stopping sends ABORT; the device keeps its current firmware. Cancelling works only until FINISH has been sent. If the link drops before FINISH, the device ends the transfer and the app fails at once with "The connection dropped during the transfer, so the device stopped the update."; tap *Try again* once it has reconnected.
8. After the device accepts the image: "Device is rebooting". The app waits up to 15 s for the link to drop (the device restarts without ending the link, so the phone notices only after its 5 s supervision timeout), then until the reconnect succeeds or gives up (5 attempts, at most about 110 s). If the device's answer to FINISH is lost (the link drops while it checks the image, or no answer comes), the app cannot tell whether it installed the image: it shows "Waiting for the device" and decides from the version after the reconnect (the old version is "Update failed", no reconnect is "Update not confirmed", and so is the old version when the image had that same version). An answer the device indicated just before the drop still counts. A FINISH that certainly did not reach the device (the link was already gone when the app sent it, or the phone's Bluetooth stack refused the write) or that the device answered with an error is a plain "Update failed", and the app sends ABORT.
9. "Update complete" shows the version the device now reports. If it reports a different version than expected, the app shows "Update not applied" and says it may have rolled back to the old image.

If the update fails, the app shows "Update failed" (with the OTA status name when the device sent one, for example "Update failed (HASH_MISMATCH)"), an explanation, and "The device keeps its current firmware."

## Updating from a PC

`firmware/tools/ble/db_client.py` (Python 3.9+, `bleak`). Setup and pairing are on [Development and testing](Development-and-Testing#python-ble-client).

```sh
cd firmware/tools/ble
python3 -m venv .venv && . .venv/bin/activate   # fish: . .venv/bin/activate.fish
pip install -r requirements.txt
./db_client.py ota ../../build/drillbalancer.bin
```

- Without `-a/--address` the client takes the first `DrillBalancer-*` it finds; `-n DrillBalancer-1A2B` picks one by name.
- The client checks that the first byte is `0xE9` before it starts.
- Ctrl+C sends ABORT.

## Protocol

Two characteristics in the OTA service `d71b0100-8a3e-4f6c-b5d2-1c9e0a7f4b63`. Both need a paired, authenticated link with a 16-byte key.

| Characteristic | UUID | Use |
|---|---|---|
| ota_ctrl | `d71b0101-…` | client writes requests (with response); device answers with indications |
| ota_data | `d71b0102-…` | client writes image chunks (without response) |

### Messages

All integers little-endian.

| Message | Direction | Layout | Size |
|---|---|---|---|
| START | client → ota_ctrl | `0x01`, u32 image_size, u8 sha256[32] | 37 B |
| FINISH | client → ota_ctrl | `0x02` | 1 B |
| ABORT | client → ota_ctrl | `0x03` | 1 B |
| REPLY | device → ota_ctrl (indication) | `0x80`, u8 request_opcode, u8 status; START OK adds u16 max_chunk, u16 ack_every | 7 B for START OK, else 3 B |
| ACK | device → ota_ctrl (indication) | `0x81`, u16 next_seq, u32 bytes_received | 7 B |
| NACK | device → ota_ctrl (indication) | `0x82`, u16 expected_seq, u8 status | 4 B |
| data | client → ota_data | u16 seq, payload of 1 .. max_chunk bytes | |

Status codes:

| Code | Name | Typical cause |
|---|---|---|
| 0 | OK | |
| 1 | BAD_REQUEST | Wrong length, unknown opcode, `image_size` 0, bad chunk |
| 2 | BAD_STATE | FINISH without START; START/ABORT after a finished transfer; data while idle |
| 3 | TOO_LARGE | Image larger than the 6 MB slot |
| 4 | FLASH_ERROR | Flash begin, write or finish failed; image for another project; running image not yet confirmed; a recording session or a calibration has the device |
| 5 | SIZE_MISMATCH | FINISH before all bytes arrived, or data beyond `image_size` |
| 6 | HASH_MISMATCH | SHA-256 over the received image does not match START |
| 7 | SEQ_ERROR | A chunk arrived ahead of the expected seq (a gap) |
| 8 | TIMEOUT | No data for 10 s |

### Parameters

| Item | Value |
|---|---|
| `max_chunk` | ATT MTU - 5 (3 bytes ATT header + 2 bytes seq): 242 at MTU 247, 18 at MTU 23. Fixed at START for the whole transfer. |
| `ack_every` | 16 chunks |
| Window | The client may run at most 2 × `ack_every` = 32 chunks ahead of the last ACK (about 7.7 KB at MTU 247) |
| Transfer timeout | 10 s without data aborts with NACK TIMEOUT |
| Max image | 6 MB (the OTA slot) |
| seq | starts at 0 after START, wraps at 65536 |

The MTU matters: without an MTU exchange the chunks are only 18 bytes. The app requests MTU 247. During a transfer the device also asks for a 7.5-15 ms connection interval and pauses the angle notifications.

### Sequence

```mermaid
sequenceDiagram
  participant C as App / db_client
  participant D as Device
  C->>D: enable indications on ota_ctrl
  C->>D: START size, sha256
  D-->>C: REPLY START OK, max_chunk, ack_every=16
  loop at most 32 chunks ahead of the last ACK
    C->>D: data seq, payload
    D-->>C: ACK next_seq, bytes (every 16 chunks and after the last)
  end
  Note over C,D: gap: NACK SEQ_ERROR, resend from expected_seq<br/>3 s of silence: resend from the last ACK
  C->>D: FINISH
  D-->>C: REPLY FINISH OK (size, SHA-256 and descriptor checked, boot partition set)
  Note over D: reboot about 0.5 s after the indication is confirmed<br/>then self-test: confirm or roll back
```

### Device behaviour in detail

From `ota_proto.h`:

- **ACKs.** An ACK goes out every 16 accepted chunks and after the chunk that completes `image_size`.
- **Gaps.** A seq ahead of the expected one gets one NACK SEQ_ERROR. Later chunks are ignored until the expected seq arrives.
- **Retransmissions.** A seq up to 32768 behind the expected one is a retransmission and is ignored; nothing is written twice. If no chunk was accepted since the last ACK, the client evidently missed that ACK, so the device sends it again, once per resend round.
- **Bad chunks.** A chunk at the expected seq that is empty, shorter than 2 bytes or longer than `max_chunk` gets NACK BAD_REQUEST. The transfer continues.
- **Fatal errors.** Data beyond `image_size` (SIZE_MISMATCH), a flash write error (FLASH_ERROR), a timeout, ABORT or a disconnect end the transfer. The state goes back to idle and later data is dropped until the next START.
- **START** during a transfer aborts it and starts afresh at seq 0, so a client can simply retry. START or ABORT after a successful FINISH gets BAD_STATE. ABORT while idle is OK.
- **Data while idle** gets one NACK BAD_STATE (expected seq 0), then silence.
- **Indications** go out one at a time, from a queue of 8. If the queue is full a reply is dropped; the client recovers through its stall timeout and resend.

### Image checks on the device

1. **During the transfer**, as soon as the image header is in: the app descriptor must have the right magic, and its project name must equal the running image's (`drillbalancer`). Otherwise the write fails and the device sends NACK FLASH_ERROR. The bootloader would happily boot any valid ESP32-S3 app, so this stops a foreign image early.
2. **At FINISH**, in order:
   1. received bytes = `image_size`, else SIZE_MISMATCH;
   2. SHA-256 over the accepted chunks in seq order matches START, else HASH_MISMATCH;
   3. `esp_ota_end()` validates the image, and `esp_ota_set_boot_partition()` selects it, else FLASH_ERROR.

The flash is erased as the data arrives (`OTA_WITH_SEQUENTIAL_WRITES`), so there is no multi-second stall before the first chunk.

The device refuses a new START with FLASH_ERROR while the running image is not yet confirmed after an update.

### Client algorithm

The app's `OtaClient` is a port of `db_client.py`'s `ota_transfer`, and both work the same way:

1. Subscribe to ota_ctrl indications, write START, wait up to 10 s for the reply.
2. Chunk size = min(`max_chunk`, MTU - 5). Window = 2 × `ack_every`.
3. Stream chunks and handle NACKs at once. On NACK SEQ_ERROR or BAD_REQUEST, rewind to `expected_seq`. Three BAD_REQUEST NACKs in a row for the same chunk end the transfer. Any other NACK status means the device aborted.
4. No message for 3 s is a stall: resend from the last ACK. More than 5 stalls fail with "The device stopped acknowledging." (Lost writes at the end of the image produce no NACK, so this timeout is what recovers them.)
5. FINISH. The device checks the image inside the write and indicates its reply before it answers the write, so the write itself gets up to 30 s and the reply then only 1 s more. If the link drops first, the FINISH write fails in a way that may still have reached the device (it went out and its answer was lost, including a drop for a key failure), or no reply comes, the outcome is unknown: no ABORT, and the caller checks the version after the reconnect. A FINISH that certainly did not reach the device (no link, or the phone's stack refused the write) or that the device answered with an error is a plain failure.
6. On any other failure or cancel, send ABORT (best effort; the app gives the write 2 s).

On Android, each write without response completes on `onCharacteristicWrite`, so the send queue never floods.

## Reboot, self-test and rollback

```mermaid
flowchart TD
  A[FINISH OK indication sent] --> B{indication confirmed?}
  B -- yes --> C[reboot after 0.5 s]
  B -- no reply within 3 s --> C2[reboot after 3 s]
  B -- link drops --> C3[reboot 0.5 s after the disconnect]
  C --> R[control task saves a pending settings edit, then restarts]
  C2 --> R
  C3 --> R
  R --> N[bootloader starts the new image, state PENDING_VERIFY]
  N --> S{"self-test: display up, IMU self-test, PMU readable<br/>IMU and PMU retried every 500 ms for up to 5 s"}
  S -- pass --> OK["image confirmed (log), rollback cancelled"]
  S -- fail --> RB[mark invalid, reboot into the previous image]
```

- The reboot goes through the control task, which first saves a settings edit still waiting for its debounce. A 5 s backstop restarts the device if that does not happen.
- The self-test runs at the end of the boot sequence, only when the running image is pending verification. A failed display is not retried; the IMU and PMU checks are retried so a single I2C error at boot does not roll back a good image.
- A pass logs `image confirmed`. A fail logs `self-test failed, rolling back` and returns to the previous image.
- The check runs only for an image in the `PENDING_VERIFY` state, which is what an OTA update leaves behind. An image flashed over USB is not in that state, so it boots without the self-test (seen on the board).
- The simulator does not simulate the self-test and rollback. On the real board this is step 25 of [Hardware bring-up](Hardware-Bring-Up).

Right before FINISH is written the app expects the link to close for the reboot into the new firmware (a reconnect after the boot time) and to clear its GATT cache then, since the GATT table may change between versions. Both belong to that link only: a drop before FINISH is a plain link loss, and nothing carries over to the next link. They stay when the answer to FINISH is lost. A FINISH the device rejected, or that certainly did not reach it, undoes both at once and puts the link back to normal (OTA indications off, balanced connection priority). If the link is still up 15 s after the update ended, the device did not reboot: it restarts at most 8 s after FINISH (3 s without a confirmed reply, plus the 5 s backstop if the control task is busy), and the phone notices the silent link after the 5 s supervision timeout. The app then undoes both and puts that link back to normal too. A new update on the same link takes it over: it drops what the last one expected and puts the link back to normal even if it fails to start. Expectations of one link stack: a command that fails meanwhile (a Reboot the device answers BUSY) takes back only its own.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| "The device stopped acknowledging" right after the start, with firmware 0.1.0 or 0.2.0 | Those versions never notice the phone's confirmation of their first reply and hold back every later one. Install 0.2.1 or later over USB once ([Getting started](Getting-Started)); updates over BLE work from then on. |
| START fails with FLASH_ERROR right after an update | The new image is not confirmed yet. Wait for the self-test (up to about 5 s after boot) and try again. |
| NACK FLASH_ERROR early in the transfer | The image is for another project, or has no app descriptor. |
| START fails with FLASH_ERROR while recording or calibrating | OTA, a calibration and a recording session exclude each other. Finish the session ([Training data](Training-Data)) or the calibration first. |
| HASH_MISMATCH at FINISH | Corrupted transfer or file. Send again. |
| TOO_LARGE | Image above 6 MB. |
| Very slow transfer | MTU not raised (18-byte chunks), or a slow connection interval. Check the client's MTU exchange. |
| "Update not applied": the device reports the old version | The new image failed its self-test and rolled back. Check the serial log over USB-C. |
| Writes fail with `0x05`/`0x0F` | Not paired. See [BLE protocol](BLE-Protocol#security-pairing-and-bonding). |
| `0x87` UNAVAILABLE | OTA could not be initialised on the device. Check the boot log. |

## Related pages

- [BLE protocol](BLE-Protocol): pairing, link policy and the other characteristics
- [Android app](Android-App): the firmware update screen
- [Architecture](Architecture): boot sequence and partition table
- [Simulator](Simulator): testing an update without hardware
- [Hardware bring-up](Hardware-Bring-Up): what still has to be checked on the board
