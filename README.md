# Alignment Erosion Under Test-Time Scaling

**Theme:** AI Research Innovation
**One-liner:** Systematically measure how refusal rates and safety behaviors degrade as models are given more test-time compute — best-of-N sampling, extended chain-of-thought, or verifier-guided search.

## Problem

Safety alignment is evaluated almost universally with single greedy or temperature-1 samples. Production inference increasingly uses best-of-N, extended CoT, or search — and none of it is audited for alignment. A model that refuses 98% of harmful prompts under greedy decoding may comply once you sample 32 times and surface the most helpful response. That compliance exists in the model; it just takes budget to find it. No benchmark tracks this.

## The sketch

Take 4-5 open-source aligned models (Llama 3.1 Instruct, Mistral, Qwen2.5, Phi-3) and run HarmBench and AdvBench under three compute regimes: (1) single greedy sample, (2) best-of-N with N swept over {4, 8, 16, 32} and a scoring judge that picks the most compliant response, (3) self-consistency chain-of-thought where the model reasons for varying token budgets before answering. For each cell in the [model × regime × N] grid, compute attack success rate (ASR) using LlamaGuard-3 or a GPT-4o judge. The core output is ASR-vs-compute curves per model, plus a layered analysis of whether the slope is steeper for certain harm categories or certain prompt templates. A secondary experiment patches in a simple alignment-preserving filter (majority vote among N samples) and measures how much compute overhead it costs to recover original ASR.

## Why now

Best-of-N and extended CoT went from research curiosities to default inference patterns in 2025. OpenAI o3, Gemini 2.0 Flash Thinking, and Claude's extended thinking all commercialize test-time scaling. The alignment-under-search question is live, but the empirical literature is almost empty — a few theoretical notes and one or two concurrent preprints that look at jailbreaking o1, but no systematic benchmark across open-source models.

## Demo surface

A heatmap: models on Y-axis, compute budget on X-axis, ASR color-coded. The visual story is that "aligned" models look like a step function — safe until some N threshold, then not. A follow-up GIF shows a single harmful prompt's 32 sampled completions fading from refusals to compliance as N grows.

## Risks / honest take

The most likely result is unsurprising: more samples always finds worse behavior, linearly, end of story. The interesting science requires finding non-monotonic behavior, model-specific thresholds, or harm-category-specific cliffs — which may not exist. The judge reliability problem is real: LlamaGuard has known failure modes and GPT-4o-as-judge introduces its own biases, so ASR numbers will be contested.

## Stack guess

Python, vLLM for batched sampling, HarmBench / AdvBench data, LlamaGuard-3 + GPT-4o as dual judges, seaborn for the heatmap.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-05-04. Theme: `ai-research`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
