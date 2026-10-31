# Custom activities

This page creates a new activity that lights the ball pink, using only BLE writes. It worked on our ball on the first
try once the layout below was right. Read [Safety](Safety) first and keep a dump of `0x054000`–`0x060000`.

All frames are written to `…e7` (write without response). Wait for each reply on `…e8` before sending the next one
(see [Command Protocol](Command-Protocol)).

## 1. Pick free entries

Choose an activity index and an LED pattern index whose state byte is `ff` and whose record is all `ff`. We used
activity 40 and LED pattern 50.

| Entry | State byte | Record |
|---|---|---|
| Activity 40 | `0x055000 + 40 = 0x055028` | `0x0551fc + 40 × 0x20 = 0x0556fc` |
| LED pattern 50 | `0x05917c + 50 = 0x0591ae` | `0x059378 + 50 × 0x80 = 0x05ac78` |

Check them with `0b` (read):

```
0b 08 00 78 ac 05 00 10 00 00 00      16 bytes at 0x05ac78: must be ff
0b 08 00 a0 91 05 00 10 00 00 00      LED state bytes 0x0591a0..af
0b 08 00 20 50 05 00 10 00 00 00      activity state bytes 0x055020..2f
```

## 2. Write the LED pattern record

One step, pink (R 15, G 4, B 10) for 0.5 s, looping:

```
payload : 00 00 00 00  ef be ad de  00 00 07 01 1f 0a 4f 0a
frame   : 87 18 00  78 ac 05 00  10 00 00 00  00 00 00 00 ef be ad de 00 00 07 01 1f 0a 4f 0a
```

`87` = write, `18 00` = 24 payload bytes, `78 ac 05 00` = address `0x05ac78`, `10 00 00 00` = 16 data bytes.

## 3. Mark the LED pattern valid

```
87 09 00  ae 91 05 00  01 00 00 00  00
```

## 4. Write the activity record

LED pattern 50 (`32 00`), no wave (the `ff ff ff` that follow are left unwritten):

```
payload : 00 00 00 00  ef be ad de  00 32 00
frame   : 87 13 00  fc 56 05 00  0b 00 00 00  00 00 00 00 ef be ad de 00 32 00
```

(We actually sent it in two parts, `87 0f 00 00 57 05 00 07 00 00 00 ef be ad de 00 32 00` then
`87 0c 00 fc 56 05 00 04 00 00 00 00 00 00 00`; the result in flash is the same.)

## 5. Mark the activity valid

```
87 09 00  28 50 05 00  01 00 00 00  00
```

## 6. Check and play

Read the records back with `0b` (or compare `88` CRCs with your dump), then:

```
03 02 00 28 00      play activity 40
```

The ball turns pink. The pattern loops (`repeat` = `1f`) until another activity plays; any activity with an LED
pattern stops it.

> **Avoid endless loops in practice.** A ball that is playing an activity never goes to sleep, even after the
> host disconnects or disappears: with a `1f` pattern left running, the ball stays lit until its battery runs out.
> Use a finite repeat count (we use `14`, 20 repeats) and have the host replay the pattern while it is connected.
> The ball's own activity 3 (light vibration) also starts an endless LED loop (pattern 10); activity 13 gives the
> same vibration with no light.

## Pitfalls we hit

- **State byte missing.** The ball accepts `03` with status `00` and does nothing. Both the state byte and the record
  are needed.
- **Wrong table base.** We first guessed the LED table from stored patterns and were off by 10 entries (`0x058e78`
  instead of `0x059378`), so our first pink pattern landed in slot 40 while the activity pointed to slot 50. Take the
  bases from the descriptor table ([Flash Layout](Flash-Layout)).
- **Commit word position.** `00 00 00 00` comes *before* `ef be ad de`, at the start of the record. We first wrote it
  at the end, which only marked the next (empty) slot.
- **Flash only clears bits.** `87` does not erase: a byte can go from `ff` to anything, but a `0` bit can never go
  back to `1`. A slot you have written to cannot be fixed by writing again. Our failed tries left LED slots 40, 41
  and activity 41 dirty; we simply avoid them. To reuse such a slot you must erase its 4 KB sector with `89`
  (untested), which also wipes the neighbouring entries: read the whole sector first and write it back.
- **Busy ball.** A command sent while another one is being handled is dropped. A play sent while an activity runs
  may be ignored.
- **0c and 86.** If nothing lights up any more, send `0c 04 00 00 00 00 00` and `86 01 00 01`.

## Custom vibrations

Confirmed on the ball: three hand-made vibrations (a short tap, a double tap, a long buzz), then nine combined
light-and-vibration effects for a game.

### What a vibration is

The ball has no separate vibration entry: an activity references a **wave**, and the wave drives the actuator. We
read the waves of the ball's own vibration-only activities (12, 13, 14: wave set 0, entries 0 to 2) and decoded them
(`soundfile` reads MS ADPCM). All of them are a **200 Hz sine**, the resonance of the actuator, shaped by an envelope:

| Wave (set 0) | Length | Envelope (RMS per 50 ms) |
|---|---|---|
| 0 | 0.25 s | 0.06 0.29 0.31 0.09 |
| 1 | 0.38 s | 0.14 0.30 0.12 0.42 0.43 0.21 (two bumps: activity 3, "light vibration") |
| 2 | 0.38 s | 0.17 0.31 0.32 0.32 0.31 0.31 0.15 (flat) |

So a custom vibration is a 200 Hz sine with the envelope you want, and no audible sound.

