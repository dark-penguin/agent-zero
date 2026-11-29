# Tasks

## 1. Utility-model message-list plumbing

- [ ] 1.1 Add an optional `messages: list[BaseMessage] | None = None` parameter to `Agent.call_utility_model` (agent.py:849) that, when supplied, routes to `unified_call(messages=...)` instead of `system_message=`/`user_message=`; keep existing `system`/`message` behavior for current callers and verify an existing utility call still works and a new `messages=` call reaches `unified_call` unchanged
- [ ] 1.2 Add/extend a test asserting `call_utility_model(messages=[...])` forwards the list to `unified_call` and that `system`/`message` callers are unaffected, and verify it passes with the framework runtime

## 2. Rewrite extraction instruction templates

- [ ] 2.1 Rewrite `plugins/_memory/prompts/memory.memories_sum.sys.md` from flattened-history system framing into a bottom-of-history instruction template (no "The assistant receives a HISTORY..." framing) and verify the rendered text reads as a trailing instruction
- [ ] 2.2 Rewrite `plugins/_memory/prompts/memory.solutions_sum.sys.md` the same way and verify the rendered text reads as a trailing instruction

## 3. Rework extraction extensions to native history

- [ ] 3.1 In `_50_memorize_fragments.py`, replace `concat_messages(history)` + `system=`/`message=` with a native list from `agent.history.output_langchain()`; prepend `SystemMessage(join(loop_data.system))` only when the utility model matches the chat model (compare on the configured model/provider key), otherwise omit system prompt and protocol/extras; append the rewritten instruction as the final `HumanMessage`; call `call_utility_model(messages=..., background=True)` and verify the request is a native list with the instruction last
- [ ] 3.2 In `_51_memorize_solutions.py`, apply the same native-list rework and verify the request is a native list with the instruction last
- [ ] 3.3 Remove the `MAX_MSGS_CHARS = 80000` clamp from both extensions and verify no fixed-length truncation remains
- [ ] 3.4 Add tests covering: latest assistant turn present in the native list; same-model case includes the main system prompt; different-model case omits system prompt and protocol/extras; instruction is the final message; and verify they pass with the framework runtime

## 4. Integration check

- [ ] 4.1 Run the affected memory and agent tests with the framework runtime (`/opt/venv-a0/bin/python -m pytest tests/test_agent_editor.py plugins/_memory/tests/`) and verify no regressions and that extraction now issues native message lists

## Workflow follow-up

- Archive the change after project review requirements are satisfied.
- Verify the archived result.
