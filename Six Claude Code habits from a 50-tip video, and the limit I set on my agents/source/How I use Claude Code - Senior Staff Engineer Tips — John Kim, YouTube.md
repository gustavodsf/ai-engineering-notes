# How I use Claude Code - Senior Staff Engineer Tips

Source: https://www.youtube.com/watch?v=mZzhfPle9QU
Channel: John Kim (@JohnKimLife), https://www.youtube.com/channel/UCiZotp9tZ4uXgXEjHDUYzBQ
Published: 7 February 2026
Length: 46:12
Views and likes when read (14 December 2026): 519,219 views, 11,122 likes, 499 comments
Transcript: YouTube auto-generated English captions, read through the TubeAlfred YouTube connector on 14 December 2026 (1,160 caption lines). The summary below follows the video description's timestamps and checks them against the transcript.

The author describes himself in the video and its description as a Staff Software Engineer. He says he has used Claude Code for about 6 months, around 12 hours a day, and still reads every line of code ("my biggest bottleneck right now"). Note: the description links social profiles under the handle premiumgoblin, while the channel is named John Kim. The name "John Kim" comes from the channel title; it was not confirmed anywhere else.

## Summary of the 50 tips

### Act 1, foundations (tips 1 to 25)

1. Run Claude Code from the project root directory.
2. Run `/init` right away to generate a first CLAUDE.md.
3. CLAUDE.md is hierarchical (files in parent and child folders add up).
4. Keep CLAUDE.md concise. Around 300 lines is a good ceiling. Every extra line uses tokens, and more bloat makes the AI less likely to do what you want.
5. Structure of the file: what the project is, the domain, and validation (how to check the work).
6. Shift+Tab toggles modes.
7. Escape interrupts.
8. Double Escape clears the input.
9. Double Escape on an empty prompt rewinds.
10. Screenshot and drag an image into the session.
11. Add context to screenshots.
12. `/clear` resets the context. Use it when starting a new feature so the old task does not influence the new one.
13. `/context` shows token usage as a visual. "Context is best served fresh and condensed." Use it when Claude seems to have regressed or the bill rises, and look for the biggest offenders. MCP servers are a common one.
14. Let auto-compaction work.
15. `/model` switches models.
16. `/resume` recovers sessions, for example after killing the wrong instance.
17. `/mcp` shows MCP status. He tries hard to avoid MCPs because they blow up the context window, and installs only the ones a project needs.
18. `/help` shows all commands.
19. Git is your safety net.
20. Add a Critical Rules section to CLAUDE.md. The file is read top to bottom, so put the most important rules first. Use "never do X, always do Y" and short examples. Fix a recurring mistake, then add a rule so it never happens again, like a lint file.
21. Ask Claude to update the rules instead of editing CLAUDE.md by hand.
22. Use workflow triggers in CLAUDE.md.
23. Commit CLAUDE.md to git.
24. `--dangerously-skip-permissions` is for throwaway environments only.
25. If you use that flag, combine it with allowlists.

### Act 2, daily workflow (tips 26 to 32)

26. Start features in plan mode. He iterates with Claude, challenges the first answer and spends the effort at this stage, because once the context and the execution spec are good, generating the code is the easy part.
27. Fresh context beats bloated context. Avoid piles of "try this, then try that" in one session.
28. Persist before ending a session, for example by asking Claude to save the work to a local CLAUDE.md or a "second brain" folder, then load it in the next session.
29. Lazy load context. Load saved context only when you ask for it.
30. Give Claude verification commands. He calls it the single most important thing for an automated loop that generates good code on the first try. Examples: build in Xcode, debug logs plus reading the logs, performance traces, browser automation, end-to-end tests.
31. Consider Opus for complex work.
32. Read the thinking blocks.

### Act 3, power user (tips 33 to 40)

33. Four composability primitives: skills, commands, MCPs and subagents.
34. Skills are recurring workflows.
35. Commands are quick shorthand.
36. Never create commands manually. Ask Claude to do it.
37. MCPs are documentation for external services.
38. Ask Claude to install MCPs.
39. Subagents give isolated context.
40. Avoid instruction overload.

### Act 4, advanced (tips 41 to 50)

41. Run multiple instances in parallel. He says juggling them is "the next step function change", and that his bottleneck is how much context switching he can do in his head.
42. Use split panes in the terminal (iTerm).
43. Enable notifications, for example a sound when execution finishes.
44. Git worktrees for isolation. With several instances on the same project, you cannot edit the same project locally unless each one has its own worktree.
45. `/chrome` connects the browser.
46. The browser connection is powerful for debugging.
47. Hooks intercept actions, before or after a tool runs.
48. Auto-format with a PostToolUse hook (linting and formatting after each edit).
49. Block dangerous commands with hooks. He says he has not set this up, because he works on side projects with remote backups, but for real work you probably want something.
50. Explore the plugin ecosystem. A plugin bundles skills, MCPs, subagents and scripts.

### Closing line

"Context is king. You got to keep it fresh, keep it relevant. You essentially need to give Claude the context that it needs and nothing more."
