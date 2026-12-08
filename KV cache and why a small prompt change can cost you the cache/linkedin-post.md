I worked on an edtech project for McGraw Hill where we ingested PDFs and students searched for topics. That's where I started paying attention to the KV cache.

The KV cache is a memory a language model keeps while writing an answer, one token at a time. For each token it already read, it stores a key and a value in every layer. For the next token, it looks those up instead of starting from the beginning again.

The model fills this cache while reading the prompt, so with a long prompt the first word of the answer takes longer to appear than the ones after it. The cache also takes GPU memory, and it grows as the conversation gets longer.

Many model APIs also let you reuse it between requests, a feature called prompt caching. It only works if the prompt starts exactly the same way as before. A timestamp at the top of the system prompt, or a tool list that changes between steps, is enough to lose it, and then the beginning of the prompt is processed again.

I think the order of an agent's prompt should be treated like part of its API contract. Fixed tools and instructions first, whatever changes per request at the end.

Longer version on dev.to: [DEV.TO LINK]

Do you log cache reads for each step of your agents?

#AIEngineering #LLM #PromptCaching
