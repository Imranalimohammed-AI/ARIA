# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| `main` (latest) | ✅ Active |
| `develop` | ✅ Active |
| Older tags | ❌ Not supported |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report privately to: **imranali.mohammed@cotiviti.com**

We acknowledge within **48 hours** and provide a remediation timeline within **7 days**.

## Security Controls

| Control | Implementation |
|---------|---------------|
| API key | Read from `ANTHROPIC_API_KEY` env var only — never hardcoded or logged |
| Prompt injection | `_INJECTION_RE` regex on every user message; matched content replaced with `[REDACTED]` |
| PII/PHI detection | Active on all input — non-disableable |
| History cap | Rolling 10-message window to prevent long-context poisoning |
| Admin auth | PBKDF2-HMAC-SHA256 (200,000 iterations) for portal credentials |
| SSL trust | `truststore` extends Python SSL to Windows CA store — verification always ON |
| Session data | In-memory only; not persisted beyond session lifecycle |
| KB ingestion | Scraped URLs validated (`^https?://`) before fetch |

## Security Principles

- No credentials in code, logs, or files
- SSL verification is always enabled
- All external input (user messages, scraped content) treated as untrusted
