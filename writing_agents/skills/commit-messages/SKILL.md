---
name: commit-messages
description: Use when drafting or reviewing a commit subject or body, or a pull request description, in any repository.
---

# Commit Message Style

Read [`../general-writing/SKILL.md`](../general-writing/SKILL.md) first.
Then pick the voice from [`../writing-voices/SKILL.md`](../writing-voices/SKILL.md).
A project's own commits use `project`. Perl5 commits use
`perl5-upstream`, and patches for other CPAN authors use `cpan-upstream`.

## Subjects

- Keep the subject concise and concrete.
- Keep the subject within 72 columns.
- Use an imperative verb when it reads naturally.
- Name the subsystem first when that helps readers scan history, for example
  `regex - fix the LTRIE node layout`. For a small test change, naming the
  test file is often more useful than an abstract subsystem label.
- Do not end the subject with a period.
- Describe the outcome rather than the editing process.

## Bodies

The reviewer has the diff. The commit message supplies the context and
reasoning, not an English description of the edits. Describe what changed
only at the highest level needed to explain why the patch exists.

Explain the problem or the larger work this patch belongs to. Say why this
approach was chosen when that matters. Include a notable constraint,
trade-off, or rejected approach only if it helps a reviewer or future
maintainer understand the decision.

Small patches usually need only a short paragraph. Do not pad it with
lists of callers, macros, assertions, or implementation steps visible in
the diff. Do not repeat that behavior is unchanged in every refactoring
commit. Explain the particular reason for that patch instead.

For example:

```text
t/porting/regnode_accessors.t - check for raw regnode accesses

We want to be able to change a node's layout without changing its callers.
This test checks that opcode code uses semantic wrappers rather than
accessing the fields directly.
```

Compose messages with `git-compose-commit`. Use its structured paragraphs,
details, lists, tables, and footers when they help tell the narrative. Do not
use those features to create a change inventory. If the tool is unavailable,
tell the user instead of silently substituting `git commit -m`.

For a large or subtle change, use the space needed to explain the reasoning.
Prefer connected prose. Do not default to a question-and-answer format,
section headings, or repeated colons and semicolons.

When including benchmarks, give the setup and units.  Define the direction of
ratios.  Include enough raw numbers for another reader to check the
conclusion.

Omit routine validation summaries from commit messages. Passing test suites,
successful compiler builds, syntax checks, and clean diff checks belong in
the work report. Include validation details only when they
explain the change, a compatibility constraint, or a significant limitation.
Keep required regeneration instructions and relevant measured results.

Never include counts of tests, test cases, subtests, assertions, or checks in
commit messages, whether written as digits or words. Do not count test files
added or run either.

Mention test coverage only when it helps explain the problem or a notable
limit of the patch. A test added alongside a fix does not require its own
paragraph just to say it was added.

## Pull request descriptions

A pull request description follows the rules for a commit body. It says
what the patch is for and why this way of doing it was chosen. Then it
calls out only the notable details of what changed: a new diagnostic, a
compatibility effect, a cost, or something a reviewer could easily miss
in the diff.

Leave out what the reader already has. The commit list, the diff and the
CI results are on the same page, so do not list the commits, narrate the
diff, or say that tests were run or passed. Mention tests only when new
ones were added, and then briefly, as in "adds tests for X, Y and Z" or
"adds t/re/foo.t, which tests the FOO cases".

A description should not say more when it can say less. Give the problem
with one reproducer when that is the clearest way to show it. Put known
remaining problems in a short "Not fixed here" list, each with its issue
number. End with the `Fixes #NNN` lines.

## Fixup commits kept for review

Sometimes a fixup commit should remain visible in a pull request so reviewers
can inspect the follow-up separately.  Keep its commit subject in the exact
form `fixup! <target subject>` so `git rebase --autosquash` can find the target.
Put a real, reviewer-facing subject and description in the body:

```text
fixup! regex - pack native octet encodings into U16 values

Subject: regex - initialize packed octets with UTF macros

The executor expects the encoded octets in a fixed order. Native octets
can have different UTF encodings, so we need the UTF macros to build this
table on both ASCII and EBCDIC platforms.
```

Write the body as a normal commit message, following the subject and body
guidance above.  This keeps the commit understandable in the pull request
while preserving autosquash behavior.  Once autosquashed, Git discards the
fixup commit's message, so the target commit's message should stand on its own.

Wrap commit-message prose at 72 columns.  Do not reflow quoted output, command
output, or other verbatim material merely to meet that margin.

## Review checklist

High-quality commit messages are a requirement. Before finalizing a message,
check technical accuracy against the final diff and apply the checklist
below. For a subtle, consequential, or uncertain explanation, obtain a
second review from a more capable agent or a human when needed. Supply the
relevant diff and rules, and resolve substantive concerns before treating
the message as ready. Do not claim a review that did not take place.

Check that:

- The first paragraph explains why the patch exists.
- The subject is concise, concrete, and has no trailing period.
- The subject is no wider than 72 columns.
- The body adds context or reasoning the diff does not supply.
- Each technical detail matters to the decision, rather than retelling an edit.
- The length fits the problem. A simple change has a simple explanation.
- Current behavior and historical behavior are clearly separated.
- Each sentence has a simple structure.
- No sentence uses a semicolon to join separate thoughts.
- Pronouns have an obvious subject.
- Technical terms match the code.
- Wording and project references belong to the target project and branch.
- Performance comparisons use fair accounting and reproducible context.
- Routine validation summaries are absent. Any validation detail explains
  the change, a compatibility constraint, or a significant limitation.
- Test-related counts are absent, including counts of test files added or run.
- Commit-message prose is wrapped at 72 columns, except for quoted or
  verbatim material.
- Grammar and spelling are clean.
- The result sounds like an engineer explaining a decision to another
  engineer.
