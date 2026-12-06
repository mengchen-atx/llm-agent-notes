# Step-Back Prompting: ask the more general question first

**Paper:** Zheng, Mishra, et al. (Google DeepMind), "Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models" ([arXiv:2310.06117](https://arxiv.org/abs/2310.06117))

## Idea
Before answering a detail-heavy question, have the model step back and ask a higher-level question about the concept or principle behind it, answer that, and only then reason about the original question. For a physics problem the step-back question might be "which physical law applies here?"; for a question about where someone worked in a given year, it might be "what is this person's education and career history?". The two stages, abstraction then reasoning, are taught with a few in-context examples.

## Why it matters
Chain-of-thought helps by breaking a problem into steps, but the steps can still go wrong when they are buried in specifics. Grounding the reasoning in a principle first gives the model a cleaner starting point. The paper reports gains for PaLM-2L of 7% and 11% on MMLU Physics and Chemistry, 27% on TimeQA, and 7% on MuSiQue.

## Concrete detail
The step-back question also makes a better retrieval query. On knowledge QA, the authors combine it with retrieval: the broader question pulls in documents about the general topic, which the original narrow question tends to miss.

## What I'd try
Use the step-back question as a second query next to the original one in a RAG pipeline and measure recall on multi-hop questions, compared with HyDE-style query rewriting.
