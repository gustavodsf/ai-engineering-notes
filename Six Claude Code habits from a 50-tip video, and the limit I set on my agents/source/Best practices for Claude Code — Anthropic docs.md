# Best practices for Claude Code

Source: https://code.claude.com/docs/en/best-practices
Author: Anthropic (Claude Code documentation)
Date: undated docs page
Verified: full text read on 14 December 2026

## Key points used in the article

- Keep CLAUDE.md short. Write only what Claude cannot find by reading the repo, or would otherwise rediscover every session. An example file has three sections (Commands, Conventions, Gotchas) and includes the typecheck command, so Claude can check its own work.
- `/init` generates a starting version of CLAUDE.md. From there the work is mostly removing lines. The memory guide recommends staying under 200 lines.
- A line in CLAUDE.md or a prompt is followed "nearly every time", but whether Claude follows it on a given turn is still Claude's call. If a line keeps being missed, it belongs in a hook. Hooks run a command at fixed points in the loop (before or after a tool call, when Claude tries to stop, at session start).
- The formatter rule can be a PostToolUse hook that runs after every Edit or Write, so it no longer depends on Claude remembering the rule.
- Give Claude a check to run. Ask for evidence (the command it ran and its output). "All tests pass" on its own tells you very little.
- `/clear` between unrelated tasks. `/clear` plus one new prompt that folds in what you learned often works better than a long session of corrections. `/rename` plus `claude --resume <name>` picks a multi-day session back up, and `claude --continue` resumes the most recent one.
- `/context all` confirms Claude loaded CLAUDE.md. The page also lists high context use as a cost driver.
- Shift+Tab in the session cycles through the permission modes.
- Permission rules decide what Claude may run, read and fetch. The example config has `"ask": ["Bash(git push *)"]` and `deny` rules for .env files. `deny` rules hold in every permission mode.
- Before leaving a run unattended, ask five questions: does it know what done looks like, can it check its own work, what is it allowed to touch (permission rules, sandbox, a worktree, the one branch it may push to), what stops it (turn or spend caps), and where does the result go and who signs off (a person approving the merge, the deploy or anything you cannot take back).
- Parallel sessions: give each its own checkout. `claude -w feature-auth` starts a session in a new worktree. A worktree is a fresh checkout, so gitignored files such as .env are not there and dependencies are not installed. A `.worktreeinclude` file at the repo root lists gitignored files to copy into each new worktree.

## Takeaway

Anthropic's page backs the six habits from the video (short CLAUDE.md, a way to verify, clean context, worktrees per session) and adds the part about limiting what an unattended run can touch and who approves the result.
