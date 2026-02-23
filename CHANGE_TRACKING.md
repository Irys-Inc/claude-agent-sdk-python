# Change Tracking

> **Purpose:** This file tracks changes pulled from the upstream repository (`anthropics/claude-agent-sdk-python`) in reverse chronological order. Each tracking amendment is versioned to help identify when backward-incompatible changes were introduced. On every pull from upstream, a new amendment section is prepended below.

---

## Amendment 002 — Pull 2026-02-22

**Pulled range:** `4b19642` → `146e3d6`
**Upstream versions covered:** v0.1.32 through v0.1.39 + unreleased fix
**SDK version:** 0.1.31 → 0.1.39
**Bundled CLI version:** 2.1.33 → 2.1.49
**Files changed:** 10 (+144 / -16 lines)

---

### Unreleased (post-v0.1.39)

#### Bug Fixes
- **Handle unknown message types gracefully** (`#598`) — The message parser no longer crashes on unrecognized CLI message types (e.g., `rate_limit_event` emitted by CLI v2.1.45+). Unknown types are now silently skipped instead of raising `MessageParseError`, making the SDK forward-compatible with future CLI message types and matching the TypeScript SDK's resilient behavior. Fixes `#583`.
  - `_internal/message_parser.py` — `parse_message()` return type changed from `Message` to `Message | None`; unknown types return `None` instead of raising
  - `_internal/client.py` — Filters `None` from parsed messages in `receive_messages()` loop
  - `client.py` — Filters `None` from parsed messages in `ClaudeSDKClient.receive_messages()`
  - New test file: `tests/test_rate_limit_event_repro.py` (79 lines)

#### Backward Compatibility Notes
- `parse_message()` return type broadened from `Message` to `Message | None` — any code calling this function directly must now handle `None`.
- Sessions are no longer killed by unrecognized message types — this is a **behavioral fix**, not a breaking change for consumers of the public API.

---

### v0.1.39 — 2026-02-20

**Bundled CLI:** 2.1.49

No SDK code changes — CLI version bump only.

---

### v0.1.38 — 2026-02-18

**Bundled CLI:** 2.1.47

No SDK code changes — CLI version bump only.

---

### v0.1.37 — 2026-02-15

**Bundled CLI:** 2.1.44

No SDK code changes — CLI version bump only (2.1.44, 2.1.45).

---

### v0.1.36 — 2026-02-13

**Bundled CLI:** 2.1.42

#### Features
- **Thinking configuration** (`#565`) — Added `ThinkingConfig` union type with three variants (`ThinkingConfigAdaptive`, `ThinkingConfigEnabled`, `ThinkingConfigDisabled`) and a new `thinking` field on `ClaudeAgentOptions` that takes precedence over the now-deprecated `max_thinking_tokens` field.
- **Effort option** (`#565`) — Added `effort` field to `ClaudeAgentOptions` supporting `"low"`, `"medium"`, `"high"`, and `"max"` values, mapped to `--effort` CLI flag.

#### New Types
| Type | Description |
|------|-------------|
| `ThinkingConfigAdaptive` | TypedDict with `type: Literal["adaptive"]` — defaults to 32,000 max thinking tokens |
| `ThinkingConfigEnabled` | TypedDict with `type: Literal["enabled"]`, `budget_tokens: int` |
| `ThinkingConfigDisabled` | TypedDict with `type: Literal["disabled"]` — sets max thinking tokens to 0 |
| `ThinkingConfig` | Union of the three variants above |

#### Modified Types
- `ClaudeAgentOptions` — Added fields:
  - `thinking: ThinkingConfig | None` (default `None`) — takes precedence over `max_thinking_tokens`
  - `effort: Literal["low", "medium", "high", "max"] | None` (default `None`)
- `ClaudeAgentOptions.max_thinking_tokens` — marked as deprecated via comment

#### New Public Exports
- `ThinkingConfig`, `ThinkingConfigAdaptive`, `ThinkingConfigEnabled`, `ThinkingConfigDisabled`

#### Backward Compatibility Notes
- `max_thinking_tokens` is deprecated but still functional — existing code is unaffected.
- New `thinking` field takes precedence when both are set.
- New fields and types are additive — no breaking change.

---

### v0.1.35 — 2026-02-11

**Bundled CLI:** 2.1.39

No SDK code changes — CLI version bump only.

---

### v0.1.34 — 2026-02-09

**Bundled CLI:** 2.1.38

#### CI/Infrastructure
- Updated CI workflows to use Claude Opus 4.6 model (`#556`)

#### Backward Compatibility Notes
- No public API changes.

---

### v0.1.33 — 2026-02-08

