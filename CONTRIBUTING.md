# Contributing to ARA 2665 — Mountaineer · Seasons

Thanks for helping this local-first, trilingual (EN/PT/ES) earth & climate agent grow.

## Principles
- **Local-first:** the page must work offline from `index.html`; no accounts, trackers or required network calls. User data stays in the browser.
- **i18n parity:** every user-facing string exists in English, Português (Brasil) and Español with the same meaning and coverage. Never ship a feature in only one language.
- **Seasonal accuracy:** Mountaineer content must distinguish spring snowmelt, summer convection, autumn freeze-thaw and winter wind loading, and must never present planning help as an official forecast or avalanche bulletin.

## Workflow
1. Open `index.html` locally and try your change in all three languages.
2. Run the tests: `node tests/run.mjs` — they must pass before you commit.
3. Update `docs/guide.md` and `examples/scenarios.md` when behavior changes, keeping EN/PT/ES in parity.
4. Add a `CHANGELOG.md` entry.
5. Keep commits small and descriptive, one logical change per commit.

## Pull requests
Describe what changed, why, and how you verified it (test output and languages checked). Screenshots help for visual changes.

## Português
Contribua mantendo o princípio local-first, paridade trilíngue EN/PT/ES e precisão sazonal do Montanhista. Rode `node tests/run.mjs` antes de enviar.

## Español
Contribuye manteniendo el principio local-first, la paridad trilingüe EN/PT/ES y la precisión estacional del Montañista. Ejecuta `node tests/run.mjs` antes de enviar.
