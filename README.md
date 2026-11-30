# devs-crew

A Claude Code plugin that gives a team one shared, plan-driven workflow:

| Role | Agent | Model | Skills | Does | Never does |
|---|---|---|---|---|---|
| Lead | (your main session) | Opus 5.5 | `mattpocock-skills:grilling`, `superpowers:brainstorming` | Grills you for the spec, writes the plan, spawns workers in parallel | Implement code itself |
| Builder | `coder` | Sonnet 5.5 | `mattpocock-skills:tdd` | One plan step, test-first, SOLID | Touch files outside its step; commit |
| Reviewer | `reviewer` | Sonnet 5.5 | `mattpocock-skills:code-review` | Reviews the diff against the spec + SOLID | Edit code |
| Search | `scout` | Haiku 5.5 | none | Read-only file/code search | Modify anything |
| Housekeeper | `keeper` | Haiku 5.5 | `mattpocock-skills:pr` | Branch, scaffold/moves, staging, version bump, commit message + PR body | `git commit`, `push`, `merge` |

Every worker receives the approved plan path and its step number. Anything the plan does not cover returns `DEVIATION: <what/why>` to the lead, who brings it back to you.

Architecture diagrams (C1, C2, C3, parallel agents): [`docs/devs-crew-architecture.pdf`](docs/devs-crew-architecture.pdf).

## Prerequisites
- Claude Code with plugin support (`claude --version`; tested on 2.1.x).
- Access to Opus, Sonnet and Haiku models on your plan.
- `git`, and (for team install) read access to this repo on Bitbucket.

## Install

### A. Local test (before pushing to Bitbucket)
In Claude Code:
```
/plugin marketplace add /Users/xerxisalvar/Documents/SOLUTION-ARCHITECTURE/RND/DEVS-CREW-PLUGIN
/plugin install devs-crew@devs-crew
/plugin install superpowers@devs-crew
/plugin install mattpocock-skills@devs-crew
```
Restart Claude Code (or `/reload-plugins` if available), then set the model: `/model opus`.

### B. Team install from Bitbucket
```
/plugin marketplace add <bitbucket-git-url>.git
/plugin install devs-crew@devs-crew
/plugin install superpowers@devs-crew
/plugin install mattpocock-skills@devs-crew
```
Use an SSH URL or an HTTPS URL with a credential helper, since Claude Code clones with your local git credentials.

### C. Zero-touch install for a project
Copy [`team-settings.json`](team-settings.json) to the project's `.claude/settings.json` (replace `REPLACE_WITH_BITBUCKET_GIT_URL`) and commit it. When a developer trusts the folder, Claude Code offers to install the marketplace and enable all three plugins.

## Dependencies
`devs-crew` itself contains only agents, a hook and rules. The skills come from two upstream plugins, which this repo's marketplace lists so one `marketplace add` is enough:

| Plugin | Upstream | Skills used |
|---|---|---|
| `superpowers` | https://github.com/obra/superpowers | `brainstorming` |
| `mattpocock-skills` | https://github.com/mattpocock/skills | `grilling`, `tdd`, `code-review`, `pr` |

Update everything: `/plugin marketplace update devs-crew`, then reinstall or update each plugin from `/plugin`.
Note: if you already have a different marketplace providing the same plugins (for example `supermatt`), the rules name `mattpocock-skills:*` explicitly, so disable duplicates if skills resolve to the wrong one.

## Configuration
- **Session model:** use `opus` (in `team-settings.json`). With `opusplan`, Sonnet would lead the build after approval, but Opus must orchestrate the parallel workers. Opus only plans, spawns and checks results; the token-heavy work runs on Sonnet and Haiku.
- **Worker models** are pinned in each agent's frontmatter (`agents/*.md`, `model: sonnet|haiku`). Edit there to change them.
- **Rules** live in `rules.md` and are injected at every session start by `hooks/hooks.json`.

## Usage
1. Enter plan mode (Shift+Tab) and describe the feature.
2. Opus runs `grilling` with you until the spec is clear (and `brainstorming` first if the task is complex).
3. Opus writes the plan: numbered steps with acceptance criteria, files touched and a parallel group label. Approve it.
4. `keeper` creates the branch. For each group, Opus spawns one `coder` per step at the same time; groups run in order.
5. `reviewer` checks the full diff against the spec and SOLID; in-plan findings go back to a coder.
6. `keeper` stages the plan's files, bumps the version if planned, and drafts the commit message and PR body.
7. You commit and push (or type `/ship`).

## Verify the install
1. `/plugin`: `devs-crew`, `superpowers`, `mattpocock-skills` show as enabled with no errors.
2. `/agents`: `coder` and `reviewer` on sonnet; `scout` and `keeper` on haiku.
3. New session: the devs-crew workflow rules appear in the startup context.
4. Dry run in a scratch git repo: a small feature with two independent steps. Confirm two coders run at once, the reviewer runs, and `git status` shows staged files but no commit.
5. Ask for something outside the plan and expect `DEVIATION:`.

## Troubleshooting
- **Skill not found:** confirm all three plugins are enabled; skill names are `mattpocock-skills:tdd` etc.
- **Agent shows the wrong model:** check `model:` in the agent file; a `CLAUDE_CODE_SUBAGENT_MODEL` env var overrides every subagent.
- **Rules not injected:** reload plugins and start a new session; check `hooks/hooks.json` is present in the installed plugin.
- **Marketplace add fails on Bitbucket:** test `git clone <url>` in a terminal first; fix SSH key or credentials.
- **Coders edit the same files:** make the plan's parallel groups disjoint, or ask for `isolation: worktree`.

## Versioning and releases
Semantic versions in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, with an entry in `CHANGELOG.md` and a git tag `vX.Y.Z`. To release: bump both versions, add the changelog entry, commit, `git tag vX.Y.Z`, push with tags. Developers pick it up with `/plugin marketplace update devs-crew`.

## Limits
Plan adherence is prompt-level (no hard hook blocking off-plan edits). Nothing auto-commits, pushes or merges.
