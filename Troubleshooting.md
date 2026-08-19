# Troubleshooting

## Docker or sandbox startup

Confirm Docker is running and check the selected image:

```bash
docker info
binarypilot --version
echo "$BINARYPILOT_IMAGE"
```

The first run pulls the sandbox image matching the installed CLI version. Set `BINARYPILOT_IMAGE` if you need a specific or private image.

## Missing credentials

- Set `LLM_API_KEY` (or the provider's supported credentials).
- Set `HTB_TOKEN` for HackTheBox.
- Set `FLAGYARD_USERNAME`/`FLAGYARD_PASSWORD` or `FLAGYARD_ACCESS_TOKEN` for FlagYard.
- Use `HTB_VPN_OVPN` only for HTB machine-style targets.

## Target not found

For integrated challenges, URLs are preferred. If using a name, provide `--platform` and use the exact challenge name; ambiguous matches fail loudly instead of silently selecting a near match.

For an unintegrated CTF, use `--target` plus `--instruction`; do not use a separate CTF mode flag.

## Machine does not respond

Check that the correct HTB VPN product profile is supplied. The profile is mounted into the sandbox and the container starts its own OpenVPN client. Challenge Docker instances do not need a VPN.

## Run stopped or hit a limit

Resume a saved run or raise the relevant limit:

```bash
binarypilot --resume <run-name>
binarypilot --max-turns 1000 --max-budget 10.00 --challenge <name-or-url>
```

## Where to find artifacts

Look under `binarypilot_runs/<run-name>/` for `solve_report.md`, `writeups/`, `transcript.json`, `findings.sarif`, and `vulnerabilities.json`.
