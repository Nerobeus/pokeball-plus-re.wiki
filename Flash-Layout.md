# Flash layout

4 MB of serial flash, read with command `0b` (see [Command Protocol](Command-Protocol)). Addresses below are flash
addresses; RAM addresses are written `RAM 0x…`.

## Overview

| Range | Content |
|---|---|
| `0x000000` | Static section: `[tag u8][length u16][payload]` records (configuration, small code patches) |
| `0x004000`–`0x029fff` | Firmware bank A |
| `0x02a000`–`0x04ffff` | Firmware bank B (identical layout on our ball) |
| `0x050000`–`0x053fff` | Settings pages (4 KB each) |
| `0x054000`– | Database partition: activities, LED patterns, sounds |

## Firmware banks

Each bank is a list of `[tag u8][length u16][payload]` records. Tag `0x0a` records load code into RAM:

```
0a [len u16] [load address u32] [len - 4 bytes of code]
```

In bank A, the code records build two main regions:

| RAM range | Size | Loaded from flash | Content |
|---|---|---|---|
| `0x0d0200`–`0x0dd770` | 54 KB | `0x004000` | Bluetooth stack code (no Nintendo strings) |
| `0x217a38`–`0x223d8d` | 50 KB | `0x013384` | The Nintendo application: GATT database, command dispatcher, database code |

Other records hold configuration (tags `41`, `3e`, `5b`, `72`, `69`, `03`, `82`, `b4`, `70`, `86`, `97`, `6f`, `b9`,
a long run of 15-byte tag `08` records, `c0`, `a5`) and a few small code or data regions (`RAM 0x2168f0`,
`RAM 0x223d90`, `RAM 0x232bfc`). Do not expect the second half of the code to follow the first: we missed it at first
because a run of configuration records sits between them.

## Partition table

A table of 9 entries `{start u32, end u32, size u32}` sits in the application data (`RAM 0x223e8c`, described at
`RAM 0x223298`). Entries 0 and 8 are filled at runtime.

| # | Start | End | Size | Use |
|---|---|---|---|---|
| 0 | `0x0` | `0xffffffff` | `0` | whole flash (size set at boot: 4 MB) |
| 1 | `0x004000` | `0x029fff` | `0x26000` | firmware bank A |
| 2 | `0x02a000` | `0x04ffff` | `0x26000` | firmware bank B |
| 3 | `0x050000` | `0xffffffff` | | rest of the flash |
| 4 | `0x050000` | `0x050fff` | `0x1000` | settings |
| 5 | `0x051000` | `0x051fff` | `0x1000` | step counter and state |
| 6 | `0x052000` | `0x052fff` | `0x1000` | application section (stored Pokémon) |
| 7 | `0x053000` | `0x053fff` | `0x1000` | device info, calibration, keys |
| 8 | `0x054000` | (runtime) | (runtime) | **database**: the only range `87` and `89` accept |

## Settings pages

| Page | Starts with | Content |
|---|---|---|
| `0x050000` | `fe ca ad de` | parameters (10, 5, 1000, 5, 1, 25000), then 6-byte records |
| `0x051000` | `ef be ad de` | state, including the step counter (`06` reads it) |
| `0x052000` | | application section (`09` / `0a`): the stored Pokémon, nickname in UTF-16 |
| `0x053000` | `ef be fe ca` | the data `04` returns (calibration), 256 random-looking bytes (keys, unconfirmed), the u16 table of `84` / `85` at `0x053198`, the serial number at `0x053298` |
| `0x054000` | `ad de fe ca 01 00 00 00` | database header |

## Database

The application describes the database with 0x24-byte descriptors at `RAM 0x2232a4`. Offsets are relative to
`0x54000`:

| # | Table | State bytes | Records | Stride | Max | Next |
|---|---|---|---|---|---|---|
| 0 | activities | `0x1000` | `0x11fc` | `0x20` | 508 | 5 |
| 1 | LED patterns | `0x517c` | `0x5378` | `0x80` | 508 | 6 |
| 2 | waves, set 0 | `0x15178` | `0x151a0` | `0x2000` | 40 | |
| 3 | waves, set 1 | `0x651a0` | `0x651c8` | `0x4000` | 40 | |
| 4 | waves, set 2 | `0x1051c8` | `0x105204` | `0xa000` | 60 | |
| 5 | (activities 508 and up) | `0x35e000` | `0x35e004` | `0x20` | 4 | |

An index above a table's maximum continues in the "next" table (`RAM 0x2204ec`).

In absolute flash addresses:

| Table | State byte of entry n | Record of entry n |
|---|---|---|
| Activities | `0x055000 + n` | `0x0551fc + 0x20 × n` |
| LED patterns | `0x05917c + n` | `0x059378 + 0x80 × n` |
| Waves, set 0 | `0x069178 + n` | `0x0691a0 + 0x2000 × n` |
| Waves, set 1 | `0x0b91a0 + n` | `0x0b91c8 + 0x4000 × n` |
| Waves, set 2 | `0x1591c8 + n` | `0x159204 + 0xa000 × n` |

### Entry validity

An entry needs both:

- its **state byte** set to `00` (`ff` = empty). The validity check (`RAM 0x2205d0`) tests `index < max`, then this
  byte;
- for activities and LED patterns, a **record** `[00 00 00 00][ef be ad de][payload]` at the record address.

We always wrote both, record first, state byte last. The `00000000` word belongs to the start of the record: it is
not a trailer.

### Activity record

```
00 00 00 00  ef be ad de  00  [LED pattern u16]  [wave u16]  [wave set u8]  ff …
```

`ffff` means "none". The play code reads the LED index at record offset 9, the wave at 11 and the set at 13.

Examples from our ball: activity 3 = LED 10 + wave 1 of set 0 (light vibration); activity 179 = LED 22 only (blue,
looping); activities 18 and up use waves of set 2 (the Pokémon cries).

### LED pattern record

```
00 00 00 00  ef be ad de  00 00  [len]  [n]  [repeat]  n × ( [duration] [G<<4 | R] [F<<4 | B] )
```

- `len` = number of bytes after `00 00`, plus 1 (`07` for one step, `13` for five steps).
- `repeat`: number of repeats (`01` once, `03` three times, `14` twenty times); `1f` loops until another activity
  plays, and a ball playing an endless loop never goes to sleep, even disconnected.
- `duration` in 50 ms units.
- Colours are 4 bits per channel. The high nibble of the third byte (`F`) is `0` or `1` in the stored patterns:
  probably a fade flag, unconfirmed.

The channel order was confirmed with the LED: activity 3 (first step `14 bf 00`: R 15, G 11) is yellow, LED 22
(`00 0f`) is blue, our pattern `4f 0a` (R 15, G 4, B 10) is pink. Stored patterns 20, 21, 22 are `0f 00`, `f0 00`,
`00 0f` (red, green, blue); pattern 2 is `0f 00, ff 00, f0 00, 00 0f, 0f 0f` played three times (red, yellow,
green, blue, magenta).

LED patterns present on our ball: 0, 1, 2, 10–13, 20–23, 30–34, 200. About 180 of the 508 activities are used.

### Waves

Sounds are RIFF WAVE files, MS ADPCM (format 2), mono, 8000 Hz, 256-byte blocks, 4 bits per sample. One starts at
`0x0811a0`, which is set 0, entry 12: wave entries start directly with their `RIFF` header, without the
`00000000 DEADBEEF` prefix. The vibration is driven by the same waves: the ball's vibration-only waves are 200 Hz
sines (the actuator's resonance) with an envelope. Writing waves works: see
[Custom Activities](Custom-Activities#custom-vibrations).
