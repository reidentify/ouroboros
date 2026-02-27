# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Ouroboros is a self-modifying AI agent (Python 3.10+). It runs on Google Colab with Telegram as its UI, but the test suite and dev tooling run fully offline.

### Dev commands

All dev commands are defined in `Makefile`:

- **Tests:** `make test` (or `make test-v` for verbose) — runs 129 smoke tests; no API keys needed.
- **Lint:** `ruff check .` — configured in `pyproject.toml` (ruff rules: E/F/W/I, ignoring E501). The codebase currently has ~148 pre-existing lint warnings (mostly import ordering); these are expected.
- **Health:** `make health` — has a pre-existing bug in `ouroboros/review.py` (`compute_complexity_metrics` signature issue). Not blocking for development.

### Gotchas

- `$HOME/.local/bin` must be on `PATH` for `pytest` and `ruff` installed via `pip install --user`.
- The full application (`colab_launcher.py`) requires Google Colab environment (`google.colab` imports) and API keys (`OPENROUTER_API_KEY`, `TELEGRAM_BOT_TOKEN`, `GITHUB_TOKEN`, `TOTAL_BUDGET`). It cannot be started locally without mocking those imports.
- Offline core functionality (tool registry, LLM client init, memory, context builder, agent Env) can be exercised directly via Python imports from `ouroboros/`.
- `playwright install` is needed if browser automation tools are to be tested locally.
