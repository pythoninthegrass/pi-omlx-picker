# Local Qwen3.6 Lane Note

A local Pi/OMLX failure that consumed roughly a day of debugging turned out to
be a template/tool-parser lane issue, not just a thinking-budget issue.

What finally fixed the local `qwen36-haiku` lane:

- copy `$HOME/models/qwen36-opus/chat_template.jinja`
  to `$HOME/models/qwen36-haiku/chat_template.jinja`
- keep haiku on the same XML tool-call template shape as opus for Pi agentic use

Current local proof:

- the two files are byte-identical
- shared SHA-256: `a31e6a4bd67c97172b2ed4f4cdd59313f717db2e7ff5f5b417a2550aaab9eb5b`

Important boundary:

- this is a local OMLX/Qwen runtime note
- do not treat it as a generic guarantee that the bridge alone fixes bad tool-call lanes
- if a sibling lane works and one lane repeatedly stops with thinking-only/no-tool turns,
  inspect the model chat template and runtime parser first
