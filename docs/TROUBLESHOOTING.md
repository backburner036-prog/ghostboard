# Troubleshooting — ghostboard

GHOSTBOARD — The Haunted BBS for Gold Traders | Kiroween 2026, Resurrection | Live XAU/USD terminal, built spec-first with Kiro

## First checks

- Confirm you are on the default branch (`main`) and have the latest changes.
- Read the README setup section end to end before changing code; most failures are a skipped setup step.
- Never paste secrets, tokens, private keys, or `.env` contents into an issue, log, or chat. Redact them first.

## Stack notes

- Python — use a fresh virtual environment and the Python version named in CI/README.
- Static HTML — serve the folder over HTTP instead of opening files directly, so relative assets and fetch calls behave as in production.

## Reproduce CI locally

CI in this repository runs:

```bash
python3 tests/smoke.py
```

If a check fails locally and in CI with the same output, fix that first. If it only fails in CI, compare versions (runtime, OS, dependency lockfile) between your machine and the workflow file under `.github/workflows/`.

## Repository layout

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

## Still stuck?

Open an issue with: what you ran, what you expected, the exact error output (secrets redacted), and your OS/runtime versions. Small, reproducible reports get fixed fastest.

## Documentation

- [README](../README.md)
- [Development](DEVELOPMENT.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)
