# Using these skills with your agent

The skills in this repo are plain markdown. There is no runtime, no install step,
and nothing to build. Putting a skill to work means placing its directory where
your agent looks for skills, or pointing the agent at the file. The instructions
below cover the agents people ask about most; the pattern generalizes to any tool
that can load a markdown skill or read a file you reference.

## The unit you install

A skill is a directory containing a `SKILL.md` and an optional `reference/`
folder. Always copy the whole directory, not just the `SKILL.md`, so the linked
reference files come along. The directory name is the skill name.

## Claude Code

Claude Code reads skills from `~/.claude/skills/` (user-level, available
everywhere) or `.claude/skills/` inside a project (project-level, shared with the
repo). Copy a skill directory into either:

```bash
# one skill, available in every project
cp -r deep-research ~/.claude/skills/

# the whole set
cp -r deep-research source-triage codebase-research fact-check ~/.claude/skills/

# or scoped to one project, committed alongside the code
mkdir -p /path/to/project/.claude/skills
cp -r deep-research /path/to/project/.claude/skills/
```

The agent then picks a skill up from its description when a matching task
appears, or you can invoke it by name.

## Codex and other agents that read AGENTS.md

Agents that take their instructions from an `AGENTS.md` (or a similar
project-level instructions file) do not need a special skills folder. Vendor the
skills into the repo and point the instructions file at them:

```bash
mkdir -p .agent/skills
cp -r deep-research source-triage codebase-research fact-check .agent/skills/
```

Then add a line to your `AGENTS.md` so the agent knows they exist, for example:
"Research skills live in `.agent/skills/`. Read the relevant `SKILL.md` before
doing research, source vetting, codebase exploration, or fact-checking."

## Cursor and editor-based agents

Vendor the skill directories somewhere in the repo (for example `docs/skills/`
or `.cursor/skills/`) and reference the relevant `SKILL.md` in your rules file or
in the chat when you start a research task. Because the skills do not depend on
any tool-specific feature, the method works the same whether the agent loads it
automatically or you paste the path.

## Vendoring vs submodule

- **Copy** the directories when you want them committed with your project and
  pinned to a known version. This is the simplest and most portable choice.
- **Git submodule** the whole repo when you want to track upstream and pull
  updates:

  ```bash
  git submodule add https://github.com/tamnd/skills .skills
  ```

  Then point your agent at the paths under `.skills/`.

## A note on portability

The skill bodies avoid naming any one agent's tools, so the method reads the same
everywhere. Where a skill can run faster on an agent that supports spawning
subagents (for example the parallel harness in
`deep-research/reference/harness.md`), that is called out as an optional speedup,
not a requirement. The core method always degrades cleanly to a single agent
working in one context.
