# Contributing to ARA 2750 — Tracker · Wolves

Thank you for helping improve this local-first, trilingual wolf tracking agent.

## Principles
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, analytics or network calls. Field data stays on the user's device.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. When you add or change text, update all three languages in the same commit and keep the READMEs in sync.
- **Wildlife ethics:** tracking guidance must never encourage approaching, baiting or disturbing wolves, dens or rendezvous sites, and sensitive locations must be generalised before sharing.

## Before you commit
1. Open `index.html` locally and check the tracker workflow in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and focused, with a clear imperative message.

## Português
Mantenha o funcionamento local e offline, a paridade EN/PT/ES em todo texto visível e a ética de não perturbar lobos. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el funcionamiento local y sin conexión, la paridad EN/PT/ES en todo texto visible y la ética de no perturbar a los lobos. Ejecuta `node tests/run.mjs` antes de enviar.
