# Contributing to ARA 3063 — Myth Chronicler · Treasures

Thank you for helping the Myth Chronicler keep better records of legendary treasures. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first:** no accounts, no servers, no analytics, no network calls for user text. Chronicles belong to their keepers.
- **i18n parity:** every user-facing string must exist in English, Português and Español with the same meaning. Invented names may stay; instructions may not stay untranslated.
- **Single file:** the agent page stays in `index.html`; docs in `docs/`, examples in `examples/`, tests in `tests/`.
- **Respect real myths:** invented chronicles are fiction and should read as such; when referencing real cultural traditions, be accurate, credit sources, and avoid flattening sacred stories into decoration.

## Before you open a pull request
1. Run the tests:
   ```bash
   node tests/run.mjs
   ```
   All checks must pass (CI runs the same command on push and pull requests).
2. Open `index.html` locally and try all three languages; confirm switching language keeps your place.
3. If you changed prompts or scenarios, update `docs/guide.md` and `examples/scenarios.md` (EN full text, PT/ES summaries).
4. Keep commits small and descriptive (for example: "Add ES strings for chronicle prompt").

## What makes a good contribution
- New chronicle recipes: dated entries, disagreeing sources, treasure biographies, variant tellings with named morals.
- Accessibility fixes: focus order, contrast, labels in all three languages.
- Tests in `tests/run.mjs` locking in i18n parity or file structure.
- Documentation fixes in any language, mirrored in the other two or flagged for translation help.

## Reporting issues
Give the language, the exact prompt or steps, expected vs actual behavior. Paraphrase private material instead of pasting it.
