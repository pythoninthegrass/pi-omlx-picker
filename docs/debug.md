# Debugging

Structured logs are written to:

```text
~/.pi/packages/pi-omlx-picker/log/provider-debug.log
```

The bridge emits normalized incomplete-stop facts on Pi's shared event bus:

```text
pi-omlx-picker:incomplete-stop
```

The payload is bounded and contains derived facts only, not raw branch messages
or workflow/task guesses.

`/omlx-status` also summarizes the active Pi session branch: session file/id,
message and token counts, last assistant stop diagnosis, recent stop anomalies,
and recovery-message counts. This is intended to make "agent stopped instead of
writing/editing" failures diagnosable without manually opening the JSONL first.
