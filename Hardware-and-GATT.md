# Hardware and GATT

## Chip

The flash starts with a Broadcom WICED-style static section (`01 08 00 F0 00 00 62 08 C0 5D 89 FD …`) and the
firmware is made of code records loaded into RAM around `0x0D0000` and `0x200000`, typical of Broadcom/Cypress
WICED Bluetooth SoCs. The exact part number is not confirmed. The serial flash is 4 MB (reads at `0x400000` and above
are refused).

The Device Information service reports manufacturer `Nintendo` and software revision `18.0     EC5A2BF1` on our ball.

## Advertising and power

- Advertised name: `Pokemon PBP`. Press the top button to wake the ball; it then advertises for a while.
- No bonding was needed to read inputs or to send commands from Windows or from an ESP32 (NimBLE central).
- After a few minutes without commands, the ball stopped answering while Windows still showed the link as open.
  A button press woke it up again.

## GATT inventory

Handles are decimal, as reported by `bleak` on Windows. Values are what our ball returned.

| Service | Characteristic | Handle | Properties | Notes |
|---|---|---|---|---|
| `1800` GAP | `2a00` Device Name | 2 | read | `Pokemon PBP` |
| | `2a01` Appearance | 4 | read | `c0 03` |
| `1801` GATT | `2a05` Service Changed | 17 | read, indicate | |
| `180f` Battery | `2a19` Battery Level | 33 | read | percent |
| `180a` Device Info | `2a29` Manufacturer | 49 | read | `Nintendo` |
| | `2a28` Software Revision | 51 | read | `18.0     EC5A2BF1` |
| `6675e16c-f36d-4567-bb55-6b51e27a23e5` | `…e6` | 65 | read, notify | input report (ID 3) |
| | `…e7` | 69 | write without response | output report (ID 1): **commands** |
| | `…e8` | 72 | read, indicate, notify | input report (ID 1): **replies** |
| `addc3e26-4aa5-4c1a-8a6a-735db4e01c6c` | `…6d` | 81 | write without response | unknown |
| | `…6e` | 83 | write | unknown |
| | `…6f` | 85 | read | the ball's Bluetooth address |
| | `…70` | 87 | read | `01 53 05 ad de 00 ef be 00 …` (unknown) |
| | `…71` | 89 | read, indicate, notify | `00`; subscribing hung and the ball disconnected |
| `bbe87709-5b89-4433-ab7f-8b8eef0d8e37` (GO Plus certificate) | `…38` | 97 | write | |
| | `…39` | 99 | read, notify | `ff ff 00 00` |
| | `…3a` | 102 | read | empty |
| `21c50462-67cb-63a3-5c4c-82b5b9939aeb` (GO Plus) | `…aec` | 113 | write | GO Plus LED/vibrate control |
| | `…aed` | 115 | notify | subscribing returns ATT error `0x85` |
| | `…aee` | 118 | write | |
| | `…aef` | 120 | write | |
| | `…af0` | 122 | read | 16 zero bytes |
| `2bbe7f7c-7304-4466-8407-8eaf89f8ce45` | `…46` | 129 | read, indicate, notify | `04` |
| | `…47` | 132 | read, indicate, notify | `02` |
| | `…49` | 135 | read | `40 10 00 00 ff ff ff ff 3c 0f 00 00 a6 0e 00 00 56 0e 00 00 ac 0d …` |
| `c7261110-f425-447a-a1bd-9d7246768bd8` | `a3dd50bf-f7a7-4e99-838e-570a086c661b` | 65281 | notify, indicate, write | Broadcom WICED OTA control point: **do not touch** |
| | `a2e86c7a-d961-4091-b74f-2409e72efe26` | 65284 | write | WICED OTA data: **do not touch** |

Unconfirmed: `…49` of the `2bbe7f7c` service looks like battery voltage thresholds in mV (4160, 3900, 3750, 3670,
3500).

## Report Reference descriptors

The three characteristics of the `6675e16c` service carry Report Reference descriptors (`0x2908`), like a HID
device:

| Characteristic | Descriptor value | Meaning |
|---|---|---|
| `…e6` | `03 01` | report ID 3, input |
| `…e7` | `01 02` | report ID 1, output |
| `…e8` | `01 01` | report ID 1, input |

This is what pointed us to `…e7` as the command channel and `…e8` as the reply channel.

## Input report (`…e6`)

17 bytes, notified continuously (about 17 frames per second on Windows, about 34 per second on an ESP32 with a
7.5–15 ms connection interval).

| Byte | Content |
|---|---|
| 0 | counter |
| 1 | buttons: `0x01` and `0x02` are the two buttons (top button and stick click, see [Credits](Credits)), `0x03` both |
| 2–4 | stick, two 12-bit values packed like a Joy-Con: `x = b2 \| (b3 & 0x0F) << 8`, `y = b3 >> 4 \| b4 << 4`, centre near 2048, y small at the top |
| 5–16 | IMU: six 16-bit little-endian values (accelerometer then gyroscope, per find-a-cig) |

The stick centre varies between balls: calibrate on the first few frames after connecting.

## Battery

Standard Battery service `180f`, characteristic `2a19`, one byte in percent. Read it, then enable notifications if
you want updates.
