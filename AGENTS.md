# AGENTS.md

followup-suggest is a Claude Code mod (plugin). After a substantial answer it asks the session model for 0-5 follow-up
prompts and shows them as a clickable band above the input box. It never sends anything for the user.

## Layout

- `hooks/register.js`: the whole mod (RULES prompt, band UI, `/fu` commands, store, parsing and filters). One file.
- `hooks/hooks.json`: loads `register.js` as a hooks module.
- `.claude-plugin/plugin.json` and `marketplace.json`: plugin and single-plugin marketplace manifests.
- `tests/followup-suggest.test.ts`: stubbed tests (`claude-code/testing`); no live model calls.
- `tsconfig.json`: extends `.claude-plugin/types/tsconfig.json`, which is gitignored (provided by the Claude Code install).
- `README.md`, `CHANGELOG.md`, `docs/band.png`.

## Checks

There is no package.json and no build step. CI (`.github/workflows/ci.yml`) installs Claude Code (2.1.326 and 2.1.330)
and runs, from the repo root:

```
claude plugin validate .
claude plugin test
```

Both must pass. `validate` prints one ICON_MISSING warning that is expected. No separate typecheck or lint command exists.
Tests exercise the real hook module with stubbed model, tool and store boundaries, so they do not prove suggestion quality.

## Release rules

- Bump the version in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` together.
- Add a `## X.Y.Z (YYYY-MM-DD)` entry at the top of `CHANGELOG.md`.
- README line 3 also states the version; keep it in step.
- Behavior changes need a test in `tests/`.

## Rules

- The main checkout is loaded live by the owner's Claude Code (`CLAUDE_CODE_PLUGIN_DIRS`). Edit in a git worktree, never in the main checkout.
- Test against a scratch `CLAUDE_CONFIG_DIR`, never the live plugin store (`~/.claude/plugins/store/`).
- An A/B copy of the mod must change `name` in `.claude-plugin/plugin.json`, or it collides with the original.
- Commit message: one imperative English sentence ending with a period. No AI or co-author trailers.
- All GitHub text (commits, PRs, issues, comments, docs, code comments) is English.
- Suggestion text and UI strings shown to users may be in the user's language (English and Vietnamese are built in).
