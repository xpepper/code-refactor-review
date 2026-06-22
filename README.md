# code-refactor-review

> An agent skill for deep code review focused on reuse, composition, codebase consistency, and slop.

This skill teaches your AI agent to review code changes the way a senior engineer would: by searching the existing codebase before accepting new code, checking boundaries and composition, and flagging anything that adds weight without adding value.

## Inspiration

This skill is directly inspired by [jnsahaj's code-refactor-review gist](https://gist.github.com/jnsahaj/22806282b18a5c5136e0805d892dee39). The original gist captures exactly the right review philosophy, so the core review lenses are preserved faithfully.

A proper repository was created around it for a few practical reasons:

- **Installable via standard tooling** — `gh skill install` and `npx skills add` work against GitHub repos, not gists
- **Versioned and updatable** — consumers can pin to a release and run `gh skill update --all` to stay current
- **Agent-provider-agnostic** — the spec frontmatter (`allowed-tools`, `compatibility`) makes the skill portable across Claude Code, Cursor, Codex, Copilot, and other Agent-Skills-compatible runtimes, while still giving Claude Code users a smoother experience via pre-approved tools
- **Discoverable** — shows up on [skills.sh](https://www.skills.sh) and in agent skill registries; a gist does not

## What it reviews

- **Reuse** — flags duplicated logic and custom implementations of things the codebase already has
- **Consistency** — checks file placement, naming, and error-handling patterns against sibling code
- **Composition** — catches grab-bag modules, parameter sprawl, and unnecessary indirection
- **Slop** — identifies comment slop, helper slop, type slop, and diff churn
- **Minimality** — prefers deleting code over adding structure

Output is always a verdict (`clean` / `mostly clean` / `needs cleanup`) followed by prioritised findings.

## Install

### GitHub CLI (`gh skill`)

Requires [`gh`](https://cli.github.com/) v2.90.0+.

```bash
# Install interactively (auto-detects configured agents)
gh skill install xpepper/code-refactor-review

# Install and target a specific agent explicitly
gh skill install xpepper/code-refactor-review --agent claude-code

# Install to user scope (global, not project-local)
gh skill install xpepper/code-refactor-review --scope user

# Stay up to date
gh skill update --all
```

Skills are installed to `.agents/skills/` at project scope by default — shared automatically across Claude Code, GitHub Copilot, Cursor, Codex, OpenCode, and other Agent-Skills-compatible runtimes. Use `--scope user` to install globally.

### npx (`skills` CLI)

Works on any machine with Node.js. No GitHub CLI required.

```bash
npx skills add xpepper/code-refactor-review
```

Launches an interactive picker to choose your target agent (Claude Code, Cursor, Codex, …). To skip the picker and install non-interactively:

```bash
npx skills add xpepper/code-refactor-review --yes
```

## Usage

Once installed, activate the skill by name in your agent session:

```
/code-refactor-review
```

Or reference it naturally in a prompt:

```
Review the current diff using the code-refactor-review skill.
```

The skill works on:
- Unstaged/staged local changes (`git diff`, `git diff HEAD`)
- A specific commit or branch range (`git diff main...HEAD`)
- A PR or MR URL (the agent inspects changed files directly)

## Compatibility

Works with any AI agent that can read files and run version-control commands. Explicitly tested with:

- **Claude Code** — `allowed-tools` pre-approves `git`, `grep`, `find`, and file reads for a smoother experience
- **GitHub Copilot / Cursor / Codex** — works via the `.agents/skills/` standard

The React / Next.js quality lens activates only when the codebase uses React or Next.js; the rest of the lenses apply to any language or framework.

## License

MIT
