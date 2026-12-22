# Changelog — Fizzwell Growth Engine

## 2.0.0-falconhub.1 — 2026-12-21
- Save export/import JSON (download + file/paste import, validated, reloads after import) for `fizzwell-run-v2` + `fizzwell-best`; export includes the seed
- Seed: stored (`fh2-seed-fizzwell`), displayed, exportable and settable; `Math.random` replaced pre-game with mulberry32 from seed + session counter (the map layout already had its own seeded RNG)
- Keyboard access: the adoption-map canvas is focusable (`tabindex=0`, `role=application`, descriptive aria-label); Space/Enter on the focused map hands out samples at the centre, keys 1–4 trigger boosters, Q/W/E/R/T/Y buy upgrades, J launches the market jump. Keys are ignored while typing in inputs/textareas

### Deferred
- Keyboard sampling targets the map centre only; free cursor placement by keyboard (arrow-key reticle) is future work

## v1 — original upload

- As uploaded; see README for the original description.
