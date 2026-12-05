# Prompt tuning: a few learned vectors in front of a frozen model

**Paper:** Lester, Al-Rfou & Constant, "The Power of Scale for Parameter-Efficient Prompt Tuning" ([arXiv:2104.08691](https://arxiv.org/abs/2104.08691))

## Idea
Instead of writing a text prompt, learn one. A short sequence of "soft prompt" embeddings is prepended to the input and trained with backprop, while every weight of the model (T5 in the paper) stays frozen. The authors frame it as a simplification of prefix tuning: the learned vectors only live at the input layer, not in every layer.

## Why it matters
The headline result is about scale. On small T5 models prompt tuning trails full fine-tuning by a lot, but as the model passes a few billion parameters the gap closes and it matches model tuning. That makes "one frozen model, many tiny task prompts" a realistic way to serve lots of tasks, including mixed-task batches.

## Concrete detail
The storage numbers are striking: a tuned copy of T5-XXL is 11B parameters, while a 5-token prompt is 20,480 parameters per task, over five orders of magnitude smaller. The ablations also show that most of the tricks stop mattering at XXL size: going to 20+ tokens helps smaller models a lot, and initializing from sampled vocabulary or class-label embeddings beats random init, but XXL does fine even with a single-token prompt.

## What I'd try
Compare PEFT's `PromptTuningConfig` against LoRA on the same mid-size model and task, to see how far below the "scale closes the gap" threshold a 1–3B model still sits.
