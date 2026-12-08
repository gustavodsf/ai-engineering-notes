---
title: "KV cache, and why a small prompt change can cost you the cache"
published: false
description: "What the KV cache is, why it makes the first word of an answer slower and uses GPU memory, and how reusing it between requests only works when the prompt starts exactly the same way."
tags: ai, llm, promptcaching, machinelearning
---

I worked on an edtech project for McGraw Hill, where we ingested PDFs and students searched for topics. That's where I started paying attention to the KV cache and to how much of a prompt gets processed again from one request to the next.

## What the KV cache is

The KV cache is a memory that a language model keeps while it writes an answer, so it doesn't redo work it already did for the text it read before.

A language model splits the text into tokens, which are words or pieces of words, and it writes its answer one token at a time. Each new token depends on all the tokens before it, both the prompt and the tokens the model has already written.

The part of the model that connects a token to the earlier tokens is called attention, and a model stacks many attention layers on top of each other. In each layer, every token is turned into three vectors, which are lists of numbers. The query is what the current token is looking for. The key describes what an earlier token is about, so it can be matched against that query. The value is the information the earlier token passes on. To pick the next token, the model compares the current token's query with the keys of the earlier tokens, and the result decides how much of each earlier token's value goes into the prediction.

The [Hugging Face docs on caching](https://huggingface.co/docs/transformers/cache_explanation) explain why the keys and values can be stored. In the kind of attention these models use, a token can't look at the tokens that come after it. So once a token has been processed, its key and value stay the same, no matter what gets added later. That means the model can compute them once, save them, and read them back for every new token. The saved keys and values, kept for every layer, are the KV cache. It grows by one entry per layer for every new token.

The example I like is a tech lead reviewing a long pull request, file by file. For each file she writes two short notes: what the file is about (the key) and what she found in it (the value). When she gets to the last file, she doesn't reread the earlier ones. She looks over her notes and decides how much each earlier file matters for this one. Her notepad is the KV cache. It saves her the rereading, but it takes up space on the desk. And if the author pushes a change to the first file, the notes she took from there on no longer match, so she has to redo them.

Writing an answer has two phases. In prefill, the model reads the whole prompt and fills the cache with the keys and values of every prompt token. In decode, it produces one new token, adds that token's key and value to the cache, and repeats. Prefill has to process the entire prompt before the first word of the answer can come out, so with a long prompt that first word takes longer to show up. After that, each new token only needs its own keys and values computed, and the rest comes from the cache.

The cost of saving this work is memory. A [Hugging Face post on KV caching in nanoVLM](https://huggingface.co/blog/kv-cache) calls the cache a trade-off between speed and memory. The [vLLM blog on PagedAttention](https://vllm.ai/blog/2023-06-20-vllm), from 2023, describes the KV cache as large and dynamic. For LLaMA-13B it took up to 1.7 GB for a single sequence, and its size depends on the sequence length, which nobody knows in advance. The systems they measured reserved space for the maximum possible length of each request and wasted 60% to 80% of KV cache memory. PagedAttention splits the cache into blocks that don't need to sit next to each other in memory, an idea borrowed from paging in operating systems, and brought that waste under 4%.

That post is from 2023 and models have changed since, so I wouldn't quote 1.7 GB as a current figure. Still, every request being served keeps its own cache in GPU memory while it runs, and that cache grows with the context. When the memory runs out, the server has to batch fewer requests or make some of them wait.

## Reusing the cache between requests

So far the cache only helps inside one answer, where each new token reuses what was computed for the tokens before it. Many applications send the same beginning of a prompt again and again across separate requests, like the same instructions, the same tool definitions or the same documents. If the server keeps the KV cache of that beginning after one request finishes, the next request that starts the same way can skip processing it again. This is usually called prompt caching.

What can be reused is a prefix, the text from the very start of the prompt up to some point. The keys and values of a token depend on the tokens before it, so they are only valid for that exact beginning. If the next request starts with exactly the same tokens, the saved work can be reused. If something changes near the start, everything after the change has to be processed again, even if the rest of the prompt is identical.

This matters a lot for agents. An agent loop sends the tool definitions, the system prompt and the growing history on every step, so most of each request repeats the previous one. A timestamp at the top of the system prompt, or a set of tools that changes depending on the task, is enough to break the prefix on every step, and the agent pays for the same beginning again and again. Nothing fails when this happens. The request still works, it just costs more and takes longer, so the only way to notice is to look at how many tokens were read from the cache.

## How some providers expose it

Providers expose this idea in their own way, and their docs are useful as concrete examples. On [Anthropic's API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), you mark where the reusable part of the prompt ends with a `cache_control` marker. The prefix is built in the order tools, then system, then messages, and a change at one level invalidates that level and everything after it. Changing a tool's name, description or parameters, for example, invalidates the whole cache. The default lifetime is 5 minutes, and each hit refreshes it at no extra cost. Writing to the 5-minute cache costs 1.25 times the base input price, and reading from it costs 0.1 times on most models.

Anthropic also documents a common mistake: a timestamp in a block before the user message, with the marker after it. The timestamp changes on every request, so nothing matches and every request pays for a new cache write without ever getting a read.

[Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) offers the same kind of feature, with implicit caching that tries to reuse prefixes on its own and explicit caching where you add cache checkpoints. Its docs give the same advice as Anthropic's: keep static content at the beginning and put what changes at the end. Bedrock also notes that a cache entry lives on the server that handled the request, so a later request only reads it if the same server handles it before it expires.

Anthropic has newer options for the agent case. On several current Claude models you can append a system message inside `messages` instead of editing the top-level `system` field, and on models that support mid-conversation tool changes a beta header lets you add a tool without touching the `tools` array, so the cached prefix stays the same.

## Where I land on it

I think the order of the prompt should be treated like part of the API contract of an agent. Tool definitions first, then the fixed instructions, then the reference material, and the user's latest message and anything that changes per request at the end. I'd also log the cache reads and cache writes for each step, because a cache miss doesn't fail loudly.

There are trade-offs. Caching a prefix that is never reused makes the request more expensive, because the cache write costs more than normal input. A short lifetime can also run out while a user reads the answer and thinks before replying, and a longer lifetime usually costs more to write. And for teams that run their own models, the provider features don't come into it. The KV cache is still memory they have to manage on their GPUs.

If you run agents in production, do you track cache reads for each step, or did you only find out about a miss when the bill came?
