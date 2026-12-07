# Prompt caching with Claude

Source: https://claude.com/resources/articles/prompt-caching  
Author: Anthropic  
Date: August 2024 launch; update note of 17 December 2024 (general availability on the Anthropic API)  
Verified: HTTP 200, full text read on 7 December 2026. Not cited in the drafts (2024 prices and models); kept as background.

## Key points

- Launch announcement of prompt caching: developers cache frequently used context between API calls. Claimed reductions of up to 90% in cost and up to 85% in latency for long prompts (2024 models).
- Use cases listed: conversational agents, coding assistants, large document processing, detailed instruction sets, agentic search and tool use, talking to books and papers.
- Latency table (time to first token): chat with a book (100,000-token cached prompt) 11.5s to 2.4s (-79%), cost -90%. Many-shot prompting (10,000 tokens) 1.6s to 1.1s (-31%), cost -86%. Multi-turn conversation (10 turns, long system prompt) about 10s to about 2.5s (-75%), cost -53%.
- 2024 pricing: cache write 25% more than base input, cache read 10% of base input.

## Takeaway

Anthropic's own launch numbers show the latency gain as a shorter time to first token, which fits the prefill explanation. Figures are from 2024, so the drafts use the current docs instead.
