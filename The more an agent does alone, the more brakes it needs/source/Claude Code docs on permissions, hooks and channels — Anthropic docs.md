# Claude Code docs on permissions, hooks and channels

Sources:
- https://code.claude.com/docs/en/permissions (Configure permissions)
- https://code.claude.com/docs/en/hooks-guide (Automate actions with hooks)
- https://code.claude.com/docs/en/channels (Push events into a running session with channels)
- Also read: https://code.claude.com/docs/en/routines (scheduled tasks) and https://code.claude.com/docs/en/headless (claude -p)
Author: Anthropic (Claude Code documentation)
Date: undated docs pages
Verified: full text read on 14 December 2026

## Key points used in the article

### Permissions
- Permission rules pre-approve, deny or require approval for specific actions. Rules are evaluated in order: deny, then ask, then allow, and the first match decides. A broad deny rule such as Bash(aws *) blocks every matching call, even if a narrower allow rule also matches. An allow rule cannot carve an exception out of a deny rule. A matching ask rule prompts even when a more specific allow rule matches.
- Permission modes: default (Manual), acceptEdits, plan, auto (a background classifier checks actions), dontAsk (auto-denies every call that would prompt) and bypassPermissions (skips prompts, only for isolated environments such as containers or VMs).
- To deny calls that would wait on a permission prompt "so an unattended session keeps working", set permissions.denyInsteadOfPrompting to true in user or managed settings.
- PreToolUse hooks can deny a call, force a prompt or skip the prompt. Hook decisions do not bypass permission rules: a matching deny rule still blocks, and a matching ask rule still prompts.

### Hooks
- Hooks register shell commands (and other handler types) that run at fixed points. The guide shows a PreToolUse hook that blocks edits to protected files such as .env, package-lock.json and .git/ by exiting with code 2, and a PostToolUse hook that runs a formatter after edits. Claude receives feedback explaining why a call was blocked.

### Channels
- A channel is an MCP server that pushes events into a running session, so Claude can react while you are away. Channels are in research preview and may change. Telegram, Discord and iMessage are the supported channels.
- Events only arrive while the session is open, so an always-on setup needs a background process or persistent terminal.
- The Telegram, Discord and iMessage plugins check direct messages against a sender allowlist. Other people's messages reach the session only after you add them. For Telegram and Discord you pair your account with a code, then lock access with the allowlist policy command. The --channels flag controls which servers are enabled per session, and organizations control availability with managed settings.

### Scheduled tasks and non-interactive use
- Cloud scheduled tasks (formerly routines, research preview) run a saved prompt, repositories and connectors on Anthropic-managed infrastructure, with schedule, API or GitHub triggers. Desktop scheduled tasks and /loop schedule work on your own machine.
- claude -p runs Claude Code non-interactively for scripts and CI, with options such as an allowed-tools list.

## Takeaway
The docs offer parts of the same brake system the article describes: allowlists for who can send work, permission rules (deny, ask, allow) and hooks for what the agent may do, and a way to deny instead of waiting on prompts when nobody is there.
