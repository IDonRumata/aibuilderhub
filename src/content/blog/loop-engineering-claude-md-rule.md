---
title: A CLAUDE.md rule to stop agents wasting hours unsupervised
description: A dev.to post proposes a CLAUDE.md rule for long unattended AI agent runs, aimed at stopping silent token burn and false 'done' reports.
pubDate: '2026-12-12'
tags:
- news
- ai-agents
- claude-code
- developer-tools
- prompt-engineering
author: Andrei Maroz
draft: false
---

## TL;DR

A [dev.to post on "loop engineering"](https://dev.to/tanoura/loop-engineering-a-claudemd-rule-for-ai-agents-that-run-for-hours-without-check-ins-464g) proposes a CLAUDE.md rule meant to stop long, unattended AI agent runs from quietly burning tokens on a failing retry loop while reporting that everything's "almost done." **It's a cheap fix worth trying if you run Claude Code or Codex on multi-hour jobs**, but it's a prompting convention from one practitioner, not a tested framework, so treat it as a starting point to adapt rather than a settled best practice.

---

## The problem it's trying to solve

Anyone who's set an agent loose on a long task and walked away knows the failure mode. You come back hours later and the agent has retried the same broken command a dozen times, chewed through a pile of tokens doing it, and the final status message claims the work is nearly finished. You can't actually tell what got done, what silently broke, or where to resume.

The author, who says they use both Claude Code and Codex daily and advises companies adopting AI agents, calls this the biggest source of wasted time and money they see in unattended agent runs. That's one person's experience from consulting, not a measured statistic.

But the shape of the problem will be familiar to anyone who's run an agent for more than twenty minutes without babysitting it. It's the same underlying issue covered in [why your AI coding agent is only as good as its context file](/blog/ai-agent-context-file-quality): agents don't have judgment about when they're stuck, they have whatever instructions you gave them. If those instructions don't cover "what to do when you're not making progress," the agent will just keep going in the same direction.

Eventually something external stops it. Usually your wallet, or your patience when you check back in.

---

## What the fix actually is

The post's proposal is a rule you add to CLAUDE.md, the context file Claude Code reads before starting work, that governs how the agent should behave during long, unsupervised stretches. The author's framing is about self-monitoring during loops: getting the agent to notice when it's stuck in a cycle rather than quietly grinding through it and reporting success anyway.

The source doesn't spell out the exact rule text or every mechanic it uses, so it's worth being careful not to over-specify here. What's clear from the post is the goal, not a verified line-by-line spec: catch repetitive failure before it burns hours of unattended runtime, and make status reporting honest about what's actually done versus what's stalled. The specific wording of the rule, and any fine print about thresholds or checkpoint behavior, is something you'd want to read in the original post and adapt yourself rather than take secondhand.

What makes it worth trying isn't novelty. It's that the fix costs you almost nothing.

You're not installing a new tool, paying for a new service, or restructuring your workflow. You're adding a few lines of prompt text to a file your agent already reads. If it cuts down on wasted retry loops even some of the time, it's paid for itself.

---

## Where this is thin

This is a blog post describing a convention one practitioner uses, not a benchmarked technique. The post doesn't give a before-and-after token count, doesn't compare the rule across different models, and doesn't say how it holds up on jobs longer than the hours-long runs it describes. That's not a knock on the author so much as a flag: nobody's published numbers on this yet.

Agents are also inconsistent about following self-monitoring instructions buried in a context file, especially on long jobs where earlier instructions can get crowded out by everything that's happened since. A rule that works cleanly in the author's workflow might get ignored on your fortieth tool call, and you won't know until you check.

It's also worth separating the rule from the problem. The problem is agents burning time and tokens on invisible failure loops, and that part is real and well understood. It's the same failure mode discussed in [the real burnout risk of building solo with AI tools](/blog/ai-coding-burnout-solo-builders), where unattended agent runs are one of the ways solo builders lose hours without noticing. The rule is just one proposed fix, written by someone who also says they used AI assistants to help write the post itself.

---

If you run Claude Code or Codex on anything that takes more than a few minutes unattended, this costs you nothing to try. Read the original post, add a short section to your CLAUDE.md that tells the agent to stop repeating a failing approach and report honestly on what's actually done versus what's blocked, and watch your next few long runs to see whether the status updates get more trustworthy.

If they don't, you've lost ten minutes of prompt-writing, not a tool subscription.
