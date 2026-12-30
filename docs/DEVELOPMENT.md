# Development — ghostboard

GHOSTBOARD — The Haunted BBS for Gold Traders | Kiroween 2026, Resurrection | Live XAU/USD terminal, built spec-first with Kiro

## Repository layout

Top-level entries in this repository:

- `.github`
- `.gitignore`
- `.kiro`
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `DESIGN-PREP-REPORT.md`
- `FAQ.md`
- `GALLERY-CHECKLIST.md`
- `LICENSE`
- `QA-FINAL-REPORT.md`
- `README.md`
- `RESEARCH.md`
- `SECURITY.md`
- `SUBMISSION.md`
- `THUMBNAIL-PICK-2026-11-19.md`
- `VIDEO-DRAFT-V1-REPORT.md`
- `assets`
- `docs`
- `footage`
- `ghostboard`
- `kiroween-video-draft-v1.srt`
- `produksi-v1`
- `tests`

## Stack

- Python sources present
- Static HTML entry point present

## Checks

CI runs the following commands (taken from the workflow files in this repo):

```bash
python3 tests/smoke.py
```

Run the same checks locally before pushing. A pull request should only be merged when CI is green.

## Documentation

- [README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)

## Safety

- Never commit secrets, tokens, private keys, or `.env` files.
- Keep changes small and describe how they were verified in the pull request.
