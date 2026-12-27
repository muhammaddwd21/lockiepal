# Making a LockiePal skin

A skin is one folder with a `skin.ini` file, plus PNG images if you want them.

```
retro-wood/
  skin.ini
  body.png      (optional)
  overlay.png   (optional)
```

Put the folder in one of these places, then click **Reload** in the Settings window:
- the `skins` folder next to `LockiePal.exe`
- `%APPDATA%\LockiePal\skins` (where imported skins go)

To share or sell a skin, zip the folder. Buyers click **Import skin** and pick the .zip file.

## skin.ini keys

Every line is optional. Anything you leave out uses the Capsule Amber values.
Write colors as `#RRGGBB`, or `#AARRGGBB` for transparency.

| Key | What it sets | Example |
|---|---|---|
| `name`, `author` | skin name and maker | `Retro Wood`, `Daud` |
| `body` | body color | `#5F5E5A` |
| `bezel` | frame around the screen | `#2C2C2A` |
| `screen` | screen background | `#141413` |
| `dot_on`, `dot_off` | lit and unlit dots | `#EF9F27`, `#33250F` |
| `focus_on`, `focus_off` | dot colors during a Pomodoro focus session | `#E24B4A` |
| `break_on`, `break_off` | dot colors during a break | `#5DCAA5` |
| `button1` `button2` `button3` | left, middle and right buttons | `#D99A3A` |
| `knob`, `pointer` | knobs and their pointer line | `#2C2C2A` |
| `track` | status bar background | `#2C2C2A` |
| `dot_size` | dot size, 0.3 to 1 | `0.84` |
| `dot_round` | 0 = square, 0.5 = fully round | `0.33` |
| `glow` | dot glow, 0 to 1 | `0.7` |
| `corner` | body corner roundness, 4 to 78 | `34` |
| `body_image` | body image (replaces the `body` color) | `body.png` |
| `overlay_image` | image drawn on top of everything, e.g. glass glare | `overlay.png` |
| `frame` | `0` if body.png already includes the bezel and screen | `1` |

## Image size

The clock's design canvas is **348 x 156**. Make your PNGs in the same ratio, ideally at 2x (**696 x 312**) so they stay sharp at the Large size.

Key positions (in 348 x 156 units):
- bezel: x 8–340, y 8–120
- screen: x 13–335, y 13–115
- dot area: x 29–319, y 26–102
- buttons: centers at (35,137), (55,137), (75,137), radius 7
- knobs: centers at (286,137) and (314,137), radius 9
- status bar: x 98–258, y 133–141

The clock window keeps its capsule shape with the `corner` radius. Anything in the PNG outside that shape is cut off.

## Retro TV (CRT) screens

Add `screen_type = crt` and the screen turns into a little cathode-ray tube: big glowing type instead of dots,
a smooth animated Pal face, karaoke-style lyrics (the whole line, with the sung word lit), scanlines,
darker corners and a slow rolling band. The body, buttons and knobs stay the same.

| Key | What it sets | Example |
|---|---|---|
| `screen_type` | `crt` for a retro TV screen, `dots` (default) for the dot-matrix | `crt` |
| `dot_on` | phosphor color (the glow) | `#5CFF8A` |
| `dot_off` | dim color, used for the blinking colon | `#0C2A16` |
| `scanlines` | strength of the horizontal lines, 0 to 0.8 | `0.32` |
| `vignette` | how dark the tube corners get, 0 to 1 | `0.6` |
| `font` | font for the clock (installed on the PC) | `Bahnschrift` |
| `black_level` | how much the "black" tube glows dark grey, 0 = pure black, 1 = lightest | `0.75` |

`dot_size`, `dot_round` and `glow` are ignored on CRT screens.

## Pager-style LCD screens

`screen_type = lcd` shows the same smooth content as the TV screens (joined-pixel clock, smooth Pal face,
karaoke lyrics) on a flat LCD: no tube or rolling band, each lit shape casts a faint shadow on the backplane,
and the clock's unlit cells show through faintly. `scanlines` still works here.

| Key | What it sets | Example |
|---|---|---|
| `screen_rect` | where the screen sits, as x, y, width, height (348 x 156 units) | `21, 20, 236, 78` |
| `screen_radius` | corner roundness of the screen | `8` |
| `button_size` | width, height of rectangular keys drawn in body.png; the app only darkens a key while it is pressed | `19, 16` |
| `volume_keys` | x, y, width, height of an up/down rocker: top half = volume up, bottom half = volume down | `270, 19, 18, 82` |
| `click_image` | a picture sometimes shown on the screen when the clock is clicked (sized like `screen_rect`, at 2x) | `click.png` |
| `click_chance` | how often that picture shows instead of Pal, 0 to 1 | `0.35` |

`screen_rect` also moves the dot-matrix screen on normal skins. Colors with `#00000000` hide the app's own
buttons or knobs when body.png already draws them.
