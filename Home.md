# Poké Ball Plus: BLE protocol and custom activities

The Poké Ball Plus is Nintendo's ball-shaped controller for Pokémon Let's Go and Pokémon GO. It has a top button, a
clickable stick, an IMU, an RGB LED, a vibration actuator and a small speaker, and it talks Bluetooth Low Energy only.

This wiki documents how we took control of it from our own hardware (a Windows PC with `bleak`, then an ESP32-S3
running NimBLE), without a Switch and without any Nintendo software. Everything here was found by probing the ball
over BLE and by reading the firmware that the ball itself lets you dump.

## What works

| Feature | Status |
|---|---|
| Read buttons, 12-bit stick, IMU, battery | Works (known before us, see [Credits](Credits)) |
| Play any activity stored in the ball (LED + vibration + sound) | Works: `03 02 00 NN 00` on `…e7` |
| Read the whole 4 MB flash, device info, step counter, stored Pokémon | Works |
| Write the ball's activity database (custom LED patterns, custom activities) | Works: a custom pink LED activity plays |
| Custom vibrations (wave entries: 200 Hz sine with an envelope) | Works: tap, double tap, long buzz, and nine light + vibration game effects (see [Custom Activities](Custom-Activities#custom-vibrations)) |
| Custom sounds (any audio in a wave entry) | Same format, not tried (the project only uses vibrations) |
| Pokémon GO Plus LED/vibration characteristic | Needs the GO authentication: not usable |

## Quick start

1. Wake the ball (press the top button). It advertises as `Pokemon PBP`.
2. Connect, enable notifications on `6675e16c-f36d-4567-bb55-6b51e27a23e8` (replies).
3. Write without response to `6675e16c-f36d-4567-bb55-6b51e27a23e7`:

   ```
   03 02 00 03 00      play activity 3
   ```

   The reply on `…e8` is `01 02 00 03 00` (command 03, status 00 = OK). What activity 3 does depends on what your
   game wrote into the ball; on ours it is a short, light vibration.

4. To create your own activity (for example a pink LED), follow [Custom Activities](Custom-Activities).

## Pages

- [Hardware and GATT](Hardware-and-GATT): services, characteristics, input report layout.
- [Command Protocol](Command-Protocol): frame format, status codes, every command we found.
- [Flash Layout](Flash-Layout): firmware banks, partitions, settings pages, the activity database.
- [Custom Activities](Custom-Activities): step by step, with exact frames.
- [Method](Method): how we found all this, so you can push it further.
- [Tools](Tools): the Python scripts we used.
- [Safety](Safety): what not to touch.
- [Credits](Credits).

Unconfirmed guesses are marked as such. If you confirm or correct something, please open an issue.
