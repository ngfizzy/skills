# Host feature examples

These documented features are examples, not proof that a tool is enabled in the
current host. Discover callable tools before choosing a delegation path. A UI
that shows parallel sessions does not by itself let an agent create or address
another session.

| Surface | Documented feature |
| ------- | ------------------ |
| [Codex desktop](https://learn.chatgpt.com/docs/environments/git-worktrees) | Parallel chats in worktrees; background threads are documented in the [changelog](https://learn.chatgpt.com/docs/changelog). |
| [Codex CLI](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Subagent threads, inspectable with `/agent`. |
| [Copilot in VS Code](https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide) | `runSubagent` creates an isolated child within the chat. |
| [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/work-with-multiple-sessions) | Multiple CLI sessions; [`task` and `/fleet`](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference) run subagents. |
| [Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions) | Parallel isolated sessions. |
| [Claude Code desktop](https://code.claude.com/docs/en/desktop) | Parallel Code-tab sessions, cross-session messaging, and in-session subagents. |
| [Claude Code CLI](https://code.claude.com/docs/en/sub-agents) | Subagents and conversation forks within a session. |
| [OpenCode TUI](https://opencode.ai/docs/agents) | Subagents create navigable child sessions. |
