# AI Engineering Notes

Notes and drafts behind my LinkedIn posts and, for newer posts, the full article on dev.to.

## Workflow

I choose the topic. The draft is compiled in this repository on a branch and opened as a pull request. I review and merge. Only the merged version is published, on LinkedIn and (when there is one) on dev.to. Nothing is published from a branch that has not been merged.

## Layout

One folder per post, named after the post title:

- `linkedin-post.md` — the LinkedIn text
- `devto-post.md` — the full article for dev.to (newer posts only)
- `first-comment.md` — the first comment on the LinkedIn post, with the dev.to link (newer posts only)
- `image.png` — the English infographic
- `source/` — notes, transcripts and other references used for the post

Older posts were published as LinkedIn-only pieces, so they have no `devto-post.md`. New drafts arrive in their own pull requests, in this layout, and are added to the index when that PR is merged.

Published LinkedIn posts include a "More detail in:" link to this repository and to the post folder (`…/tree/main/<folder>`). Those are folder links, not file links, so they still work after this layout change. Source notes now live under `source/` inside each folder.

## Posts

1. [You're probably still overprompting Claude](./You%27re%20probably%20still%20overprompting%20Claude/) – Three habits for newer Claude models: don't spawn a subagent for every task, audit old instructions with `/doctor prompt-audit`, and use `/goal` so Claude doesn't stop early.
2. [No AI slop, a manifesto for better work](./No%20AI%20slop%2C%20a%20manifesto%20for%20better%20work/) – What "AI slop" is, and three habits to avoid it: review what matters, put real checks before the human, and measure what shipped.
3. [Clean code, but nobody dares to change it](./Clean%20code%2C%20but%20nobody%20dares%20to%20change%20it/) – Technical, cognitive and intent debt are three different problems; AI can pay the first while growing the other two, so pay the why first, then the understanding, then the code.
4. [AI made features cheap to build, so start deleting some](./AI%20made%20features%20cheap%20to%20build%2C%20so%20start%20deleting%20some/) – Why a team should measure feature usage and delete features that don't earn their place when agents make building cheap. Draft for Thu 03/12: full dev.to article and a short LinkedIn summary.
5. [KV cache and why a small prompt change can cost you the cache](./KV%20cache%20and%20why%20a%20small%20prompt%20change%20can%20cost%20you%20the%20cache/) – What the KV cache is inside a language model and why it uses GPU memory, and how prompt caching in the Anthropic API and Bedrock reuses the processed prefix only when it stays the same, which matters for agents. Draft for this week: full dev.to article and a short LinkedIn summary.
6. [Six Claude Code habits from a 50-tip video, and the limit I set on my agents](./Six%20Claude%20Code%20habits%20from%20a%2050-tip%20video%2C%20and%20the%20limit%20I%20set%20on%20my%20agents/) – Six habits from a 50-tip Claude Code video (small context, plan first, short CLAUDE.md, a way to verify, watching context use, one worktree per agent) and the rule that agents don't push, reply or open PRs in company repos without approval. Draft for the next post day: full dev.to article and Gustavo's own LinkedIn text.
9. [Microkernel architecture, and how a plugin system grows without touching its core](./Microkernel%20architecture%2C%20and%20how%20a%20plugin%20system%20grows%20without%20touching%20its%20core/) – The microkernel (plugin) architecture style explained from scratch: a minimal core, plugins, a contract, a registry, the rule that plugins never talk to each other, what it costs, and when to use it. Draft for the next free Tue/Thu after the Shirin post: full dev.to article and a short LinkedIn post.
