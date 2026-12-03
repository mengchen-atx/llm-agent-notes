# Generative Agents: memory streams, reflection, and retrieval scoring

**Paper:** Park, O'Brien, Cai, Morris, Liang & Bernstein, "Generative Agents: Interactive Simulacra of Human Behavior" (UIST '23, [arXiv:2304.03442](https://arxiv.org/abs/2304.03442))

## Idea
The paper puts 25 LLM-driven agents in a Sims-like sandbox town and gives each one an architecture with three parts: a **memory stream** that logs every observation in natural language, **reflection** that periodically turns raw memories into higher-level conclusions, and **planning** that turns those into a daily schedule the agent can revise when something happens.

## Why it matters
Most agent memory today is still "embed everything, retrieve top-k by similarity." This paper argues that similarity alone is not enough, and its retrieval function has become a common reference point for long-running agent memory design.

## Concrete detail
A memory's retrieval score is a weighted sum of three normalized parts:
- **Recency:** exponential decay over sandbox hours since the memory was last retrieved, with decay factor 0.995.
- **Importance:** an integer from 1 to 10 that the LLM assigns when the memory is created (the paper's examples: "cleaning up the room" gets 2, "asking your crush out on a date" gets 8).
- **Relevance:** embedding cosine similarity to the current query.

Reflection runs when the summed importance of recent events passes a threshold (150 in their implementation), which in practice happened about two or three times per simulated day.

## What I'd try
Swap pure cosine retrieval for this three-part score in a small coding-assistant memory, and see whether importance weighting helps the agent keep track of user preferences across sessions.