**Bundled CLI:** 2.1.37

No SDK code changes — CLI version bump only.

---

### v0.1.32 — 2026-02-07

**Bundled CLI:** 2.1.36

No SDK code changes — CLI version bump only.

---

### Cumulative Backward Compatibility Summary (Amendment 002)

| Version | Severity | Description |
|---------|----------|-------------|
| Unreleased | **Low** | `parse_message()` return type broadened to `Message | None`; unknown message types silently skipped |
| v0.1.36 | **Low** | New `thinking`, `effort` fields on `ClaudeAgentOptions`; new `ThinkingConfig` types; `max_thinking_tokens` deprecated |

---

## Amendment 001 — Pull 2026-02-06

**Pulled range:** `2a53aba` → `4b19642`
**Upstream versions covered:** v0.1.11 through v0.1.31
**SDK version:** 0.1.10 → 0.1.31
**Bundled CLI version:** 2.0.56 → 2.1.33
**Files changed:** 43 (+2,761 / -488 lines)

---

### v0.1.31 — 2026-02-06

**Bundled CLI:** 2.1.33

#### Features
- **MCP tool annotations support** (`#551`) — `SdkMcpTool` and the `@tool` decorator now accept an optional `annotations: ToolAnnotations` parameter. `ToolAnnotations` is re-exported from `mcp.types`.
- **Agent definitions via initialize request** (`#468`) — Agent definitions are now serialized and sent during the initialize handshake, matching the TypeScript SDK behavior. Uses `dataclasses.asdict` for conversion.

#### Backward Compatibility Notes
- `SdkMcpTool` dataclass gains a new field `annotations` (default `None`) — existing code is unaffected.
- `tool()` decorator gains an optional `annotations` keyword argument — existing calls are unaffected.
- New public export: `ToolAnnotations` added to `__all__`.

---

### v0.1.30 — 2026-02-05

**Bundled CLI:** 2.1.32

No SDK code changes — CLI version bump only.

---

### v0.1.29 — 2026-02-04

**Bundled CLI:** 2.1.31

#### Features
- **Missing hook events and field fixes** (`#545`) — Adds three new hook event types and additional fields to existing hooks.

#### New Types
| Type | Description |
|------|-------------|
| `NotificationHookInput` | Input for `Notification` hook events (fields: `message`, `title`, `notification_type`) |
| `SubagentStartHookInput` | Input for `SubagentStart` hook events (fields: `agent_id`, `agent_type`) |
| `PermissionRequestHookInput` | Input for `PermissionRequest` hook events (fields: `tool_name`, `tool_input`, `permission_suggestions`) |
| `NotificationHookSpecificOutput` | Output for `Notification` events |
| `SubagentStartHookSpecificOutput` | Output for `SubagentStart` events |
| `PermissionRequestHookSpecificOutput` | Output for `PermissionRequest` events (fields: `decision`) |

#### Modified Types
- `HookEvent` — Added literals: `"Notification"`, `"SubagentStart"`, `"PermissionRequest"`
- `HookInput` union — Extended with the three new input types
- `HookSpecificOutput` union — Extended with the three new output types
- `PreToolUseHookInput` — Added field `tool_use_id: str`
- `PostToolUseHookInput` — Added field `tool_use_id: str`
- `SubagentStopHookInput` — Added fields: `agent_id`, `agent_transcript_path`, `agent_type`
- `PreToolUseHookSpecificOutput` — Added field `additionalContext: NotRequired[str]`
- `PostToolUseHookSpecificOutput` — Added field `updatedMCPToolOutput: NotRequired[Any]`

#### Backward Compatibility Notes
- **Additive only.** New union members in `HookEvent`, `HookInput`, and `HookSpecificOutput` may affect exhaustive match/switch consumers.
- New required fields on `PreToolUseHookInput` (`tool_use_id`), `PostToolUseHookInput` (`tool_use_id`), and `SubagentStopHookInput` (`agent_id`, `agent_transcript_path`, `agent_type`) — code that constructs these types manually will need updating.

---

### v0.1.28 — 2026-02-03

**Bundled CLI:** 2.1.30

#### Bug Fixes
- **Properly populate `AssistantMessage.error` field** (`#506`) — The error field on assistant messages is now correctly populated from the parsed JSON, enabling proper rate limit detection and error handling.

#### Backward Compatibility Notes
- The `error` field was previously always `None` even when errors existed. Code that relied on checking `error is None` as a proxy for "no error" will now see actual error data — this is a **behavioral fix**, not a breaking change.

---

### v0.1.27 — 2026-01-31

**Bundled CLI:** 2.1.29

No SDK code changes — CLI version bump only.

---

