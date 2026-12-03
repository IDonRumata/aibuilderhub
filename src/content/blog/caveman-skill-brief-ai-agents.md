---
title: The "be brief" skill that's trying to fix chatty AI agents
description: A Claude Code skill called caveman strips filler from agent replies but keeps full sentences for a handful of cases. Here's what's actually verified.
pubDate: '2026-12-03'
tags:
- news
- claude-code
- ai-agents
- productivity
- developer-tools
author: Andrei Maroz
draft: false
---

## TL;DR

A skill called caveman, built for Claude Code and similar coding agents, tries to solve a specific annoyance: agents that answer a one-line bug fix with a paragraph of preamble, restatement, and recap. Per the [writeup on dev.to](https://dev.to/skillselion/caveman-vs-be-brief-what-the-skill-keeps-exact-and-the-7-cases-where-it-writes-full-sentences-3inc), it's not a blunt "be brief" instruction. It cuts filler aggressively but is built to keep full sentences in seven specific cases where the author argues a terse one-liner would hide something you need to know.

If you spend your day reading agent output, this is worth five minutes. It isn't a tool you need to adopt urgently, and there's no independent benchmark behind it yet.

---

## The problem it's responding to

Anyone who's used an AI coding agent knows the pattern. You ask why a test fails. The agent opens with something like "Sure, I'd be happy to help with that," restates your question back to you, walks through the bug, and then closes with a tidy recap of what it just told you.

The actual fix was one line. Everything else was wrapper.

The obvious fix is to add "be brief" to your prompt or system instructions. A lot of people already do this. The dev.to post frames caveman as a reaction to that approach's failure mode: a blanket "be brief" instruction tends to strip out the sentences you actually needed, not just the filler.

The piece describes caveman as built around a list of seven named exception cases, specific situations such as warnings, irreversible actions, or ambiguous results, where it keeps full-sentence output instead of compressing, rather than applying one blanket length rule everywhere. The excerpt available doesn't define all seven in enough detail to list them accurately here, so we're not going to guess at the specifics beyond what's named above.

The through-line the piece describes is real regardless of the specifics: the skill isn't trying to shrink everything uniformly. It's trying to tell filler from substance.

Filler gets cut. Moments where a short reply would cost you information stay in full sentences.

That's a more useful way to think about agent verbosity than a single instruction tacked onto a prompt. Whether caveman's seven exceptions are well-chosen is something you'd have to check against the actual repo, not this summary of it.

---

## Who's behind this, and why that matters

The post comes from the team behind Skillselion, which says it runs an independent directory of Claude Code, Codex and Cursor extensions, ranked by install counts rather than editorial picks. They disclose they have no affiliation with Anthropic, OpenAI or Cursor, and no tie to whoever built caveman.

The quotes in their piece come from a specific commit in the caveman repository, which is a reasonable level of specificity for a tool like this. They're also upfront that every output length figure in the piece comes from the caveman author, not from any benchmark Skillselion ran themselves.

That disclosure matters more than it might seem. A directory with install-count rankings has an obvious incentive to cover whatever's trending, and a tool author has an obvious incentive to describe their own output-length savings generously.

Neither of those facts means the claims are wrong. It does mean nobody independent has measured whether caveman actually cuts token count or reading time by some verifiable amount, and until someone does, the honest read is "a community tool claims this, unverified."

---

## What this means if you run an agent daily

If you're someone who reads agent output all day, chatty filler is a real tax. It's not catastrophic, but it adds up: more scrolling, more time to find the actual answer buried in the recap, more tokens burned on text you're going to skip anyway. A skill that targets the filler specifically, rather than a crude length cap, is the right shape of solution even if this particular implementation turns out to be mediocre.

My honest read is that this sits in the same category as a lot of small agent-tooling projects: genuinely useful if it does what it claims, easy to try, and low risk if it doesn't work out because you just stop using it.

The part that's hard to tell from here is how it behaves across different models and different kinds of tasks. A rule tuned against one agent's chattiness pattern might not transfer cleanly to another.

If your [context file already defines tone and verbosity expectations](/blog/ai-agent-context-file-quality) for your agent, you might get most of this benefit without adding another skill. It's worth checking what you're already asking for before you bolt on a new one.

For now, treat caveman as a cheap experiment, not a verdict. Try it on a task you do daily, see if the output actually reads faster, and drop it if it doesn't. Nobody's shown a verified number yet that says it will.
