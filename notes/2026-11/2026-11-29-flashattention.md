# FlashAttention: exact attention, just fewer trips to HBM

**Paper:** Dao, Fu, Ermon, Rudra & Ré, "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" ([arXiv:2205.14135](https://arxiv.org/abs/2205.14135), code: [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention))

## Idea
Most "efficient attention" work cuts FLOPs by approximating the attention matrix, and often doesn't get faster in wall-clock time. FlashAttention keeps attention exact and attacks memory traffic instead. Standard attention writes the full N×N score matrix to GPU HBM, reads it back for the softmax, writes it again, and reads it for the multiply with V. FlashAttention tiles Q, K and V into blocks that fit in on-chip SRAM and does the whole thing in one fused kernel, so the N×N matrix never lands in HBM.

## Why it matters
The paper reports a 15% end-to-end speedup on BERT-large (seq 512) over the MLPerf 1.1 record, 3× on GPT-2 at 1K tokens, and 2.4× on Long Range Arena. Because memory becomes linear in sequence length, longer context gets cheap enough to train: it was the first Transformer to beat chance on Path-X (16K, 61.4%) and Path-256 (64K, 63.1%).

## Concrete detail
The trick that makes tiling possible is an online softmax: each block keeps a running row max and a running sum of exponentials, and rescales its partial output when a new block changes the max. In the backward pass it doesn't store the attention matrix at all; it keeps only the softmax statistics and recomputes the blocks from Q and K. More FLOPs, but still faster, because HBM reads were the real bottleneck.

## What I'd try
Profile the same small model with eager attention vs a fused kernel (`attn_implementation` in Transformers or PyTorch's SDPA) at 1K, 4K and 8K tokens, and log peak memory, not just step time.
