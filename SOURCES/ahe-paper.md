---
title: "AHE: Agentic Harness Engineering (arXiv 2604.25850)"
url: "https://arxiv.org/abs/2604.25850"
date: "2026-04-28"
type: source-analysis
---

# AHE: Agentic Harness Engineering (arXiv 2604.25850)

**Source:** https://arxiv.org/abs/2604.25850
**Date:** 2026-04-28

---

## Key Insights

1. Evolves ALL 7 harness components: system prompt, tools, middleware, skills, sub-agents, memory, orchestration
2. Holds base model FROZEN — only adapts the harness
3. 69.7% → 77.0% pass@1 on Terminal-Bench 2 in 10 iterations (32 hours)
4. Beats human-designed Codex-CLI (71.9%), ACE (68.9%), TF-GRPO (72.3%)
5. Transfer: evolved workspace ships unchanged to 4 other model families with +5.1 to +10.1pp gain
6. Largest gain on weakest base model — harness engineering helps weaker models most
7. Every edit is a falsifiable contract verified against task outcomes

---

## Related Repos to Study

- NousResearch/hermes-agent-self-evolution — GEPA loop, same philosophy as AHE
- stanfordnlp/dspy — auto-optimizes prompts, AHE extends this to full harness
- NousResearch/hermes-agent — the harness itself, study its architecture

---

*Part of the ecosystem knowledge base. Cross-reference with deployment scenarios for synthesis opportunities.*
