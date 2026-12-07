# vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention

Source: https://vllm.ai/blog/2023-06-20-vllm  
Author: Woosuk Kwon and Zhuohan Li (UC Berkeley)  
Date: 20 June 2023  
Verified: HTTP 200, full text read on 7 December 2026

## Key points

- In autoregressive decoding, all input tokens produce attention key and value tensors that are kept in GPU memory to generate the next tokens. These are the KV cache.
- The KV cache is large (up to 1.7 GB for a single sequence in LLaMA-13B) and dynamic (its size depends on the sequence length, which is variable and unpredictable).
- Existing systems wasted 60% to 80% of memory due to fragmentation and over-reservation.
- PagedAttention is inspired by virtual memory and paging in operating systems. It splits each sequence's KV cache into blocks holding the keys and values for a fixed number of tokens; blocks do not need to be contiguous in memory. Logical blocks map to physical blocks through a block table, and physical blocks are allocated on demand.
- With PagedAttention, waste only happens in the last block of a sequence: under 4% in practice. This lets the system batch more sequences and raise GPU utilization.
- Memory sharing: sequences generated from the same prompt (parallel sampling) can share physical blocks, with reference counts and copy-on-write. Cuts memory usage of parallel sampling and beam search by up to 55%, up to 2.2x throughput.
- Throughput: up to 24x higher than HuggingFace Transformers and up to 3.5x higher than TGI (LLaMA-7B on A10G, LLaMA-13B on A100 40GB, ShareGPT lengths).
- LMSYS served Vicuna in Chatbot Arena with vLLM and cut the number of GPUs used for that traffic by 50%.

## Takeaway

The KV cache is the memory bottleneck of serving: it grows with context and with the number of concurrent requests, and how it is managed decides how many requests fit on a GPU. The numbers are from 2023.
