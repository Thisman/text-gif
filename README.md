# text-gif

Fill the letters of a word with an animated GIF. The script uppercases the text, fits it to the source width and crops the white space above and below the letters.

![The word WOW filled with moving imagery on a white background](wow.gif)

## Make your first GIF

Run these commands from the repository root in a Python 3.11 environment.

```sh
python -m pip install Pillow==9.5.0
python main.py -t "HELLO" -s gifs/tunnel.gif
```

Open **`result.gif`**. The tunnel example produces 34 frames at 700 × 133 pixels. The animation loops indefinitely with a fixed delay of 100 ms per frame, even if the source uses different timings.

Use Pillow 9.5.0 for this version of [the mask renderer](text_mask.py). It calls `FreeTypeFont.getsize()`, which is absent in newer Pillow releases. Python includes `argparse`.

## Choose a font and output file

```sh
python main.py -t "GO" -s gifs/travel.gif -f fonts/Ultra-Regular.ttf -r go.gif
```

| Option | Value |
| --- | --- |
| `-t`, `--text` | Required. Use a short, nonempty word or phrase. |
| `-s`, `--source` | Required. Path to the source GIF. |
| `-f`, `--font` | Font file. Defaults to `fonts/Ultra-Regular.ttf`. |
| `-r`, `--result` | Output path. Defaults to `result.gif` in the working directory. |

[Browse all three sample GIFs](gifs/)
