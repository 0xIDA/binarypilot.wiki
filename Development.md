# Development

## Setup

```bash
git clone https://github.com/0xIDA/binarypilot.git
cd binarypilot
uv sync
uv run pre-commit install
```

`make setup-dev` is an alias for the setup steps.

## Checks

```bash
make format lint type-check security
uv run pytest tests -q
```

Use `make check-all` for the full check set.

## Skills

Skills are Markdown playbooks under `binarypilot/skills/<category>/<name>.md`. Follow the existing frontmatter and actionable-command format. Avoid GUI-only workflows.

## Pull requests

- Keep each change scoped.
- Add tests for new behavior.
- Run formatting, lint, type-check, security checks, and tests.
- Explain what changed and why.

## Commit style

Use a short imperative summary, for example:

```text
Docs: clarify generic CTF workflow
```

## Sandbox image

The runtime image tag follows the installed package version. When bumping `pyproject.toml`, publish the matching `ghcr.io/0xida/binarypilot-sandbox:<version>` image before users upgrade.
