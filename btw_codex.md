# Codex `/btw` Implementation Analysis

PR: https://github.com/openai/codex/pull/15701

## Summary

This PR implements `/btw` as a temporary forked side thread rather than a normal message in the current thread.

The resulting UX is:

- `/btw <question>` forks the current thread.
- The side question is sent to the forked child thread, not the parent thread.
- The child thread is treated as ephemeral and hidden from normal agent navigation.
- `Esc` or `Ctrl+C` can return to the parent thread when the composer is empty.
- Leaving the BTW branch discards unreachable BTW threads so the main conversation is not polluted.

## High-level Flow

1. Register a new slash command.
2. Parse `/btw <question>` in the chat widget.
3. Emit an app-level `StartBtw` event instead of sending a normal op on the parent thread.
4. Fork the current thread into a BTW child.
5. Switch the UI to the child thread.
6. Submit the side question as a plain user turn in the child.
7. Show BTW-specific footer state and return controls.
8. Discard temporary BTW threads when navigating back out.

## 1. Slash Command Registration

`SlashCommand::Btw` is added to the slash command registry in both `tui` and `tui_app_server`.

Key properties:

- It supports inline args, so `/btw explain this` is valid.
- It is available while a task is already running.
- Its description is "ask a side question in a forked subagent".

Relevant files:

- `codex-rs/tui/src/slash_command.rs`
- `codex-rs/tui_app_server/src/slash_command.rs`

## 2. ChatWidget Entry Point

The command is parsed in `ChatWidget::dispatch_command_with_args()`.

When `/btw <question>` is entered:

- The current thread id is required.
- The input is converted into a `UserMessage`.
- The footer is immediately updated to `BTW starting...`.
- `AppEvent::StartBtw { parent_thread_id, user_message }` is emitted.
- No user-turn op is sent on the parent thread.

This design is important because `/btw` is not supposed to alter the current thread directly.

Relevant files:

- `codex-rs/tui/src/chatwidget.rs`
- `codex-rs/tui/src/app_event.rs`

## 3. Core BTW Orchestration in TUI

The main implementation lives in `codex-rs/tui/src/app/btw.rs`.

The app stores BTW metadata in:

- `BtwThreadState { parent_thread_id, next_fork_banner_parent_label }`

The important responsibilities in this module are:

- Keep BTW UI state synced with the active thread.
- Return to the parent thread on `Esc` or `Ctrl+C`.
- Track nested BTW chains.
- Discard temporary BTW threads when they become unreachable.
- Handle the actual fork operation and side-question submission.

## 4. Fork Strategy

`handle_start_btw()` uses different fork strategies depending on whether the parent agent turn is currently running.

If the parent is still running:

- It forks with `ForkSnapshot::Interrupted`.

If the parent is idle:

- It forks with `ForkSnapshot::TruncateBeforeNthUserMessage(usize::MAX)`.

This is the key reason `/btw` works during an in-flight task.

The implementation also requires the parent thread to already have a rollout path. If the thread has not produced at least one turn yet, `/btw` is rejected.

## 5. Hidden, Ephemeral Thread Behavior

BTW threads are intentionally different from normal `/fork` threads.

In the TUI implementation:

- The child is attached as a live thread with `AgentPickerVisibility::Hidden`.
- Agent picker refresh logic skips BTW threads.
- Returning from BTW or switching away discards the unreachable BTW chain.

In the app-server-backed implementation:

- The fork config is explicitly marked `ephemeral = true`.
- The same parent/child tracking and cleanup behavior is implemented in `codex-rs/tui_app_server/src/app/btw.rs`.

This is how the feature avoids polluting the user's normal thread list.

## 6. BTW-specific UI Rules

BTW adds thread-scoped footer UI rather than a global footer override.

Examples:

- `BTW starting...`
- `BTW from main thread - Esc to return`
- `BTW from parent thread (...) - Esc to return`

The footer rendering was updated so BTW hints can coexist with the normal footer system and be styled distinctly.

There is also a dedicated tooltip entry:

- `Use /btw to ask a side question in a temporary fork without polluting the main thread.`

Relevant files:

- `codex-rs/tui/src/bottom_pane/chat_composer.rs`
- `codex-rs/tui/src/bottom_pane/footer.rs`
- `codex-rs/tui/tooltips.txt`

## 7. Guardrails Added for BTW

The PR adds several behavior constraints so BTW feels like a side-thread, not a full persistent thread.

### Rename is blocked

BTW threads cannot be renamed.

The user sees:

- `BTW threads are ephemeral and cannot be renamed.`

### Interrupted-turn warning is suppressed

Because BTW can fork from a running parent thread, the child may inherit an interrupted snapshot.

Without special handling, the child would show a misleading warning such as:

- "Conversation interrupted - tell the model what to do differently."

The PR introduces `InterruptedTurnNoticeMode::Suppress` for BTW threads to avoid that noise.

### Shell escape is disabled for BTW question submission

The new helper `submit_user_message_as_plain_user_turn()` sends the side question as a plain model turn.

That means input like:

- `/btw !echo hello`

is treated as text for the model, not as a local shell command.

This is a subtle but important safety and UX choice.

## 8. Supporting Infrastructure Changes

This PR is not just a new slash command. It also adds thread-management plumbing required to make BTW stable.

Notable infrastructure changes:

- A reusable `attach_live_thread()` path for already-running threads.
- Better thread-switch cleanup and BTW-chain discard behavior.
- Updated shutdown routing so replacing the active chat widget does not mis-handle shutdown completion.
- Immediate footer feedback while the BTW fork is being created.

These changes explain why the PR contains follow-up commits beyond the initial feature commit.

## 9. Commit Progression

The branch evolves in five commits:

1. `2ea2b940d` - Add ephemeral `/btw` side-question threads
2. `f96d0f66d` - Fix BTW argument comment lint
3. `3f638d4ac` - Suppress interrupted BTW warning in TUI
4. `d85f88989` - Fix TUI `/fork` shutdown routing
5. `32d589880` - Show immediate BTW footer feedback

This progression shows the intended feature shape clearly:

- first make BTW work,
- then smooth out warning behavior,
- then harden thread lifecycle handling,
- then improve responsiveness in the footer.

## 10. Key Insight

The core idea is:

`/btw` is implemented as "fork current context into a short-lived hidden child thread, ask the side question there, then return and discard".

That is why it can:

- preserve parent context,
- work while the parent task is running,
- avoid cluttering the main thread,
- and still feel lightweight from the user's perspective.

## Source Links

- PR: https://github.com/openai/codex/pull/15701
- Base feature commit: https://github.com/openai/codex/commit/2ea2b940d
- Final UX commit: https://github.com/openai/codex/commit/32d589880eab978de5006833655d7ad5a845bf62
- TUI BTW implementation: https://github.com/openai/codex/blob/32d589880eab978de5006833655d7ad5a845bf62/codex-rs/tui/src/app/btw.rs
- TUI app-server BTW implementation: https://github.com/openai/codex/blob/32d589880eab978de5006833655d7ad5a845bf62/codex-rs/tui_app_server/src/app/btw.rs
