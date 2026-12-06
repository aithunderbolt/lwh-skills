# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code marketplace (`lwh`) shipping two plugins made entirely of Markdown skills — no app code, no runtime, no dependencies. The product is prompt text:

- `plugins/lwh-core` — `lwh-run` (orchestrator + worker subagents) and `lwh-stop`.
- `plugins/lwh-ai-coding` — the planning flow: `lwh-plan-app`, `lwh-challenge-plan`, `lwh-design`, `lwh-make-tasks`, `lwh-security-check`, `lwh-whats-next`, `lwh-guide`. Depends on `lwh-core`.

`docs/file-contract.md` is the source of truth for every file the skills read/write, the `docs/plan.md` / `docs/tasks/` / `.work/` formats, run states, and the `blocks/` entry schema. **If a skill and the contract disagree, the contract wins** — so changes to behaviour usually mean editing the contract and the skill together.

## Commands

Node.js only (v22 here); the two `.mjs` scripts are the entire toolchain.

```bash
node scripts/build-blocks.mjs           # rebuild every skill's blocks/ from scripts/blocks-meta.json
node scripts/build-blocks.mjs --check    # pre-release / CI: exit 1 if any blocks/ copy is stale
node scripts/build-blocks.mjs --from-book <book.html>   # maintainer only: diff blocks against the book
node scripts/sync-shared.mjs            # copy shared/* into every skill, and validate SKILL.md frontmatter
node scripts/sync-shared.mjs --check     # exit 1 on stale copies or invalid frontmatter
```

There is no test suite. Those two `--check` runs are the verification step before a release.

Try the skills against real folders without installing:

```
claude --plugin-dir <repo>/plugins/lwh-ai-coding --plugin-dir <repo>/plugins/lwh-core
```

Edits take effect after `/reload-plugins` or a restart.

Release: both `--check` runs pass → bump `version` in each affected `plugins/*/.claude-plugin/plugin.json` → commit → tag. `main` takes release commits only, because `npx skills update` ignores the version and installs whatever is on `main`.

## Architecture rules that will bite you

**Every skill must be self-contained.** Skills installed with `npx skills add` are copied into a user's skills folder and can read only their own directory — so read files via `${CLAUDE_SKILL_DIR}`, never `${CLAUDE_PLUGIN_ROOT}`. Sharing is done by physical copying:

- `shared/house-style.md` is the single source for how every skill talks to the user. Edit it there, then run `sync-shared.mjs`; the copies under each skill are generated and start with a "Copied from shared/" banner.
- `scripts/blocks-meta.json` (214 blocks in 41 parts) is the single source for the blocks catalogue. `build-blocks.mjs` regenerates `blocks/` in `lwh-plan-app`, `lwh-challenge-plan`, `lwh-make-tasks` and `lwh-security-check`, validating stage/kind/proof/scope combinations. **Never hand-edit a `blocks/` folder or a copied `house-style.md`** — the change is lost on the next build.

**Skill frontmatter is load-bearing.** `name` must equal the folder name, and any value containing `": "` must be quoted, or `npx skills` silently skips the skill. `sync-shared.mjs` checks this. Every skill except the router (`lwh-whats-next`) sets `disable-model-invocation: true` so it costs no context until invoked; the router stays visible and its first step is a guard so it stays quiet in unrelated projects.

**Blocks are typed, and the type drives where a check lands:** `scope: setup` → boxes of T00; `scope: cross-cutting` → a rule in the generated project's `CLAUDE.md`; otherwise → the task that builds the feature. `proof: test` → a build task; `proof: review` → the milestone review task (never the builder judging itself). `kind: practice`/`concept` never become checkboxes. Strings in `blocks-meta.json` must not contain `|` — it breaks the generated Markdown tables.

**Tasks stand alone.** `lwh-run` may be given a task list it has never seen, so it cannot read blocks files: each task carries its block check text verbatim, and cross-cutting checks live in the target project's `CLAUDE.md`. Keep that invariant when editing task templates.

**Skills never operate outside the target project.** All paths are `${CLAUDE_PROJECT_DIR}`, and the planning skills plus `lwh-run` refuse to run in the home folder, Desktop, Documents or Downloads.

**Language split.** Fixed shape (frontmatter keys, headings, task ids, statuses, index columns, block names) stays in English; prose content follows the user's language.

## Where to change what

| Change | Edit | Then run |
|---|---|---|
| How skills speak to the user | `shared/house-style.md` | `sync-shared.mjs` |
| Block catalogue, checks, stages | `scripts/blocks-meta.json` | `build-blocks.mjs` |
| A skill's behaviour | that skill's `SKILL.md` (+ template/brief in the same folder) | `sync-shared.mjs --check` |
| File formats between skills | `docs/file-contract.md` **and** the skills that read/write them | both `--check`s |
| Marketplace listing | `.claude-plugin/marketplace.json` | — |

`docs/review-decisions.md` records why the current design looks the way it does (50 numbered decisions, several of which explicitly reverse earlier ones). Read the relevant entry before "fixing" something that looks odd — it is often deliberate, e.g. reviewers finding without fixing, or low-severity findings not being auto-fixed.
