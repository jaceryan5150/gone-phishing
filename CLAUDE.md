# CLAUDE.md — Gone-Phishing (IRP Engine)

> **Stack:** Python · FastAPI · ChromaDB · BYOM (Anthropic / OpenAI / Gemini / Ollama) · sentence-transformers · ConnectWise MCP integration · N8N webhooks
> **Status:** Case study published; engine paused after MVP
> **Repo:** github.com/jryan5150/gone-phishing

## Purpose

AI-powered Incident Response Plan engine for MSPs. Takes a free-text incident description, matches it against NIST 800-61 aligned playbooks via semantic search, and generates a role-assigned, time-bound action plan with regulatory notification requirements. 11 IRP playbooks + 60-test scenario corpus + 4 LLM provider adapters + LikeC4 architecture-as-code models.

## Architecture

```
incident description  →  ChromaDB semantic search (playbook matching)  →  LLM action plan
                                                                         (role-assigned + timeline + regulatory flags)
```

1. Ingests IRP playbooks (Markdown) into ChromaDB as embeddings
2. Semantically matches an incident description to the right playbook
3. Generates a prioritised action checklist with role assignments, timelines, and regulatory flags
4. Provides follow-up chat for investigation questions

## BYOM Adapter Pattern

Abstract base class with provider-specific subclasses:
- `AnthropicAdapter` (Claude)
- `OpenAIAdapter` (GPT-4)
- `GeminiAdapter` (Google)
- `OllamaAdapter` (local)

Config-validated startup; same prompt + signature across providers; transparent AI-human commit paths.

## Active Lenses (per `SKILL_CHEST_v2.md`)

- **Domain Architecture** (Lens 05) — IRP playbook ontology, NIST 800-61 alignment
- **Infrastructure** (Lens 06) — provider abstraction, cost-observable
- **Universal Patterns** (Lens 04) — Hierarchical Prediction (semantic match → action gen)

## Cross-references

- Surfaced in portfolio: `case-studies/incident-response-playbook/`
- Sentinel layer in esexpress-v2 is the runtime cousin to gone-phishing's playbook engine — same neuroscience grounding, different incarnation
- Relevant ledger entries: L-21 (high-entropy tripwires), L-19 (snark in production code)

---

## JRF Framework Inheritance

This project inherits from the [Jace Ryan Framework](file://~/.claude/framework/) at `~/.claude/framework/`:

| File | Consult When |
|------|--------------|
| `GLOBAL_PROTOCOL_v2.md` | Any architectural decision, axiom check, or dispatch-quality assessment |
| `SKILL_CHEST_v2.md` | Think-phase brainstorming — pull 1-3 analytical lenses; run Baseline Gate first |
| `LEARNING_LEDGER.md` | Recognize cross-project debt patterns before paying tuition twice (78 entries, 11 themes) |
| `CLAUDE_MD_TEMPLATE.md` | Scaffolding template for new project bounded contexts |

**Foundational NotebookLM sources:**
- **NLM-01** — Pearl & Mackenzie, *The Book of Why* — causal reasoning
- **NLM-02** — Meadows, *Thinking in Systems* — systems thinking, leverage points

When this project encounters a debt or learning pattern that generalizes beyond it, append to project-local notes AND consider promoting to framework `LEARNING_LEDGER.md`.
