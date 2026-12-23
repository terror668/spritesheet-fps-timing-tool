# spritesheet-fps-timing-tool

A single-file, dependency-free converter for 2D animation timing: it turns a target frame rate or a list of per-frame durations into GIF centisecond delays with cumulative rounding, shows the loop drift, previews the target and the GIF-quantized timing side by side, and exports Phaser 3 and Godot 4 code.

**Live demo:** https://terror668.github.io/spritesheet-fps-timing-tool/

Everything runs in the browser (`index.html` has inline CSS and JS, no build step, no network requests, no fonts to download).

## Inputs

| Field | Meaning |
| --- | --- |
| Target FPS | Frame rate in frames per second, decimals allowed (uniform mode) |
| Frame count | Number of frames in the loop (uniform mode) |
| Per-frame durations | Comma-separated list of frame times in ms (per-frame mode) |
| Loop animation | Loop forever (Phaser `repeat: -1`, Godot `set_animation_loop(true)`) or play once |

Presets for 12 fps × 8 frames, 30 fps × 12, 60 fps × 60 and a 100, 100, 150, 50 ms list. The preview speed only scales the preview clock.

## Formulas

- ms per frame `= 1000 / fps` (uniform mode), or the values from the list
- GIF delays in centiseconds by cumulative rounding: `cum_i = round(i·ms/10)`, `delay_i = cum_i − cum_{i−1}` (for a per-frame list, `cum_i` is the rounded running sum). The error cannot build up inside a loop: 12 fps × 8 frames gives `8, 9, 8, 8, 9, 8, 8, 9` cs = 670 ms against a 666.67 ms target.
- Drift per loop `= GIF loop ms − target loop ms`, also as a percentage
- Loops until the drift reaches one frame `= ceil(mean target frame ms / |drift|)`; `never` when the GIF loop is exact
- Effective GIF frame rate `= frames · 1000 / GIF loop ms`

## Engine exports

Both exports use the GIF-quantized frame times (delay × 10 ms), so the in-engine animation matches the exported GIF.

**Phaser 3** — when every GIF delay is equal, one `frameRate` (= `100 / delay_cs`) reproduces the timing. Otherwise the snippet uses `frames: [{ key, frame, duration }]` with `duration` in ms per frame. In Phaser's `Animation.js`, a frame's `duration` is used as that frame's tick instead of the `frameRate`-derived one as long as the sprite plays at the animation's own frame rate; passing a different `frameRate` or a total `duration` to `sprite.play()` makes Phaser fall back to the uniform tick (`getNextTick`). `repeat: -1` loops forever, `repeat: 0` plays once.

**Godot 4** — `SpriteFrames` stores a per-animation speed in fps and a per-frame `duration` multiplier; `AnimatedSprite2D` advances a frame at `animation_speed / duration`, so a frame shows for `duration / speed` seconds (durations are clamped to a minimum of 0.01). The export picks a tick = gcd of all quantized ms values, sets `set_animation_speed(anim, 1000 / tick)` and `add_frame(anim, texture, ms_i / tick)`. Example: `100, 100, 150, 50` ms → tick 50 ms, speed 20 fps, durations `2, 2, 3, 1`. `AnimatedSprite2D.speed_scale` multiplies the whole animation on top.

## Warnings

- any GIF delay under 2 cs: browsers and many GIF viewers re-time delays that short (commonly to about 2 cs or slower)
- a 0 cs delay: players substitute their own minimum, commonly around 10 cs
- target above 50 fps (uniform mode) or a frame shorter than 20 ms (list mode)
- delays that vary by 2 cs or more inside the loop
- looping drift of 1 % or more per loop

## Limits

- Frame count and the per-frame list are limited to 600 frames; FPS above 1000 and durations under 1 ms are rejected.
- The tool computes the numbers a GIF file will contain. How a given player actually re-times very short delays varies; nothing here measures a player.
- Engine snippets are plain text to paste and adapt (texture keys, frame names and node paths are examples).

## Related tools

- [Sprite Sheet to GIF](https://spritesheetgen.com/sprite-sheet-to-gif/) turns a sprite sheet row into a looping transparent GIF so you can check the centisecond delays in a real player.
- [GIF to Sprite Sheet](https://spritesheetgen.com/gif-to-sprite-sheet/) unpacks an existing GIF into a sprite sheet.
- [Godot 4 Sprite Sheet Workflow](https://spritesheetgen.com/guides/godot-4-sprite-sheet-workflow/) shows how to import a sheet into an AnimatedSprite2D and play it from GDScript.

This page was built by the maker of SpriteSheetGen — I'm Terry Long.

## License

[MIT](LICENSE) © 2026 Terry Long
