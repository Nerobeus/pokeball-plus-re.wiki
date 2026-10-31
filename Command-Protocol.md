# Command protocol

Commands are written (without response) to `6675e16c-f36d-4567-bb55-6b51e27a23e7`. Replies arrive as notifications
on `6675e16c-f36d-4567-bb55-6b51e27a23e8`.

## Frames

```
command  : [op u8] [length u16 LE] [payload, length bytes]
reply    : [type u8] [length u16 LE] [payload]
status   : 01 02 00 [op] [code]
```

The dispatcher checks the frame first: shorter than 3 bytes, or `length` different from the real payload size, gives
`01 02 00 00 02` or `01 02 00 [op] 02`.

| Status code | Meaning |
|---|---|
| `00` | OK |
| `01` | unknown command (or a disabled one: `0f` always answers `01`) |
| `02` | bad length |
| `03` | invalid parameter (or invalid state) |
| `05` | refused (seen for `08` with a parameter) |

Commands that return data answer with their own reply type instead of a status frame:

| Command | Reply type |
|---|---|
| `04` | `02` |
| `06` | `03` |
| `08` | `04` |
| `09` | `05` |
| `0b` | `06` |
| `0c` | `07` |
| `0d` | `08` |
| `10` | `09` |
| `81` | `81` |
| `84` | `82` |
| `86` | `83` |
| `88` | `84` |

## Timing

- A reply arrives about 1.2 s after its command (measured on Windows).
- A command that arrives while the previous one is still being handled is dropped: no reply, no effect. Leave about
  1.3 s between commands, or wait for each reply.
- Some play commands sent while an activity was still running got no reply and had no visible effect.
- Never read `…e8` directly: the read gets no response and the ball disconnects after the 30 s ATT timeout.

## Commands

All numbers are little-endian. "Confirmed" means we tested it and saw the effect; "from code" means we read it in the
firmware but did not exercise it fully.

| Op | Payload | Reply | What it does | Status |
|---|---|---|---|---|
| `03` | activity u16 | status | Plays an activity (LED + vibration + sound) | confirmed |
| `04` | item u8 | type 02: `[item][data]` | Device info: 1 = `01 01`, 2 and 3 = calibration blocks, 4 = 12 unknown bytes, 5 = serial number (ASCII) | confirmed (meaning of 1–4 unconfirmed) |
| `06` | `00` | type 03: `[00][u32]` | Step counter | confirmed (other sub-values untested) |
| `07` | 5 bytes | status | Accepts only five zero bytes, anything else is `03`; no flash change seen | unknown |
| `08` | none | type 04: 1 byte (`00`) | Unknown; with a 1-byte payload it answers `05` | unknown |
| `09` | offset u32, size u32 | type 05: `[offset][size][data]` | Reads the application section (the Pokémon stored by the game: data and a UTF-16 nickname) | confirmed |
| `0a` | offset u32, size u32, data | status | Writes the application section | size 0 tested only |
| `0b` | address u32, size u32 | type 06: `[address][size][data]` | Reads raw flash; up to 232 bytes per read worked on Windows; `03` at `0x400000` and above | confirmed |
| `0c` | u32 | type 07: echoes `value & 0x0F` | A 4-bit mask; while non-zero, activities had no visible effect. **Keep it at 0** (`0c 04 00 00 00 00 00`) | partly confirmed |
| `0d` | activity u16 | type 08: `[u16 activity][u8][u32 counter]` | Per-activity counter (we got 168 and 20): probably a play log | unconfirmed |
| `0e` | activity u16 | status | Probably resets that counter | unconfirmed |
| `0f` | any | `01` | Stub in this firmware | from code |
| `10` | none | type 09: u16 | Returns 18 on our ball: probably the database version | unconfirmed |
| `81` | none | type 81: u32 | Returns 30 | unknown |
| `83` | sub-command (2–6) + parameters | status | Five sub-commands, each with its own fixed payload length (5, 13, 21, 25 or 31 bytes); they write configuration values. Anything else is `03` | from code, untested |
| `84` | index u8 | type 82: `[index][u16]` | Reads a u16 table stored at flash `0x53198` | confirmed |
| `85` | index u8, value u16 | status | Writes that table. Original values on our ball: `0, 1, 0x10, 0x11, 0x12, 0x13, 0x14, 0x15, 0x20, ffff, 0x22, 0x30`. Probably event → activity (`0x10`, `0x11`, `0x12…` are the confirm sound, the healing jingle and the Pokémon cries) | write confirmed, meaning unconfirmed |
| `86` | 1 or 2 | type 83: `[arg][arg]` | Setting it to 2 put the ball in a pairing-like LED state; 1 brought it back. **Keep it at 1** | partly confirmed |
| `87` | address u32, size u32, data | status | **Writes flash** (payload up to 0x1FC bytes, so 500 data bytes), only inside the database partition (from `0x54000`), address + size below the flash size | confirmed |
| `88` | address u32, size u32 | type 84: `[address][size][crc32]` | Standard zlib CRC32 of a flash range (address + size must stay below 4 MB) | confirmed |
| `89` | address u32, size u32 | status | **Erases flash** in the database partition | from code, untested |

Every other op from `00` to `ff` answers `01` (unknown).

### Risky commands

- `87` and `89` write and erase flash. They are limited to the database partition, which keeps the firmware safe, but
  a wrong erase can still wipe the activities, LED patterns or sounds of the ball. Dump the area first (see
  [Safety](Safety)).
- `0a` writes the stored Pokémon. `85` and `83` change settings.
- `0c` and `86` can leave the ball looking dead (no effects, or stuck in a pairing animation) until you set them
  back to 0 and 1.
