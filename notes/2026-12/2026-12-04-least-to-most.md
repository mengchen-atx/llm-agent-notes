# Least-to-most prompting

**Paper:** Zhou et al., "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" ([arXiv:2205.10625](https://arxiv.org/abs/2205.10625))

## Idea
Chain-of-thought struggles when the test problem is harder than the examples in the prompt. Least-to-most splits the work into two prompted stages: first ask the model to break the problem into simpler subproblems, then solve them in order, feeding each answer into the next subproblem's prompt.

## Why it matters
It targets easy-to-hard generalization directly, which is the same thing agent planners need: decompose, then execute step by step with earlier results in context.

## Concrete detail
On the SCAN compositional-generalization benchmark, code-davinci-002 with least-to-most reaches at least 99% accuracy on every split, including the length split, using only 14 exemplars. Chain-of-thought gets 16% in the same setting, and specialized neural-symbolic models in the literature train on the full 15,000+ example training set.

## What I'd try
Use the explicit decomposition stage as a planner step in a small ReAct-style agent and check whether the subproblem list is a better place to catch errors than the final answer.
