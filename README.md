# skills

A small collection of research skills for coding agents. Each one is a plain
`SKILL.md` file: a name, a description of when to use it, and a method written for
an agent to follow. They are agent-agnostic by design, so they work in Claude
Code, Codex, Cursor, and anything else that can read a markdown skill, without
depending on any one tool's features.

The theme is research done honestly. The web makes it cheap to find support for
almost any claim, which is exactly why a good research answer has to spread its
search wide and then try to break what it found. Every skill here is built around
that idea: gather from several angles, verify by trying to refute, cite
everything, and state how confident you actually are.

## The skills

| Skill | What it does |
| --- | --- |
| [deep-research](deep-research/SKILL.md) | Run a multi-source research pass and produce a cited report whose every claim survived adversarial verification. Scope, search, fetch, verify, synthesize. |
| [source-triage](source-triage/SKILL.md) | Rank and vet a pile of sources before you trust them: primary vs secondary, fresh vs stale, neutral vs sponsored, strong enough vs too weak for the claim. |
| [codebase-research](codebase-research/SKILL.md) | Understand an unfamiliar codebase before you edit it. Map the architecture, trace the call path, find every relevant site, so the first edit lands in the right place. |
| [fact-check](fact-check/SKILL.md) | Verify a specific claim or scan a document for false statements by trying to refute each claim, then report a verdict with evidence and a confidence level. |

They compose. `deep-research` uses `source-triage` to rank what its searches turn
up and the `fact-check` stance to verify each claim before reporting it.
`source-triage` and `fact-check` also stand on their own.

## How a skill is built

Each skill is a directory with a `SKILL.md` at its root:

```
deep-research/
  SKILL.md            the skill: frontmatter + the method
  reference/          optional supporting files, loaded only when needed
    report-template.md
    harness.md
```

The frontmatter carries a `name` and a `description`. The description says
plainly when to use the skill and when not to, because that is what an agent
reads to decide whether the skill applies. The body is the method: short,
imperative, and concrete, the way you would brief a capable colleague.

Supporting material that is long or only needed sometimes lives under
`reference/` and is linked from `SKILL.md`, so the main file stays short and the
detail loads on demand. This is the progressive-disclosure idea: the agent reads
the entry point first and pulls in the rest only when the task calls for it.

## Using these with your agent

The skills are just files, so installing them is copying them where your agent
looks for skills. See [AGENTS.md](AGENTS.md) for the per-agent paths (Claude
Code, Codex, and others) and how to vendor the whole set or pick individual
skills.

A quick start for Claude Code:

```bash
git clone https://github.com/tamnd/skills
cp -r skills/deep-research ~/.claude/skills/
```

Then invoke it by name, or let the agent pick it up from the description when a
matching task comes along.

## Contributing

New research skills are welcome if they earn their place: a clear trigger, a
method that beats the obvious approach, and the same honest stance about sources
and verification. See [CONTRIBUTING.md](CONTRIBUTING.md) for the bar and the
house style.

## License

Apache-2.0. See [LICENSE](LICENSE).
