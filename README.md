# ARIA — Automated Resolution & Intelligence Assistant

Cotiviti IT Engineering | Internal Agent Tool

ARIA is a RAG-powered AI assistant for L1, L2, and L3 IT agents. It provides structured troubleshooting, session learning, KB article management, and a multi-audience knowledge bot — all powered by Claude.

---

## Modes

| Command | Description |
|---------|-------------|
| `python main.py` | Multi-audience Tkinter UI (default) |
| `python main.py --aria-ui` | ARIA agent Tkinter UI |
| `python main.py --aria` | ARIA agent CLI |
| `python main.py --chat` | End-user CLI chat |
| `python main.py --chat --role techops` | TechOps engineer CLI |
| `python main.py --chat --role icc` | ICC analyst CLI |
| `python main.py --chat --role sd` | Service Desk CLI |
| `python main.py --admin` | KB ingestion admin CLI |
| `python main.py --admin-chat` | Admin chat CLI (KB Manager tier) |
| `python main.py --admin-chat --admin-role security` | Security Officer tier |

---

## Setup

**1. Create and activate the virtual environment:**

```powershell
uv venv .venv
.\.venv\Scripts\Activate.ps1
```

**2. Install dependencies:**

```powershell
uv pip install -r requirements.txt
```

**3. Set your API key:**

```powershell
# Copy .env and fill in your key
copy .env .env.local
# Or set it directly in the shell:
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

**4. Run:**

```powershell
python main.py --aria-ui
```

---

## Audiences

| Role | Description |
|------|-------------|
| TechOps Engineer | L3/L4 — technical, command-ready responses |
| Command Center (ICC) | ITIL-aligned, incident bridge support |
| Service Desk Agent | L1/L2 — structured steps + escalation triggers |
| End User / Self-Service | Plain-language, step-by-step guidance |

---

## KB Data

The `kb_data/` folder stores:
- `faiss.index` — vector index of ingested documents
- `metadata.json` — chunk metadata and source provenance
- `admin_auth.json` — hashed admin portal credentials (PBKDF2-SHA256)
- `aria_session.json` — ARIA resolved-ticket session cache
- `draft_kb_queue.jsonl` — auto-generated draft KB articles pending review
- `update_flags.jsonl` — articles flagged for KB manager review

---

## Security Notes

- API key is read from `ANTHROPIC_API_KEY` environment variable only — never hardcoded.
- Admin portal uses PBKDF2-HMAC-SHA256 (200,000 iterations) for password hashing.
- All user input is scanned for prompt injection before being sent to Claude.
- PII/PHI detection is active and non-disableable.
- Corporate SSL inspection CAs are trusted via `truststore` (Windows certificate store).
