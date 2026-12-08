# How caching works

Source: https://huggingface.co/docs/transformers/cache_explanation  
Author: Hugging Face (Transformers documentation)  
Date: undated docs page (Transformers v5.x docs at the time of reading)  
Verified: HTTP 200, full text read on 7 December 2026

## Key points

- Autoregressive generation predicts one token at a time, and each prediction depends on all previous context. Predicting token 1001 needs the same information from the previous 999 tokens as predicting token 1000 did, so without caching the model repeats a lot of matrix multiplications.
- A key-value (KV) cache stores the key/value pairs from the attention layers of previously processed tokens, and later tokens retrieve and reuse them instead of recomputing.
- Why it is valid: in causal attention a token cannot attend to future tokens, so once a token is processed its key and value never change with respect to future tokens. At inference only the last token's query is needed to predict the next token.
- Each step appends the new key and value vectors to the cached ones.
- Attention is computed independently in each layer, and caching is done per layer.
- Comparison table: without caching, each step recomputes all previous K and V and the attention cost per step is quadratic with sequence length; with caching, each step only computes the current K and V and the attention cost per step is linear (memory grows linearly, compute per token stays low).
- Storage: a list of layers, each with key and value tensors of shape [batch_size, num_heads, seq_len, head_dim]. `DynamicLayer` grows with each token; `StaticLayer` has a fixed length and works with torch.compile; sliding-window layers shift old tokens out.
- Caching should only be used for inference; it may cause errors during training.

## Takeaway

The KV cache exists because earlier tokens' keys and values never change, so storing them turns repeated work into a lookup, at the price of memory that grows with the sequence.
