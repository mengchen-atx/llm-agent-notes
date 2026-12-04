# Self-Refine: one model as writer, critic and editor

**Paper:** Madaan et al., "Self-Refine: Iterative Refinement with Self-Feedback" ([arXiv:2303.17651](https://arxiv.org/abs/2303.17651))

## Idea
Generate a draft, ask the same LLM for feedback on it, then ask it to rewrite the draft using that feedback. Repeat. No extra training, no reward model, no RL — just three few-shot prompts (generate, feedback, refine) around one model.

## Why it matters
It's the simplest version of the "critique then fix" loop that later agent work builds on, and it gives a baseline for whether self-feedback helps at all. Across 7 tasks (from dialogue responses to math reasoning and code optimization) with GPT-3.5 and GPT-4, outputs were preferred by humans and automatic metrics, about 20% absolute better on average than one-shot generation.

## Concrete detail
The refine prompt keeps the whole history: input, every previous draft and every previous feedback are appended, so the model can avoid repeating its own mistakes. The loop stops when the model emits a stop signal in its feedback or after at most 4 iterations. Feedback is meant to be actionable and specific rather than a generic score. Compared with Reflexion, which stores reflections across separate episodes with an external task signal, Self-Refine stays inside one generation and relies only on the model's own judgment.

## What I'd try
Run it on small open models (7B-ish) for code tasks and log per-iteration quality; my guess is the critique step is the bottleneck, so I'd test swapping in a stronger model only for feedback.