### v0.1.26 — 2026-01-30

**Bundled CLI:** 2.1.27

#### Features
- **`PostToolUseFailure` hook event type** (`#535`) — New hook event fired when a tool use fails.

#### New Types
| Type | Description |
|------|-------------|
| `PostToolUseFailureHookInput` | Input for `PostToolUseFailure` events (fields: `tool_name`, `tool_input`, `tool_use_id`, `error`, `is_interrupt`) |
| `PostToolUseFailureHookSpecificOutput` | Output for `PostToolUseFailure` events |

#### Modified Types
- `HookEvent` — Added literal `"PostToolUseFailure"`
- `HookInput` union — Extended with `PostToolUseFailureHookInput`
- `HookSpecificOutput` union — Extended with `PostToolUseFailureHookSpecificOutput`

#### CI/Infrastructure
- CI pinned to **Python 3.13**, version matrix removed (`#537`)
- Release flow simplified, `RELEASING.md` added (`#539`)
- Sequential tool execution enforced in MCP e2e tests (`#538`)

#### Backward Compatibility Notes
- **Additive only.** New union member in `HookEvent` may affect exhaustive match consumers.
- New public exports: `PostToolUseFailureHookInput`, `PostToolUseFailureHookSpecificOutput`, `SdkBeta`.

---

### v0.1.25 — 2026-01-29

**Bundled CLI:** 2.1.23

No SDK code changes — CLI version bump only.

---

### v0.1.24 — 2026-01-28

**Bundled CLI:** 2.1.22

No SDK code changes — CLI version bump only.

---

### v0.1.23 — 2026-01-27

**Bundled CLI:** 2.1.20

#### Features
- **`get_mcp_status()` public method** on `ClaudeSDKClient` (`#516`) — Queries the CLI for live MCP server connection status. Returns `dict` with `mcpServers` key containing server name/status pairs.
- **`tool_use_result` field on `UserMessage`** (`#495`) — `UserMessage` now includes a `tool_use_result` field for tool response data.

#### CI/Infrastructure
- Build-and-publish workflow extracted as reusable component (`#488`)
- Auto-release workflow SSH remote URL fix (`#511`)
- Permissions added to auto-release job (`#504`)

#### Backward Compatibility Notes
- `ClaudeSDKClient` gains a new method `get_mcp_status()` — additive, no breaking change.
- `UserMessage` gains a new field `tool_use_result` — additive, no breaking change.

---

### v0.1.22 — 2026-01-27 *(no tag; included in v0.1.21..v0.1.23 range)*

Release commit present (`#512`) but no separate tag. Changes are captured under v0.1.23 above.

---

### v0.1.21 — 2026-01-21

**Bundled CLI:** 2.1.15

No SDK code changes — CLI version bumps only (2.1.11, 2.1.15).

---

### v0.1.20 — 2026-01-16

**Bundled CLI:** 2.1.9

#### Bug Fixes
- Permission callback e2e test made more robust (`#485`)

#### CI/Infrastructure
- Claude Code GitHub Actions updated from `@beta` to `@v1` (`#467`)
- Documentation link updated (`#442`)

#### Backward Compatibility Notes
- No public API changes.

---

### v0.1.19 — 2026-01-08

**Bundled CLI:** 2.1.1

#### CI/Infrastructure
- **Docker-based e2e test infrastructure** added (`#424`) — `Dockerfile.test`, `scripts/test-docker.sh`, `.dockerignore`
- GitHub release notes now sourced from `CHANGELOG.md` (`#420`)
- CI jobs skip secrets when running from forks (`#451`)
- YAML syntax error in `create-release-tag` workflow fixed (`#429`)

#### Backward Compatibility Notes
- No public API changes. Includes v0.1.18 release (no separate tag).

---

### v0.1.18 — 2025-12-18 *(no tag; included in v0.1.17..v0.1.19 range)*

Release commit present (`#428`) but no separate tag. Changes are captured under v0.1.19 above.

---

### v0.1.17 — 2025-12-15

**Bundled CLI:** 2.0.70

#### Features
- **UUID on `UserMessage`** (`#418`) — `UserMessage` response type now includes a `uuid` field, enabling rewind functionality for interactive sessions.

#### Backward Compatibility Notes
- `UserMessage` gains a new `uuid` field — additive, no breaking change.

---

### v0.1.16 — 2025-12-12

**Bundled CLI:** 2.0.68

#### Bug Fixes
- **Parse error field in `AssistantMessage`** for rate limit detection (`#405`) — Enables consumers to detect and handle API rate limits via the `error` field.

#### Backward Compatibility Notes
- The `error` field on `AssistantMessage` now contains parsed error data. Previously it was not populated. See v0.1.28 for the completion of this fix.

