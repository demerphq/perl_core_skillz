---
name: writing-voices
description: Use to choose the voice for commit messages, code comments, PR descriptions, documentation, work reports, agent guidance, or messages to upstream maintainers. Each voice adapts the shared base style to its context.
---

# Writing voices

Read [`../general-writing/SKILL.md`](../general-writing/SKILL.md) first. It is
the base style for every voice: direct, plain, and technical, with short
sentences and the reasoning the reader cannot get from the code. Each voice
below changes only what its context needs.

Pick the voice by who will read the text and where it will live, not by which
repository you happen to be in. If two voices seem to fit, use the one for
the more public destination.

## `project`

Commit messages and code comments in the project being worked on, such as
XPerl or one of its supporting repositories. This is the base style without
changes. Use `we` for deliberate design choices. Explain why first, keep the
diff out of the prose, and keep it short.

XPerl permits AI-assisted contributions, and Perl5's AI policy does not
apply to it. The aim of this voice is clear writing, not hiding how the work
was done.

## `perl5-upstream`

Commits, pull requests, and p5p discussion for Perl5. This voice stays close
to `project`, but it is more conservative and low-key.

- Claim only what was verified on Perl5 itself. Name the issue or PR.
- State compatibility effects and who might notice them.
- Follow Perl5 conventions such as perldelta wording and subject prefixes.
- Never mention XPerl or depend on its features or terminology.
- Keep tooling out of the conversation. Do not add tool banners or
  generated-with lines. Where Perl5's `AI_POLICY.md` asks for disclosure, say
  so once, plainly, in the pull request description.

## `cpan-upstream`

Patches, issues, and pull requests for CPAN modules that other people
maintain. Write as a polite peer in their project.

- Lead with the problem the patch solves for their users.
- Present a fork-specific need, such as XPerl compatibility, as context. Do
  not present it as a requirement.
- Follow the author's own commit and changelog style over `project`.
- Keep the patch and its explanation small and easy to accept or decline.

## `reference-docs`

POD, manuals, tutorials, and READMEs. The reader is a user of the software,
not a reviewer of a change.

- Address the reader as `you` and describe current behavior in the present
  tense. Do not narrate project history or the work that produced it.
- Show a working example early, then explain it.
- Say what is experimental or unsupported plainly, near the feature itself.

## `work-report`

Planning documents, handoffs between agents, and validation records. These
are working records, read later by someone checking what happened.

- Record facts: dates, revisions, configurations, commands, and results.
- Test counts, timings, and failure lists belong here, unlike in commits.
- Separate what was verified from what is believed or planned.
- Do not round off results into reassurance. A combined or partial run is
  labelled as such.

## `agent-guidance`

`AGENTS.md`, `CLAUDE.md`, skills, and collaborator templates that other
agents and people follow. These state project rules rather than
writing style.

- Use the imperative and state each rule once, in one place.
- Give the reason for a rule when the reason helps someone apply it.
- Keep writing style out of project rule files. Point to these writing
  skills instead of restating them.
