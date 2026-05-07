# Pi OMLX Bridge

> Forked from [PeachlifeAB/pi-omlx-picker](https://github.com/PeachlifeAB/pi-omlx-picker) by [David Åberg](https://github.com/PeachlifeAB).

Pi extension that registers an `omlx` provider from a live OMLX server and maps
OMLX `model_settings.json` metadata into Pi-native model behavior.

The runtime package id is still `pi-omlx-picker` for compatibility with existing
installs, logs, and event names.

Model switching stays native: use Pi's built-in `/model` command. This package
does not ship a second model picker.

## Install

```bash
pi install git:github.com/pythoninthegrass/pi-omlx-picker@main
```

## Configure

Copy `.env.example` to `.env` or export these in your shell:

```bash
export OMLX_BASE_URL="http://127.0.0.1:8000/v1"
export OMLX_API_KEY="omlx-..."
```

Both are required. If either is missing, the provider is not registered.

By default the bridge reads OMLX settings from:

```text
~/.omlx/model_settings.json
```

Override that path with:

```sh
export OMLX_MODEL_SETTINGS_PATH="/path/to/model_settings.json"
```

## What Gets Mapped

The bridge maps only Pi-supported provider fields into Pi:

- `display_name` -> Pi model `name`
- `max_context_window` -> Pi `contextWindow`
- `max_tokens` -> Pi `maxTokens`
- `model_type_override: "vlm"` -> Pi text+image input capability
- OMLX thinking metadata -> Pi native thinking allowance/level

The provider also tells Pi to send OMLX request limits as `max_tokens`, not
OpenAI's newer `max_completion_tokens`, because OMLX validates the former.

Other OMLX settings remain bridge metadata and are shown in `/omlx-status`.
The durable field reference is [docs/OMLX_MODEL_SETTINGS.md](docs/OMLX_MODEL_SETTINGS.md).

## Command

- `/omlx-status` - silently refreshes the catalog, then shows connection health,
  current session trail, active model mapping, OMLX settings, runtime token
  metrics, task budget state, and recovery diagnostics.

The old `/omlx`, `/omlx-refresh`, and `/omlx-doctor` command surface has been
removed. Use native `/model` for selection and `/omlx-status` for bridge
diagnostics.

## Runtime Behavior

The bridge tracks basic per-model generation speed from request start to
assistant `message_end` when token usage is available. It also supports a
Pi-only optional `task_budget_tokens` field in `model_settings.json`; this is not
an OMLX setting, and is documented separately in the field reference.

Recovery is bounded and Pi-native. The bridge retries protocol-boundary garbage,
thinking-only/empty assistant stops, invalid-tool-call fallout, and short visible
"let me write/edit/run..." stops that promise a tool action but emit no Pi tool
call. Recovery turns set `thinking_budget: 0` and request
`enable_thinking=false`/`preserve_thinking=false`. `/omlx-status` reports when
OMLX `forced_ct_kwargs` blocks the chat-template portion of that override.

The footer stays quiet unless an OMLX model is active or there is an actionable
OMLX error.

## Debugging

See [docs/debug.md](docs/debug.md) for log locations, the incomplete-stop event bus payload,
and `/omlx-status` session diagnostics.

## Live Smoke

See [docs/smoke.md](docs/smoke.md) for how to run the live smoke suite and override model
selection.

## Local Qwen3.6 Lane Note

See [docs/qwen.md](docs/qwen.md).
