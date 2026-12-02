---
name: code-comments
description: Use when adding or revising source comments, including comments about performance, size, generators, invariants, or design trade-offs.
---

# Code Comment Style

Read [`../general-writing/SKILL.md`](../general-writing/SKILL.md) first.

Comments should explain the point of the code.  Focus on invariants, reasons,
trade-offs, surprising behavior, and constraints.  Do not merely restate the
operations on the next line.

The reader has the code. Add the reason, assumption, or constraint that
would otherwise be missing. Describe the mechanics only when they are
hard to follow and the explanation helps. Keep simple comments short and
use plain developer-to-developer language. Avoid dense terminology,
inventories of details, and repeated colons or semicolons.

Describe current behavior in the present tense.  Avoid words such as `also`,
`still`, or `remains` when they blur whether a comment describes the old code
or the current code.

When history matters, describe the current rule first.  Put the historical
note in a separate sentence or a short parenthetical note.  For example:

```perl
# Merge adjacent identical multi-code-point mappings when no translation is
# needed.  This keeps the generated map in canonical form.  (The translation
# code below used to do this.)
```

Keep causal steps separate.  For example:

```perl
# A constant mapping above 255 can stay as a range.  Expanding it can create
# as many as 0x110000 elements.
```

Use comments to record requirements that are easy to miss.  Name the command
needed to satisfy the requirement when possible.  Generator files should say
which output must be rebuilt and how to rebuild it.

Keep comments close to the code they explain.  Follow the surrounding
wrapping, indentation, punctuation, and terminology unless that style makes
the comment unclear.

## Code layout

Keep code readable in every language. Separate logical sections and distinct
thoughts with whitespace. Avoid dense walls of statements and compressed
expressions that obscure control flow. Use section comments or line ending
comments where they explain purpose, constraints, or a surprising step.
Do not add comments that merely repeat the code.

## Performance and size comments

Performance comments should contain enough context to interpret the numbers.
Name the data set, input size, date, units, and relevant configuration.  Say
when timings come from one machine and are intended as relative measurements.

Compare like with like.  Do not charge shared lookup machinery to one storage
scheme while omitting the equivalent machinery from another.  A compressed
string stream is not a complete random-access representation.  Account for
indexes, identifiers, lengths, restart points, decoder state, values, and
field widths when they differ between designs.

State trade-offs plainly.  Give both the speed change and the storage change.
Avoid claiming that a benchmark proves more than it measures.

## Review checklist

High-quality comments are a requirement. Before finalizing a comment, check
technical accuracy against the code and apply the checklist below. For a
subtle, consequential, or uncertain explanation, obtain a second review
from a more capable agent or a human when needed. Supply the relevant code
and rules, and resolve substantive concerns before treating the text as
ready. Do not claim a review that did not take place.

Check that:

- The first sentence or paragraph says what the code is trying to achieve.
- Current behavior and historical behavior are clearly separated.
- Each sentence has a simple structure.
- No sentence uses a semicolon to join separate thoughts.
- Pronouns have an obvious subject.
- Technical terms match the code.
- Wording and project references belong to the target project and branch.
- Performance comparisons use fair accounting.
- Grammar and spelling are clean.
- The result sounds like an engineer explaining a decision to another
  engineer.
