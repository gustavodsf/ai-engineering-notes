# KV Cache from scratch in nanoVLM

Source: https://huggingface.co/blog/kv-cache  
Author: Aritra Roy Gosthipaty, Kashif Rasul, Luis, Andres Marafioti and Pedro Cuenca (Hugging Face)  
Date: 4 June 2025  
Verified: HTTP 200, full text read on 7 December 2026

## Key points

- Autoregressive models generate one token at a time; to generate the next token the model must consider the entire sequence so far.
- Redundancy: at each step Q, K and V are recomputed for the whole sequence even though earlier tokens have not changed. The authors check with `torch.testing.assert_close` that, after adding one token to a 5-token sequence, the K and V of the first 5 tokens are identical to before.
- KV caching: after processing the prompt, cache K and V for each layer; during generation compute K and V only for the new token and append them; compute Q for the current token and use it with the cached K and V.
- The cache is a per-layer dictionary with "key" and "value" tensors of shape (batch_size, num_heads, seq_len_cached, head_dim).
- Generation is split into a prefill phase (encode the full prompt and build the initial cache) and a decode phase (generate tokens one at a time using cached keys/values).
- Result in nanoVLM: a 38% speedup in generation.
- Summary: per-token inference goes from quadratic to O(seq len); the cache grows by one row per new token. It is "a trade-off between speed and memory", with drawbacks of more complex code and restricting schemes like beam search.

## Takeaway

Prefill reads the whole prompt and builds the cache; decode adds one token at a time. The cache trades memory for not repeating work.
