# Credits

- **rna0/pokeball-plus-4-windows** (MIT): the advertised name, the `6675e16c-…` service and the decoding of buttons and
  stick from `…e6`. Our input decoding follows it.
- **jCOTINEAU/find-a-cig**: the 17-byte `…e6` frame with accelerometer and gyroscope.
- **sabas1080/PokemonGODIY** (wiki, protocol page): the Pokémon GO Plus `LED_VIBRATE_CTRL` pattern format
  (duration, green/red nibbles, blue nibble). The Poké Ball Plus LED patterns turned out to use the same colour
  layout.
- **switchbrew.org** (HID services): the Switch-side names of the Poké Ball Plus API ("Palma": PlayPalmaActivity,
  WritePalmaActivityEntry, WritePalmaRgbLedPatternEntry, WritePalmaWaveEntry…), which suggested that the ball stores
  activities made of an LED pattern and a wave.
- **Broadcom/Cypress WICED**: the OTA service UUIDs and the static/dynamic section layout of the flash.
- **capstone** and **bleak**, which did the heavy lifting.

Everything else on these pages (command set, status codes, flash layout, database format, writing custom activities)
was found by probing and disassembly for this project.

## Firmware and data

The flash of the ball contains Nintendo's firmware and data. Do not publish dumps; publish addresses, formats and
tools instead, as these pages do.
