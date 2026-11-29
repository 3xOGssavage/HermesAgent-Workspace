# OpenCode Go as a pipeline model provider

Reusable notes for wiring any OpenAI-compatible tool to the Go
endpoint. Re-verify the free set per task — it rotates.

## Endpoint and auth

- Base URL: `https://opencode.ai/inference/go/openai/v1`
  (chat completions path; other families use their own paths).
- Auth: `Authorization: Bearer <Go personal or service key>`
  plus mandatory `x-opencode-session: <stable-id-per-conversation>`
  — calls without it fail routing even with a valid key.
- The stock OpenAI SDK sends no session header, so any
  OpenAI-compatible client needs a small patch injecting
  `default_headers` when the base URL points at opencode.ai.

## Free models: catalog vs callable

- A free model ID in a catalog is not a free API. Zen free IDs
  return 403 from any outside harness (app-only); only Go-catalog
  entries work over the Go endpoint with a Go key.
- Verify live before counting on one: `GET /inference/go/v1/models`
  with the key (200 + model list). Re-check the free set per task
  — the lineup rotates without notice.

## Responses-only models and effort choice

- Route per model: chat-completions 404s on responses-only
  models (muse-spark line). Adapter shape that works: route by
  name tag, call `client.responses.create` with `input` (not
  messages), `text.format json_object`, `max_output_tokens`
  covering reasoning + answer, `store: false`, no `temperature`.
  Keep the chat path unchanged for everything else.
- For strict-rubric classification (transcript scoring), minimal
  reasoning beats higher: xhigh/high rejected every clip twice
  while minimal shipped verified jobs. Heavy reasoning plus a
  harsh prompt reads as reject-everything, not quality.
  Reserve high effort for ranking and hook writing, not scoring.

## Quotas and cost control

- The subscriptions page publishes per-model requests per 5 hours;
  heavy reasoners cost more budget per call (reasoning tokens bill
  as output), so prefer flash-class models for bulk scoring and
  reserve reasoning models for ranking and hook writing.
- After wiring, confirm usage on the dashboard — a working key
  with the wrong model choice can be valid yet wasteful.

## Model choice rule for pipeline work

- Transcript scoring (text in, JSON out): cheapest proven
  chat-completions model wins; multimodality buys nothing once a
  transcript exists, and responses-only models need an adapter.
- Keep one proven default and one unlimited-quota challenger;
  promote the challenger only after it passes the identical proof
  run (same video, same clip count bar).
