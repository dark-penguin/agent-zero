# Design

## Context

See proposal.md - Why. Today both extraction extensions do the same thing: `msgs_text = agent.concat_messages(agent.history)` (which calls `History.output_text()`), clamp to the last 80,000 chars, then `agent.call_utility_model(system=<summarize prompt>, message=msgs_text, background=True)`. `call_utility_model` forwards to `unified_call(system_message=, user_message=)`, producing a fresh two-message request whose prefix never matches the main model's cached prefix.

Constraints that shape the approach:
- `unified_call` already accepts a `messages: List[BaseMessage]` parameter and converts it via `_convert_messages`; no model-layer change is needed.
- `History` already exposes `output_langchain()` (the native-list twin of `output_text()`) reading the same `output()` source, which at `monologue_end` already includes the just-generated assistant turn.
- `loop_data.system` persists to `monologue_end`, but `prepare_prompt` clears `protocol_temporary`/`extras_temporary` right after building the main prompt, so the transient protocol/extras slice cannot be reproduced at extraction time without a capture step.

## Goals / Non-Goals

**Goals:**
- Replace the flattened text blob with a native `list[BaseMessage]` built through the existing history read.
- Place the extraction instruction as the final message instead of a top-level system prompt.
- Make system-prompt inclusion depend on whether utility and chat models are the same.
- Reuse the existing call path (`call_utility_model` -> `unified_call`) with a minimal `messages=` passthrough.

**Non-Goals:**
- No capture of the exact prepared main-turn prompt list. The user explicitly rejected introducing that machinery; this design reuses the existing flow instead.
- No provider-state reuse (`previous_response_id`); normal transport is Chat Completions.
- No change to consolidation, recall, or the memory tool path.

## Decisions

1. **Native history via `History.output_langchain()` instead of `output_text()`.** Same source, same fresh read (so the latest assistant turn is present), but returns role-preserving messages. Alternative considered: keep flattening and only move the prompt to the bottom - rejected because it keeps the structure loss and the giant single-message payload.

2. **`call_utility_model` gains a `messages=` passthrough to `unified_call`.** Minimal extension; `unified_call` already supports it. Alternative considered: call `unified_call` directly from the extensions - rejected because it bypasses the `util_model_call_before/after` extension hooks that other features rely on.

3. **Instruction is a trailing `HumanMessage` built from a rewritten template.** The summarize prompts become bottom-of-history instruction templates. Alternative considered: keep them as a system message - rejected because a system message at the top is exactly what breaks the cached prefix and contradicts the agreed placement.

4. **System-prompt divergence by model identity.** Same model: prepend `SystemMessage(join(loop_data.system))`. Different model: omit system prompt and protocol/extras to save ingestion. Model identity is compared on the configured model/provider key (the same notion already used for Responses state, `provider_model_key`). Alternative considered: always include the system prompt - rejected because for a different utility model it is pure extra ingestion with no cache benefit.

5. **Drop the clamp outright.** No fixed character truncation.

## Risks / Trade-offs

- [Same-model prefix is best-effort, not byte-identical] -> Accepted. The big win (no flattened re-ingest, instruction at the bottom, same system prompt, native structure) is delivered; the transient protocol/extras slice that `prepare_prompt` clears is not reproduced. A future change could add capture if perfect identity is required; out of scope here.
- [Model-identity check could misclassify] -> Compare on the same stable model/provider key used elsewhere; when in doubt treat as different (omit system prompt), which is always safe for correctness and only loses a cache opportunity.
- [Different utility model may be a different provider] -> A native message list is valid for any provider via `unified_call`; no provider-specific assumptions are introduced.
- [Very long history now unclamped] -> Matches the main model's own history window, which already governs what is in `output()`; no separate clamp is invented.

## Migration Plan

No data migration. Behavior change is local to the two extensions, `call_utility_model`, and two prompt templates. Rollback is reverting those files. No dependency or config changes.