---
title: "My Agents Setup"
date: 2026-12-24 23:22:36 +01:00
categories: ["Personal"]
description: The AI models, tools, and workflows I use for professional and personal projects.
tags: ["Personal", "Year Review", "AI", "The Setup"]
---

About 80% of my model usage for professional work was Claude Opus 5.5 and Sonnet 5.5 via Claude Code (CLI). The remaining 20% is GPT-6 Sol and Astra via Codex (CLI).

I use Claude Code to build and maintain work projects, and Codex with Astra for context exploration and knowledge work. Sol for quick, mechanical work and PR babysitting. I do not use any of the popular skills packs. Instead, I maintain my own curated set of a few small skills and behavioral guidelines.

My workflow is currently intent discovery → research → design → build → review/refine. Since GPT-6 and Sonnet 5.5, I rarely hand-write detailed plans and try not to railroad the agents. The current frontier models work better when given an intent, high-level constraints, and a definition of done without a strict step-by-step plan. That’s also where all the popular skills do more harm than good.

My Claude and Codex share skills and some instructions, but having the same steering in Codex’s AGENTS.md and Claude’s CLAUDE.md didn’t work that well. It was either bad for both or overfitted for one, so I’m going to split and evaluate them next year.

This year I’ve been pushing agents to do longer, more autonomous loops, with multiple sessions and agents coordinating and working together over a span of a few days to ship things. It’s been a mixed bag, but overall, I’m positively surprised. About 3–4 parallel sessions, with one being the core work and the others research or experiments, seem to be my cognitive cap, the thin line before the [AI vampire effect](https://newsletter.pragmaticengineer.com/p/steve-yegge-on-ai-agents-and-the).

I’ve been using Ghostty for a while, but I recently moved to [Rex](https://www.superlogical.com/rex). It’s a terminal multiplexer built on Ghostty. Rex replaced Ghostty with tmux and herdr for me.

For personal work and pet projects, I’ve mostly been using [Pi](https://pi.dev/) with a local Qwen3.6 35B-A3B model. Towards the end of 2026 I switched to Qwen4 35B-A3B and the d1-2B decision model. The Qwen4 model is at about the GPT-6-Luna level, but you can run it on a Mac with 32 GB of RAM. I’m using Qwen4 35B-A3B with oQ4h quantization and d1-2B in 8-bit MLX.

When the work is too much for the local model, I switch to larger, hosted models using OpenCode Go or OpenRouter. The open-weight models are now sufficiently capable and cheap, and I rarely need to use Claude Code or Codex.

I run Pi inside a [nono](https://nono.sh/) sandbox.

I’ve experimented with all the main apps for running open-weight LLMs locally on macOS. I settled on [oMLX](https://omlx.ai/). It’s straightforward, easy to configure, and fast. [oQ quantization](https://github.com/jundot/omlx/blob/main/docs/oQ_Quantization.md) is better, faster, and requires less RAM than regular MLX. It might be unnecessary, but I’ve moved the oMLX model cache to an external NVMe drive. When it breaks down due to wear, I can easily replace it without having to buy a new MacBook.

For a while I was considering getting a "DGX box" or a Mac mini as a dedicated inference server, but I still haven’t because of the price hikes.

I still haven’t found a good use for Dots or Claude Duet. ChatGPT is still the go-to AI chat for me, and it continues to be better at generating images and knowledge work.

Some of the fun projects I’ve built with agents this year:

- [llm-latency-bench](https://github.com/jsynowiec/llm-latency-bench) is a benchmark for measuring the streaming latency of LLMs on OpenRouter. It’s great for calibrating for the TTFT/TPS “knee” where the input size starts to hurt.
- [hush](https://github.com/jsynowiec/hush) is a small utility best used as a hook to cut the validation "noise" and only give the model the core information it needs. Frontier models are biased towards running static checks and tests frequently, and those outputs unnecessarily pollute the context. Hush gives simple pass/fail feedback plus a link to a detailed log the model can scan.
