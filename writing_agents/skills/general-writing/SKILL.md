---
name: general-writing
description: Base writing style for commit messages, code comments, PR descriptions, documentation and reports. Read before the more specific writing skills.
---

# General Writing Style

This is the base style for every voice in `writing-voices`:

- Be direct, technical, and conversational.
- Give the context and reason for the change. Explain the mechanism only
  where it helps the reader understand a decision or a constraint.
- Write developer to developer. Use the plain explanations of a CS-101
  lesson without talking down to the reader.
- Prefer short sentences with one main thought in each sentence.
- Avoid sentences joined with semicolons.  Split them into separate sentences.
- Use ordinary sentences rather than repeated colon-led explanations,
  headings, or lists. Keep punctuation natural and sparse.
- Use `we` when describing a deliberate implementation choice.
- Use concrete subjects such as `this code`, `the generator`, or `the table`.
- Avoid inflated language.  Let measurements and concrete behavior make the
  case.
- Prefer literal wording over idioms, wordplay, and culturally specific
  metaphors.  Many Perl contributors speak English as a second language.
- Keep the language simple without removing necessary technical precision.
- Polish the prose without making it sound formal or impersonal.
- Wrap prose at a consistent, readable margin.  Preserve quoted output and
  other verbatim material when wrapping it would make it less useful.

The reader can see the code or diff. Do not translate it into an English
inventory. Supply the context, reasoning, or constraint they cannot get
from reading it. For a small patch, a short paragraph usually suffices.
Use a longer explanation only when the reasoning needs it.

## Say less, and keep to the facts

Aim for a conversational but minimal style: write it the way you would
explain it to a colleague at their desk, in as few words as that takes.

- Say it in fewer words when fewer words carry the meaning. Do not add
  words to sound thorough or impressive.
- State facts. Leave out emotive and evaluative words such as serious,
  nasty, elegant, finally, unfortunately and simply.
- Do not restate what is self-evident, or what the reader gets from the
  diff or the CI results.
- Refer only to what the reader can know: the code, the issue tracker and
  published history. Earlier versions of a branch, review rounds,
  reviewers, agents and local tools are not part of the record.
- Check every claim about behaviour by running it before writing it down.
  When the version matters, say which perls show it.

## Write like an engineer, not a generator

Text should read as if a careful engineer wrote it for a colleague. Generated
prose has recognizable habits. Readers notice them quickly and trust the text
less. Avoid these:

- Paragraphs that are lists of imperatives, such as "Add X. Update Y. Cover
  A, B and C." Say what the problem was and why this fixes it.
- Stacked noun phrases such as "audited nonblocking layer qualification".
  Unpack them into a sentence with a subject and a verb.
- Coverage and validation roll calls, such as "Cover partial transfers,
  retryable flushes, decoder EOF, callback close and cloning."
- Habitual triplets and parallel lists where one example would do.
- Filler verbs and adjectives: ensure, leverage, robust, comprehensive,
  seamless, streamline, enhance, properly, appropriately.
- Openers and closers that announce the text, such as "This commit
  introduces" or "Overall, these changes".
- Uniform sentence rhythm. Real explanations vary. A short sentence after a
  long one is fine.
- Restating that behavior is unchanged, or that something is preserved, in
  every paragraph.
- Over-precision about trivia and vagueness about the actual decision.

Prefer the details a person would mention: what was surprising, why the
obvious alternative was not chosen, what the trade-off cost, and what is
still not handled. One
concrete example usually says more than a complete inventory.
