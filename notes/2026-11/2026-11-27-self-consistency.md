# Self-Consistency: sample many reasoning paths, then vote

**Paper:** Wang, Wei, Schuurmans, Le, Chi, Narang, Chowdhery & Zhou, "Self-Consistency Improves Chain of Thought Reasoning in Language Models" ([arXiv:2203.11171](https://arxiv.org/abs/2203.11171))

## Idea
Chain-of-thought prompting usually decodes one greedy reasoning path. Self-consistency swaps that for: sample many chains of thought (temperature, top-k, or nucleus sampling), parse the final answer out of each, and return the answer that appears most often. The reasoning paths are "marginalized out"; only the answers are counted.

## Why it matters
It needs no training, no verifier, and no extra model. The intuition is that hard problems can be solved in several different ways that still converge on the same correct answer, while wrong paths tend to scatter across different wrong answers. It has since become a default baseline for anything that spends more inference compute on reasoning.

## Concrete detail
Table 1 compares aggregation rules on PaLM-540B. On GSM8K, greedy CoT gets 56.5; a plain majority vote over 40 samples gets 74.4, and weighting each vote by its length-normalized probability gets 74.1, basically the same. Averaging normalized probabilities instead of summing them drops to 22.1. So the simple vote is all you need, and the model's own sequence probabilities add little.

## What I'd try
Use the agreement rate itself as a confidence signal: if 40 samples split evenly, route the question to a tool call or retrieval step instead of answering. That turns a pure accuracy trick into a cheap "when to ask for help" rule for agents.
