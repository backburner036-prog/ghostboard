# Architecture — ghostboard

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

## Layout

Top-level entries: `.github`, `.gitignore`, `.kiro`, `AGENTS.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `DESIGN-PREP-REPORT.md`, `FAQ.md`, `GALLERY-CHECKLIST.md`, `LICENSE`, `QA-FINAL-REPORT.md`, `README.md`, `RESEARCH.md`, `SECURITY.md`, `SUBMISSION.md`, `THUMBNAIL-PICK-2026-11-19.md`, `VIDEO-DRAFT-V1-REPORT.md`, `assets`, `footage`, `ghostboard`, `kiroween-video-draft-v1.srt`, `produksi-v1`.

Key files:

- `.kiro/agents/ghost-analyst.md`
- `.kiro/hooks/lint-on-save.json`
- `.kiro/hooks/test-on-save.json`
- `.kiro/prompts/demo-script.md`
- `.kiro/settings/mcp.json`
- `.kiro/skills/gold-analysis/SKILL.md`
- `.kiro/specs/ghostboard/design.md`
- `.kiro/specs/ghostboard/requirements.md`
- `.kiro/specs/ghostboard/tasks.md`
- `.kiro/steering/product.md`
- `.kiro/steering/structure.md`
- `.kiro/steering/tech.md`
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `DESIGN-PREP-REPORT.md`
- `FAQ.md`
- `GALLERY-CHECKLIST.md`
- `QA-FINAL-REPORT.md`
- `README.md`
- `RESEARCH.md`
- `SECURITY.md`
- `SUBMISSION.md`
- `THUMBNAIL-PICK-2026-11-19.md`

## Notes for contributors

- Keep changes small and covered by the existing CI smoke/test workflow.
- Never commit secrets, tokens, or personal data; use environment variables.
- Update `CHANGELOG.md` and the README Docs links when behaviour or layout changes.
- See `AGENTS.md` for agent-specific guardrails and `FAQ.md` for common questions.
