---
title: "KV cache, and why a small prompt change can cost you the cache"
published: false
description: "What the KV cache is, why it makes the first word of an answer slower and uses GPU memory, and how prompt caching reuses it between requests only when the prompt starts exactly the same way."
tags: ai, llm, promptcaching, machinelearning
---

I worked on an edtech project for McGraw Hill, where we ingested PDFs and students searched for topics. That's where I started paying attention to the KV cache and to how much of a prompt gets processed again from one request to the next.

## What the KV cache is

The KV cache is a memory that a language model keeps while it writes an answer, so it doesn't have to redo work it already did for the tokens it read before. A token is a word or a piece of a word, and the model produces its answer one token at a time.

In each attention layer of the model, every token is turned into three vectors: a query, a key and a value. To pick the next token, the model compares the query of the current token with the keys of the earlier tokens. The result decides how much of each earlier token's value goes into the next prediction.

The [Hugging Face docs on caching](https://huggingface.co/docs/transformers/cache_explanation) explain why the keys and values can be stored and reused. In the kind of attention these models use, a token can't look at the tokens that come after it. So once a token has been processed, its key and value stay the same, no matter what is added later. The model can save them instead of computing them again. That saved set of keys and values, kept for every layer, is the KV cache. It grows by one entry for every new token.

The example I like is a tech lead reviewing a long pull request, file by file. For each file she writes two short notes: what the file is about (the key) and what she found in it (the value). When she gets to the last file, she doesn't reread the earlier ones. She looks over her notes and decides how much each earlier file matters for this one. Her notepad is the KV cache. It saves her the rereading, but it takes up space on the desk. And if the author pushes a change to the first file, the notes she took from there on no longer match, so she has to redo them.

Writing an answer has two phases. In prefill, the model reads the whole prompt and fills the cache for every prompt token. In decode, it produces one token, adds that token's key and value to the cache, and repeats. So with a long prompt the first word takes longer to show up, and the words after it come faster. A [Hugging Face post on KV caching in nanoVLM](https://huggingface.co/blog/kv-cache) calls the cache a trade-off between speed and memory.

The [vLLM blog on PagedAttention](https://vllm.ai/blog/2023-06-20-vllm) from 2023 describes the KV cache as large and dynamic. For LLaMA-13B it took up to 1.7 GB for a single sequence, and its size depends on the sequence length, which nobody knows in advance. The systems they measured reserved space for the maximum possible length of each request and wasted 60% to 80% of KV cache memory. PagedAttention splits the cache into blocks that don't need to sit next to each other in memory, an idea borrowed from paging in operating systems, and brought that waste under 4%.

That post is from 2023 and models have changed since, so I wouldn't quote 1.7 GB as a current figure. Still, every request keeps its own cache in GPU memory while it runs, and that cache grows with the context. When the memory runs out, the server has to batch fewer requests.

## Prompt caching reuses the prefix between requests

Inside a single answer, the KV cache saves the model from recomputing the tokens it already read. Many applications, though, send the same beginning of the prompt again and again, like the same instructions, tool definitions or documents. So some model APIs offer prompt caching, which keeps the processed beginning of a prompt and reuses it on the next request.

Anthropic's [prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) say the API can "resume from specific prefixes in your prompts." Its data retention section says the KV cache representations of cached content are held in memory only and deleted after the cache lifetime ends. Amazon Bedrock describes [prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) as a way to reduce response latency and input token costs for workloads with long, repeated contexts.

The cache only covers a prefix, built from the start of the prompt. On Anthropic's API the order is tools, then system, then messages. If the next request starts with exactly the same tokens, the provider can reuse the cached work. If something changes early, the prefix no longer matches from that point on, and everything after the change is processed again.

Anthropic's docs also explain how the API finds a match. A `cache_control` marker writes one cache entry, a hash of the prefix that ends at that block. On the next request the API checks the hash at your marker and, if it doesn't match, walks back up to 20 blocks looking for an entry that an earlier request wrote. It only finds entries that were written, so it won't cache a stable part of the prompt on its own. Their example of a common mistake is a timestamp placed before the user message, with the marker after it. The timestamp changes every request, so the hash never matches, and you pay for a new cache write every time without ever getting a read.

On Anthropic's API, writing to the 5-minute cache costs 1.25 times the base input price, and a 1-hour cache write costs 2 times. Reading from the cache costs 0.1 times the base input price on most models. On Claude Opus 5.5 and Sonnet 5.5 it costs 0.05 times. The default lifetime is 5 minutes, counted from the start of the request, and each hit refreshes it at no extra cost. There is also a minimum length before anything gets cached, from 512 tokens on the newest models to 4,096 on some older ones, and a shorter prompt is processed without caching and without an error.

Bedrock offers two kinds of prompt caching. Implicit caching tries to reuse prefixes on its own, and explicit caching lets you add cache checkpoints. Both Anthropic's and Bedrock's docs give the same advice: keep static content at the beginning and put what changes at the end. Bedrock also points out that a cache entry lives on the server that handled the request, so a later request only reads it if the same server handles it before it expires. With cross-region inference, Bedrock says that at times of high demand its routing can lead to more cache writes.

An agent loop sends the tool definitions, the system prompt and the growing history on every step, so most of each request repeats the previous one. Prompt caching helps a lot in that loop, and a small change at the start of the prompt can undo it on every step.

Anthropic's table of what invalidates the cache puts tool definitions at the top of the hierarchy. Changing a tool's name, description or parameters invalidates the tools cache and everything after it. Changing the system prompt invalidates the system and messages caches. A change to `tool_choice` only affects the messages. So an agent that adds the current time to the top of its system prompt, or loads a different set of tools depending on the task, can lose the cache on every step without any error. You only see it in the usage fields, when `cache_read_input_tokens` stays at zero.

Anthropic now has ways around some of these cases on newer models. On several current Claude models you can append a system message inside `messages` instead of editing the top-level `system` field, and on models that support mid-conversation tool changes a beta header lets you add a tool without touching the `tools` array.

## Where I land on it

I think the order of the prompt should be treated like part of the API contract of an agent. Tool definitions first, then the fixed instructions, then the reference material, and the user's latest message and anything that changes per request at the end. I'd also log `cache_read_input_tokens` and `cache_creation_input_tokens` for each step, because a cache miss doesn't fail loudly.

There are trade-offs. A cache write costs 25% more than normal input, so caching a prefix that is never reused makes the request more expensive. The 5-minute lifetime is short for a user who reads the answer and thinks for a while before replying, and the 1-hour option doubles the write price. For teams that run their own models, prompt caching from a provider doesn't come into it, and the KV cache is still memory they have to manage on their GPUs.

If you run agents in production, do you track cache reads per request, or did you only find out about a miss when the bill came?
