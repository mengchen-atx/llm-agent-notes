# Plan-and-Solve prompting

**Paper:** Wang et al., "Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models", ACL 2023 ([arXiv:2305.04091](https://arxiv.org/abs/2305.04091)). Code: [AGI-Edgerunners/Plan-and-Solve-Prompting](https://github.com/AGI-Edgerunners/Plan-and-Solve-Prompting)

## Idea
Zero-shot CoT ("Let's think step by step") still fails in predictable ways. Looking at GSM8K problems GPT-3 got wrong, the authors sort the errors into calculation errors (7%), missing-step errors (12%) and semantic misunderstanding (27%). Plan-and-Solve targets the first two by changing only the trigger sentence.

## Concrete detail
PS replaces the trigger with: "Let's first understand the problem and devise a plan to solve the problem. Then, let's carry out the plan and solve the problem step by step." PS+ adds instructions to "extract relevant variables and their corresponding numerals" and "calculate intermediate results", aimed at arithmetic slips. Across ten datasets with GPT-3, it beats Zero-shot-CoT on all of them and is comparable to 8-shot CoT on math.

## Why it matters
It's a cheap, demonstration-free baseline, and it is the prompt-level version of the plan-then-execute pattern I noted for ReWOO and LLMCompiler.

## What I'd try
Run PS+ against plain zero-shot CoT on a small open model and tag failures with the same three categories, to see whether the planning sentence still reduces missing steps when the model is much weaker than GPT-3.
