# Changelog

Client-visible changes to the Linker API. Versions are `vYYYY.MM.DD.N`: the UTC deploy date and the deploy number of that day.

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
