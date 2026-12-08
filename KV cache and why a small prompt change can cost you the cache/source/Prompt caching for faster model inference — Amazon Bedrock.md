# Prompt caching for faster model inference

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html  
Author: Amazon Web Services (Amazon Bedrock User Guide)  
Date: undated docs page  
Verified: HTTP 200, full text read on 7 December 2026

## Key points

- Optional feature for supported models to reduce inference response latency and input token costs. Useful for workloads with long, repeated contexts (example: a chatbot where users upload documents and ask questions about them).
- Two types. Implicit: Bedrock and the model automatically try to reuse eligible prompt prefixes, no cache controls needed; best effort, an identical prompt does not guarantee a hit. Explicit: you opt in with model-specific cache controls or cache checkpoints.
- Prompt prefixes should remain static between requests. Changes to a prompt prefix in later requests result in cache misses. Advice: keep static content at the beginning and dynamic content at the end.
- Cache checkpoints mark the contiguous subsection of the prompt to cache. Minimums currently range from 512 to 4,096 tokens per checkpoint, depending on the model, counted cumulatively over tools, system and messages. A checkpoint before the minimum still lets inference succeed, but nothing is cached.
- TTL resets with each successful cache hit. Many models support 5 minutes; Claude models in the table support 5 minutes and 1 hour.
- A cache entry is stored on the server that processed the request, and a later request can read it only if that server handles it before the entry expires. Requests served by a different server (for example in another Region) write a new entry.
- With cross-region inference, optimizations at times of high demand may lead to increased cache writes.
- Billing: three rates. Cache writes (can be higher than standard input, depending on the model), cache reads (reported as cached tokens, cache-read rate), and everything else at standard input.
- Support does not guarantee a hit; check the cache usage fields. Converse API returns `cacheReadInputTokens` and `cacheWriteInputTokens`; total input = inputTokens + cacheReadInputTokens + cacheWriteInputTokens.
- Only for on-demand inference endpoints, not the batch inference API.
- Claude models on Bedrock support explicit caching, up to 4 checkpoints, in `system`, `messages` and `tools`. When a request has a checkpoint, Claude also checks earlier content-block boundaries and reads the longest prefix already cached; the lookback checks only about 20 content blocks. Multiple checkpoints help when parts change at different times, e.g. one after tool definitions, one after the system prompt, one after a reference document.
- Claude on Bedrock best practice: keep the 5-minute cache for prompts used more often than every 5 minutes. Use the 1-hour cache when prompts are used less often than every 5 minutes but more often than hourly (e.g. an agentic side-agent that takes longer than 5 minutes), when latency matters, or to improve rate limit use, since cache hits are not deducted from the rate limit.

## Takeaway

Bedrock follows the same prefix rule as Anthropic: static content first, changing content last. It adds operational caveats (server-local entries, cross-region routing, best-effort implicit caching) and the usage fields to verify hits.
