---
title: "Six Claude Code habits from a 50-tip video, and the limit I set on my agents"
published: false
description: "Six habits from a Claude Code video with 50 tips that match how I work with coding agents: small context, plan first, a short CLAUDE.md, a way to verify, watching context use, and one worktree per agent. Plus the limit I put on what my agents do alone."
tags: ai, claudecode, productivity, softwareengineering
---

I watched a video with 50 Claude Code tips by John Kim, who describes himself as a Staff Software Engineer. He says he has used Claude Code for about six months, around 12 hours a day. I already did about half of what he covers. The other half made me look again at a few of my habits.

Claude Code is a coding agent that runs in your terminal. It reads your repository, edits files and runs commands. Most of what follows works with any coding agent, and the commands are the ones Claude Code uses. Here are the six points that matched my daily routine best, and one rule about autonomy that I learned the hard way.

## Keep the context small and write the progress down

A coding agent works inside a context window. Everything in the session goes into it: your prompts, the files it read, the output of every command and every failed attempt. The longer the session runs, the more the agent has to sort through, and the worse its answers get. John calls this bloated context and says fresh context beats it. The Claude Code best-practices docs give similar advice, which is to run `/clear` between unrelated tasks.

My routine for a task that needs more than one session goes like this. Before I close the session, I ask the agent to save the progress in a file called PROGRESS.md. In the next session I run `/clear` and tell it to read @PROGRESS.md and continue. The @ points the agent at a file. The new session starts with a short, clean summary and nothing else.

I avoid `/resume` on a long session. It brings back the full old history, including everything that made the session heavy. John presents `/resume` as a way to recover a session you closed by accident, and for that it works. When the goal is a fresh start, I would rather give the agent a short file.

## Plan before code

Pressing Shift+Tab in Claude Code cycles through modes, and one of them is plan mode, where the agent proposes a plan before it changes anything. John starts every feature there. He argues with the plan and does not accept the first answer. He spends most of his effort at this stage because, once the context and the spec are good, generating the code is the easy part.

I follow the same order. The business decision has to be closed before the first line of code is written. If it stays open, the agent has to guess.

## A short CLAUDE.md with the critical rules at the top

CLAUDE.md is a file the agent reads at the start of every session. It holds the rules of the project, such as commands to run, conventions and known traps. Every line in it takes space in the context, and John says a bloated file makes the agent less likely to do what you ask. He aims for around 300 lines at most. The Anthropic docs recommend staying under 200. He also puts the critical rules at the top, because he believes the file is read top to bottom with the priority kept in that order.

I run `/init` to generate a first version. After that, when the agent gets something wrong, I fix the problem and then ask Claude to update the rules so the mistake does not come back. I do not edit the file by hand. John compares these rules to lint files, and I agree with the comparison, because each rule exists to stop one specific mistake from happening twice.

## Give the agent a way to check its own work

An agent with no way to verify its work decides it is done by guessing. So I write the test, lint and build commands in CLAUDE.md. With them, the agent can run the checks, read the output and fix what fails before it hands the work back to me.

John lists other loops, such as adding debug logs, running the app and reading the logs, or driving a browser to check a page. Anthropic's docs add a detail I like. They suggest asking the agent for the evidence, which means the command it ran and its output. A bare "all tests pass" tells you very little.

## Look at the tank

`/context` shows how much of the context window is already used and what is using it. `/mcp` lists the MCP servers connected to the session. MCP is a protocol that lets an agent use outside tools and services, and the tool descriptions of each connected server are loaded into the context.

John says to run `/context` when the agent seems to have gotten worse or when your usage bill goes up. He says MCP servers are a common reason, so he installs one only when a project needs it. I think of the two commands as the fuel gauge of a session.

## One worktree per agent

A git worktree is a second checkout of the same repository in another folder, on its own branch. It shares the git history with the original, so it is cheap to create:

```
git worktree add ../feature-x -b feature-x
```

If two agents work in the same folder, they edit the same files and step on each other. John says the same thing about running several instances on one project, and that worktrees are the way around it. I run Claude, Codex and Grok in parallel, each one in its own worktree on its own branch. Claude Code also has `claude -w feature-auth`, which creates the worktree for you. The docs warn that a fresh worktree has no gitignored files such as `.env` and no installed dependencies, so check that before you start the agent.

## Limit what the agent can do alone

One more rule comes from my own experience, and I learned it the hard way. Today, in my flows, no agent pushes code, replies to a comment or opens a pull request in a company repository without my approval. The agent monitors, warns me and waits.

Anthropic's docs ask five questions before you leave an agent running unattended. Two of them are what the agent is allowed to touch, and who signs off on the result. Their permission example puts `git push` under an `ask` rule, which makes the agent stop and request approval each time. That matches the boundary I use today.

## What I want to test next

Hooks are commands that run at fixed points in the agent's loop, for example before or after it uses a tool. A line in CLAUDE.md is followed most of the time. A hook runs every time, because the agent is not the one deciding to run it.

I plan to try two. The first blocks destructive commands. The second runs the formatter after every edit, which the Anthropic docs show as a PostToolUse hook. John mentions both and says he has not set up the blocking one, because he works on side projects with remote backups. For real work, he says, you probably want something.

The video description lists all 50 tips with timestamps, so you can pick the ones that fit your own routine.

## Sources

- John Kim, [How I use Claude Code - Senior Staff Engineer Tips](https://www.youtube.com/watch?v=mZzhfPle9QU) (YouTube, February 2026)
- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
