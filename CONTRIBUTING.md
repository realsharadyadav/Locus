# Contributing to Locus

Thanks for helping. Read [AGENTS.md](AGENTS.md) first for the architecture map.

## Setup

Follow the Setup and Run sections in the [README](README.md).

## Before opening a pull request

```bash
npm run lint
npm run build
.venv/bin/pytest backend/tests
```

Keep each pull request focused, and say what changed and why.
If a test already fails on `main`, mention it in the pull request.
