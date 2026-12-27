# __title__

**Message:** the one thing a viewer should remember.
**Audience:** who watches it, and where.
**Format:** 1920x1080 at 60 fps, 4 s, with sound.

## Storyboard

Write one row per beat before opening `film.blood`. At 120 BPM a beat lasts 0.5 s.

| Beat | Time | On screen | Movement | Sound |
|---|---|---|---|---|
| 0 | 0.0 s | Empty ground | None | Silence |
| 1 | 0.5 s | Title and rule | Title rolls up, rule draws | Tick, 440 Hz |
| 3 | 1.5 s | Caption | Caption rolls up | Tick, 660 Hz |
| 8 | 4.0 s | End | Hold | Silence |

## Before rendering

- [ ] `./studio check __name__` prints CLEAN
- [ ] The stills from `./studio beats __name__` read without motion
- [ ] Each line stays up long enough to read (words / 3.5 seconds, at least 0.6 s)
- [ ] The story still makes sense on mute
