# Getting Started

## Prerequisites

- Docker must be installed and running.
- An LLM endpoint supported by LiteLLM.
- Platform credentials when using HackTheBox or FlagYard.

## Install

```bash
curl -sSL https://idor.lol | bash
```

For development, see [[Development]].

## Configure an LLM

```bash
export BINARYPILOT_LLM="openai/gpt-5.4"
export LLM_API_KEY="your-api-key"
```

Local providers can use `LLM_API_BASE`, for example `http://localhost:11434` for Ollama or another compatible server. See [[Configuration]] for provider-specific settings.

## Run an integrated challenge

```bash
binarypilot --challenge https://app.hackthebox.com/challenges/15
binarypilot --challenge "Lame" --platform htb
binarypilot --challenge "Web 01" --platform flagyard
```

URLs identify the platform automatically. A challenge name needs `--platform`.

## Run headlessly

Use `-n` / `--non-interactive` in CI or on a server: 

```bash
binarypilot -n --challenge https://app.hackthebox.com/challenges/15
```

The process exits non-zero on infrastructure, budget, or solve failure. Reports are still written to disk.

## Resume a run

The TUI prints a resume hint when a run exits. Use it to continue from the saved state:

```bash
binarypilot --resume 2026-08-03-lame
```

A resumed run cannot be combined with a new `--target` or `--challenge`.

## View results

```bash
binarypilot view
binarypilot view <run-name>
```

The local viewer binds to `127.0.0.1` and exposes reports, writeups, transcripts, and findings.
