# Contributing to Gone-Phishing

Thanks for your interest in contributing. This is a focused project — an AI-powered IRP engine for MSPs — and contributions that match that focus are most welcome.

## Before opening a PR

**Open an issue first** if you're proposing anything substantial: a new feature, a new BYOM adapter, a new playbook category, a structural refactor. The issue keeps the design discussion in public and avoids wasted effort.

**Trivial changes** (typo fixes, small doc improvements, minor bug fixes) can go straight to PR.

## Particularly welcome contributions

- **Additional NIST 800-61 aligned playbooks** — different verticals (healthcare, finance, legal, manufacturing). Drop a `.md` file in `playbooks/` following the structure documented in the README's *"Adding playbooks"* section.
- **New BYOM adapters** — Anthropic Bedrock, Mistral, Cohere, custom OpenAI-compatible endpoints. Follow the pattern in `server/adapters/base.py` + the existing four adapters (`anthropic_adapter.py`, `openai_adapter.py`, `gemini_adapter.py`, `ollama_adapter.py`). Add tests to `tests/test_adapters.py`.
- **Compliance pack contributions** — state-specific breach notification requirements, sector-specific frameworks beyond NIST 800-61. These can be playbooks, prompt-template additions, or post-processing logic.
- **Test corpus extensions** — more MITRE technique coverage, sector-specific scenarios. Use `scripts/generate_scenarios.py` as the starting point; deterministic generation is required.
- **Security hardening** — see [SECURITY.md](SECURITY.md) for the report-first path. Hardening PRs are welcome via the standard flow once a vulnerability is acknowledged.

## Local dev setup

```bash
git clone https://github.com/jaceryan5150/gone-phishing.git
cd gone-phishing

# Optional but recommended: virtual env
python -m venv .venv
source .venv/bin/activate

# Install deps + dev deps
pip install -r requirements.txt
pip install pytest httpx

# Configure
cp .env.example .env
# Edit .env — at minimum set your LLM provider's API key

# Run the server
cd server
python app.py
# → http://localhost:8100
```

## Running tests

```bash
pytest tests/ -v
```

All 60 tests must pass before merging. New features must add tests; new bug fixes must add a regression test.

The tests use fixtures in `tests/conftest.py` for shared setup (temp ChromaDB instances, TestClient configuration). Don't reach around the fixtures — extend them if you need new shared state.

### What the tests verify

The test suite is intentionally behavior-focused, not syntax-focused. *"Does the ransomware query rank the ransomware playbook first?"* is a test. *"Does this function return a dict?"* is not. Match this style in your contributions.

## Code style

- **Python 3.11+** required.
- **Black** for formatting (`black .`).
- **Ruff** for linting (`ruff check .`).
- **Type hints** on all public functions. `mypy` is not currently strict but new code should type-check cleanly.
- **Imports**: stdlib → third-party → local, with blank lines between groups.

If you're not sure about style, mimic the file you're editing.

## Commit message conventions

- Imperative mood, present tense (`Add Mistral adapter`, not `Added Mistral adapter`)
- Subject line under 72 chars
- Body explains *why*, not *what* (the diff shows what)
- For AI-assisted commits, include `Co-Authored-By:` footer (per [Anthropic's recommendation](https://github.com/anthropics/claude-code))

Example:
```
Add Mistral adapter

Mistral's chat-completion API is OpenAI-compatible enough that we can
extend OpenAIAdapter rather than write from scratch. The base_url and
default model differ; everything else is identical.

Tests use a recorded fixture (tests/fixtures/mistral_response.json)
since Mistral doesn't offer a free tier suitable for CI.

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
```

## Pull request checklist

Before opening a PR, confirm:

- [ ] Tests pass locally (`pytest tests/ -v`)
- [ ] New features have tests; bug fixes have regression tests
- [ ] Code is formatted (`black .`)
- [ ] No lint errors (`ruff check .`)
- [ ] Commit messages follow the conventions above
- [ ] If you added a dependency, it's in `requirements.txt` with a pinned version
- [ ] If you changed config, `.env.example` is updated
- [ ] If you changed user-facing behavior, the README is updated
- [ ] If you added a new failure mode, [SECURITY.md](SECURITY.md) is updated if relevant

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE) of this project. No CLA required.

## Code of Conduct

Be civil. Disagree with the work, not the person. If you wouldn't say it in a job interview, don't say it in a PR review.

This is a small project maintained by one person on the side. Patience appreciated; abuse will get you muted.
