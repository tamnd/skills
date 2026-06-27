# Contributing

New research skills are welcome when they earn their place. This is a curated
set, not a dumping ground, so a skill ships only if it clears the bar below and
reads like the others.

## The bar

A skill belongs here when all of these are true:

- **It has a clear trigger.** You can say in one sentence when an agent should
  reach for it and when it should not. If the trigger is fuzzy, the agent will
  apply it at the wrong time.
- **The method beats the obvious approach.** A skill that just restates what a
  capable agent would already do adds nothing. The value is in the discipline:
  the step people skip, the check that catches the common mistake.
- **It keeps the honest stance.** Research skills here verify by trying to
  refute, cite their sources, match source strength to claim strength, and state
  confidence plainly. A new skill should fit that spirit.
- **It is agent-agnostic.** The method must work in any agent that can read a
  markdown skill. Do not hard-code one tool's features into the body. If a skill
  runs faster on an agent that can spawn subagents, put that in a `reference/`
  file as an optional speedup, the way `deep-research` does.

## Shape

Match the existing skills:

```
your-skill/
  SKILL.md            frontmatter + the method
  reference/          optional, for long or occasional detail
```

`SKILL.md` frontmatter needs a `name` (matching the directory) and a
`description`. The description is the most important line in the file, because it
is what an agent reads to decide whether the skill applies. Write it to say
plainly what the skill does and when to use it, in the third person.

The body is the method. Keep it short and imperative. Lead with when to use the
skill, then the steps, then the rules and the anti-patterns. Push anything long
or only-sometimes-needed into `reference/` and link to it, so the main file stays
scannable.

## House style

All text in this repo, including skills, references, commits, and pull requests,
reads as if a person wrote it:

- Plain and direct. Brief a smart colleague; do not market to them.
- No em-dashes or en-dashes. Use a comma, a period, or a rewrite.
- No "X is not Y, it is Z" antithesis as a tic, and no filler like "it is
  important to note".
- One sentence per line in prose where it helps a diff read cleanly, and never
  hard-wrap a single sentence across lines.

## Submitting

Open a pull request from a feature branch. Keep commits small and focused, with a
human-voice title and body that say what changed and why. Do not commit to `main`
directly.
