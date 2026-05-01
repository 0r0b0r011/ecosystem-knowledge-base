---
title: "Cursor: Continually Improving Our Agent Harness"
url: "https://cursor.com/continually-improving-agent-harness"
date: "2026-04"
type: source-analysis
---

# Cursor: Continually Improving Our Agent Harness

**Source:** https://cursor.com/continually-improving-agent-harness
**Date:** 2026-04

---

## Key Insights

1. Context window engineering is the primary lever — static context replaced by dynamic fetching
2. Keep Rate: fraction of agent-generated code that stays in codebase over time
3. Tool call errors classified: InvalidArguments, UnexpectedEnvironment, ProviderError, UserAborted, Timeout
4. Context rot: tool call errors degrade model decisions in a cascading failure
5. Harness is customized per model — OpenAI uses patches, Anthropic uses string replacement
6. Mid-chat model switching requires conversation summarization to mitigate cache penalties
7. Future is multi-agent: specialized agents for planning, editing, debugging

---

## Related Repos to Study

- obra/superpowers — skills framework aligns with Cursor's dynamic context approach
- browser-use/browser-use — tool integration patterns for harness engineering
- stanfordnlp/dspy — auto-optimizes prompts, similar to Cursor's harness iteration

---

*Part of the ecosystem knowledge base. Cross-reference with deployment scenarios for synthesis opportunities.*
