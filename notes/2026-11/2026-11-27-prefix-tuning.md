# Prefix-Tuning: trainable activations at every layer, not just the input

**Paper:** Li & Liang, "Prefix-Tuning: Optimizing Continuous Prompts for Generation" ([arXiv:2101.00190](https://arxiv.org/abs/2101.00190))

## Idea
Freeze the language model and prepend a short sequence of "virtual tokens" whose activations are free parameters. Unlike a text prompt, the prefix isn't limited to real word embeddings, and unlike embedding-only soft prompts, it supplies a trained vector at every Transformer layer. Everything after the prefix attends to it as if it were real context. Each task then only needs its own small prefix, while the base model is shared.

## Why it matters
It was one of the early generation-focused PEFT methods. The paper applies it to GPT-2 for table-to-text and BART for summarization: with about 0.1% of the parameters trained, it is comparable to full fine-tuning on the full datasets, does better in low-data settings, and extrapolates better to topics not seen during training.

## Concrete detail
Optimizing the prefix matrix directly was unstable and sensitive to learning rate and initialization. So during training the authors produce it from a smaller matrix passed through an MLP (inner width 512 for table-to-text, 800 for summarization), then drop the MLP and keep only the prefix. The ablations line up neatly too: embedding-only tuning drops performance a lot, putting the trainable tokens between input and output ("infix") is slightly worse than a prefix, and initializing from real-word activations beats random initialization in low-data runs.

## What I'd try
Turn the reparameterization on and off (`prefix_projection` in PEFT's `PrefixTuningConfig`) on a small summarization set and compare how much the results vary across seeds, not just the mean score.
