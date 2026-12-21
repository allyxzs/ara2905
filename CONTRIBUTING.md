# Contributing to ARA 2905 — Host · Garden

Thanks for helping this local-first, trilingual garden-host agent grow.

## Ground rules
- **Local-first:** no accounts, no tracking, no network calls for core features. Guest notes, allergies and preferences must stay on the device.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES. If you add a hosting checklist item in one language, add it in all three (`README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`).
- **Garden-host focus:** changes should help welcoming, seating, shade, food safety outdoors, or farewell — not generic home automation.

## Develop and test
1. Open `index.html` directly in a browser; there is no build step.
2. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

3. The suite checks the page, all three READMEs, the banner and required strings. CI runs the same command on Node 20 for every push and pull request.

## Pull requests
- Keep commits small and descriptive (for example `Add shade-rotation tip to guide`).
- Update `CHANGELOG.md` for user-visible changes.
- Screenshots are welcome for layout changes; test narrow (phone) and wide layouts.
- Never commit personal data: real guest names, addresses, allergies or photos.
