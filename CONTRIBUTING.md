# Contributing to ARA 2988 — Everyday Guide · Music at Home

Thanks for helping the Everyday Guide match music to ordinary moments at home.

## Local-first principles
- Works offline from `index.html`; no accounts, no tracking, no required network calls.
- Moments, energy and lyric preferences, rooms and profiles stay in browser storage.
- Offline shelves are a feature: a dropped connection must not stop a routine.

## Run the tests
```sh
node tests/run.mjs
```
Tests must pass before and after your change. Add a check in `tests/run.mjs` for new strings or everyday rules (moments, volume ceilings, sleep timer).

## i18n parity (EN / PT / ES)
- Every user-facing string in English, Português (pt-BR) and Español.
- Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync: same sections, same meaning, natural wording.

## Making changes
1. Keep changes specific to the Guide: wake, focus, cooking, cleaning, exercise, rest, sleep.
2. Test offline; verify language switching, saved profiles and volume step-down after 22:00.
3. Run `node tests/run.mjs`; describe the everyday moment improved and i18n updates.

## Accessibility & hearing
Keyboard navigation, visible focus, contrast, audible alarms/doorbells and hearing-safe volume guidance are part of done.
