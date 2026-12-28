# Bloodshot Studio

Videos written in code with [Bloodshot](https://github.com/anomalyco/bloodshot). Each film is one folder in `films/`; `./studio` checks, previews and renders it.

## Quick path

```sh
./studio setup                # once: installs the Blood compiler inside engine/ and its skill for coding agents
./studio new product_launch   # creates films/product_launch/
./studio check product_launch # verifies every frame on the CPU; expect CLEAN
./studio preview product_launch
./studio render product_launch # writes out/product_launch/product_launch.mp4
```

The Homebrew `bloodshot` command is the viewer and media toolkit. It has no compiler, so films need the source engine that `setup` prepares.

## Layout

| Path | Holds | Edit it? |
|---|---|---|
| `films/<name>/brief.md` | Message and storyboard, one row per beat | First |
| `films/<name>/film.blood` | The film | Yes |
| `films/<name>/look.json` | Control values that override the film's defaults | Yes, no rebuild needed |
| `films/<name>/assets/` | Media only this film uses | Yes |
| `assets/` | Fonts, images and audio shared by several films | Yes |
| `series/` | Characters and drawing tools shared by every film | Yes; it changes every episode |
| `templates/` | What `./studio new` copies | When your starting point changes |
| `engine/` | Bloodshot, pinned to v0.1.1 as a git submodule | Never |
| `out/` | Stills, drafts and final renders | Generated, not in git |

## Working on a film

Go from cheap to expensive, and only move on when the current step looks right.

1. **Brief.** Fill in the storyboard. Every beat needs a reason to exist.
2. **Check.** `./studio check <film>` finds overlaps, pops, low contrast and loudness problems.
3. **Stills.** `./studio beats <film>` renders each beat. Fix the composition here.
4. **Tune.** Try a value with `./studio still <film> f90 --set accent=#4cc9f0`, then keep it in `look.json`:
   `{"accent": "#4cc9f0", "title_in": "600ms"}`
5. **Motion.** `./studio preview <film>` or `./studio draft <film>`.
6. **Final.** `./studio render <film>`, then watch and listen to the whole file.

Run `./studio help` for every command. Extra flags go straight to the engine.

## The cast

Characters live once in `series/` and any film can use them. Each one is built once per film and posed on every frame; a pose is plain data:

```
let fran = bloodshot.cast.Fran.build(mut g)?   // in film()
fran.show(mut stage.scene3d, bloodshot.cast.FranPose { turn: 0.7, lips: bloodshot.cast.Lips.Grin })   // in draw()
```

`./studio beats fran_3d` shows him from every side.

He moves with the curves and the walk of `series/fran_moves.blood`. Each one is a function of time, and its result is a pose the film can change:

```
let walk = bloodshot.cast.Walk { steps: 10 }
let pose = walk.pose(start, heading, seconds * 3.2)   // 3.2 steps per second
fran.show(mut stage.scene3d, bloodshot.cast.FranPose { lids: bloodshot.cast.blink(seconds, 1.6), ..pose })
```

`films/fran_acts` is the example: he walks in, searches, jumps and says hello.

The lion works the same way. His mane trails behind his head, so he also needs the poses of a moment ago:

```
let lag = bloodshot.cast.MANE_LAG_S
lion.show(mut stage.scene3d, pose_at(seconds), [pose_at(seconds - lag[0]), pose_at(seconds - lag[1])])
```

`films/lion_3d` shows him on the savanna at sunset, where he roars: `jaw`, `frown` and `puff` in his pose.

`Roar` in `series/lion_moves.blood` adds a roar to any pose of the lion, and `bloodshot.cast.Frog` is the offended frog of the jungle.

After changing a character, run `./studio test` and look at the film that shows them: `./studio beats fran_3d` and `fran_acts` for Fran, `lion_3d` for the lion.

## The sets

Places live in `series/` too, and work like the cast: `build` once, then `show` and `light` on every frame. The jungle and the savanna also have a `dome`, the sky for `Trace3D`.

| Set | Review it with | What the film controls |
|---|---|---|
| `bloodshot.cast.Jungle` | `./studio beats jungle` | `open` moves the leaves in front of the camera: 0 frames the path, 1 clears it, -1 covers the picture |
| `bloodshot.cast.Savanna` | `./studio beats savanna` | `wind` leans the grass; `ROCK_TOP` is where the lion sits |
| `bloodshot.cast.SoundMap` | `./studio beats sound_map` | `since`, the seconds after the roar: the wave crosses 8 km at 343 m/s |

## Learn more

- [Conventions](docs/conventions.md): how to write Blood and organize a film here
- [First film guide](engine/skills/bloodshot/references/first-film.md) and [filmmaking guide](engine/skills/bloodshot/SKILL.md)
- Working examples: `./studio new relay --from copper_relay` (2D and sound), `./studio new cup --from celadon` (3D)
- Search the API: `./studio engine catalog "TextReveal" --limit 3`
- [Neovim support](https://github.com/anomalyco/blood/blob/v0.0.23/editors/nvim/README.md) for `.blood` files

## Upgrading the engine

Bloodshot has no backward compatibility before 1.0, so upgrade on purpose and in its own commit:

```sh
git -C engine fetch --tags && git -C engine checkout <tag>
./studio setup
./studio check <film>   # for each film
```
