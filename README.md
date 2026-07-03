<div align="center">

# ARIA

### Automated Resolution & Intelligence Assistant

**RAG-powered AI for L1, L2, and L3 IT support agents**

[![Python](https://img.shields.io/badge/Python-3.14-3776ab?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Claude](https://img.shields.io/badge/Claude-Opus_4.8-cc785c?style=flat-square)](https://anthropic.com)
[![FAISS](https://img.shields.io/badge/FAISS-Vector_Store-0467df?style=flat-square)](https://github.com/facebookresearch/faiss)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)
[![Branch](https://img.shields.io/badge/branch-main-3b82f6?style=flat-square&logo=git&logoColor=white)](https://github.com/Imranalimohammed-AI/ARIA)

*Cotiviti IT Engineering · Internal Agent Tool*

</div>

---

## Overview

ARIA is an intelligent IT support assistant that combines **retrieval-augmented generation** with **Claude** to deliver role-aware, structured troubleshooting for IT teams. It ingests your internal knowledge base (PDFs, DOCX, URLs) and surfaces the most relevant guidance for each query — tailored to the engineer's experience level.

---

## Modes

| Command | Mode | Audience |
|---------|------|----------|
| `python main.py` | Multi-audience Tkinter UI | All roles |
| `python main.py --aria-ui` | ARIA agent Tkinter UI | IT agents |
| `python main.py --aria` | ARIA agent CLI | IT agents |
| `python main.py --chat` | End-user CLI chat | Employees |
| `python main.py --chat --role techops` | TechOps engineer CLI | L3/L4 engineers |
| `python main.py --chat --role icc` | ICC analyst CLI | Incident command |
| `python main.py --chat --role sd` | Service Desk CLI | L1/L2 agents |
| `python main.py --admin` | KB ingestion admin CLI | KB managers |
| `python main.py --admin-chat` | Admin chat CLI | KB Manager tier |
| `python main.py --admin-chat --admin-role security` | Security Officer tier | Security team |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│              Multi-Audience UI               │
│         Tkinter · Role-Aware Routing         │
└──────────────┬──────────────┬───────────────┘
               │              │
    ┌──────────▼───────┐  ┌───▼──────────────┐
    │   ARIA Agent     │  │  KnowledgeBase    │
    │  Claude Opus 4.8 │◄─│  FAISS + Embed    │
    │  Session Cache   │  │  Chunk · Index    │
    └──────────┬───────┘  └───────────────────┘
               │
    ┌──────────▼───────┐
    │  Anthropic API   │
    │  Prompt Caching  │
    └──────────────────┘

Security layer: Prompt-Injection Guard · PII/PHI Detection
                PBKDF2 Admin Auth · truststore (Corp CA)
```

---

## Role Personas

| Role | Description | Response Style |
|------|-------------|----------------|
| TechOps Engineer | L3/L4 — complex infrastructure | Command-ready, technical depth |
| Command Center (ICC) | ITIL-aligned incident bridge | Structured, bridge-format |
| Service Desk | L1/L2 — frontline support | Step-by-step + escalation triggers |
| End User | Self-service | Plain English, jargon-free |

---

## Tech Stack

| Layer | Component |
|-------|-----------|
| LLM | Claude Opus 4.8 (`anthropic`) |
| Embeddings | all-MiniLM-L6-v2 (`sentence-transformers`) |
| Vector store | FAISS IndexFlatL2 (`faiss-cpu`) |
| UI | Tkinter + ttk |
| Document loaders | pypdf · python-docx · requests + BeautifulSoup4 |
| SSL trust | `truststore` → Windows Certificate Store |
| Package manager | [uv](https://github.com/astral-sh/uv) |

---

## Branch Strategy

```
main          ← production, protected (PR-only)
  └── develop ← integration, all PRs target here
        ├── feature/<name>
        ├── fix/<name>
        └── hotfix/<name>
```

---

## Quick Start

```powershell
# Clone
git clone git@github.com:Imranalimohammed-AI/ARIA.git
cd ARIA

# Create virtual environment
uv venv .venv
.\.venv\Scripts\Activate.ps1

# Install dependencies
uv pip install -r requirements.txt

# Set API key (persists across sessions)
[Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...", "User")

# Launch
python main.py --aria-ui
```

---

## KB Data

The `kb_data/` folder is auto-created and holds:

| File | Contents |
|------|----------|
| `faiss.index` | Vector index of ingested documents |
| `metadata.json` | Chunk text + source provenance |
| `admin_auth.json` | PBKDF2-SHA256 hashed admin credentials |
| `aria_session.json` | Resolved-ticket session cache |
| `draft_kb_queue.jsonl` | Auto-generated draft KB articles pending review |
| `update_flags.jsonl` | Articles flagged for KB manager review |

`kb_data/` is excluded from version control by `.gitignore`.

---

## Security

| Control | Implementation |
|---------|---------------|
| API key | `ANTHROPIC_API_KEY` env var only — never hardcoded or logged |
| Prompt injection | Regex guard on every user message — matched content redacted |
| PII/PHI detection | Active and non-disableable |
| Admin auth | PBKDF2-HMAC-SHA256 (200,000 iterations) |
| History cap | Rolling 10-message window — prevents context poisoning |
| SSL | `truststore` → Windows CA store; verification always ON |

See [SECURITY.md](SECURITY.md) for the full policy and vulnerability reporting.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branching strategy, commit conventions, and PR guidelines.

## License

MIT © 2026 Imranali Mohammed — see [LICENSE](LICENSE)
