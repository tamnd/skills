# Search tactics for codebase research

Concrete patterns for getting from "I do not know this repo" to "I know exactly
where to look". Prefer a fast structured search tool (ripgrep, the editor's
search, or the agent's grep tool) over reading files at random.

## Pick the right anchor

The best first search is a string the running program actually contains. In
rough order of usefulness:

1. User-visible text: an error message, a label, a prompt, a notification.
2. A route or path: `/api/v2/users`, a URL fragment, a command name.
3. A config key, flag, or environment variable.
4. A distinctive identifier: a function, type, constant, or table name from the
   docs or a stack trace.

A literal from the user's report ("it says `connection refused`") is almost
always one grep from the code that produces it.

## Search by intent

- **Where is this defined?** Search for the declaration form, not just the name.
  `func Foo`, `def foo`, `class Foo`, `fn foo`, `const Foo`, `type Foo`.
- **Where is this used?** Search the bare name across the repo. This is the step
  that finds every call site before a rename or a behavior change.
- **Where does execution start?** `func main`, `if __name__`, the server
  `Listen`/`ListenAndServe`, the router or app bootstrap, the CLI root command.
- **How is this wired?** Search for the registration: route tables, dependency
  injection setup, plugin registries, event subscriptions.
- **What was the author worried about?** Search the tests directory for the unit
  name, and search for `TODO`, `FIXME`, `HACK`, `XXX`, and `nolint`-style
  suppressions near the code.

## Language-specific entry points

- Go: `go.mod` for the module path and version; `cmd/` for binaries; `func main`;
  exported names are capitalized so search accordingly. No `internal/` is a
  convention in some projects, so reusable code may sit in `pkg/`.
- JavaScript or TypeScript: `package.json` `scripts` and `main`/`exports`; the
  framework's entry (`app/`, `pages/`, `src/index`, `main.tsx`).
- Python: `pyproject.toml` or `setup.py` for entry points; `if __name__ ==
  "__main__"`; the package `__init__.py` for the public surface.
- Rust: `Cargo.toml` for the crate and binaries; `src/main.rs` or `src/lib.rs`;
  `mod` declarations for the module tree.
- Java or Kotlin: `pom.xml` or `build.gradle`; the `public static void main`;
  annotations like `@RestController` or `@SpringBootApplication` for wiring.

## Widen and narrow deliberately

- Start narrow (an exact literal). If it returns nothing, the string may be
  built up at runtime; widen to a distinctive substring or the template around it.
- If a search returns hundreds of hits, narrow by directory, file type, or a
  more specific phrase. A flood of results means the term is too common to be an
  anchor; find a more distinctive one.
- When a name is generic (`handler`, `process`, `data`), search the qualified
  form (`UserHandler`, `process_payment`) or pair it with a nearby unique token.

## Confirm before concluding

Before you act on a finding, run the "all sites" search one more time for the
symbol you are about to change. The whole point of researching first is to not
miss the call site that turns a clean fix into a regression.
