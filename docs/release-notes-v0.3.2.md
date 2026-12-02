# v0.3.2 — report the live context size, not vibe's running token sums

## What was happening

With `engine: "acp"`, clients that read `prompt_tokens` as "context in use"
(Claude Code through magpie, for example) auto-compacted every few tool calls
on `mistral-vibe/*` models, even though the real context was small.

`vibe-acp` sends two different numbers in every `usage_update`:

- `used`: the session's current context size
- `_meta.promptTokens` / `_meta.cachedTokens` (and the prompt result `usage`):
  sums over every LLM step of the session or turn

The bridge only read `_meta` and forwarded it as `prompt_tokens`. In one real
session a ~220 KB request (~60K tokens) was reported as 285K, and the number
grew by 40–50K per tool call. With a 272K auto-compact window, Claude Code
compacted every 5–6 calls.

## The fix

- `Turn.onUpdate` stores `update.used` as `turn.contextTokens`.
- `usageOf(acpUsage, contextTokens)`: when the running sum is larger than the
  context size, `prompt_tokens` reports the context size and `cached_tokens`
  is scaled by the same ratio. Without `used`, the output is unchanged.
- All 8 `usageOf(...)` call sites pass `turn.contextTokens`.

## Tests

- Fixture trigger `TRIGGER_INFLATED_USAGE` reproduces vibe's shape
  (`used: 4000`, sums of 30000).
- New tests cover the streaming and non-streaming paths and `usageOf` itself.
  Both fail without the source change. Full suite: 109/109.

Upstream PR: https://github.com/SammySnake-d/magpie-mistral-code/pull/8
