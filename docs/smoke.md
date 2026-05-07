# Live Smoke Testing

With an OMLX server running:

```sh
deno task smoke:omlx
```

The smoke checks `/models/status`, one reasoning model, one non-thinking model,
and a tool-flow request. Override model selection when needed:

```sh
OMLX_BASE_URL=http://127.0.0.1:8008/v1 \
OMLX_API_KEY=local \
OMLX_REASONING_MODEL=Qwen3.6-27B-MLX-8bit-Ultra \
OMLX_NON_THINKING_MODEL=some-non-thinking-model \
deno task smoke:omlx
```

Each run writes proof to:

```text
./log/smoke-test/<timestamp>.json
```
