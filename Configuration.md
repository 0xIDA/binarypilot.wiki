# Configuration

Configuration can be supplied through environment variables or persisted in `~/.binarypilot/cli-config.json`.

## LLM

```bash
export BINARYPILOT_LLM="openai/gpt-5.4"
export LLM_API_KEY="sk-..."
export LLM_REASONING_EFFORT=high
```

BinaryPilot uses LiteLLM, so supported provider routes can be used, including `anthropic/...`, `vertex_ai/...`, `azure/...`, `bedrock/...`, `ollama/...`, and `litellm/...`.

Common provider variables:

| Provider | Variables |
| --- | --- |
| OpenAI / Anthropic | `LLM_API_KEY` or provider-specific key |
| Vertex AI | `GOOGLE_APPLICATION_CREDENTIALS` |
| Azure OpenAI | `AZURE_API_KEY`, `AZURE_API_BASE`, `AZURE_API_VERSION` |
| Local model | `LLM_API_BASE` plus the server's credentials |

Optional runtime controls:

| Variable | Purpose |
| --- | --- |
| `LLM_TIMEOUT` | Per-call HTTP timeout in seconds; default `300` |
| `LLM_DISABLE_STREAMING=1` | Disable streaming for providers that need it |
| `LLM_EXTRA_HEADERS` | JSON object of additional HTTP headers |
| `BINARYPILOT_REASONING_EFFORT` | Reasoning effort pass-through where supported |
| `BINARYPILOT_DEDUPE_MODEL` | Model override for finding deduplication |

## Runtime and sandbox

```bash
export BINARYPILOT_IMAGE="ghcr.io/0xida/binarypilot-sandbox:<version>"
export BINARYPILOT_RUNTIME_BACKEND=docker
```

The default sandbox image matches the installed CLI version. Override it only when you need a pinned or custom image.

## Platform credentials

See [[HTB and FlagYard]] for `HTB_TOKEN`, `HTB_VPN_OVPN`, and FlagYard credentials.

## Config file

Use `--config PATH` to load a different JSON configuration file, which is useful for CI or multiple identities on one machine:

```bash
binarypilot --config ./ci-binarypilot.json --target ./challenge --instruction-file ./solve.md
```
