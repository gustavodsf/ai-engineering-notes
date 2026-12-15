# 1,000+ hours of Claude Code in 17 mins

Source: https://www.youtube.com/watch?v=h_U-7ci4aF0
Channel: Jam With AI (@jamwithai), https://www.youtube.com/channel/UCqbneebdpn4ytLZG9EklhNg
Author: Shirin Khosravi Jam (the channel title is "Jam With AI | Shirin Khosravi Jam"). She says in the description she is an Engineering Manager in AI Engineering with 9+ years of experience building and deploying AI/ML applications.
Published: 18 November 2026
Length: 17:13
Language: English
Views and likes when read (14 December 2026): 10,573 views, 247 likes
Transcript: YouTube auto-generated English captions, read through the TubeAlfred YouTube connector on 14 December 2026 (405 caption lines). The summary follows the chapters in the description and was checked against the captions.

## Idea of the video
Start from one empty repo and climb 10 levels, each adding one thing to the Claude Code setup so that it "will know you, know your project, reach your tools, and run work without you having to sit around there and monitor it". The closing advice: "If you only have to do one thing today, do levels one to four. They take about 10 minutes."

## The ten levels
1. Setup (0:33). Install with one command, check with the version flag, start projects from a template (she uses Copier) that already has CLAUDE.md, a .claude folder with an agent, a skill and a command, and an mcp.json. Run the doctor command. Config files: CLAUDE.md in the project root (shared), in the home folder (personal), CLAUDE.local.md (this checkout only, git-ignored), settings.json (permissions, hooks, environment) and settings.local.json. "The markdown files tell Claude how to work. The settings files control what it is allowed to do." Keep CLAUDE.md very short.
2. Memory (2:34). Import memory from ChatGPT, or merge rules from another tool. Auto memory saves things Claude learned, viewable with /memory. Structure: CLAUDE.md for rules you set, memory for facts Claude learned, a docs folder for reference. Optional third-party tools (Claude Mem, a graph memory server). "Add a tool only when you actually see something being forgot."
3. The prompt that asks first (4:13). "Before you answer, ask me what you need."
4. Projects and worktrees (4:22). Git worktrees: each is a separate copy of the repo on its own branch with its own session. A good CLAUDE.md has the stack, project commands (build, test, lint), structure and folders not to touch, and the definition of done. Nested CLAUDE.md files for special parts. Name sessions and use /resume. Context window: /context to see what fills it, /compact, /clear, /rewind. Switching models mid-session rebuilds the prompt cache, so pick the model at the start.
5. MCP (6:45). MCP servers, scopes (local, project, user), every connected server costs tokens on every message so remove unused ones. Connectors (Gmail, calendar, Drive). In one comparison, a CLI used 35 times fewer tokens than MCP for the same task, so prefer a good CLI such as gh and add trusted commands to the permission allow list. Browser control with Claude in Chrome and Playwright.
6. Artifacts and interactive tools (9:20). Ask for something you can see (HTML report, chart), custom status line with model, context fullness and cost.
7. Skills, hooks, plugins, workflows (10:06). Skills as saved processes in .claude/skills. Install only two or three, and check for security problems before installing any. Hooks: "most of the time Claude does it", but hooks "run a command automatically at a fixed moment every time", in settings.json. Examples: block dangerous commands or protect a .env file before a tool runs, run the formatter and linter after every edit, notify you when Claude finishes, load fresh context at session start. Plugins bundle skills, agents, commands, hooks and MCP servers (private marketplace for teams). Workflows run several steps as one.
8. Agents and /goal (13:00). /goal keeps working until a condition you set is met ("Make the page faster is not a good goal. The page loads in under one second is a brilliant goal"). claude -p runs one task from a script or CI, for example a GitHub action reviewing every pull request. Agent SDK. Subagents: own context, tools and instructions, report back a short result, defined as a markdown file in .claude/agents. Her template has a code reviewer that can only read files. Built-in explore and plan subagents. Give each code-writing agent its own worktree. Experimental agent teams.
9. Productivity habits (14:45). /insights (report on the last 30 days), /btw (side question), /voice. "Combine that with the status line and a hook that notifies you when a long task finishes and you can stop watching the screen."
10. Schedule, Dispatch, Remote Control, Channels (15:13).
   - /loop repeats a prompt on an interval. Routines run a Claude Code prompt in the cloud on a schedule, "like a cron job, but for an agent". Example: every Friday, review the week's changes and draft the release notes. In Cowork, scheduled tasks do the same for non-code work.
   - Dispatch: send a task from your phone and it runs on your computer.
   - Remote Control: drive a session that is already running on your computer from your phone or the web, check what it is doing, answer a question.
   - Channels: push messages from chat apps like Telegram or Discord into a running session. Start with the channels flag and pair with a code. "This is still a research preview, so lock it to an allow list. Only you can send it work."

## Closing demo (16:19)
From her phone she triggers a Friday routine. The agent reads the project rules, plans the change, sends the review to a subagent and posts the summary to the team channel. "I did not even open my laptop." Recap: "Install, remember, ask, organize, connect, show, repeat, delegate, hand off, schedule. We did not make Claude smarter. What changed is how much it knows, what it can reach, and how little you need to actually sit there."

## What the video does not contain
- No rules about what an agent may or may not do on its own. The only limit for the autonomy levels is the channels allowlist. It also says to check skills and plugins before installing them, and puts allowed commands in the permission allow list.
- Level 9 is habits (insights, side questions, voice, notifications). It is not about autonomy by itself.
