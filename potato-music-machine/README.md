# PotaTones Music Machine

Seven potatoes are wired as touch pads to an ESP32 Feather. Touching a potato plays one of Therese's pad chords. This is Therese's part of Music Machine, Moon to Moon.

**Live prototype:** https://theresejean.github.io/potato-music-machine/

The live prototype is an interactive 3D model of the controller. You can explode it, see CAD views, cut it in half, show the base and wiring only, and play the potatoes with the real sounds in **Play mode**. Play mode needs no board or software: it runs in the browser on desktop and mobile.

## What's in this folder

| Path | What it is |
|---|---|
| `index.html` | The web prototype (3D model + Play mode). Loads three.js from a CDN. |
| `base.json`, `sheet.json` | Enclosure base and mesh-sheet geometry, converted from the STL models. |
| `therese_sketch/` | The Processing sketch: `therese_sketch.pde` (Therese's sounds), plus the shared `board.pde`, `look.pde`, `sound.pde` tabs. |
| `therese_sketch/data/` | The sound files. The chord loops `ch1`–`ch4` (analog + digital) and `end1`–`end3` (digital) are used by both the sketch and the web prototype. `kick`, `snare`, `hat`, `clap` are kept with the sketch. |
| `therese_board_potatoes/` | Arduino code for the Adafruit HUZZAH32 (ESP32 Feather). It reads 7 potatoes as touch pads and sends `touch1`… / `touch1_up` over USB serial. |

## Potato → sound

| Potato | Board pin | Clip | Chord |
|---|---|---|---|
| 1 | 14 | ch1 | G C |
| 2 | 32 | ch2 | G D |
| 3 | 15 | ch3 | G C E♭ |
| 4 | 33 | ch4 | G B♭ D |
| 5 | 27 | end1 | End: G B D |
| 6 | 12 | end2 | End: F A C |
| 7 | 4 (A5) | end3 | End: G B D F |

Every potato plays in HOLD mode: the chord loops while you touch the potato. **M** switches analog/digital. The end chords have digital recordings only; in analog mode they use the sketch's synthesized "strings" sound.

## Running the real machine
1. Open `therese_board_potatoes/therese_board_potatoes.ino` in the Arduino IDE, choose the Adafruit ESP32 Feather board, and upload it. Keep your hands off the potatoes for the first second after the board starts.
2. Open `therese_sketch/therese_sketch.pde` in Processing. Install the **Sound** library if it isn't already, then press Run. The sketch finds the board by itself.

## Embed the prototype on another site
```html
<iframe src="https://theresejean.github.io/potato-music-machine/"
  title="PotaTones Music Machine"
  style="width:100%;height:820px;border:0;border-radius:12px"
  allow="autoplay; fullscreen" loading="lazy"></iframe>
```

Sound recordings by Sandi.
