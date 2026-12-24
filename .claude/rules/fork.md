# ArmDesk fork

- `AGENTS.md` and `CLAUDE.md` belong to upstream RustDesk: don't edit them, add fork rules here.
- Upstream merges go through `scripts/sync-upstream`; keep fork changes additive. Branding lives in `scripts/branding`.
- Commit messages are in English, with no co-author lines and no tool signatures.
- `README.ru.md` mirrors `README.md`; change both in the same commit (`node scripts/check-readme.mjs` checks it).
