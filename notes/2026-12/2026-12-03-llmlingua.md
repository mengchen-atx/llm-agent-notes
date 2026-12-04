# LLMLingua: dropping the tokens a small model already expects

**Paper:** Jiang, Wu, Lin, Yang & Qiu, "LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models" ([arXiv:2310.05736](https://arxiv.org/abs/2310.05736)), code at [microsoft/LLMLingua](https://github.com/microsoft/LLMLingua)

## Idea
Chain-of-thought demos, retrieved documents and long chat histories make prompts huge. LLMLingua compresses the prompt before it ever reaches the big model. A small LM scores each token's perplexity; tokens with low perplexity carry little information for an LM, so they can be removed with little effect on what the large model understands.

## Why it matters
It works with black-box APIs: no gradients or weights of the target LLM are needed, only a cheap local scorer. On GSM8K, BBH, ShareGPT and arXiv summaries the paper reports up to 20x compression with little performance loss, which translates directly into lower cost and latency.

## Concrete detail
Compression is coarse-to-fine. A budget controller gives different ratios to the instruction, the demonstrations and the question, and first drops whole demonstrations. Then a token-level iterative pass compresses segment by segment, conditioning on what was already kept, which fixes Selective-Context's problem of ignoring dependencies between removed pieces. To make the small model's perplexity resemble the target model's, they instruction-tune it on Alpaca (Alpaca-7B or GPT2-Alpaca is the scorer). The ablation without iterative compression drops GSM8K EM from 79.08 to 72.93 at 5x.

## What I'd try
Compress the retrieved context in a small RAG pipeline at 2x, 5x and 10x and check where answer accuracy breaks, especially for numbers and names, which look "surprising" but may still get cut.
