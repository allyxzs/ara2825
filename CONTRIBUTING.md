# Contributing to ARA 2825 — Historian · Old Maps

Thanks for helping this local-first, trilingual history & heritage agent.

## Ground rules
- **Local-first**: no accounts, trackers, external APIs or network calls. The page must work opened straight from disk, offline.
- **i18n parity**: every user-facing string exists in English, Português (PT-BR) and Español. Update `README.md`, `README.pt-BR.md` and `README.es.md` together, and keep `docs/guide.md` sections in sync across the three languages.
- **Source honesty**: map claims cite archive/shelfmark; separate observation, inference and uncertainty.
- Keep changes small and specific to the Historian / Old Maps role.

## Develop & test
```sh
node tests/run.mjs
```
The test script checks the page structure and language parity. It must pass before you open a pull request; CI runs the same command on push and pull requests.

## Pull requests
Describe what changed, which languages you touched, and how you verified it (test output, manual check in EN/PT/ES). One topic per PR.

## Português
Contribua mantendo o agente local-first (sem contas, rastreadores ou rede), paridade EN/PT/ES em todas as strings e READMEs, e rode `node tests/run.mjs` antes do PR.

## Español
Contribuye manteniendo el agente local-first (sin cuentas, rastreadores ni red), paridad EN/PT/ES en todos los textos y README, y ejecuta `node tests/run.mjs` antes del PR.