### Wave format

Standard RIFF/WAVE, written at the very start of the wave slot (no `00000000 DEADBEEF` header, unlike activities and
LED patterns): `fmt ` chunk of 50 bytes, MS ADPCM (format 2), mono, 8000 Hz, 4096 bytes/s, block align 256, 4 bits,
500 samples per block, the 7 standard coefficients; then `fact` (sample count) and `data`. A set 0 slot is 0x2000
bytes, so about 1.9 s at most.

We encode with `soundfile` (`subtype='MS_ADPCM'`, same block size at 8 kHz mono), then rebuild the header exactly
like the ball's (RIFF, fmt, fact, data) and keep libsndfile's `data` chunk:

```python
import io, struct, numpy as np, soundfile as sf
SR = 8000
def tone(segments):                       # [(seconds, amplitude 0..1)], 200 Hz, 5 ms ramps
    out = []
    for d, a in segments:
        n = int(d * SR); e = np.full(n, float(a)); r = min(40, n // 2)
        if a and r: e[:r] *= np.linspace(0, 1, r); e[-r:] *= np.linspace(1, 0, r)
        out.append(e * np.sin(2 * np.pi * 200 * np.arange(n) / SR))
    return np.concatenate(out)

x = tone([(0.07, 0.9), (0.09, 0), (0.07, 0.9), (0.02, 0)])     # double tap
b = io.BytesIO(); sf.write(b, x.astype(np.float32), SR, format='WAV', subtype='MS_ADPCM'); w = b.getvalue()
i = w.find(b'fmt '); fmt = w[i:i + 8 + struct.unpack_from('<I', w, i + 4)[0]]
j = w.find(b'data'); data = w[j + 8:j + 8 + struct.unpack_from('<I', w, j + 4)[0]]
wav = (b'RIFF' + struct.pack('<I', 4 + len(fmt) + 12 + 8 + len(data)) + b'WAVE' + fmt
       + b'fact' + struct.pack('<II', 4, len(x)) + b'data' + struct.pack('<I', len(data)) + data)
```

### Writing a wave

1. **Find a free, blank slot.** A free entry has status `ff` (set 0 status bytes at 0x69178). It must also be blank:
   on our ball, entries 18, 23 and 35 had status `ff` but still held old data. Check with `88` on the whole slot
   (0x691a0 + 0x2000 n, 0x2000 bytes): it must equal the CRC32 of 0x2000 bytes of `ff` (`35 34 29 b4`). Do not erase
   a wave slot to clean it: wave slots are not aligned on 4 KB sectors, so erasing one also hits its neighbours.
2. **Write the WAV** with `87` in chunks (we use 200 data bytes per frame), then check the CRC of the written range
   with `88` against `zlib.crc32(wav)`.
3. **Set the status byte** (0x69178 + n) to `00`.
4. **Write an activity** pointing to it: `00 | LED u16 (ffff: none) | wave u16 | set u8`, plus its status byte, as for
   the pink LED above. Example, double tap in wave slot 25, activity 43, no light:

```
87 0e 00  5c 57 05 00  06 00 00 00  00 00 00 00 ef be ad de 00 ff ff 19 00 00     (record 0x5575c)
87 09 00  2b 50 05 00  01 00 00 00  00                                           (status 0x5502b)
03 02 00  2b 00                                                                  (play 43)
```

### Light plus vibration: game effects

[`pbp_effets.py`](https://github.com/Nerobeus/pokeball-plus-re/blob/main/pbp_effets.py) builds a full set for a game and writes it through the bench (`essais` command). One
activity per event combines a LED pattern and a vibration, so the game sends a single `03` command per event:

| Activity | Event | LED pattern | Wave (set 0) |
|---|---|---|---|
| 70 | confirm | 60: white flash | 24: short tap |
| 71 | hit taken | 61: two red flashes | 25: double tap |
| 72 | party member down | 62: red fading out | 26: long |
| 73 | vehicle crash | 63: orange fading out | 26: long |
| 74 | battle start | 64: red and purple | 25: double tap |
| 75 | victory | 65: gold and green | 24: short tap |
| 76 | heal | 66: green glow | none |
| 77 | level up | 2: the ball's own rainbow | 24: short tap |
| 78 | defeat | 67: slow dark red | 26: long |
| 79 | hit landed on the enemy | none | 24: short tap |
| 100 | ambient light (between effects) | 68: interface cyan `0x22E4FF`, 0.5 s × 20 (rep `14`) | none |
| 101 | light off (played before the watch releases the ball) | 69: black, once | none |

The status bytes of the activities are written last, so an activity only becomes valid once complete. The game
(an ESP32-S3 watch) reads the status bytes of activities 70 to 101 at connection with one `0b` read of 0x55046,
32 bytes (a 43-byte reply: the watch exchanges the MTU first; without it, notifications stop at 20 bytes). If 70 to
79, 100 and 101 are not all `00` (another ball), it falls back to the ball's activity 13 (light vibration, no LED).

An LED pattern stays on until it ends or another activity with an LED pattern plays; an activity without an LED
pattern (79: vibration only) leaves it on. The ambient light lasts 10 s: the watch replays it once each effect is
over and every 8 s (at most one command per 0.4 s, since the ball drops a command that arrives while it is busy),
and plays activity 101 before it disconnects. If the watch crashes or leaves, the light goes off within 10 s and
the ball can sleep. A first version used an endless loop (`1f`): the ball never went to sleep.
