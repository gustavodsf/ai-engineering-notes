[GUSTAVO'S STORY: 1 or 2 sentences from your work with prompt caching or agents. E.g. an agent resending the same long system prompt and tools on every step, or cache_read_input_tokens at zero on Bedrock.]

When a model writes an answer, it keeps the keys and values it computed for the tokens it already read. That store is the KV cache. The next token uses it instead of recomputing the whole prefix, so the first word of a long prompt takes longer than the ones after it. The cache also takes GPU memory, and it grows with the context.

Prompt caching in the Anthropic API keeps that KV cache between requests, so the next request can skip the prefix it already processed. It only works if the prefix starts exactly the same way. Bedrock's prompt caching follows the same prefix rule. A timestamp at the top of the system prompt, or a tool list that changes between steps, breaks the match. Then you pay for a new cache write. On most models, a cache read costs a tenth of normal input.

I think the order of an agent's prompt should be treated like part of its API contract. Fixed tools and instructions first, whatever changes per request at the end.

Longer version on dev.to: [DEV.TO LINK]

Do you log cache reads for each step of your agents?

#AIEngineering #LLM #PromptCaching
