# Safety

We did not brick our ball, but some of what follows we learned the hard way.

## Always safe

- Reading: `0b` (flash), `09` (application section), `04`, `06`, `0d`, `10`, `84`, `88` (CRC).
- Playing activities with `03`.

## Before writing anything

Dump the area you are about to touch, at least `0x054000`–`0x060000` (activities and LED patterns) with `0b`, and keep
the file. Writes cannot be undone without an erase, and an erase without a backup loses the neighbouring entries.

Do not redistribute dumps: they contain Nintendo's firmware and data, and personal data (serial number, the stored
Pokémon, keys).

## Do not touch

- **The `c7261110-f425-447a-a1bd-9d7246768bd8` service** (`a3dd50bf…` / `a2e86c7a…`): it is the Broadcom WICED
  firmware update channel. A bad image there is the one thing likely to brick the ball.
- **The Pokémon GO Plus service `21c50462-…`**: writing to `…aec` without the GO authentication gets no response and
  the ball drops the connection after 30 s; subscribing to `…aed` is refused (ATT error `0x85`).
- **Subscribing to `addc3e26-…71`** hung until the ball disconnected.
- **Reading `…e8`** directly: no response, disconnection after 30 s. Use notifications.

## Settings that make the ball look broken

- `0c` with a non-zero value suspends features: activities are accepted but nothing happens. Fix:
  `0c 04 00 00 00 00 00`.
- `86` set to 2 puts the ball into a pairing-like LED state. Fix: `86 01 00 01`.
- An endless LED loop (`repeat` = `1f`, including the ball's own activity 3) keeps the ball awake forever, even
  after disconnection. Fix: play an activity with a one-shot LED pattern (on our ball, 180 or our 101).
- `85` rewrites the u16 table at `0x53198`. Note the original values (`84` reads them) before changing any.

## Erasing

`89` erases inside the database partition only (from `0x54000`), which protects the firmware, but the database holds
every activity, LED pattern and sound the game wrote. Never erase outside the 4 KB pages you dumped and are rewriting,
and do not touch the wave tables unless you have a full dump of them (several MB).

## Flash wear and dirty slots

`87` writes without erasing and can only clear bits. A failed write leaves a slot that cannot be reused without an
erase: keep a list of the slots you have touched and pick fresh ones.
