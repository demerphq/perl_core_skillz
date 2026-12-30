# Skill for agents in tmux

[`tmux-agents`](skills/tmux-agents/SKILL.md) covers how an agent behaves in a
tmux session it shares with people and other agents: where long jobs run,
who closes windows, and when to write to another agent.

It is optional, and only of use with a fork of tmux:
<https://github.com/atomicstack/tmux/tree/yves/integral_mcp>. The fork colours
window tabs by what the agents in them report, using Matt Koscica's program
status support, and has an MCP server for windows, output and agent mail. Its
[MCP guide](https://github.com/atomicstack/tmux/blob/yves/integral_mcp/MCP-GUIDE.md)
shows what agents can do with it.

## Building the fork

It needs a C compiler, `pkg-config`, `autoconf`, `automake`, `bison` or
`byacc`, and the development files of libevent and ncurses:

```sh
git clone --branch yves/integral_mcp https://github.com/atomicstack/tmux
cd tmux
sh autogen.sh
./configure --prefix="$HOME/.local"
make && make install
```

A tmux server that is already running keeps using the old program until you
restart it, which closes all of its sessions.

## Installing the skill

Run `./install-skills` from the root of this repository. It offers this skill
if the running tmux is the fork. `--tmux` installs it without asking, and
`--no-tmux` leaves it out.

The check is made only at that point. The installed skill takes the fork for
granted, so remove its link if you go back to an ordinary tmux.

An older version of this skill had agents colour the tabs themselves. A window
that still has such a colour hides the real status. Clear it once with:

```sh
tmux set-window-option -u -t "$window_id" window-status-style
tmux set-window-option -u -t "$window_id" window-status-current-style
```
