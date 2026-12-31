# Changelog

## v2026.12.31.1 — 2026-12-31

Gemini images: `POST /p/gemini/v1beta/models/<model>:generateContent`.

- Fixed #40: `gemini-3-pro-image` could return HTTP 500 before generation when `generationConfig.topP` was set. It now applies the requested value before generation.
- Fixed #41: `gemini-nano-banana-3` could return HTTP 500 after generating an image with `generationConfig.imageConfig.imageSize` set to `8K`. It now returns the original image without a second generation request.

Live checks on 2026-12-31: `topP: 0.7` returned a 1408 × 768 JPEG. The first 8K download timed out after generation. A separate square 8K request returned an 8192 × 8192 JPEG. Both downloaded images returned HTTP 200 and decoded successfully.

## v2026.12.30.1 — 2026-12-30

Claude Messages: `POST /p/anthropic/v1/messages` and `POST /v1/messages`. These changes apply to supported Claude models. Feature availability depends on the model.

- Document citations now work without a server tool. JSON replies include source locations. Streams send `citations_delta`. Keep the citations when you replay the assistant reply.
- Linker now forwards `strict: true` with the original tool schema (#3). Previously, Linker checked the setting but did not request enforcement. Unsupported schema keywords can now cause HTTP 400. Do not run unfinished tool calls.
- A valid `system` message after a complete user turn keeps its role (#28). Previously, Linker converted it to labelled user text. Some legacy placements still use that fallback.
- You can now add or remove custom tools and MCP references between turns (#26, #27). You can also set `context_management.edits` to clear old tool results or trigger compaction (#15).
- For an on-demand summary, send `compaction: {"type":"summarize"}` without `context_management`. Replay the signed block unchanged. If `usage.iterations` is present, sum those entries instead of adding them to the top-level counts.

Live checks used `claude-haiku-5-5`. Citations and strict tool calls worked in JSON and streaming replies. Context editing cleared two tool results. Threshold compaction paused with a summary, and signed replay preserved a fact. A system instruction produced the requested format, but not every instruction check matched. The MCP check covered an undeclared server, not a live connection.

## v2026.12.29.1 — 2026-12-29

Fixed #39 for Claude Messages (`POST /p/anthropic/v1/messages` and `POST /v1/messages`). A single empty `system` text block with `cache_control` could cause HTTP 502. Linker now treats it as an omitted system prompt. Cache settings on nonempty text and on the request itself stay in place.

This applies to all supported Claude models. Both JSON and streaming requests passed live checks on `claude-sonnet-5-5`. No client change is required.

## v2026.12.28.3 — 2026-12-28

`GET /p/gemini/v1beta/models` now lists eight models: the six existing image models and two audio models. Both use `POST /p/gemini/v1beta/models/<model>:generateContent` with the same authentication as images.

- `gemini-3.8-flash-tts` returns a WAV file for narration or two-speaker dialogue. Send up to 4,000 characters. For dialogue, use two different voices and up to 12 turns.
- `lyria-3-clip-preview` returns an MP3 clip from up to 1,000 characters of text. The duration can vary.
- Send one text-only user turn. Omit `generationConfig.responseModalities` or set it to `["AUDIO"]`. Decode the base64 `inlineData.data` in the response. Read `inlineData.mimeType` for the file type.
- Fixed #38. During the initial rollout, a clip shorter than 29 seconds could return HTTP 502 even if it decoded correctly. The change was rolled back. This release checks the decoded duration against the reported duration instead. Do not resend a request that reports `prompt sent: True`.
- Audio usage includes token counts when available. Missing audio cost data does not mean the cost is zero.

## v2026.12.25.2 — 2026-12-25

Gemini text is removed. Use a Claude or GPT model instead.

- `/p/antigravity/v1beta/interactions` and its old path `/v1beta/interactions` now return HTTP 404. This affects `gemini-3.8-flash`, `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-neon` and `gemini-4-hydrogen`. Before this release, requests to them failed with HTTP 502.
- Gemini image models on `/p/gemini` did not change. Claude and GPT routes did not change.

## v2026.12.23.1 — 2026-12-23

`POST /p/openai/v1/chat/completions` now returns a Chat completion instead of HTTP 404 for supported GPT requests. Set the OpenAI SDK base URL to `$LINKER_URL/p/openai/v1`. The root `/v1/chat/completions` path still returns 404.

- Send the full `messages` history with `store: false`. Linker adds no instructions or tools. It returns one choice as JSON or a stream. Set `stream_options.include_usage` to `true` for a final usage chunk with no choices.
- For function calls, append the assistant message and one text result per `tool_call_id`. Linker never runs client tools.
- Use `response_format` for structured output. Set either `max_completion_tokens` or `max_tokens`, not both. A token limit can produce `finish_reason: "length"`.

Verified with `gpt-6.3-astra` and OpenAI Python 2.54.0, including a streamed tool continuation and a PNG with a text file. This partially addresses #37. Stored responses and `previous_response_id` remain unavailable.

## v2026.12.22.6 — 2026-12-22

Set the OpenAI SDK base URL to `$LINKER_URL/p/openai/v1`. The old `/v1/responses`, `/v1/models` and `/v1/images/generations` paths are deprecated. They use the same handlers and return `Deprecation` and `Link` headers without redirecting requests.

- `POST /p/openai/v1/responses` now returns JSON by default instead of requiring streaming. It accepts string input and returns client `metadata` and `prompt_cache_key` in JSON and stream events. Linker adds no instructions. Streams omit `response.metadata` and renumber later events.
- `GET /p/openai/v1/models` now returns `data[].id` instead of `models[].slug`. Update catalog readers. Reasoning levels remain available. The list omits `created`, so strict model validation can fail.
- Responses and Models now return a Linker `x-request-id`. HTTP errors include `error.message`, `type`, `param` and `code` without a top-level `type`. Error text can differ from the Platform.

Verified JSON and streaming with `gpt-6.3-astra` and OpenAI Python 2.54.0. This partially addresses #37. Use `store: false` and send history in `input`. Stored responses, `previous_response_id` and Chat Completions remain unavailable.

## v2026.12.22.5 — 2026-12-22

GPT models on Linker (verified with `gpt-6.3-astra`):

- `/p/openai/v1/messages` and `/v1/messages` no longer add a default instruction or insert separators between system text blocks. Include your own spaces and line breaks. Linker preserves `max` effort instead of reducing it to `xhigh`, forwards explicit tool strictness and returns refusal text (#35).
- Both Messages paths now forward supported user images and tool attachments instead of rejecting images or replacing tool data with text. Invalid sources and unsupported tool-result blocks return 400 with a location. Model support varies (#17, #35).
- `/v1/responses` now preserves compatible streaming requests byte for byte. Valid incomplete JSON responses return HTTP 200 with available output instead of 502. Check `status` and `incomplete_details` (#36).

For unmodified streaming on `/v1/responses` or `/p/openai/v1/responses`, send list input, `"stream":true` and `"store":false`. GPT Messages still does not enforce `max_tokens` or `stop_sequences`.

## v2026.12.22.4 — 2026-12-22

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) now accepts `claude-fable-5-1` again. Previously, requests for this ID returned 404. Select `claude-fable-5-1` or `claude-fable-5-2` by the exact ID. The other six models and client authentication are unchanged (#5, #21).

For Fable 5.1, omit `thinking` or use `{"type":"adaptive"}`. Omit `temperature` or set it to 1. Forced tool choices (`any` and `tool`) return 400.

## v2026.12.22.3 — 2026-12-22

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) now accepts `claude-opus-5-6` and `claude-sonnet-5-6`. Both IDs previously returned 404. The five existing models remain available (#5, #21).

Omit `thinking` or use `{"type":"adaptive"}`. Set `output_config.effort` to `low` to minimize thinking. Omit `temperature` or set it to 1. Use `tool_choice` of `auto` or `none`. Forced choices return 400.

## v2026.12.22.2 — 2026-12-22

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on `claude-opus-4-8`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5` and `claude-fable-5-2`:

- Linker preserves client system text that begins with the reserved billing prefix (#14).
- A duplicate attempt could hide the original model denial. Linker now sends at most one upstream Messages request per turn and preserves the original 400 or 404 reason (#6).

The model list and client authentication are unchanged.

## v2026.12.22.1 — 2026-12-22

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on `claude-opus-4-8`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5` and `claude-fable-5-2`:

- Linker now returns HTTP 502 `api_error` before sending content if the response model is missing or differs from the requested ID. Previously, Linker could return a substitute model with `x-mtel-fallback-model`.
- An empty reply with `stop_reason: "schema_enforcement_failed"` now returns HTTP 200 instead of 502. Check the stop reason before parsing the result.

This release does not change the model list.

## v2026.12.21.4 — 2026-12-21

Fixed #12: `GET /p/openai/v1/models` no longer lists `ultra` in `supported_reasoning_levels`. The catalog previously offered it for `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-astra`, `gpt-6-sol`, `gpt-5.6-sol` and `gpt-5.6-terra`.

`ultra` is a client preset, not an API effort. For maximum reasoning without automatic delegation, use `"reasoning":{"effort":"max"}` on `/v1/responses` or `/p/openai/v1/responses`. Linker forwards the requested effort unchanged. Explicit `ultra` requests still return HTTP 400.

## v2026.12.21.3 — 2026-12-21

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on `claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`, `claude-opus-4-8` and `claude-fable-5-2`:

- **Fixed #32.** Linker previously returned HTTP 400 for a `tool_reference` inside `tool_result.content`. Without tool search, a reference to a declared tool now becomes a text marker in the same position. It does not load or run the tool. With tool search, replay the original assistant search result instead.
- **Added direct web calls (#27).** `web_search_20260318`, `web_search_20260209`, `web_fetch_20260318`, `web_fetch_20260309` and `web_fetch_20260209` previously returned HTTP 400. They now work when the tool explicitly sets `"allowed_callers":["direct"]`. This disables dynamic filtering. Omitting this option on these five versions, using other caller settings or requesting `code_execution_*` still returns HTTP 400.

## v2026.12.16.7 — 2026-12-16

New provider route `/p/lumina` for media generation. Previously, the route returned 404. Use your Linker key. The client guide (`/llms.txt`, section "Lumina media") has the request fields and limits.

- **Images:** `POST /p/lumina/api/v3/images/generations` with `seedream-4.0`, `seedream-4.5`, `seedream-5.0-lite`, `seedream-5.0-pro` or `seedream-5.5`. The response has the image URL.
- **Video:** `POST /p/lumina/api/v3/contents/generations/tasks` with `seedance-1.0`, `seedance-1.0-fast`, `seedance-1.0-pro`, `seedance-2.0-mini`, `seedance-2.0`, `seedance-2.0-fast`, `seedance-2.5` or `seedance-2.5-flash`. Poll `GET` on the same path with `/{id}`.
- **Audio:** `POST /p/lumina/api/v1/audio/generations/tasks` with `seed-audio-1.0` or `seed-speech-2.0`. `GET /p/lumina/api/v1/audio/voices` lists the voice IDs for speech. Poll `GET` on the same path with `/{id}`.
- **Catalog:** `GET /p/lumina/api/v3/models` lists the 15 models. The catalog lists supported requests, not current availability.

Every accepted create request can spend credits. Send each request once. Do not send it again after a timeout or an unclear result. Only the key that created a task can read it.

Checked live on 2026-12-16 with one request per model at the cheapest settings: the five image models, both audio models, `seedance-1.0`, `seedance-1.0-fast`, `seedance-2.0-mini` and `seedance-2.5-flash` returned media.

Known problems:

- `seedance-2.0`, `seedance-2.0-fast` and `seedance-2.5`: the task ended with `GenerationFailed` (#29).
- `seedance-1.0-pro`: the roles `first_frame` and `last_frame` return 400, and two `reference_image` items returned 502 (#30).

## v2026.12.16.6 — 2026-12-16

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) for all served Claude models: a message with `role: "system"` in `messages[]` is now accepted in a conversation with more than one message. Previously, such a request returned HTTP 400 `native history role must be user or assistant`. Fixes #28.

Linker gives the system text to the model as user text with the label `[System]`, in the position where you put it. A system text between a tool call and its result goes after the result.

Still HTTP 400 before dispatch:

- a conversation whose first or last message, not counting system messages, is not a `user` message
- a system message with content that is not text

Checked live on `claude-haiku-5-5` without streaming.

## v2026.12.16.5 — 2026-12-16

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) now accepts Anthropic-defined tools on all five Claude models (#27, #26). Previously, every tool without `input_schema` returned 400 `only standard tools with input_schema are supported`, and tool search was skipped without an error.

- **You run the tool:** `memory_20250818`, `bash_20250124`, `text_editor_20250728`, `text_editor_20250124`, `computer_toolset_20260801`, `computer_20251124`, `computer_20250124`, `browser_toolset_20260801`, `wait_20261101`. Linker returns the `tool_use` call. Send the `tool_result` in the next request.
- **The Claude API runs the tool:** `web_search_20250305`, `web_fetch_20250910`, `advisor_20260301` and tool search (`tool_search_tool_regex_20251119`, `tool_search_tool_bm25_20251119` and the undated names). `defer_loading: true` now applies when the request has a tool search tool. Replay the whole assistant `content`, with its server tool blocks and citations, in the next request.
- **Model limits are those of the Claude API.** For example `text_editor_20250124` and `computer_20250124` return its 400 on the 5.x models, and `computer_20251124` works only on `claude-opus-4-8`.
- **Not supported yet:** `web_search_20260318`, `web_search_20260209`, `web_fetch_20260318`, `web_fetch_20260309`, `web_fetch_20260209`, every `code_execution_*` version and the MCP connector (`mcp_toolset`, `mcp_servers`). These return 400 with a message that names the type and #27. Use `web_search_20250305` and `web_fetch_20250910` until then.

## v2026.12.16.4 — 2026-12-16

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) for all served Claude models: consecutive messages with the same role now combine into one turn, as on the Claude API. Previously, `user, user` and `user, assistant, assistant, user` returned HTTP 400 `native history must alternate roles and start and end with user`. Block order, tool results and signed thinking are preserved. Invalid tool pairing and assistant prefill still return HTTP 400 before dispatch. Fixes #22.

## v2026.12.16.1 — 2026-12-16

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): `thinking: {"type": "disabled"}` now turns thinking off. Previously, Linker sent adaptive thinking instead, so `claude-haiku-5-5` still returned `thinking` blocks and could use all of a small `max_tokens` before any text. Fixes #23.

A request with no `thinking` field is unchanged: Haiku 5.5 thinks by default, as on the Claude API. To get text within a small `max_tokens`, send `disabled` or raise the limit. Models that refuse `disabled` still return 400.

## v2026.12.15.8 — 2026-12-15

Both `/v1/messages` and `/p/anthropic/v1/messages` now accept `claude-opus-4-8` alongside `claude-opus-5-5`. Previously, Opus 4.8 returned 404. No special header is required (#21).

Opus 4.8 supports named and `any` tool choices, including with adaptive thinking. Omit `temperature` or set it to 1. For thinking, use `adaptive` or `disabled`. Manual `enabled` thinking and unsupported temperature values return 400.

## v2026.12.15.7 — 2026-12-15

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2:

- Caching is opt-in. Linker now forwards `cache_control` instead of replacing caller settings. Omit `ttl` for five minutes, or request `5m` or `1h`. If you relied on automatic caching, add `cache_control` to eligible requests. Fixes #18.
- Linker preserves original image bytes and types, including images in tool results. Invalid images now return HTTP 400 instead of a successful response after resizing or text substitution. Valid large images can use more input tokens. Fixes #19.
- Replay the original assistant content in order. Keep signed thinking even when the visible text is empty. Linker now preserves redacted data and streaming signature fragments. Invalid signatures return HTTP 400 instead of silently losing the thinking block. Fixes #20.

## v2026.12.15.6 — 2026-12-15

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2: Linker stopped adding automatic one-hour cache writes (#18). During this first rollout step, requests could miss the cache even with an explicit breakpoint. The next release forwards caller settings. Usage counters and prices did not change.

## v2026.12.15.5 — 2026-12-15

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 now preserve native conversation roles for all clients instead of adding transcript instructions and role labels. This fixes extra input when history starts (#16). No special header is required.

Alternate user and assistant turns, starting and ending with a user. Preserve signed thinking blocks. Start the next user turn with one result for each tool call. Missing signatures and unmatched tool results return HTTP 400.

## v2026.12.14.9 — 2026-12-14

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`) on Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2: JSON and streaming replies now omit empty `context_management` placeholders and preserve actual edits. Previously, clients could receive null or empty edit lists. Responses now include a `request-id` header for Linker correlation, not an Anthropic ID. Streams now specify `text/event-stream; charset=utf-8`. This change does not alter thinking settings or token accounting. Fixes #15.

## v2026.12.14.8 — 2026-12-14

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): Linker now checks access to Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 before sending a request. Previously, selection could include a destination without access to the requested model. A known limit on one model no longer excludes other models. If no verified destination is available, Linker returns HTTP 503 with `Retry-After`. Linker does not replay requests. No client changes are required.

## v2026.12.14.7 — 2026-12-14

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 now use less built-in prompt text. Usage reports actual input counts instead of subtracting a fixed allowance. Linker preserves client system text, including an existing billing header, to prevent the HTTP 502 described in #14. No client changes are required.

## v2026.12.14.4 — 2026-12-14

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): restored the previous prompt handling for Haiku 5.5, Sonnet 5.5 and Opus 5.5 at 13:20 UTC after the HTTP 502 errors in v2026.12.14.3. No client change is needed. Investigation continues in #14.

## v2026.12.14.3 — 2026-12-14

Claude Messages (`/v1/messages` and `/p/anthropic/v1/messages`): a change reduced prompt overhead for Haiku 5.5, Sonnet 5.5 and Opus 5.5. Seven non-streaming Opus 5.5 requests returned HTTP 502 during rollout. The change was rolled back in v2026.12.14.4. See #14.

## v2026.12.11.5 — 2026-12-11

Claude route (`/v1/messages`), all Claude models. Fixes #11.

- **Timeout error type.** A Claude timeout now returns `error.type: "timeout_error"`, as the Claude API does. Before: `api_error`. The HTTP status (504) and the message (`claude worker timed out`) do not change. In a stream, the timeout arrives as `event: error` with the same body, after HTTP 200.
- **No 600 s limit on streams.** Before, every Claude request stopped after 600 s. Now only a request without streaming has the 600 s limit, as on the Claude API. A stream (`"stream": true`) stops only when no output arrives for 120 s, or after a 60-minute safety limit. During long silent phases, the stream sends `event: ping` about every 15 s.
- **Client action.** For long outputs (large `max_tokens`, long thinking, large tool inputs), send `"stream": true`. Code that checks `error.type == "timeout_error"` now matches Linker timeouts.

Client-visible changes to the Linker API. Versions are `vYYYY.MM.DD.N`: the UTC deploy date and the deploy number of that day.

## v2026.12.11.2 — 2026-12-11

One change to the key headers of the Gemini image routes under `/p/gemini`. Other routes are unchanged.

### Changed (breaking)

- **Key headers on `/p/gemini`**: send your Linker key in `Authorization: Bearer <key>` or `x-api-key: <key>`, as on the Claude and GPT routes. A key in `x-goog-api-key` now returns HTTP 401 `UNAUTHENTICATED` (`API key not valid`). Before (v2026.12.10.8): `x-goog-api-key` was also accepted.
  - Routes: `POST /p/gemini/v1beta/models/<model>:generateContent` and `GET /p/gemini/v1beta/models`.
  - You do not need a Google API key. Linker calls the image server with its own separate server key, and your key is not sent there.
  - A Google SDK sends its key in `x-goog-api-key`, so it needs a custom header. Plain HTTP works.
  - The Gemini Interactions routes (`/p/antigravity/v1beta/interactions`) are unchanged: they still take the Linker key in `x-goog-api-key`.

```sh
curl -sS -X POST --max-time 900 \
  "https://linker.mtel.cloud/p/gemini/v1beta/models/gemini-nano-banana-3:generateContent" \
  -H "Authorization: Bearer $LINKER_API_KEY" -H 'Content-Type: application/json' \
  -d '{"contents": [{"parts": [{"text": "draw a small red apple on a white table"}]}],
       "generationConfig": {"imageConfig": {"aspectRatio": "1:1"}}}'
```

- **Live check** (2026-12-11, both hosts): the model list returned HTTP 200 with `Authorization: Bearer` and with `x-api-key`, and HTTP 401 with `x-goog-api-key`. One image call with `Authorization: Bearer` returned HTTP 200 with one image.

## v2026.12.10.8 — 2026-12-10

New provider path `/p/gemini` for Gemini image models. Claude, GPT and the Gemini Interactions routes are unchanged.

### Added

- **`POST /p/gemini/v1beta/models/<model>:generateContent`**: takes a Gemini API `generateContent` request and returns one image as base64 in `candidates[0].content.parts[].inlineData`. Read `mimeType` for the file type. Before: the path returned HTTP 404.
- **`GET /p/gemini/v1beta/models`**: lists the image models. On 2026-12-10: `gemini-nano-banana-3`, `gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-3.1-flash-lite-image`, `gemini-3-pro-image`, `gemini-2.5-flash-image`.
- **Authentication**: your Linker key in `x-goog-api-key`, `Authorization: Bearer` or `x-api-key`. Changed in v2026.12.11.2: only `Authorization: Bearer` and `x-api-key`.
- **Live check** (2026-12-10, one call per model, `imageConfig.aspectRatio` `1:1`): each of the six models returned HTTP 200 with one image in 18 to 27 s. Five models returned JPEG, and `gemini-2.5-flash-image` returned PNG.

### Behaviour and limits

- Linker sends the body unchanged to an image server and returns its answer unchanged. Linker never sends a request twice.
- One user turn in `contents`, text parts and up to 4 `inlineData` images (PNG, JPEG, WebP), body under 32 MiB. There is no streaming: other methods, for example `:streamGenerateContent`, return HTTP 404.
- Each model accepts only some `generationConfig` settings (`imageConfig.aspectRatio`, `imageConfig.imageSize`, `thinkingConfig.thinkingLevel`, `responseModalities`, `temperature`, `topP`). A field or value that the model does not have returns HTTP 400, and the message names the field. Example: `unsupported_field: generationConfig.seed`.
- `systemInstruction`, `stopSequences`, `maxOutputTokens`, `seed`, `topK` and multi-turn history do not work.
- Set a client timeout of 15 minutes. Calls over the image server's limit wait for a free slot. Linker ends a call after 900 s with HTTP 504.
- Do not send a request again after a client timeout, an HTTP 504, or an HTTP 500 whose message has `prompt sent: True`. The first call can still generate its image.
- Errors: `{"error": {"code": <HTTP status>, "message": "...", "status": "..."}}`. HTTP 500 also reports an upstream rate limit and a prompt that the model refuses ("model finished with no image"). The official API returns HTTP 200 with a `finishReason` for a refusal.
- Differences from the official API: `finishReason` is always `STOP`, `thoughtSignature` and `usageMetadata.serviceTier` are null, and `usageMetadata`, `groundingMetadata` and `responseId` can be null.
- Not tested through Linker: reference images, and settings other than `aspectRatio` `1:1`.

`https://linker.mtel.cloud/llms.txt` has the section "Gemini image models (generateContent)".

## v2026.12.10.6 — 2026-12-10

Two Claude Messages changes. GPT and Gemini routes are unchanged.

### Fixed

- **Tool calls keep the input that the model wrote** (#9). Before: a tool call could fail with HTTP 502 `claude worker failed: tool_capture` (on a stream: HTTP 200, then an `error` event) when the model wrote a number, boolean, array or object value as a JSON string, for example `"days": "5"`. Now the tool call is returned with the input exactly as the model wrote it, as on the Claude API. Check tool input against your schema, as you would with the Claude API.

### Changed

- **`event: ping` on Claude streams** (#8). While the model works and sends nothing else, the stream sends `event: ping` with `data: {"type": "ping"}` about every 15 s, as the Claude API does. Ignore it. Before: no bytes at all during a long silent phase.
- **Timeouts are reported as timeouts** (#8). When the upstream stream stays silent too long, the client gets HTTP 504 `api_error` `claude worker timed out` (on a stream: an `error` event after HTTP 200). Before: in some cases HTTP 502 `claude worker failed: protocol`. After such a cut, Linker no longer sends the same request upstream a second time.

### Issues

- #9 Claude: tool calls can fail with "claude worker failed: tool_capture" (fixed)
- #8 Claude: large agent requests fail with "claude worker timed out" (partly addressed, stays open)

## v2026.12.10.5 — 2026-12-10

Four Claude Messages changes. Each rule copies a direct Claude API answer of 2026-12-10. Refused requests are answered at once (about 0.1 s) and use no tokens. GPT and Gemini routes are unchanged.

### Changed (breaking)

- **Served Claude models** (#5): only the latest model of each family is served: `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-fable-5-2`. Any other Claude model ID returns HTTP 404 `not_found_error` with the Claude API text, at once:
  - `model: <id>`, for example `model: claude-sonnet-5`.
  - `model: <id> was not found. Did you mean <served id>?` when only the punctuation differs, for example `claude-opus-5.5`.
  - Before: any name that started with `claude` was sent upstream and failed after 2–5 s with a generic 400.
  - No longer served: `claude-sonnet-5`, `claude-fable-5-1` and older Claude 4.x and 5.0 IDs.
  - Request body errors (HTTP 400) are still reported before the model error, as on the Claude API.

### Added

- **`thinking: {"type": "between_tools"}` on `claude-sonnet-5-5`** (#10) at no effort, `low`, `medium` or `high`. The model does not think before it answers. Before: HTTP 400 `"thinking.type.between_tools" is not supported through Linker yet.` Unchanged, as on the Claude API: HTTP 400 on every other model, and on `claude-sonnet-5-5` at `xhigh` or `max`.
- **`Retry-After`** (#7) on the HTTP 503 `inference backend unavailable` that Claude returns when no upstream capacity is free. The value is in seconds. Wait that long before you retry.

### Changed

- **Upstream refusals keep their reason** (#6). When the Claude API refuses a request, the client gets the API status, type and message. Before: always HTTP 400 `claude rejected the request: unsupported model or parameters`.
  - Example: HTTP 400 `invalid_request_error` `output_config.format.schema: For 'array' type, property 'prefixItems' is not supported`.
  - Strings that look like keys are shown as `<redacted>`. The message is at most 500 characters.

### Fixed issues

- #5 Claude: reject unknown model IDs before the upstream call
- #6 Claude: return the reason when the upstream refuses a request (400)
- #7 Claude: add Retry-After to the 503 for no free capacity
- #10 Claude: support thinking "between_tools"

## v2026.12.10.4 — 2026-12-10

Three Claude Messages fields now work like the Claude API: tool fields `strict` and `eager_input_streaming`, `stop_sequences`, and `output_config.format`. Each rule copies a direct Claude API answer of 2026-12-10. Refused requests are answered at once (about 0.1 s) and use no tokens. GPT and Gemini routes are unchanged.

### Added

- **`output_config.format`** (structured output, #1): `{"type": "json_schema", "schema": {...}}`. The Claude API enforces the schema. The answer is one text block with the JSON, stream and non-stream. Object schemas, also nested ones, must set `"additionalProperties": false`.
- **`stop_sequences`** (#2): the answer stops at the first match. The response has `stop_reason: "stop_sequence"` and `stop_sequence` (the matched text, which is not in the answer text). A match before any text returns HTTP 200 with empty `content`, as on the Claude API.
- **Tool fields `strict` and `eager_input_streaming`** (#3): accepted. With `strict: true`, every object schema in `input_schema` must set `"additionalProperties": false`, as on the Claude API.

### Changed (error messages)

All of these return HTTP 400 `invalid_request_error` with the Claude API message:

| Request | Message |
| --- | --- |
| `output_config` is not an object | `output_config: Input does not match the expected shape.` |
| unknown key in `output_config` | `output_config.<key>: Extra inputs are not permitted` (before: `only output_config.effort is supported`) |
| `format.type` missing or not `json_schema` | `output_config.format.type: Field required` / `Input should be 'json_schema'` |
| `format.schema` missing or not an object | `output_config.format.schema: Field required` / `Input should be an object` |
| open object schema | `output_config.format.schema: For 'object' type, 'additionalProperties' must be explicitly set to false` |
| `stop_sequences` not an array | `stop_sequences: Input should be a valid array` |
| an item is not a string | `stop_sequences.N: Input should be a valid string` |
| an empty item / an item with only whitespace | `stop_sequences: each stop sequence must be non-empty` / `each stop sequence must contain non-whitespace` |
| more than 2,500 characters in total | `stop_sequences: total length: 0..2,500` |
| `strict` or `eager_input_streaming` not a boolean | `tools.N.custom.strict: Input should be a valid boolean` (`eager_input_streaming` also accepts `null`) |
| `strict: true` with an open object schema | `tools.N.custom: For 'object' type, 'additionalProperties' must be explicitly set to false` |
| other unknown tool field | `tools.N.custom.<field>: Extra inputs are not permitted` (before: `unsupported tool field: <field>`) |

The checks run in the Claude API's order. For example, an invalid `output_config.effort` is reported before an invalid `format`.

### Known limits

- With `strict: true` on a tool, the schema is checked, but the tool input in the answer is not enforced against it.
- `eager_input_streaming` is accepted, but tool input is not streamed earlier.
- `effort: "none"` is still refused (since v2026.12.10.2). A request with `format` must also send a valid effort or none at all.

### Fixed issues

- #1 Claude: support `output_config.format` (structured output)
- #2 Claude: support `stop_sequences`
- #3 Claude: accept tool fields `eager_input_streaming` and `strict`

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
