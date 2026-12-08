# Prompt caching

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching  
Author: Anthropic (Claude API documentation)  
Date: undated docs page  
Verified: HTTP 200, full text read on 7 December 2026

## Key points

- Prompt caching lets the API "resume from specific prefixes in your prompts", reducing processing time and cost for prompts with consistent elements.
- Two ways to enable it: automatic caching (one `cache_control` at the top level of the request; the breakpoint goes on the last cacheable block and moves forward as the conversation grows) and explicit cache breakpoints (`cache_control` on individual content blocks).
- How it works: the system checks whether a prompt prefix up to a cache breakpoint is already cached from a recent query. If found, it uses it; otherwise it processes the full prompt and caches the prefix once the response starts.
- Lifetime: 5 minutes by default, refreshed at no extra cost each time the cached content is used. Measured from the start of the request that writes or reads the entry, so time spent generating counts against it. A 1-hour duration is available at extra cost.
- The cache covers the full prefix: `tools`, `system`, and `messages` (in that order), up to and including the block with `cache_control`.
- Pricing multipliers: 5-minute cache write 1.25x base input; 1-hour cache write 2x; cache read 0.1x on most models. Footnotes: cache hits on Claude Fable/Mythos 5.1 and 5.2 are 0.025x; on Claude Opus 5.5 and Sonnet 5.5 they are 0.05x.
- Prefix checking: a `cache_control` writes exactly one cache entry, a hash of the prefix ending at that block. On the next request the API checks the hash at the breakpoint and walks backward one block at a time, at most 20 positions (the lookback window), looking for entries that prior requests wrote.
- Common mistake: a timestamp in a block before the user message, with `cache_control` on that changing block. The hash differs every request, and no earlier position has a written entry, so there is no hit and a fresh write is paid every time. Fix: put `cache_control` on the last block whose prefix is identical across requests.
- Up to 4 cache breakpoints per request. Breakpoints themselves add no cost.
- Minimum cacheable prompt length (Claude API and some platforms): 512 tokens on the newest models (Fable 5.x, Mythos 5.x, Opus 5.x, Sonnet 5.5, Haiku 5.5); 1,024 on Opus 4.8, Sonnet 5, Sonnet 4.6 and some retired models; 2,048 on Mythos Preview and Opus 4.7; 4,096 on Opus 4.6, Opus 4.5 and Haiku 4.5. Shorter prompts are processed without caching and no error is returned. Check usage: if `cache_creation_input_tokens` and `cache_read_input_tokens` are both 0, the prompt was not cached.
- A cache entry only becomes available after the first response starts, so parallel requests sent at the same time may not hit.
- Can be cached: tool definitions, system content, text messages, images and documents, tool use and tool results. Thinking blocks cannot be marked directly but can be cached with earlier assistant turns.
- Invalidation hierarchy tools → system → messages; a change at a level invalidates that level and all later ones. Changing tool definitions (names, descriptions, parameters) invalidates the entire cache. Toggling web search or citations, or switching speed, invalidates system and message caches. Changing `tool_choice` only affects message blocks.
- Newer options: on several current models a `{"role": "system"}` message appended inside `messages` adds a system instruction without invalidating the system or message caches. A beta header (`inline-tools-2026-09-15`) allows adding a tool mid-conversation through a `tool_addition` block without editing `tools`, keeping the cached prefix.
- Data retention: Anthropic does not store the raw text of prompts or responses. KV (key-value) cache representations and cryptographic hashes of cached content are held in memory only, not stored at rest, and deleted after the cache lifetime (minimum 5 minutes or 1 hour).
- Usage fields: total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens.

## Takeaway

Prompt caching reuses the KV cache of a prompt prefix across requests. It is prefix-based and hash-based: anything that changes early in the prompt, especially tool definitions and the system prompt, breaks the match from that point on.
