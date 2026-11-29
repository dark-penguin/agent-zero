# Proposal

## Why

Automatic memory extraction (fragments and solutions) calls the utility model with the entire conversation flattened into one text blob, clamped to the last 80,000 characters, and prefixed with a *different* system prompt. Because the request prefix differs from what the main model just sent, the provider cannot reuse its prompt cache: even when the utility model is the same model as the chat model, the full history is re-ingested from token zero, twice per monologue end. This wastes tokens and latency for no benefit.

## What Changes

- Stop flattening history for extraction. Build a native `list[BaseMessage]` from the same source the current code already reads (`agent.history`) via `History.output_langchain()` instead of `History.output_text()`. This preserves message structure and still includes the just-generated AI response.
- Move the "summarize this" instruction from a top-level system prompt to a bottom tail message appended after the history.
- Extend `Agent.call_utility_model` to accept a `messages=[...]` list that routes to `unified_call`'s existing `messages=` parameter. No new model-layer plumbing is required; `unified_call` already supports it.
- Diverge by model identity:
  - Same utility and chat model: prepend the main system prompt (`loop_data.system`) so the prefix matches the cached one as closely as the existing flow allows.
  - Different utility model: drop the main system prompt and the protocol/extras blocks entirely to save context ingestion.
- Drop the 80,000-character clamp entirely.
- Keep fragments and solutions as two separate extraction calls.
- Rewrite `memory.memories_sum.sys.md` and `memory.solutions_sum.sys.md` from system-prompt framing ("The assistant receives a HISTORY...") into bottom-of-history instruction templates that match native-history framing.
- **BREAKING**: the old flattened-blob behavior is not preserved and needs no backward compatibility, including when the utility model differs from the main model.

## Capabilities

### New Capabilities
- `memory-extraction`: How automatic fragment and solution extraction builds its utility-model request — native message history, instruction placement, system-prompt handling per model identity, and the absence of a history clamp.

### Modified Capabilities
<!-- none; no existing specs cover this behavior -->

## Impact

- `agent.py`: `call_utility_model` gains a `messages=` passthrough to `unified_call`.
- `plugins/_memory/extensions/python/monologue_end/_50_memorize_fragments.py` and `_51_memorize_solutions.py`: replace `concat_messages(...)` + `system=`/`message=` with native message lists + a bottom instruction; remove the clamp.
- `plugins/_memory/prompts/memory.memories_sum.sys.md` and `memory.solutions_sum.sys.md`: rewritten as bottom instruction templates.
- `models.py`: no change needed (`unified_call` already accepts `messages=`).
- No new dependencies. No provider-state capture mechanism is introduced; extraction reuses the existing history read and call path.

## Out of scope

- Perfect byte-identical prefix reuse for the same-model case (would require capturing the exact prepared prompt list at the main-turn call site, which this change deliberately avoids). Same-model cache identity here is best-effort: it matches system prompt + native history, but not the transient protocol/extras slice that `prepare_prompt` clears after building.
