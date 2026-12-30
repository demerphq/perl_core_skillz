---
name: tmux-agents
description: Use when working inside tmux with the atomicstack/tmux fork, for opening or closing windows, running long builds or tests there, reading other panes, or writing to other agents.
---

# Working in tmux beside people and other agents

This is about the
[MCP branch of atomicstack/tmux](https://github.com/atomicstack/tmux/tree/yves/integral_mcp),
which shows the status of every agent by itself and gives agents tools for
windows, output and mail.

## Status

Codex and Claude Code report their own state, and tmux turns it into the
colour of the window tab and the dot in the terminal title. Do not set
`window-status-style`, `window-status-current-style` or `set-titles-string`
to show a status. A style set on a window hides what the agent in it
reports.

## Tools and targets

- Prefer the tmux MCP tools. Call `get_context` first, and use
  `tmux_command` only for what has no tool of its own.
- Without them, run `tmux` directly rather than through a shell wrapper, so
  that an approval already given for it still matches.
- Name windows and panes by their `@` and `%` IDs. Names and window numbers
  change, and the selected window is whatever the user last looked at.
- Do not type into a pane that the user or another agent is using.

## Long jobs

Run long builds, configure runs and test suites in a named, visible window,
so that the user can watch, interrupt or take over. Type the command into
the shell of that window. Write each phase to a log, record the exit status
in a file, and tell the user the window, the command and the log. Run short
commands directly.

Close each window you opened once its job is done and the result is
recorded. Never close a window that belongs to the user or another agent.
Subagents do the same, and name any window they leave open when they report
back.

## Messages

Send blockers, decisions and findings that affect ongoing work at once.
Batch the rest at a handoff or at the end. Leave out progress pings and
acknowledgements that need no action.
