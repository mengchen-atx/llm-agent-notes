# Chain-of-Verification: check the draft without looking at it

**Paper:** Dhuliawala, Komeili, Xu, Raileanu, Li, Celikyilmaz & Weston, "Chain-of-Verification Reduces Hallucination in Large Language Models" ([arXiv:2309.11495](https://arxiv.org/abs/2309.11495))

## Idea
CoVe is a prompting recipe in four steps, all done by the same model:

1. Draft a baseline answer.
2. Plan verification questions that fact-check the draft ("Where was X born?").
3. Answer those questions.
4. Write a final answer that keeps only what survived verification.

No retrieval, no tools, no fine-tuning. The model checks its own work.

## Why it matters
The interesting part is step 3. If the verification answers are generated with the draft still in context, the model tends to just repeat its own hallucinations. The paper's "factored" variant answers each verification question in a separate prompt that never sees the draft, so a wrong fact can't anchor the check. That's a small change in prompt plumbing with a real effect.

## Concrete detail
Base model is Llama 65B with few-shot prompts. On the Wikidata list questions, precision goes from 0.17 (few-shot) to 0.36 with the two-step variant, and the average number of hallucinated entities per answer drops from 2.95 to 0.68. On biography generation, FactScore goes 55.9 → 63.7 (factored) → 71.4 (factor+revise, which adds an explicit step that cross-checks each fact for consistency). The cost: answers get shorter (16.6 → 12.3 facts on average), so some correct content is dropped too.

## What I'd try
Run the factored verification questions in parallel as a cheap post-hoc filter on an agent's final answer, and compare against just letting the agent call a search tool. CoVe deliberately skips tools, so the natural question is how much of the gain remains once retrieval is in the loop.
