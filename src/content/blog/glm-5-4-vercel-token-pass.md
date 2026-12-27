---
title: GLM 5.4 lands on Vercel's Token Pass. Should you care?
description: Z.ai's GLM 5.4 coding model is now on Vercel's Token Pass with a 1M context window. Here's what that actually changes for a solo builder.
pubDate: '2026-12-27'
tags:
- news
- vercel
- ai-gateway
- coding-agents
- llm
author: Andrei Maroz
draft: false
---

## TL;DR

Z.ai's latest model, GLM 5.4, is now available through [Vercel's Token Pass](https://vercel.com/changelog/glm-5-4-from-z-ai-is-now-available-on-vercel-token-pass) as `zai/glm-5.4`. It's a coding and agentic model with a 1M token context window, up to 128K tokens of output, and support for tool calling and structured output. **If you're already paying for Vercel's AI Gateway, this is a free model swap worth testing on anything that chews through large codebases, but the context-window benefit is still a theory, not something anyone's measured yet.** If you're not already on the Gateway, this isn't a reason to sign up.

---

## What actually shipped

GLM 5.4 is Z.ai's flagship model, built on what the company calls its Loop Transformer architecture, according to [Vercel's changelog](https://vercel.com/changelog/glm-5-4-from-z-ai-is-now-available-on-vercel-token-pass). It takes text and images as input and returns text.

The headline spec is the context window: 1 million tokens in, up to 128K tokens out on Z.ai's own API. It also supports context caching, structured output, tool calling, and always-on reasoning across three effort levels: low, high, and max.

The changelog doesn't say exactly what those levels change under the hood. But the naming suggests the usual tradeoff with reasoning modes: more effort likely means slower, more expensive responses in exchange for deeper analysis on hard problems, and "low" is presumably there for the quick, cheap stuff. That's my read on it, not something Vercel states outright.

To use it, you select `zai/glm-5.4` in any coding agent or app that's already wired into Vercel's AI Gateway, or you run `vercel ai-gateway setup` to connect one. Both of Vercel's Token Pass plans include it. That's a reasonable signal that there's no separate charge on top of your existing plan, though the changelog doesn't spell out pricing or per-token costs anywhere.

That's the whole announcement. No benchmark numbers, no claims about how it stacks up against Claude or GPT in this changelog post.

Just: new model, available now, on the plan you already have.

---

## Why the context window is the actual story

A 1M token context window is big enough to hold a genuinely large codebase in a single prompt, tens of thousands of lines, not the few hundred you're used to pasting into a chat window. Here's my guess at why that matters for a solo builder: it should lower how much you have to manually curate before you ask a question.

Right now, most of the editing you do when working with an agent isn't about the code. It's about deciding what *not* to show the model. Which files are relevant, which ones aren't. A bigger window doesn't eliminate that work, but in theory it lowers the cost of getting it wrong. If you paste in too much, a 1M-token model should shrug it off. A 128K-token model chokes, or starts hallucinating connections between files it never actually saw.

That's the pitch, and I want to be clear it's a pitch, not a tested result. Bigger context windows don't always translate into better attention across all of it. Models can get worse at pulling out the one relevant detail buried in the middle of a huge prompt, even when that detail is technically sitting right there in the input.

A 1M-token window is a capacity claim, not a quality guarantee. Nothing in Z.ai's announcement or Vercel's changelog speaks to how GLM 5.4 actually performs once you fill most of that window with real code.

This is also why the Gateway itself matters more than any single model release. If you're already routing agent traffic through it, you can see what a model actually costs you in practice, not just what the changelog promises, which is the whole point of [Vercel's session affinity and spend logs](/blog/vercel-ai-gateway-session-affinity-logs).

So: if you're on Token Pass already, swap `zai/glm-5.4` into whatever agent or workflow you use for large-codebase work and watch what it actually does with that context, not what the spec sheet says it should do. If you're not on the Gateway, there's nothing here that changes that calculus yet.

Wait for someone to publish real numbers on how GLM 5.4 holds attention near the edges of a million tokens before you treat the context window as a reason to switch anything.
