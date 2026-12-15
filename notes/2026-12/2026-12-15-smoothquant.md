# SmoothQuant: move the outliers into the weights

**Paper:** Xiao, Lin, Seznec, Wu, Demouth, Han, "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models" ([arXiv:2211.10438](https://arxiv.org/abs/2211.10438)), ICML 2023. Code: [mit-han-lab/smoothquant](https://github.com/mit-han-lab/smoothquant)

## Idea
Weight-only methods like GPTQ and AWQ leave activations in FP16. To get real INT8 matmuls you need W8A8, but LLM activations have a few channels with huge, systematic outliers, so per-tensor activation quantization destroys accuracy. Weights, on the other hand, are smooth and easy to quantize.

SmoothQuant rebalances the two offline: divide each input channel of X by a factor s_j and multiply the matching row of W by the same s_j. The product XW is unchanged, but the activation outliers shrink and the weights absorb some of the difficulty. The scaling can be folded into the previous LayerNorm/linear layer, so there is no runtime cost.

## Concrete detail
The factor is s_j = max(|X_j|)^α / max(|W_j|)^(1-α), with α the "migration strength", calibrated on a few samples. α = 0.5 works for OPT and BLOOM; for models with heavier outliers like GLM-130B they push it to about 0.75. The paper reports up to 1.56x speedup and 2x memory reduction with negligible accuracy loss.

## Why it matters
Compared with LLM.int8(), which keeps outlier columns in FP16 via a mixed-precision decomposition, SmoothQuant gets every matmul onto INT8 kernels, so it is a speedup and not just a memory saving.

## What I'd try
Sweep α (0.3 / 0.5 / 0.75 / 0.9) on a small Llama and plot perplexity, to see where the error flips from activation-dominated to weight-dominated.
