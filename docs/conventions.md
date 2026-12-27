# Conventions

Rules for films in this repository. They follow the engine's [style guide](../engine/docs/style.md) and [Blood's own](https://github.com/anomalyco/blood/blob/v0.0.23/docs/style.md).

## A film is a pure function of time

The engine may ask for any frame, in any order, more than once. The same time must always give the same picture.

| Do | Avoid |
|---|---|
| Measure text, build meshes and synthesize sound once, in `film()` | Doing that work in `draw()` |
| Compute every position from `sample.t_ns` | Counters or state carried between frames |
| Seed all variation | Wall clock or unseeded randomness |

## Order of `film.blood`

Keep the sections of the template in this order, so any film can be read the same way:

**Copy** (words) → **Look** (colors, sizes) → **Timing** (beats) → **Controls** → **Picture** (`draw`) → **Film** (assembly, sound, `main`)

- One file per film. Films cannot import each other: what two films need goes in `series/`.
- When `draw()` gets long, extract one `priv fn` per thing on screen, such as `draw_chart`.
- Name a number when it carries meaning or appears twice.

## Blood

| Topic | Rule |
|---|---|
| Visibility | Write `priv` or `pub` on every item. In a film only `main` needs `pub` |
| Bindings | `let`; mark mutation at the call with `mut x` and ownership transfer with `move x` |
| Punctuation | No trailing `;` |
| Defaults | Set only what differs: `CanvasSpec { shutter_samples: ..., ..CanvasSpec.hd1080p60() }` |
| Missing values | `Option<T>`, never `0` or `-1` as a marker |
| Errors | Propagate with `?`; handle them once, in `run()` |
| `@derive(Copy)` | Only for small structs, 64 bytes at most |
| Units | Put them in the name: `_pt`, `_px`, `_ns`, `_ms`, `_db`, `_hz` |
| Comments | `///` states a contract; `//` explains why. Skip what the code already says |

## Shared cast

- A character is a struct with its pose as fields and a `draw` that keeps no state. Episodes set the pose; `series/` knows how to draw it.
- Draw back to front: parts stack in the order they are drawn.
- A frame holds 4,096 triangles, and shapes beyond that disappear. `./studio check` reports them as `dropped_shapes`. The whole cast in a wide shot may use three quarters; the set gets the rest.
- Do not lower the detail of a face to save triangles. Remove what nobody sees first.

## Controls

If you expect to change a value twice, bind it in `controls()` with a range and a help text. Use `snake_case` names. Try values with `--set`, then save the chosen ones in `look.json`.

## Motion

| Movement | Use |
|---|---|
| Something arrives | `Ease.snap()` or `spring_snappy()` |
| Travel between two rests, camera moves | `Ease.whip()` or `spring_camera()` |
| Something leaves | `Ease.exit()` |
| Opacity, color, light | `ramp`, `smoother` |

- Never use `Smoothstep` or `smoother` for position, scale or camera: the move floats.
- Put picture and sound cues on one `BeatGrid`. Compute each cue from its beat index.
- Declare hard cuts in `Scene.cuts`.
- Fade or move a group as one layer, not item by item.

## Picture and sound

- The canvas is 960 x 540 points, which renders as 1920 x 1080 pixels.
- Contrast: at least 4.5 for text under 24 pt, 3.0 for larger text. `check` enforces it.
- Flashes: aim for two or fewer per second, never more than three.
- Silence stays silent. Do not add room tone or hiss, and master the mix once.

## Assets

Films run from inside `engine/`, so paths start one level up:

- `"../films/<name>/assets/logo.png"` for media one film uses
- `"../assets/images/logo.png"` for shared media

Keep large footage in `assets/footage/`, which git ignores. Generated files go to `target/` from code and to `out/` from `./studio`.
