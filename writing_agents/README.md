# Writing skills

These skills describe a house style for commit messages, code comments,
documentation, and agent-written reports. They apply to any repository and
supplement its own instructions without replacing them. Where a repository
states its own commit or documentation rules, those rules take precedence.

The style began as an analysis of Yves Orton's commit history. It is kept
here as a shared, impersonal style so that people and agents can write in
it without imitating any one person.

Perl is an international project, and many contributors speak English as a
second language. The direct style is meant to make technical reasoning easy
to follow across that community.

Read the skill whose description matches the work:

- [`general-writing`](skills/general-writing/SKILL.md) defines the shared
  base style. Read it before the more specific skills.
- [`writing-voices`](skills/writing-voices/SKILL.md) chooses the voice for
  a context, such as a project's own commits, Perl5 upstream work,
  documentation, or work reports. Each voice adapts the base style for its
  readers.
- [`code-comments`](skills/code-comments/SKILL.md) applies when adding or
  revising source comments, including comments about performance or size.
- [`commit-messages`](skills/commit-messages/SKILL.md) applies when drafting
  or reviewing a commit subject or body.

## Installing

The skills are ordinary agent skill directories. Link them into the personal
skill directory of each agent you use, for example:

```sh
for s in "$PWD"/skills/*/; do
    n=$(basename "$s")
    ln -sfn "$s" ~/.claude/skills/"$n"
    ln -sfn "$s" ~/.codex/skills/"$n"
done
```

Run this from this directory after creating `~/.claude/skills` and
`~/.codex/skills`. Links keep the installed skills current with this
checkout.
