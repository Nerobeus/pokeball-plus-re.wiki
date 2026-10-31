# Tools

The scripts are at the root of the [repository](https://github.com/Nerobeus/pokeball-plus-re). Tested on Windows 10
with an Intel Bluetooth adapter. Their comments and log messages are in French.

Requirements: Python 3 with `bleak` (BLE); `numpy` and `soundfile` for `pbp_effets.py`; `capstone` for firmware work:

```
pip install -r requirements.txt
```

## pbp_inventaire.py

Scans for `Pokemon…`, connects, prints every service, characteristic (with properties and readable values) and
descriptor, then shows a few `…e6` input frames.

```
python pbp_inventaire.py
```

Press the top button of the ball when it says it is searching.

## pbp_banc.py

A bench that keeps the connection open, subscribes to `…e6` and `…e8`, logs every notification with a timestamp, and
executes commands appended to `pbp_cmd.txt` (in the script's folder, emptied at start). It reconnects by itself if the
ball drops the link.

```
python pbp_banc.py > pbp_banc.log
```

Then append lines to `pbp_cmd.txt`:

| Line | Effect |
|---|---|
| `w CHAR HEX…` | write without response; `CHAR` is a unique suffix of the characteristic UUID, e.g. `e7` |
| `wr CHAR HEX…` | write with response |
| `r CHAR` | read |
| `n CHAR` | subscribe |
| `p SECONDS` | pause |
| `essais FILE` | send each hex frame of `FILE` (one per line) to `…e7`, wait for its reply (two tries), log `ESSAI frame -> reply` |
| `copie OP START END SIZE FILE` | read flash with `0b` from `START` to `END` in `SIZE` chunks into `FILE` (hex numbers; waits for each reply, retries) |
| `sonde OP POS…` | read 16 bytes at each position |
| `suite START END HEX…` | each button press sends the next frame, `{i}` replaced by the counter (handy to browse activities by hand) |
| `q` | quit |

Example, play activity 3 then read the database header:

```
w e7 03 02 00 03 00
p 2
w e7 0b 08 00 00 40 05 00 10 00 00 00
```

Button changes are logged as `BOUTONS xx`; with `suite`, each press logs `APPUI -> n° i`.

## pbp_analyse.py

Matches each `…e8` reply of a bench log to the command that caused it (a reply comes about 1.2 s after its command)
and prints only the interesting ones (anything other than "bad length").

```
python pbp_analyse.py [first log line] [-p]
```

`-p` also lists the commands that got no reply.

## pbp_effets.py

Builds the custom game effects of [Custom Activities](Custom-Activities#custom-vibrations) and writes them as a frame
file for the bench's `essais` command: LED patterns 60 to 69, activities 70 to 79 (one per game event), 100 (ambient
cyan light, 10 s) and 101 (light off), and with `--vibrations` the three 200 Hz vibration waves (set 0, slots 24 to 26, also saved as WAV files).
Edit the tables at the top (`VIBRATIONS`, `MOTIFS`, `EFFETS`) to design your own.

```
python pbp_effets.py [--vibrations] [--activites 79,100] [frames.txt]
```

`--activites` writes only those activities and their LED patterns (to add to a ball that already has the others). The
flash can only be written on blank bytes: check every target slot with `88` first (its CRC must equal the CRC32 of the
same number of `ff` bytes), and pick other indices if a slot is not blank. Status bytes are written last, and the frame
file ends with a read of the status bytes of activities 70 to 101.

## Firmware analysis

There is no packaged script for this part: see the snippets in [Method](Method) (rebuilding the RAM image from tag
`0x0a` records, disassembling with capstone).