---

### v0.1.15 — 2025-12-11

**Bundled CLI:** 2.0.62 *(inherited from v0.1.14)*

#### Features
- **File checkpointing and `rewind_files` support** (`#395`) — New `rewind_files(user_message_id)` method on `ClaudeSDKClient`. Requires `enable_file_checkpointing=True` in options.

#### New Public API
| Method / Option | Description |
|----------------|-------------|
| `ClaudeSDKClient.rewind_files(user_message_id: str)` | Rewind tracked files to their state at a given user message checkpoint |
| `ClaudeAgentOptions.enable_file_checkpointing` | Enable file change tracking for rewind support |

#### Other
- License and terms section added to README (`#399`)

#### Backward Compatibility Notes
- New method and option — additive, no breaking change.

---

### v0.1.14 — 2025-12-09

**Bundled CLI:** 2.0.62

#### CI/Infrastructure
- Publish job `fetch-depth` fix and changelog generation updated to use `claude-opus-4-5` (`#394`)

#### Backward Compatibility Notes
- No public API changes.

---

### v0.1.13 — 2025-12-05

**Bundled CLI:** 2.0.60

#### Bug Fixes
- **CLI error propagation** (`#388`) — CLI errors are now properly propagated to pending control requests instead of silently hanging.
- **Pydantic 2.12+ compatibility** (`#385`) — Added `McpServer` runtime placeholder so `TYPE_CHECKING`-only imports don't break Pydantic model resolution at runtime.
- **Write lock for transport** (`#391`) — Prevents concurrent transport writes that could corrupt messages.

#### Backward Compatibility Notes
- The `McpServer` symbol is now available at runtime (as `Any`) instead of only under `TYPE_CHECKING`. This is a compatibility fix — existing code is unaffected.

---

### v0.1.12 — 2025-12-04

**Bundled CLI:** 2.0.58

#### Features
- **`tools` option on `ClaudeAgentOptions`** (`#389`) — Allows callers to specify which tools are available to the agent.
- **SDK beta support** (`#390`) — New `SdkBeta` type (`Literal["context-1m-2025-08-07"]`) and `betas` option on `ClaudeAgentOptions`.

#### New Types
| Type | Description |
|------|-------------|
| `SdkBeta` | Literal type for beta feature flags |
| `ToolsPreset` | TypedDict with `type: Literal["preset"]` and `preset: Literal["claude_code"]` |

#### New Public Exports
- `SdkBeta`

#### Backward Compatibility Notes
- New options on `ClaudeAgentOptions` — additive, no breaking change.

---

### v0.1.11 — 2025-12-03

**Bundled CLI:** 2.0.57

#### Features
- **Linux arm64 CLI bundle** (`#373`) — CLI binaries now bundled for `linux-arm64`.
- **Sandbox adapter interface** (`#363`) — New `SandboxSettings`, `SandboxNetworkConfig`, `SandboxIgnoreViolations` types for sandbox configuration.

#### Bug Fixes
- **MCP stdin close fix** (`#380`) — Wait for first result before closing stdin when SDK MCP server is present.
- **mypy type ignore codes** (`#379`) — Corrected `type: ignore` error codes for MCP decorators.

#### Backward Compatibility Notes
- No breaking changes. New sandbox types are additive.

---

### Cumulative Backward Compatibility Summary

| Version | Severity | Description |
|---------|----------|-------------|
| v0.1.31 | **Low** | `SdkMcpTool` gains optional `annotations` field; `tool()` gains optional `annotations` kwarg; `ToolAnnotations` exported |
| v0.1.29 | **Medium** | New required fields on `PreToolUseHookInput`, `PostToolUseHookInput`, `SubagentStopHookInput`; new hook event union members |
| v0.1.28 | **Low** | `AssistantMessage.error` now populated (was always `None`) |
| v0.1.26 | **Low** | New `PostToolUseFailure` hook event union member |
| v0.1.23 | **Low** | New `get_mcp_status()` method, `tool_use_result` field on `UserMessage` |
| v0.1.17 | **Low** | New `uuid` field on `UserMessage` |
| v0.1.15 | **Low** | New `rewind_files()` method, `enable_file_checkpointing` option |
| v0.1.13 | **Low** | `McpServer` available at runtime as `Any`; write lock added to transport |
| v0.1.12 | **Low** | New `tools`, `betas` options; new `SdkBeta`, `ToolsPreset` types |

> **Key risk:** v0.1.29 adds **required fields** to existing TypedDicts (`tool_use_id` on hook inputs, new fields on `SubagentStopHookInput`). Any code that manually constructs these types will break.
