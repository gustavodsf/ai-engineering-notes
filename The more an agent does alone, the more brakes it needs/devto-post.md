---
title: "The more an agent does alone, the more brakes it needs"
published: false
description: "A 17-minute video climbs ten levels of Claude Code setup. The last levels let an agent work while you are away. Here is what those levels add, why an unattended agent needs limits, and the approval rules I put on mine."
tags: ai, claudecode, agents, softwareengineering
---

Shirin Khosravi Jam is an Engineering Manager in AI Engineering and runs the channel Jam With AI. Her video [1,000+ hours of Claude Code in 17 mins](https://www.youtube.com/watch?v=h_U-7ci4aF0) takes one empty repository and climbs ten levels. Each level adds one thing to the setup, and she says the first four take about ten minutes and are the ones to do today.

I already wrote about a different video with 50 Claude Code tips, which covers habits like keeping context small and using one worktree per agent. <!-- TODO: replace this comment with the dev.to link to the earlier post (the "Six Claude Code habits from a 50-tip video" article) once it is published. -->This article looks at the other end of her ladder, where the agent works while you are not watching, and at the limits I put on mine.

## The ten levels in short

The first four levels are setup. Level 1 is the install and the config files, level 2 is memory, level 3 is a prompt that makes the agent ask you questions before it answers, and level 4 is project instructions, worktrees and managing the context window. Level 5 connects the agent to tools through MCP servers and connectors, and level 6 asks for visual output, such as an HTML report, instead of walls of text. Level 7 saves your process as skills, hooks, plugins and workflows.

Those seven levels make the agent better when you sit next to it. The last three change who is sitting there.

## Levels 8 to 10, where the agent works alone

Level 8 is about agents. A goal command keeps the agent working across many steps until a condition you set is met. Shirin says the condition is the important part. "Make the page faster" is a bad goal, and "the page loads in under one second" is a good one. You can also run Claude Code without the interactive screen, using the `-p` flag, so a script or a CI job runs one task. Her example is a GitHub action that reviews every pull request. A subagent is a helper with its own context, its own tools and its own instructions. The main session hands it a task and receives a short result back, so what the helper read does not fill your context. In her template, the code reviewer subagent can only read files, so it can never change your code.

Level 9 is a set of small habits, and one of them matters here. A hook that notifies you when a long task finishes, together with a status line, lets you stop watching the screen. A hook is a command that the tool runs automatically at a fixed moment, such as before a tool call or after an edit.

Level 10 is where you stop starting the work by hand. A loop command repeats a prompt on an interval. Scheduled tasks, which she calls routines, run a Claude Code prompt in the cloud on a schedule, like a cron job for an agent. Her example is a Friday task that reviews the week's changes and drafts the release notes. Dispatch sends a task from your phone and the work runs on your computer. Remote Control lets you drive a session that is already running on your computer from your phone or the web, to check on it or answer a question. Channels push messages from chat apps like Telegram or Discord into a running session. In her closing demo she triggers a Friday routine from her phone. The agent reads the project rules, plans the change, sends the review to a subagent and posts the summary to her team channel, and she never opens her laptop.

## Why an unattended agent needs limits

When you watch a session, a wrong assumption costs you a message or two. When nobody watches, the agent can build on that assumption for hours, and the first sign is the result.

For channels, Shirin gives one instruction. They are a research preview, so lock them to an allowlist where only you can send the agent work. The Anthropic documentation for channels explains why. A message from a channel is injected directly into the running session, and the Telegram and Discord plugins check direct messages against a sender allowlist, so other people's messages reach the session only after you add them.

An allowlist answers who can ask. It says nothing about what the agent may do once someone has asked. The Claude Code docs cover that part with two tools.

Permission rules decide what the agent may run, read and fetch. They are checked in the order deny, then ask, then allow, and the first match wins. A broad deny rule cannot be overridden by a narrower allow rule. A rule can also be set to ask, so the agent has to stop and request approval. For sessions with nobody at the keyboard, a setting called `denyInsteadOfPrompting` turns every call that would wait for a prompt into a denial, so the session keeps working instead of hanging.

Hooks run every time. Shirin makes the same point with rules in CLAUDE.md. You write "always run the linter" and Claude does it most of the time, while a hook runs a command at a fixed moment every time. A hook that runs before a tool call can block it. The hooks guide shows one that stops edits to files such as `.env` by exiting with code 2.

## The brakes I use

<!-- TODO (Gustavo): confirm each personal claim in this section, which comes from the LinkedIn base text written by another assistant. The one to confirm first is "I got here after seeing an agent push code without authorization" below. The others are the 15-minute runners and the approval rules (one approval per action, on one line of a local file; in personal projects my PR comment authorizes; someone else's comment only produces a warning). -->
I am at this stage in my software development lifecycle flow. I have scheduled runners that start every 15 minutes, look at the pull requests and issues of my projects, and do the work.

<!-- TODO (Gustavo): confirm this claim or remove it. "Cheguei nisso depois de ver agente mandando código sem autorização" was written by another assistant and you were explicitly asked to confirm it. -->
I got here after seeing an agent push code without authorization. That is why more autonomy gets more brakes in my setup, and these are the rules.

The agent watches each pull request and tells me when there is a comment. It replies or changes code only with my approval. Push, opening a pull request and replying to a review in a company repository need explicit approval, and each approval covers a single action. I record it as one line in a local file. In a personal project, a comment from me on the pull request authorizes the action. A comment from anyone else only produces a warning to me.

Shirin's allowlist limits who can send the agent work. I went a step further and limited what the agent can do alone, whoever asked.

I would rather have an agent that waits 15 minutes for my approval than one that finishes everything alone and leaves me explaining afterward.

## Before you schedule anything

Do levels 1 to 4 today, as Shirin suggests. Then, before the first scheduled task, write down what the agent never does without you. Push, replying to people and opening pull requests in shared repositories are the ones I wrote down first.

## Sources

- Shirin Khosravi Jam, [1,000+ hours of Claude Code in 17 mins](https://www.youtube.com/watch?v=h_U-7ci4aF0) (Jam With AI, YouTube, November 2026)
- Anthropic, [Configure permissions](https://code.claude.com/docs/en/permissions), [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) and [Push events into a running session with channels](https://code.claude.com/docs/en/channels)
