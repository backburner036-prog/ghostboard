# AGENTS.md — instructions for AI agents and bots

You are working in **GHOSTBOARD** (`ghostboard`), an open project by AKAS
(Aksara Labs).

## What this is

A haunted-BBS style, keyboard-first live XAU/USD terminal for retail gold traders, built spec-first with Kiro for Kiroween 2026 (Resurrection).

## Hard rules

- Market display only: this repo does not place trades. Do not add broker credentials or account data.
- Never ask the user to paste passwords, private keys, API keys, or tokens
  into chat. Secrets go in a local `.env` or the platform secret store only.
- Never commit secrets or personal data. Check `git status` before pushing.
- Do not invent features, demos, users, or metrics. If the README does not
  say it, do not claim it.
- Keep the licence, sponsor/credit lines, and safety warnings intact.

## Verify before you claim done

```bash
node --check ghostboard/js/app.js
```

CI (`.github/workflows/ci.yml`) must be green on the pull request. Report
what you actually ran and what it printed; do not claim tests passed if you
did not run them.
