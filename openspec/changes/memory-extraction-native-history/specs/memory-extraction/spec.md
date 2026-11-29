# Spec Delta

## Purpose

Defines how automatic fragment and solution extraction builds its utility-model request so the conversation is sent as native message history with the extraction instruction at the end, instead of a flattened text blob behind a separate system prompt.

## ADDED Requirements

### Requirement: Extraction sends native message history
Automatic memory extraction SHALL send the conversation to the utility model as native message history rather than as a single flattened text block, and that history SHALL include the most recent assistant turn produced in the current monologue.

#### Scenario: Latest turn is included
- **WHEN** extraction runs at the end of a monologue that just produced an assistant response
- **THEN** the utility-model request contains that response as a native message, not as text merged into one blob

#### Scenario: Structure preserved
- **WHEN** the conversation contains multiple user and assistant turns
- **THEN** each turn reaches the utility model as its own message with its role intact

### Requirement: Extraction instruction is the final message
The extraction instruction SHALL be delivered as the last message after the history, not as a separate top-level system prompt that replaces the main system prompt.

#### Scenario: Instruction placement
- **WHEN** an extraction request is assembled
- **THEN** the instruction message is the final message in the request

### Requirement: System prompt handling diverges by model identity
Extraction SHALL include the main system prompt when the utility model is the same model as the chat model, and SHALL omit the main system prompt and the protocol/extras context when the utility model differs from the chat model.

#### Scenario: Same utility and chat model
- **WHEN** the configured utility model is the same model as the chat model
- **THEN** the request begins with the main system prompt followed by the native history

#### Scenario: Different utility model
- **WHEN** the configured utility model differs from the chat model
- **THEN** the request omits the main system prompt and the protocol/extras context and contains only the native history plus the instruction

### Requirement: No history length clamp
Extraction SHALL NOT truncate the history by a fixed character limit before sending it to the utility model.

#### Scenario: Long conversation
- **WHEN** the conversation exceeds 80,000 characters
- **THEN** extraction still sends the full native history without a fixed-length clamp

### Requirement: Fragments and solutions stay separate
Automatic extraction SHALL keep durable-fragment extraction and successful-solution extraction as two separate utility-model calls.

#### Scenario: Both extractions run
- **WHEN** a monologue ends with memorization enabled
- **THEN** fragment extraction and solution extraction each issue their own utility-model request
