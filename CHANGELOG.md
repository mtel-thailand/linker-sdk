# Changelog

Client-visible changes to the Linker API. Versions are `vYYYY.MM.DD.N`: the UTC deploy date and the deploy number of that day.

## v2026.12.10.3 — 2026-12-10

`thinking: {"type": "between_tools"}` and `thinking: disabled` on `claude-opus-5` now follow the Claude Messages API. Each rule copies a direct Claude API answer of 2026-12-10. Refused requests are answered at once (about 0.1 s) and use no tokens. GPT and Gemini routes are unchanged.

### Changed

- **`thinking: {"type": "between_tools"}`** is now recognised. Before, every model returned HTTP 400 `unsupported thinking type`.
  - On every model except `claude-sonnet-5-5`: HTTP 400 `"thinking.type.between_tools" is not supported for this model.` (the Claude API message).
  - On `claude-sonnet-5-5` at effort `xhigh` or `max`: HTTP 400 `output_config.effort 'max' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.` (the Claude API message).
  - On `claude-sonnet-5-5` at no effort, `low`, `medium` or `high`: HTTP 400 `"thinking.type.between_tools" is not supported through Linker yet. ...`. The Claude API accepts this request, but Linker cannot pass it upstream yet (#10). To reduce thinking on this model, send `thinking: {"type": "adaptive"}` with a low `output_config.effort`.

### Changed (breaking)

- **`thinking: disabled` on `claude-opus-5` at effort `xhigh` or `max`** returns HTTP 400 `output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.` Before: HTTP 200. At no effort or `high` it is still accepted, as on the Claude API.

### Which models accept which thinking-off type (Claude API, 2026-12-10)

| Model | `between_tools` | `disabled` |
| --- | --- | --- |
| `claude-sonnet-5-5` | API: effort `high` or below. Linker: not yet (#10) | 400 |
| `claude-haiku-5-5`, `claude-opus-5` | 400 | effort `high` or below |
| `claude-sonnet-5`, `claude-opus-4-8`, `claude-sonnet-4-6`, `claude-haiku-4-5` | 400 | accepted |
| `claude-opus-5-5`, `claude-fable-5-1`, `claude-fable-5-2` | 400 | 400 |

### Known limits

- #10 stays open: Linker cannot send `between_tools` upstream yet, so Sonnet 5.5 clients cannot turn up-front thinking off through Linker.

## v2026.12.10.2 — 2026-12-10

Claude effort and thinking now follow the Claude Messages API. Each rule copies a direct Claude API answer of 2026-12-10. Refused requests are answered at once (about 0.1 s) and use no tokens. GPT and Gemini routes are unchanged.

### Changed (breaking)

- **`thinking: {"type": "disabled"}` now returns HTTP 400 where the Claude API refuses it.** Before: HTTP 200.
  - `claude-opus-5-5` (any effort), `claude-fable-5-1`, `claude-fable-5-2`: `"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.`
  - `claude-sonnet-5-5` (any effort): `To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. ...`
  - `claude-haiku-5-5` at effort `xhigh` or `max`: `output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.`
- Still accepted (HTTP 200), as on the Claude API: `thinking: disabled` on `claude-haiku-5-5` at no effort, `medium` or `high`, and on `claude-sonnet-5` at any effort.

### Changed

- **Effort values** (`output_config.effort`, `effort`, `reasoning_effort`) must be `low`, `medium`, `high`, `xhigh` or `max`, in lower case. Any other value, for example `none`, an empty string or `HIGH`, returns HTTP 400 `output_config.effort: Input should be 'low', 'medium', 'high', 'xhigh' or 'max'`. `none` is not mapped to `low`: send `low` for the lowest effort.
- **`xhigh` on `claude-opus-4-6` and `claude-sonnet-4-6`** returns HTTP 400 `This model does not support effort level 'xhigh'. Supported levels: high, low, max, medium.` Before, the request went upstream.
- **No effort value:** unchanged. The model default applies (`medium` on Opus 5.5 and Haiku 5.5, `high` on other models).

### Fixed issues

- #4 Claude: decide how to handle `output_config.effort "none"`.

### Known limits

- `thinking: {"type": "between_tools"}` is not supported yet (#10). Sonnet 5.5 clients cannot turn up-front thinking off through Linker until it is.

## v2026.12.10.1 — 2026-12-10

GPT routes now follow the official OpenAI API more closely. Claude and Gemini routes are unchanged.

### Changed

- **`POST /v1/responses`**
  - A request without `store` is accepted and treated as `"store": false`. Before: HTTP 400.
  - A string `input` is accepted and treated as one user message. Before: HTTP 400.
  - The JSON response returns the `prompt_cache_key` that the client sent. Before: a random value.
  - `"store": true` is still refused with HTTP 400.
- **`POST /v1/messages` on GPT models:** `thinking: {"type": "disabled"}` now sends effort `low`. Before: HTTP 400 `upstream rejected request`. GPT has no `none` or `minimal` effort.
- **HTTP 503 on GPT when no capacity is free** now has a `Retry-After` header: the number of seconds until capacity is probably free.
- `/p/openai/v1/responses` (passthrough) is unchanged. It needs `"stream": true`. Without it, the answer is HTTP 400.

### Notes

- `instructions` is optional on `/v1/responses`.
- The model `codex-auto-review` is not served.
- The Responses image tool can return other image formats and sizes than the ones requested.

### Open issues

Claude request errors found this week are tracked in #1 to #9. This version does not fix them.
