# Chain-of-Thought prompting

**Paper:** Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" ([arXiv:2201.11903](https://arxiv.org/abs/2201.11903))

## Idea
Instead of few-shot exemplars that map a question straight to an answer, write exemplars that include the intermediate reasoning steps, then the answer. The model copies the format and produces its own chain of steps before answering. No fine-tuning, no new parameters, just eight or so hand-written exemplars.

## Concrete detail
On GSM8K, PaLM 540B goes from 17.9% with standard prompting to 56.9% with chain-of-thought (58.6% when an external calculator fixes arithmetic slips). The catch is scale: the paper calls CoT an emergent ability that only helps around ~100B parameters. Smaller models wrote fluent but illogical chains and sometimes did worse than standard prompting (PaLM 8B: 4.9% standard vs 4.1% CoT on GSM8K).

## Why it matters
A lot of earlier notes here (self-consistency, least-to-most, plan-and-solve, step-back, tree-of-thoughts) are built directly on top of this. Self-consistency samples several chains and votes; least-to-most changes how the problem is decomposed; ToT turns the chain into a search. It's the baseline they all compare against.

## What I'd try
The scale threshold was measured on 2022 models. I'd rerun the GSM8K comparison on a few current small open models (1B to 8B) to see whether instruction tuning has moved the point where CoT stops hurting.
