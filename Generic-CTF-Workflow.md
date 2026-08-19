# Generic CTF Workflow

Generic mode is the universal entrypoint for challenges that are not resolved through HackTheBox or FlagYard. There is no separate `--ctf` switch: BinaryPilot infers the generic flow from `--target` and your instruction.

## Basic usage

```bash
binarypilot \
  --target http://challenge.example:8080 \
  --instruction "Enumerate the web app, recover the flag, and verify it matches CTF{...}."
```

The target can be a URL, domain, IP address, local directory, repository, archive, or another supported target.

## Use an instruction file

Put the full challenge brief in a file when it includes scope, credentials, hints, or a detailed expected flag format:

```bash
binarypilot \
  --target ./challenge-files \
  --instruction-file ./solve-plan.md
```

A good instruction states:

1. The objective.
2. The in-scope target and constraints.
3. Credentials or known information.
4. The expected flag format.
5. What must be verified before declaring success.

## Examples

### Web target

```bash
binarypilot \
  --target http://10.10.10.25:8080 \
  --instruction "Find the flag in the web service. Stay in scope and verify CTF{...}."
```

### Local binary

```bash
binarypilot \
  --target ./challenge \
  --instruction "Analyze the binary, exploit it locally if needed, and recover the flag in CTF{...} format."
```

### Source repository

```bash
binarypilot \
  --target https://github.com/example/ctf-challenge \
  --instruction "Audit the challenge source and reproduce the intended solve path."
```

## Generic mode limitations

Generic mode does not use HTB/FlagYard challenge metadata or submission APIs. When the CTF has no integrated submission endpoint, BinaryPilot records the recovered flag and reproducible solve steps in the final report for manual submission.

## Scope modes

For code targets, `--scope-mode {auto,diff,full}` and `--diff-base COMMIT` control how much source is considered. These options apply to `--target` flows, not `--challenge` resolution.
