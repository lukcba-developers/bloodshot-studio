# Bloodshot Studio

Code-first videos in Blood, compiled by the Bloodshot engine pinned in `engine/`.

- Use `./studio` from the repository root (`./studio help`). When the `bloodshot` skill says `./scripts/bloodshot <args>`, run `./studio engine <args>`.
- Characters shared by all films live in `series/`. After changing one, run `./studio test` and look at the stills of the film that shows them: `./studio beats fran_3d`, `fran_acts` or `lion_3d`.
- Films live in `films/<name>/film.blood`. Never edit `engine/`: `./studio` overwrites the film copies it places there.
- Read `docs/conventions.md` before writing Blood, and the film's `brief.md` before changing a film.
- Confirm an API before using it: `./studio engine catalog "<name>" --limit 3 --json`, or read `engine/src`. Blood is new, so do not write it from memory: load the `blood` skill for the language and `bloodshot` for the engine. If `blood` is missing, run `./studio setup`.
- A film change is done when `./studio check <film>` prints CLEAN and you have looked at `./studio beats <film>`. Fix the scene, not the thresholds.
