# Method

How we went from "a BLE controller that only sends button frames" to writing our own activities, in one long session.
Nothing here needs special hardware: a PC with Bluetooth LE, Python, `bleak` and `capstone`.

## 1. Inventory from a PC

Our first inventory, made from an ESP32, missed several services. Running [`pbp_inventaire.py`](Tools) on Windows
listed everything, including the descriptors. The Report Reference descriptors (`0x2908`) were the key: `…e7` is an
output report and `…e8` an input report with the same ID, so `…e7` had to be a command channel and `…e8` its answers
([Hardware and GATT](Hardware-and-GATT)).

## 2. Use the replies as an oracle

We kept one connection open with a small bench ([`pbp_banc.py`](Tools)) that logs every notification and reads
commands from a text file, so that a person can hold the ball and watch it while the PC sends frames.

Every write to `…e7` got an answer on `…e8`, almost always `01 02 00 XX 02`, where `XX` echoed the first byte we sent.
That echo made each reply easy to attribute, and the last byte behaved like an error code. From there:

- **Sweep the first byte** (`00`–`ff`) with a fixed frame: every value gave the same error, so the problem was the
  rest of the frame.
- **Sweep the length** for a few commands: with 3-byte frames, some commands answered with a different code. That
  revealed the header `[op][length u16]`: our earlier frames had a length field of 0 and extra bytes, hence "bad
  length" for everything.
- **Re-sweep all commands with a valid empty frame**: code `01` for unknown commands, `02` for known commands that
  need a payload, and real answers for a few (`08`, `10`).
- **Sweep payload lengths per command** until the code changes from `02` to `00`, `03` or a data reply.
- **Notice that reply types follow the command order** (`06`→3, `08`→4, `09`→5, `0b`→6, `0d`→8, `10`→9): the missing
  type 7 told us `0c` was a read-like command before we had found its valid payload.

Pace the frames: replies come about 1.2 s later and a command sent too early is dropped, which at first looked like
random missing replies.

## 3. Find reads, then read everything

Reads are safe, so we looked for them first. `09` and `0b` take `[offset u32][size u32]`, which we found by trying a
few layouts of 8 bytes. `0b` turned out to read the raw flash from address 0, which starts with a Broadcom WICED
static section. From then on, every question about storage could be answered by reading.

## 4. A cheap way to see what a command changed

Command `88` returns the CRC32 of any flash range in one round trip. We recorded the CRC of all 64 KB blocks, sent a
candidate command, recorded them again and compared. When a block changed, we did the same with its 4 KB pages, then
read the page and diffed it with an earlier dump. This is how we found that `85` writes a u16 table at `0x53198`
(and how we restored the values we had overwritten).

## 5. Dump and rebuild the firmware

Reading `0x000000`–`0x050000` with `0b` (232 bytes per read, about an hour) gave both firmware banks. Bank A is a list
of `[tag][length u16][payload]` records; tag `0x0a` records are `[load address u32][code]`. Grouping them by
contiguous load address gives the RAM image:

```python
d = open('flash_0_50000.bin', 'rb').read()
img, p = {}, 0x4000
while p < 0x26000:
    tag, n = d[p], d[p + 1] | d[p + 2] << 8
    if tag == 0xff and n == 0xffff:
        break
    if tag == 0x0a:
        img[int.from_bytes(d[p + 3:p + 7], 'little')] = d[p + 7:p + 3 + n]
    p += 3 + n
# group contiguous addresses into regions, write each region to its own file
```

Do not stop at the first non-code record: the Nintendo application (`RAM 0x217a38`, 50 KB) comes after a long run of
configuration records. We missed it at first and spent a while in the Bluetooth stack code.

## 6. Disassemble and find the dispatcher

The code is ARM Thumb-2 (Cortex-M). With `capstone`:

```python
from capstone import Cs, CS_ARCH_ARM, CS_MODE_THUMB
md = Cs(CS_ARCH_ARM, CS_MODE_THUMB)
md.skipdata = True
code = open('app.bin', 'rb').read()
for i in md.disasm(code, 0x217a38):
    print(f'{i.address:08x}: {i.mnemonic} {i.op_str}')
```

Searching the listing for `cmp rN, #0x81` … `#0x89` landed on the dispatcher at `0x2190d6`: a binary tree of
compares on the command byte, one branch per handler. Reading the handlers gave the exact payload layouts. Two
surprises: `0f` is a stub that always answers `01`, and `83` was not a write but a configuration command whose first
byte must be 2 to 6 (all our zero-filled tries had failed on that). `87` (write), `89` (erase) and `88` (CRC) check
their address against entry 8 of a partition table.

## 7. Find the database layout

- The partition table (`RAM 0x223e8c`, 9 entries) gave the write window: entry 8 starts at `0x54000`.
- The play handler (`03`) calls a function that checks the activity index, then reads the record; following it led
  to a descriptor table at `RAM 0x2232a4` (one 0x24-byte entry per table: state bytes, records, stride, maximum).
- The record reader showed the LED index at record offset 9, which placed the `00000000` word at the *start* of a
  record, and the validity check showed the separate state byte.

See [Flash Layout](Flash-Layout) for the result.

## 8. Trial and error with eyes on the LED

The last part was done with someone holding the ball and reporting what it did: which activity vibrates, which colour
appears. Two things matter here: a looping pattern keeps its colour until another activity plays (we mistook a
leftover blue for the result of later commands), and a play sent while the ball is busy may be ignored. Play one
activity at a time and wait.

Our own mistakes on the way are listed in [Custom Activities](Custom-Activities#pitfalls-we-hit).
