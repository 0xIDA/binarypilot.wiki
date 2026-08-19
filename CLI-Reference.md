# CLI Reference

```text
binarypilot [FLAGS]
```

## Target selection

| Flag | Meaning |
| --- | --- |
| `--challenge NAME_OR_URL` | Integrated CTF challenge. URL auto-detects HTB or FlagYard; a name needs `--platform`. |
| `--platform {flagyard,htb}` | Platform for a named `--challenge`. |
| `--target TARGET` | Generic target: URL, IP, local path, repository, archive, or another supported target. |
| `--target-list PATH` | Target list for legacy/pentest flows. |
| `--instruction TEXT` | Objective, constraints, hints, credentials, and expected flag format. |
| `--instruction-file PATH` | Read the instruction from a file. |

`--challenge` is exclusive with `--target`, `--target-list`, and `--resume`.

## Behavior

| Flag | Default | Meaning |
| --- | --- | --- |
| `-m`, `--scan-mode {quick,standard,deep}` | `deep` | Solve intensity and delegation depth. |
| `-n`, `--non-interactive` | interactive | Disable the TUI for CI or servers. |
| `--max-turns N` | `500` | Per-agent turn ceiling. |
| `--max-budget USD` | unset | LLM cost ceiling across a run. |
| `--resume RUN_NAME` | — | Continue a saved run. |
| `--scope-mode {auto,diff,full}` | `auto` | Scope mode for code targets. |
| `--diff-base COMMIT` | — | Baseline commit for diff scope. |
| `--config PATH` | `~/.binarypilot/cli-config.json` | Alternate config file. |
| `--update` | — | Update the CLI from PyPI. |
| `-v`, `--version` | — | Print the installed version. |

## URL shapes

```text
https://ctf.flagyard.com/labs/<lab_id>
https://ctf.flagyard.com/labs/<lab_id>/challenges/<challenge_id>
https://app.hackthebox.com/challenges/<id>
https://app.hackthebox.com/machines/<name_or_id>
https://app.hackthebox.com/sherlocks/<id>
```

## Examples

```bash
binarypilot --challenge "Lame" --platform htb
binarypilot --target http://challenge.local:8080 --instruction "Find CTF{...}."
binarypilot -n --challenge https://app.hackthebox.com/challenges/15
binarypilot --resume 2026-08-03-lame
binarypilot view
```
