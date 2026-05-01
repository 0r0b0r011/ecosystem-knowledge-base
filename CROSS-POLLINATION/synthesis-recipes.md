---
title: "Synthesis Recipes"
type: cross-pollination
---

# Synthesis Recipes
> Pre-composed solutions for each deployment scenario using repos from the knowledge base.
> Each recipe picks the minimum viable stack from each required layer.

---

## Recipe 1: Voice-Based AI Assistants (₹5-30L)

**Stack:**
- MODEL: [openai/whisper](https://github.com/openai/whisper) (STT, 99 languages) + [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) (TTS)
- MEMORY: [mem0ai/mem0](https://github.com/mem0ai/mem0) (conversation persistence)
- AGENT_HARNESS: [TEN-framework/ten-framework](https://github.com/TEN-framework/ten-framework) (voice agent framework)
- DATA_PIPELINE: [langchain-ai/langchain](https://github.com/langchain-ai/langchain) (RAG for knowledge)
- INFRASTRUCTURE: [ollama/ollama](https://github.com/ollama/ollama) (local inference, no API costs)

**Cost Breakdown:** Whisper (free, local) + Fish Speech (free, local) + mem0 (free) + TEN (free) = **₹0 for software**, ₹5-10L for development/integration

---

## Recipe 2: WhatsApp/Phone Chatbots (₹2-5L)

**Stack:**
- MODEL: [QwenLM/Qwen3](https://github.com/QwenLM/Qwen3) (multilingual, efficient)
- AGENT_HARNESS: [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) (multi-platform assistant)
- TOOL_INTEGRATION: [n8n-io/n8n](https://github.com/n8n-io/n8n) (workflow automation, 400+ integrations)
- MEMORY: [mem0ai/mem0](https://github.com/mem0ai/mem0)

**Cost Breakdown:** All open source = **₹0 for software**, ₹2-3L for WhatsApp Business API setup + development

---

## Recipe 3: Offline-First Apps (₹10-15L)

**Stack:**
- MODEL: [ollama/ollama](https://github.com/ollama/ollama) (local inference) + [vikhyat/moondream](https://github.com/vikhyat/moondream) (tiny 1.6B vision model, runs on RPi)
- INFRASTRUCTURE: [supabase/supabase](https://github.com/supabase/supabase) (local Postgres + vector search)
- MEMORY: [MemPalace/mempalace](https://github.com/MemPalace/mempalace) (local-first memory)
- DATA_PIPELINE: [microsoft/markitdown](https://github.com/microsoft/markitdown) (document parsing)

**Cost Breakdown:** All local = **₹0 API costs**, ₹10-15L for PWA development + model optimization

---

## Recipe 4: Low-Cost Devices (₹1-20L)

**Stack:**
- MODEL: [microsoft/BitNet](https://github.com/microsoft/BitNet) (1-bit LLM, runs on anything) + [vikhyat/moondream](https://github.com/vikhyat/moondream) (1.6B vision)
- INFRASTRUCTURE: Local SQLite + file-based sync
- TOOL_INTEGRATION: [google-ai-edge/gallery](https://github.com/google-ai-edge/gallery) (on-device ML showcase)

**Cost Breakdown:** Models are free, **₹1-2K/device** for pre-loaded apps, ₹10-20L for 1,000 devices

---

## Recipe 5: Video/Audio Lessons (₹5-10L)

**Stack:**
- MODEL: [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) (TTS) + [openai/whisper](https://github.com/openai/whisper) (STT)
- DOMAIN_MEDIA: [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) (video generation)
- DATA_PIPELINE: [microsoft/markitdown](https://github.com/microsoft/markitdown) (content processing)
- UI_INTERFACE: [outsourc-e/hermes-workspace](https://github.com/outsourc-e/hermes-workspace) (content management)

**Cost Breakdown:** Software free, **₹1-2K per lesson** for content creation, ₹5-10L for 100+ lessons

---

## Recipe 6: Personalized Tutors (₹20-30L)

**Stack:**
- MODEL: [QwenLM/Qwen3](https://github.com/QwenLM/Qwen3) (multilingual, efficient)
- MEMORY: [mem0ai/mem0](https://github.com/mem0ai/mem0) + [topoteretes/cognee](https://github.com/topoteretes/cognee) (knowledge engine)
- DATA_PIPELINE: [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) (agent-native learning assistant) + [run-llama/llama_index](https://github.com/run-llama/llama_index) (RAG)
- AGENT_HARNESS: [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) (adaptive learning flows)
- EVALUATION: [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) (auto-optimization)

**Cost Breakdown:** Software free, ₹20-30L for platform development + content curation

---

## Recipe 7: Gamified Literacy (₹3-6L)

**Stack:**
- MODEL: [QwenLM/Qwen3](https://github.com/QwenLM/Qwen3) (multilingual)
- UI_INTERFACE: [pablodelucca/pixel-agents](https://github.com/pablodelucca/pixel-agents) (gamified UI)
- SKILL_SYSTEM: [obra/superpowers](https://github.com/obra/superpowers) (skill framework for interactive content)
- DOMAIN_MEDIA: [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) (voice prompts)

**Cost Breakdown:** Software free, ₹3-6L for game/app development

---

## Recipe 8: Data-Light Apps (₹7-12L)

**Stack:**
- MODEL: [microsoft/BitNet](https://github.com/microsoft/BitNet) (1-bit) + [LMCache/LMCache](https://github.com/LMCache/LMCache) (KV cache optimization)
- INFRASTRUCTURE: [TencentCloud/CubeSandbox](https://github.com/TencentCloud/CubeSandbox) (lightweight sandbox)
- DATA_PIPELINE: [yichuan-w/LEANN](https://github.com/yichuan-w/LEANN) (97% storage savings for RAG)
- MEMORY: [MemPalace/mempalace](https://github.com/MemPalace/mempalace) (efficient local memory)

**Cost Breakdown:** Software free, ₹7-12L for app development + optimization

---

## Recipe 9: Digital Hubs (₹5-8L)

**Stack:**
- UI_INTERFACE: [outsourc-e/hermes-workspace](https://github.com/outsourc-e/hermes-workspace) (multi-user web workspace)
- INFRASTRUCTURE: [supabase/supabase](https://github.com/supabase/supabase) (shared backend)
- AGENT_HARNESS: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) (agent orchestration)
- SKILL_SYSTEM: [obra/superpowers](https://github.com/obra/superpowers) (skill catalog)
- TOOL_INTEGRATION: [n8n-io/n8n](https://github.com/n8n-io/n8n) (workflow automation)

**Cost Breakdown:** Software free, ₹5-8L per hub for hardware + setup + training

---

## Cross-Recipe Common Components

These repos appear in 4+ recipes — prioritize them:

| Repo | Appears In | Why It's Universal |
|------|-----------|-------------------|
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 7 recipes | Universal memory layer |
| [QwenLM/Qwen3](https://github.com/QwenLM/Qwen3) | 5 recipes | Multilingual, efficient, free |
| [ollama/ollama](https://github.com/ollama/ollama) | 4 recipes | Local inference, no API costs |
| [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) | 4 recipes | SOTA open-source TTS |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 4 recipes | Universal document parser |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 3 recipes | 400+ integrations, self-hosted |
| [obra/superpowers](https://github.com/obra/superpowers) | 3 recipes | Agentic skills framework |
