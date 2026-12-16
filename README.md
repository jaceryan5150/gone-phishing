# Gone-Phishing

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![Tests](https://img.shields.io/badge/tests-61%20passing-brightgreen.svg)](#tests)

An incident-response plan engine for MSPs. You hand it a plain-text incident description; it finds the relevant NIST SP 800-61-aligned playbook sections by semantic search and turns them into a role-assigned, time-bound action checklist with the regulatory notification clocks flagged.

> *"Gone-phishing"* — because the response plan should be ready before the technician goes looking for what to do next.

---

## The problem I built this for

When a security incident hits one of an MSP's clients — a clicked phishing link, ransomware on a file server, a compromised mailbox — the quality of the first hour comes down to whoever happens to pick up the ticket. NIST SP 800-61 has the answers, but it's a long document nobody opens mid-incident, and the regulatory clocks start ticking the moment data is exposed (HIPAA gives 60 days to notify individuals; DFARS, GDPR, and CISA each run on 72 hours). The PSA ticket records *what happened*. It doesn't tell you *what to do next, in what order, by whom.*

Gone-Phishing closes that gap: incident description in, sequenced action plan out, with the notification requirements surfaced instead of remembered.

Two things it is deliberately **not**, stated up front because they shape everything below:

- **It is not an autonomous agent.** The LLM generates text and does nothing else — no tools, no decisions, no loop. See [How it works](#how-it-works).
- **It is not a substitute for your real incident history or your lawyer.** The bundled scenario corpus is synthetic, and the regulatory deadlines come from editable Markdown, not legal logic. See [Honest limits](#honest-limits).

## How it works

Gone-Phishing is a fixed four-step pipeline, not an agent:

```
incident text  →  semantic search      →  prompt assembly       →  LLM completion
                  (ChromaDB over            (incident + matched       (role-assigned,
                   NIST 800-61 playbooks)    playbook chunks +         time-bound
                                             static system prompt)     Markdown checklist)
```

The same path runs every time: `search → assemble → generate → (optionally) dispatch`. That is a deliberate tradeoff. An autonomous agent that picks its own next steps is a liability during a live incident — you want predictable, inspectable behavior, not improvisation. So the LLM here is a completion engine with a read-only prompt. It receives the incident description, the retrieved playbook text, and a static system prompt; it returns formatted Markdown. It never sees API keys, ticket IDs, webhook URLs, or network topology — those live in the Python pipeline, which makes the integration calls explicitly. ([`docs/architecture.md`](docs/architecture.md) has the full data-flow diagram.)

Concretely, per request:

1. Playbooks in `playbooks/` auto-ingest into ChromaDB on startup (or on `POST /api/ingest`).
2. `POST /api/incident` with a free-text description.
3. Semantic search returns the closest playbook chunks (cosine similarity over local `all-MiniLM-L6-v2` embeddings) — no up-front classification needed, so *"user clicked a link and now Outlook is blasting their contacts"* still lands on the phishing and credential-compromise material.
4. The LLM (your choice of provider) writes a prioritized checklist: scenario classification, immediate actions with role prefixes, containment/investigation, recovery, notification requirements, and evidence-preservation notes.
5. `POST /api/chat` keeps the incident context for follow-up questions, searching on the *latest* user message so a mid-conversation pivot (phishing → ransomware) re-retrieves correctly.
6. Optionally, `POST /api/incident/respond` chains the plan into a ConnectWise ticket and an N8N escalation webhook, each degrading gracefully if its backing service isn't configured.

## What's in the box

| Layer           | What it is                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| API             | FastAPI (Python 3.11+); rate-limited (10/min on `/api/incident`, 20/min on `/api/chat`); security headers set |
| Retrieval       | ChromaDB, cosine similarity, default `all-MiniLM-L6-v2` embeddings; ~500-char chunks with 100-char overlap    |
| LLM             | **BYOM** — one abstract adapter, four backends: Anthropic Claude / OpenAI / Google Gemini / local Ollama      |
| Playbooks       | 11 NIST 800-61-aligned Markdown documents, auto-ingested at startup                                           |
| Scenario corpus | 2,000 generated incident scenarios across 10 categories — **plus the generator that made them**               |
| Tests           | 61 pytest tests across 5 modules (API, integration, retrieval, adapters, corpus)                              |
| Integrations    | ConnectWise Manage (bundled direct-REST client; optional MCP client), N8N webhooks — both optional            |
| Chat UI         | Built-in single-file dark theme; optional Chainlit; Open WebUI / Gradio over the API                          |
| Deploy          | Dockerfile + Railway config, health check on `/api/health`                                                    |

## Design choices worth knowing

A few decisions that differ from the usual "AI security automation" shape:

- **The LLM is a swap, not a dependency.** The provider is one env var behind a single `complete()` interface. Run Claude in production, Ollama on a laptop or in an air-gapped demo, whatever's approved in a regulated environment. A missing API key for the selected provider fails fast at startup; an unknown provider name is rejected the first time the adapter is built — never silently defaulted (there's a test for it).
- **Playbooks are Markdown, not configuration.** Drop a `.md` file in `playbooks/`, hit `/api/ingest`, and it's searchable. A client's vertical-specific compliance playbook goes in the same way you'd add documentation.
- **Retrieval is semantic, not a classifier.** The technician doesn't have to name the incident type correctly for the right playbook to surface.
- **The data ships with its generator.** `data/scenarios.json` isn't a mystery blob — `scripts/generate_scenarios.py` produced it, deterministically from a `--seed`, and the test suite re-runs it to prove that.
- **The tests check behavior, not shape.** *"Does a ransomware query rank the ransomware playbook first?"* is a test. *"Does this function return a dict?"* is not. (What the tests do **not** check is in [Honest limits](#honest-limits).)

## Quick start

```bash
git clone https://github.com/jaceryan5150/gone-phishing.git
cd gone-phishing

# Install
pip install -r requirements.txt

# Configure — at minimum set your LLM provider's API key
cp .env.example .env

# Run
cd server
python app.py
# → http://localhost:8100
```

The server validates config, ingests playbooks, and starts on port 8100. Open `http://localhost:8100` for the built-in chat UI, or call `POST /api/incident` directly.

## BYOM — bring your own model

Set `LLM_PROVIDER` and `LLM_MODEL` in `.env`:

```bash
LLM_PROVIDER=anthropic   # Claude      — ANTHROPIC_API_KEY   (default)
LLM_PROVIDER=openai      # GPT models  — OPENAI_API_KEY
LLM_PROVIDER=gemini      # Gemini      — GOOGLE_API_KEY
LLM_PROVIDER=ollama      # local       — OLLAMA_BASE_URL + OLLAMA_MODEL
```

One gotcha, stated plainly: `LLM_MODEL` defaults to a Claude model. If you switch `LLM_PROVIDER` away from `anthropic`, set `LLM_MODEL` to a model id that provider understands — otherwise the adapter hands a Claude model name to the wrong API. For Ollama, pull the model first (`ollama pull llama3.1:8b`).

Free-tier paths for kicking the tires without a bill: Gemini has a free API tier, and Ollama runs fully local with no key at all.

## API

| Endpoint                 | Method | What it does                                                        |
| ------------------------ | ------ | ------------------------------------------------------------------- |
| `/api/incident`          | POST   | Incident description → role-assigned action plan + matched playbooks |
| `/api/incident/respond`  | POST   | Full pipeline: plan → ConnectWise ticket → N8N escalation (optional) |
| `/api/chat`              | POST   | Follow-up questions in incident context                              |
| `/api/search`            | POST   | Direct playbook semantic search                                      |
| `/api/playbooks`         | GET    | List ingested playbook types                                         |
| `/api/ingest`            | POST   | (Re-)ingest playbook files                                           |
| `/api/health`            | GET    | Liveness + dependency status (ChromaDB, configured LLM)              |

## Playbooks

The repo ships 11 NIST 800-61-aligned playbooks covering ransomware, phishing, data breach, BEC, response phases, severity classification, communication plans, regulatory requirements, and more. `README.md` and the large `full-irp-template.md` are intentionally skipped on ingest (the template is too big to chunk cleanly).

To add your own, drop a `.md` file in `playbooks/` and `POST /api/ingest`. A consistent structure chunks and retrieves better, though the matcher doesn't require it:

```markdown
# [Incident Type]

## Severity Indicators
## Containment Steps
## Investigation Steps
## Notification Requirements   (HIPAA, state breach laws, PCI DSS, DFARS, …)
## Recovery Steps
```

The notification requirements are whatever you write in the Markdown. The bundled `regulatory-requirements.md` encodes real windows (HIPAA 60 days, DFARS/GDPR/CISA 72 hours, PCI DSS "immediately", SEC 4 business days, state laws varying) — but see the limits section: this surfaces what the playbook says, it is not legal advice.

## Scenario corpus

`data/scenarios.json` holds 2,000 generated incident scenarios across 10 categories (phishing, ransomware, BEC, data breach, insider threat, unauthorized access, DoS, supply chain, web-app attack, physical security). Each has a category, severity, environment, time context, and description; the category and severity mixes are weighted to resemble a real MSP incident load rather than a uniform spread, and a subset carry real MITRE ATT&CK technique IDs (20 named ransomware variants in the pool, for instance).

Regenerate or resize it — deterministically:

```bash
python scripts/generate_scenarios.py --seed 42 --output data/scenarios.json
```

Useful for tabletop exercises, eval/fine-tuning datasets, playbook gap analysis, and demos. **It is synthetic — see below.**

## Chat UI options

| Option     | `CHAT_UI=` | Install                | What you get                                    |
| ---------- | ---------- | ---------------------- | ----------------------------------------------- |
| Built-in   | `builtin`  | nothing extra          | single-file dark-theme UI at `/` (default)      |
| Chainlit   | `chainlit` | `pip install chainlit` | streaming chat UI mounted at `/chat`            |
| Open WebUI | —          | Docker                 | full chat platform, talks to the API            |
| Gradio     | —          | `pip install gradio`   | quick demo interface                            |

The built-in UI renders LLM output with marked.js + DOMPurify so a prompt-injected playbook or model response can't smuggle script into the page. Setup for each option is in [`docs/WIRING.md`](docs/WIRING.md).

## ConnectWise + N8N integration

Both are optional; the engine runs standalone without either.

- **ConnectWise Manage.** The live `/api/incident/respond` path uses a bundled direct-REST client (`server/cw_rest.py`) — no subprocess, works fine on Railway/Docker. It creates a service ticket and attaches the action plan as an internal note. For local dev there's also an MCP client (`server/tools/cw_tools.py`) that talks to a ConnectWise MCP server **you supply** (point `CW_MCP_SERVER_DIR` at it); that server is not part of this repo.
- **N8N.** The webhook triggers in `server/tools/n8n_tools.py` fire the trigger webhook and return without awaiting the downstream fan-out (email / Teams / Slack / RMM). One escalation workflow is bundled (`n8n/irp-escalation-workflow.json`); the fan-out itself is a workflow you build on your side, so until you wire it, these triggers return status stubs rather than doing anything.

## Tests

```bash
pip install pytest httpx
pytest tests/ -v
```

**61 tests** across 5 modules:

| Module                 | Tests | Covers                                                                       |
| ---------------------- | ----- | ---------------------------------------------------------------------------- |
| `test_api.py`          | 23    | Endpoint contracts, input validation, search ranking, idempotent ingest       |
| `test_integration.py`  | 9     | Full request lifecycle, context passing, re-ingest safety, LLM-outage handling |
| `test_vector_store.py` | 9     | Chunking math, overlap, search quality, skip rules                            |
| `test_adapters.py`     | 5     | BYOM registry, unknown-provider rejection, ABC enforcement                    |
| `test_scenarios.py`    | 15    | Corpus integrity, weighted distribution, MITRE coverage, generator determinism |

A few behaviors they pin down: a ransomware query ranks the ransomware playbook above phishing; chat searches on the latest user message, not the first; re-ingestion produces identical chunk counts; a thrown LLM error becomes a clean 500 with no raw exception leaked to the client; and `--seed 99` twice yields byte-identical output.

What they verify is the **plumbing** — retrieval, context flow, error handling, corpus shape. What they do **not** verify is whether a generated action plan is *correct* or *good*. That's the next limit.

## Honest limits

A stated limit is more useful than a vague promise, so here they are:

- **No test scores plan quality.** The suite proves the pipeline carries the right data and fails safely; it says nothing about whether the LLM's checklist is right. Plan quality rides entirely on the model you pick and the playbooks you feed it. Treat output as a strong first draft for a human responder, not an authority.
- **The scenario corpus is synthetic.** It's combinatorially generated from fixed pools — realistic in *shape*, but not real incidents and no substitute for your own history. Good for reps against the shape (tabletops, evals, demos); not evidence the system is accurate against ground truth.
- **No authentication on the API.** There's rate limiting, CORS, and security headers, but no authn/authz on any endpoint — and CORS defaults to `*` if you don't set `CORS_ORIGINS`. Anyone who can reach the port can submit incidents. Put it behind your own auth and network boundary before it sees real traffic.
- **It is not legal advice.** Regulatory windows come from editable Markdown and are only as current as you keep them. Verify notification obligations against counsel.
- **Retrieval uses a small general-purpose embedding model.** `all-MiniLM-L6-v2` is local and fast but not security-domain-tuned, and there's no reranking step. Retrieval is good, not tuned.
- **Single process, local vector store.** ChromaDB persists to a local directory and rebuilds from the playbook files on restart. This is an MSP-scale internal tool, not a distributed system.

## Deploy

A `Dockerfile` and `railway.json` are included. The container runs `start.sh`, which validates config, ingests playbooks, and serves on `$PORT` (default 8100); Railway health-checks `/api/health`. ChromaDB persistence is created at runtime — mount a volume if you want it to survive restarts without re-ingesting.

## Project structure

```
gone-phishing/
├── server/
│   ├── app.py                 # FastAPI app, endpoints, UI mount, rate limits
│   ├── config.py              # single-source config + startup validation
│   ├── vector_store.py        # ChromaDB ingest + semantic search
│   ├── llm.py                 # prompt assembly + plan/chat generation (provider-agnostic)
│   ├── cw_rest.py             # ConnectWise direct-REST client (the live path)
│   ├── cl_app.py              # Chainlit integration (optional)
│   ├── adapters/              # BYOM: base ABC + anthropic / openai / gemini / ollama
│   └── tools/
│       ├── irp_tools.py       # search / plan / list, callable as MCP tools
│       ├── cw_tools.py        # ConnectWise via an MCP server you supply (optional)
│       └── n8n_tools.py       # N8N webhook triggers (fire-and-forget)
├── tests/                     # 61 tests across 5 modules
├── scripts/generate_scenarios.py  # pure-Python, seeded scenario generator
├── playbooks/                 # 11 ingested .md playbooks (+ skipped README/template)
├── web/index.html             # built-in single-file chat UI
├── data/scenarios.json        # 2,000 generated scenarios
├── n8n/                       # bundled escalation workflow
├── docs/                      # architecture.md, WIRING.md, LikeC4 model
└── .env.example
```

## Related work

- **Methodology:** the context-layering setup I used to build this lives in [claude-harness-starter](https://github.com/jaceryan5150/claude-harness-starter) — identity / rules / memory / project context separated by how fast each changes.

## Contributing

Issues and PRs welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). Most useful right now:

- More NIST 800-61-aligned playbooks for other verticals (healthcare, finance, legal, manufacturing)
- New BYOM adapters (Bedrock, Mistral, OpenAI-compatible endpoints)
- Compliance packs (state-specific breach-notification rules, sector frameworks)
- An actual eval harness that scores plan quality — the gap named above

Open an issue first for anything substantial.

## License

MIT — see [LICENSE](LICENSE). Fork freely; attribution appreciated, not required.

---

*Built by [Jace Ryan](https://github.com/jaceryan5150) for the MSP tired of opening a 2 AM PDF to remember what to do next.*
