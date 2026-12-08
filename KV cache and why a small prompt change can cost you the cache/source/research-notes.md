# Research notes

Topic chosen by Gustavo on 7 December 2026: KV cache. Target slot: Tuesday 08/12/2026 if merged in time, otherwise Thursday 10/12/2026.

## Angle

Explain the KV cache plainly for engineers who have never heard of it, then connect it to what app engineers actually configure: prompt caching in the Anthropic API and Amazon Bedrock, where the cache only covers a prefix that starts exactly the same way. The agent angle follows from that: tool definitions and the system prompt sit at the start of the prefix, so changing them loses the cache.

## Sources read in full (7 December 2026, all HTTP 200)

1. Hugging Face Transformers docs, "How caching works": https://huggingface.co/docs/transformers/cache_explanation
2. Hugging Face blog, "KV Cache from scratch in nanoVLM": https://huggingface.co/blog/kv-cache
3. vLLM blog, "vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention": https://vllm.ai/blog/2023-06-20-vllm
4. Anthropic docs, "Prompt caching": https://platform.claude.com/docs/en/build-with-claude/prompt-caching
5. AWS, "Prompt caching for faster model inference" (Bedrock): https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html
6. Background only, not cited: Anthropic announcement, "Prompt caching with Claude": https://claude.com/resources/articles/prompt-caching

## Claim → source map

| Claim in the drafts | Source |
| --- | --- |
| Tokens become query, key and value vectors; the new token's query is compared with earlier keys to weigh earlier values | HF Transformers docs (attention formula); nanoVLM post |
| Causal attention: a processed token's key and value never change, so they can be cached; caching is per layer | HF Transformers docs |
| Adding a token leaves earlier K and V identical (5-token check) | nanoVLM post |
| Prefill builds the cache for the whole prompt; decode adds one token at a time | nanoVLM post |
| Cache is a speed/memory trade-off | nanoVLM post |
| KV cache up to 1.7 GB for one sequence in LLaMA-13B; 60–80% memory waste in older systems; PagedAttention under 4%; shared blocks | vLLM blog (2023, flagged as old in the article) |
| Prompt caching lets the API resume from specific prefixes; cached content is KV cache representations held in memory | Anthropic docs |
| Order tools → system → messages; invalidation flows down that hierarchy; tool definition changes invalidate the whole cache; `tool_choice` affects only messages | Anthropic docs |
| `cache_control` writes one hash entry; 20-block lookback only finds earlier writes; timestamp mistake | Anthropic docs |
| Prices: write 1.25x (5m), 2x (1h); read 0.1x most models, 0.05x Opus 5.5 and Sonnet 5.5; 5-minute default lifetime from request start, refreshed on hit | Anthropic docs |
| Minimum cacheable length 512 to 4,096 tokens depending on model; no error if too short | Anthropic docs and Bedrock docs |
| Static content first, dynamic last; server-local cache entries; cross-region routing can increase writes | Bedrock docs |
| Mid-conversation system message and tool additions that keep the cached prefix | Anthropic docs |

## Original example

A tech lead reviewing a long pull request file by file, writing two notes per file (what it is about = key, what she found = value), and consulting her notes instead of rereading earlier files. A change pushed to the first file makes the later notes stale. Not taken from any source (the HF docs use a conversation analogy; vLLM uses OS paging).

## Points to watch

- Bedrock's prompt caching page does not use the words "KV cache"; only Anthropic's does. The drafts attribute the KV cache link to Anthropic only.
- Discrepancy between docs: Anthropic lists a 2,048-token minimum for Claude Opus 4.7; the Bedrock table lists 4,096 for Claude Opus 4.7. The drafts avoid per-model minimums for Opus 4.7 and only give the 512 to 4,096 range.
- The vLLM numbers are from June 2023; the article says so.
- Gustavo's personal story (sent 7 December 2026): it came from an edtech project for McGraw Hill, where the team ingested PDFs and students searched for topics. Both drafts open with it, written only from those facts.
- The sentence about newer mid-conversation system/tool features does not claim anything about Gustavo's experience; he can confirm or cut it.
- Opinion to confirm: prompt order treated "like part of the API contract of an agent"; logging cache read/creation tokens per step.
- No image in this PR. The infographic will be generated in ChatGPT separately.
