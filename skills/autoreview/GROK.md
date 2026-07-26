# Grok Build engine (parked feature)

Branch: `feature/autoreview-grok-engine` on `solidfox/agent-skills` (fork of `openclaw/agent-skills`).

## Usage

```bash
skills/autoreview/scripts/autoreview --engine grok --mode commit --commit HEAD
export AUTOREVIEW_ENGINE=grok
export GROK_BIN=$HOME/.grok/bin/grok
```

## Notes

- Headless: `grok --prompt-file … --json-schema <schema> --output-format json`
- Envelope field: `structuredOutput` (camelCase)
- Prefer strict `--tools` allowlist over denylist (agent-build can fail on unsatisfied optional tools)
- Not yet merged upstream; this branch parks the work for a future PR
