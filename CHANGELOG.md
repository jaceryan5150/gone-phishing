# Changelog

All notable changes to Gone-Phishing are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `SECURITY.md` — security policy with private vulnerability reporting via GitHub Security Advisories
- `CONTRIBUTING.md` — contributor guide with focus areas, local dev setup, test conventions, PR checklist
- `CHANGELOG.md` — this file, following Keep a Changelog format
- `.github/workflows/test.yml` — CI running pytest on every push and pull request
- `.github/ISSUE_TEMPLATE/` — bug report, feature request, and playbook contribution templates
- `.github/PULL_REQUEST_TEMPLATE.md` — standard PR checklist
- GitHub repository topics — improves discoverability via topic search
- LICENSE file (MIT, attributed to Jace Ryan)

### Changed
- README rewritten with OSS-first framing — value proposition, distinctive features, and related-work cross-links surface above the setup instructions

## [0.1.0] — 2026-05-02

Initial public release. Repository was previously published but unreleased; this is the first cut release that aligns version, README claims, and tagged history.

### Features

- **Three-tier IRP engine** — semantic-search-driven action plan generation aligned to NIST 800-61
- **BYOM adapter architecture** — four LLM providers (Anthropic Claude, OpenAI GPT-4o, Google Gemini, local Ollama) behind a unified abstract base class
- **ChromaDB vector store** — auto-ingests Markdown playbooks at startup, semantic search by cosine similarity with sentence-transformers embeddings
- **Multi-turn chat** — follow-up investigation context preserved across the chat session
- **ConnectWise + N8N integration** — bundled MCP tooling for ticket operations and webhook escalation chains (both optional, engine runs standalone)
- **Built-in chat UI** — single-file dark-theme interface served at `/`, with marked.js + DOMPurify for safe rendering
- **Optional UI alternatives** — Chainlit production UI, Open WebUI, Gradio
- **Procedural scenario generator** — `scripts/generate_scenarios.py` produces a 2,000-incident corpus across 10 categories, MITRE ATT&CK-seeded, deterministic from `--seed`
- **60 pytest tests** across 5 modules covering API contracts, integration lifecycle, search ranking quality, BYOM registry, and corpus integrity

### Security
- Rate limiting via slowapi
- Security headers (X-Content-Type-Options, X-Frame-Options, etc.)
- Generic error messages — no internal detail leakage in production
- XSS prevention in chat UI (marked.js + DOMPurify) for LLM output rendering
- Constant-time PIN check, server-stamped audit timestamps
- Startup config validation — fails fast on missing required env vars

### Documentation
- README with full project documentation, BYOM adapter table, API table, and development history
- `docs/WIRING.md` — step-by-step setup for chat UIs, ConnectWise MCP, N8N, and LLM providers
- LikeC4 architecture model in `docs/`

### Tested

The 60-test suite (commit `fbc3834`) verifies behavior including:

- Search ranking — ransomware query ranks the ransomware playbook first, not phishing
- Multi-turn chat — search context uses latest user message, not first
- Idempotent ingestion — re-ingesting playbooks produces identical chunk counts
- Error propagation — broken LLM produces clean 500 with message, not stack trace
- Generator determinism — same `--seed` produces identical scenario output

[Unreleased]: https://github.com/jaceryan5150/gone-phishing/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/jaceryan5150/gone-phishing/releases/tag/v0.1.0
