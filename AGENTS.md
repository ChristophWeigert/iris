## Checks

What the Validate workflow's `tests` job runs (the workflow also runs hassfest and the HACS action):
`pip install -r requirements_test.txt`, then `ruff check . && mypy && pytest --cov`. `ruff` and `mypy` run anywhere;
`pytest` needs Linux, macOS, WSL or Docker, because Home Assistant doesn't run on native Windows.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one root `GLOSSARY.md` plus `docs/adr/`. See `docs/agents/domain.md`.
