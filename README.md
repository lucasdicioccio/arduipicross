# arduipicross

Picross (nonogram) for an Arduino Uno clone with a 2.4" MCUFRIEND ILI9341
touch shield (240x320, resistive touch).

## Layout

| Path | What |
|---|---|
| `picross/picross.ino` | The game |
| `picross/puzzles.h` | Generated puzzle data, do not edit |
| `tools/puzzles.txt` | Puzzles as ASCII art: edit this |
| `tools/gen.py` | Builds `puzzles.h` and checks each puzzle is solvable by logic alone |
| `diag/diag.ino` | Hardware diagnostic: touch pins, LCD ID, raw touch readings |
| `tools/snap.sh` | Takes a webcam photo of the screen |
| `flash.sh` | Builds and uploads to the board |

## Flashing

```sh
./flash.sh          # regenerate puzzles, compile and upload the game
./flash.sh diag     # upload the diagnostic sketch instead
PORT=/dev/ttyUSB0 ./flash.sh   # force a port
```

The script uses `arduino-cli` from `PATH`, or `$ARDUINO_CLI`, or the copy in
`~/extras/installs`. It needs the `MCUFRIEND_kbv` and `Adafruit TouchScreen`
libraries:

```sh
arduino-cli lib install "Adafruit TouchScreen"
```

The CH340 port moves between `/dev/ttyUSB0` and `/dev/ttyUSB1` when the
board reconnects, so the script uses whichever one is present.

## Playing

- Tap a tile in the menu to open a puzzle.
- **FILL / MARK** (bottom left) switches between filling cells and marking
  them with an X.
- Drag along a row or column to paint several cells at once.
- A clue turns grey when its line matches.
- Solved puzzles show as thumbnails in the menu. They are saved in EEPROM.

## Adding puzzles

Add a block to `tools/puzzles.txt`: a `= Name` line (11 characters at most),
then 5 or 10 rows of `#` (filled) and `.` (empty). Then run `./flash.sh`. If a
puzzle has more than one solution or needs guessing, `gen.py` prints
`NOT LINE-SOLVABLE` and the flash stops.

## Touch calibration

Resistive panels differ from board to board. Calibrate if taps land on the
wrong cell, or if touches are missed or appear where you didn't touch.

### 1. Find the touch pins

```sh
./flash.sh diag
```

Open the serial monitor at 115200 baud:

```sh
arduino-cli monitor -p /dev/ttyUSB0 -c baudrate=115200
```

The first lines look like this:

```
TOUCHPINS ok=1 XP=8 XM=A2 YP=A3 YM=9
LCD ID=0x9341
SIZE 240x320
```

Copy the pins into `picross/picross.ino`:

```cpp
const int XP = 8, XM = A2, YP = A3, YM = 9;
```

If `ok=0`, detection failed. Check that the shield is seated properly.

### 2. Measure the raw range

With `diag` still running, press firmly into each corner of the screen:
top-left, top-right, bottom-right, bottom-left. The top is the edge with the
red, green and blue bars. Each press prints a line:

```
T <rawX> <rawY> <pressure>
```

Take the **smallest** and **largest** raw X, and the smallest and largest raw
Y. The panel's active area ends a little before the glass edge, so extend each
value outward by about 15 px worth, roughly 40 raw units. Put the results in
`picross/picross.ino`:

```cpp
const int TS_LEFT = 168, TS_RT = 842, TS_TOP = 104, TS_BOT = 866;
```

Values measured on this board, 2026-12-10:

| Corner | raw X | raw Y |
|---|---|---|
| top-left | ~213 | ~124 |
| top-right | ~810 | ~170 |
| bottom-left | ~210 | ~855 |
| bottom-right | ~780 | ~790 |

Raw X increases left to right and raw Y increases top to bottom. If your panel
is mirrored, swap the pair: for example, put the larger raw X in `TS_LEFT`.
If X and Y are swapped (raw X changes when you move up and down), swap
`p.x` and `p.y` in `readTouch()`.

### 3. Pressure threshold

`MINPRESSURE` (default 200) filters out noise. If touches appear when you
aren't touching, raise it. If light taps are missed, lower it. Use the third
number in the `T` lines to see what your presses read.

### 4. Check

Run `./flash.sh` and open a 10x10 puzzle. Tap the four corner cells and the
centre cell. If one edge is consistently off by a cell, move the matching
`TS_*` value by about 30 raw units.

## Webcam check

`tools/snap.sh out.jpg [exposure]` captures one frame from `/dev/video0`. The
camera's auto exposure turns the backlit screen into a white rectangle, so the
script uses a manual exposure (default 60) and restores auto exposure
afterwards.
