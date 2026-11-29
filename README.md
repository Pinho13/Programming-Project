# Programming-Project

This project is essentially an image mapulation software.

![Grade](https://img.shields.io/badge/Grade-20%2F20-1E90FF?style=for-the-badge&labelColor=21262d)
![Course](https://img.shields.io/badge/Course-P-1E90FF?style=for-the-badge&labelColor=21262d)
![Year](https://img.shields.io/badge/Year-2024%2F25-1E90FF?style=for-the-badge&labelColor=21262d)

Images are edited with **scrims**: small scripts of commands that open or create an image, transform it step by step and save the result.

![A scrim running step by step](docs/media/pipeline.gif)

## Commands

![Results of the image commands on the same picture](docs/media/operations.png)

![Replacing colours, filling a rectangle and adding another image](docs/media/compose.png)

| Command | What it does |
|---|---|
| `open <file>` / `blank <w> <h> <r> <g> <b>` | Load a PNG or start from a blank image |
| `save <file>` | Write the current image to a PNG |
| `invert`, `to_gray_scale` | Invert colours or convert to grey |
| `replace <r1> <g1> <b1> <r2> <g2> <b2>` | Swap one colour for another |
| `fill <x> <y> <w> <h> <r> <g> <b>` | Fill a rectangle with a colour |
| `h_mirror`, `v_mirror` | Mirror horizontally or vertically |
| `add <file> <r> <g> <b> <x> <y>` | Paste another image, treating one colour as transparent |
| `crop <x> <y> <w> <h>`, `resize`, `scaleup <x> <y>` | Crop, resize or scale up |
| `rotate_left`, `rotate_right` | Rotate 90 degrees |
| `move <x> <y>`, `slide <x> <y>` | Shift the image (slide wraps around the edges) |
| `chain <scrim> ... end` | Run other scrims as part of this one |

## Build and run

```sh
mkdir build && cd build
cmake .. && make
cd ..
./build/runscrim scrims/chain1.scrim   # run one or more scrims
./build/tester                         # run all 70 tests against the expected images
```

![All 70 tests passing](docs/media/tests.gif)

**Group members:**
  * João Morete
  * Rafael Silva
  * Tomás Silva

