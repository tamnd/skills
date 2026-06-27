---
name: codebase-research
description: >-
  Understand an unfamiliar codebase before you change it. Use when you land in a
  repo you do not know and need to find the right files, trace how a feature
  works, or map the architecture before editing. Builds an accurate mental model
  through reading and search, so the first edit lands in the right place instead
  of the first place that looked plausible.
---

# Codebase Research

The expensive mistake in unfamiliar code is editing too early: you change the
first file that matched a grep, miss the three other places that matter, and the
fix is wrong or incomplete. This skill front-loads understanding so the edit,
when it comes, lands in the right place and accounts for the whole picture.

Research is done when you can state, in plain language, where the relevant code
lives, how the pieces connect, and what your change will touch. Not before.

## When to reach for this

Use it whenever the cost of a wrong guess is higher than the cost of ten minutes
of reading: a repo you have never seen, a feature that spans several files, a bug
whose cause is not obvious from the symptom, or any change in code you do not
already hold in your head. For a one-line tweak to a file you already know, skip
it and edit.

## Start from the outside in

Do not open random files. Establish the shape first.

1. **Read the map.** README, docs, `CONTRIBUTING`, and any architecture notes.
   They tell you the intended structure and the vocabulary the project uses for
   its own concepts. Use that vocabulary in your searches.
2. **Read the manifest.** The build or dependency file (`package.json`,
   `go.mod`, `Cargo.toml`, `pyproject.toml`, `pom.xml`) names the entry points,
   the scripts, the frameworks, and the language version. It tells you what kind
   of program this is before you read a line of logic.
3. **Find the entry points.** `main`, the server bootstrap, the CLI root, the
   route table, the test setup. Top-level structure follows from where execution
   actually starts.
4. **Sketch the layout.** List the top-level directories and what each is for.
   Most repos separate by layer (transport, domain, storage) or by feature. Knowing
   which tells you where a given change belongs.

## Then go inside out for the task

Once you have the shape, drive toward the specific thing you came to do.

1. **Anchor on a concrete string.** The fastest way into a feature is a literal
   the user sees: an error message, a log line, a label, a route path, a flag
   name, an env var. Grep for it. That match is usually one step from the code
   that matters.
2. **Follow the call path.** From the anchor, trace outward: who calls this, what
   does it call, where does the data come from and go to. Build the chain from
   request to response, or from trigger to effect.
3. **Find every site, not the first.** Before concluding, search for all the
   places a function, constant, type, or pattern is used. The bug or the change
   often lives in the one you would have missed. Renames and behavior changes in
   particular must cover every call site.
4. **Read the tests.** Tests are executable documentation of intended behavior
   and edge cases. They show how the code is meant to be called and what the
   authors were worried about. The test for a unit is often the fastest correct
   explanation of it.
5. **Trust git history for "why".** When code looks odd, the commit that
   introduced it (`git log`, `git blame`) usually explains the constraint it was
   solving. Do not "fix" something whose reason you have not read.

See [reference/search-tactics.md](reference/search-tactics.md) for concrete
search patterns by language and intent.

## Match the surrounding code

Before you write anything, learn the local conventions so your change reads like
the code around it: naming, error handling, logging, how dependencies are passed,
how tests are structured, comment density. The goal is a change a reviewer cannot
pick out as foreign. Conventions in the file you are editing beat global style
rules.

## Know when you have enough

You are ready to act when you can answer, without re-reading:

- Where does the relevant code live, by file and rough line?
- How do the pieces connect, from trigger to effect?
- What will my change touch, including every call site and the tests?
- What conventions must the change follow to fit in?

If you cannot answer these, you are still researching. If you can, stop reading
and act. Research past the point of confidence is its own waste.

## Anti-patterns

- Editing the first file that matched a search without checking the others.
- Changing a function without finding all its callers.
- Inventing a helper that already exists three directories over because you did
  not search for it first.
- Ignoring the tests and then breaking the behavior they pinned down.
- "Fixing" deliberate-looking code without reading the commit that added it.
- Reading forever. Confidence, not exhaustiveness, is the bar.

## Reporting what you found

When the research feeds someone else (a teammate, a planning step, another
agent), report the conclusion and the key file references, not a dump of
everything you read. Name files as `path:line` so they are clickable. State the
mental model in a few sentences, then list the specific places a change will land.
