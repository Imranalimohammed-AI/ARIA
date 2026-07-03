# ARIA — Architecture

## Overview

ARIA is a single-file Python application (`main.py`) with no external microservices. All components run in-process.

```
main.py
├── KnowledgeBase          — FAISS vector store + chunk metadata
├── KnowledgeBot           — Base Claude chat class (RAG + prompt caching)
│   ├── ARIABot            — Agent-facing: session cache, grammar correction, KB triggers
│   ├── MultiAudienceBot   — Role-aware: TechOps / ICC / SD / End User
│   └── AdminBot           — Admin tier: KB review, analytics, guardrail management
├── ARIASession            — In-memory + persistent resolved-ticket pattern cache
├── KnowledgeBotUI         — Tkinter UI (multi-audience)
│   └── ARIABotUI          — Tkinter UI (ARIA agent mode)
└── CLI modes              — admin_mode, chat_mode, aria_mode, admin_chat_mode
```

---

## Data Flow

```
User Input
    │
    ▼
_sanitize()          ← Prompt injection regex scan
    │
    ▼
KnowledgeBase.search()   ← FAISS L2 similarity search (all-MiniLM-L6-v2 embeddings)
    │
    ▼
_rerank()            ← Sort by: source trust → Confluence space → recency
    │
    ▼
Build user_content   ← Inject: session context + RAG chunks + query
    │
    ▼
anthropic.messages.create()   ← claude-sonnet-4-6, prompt caching on system prompt
    │
    ▼
Response post-processing
    ├── Confidence suffix (High / Medium / Low)
    ├── OMEP quip (multi-audience mode)
    ├── Draft KB trigger (Low confidence, background thread)
    ├── Session learning capture (ARIA mode, on resolution)
    └── Update flag logging (if staleness keywords detected)
```

---

## Key Components

### KnowledgeBase
- Embedding model: `all-MiniLM-L6-v2` (sentence-transformers)
- Vector store: FAISS IndexFlatL2 (persisted to `kb_data/faiss.index`)
- Chunking: 400 words, 60-word overlap
- Metadata: source, source_type, confluence_space, source_url, ingested_at

### ARIASession
- Stores resolved ticket patterns: issue_type → root_cause → fix_applied → kb_sources
- Persisted to `kb_data/aria_session.json` (max 50 patterns, rolling window)
- Injected into every ARIA prompt as a SESSION CACHE block

### Prompt Caching
- System prompts are marked `cache_control: ephemeral` for Claude prompt caching
- Reduces latency and token cost on repeated queries against the same system prompt

### Security Layers
1. Input sanitization — regex strips known injection patterns before any LLM call
2. PII/PHI guardrails — enforced in system prompts (non-bypassable)
3. Admin auth — PBKDF2-HMAC-SHA256, 200,000 iterations, stored in `kb_data/admin_auth.json`
4. SSL trust — `truststore` injects Windows corporate CA store into Python's SSL context
5. No secrets in code — API key via environment variable only

---

## Confidence Scoring

| Level | Condition |
|-------|-----------|
| High | Best similarity ≥ 0.85 AND ≥ 2 hits |
| Medium | Best similarity ≥ 0.65 |
| Low | Below 0.65 — triggers Draft KB workflow |

Similarity is derived from FAISS L2 distance:
`cosine_similarity ≈ 1 - L2_distance² / 2`

---

## Source Priority (Reranking)

| Rank | Source Type |
|------|------------|
| 1 | manual (uploaded documents) |
| 2 | confluence (by space: TechOps > ICC > SD > Self-Service) |
| 3 | web (scraped, TechOps only) |
| 4 | session |
| 5 | draft |

---

## Model

- Claude model: `claude-sonnet-4-6`
- Max tokens: 1024 (user bots) / 2048 (ARIA + Admin)
- History window: last 10 turns
