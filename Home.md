# BinaryPilot

BinaryPilot is an autonomous CTF solver. Give it a HackTheBox or FlagYard challenge, or point it at any CTF target with a clear instruction. It coordinates specialist agents, verifies candidate flags, and writes reproducible solve reports.

## Start here

- [[Getting Started]] — install and run your first solve
- [[Generic CTF Workflow]] — use BinaryPilot with any target and instructions
- [[HTB and FlagYard]] — platform-specific flows and credentials
- [[Configuration]] — LLM and runtime settings
- [[CLI Reference]] — complete command-line options

## Core commands

```bash
# Integrated platform challenge
binarypilot --challenge "Lame" --platform htb

# Any CTF target
binarypilot \
  --target http://challenge.local:8080 \
  --instruction "Find and verify the flag. Expected format: CTF{...}."

# Headless / CI mode
binarypilot -n --challenge https://app.hackthebox.com/challenges/15

# Inspect the latest run
binarypilot view
```

## What a run produces

Runs are stored in `binarypilot_runs/<run-name>/` and include the consolidated report, transcripts, state, findings, and verified writeups.

> [!WARNING]
> Only run BinaryPilot against targets you own or are authorized to test. Follow the CTF platform's rules of engagement.

## Project links

- [Source repository](https://github.com/0xIDA/binarypilot)
- [Issue tracker](https://github.com/0xIDA/binarypilot/issues)
