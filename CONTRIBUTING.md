# Contributing to ARIA

Thank you for your interest in contributing!

## Branching Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready, protected — merge via PR only |
| `develop` | Integration branch — all feature PRs target here |
| `feature/<name>` | New features, branched from `develop` |
| `fix/<name>` | Bug fixes, branched from `develop` |
| `hotfix/<name>` | Critical fixes branched directly from `main` |

## Workflow

1. Branch from `develop`: `git checkout -b feature/your-feature develop`
2. Make your changes — keep commits small and focused
3. Push and open a PR targeting `develop`
4. After review, `develop` is merged into `main` via PR

## Commit Message Format

```
type(scope): short description

Types: feat | fix | docs | style | refactor | test | chore | security
```

## Code Style

- Follow PEP 8
- Keep functions small and single-purpose
- Run `python -m py_compile <file>.py` before committing

## Security Requirements

- API key must come from `ANTHROPIC_API_KEY` environment variable only
- Never log, print, or store user messages beyond the session window
- Prompt injection guard (`_INJECTION_RE`) must not be weakened or removed
- PII/PHI detection must remain active and non-disableable
- See [SECURITY.md](SECURITY.md) for the full policy
