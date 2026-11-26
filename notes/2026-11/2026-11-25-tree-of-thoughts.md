# Tree of Thoughts: let the model search, not just continue

**Paper:** Yao, Yu, Zhao, Shafran, Griffiths, Cao & Narasimhan, "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" ([arXiv:2305.10601](https://arxiv.org/abs/2305.10601), NeurIPS 2023) · code: [princeton-nlp/tree-of-thought-llm](https://github.com/princeton-nlp/tree-of-thought-llm)

## Idea
Chain-of-thought commits to one left-to-right reasoning path. ToT treats each intermediate step (a "thought") as a node in a tree: the LM proposes several candidate next thoughts, the same LM scores them, and a classic search algorithm (BFS or DFS) decides which branches to expand, prune, or backtrack from.

## Why it matters
It separates three things that CoT fuses together: generation, evaluation, and search control. Once they're separate, you can swap the search strategy or the evaluator without touching the prompt that produces thoughts. A lot of later agent planners follow this split.

## Concrete detail
On Game of 24 (100 hard games, indices 901–1000 from 4nums.com) with GPT-4, CoT solves 4.0%, CoT-SC with k=100 gets 9.0%, and ToT with BFS gets 45% at breadth b=1 and 74% at b=5. The evaluator is just a prompt that labels each partial state "sure/maybe/impossible" for reaching 24, sampled 3 times per thought. No learned value model is involved.

## What I'd try
The cost is many more LM calls per problem. I'd measure success vs. total tokens against plain best-of-N sampling on the same budget, and try replacing the LM self-evaluator with a cheap programmatic check where one exists (here, arithmetic bounds), to see how much of the gain comes from search vs. the evaluator.
