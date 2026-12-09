# LLMCompiler: running tool calls in parallel instead of one at a time

**Paper:** Kim et al., "An LLM Compiler for Parallel Function Calling" ([arXiv:2312.04511](https://arxiv.org/abs/2312.04511)). Code: [SqueezeAILab/LLMCompiler](https://github.com/SqueezeAILab/LLMCompiler)

## Idea
Yesterday's ReWOO note was about planning every tool call before seeing results. LLMCompiler takes the same plan-first idea and borrows from classical compilers: if the plan is a dependency graph, independent calls don't need to wait for each other. It has three parts:

- **Function Calling Planner** turns the query into a DAG of tasks with their dependencies.
- **Task Fetching Unit** dispatches every task whose inputs are ready, and fills in placeholders like `$1` with the real output of task 1 once it finishes.
- **Executor** runs the dispatched calls in parallel.

## Concrete detail
Unlike ReWOO, it isn't locked into a single plan. The Executor can feed results back to the Planner for dynamic replanning, which they test on Game of 24 and report about a 2x speedup over Tree-of-Thoughts.

## Why it matters
Compared with ReAct, the paper reports 1.80x / 3.74x speedup and 3.37x / 6.73x cost reduction on HotpotQA and Movie Recommendation. On their new ParallelQA benchmark with messier dependency patterns, it gets up to 2.27x speedup and about 9% higher accuracy. Part of the accuracy gain with LLaMA-2 comes from avoiding ReAct's repeated function calls, which showed up in roughly 20% of examples.

## What I'd try
Most modern APIs already support parallel tool calls in one turn. I'd want to measure how much of the speedup survives against that baseline, and whether the explicit DAG still helps when step 3 depends on both step 1 and step 2.
