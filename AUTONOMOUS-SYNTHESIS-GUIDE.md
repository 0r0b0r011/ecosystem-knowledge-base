---
title: "Autonomous Synthesis Guide"
type: guide
purpose: "Enable another AI agent to autonomously compose solutions from this knowledge base"
---

# 🤖 Autonomous Synthesis Guide

> **Purpose:** Give this file (plus the knowledge base) to any AI agent, and it should be able to autonomously synthesize solutions for any of the 9 deployment scenarios.

---

## How to Use This Knowledge Base

### Step 1: Understand the Problem
When given a problem statement, decompose it into:
- **Target audience**: Who will use this? (farmers, students, community, government)
- **Constraints**: Budget, connectivity, devices, language, literacy level
- **Must-haves**: Non-negotiable capabilities
- **Nice-to-haves**: Features that increase impact but aren't critical

### Step 2: Match Deployment Scenarios
Read the `DEPLOYMENT-SCENARIOS/` directory. A problem may map to **multiple scenarios**:
- "Voice assistant for farmers" → 01-voice-assistants + 03-offline-first + 08-data-light-apps
- "WhatsApp health chatbot" → 02-whatsapp-chatbots + 06-personalized-tutors
- "Community learning center" → 09-digital-hubs + 05-video-audio-lessons + 07-gamified-literacy

### Step 3: Select Stack Layers
For each matched scenario, you need repos from these layers (in order of priority):

1. **MODEL** — What AI model handles the core task? (TTS, LLM, vision, etc.)
2. **AGENT_HARNESS** — How does the agent orchestrate its work?
3. **MEMORY** — How does it remember context across sessions?
4. **DATA_PIPELINE** — How does it ingest/process knowledge?
5. **TOOL_INTEGRATION** — What external tools does it connect to?
6. **INFRASTRUCTURE** — Where does it run? (local, cloud, edge, device)
7. **UI_INTERFACE** — How do users interact with it?
8. **SKILL_SYSTEM** — What domain skills does the agent need?

### Step 4: Check Cross-Pollination
Read `CROSS-POLLINATION/multi-scenario-repos.md`. Prioritize repos that serve 3+ scenarios — they give you the most reuse per dollar spent.

### Step 5: Apply Source Themes
Read `SOURCES/` for optimization strategies:
- **Harness Engineering**: Don't just use the model — engineer the harness around it (tools, prompts, middleware)
- **Context Management**: Load skills progressively, not all at once. Use programmatic tool calling.
- **Efficient Inference**: Use speculative decoding, KV cache optimization, quantization for cost reduction
- **Cost Optimization**: Track token usage, route simple tasks to cheap models, use local inference when possible

### Step 6: Compose the Solution
Use the **Synthesis Recipe** format from `CROSS-POLLINATION/synthesis-recipes.md`:

```
PRODUCT: [name]
SCENARIO(S): [matched scenarios]
CONSTRAINTS: [budget, connectivity, devices]

STACK:
  MODEL: [repo] — [why]
  AGENT_HARNESS: [repo] — [why]
  MEMORY: [repo] — [why]
  DATA_PIPELINE: [repo] — [why]
  TOOL_INTEGRATION: [repo] — [why]
  INFRASTRUCTURE: [repo] — [why]
  UI_INTERFACE: [repo] — [why]
  SKILL_SYSTEM: [repo] — [why]

COST_BREAKDOWN: [software + development + operations]
ROI_TIMELINE: [when does it pay off]
RISKS: [what could go wrong]
```

---

## Decision Framework

### Budget → Stack Complexity Mapping
| Budget | Max Repos | Strategy |
|--------|-----------|----------|
| < ₹5L | 3-5 | Minimal: 1 model + 1 harness + 1 UI |
| ₹5-15L | 5-8 | Standard: Full stack, local-first |
| ₹15-30L | 8-12 | Full: All layers, custom skills, evaluation |
| > ₹30L | 12+ | Enterprise: Multi-agent, custom models, self-evolution |

### Connectivity → Architecture Mapping
| Connectivity | Architecture | Key Constraint |
|-------------|-------------|----------------|
| No internet | Fully local (Ollama + SQLite + PWA) | Model size must fit device |
| Intermittent | Offline-first with sync | Queue operations, batch sync |
| Low bandwidth | Compressed, text-first | No images/video unless cached |
| Good | Cloud API + local fallback | Cost tracking critical |
| Always-on | Full cloud | Focus on latency and cost |

### Literacy Level → Interface Mapping
| Literacy | Interface | Key Constraint |
|----------|-----------|----------------|
| Illiterate | Voice-only (STT/TTS) | Multilingual models critical |
| Semi-literate | Voice + simple icons | Minimal text, visual cues |
| Literate | Text + voice hybrid | Standard chat interface |
| Digital native | Full UI | PWA, mobile-first |

---

## Quality Checklist

Before deploying any synthesized solution, verify:

- [ ] **Offline fallback**: Does it work without internet? (even if degraded)
- [ ] **Language support**: Does it support the target language(s)?
- [ ] **Cost tracking**: Is token/API usage monitored?
- [ ] **Error handling**: What happens when the model fails?
- [ ] **Data privacy**: Where is user data stored? Who has access?
- [ ] **Maintenance**: Who updates the models/skills? How often?
- [ ] **Scalability**: Can it grow from 10 to 10,000 users?
- [ ] **Evaluation**: How do you measure if it's working?

---

## Example Synthesis

**Problem:** "Build an AI assistant for Telugu-speaking farmers that works on basic Android phones with intermittent 4G"

**Analysis:**
- Audience: Farmers (semi-literate, Telugu)
- Connectivity: Intermittent 4G → offline-first architecture
- Devices: Basic Android → small models, low memory
- Language: Telugu → multilingual STT/TTS required

**Matched Scenarios:** 01-voice-assistants, 03-offline-first, 04-low-cost-devices, 08-data-light-apps

**Synthesized Stack:**
- MODEL: [openai/whisper](https://github.com/openai/whisper) (STT, Telugu support) + [KittenML/KittenTTS](https://github.com/KittenML/KittenTTS) (TTS, <25MB)
- AGENT_HARNESS: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) (orchestration)
- MEMORY: [mem0ai/mem0](https://github.com/mem0ai/mem0) (farmer context persistence)
- DATA_PIPELINE: [microsoft/markitdown](https://github.com/microsoft/markitdown) (agri-doc parsing)
- INFRASTRUCTURE: [ollama/ollama](https://github.com/ollama/ollama) (local inference, no API costs)
- UI_INTERFACE: Custom Android PWA (voice-first, minimal text)

**Cost:** ₹8-12L development, ₹0 API costs (all local)
**ROI:** 12-18 months (high impact on crop yield, market access)
**Risks:** Model quality for Telugu, device memory constraints, farmer adoption

---

## Knowledge Base Maintenance

This knowledge base should be updated:
- **Monthly**: Check for new repos, update star counts, add new deployment scenarios
- **Quarterly**: Re-evaluate synthesis recipes, update cost estimates
- **When new signals emerge**: Add new source themes (e.g., new harness engineering papers)

---

*Generated: 2026-05-01 | Source: 414 repos from ecosystem stack inventory*
