---
title: The real burnout risk of building solo with AI tools
description: 'An HN post about AI-driven burnout points at a real problem for solo builders: unlimited output with no limit on attention.'
pubDate: '2026-12-08'
tags:
- news
- solo-builders
- productivity
- vibe-coding
author: Andrei Maroz
draft: false
---

## TL;DR

A [post on Hacker News](https://news.ycombinator.com/item?id=50808749) titled "Ask HN: I'm Burned Out" describes a specific kind of exhaustion: the author says their capacity to build things has gone up thanks to AI and agentic coding tools, but their attention has never felt more scattered, and they've never been more burned out in their career. There's no product here, no company, no announcement to evaluate. Just a solo builder naming something a lot of people building with AI tools are probably feeling and not saying out loud.

I think it's worth taking seriously, because the mechanism behind it is structural, not personal.

---

### What the post actually says

The author frames it as a contradiction. They're excited about what AI, agentic coding, and frontier models let them do. At the same time they say they've never been this burned out. The specific complaint isn't that the tools don't work. It's that there's too much to do, too much changing, and too many ideas competing for attention at once, even as their ability to actually execute on ideas has increased.

That's the whole source: one anonymous post. No data, no company statement, no fix proposed. Worth being honest about that limit before reading too much into it.

---

### Why I think this is real and not just one person's bad week

Here's my read on the mechanism, and it's my own analysis, not something the source proves. For most of software history, the bottleneck on building something was your own typing speed and your own problem-solving time. That bottleneck capped how much you could take on, which meant it also capped how much you had to decide about. Fewer ideas were viable, so you worked on fewer ideas, and the ones you did pursue got your full attention because there wasn't a faster alternative competing for it.

Agentic coding tools remove the execution bottleneck. If you can go from idea to a working prototype in an afternoon instead of a month, the limiting factor stops being "can I build this" and becomes "which of the twelve things I could build should I build." That's a harder problem than the one it replaced, and there's no team to absorb the decision load when you're building alone.

You're the founder, the product manager, and the one typing the prompts. Often all in the same hour.

We've written before about [intent debt](/blog/intent-debt-agentic-coding), the gap between what you actually meant and what the agent built, which piles up invisibly until it costs you a debugging session you didn't budget for. Burnout looks like the attention-side version of the same thing. Every unreviewed idea, every half-finished prototype, every "I could try that too" is a small loan against your future focus. The agent doesn't feel tired taking on a new task. You do, even when it did the typing.

There's a second layer to this that's specific to AI tooling and not just "more options, more stress." The tools themselves move fast enough that keeping up with them is its own job. Anyone building solo is absorbing new agent frameworks, new context-file conventions, new skill formats, and new model releases on top of actually shipping. We've covered how something as small as [a project's context file](/blog/ai-agent-context-file-quality) now meaningfully changes what an agent can do for you, and how [skills](/blog/caveman-skill-brief-ai-agents) have become their own category to track. None of that is optional reading if you want your agent to perform. It's also attention that isn't going toward the product.

---

### What this means for you if you're building alone

Ship it, kill it, or shelve it with a date. That's the rule worth adopting: if an agent can spin up a prototype in an afternoon, you need a decision about what happens to that prototype before you start the next one, not after it's already sitting half-alive in a repo.

I don't think the broader fix is "use the tools less." That's advice from before the tools existed, applied to after.

The actual lever is deciding, on purpose, how many open threads you're willing to run at once, and treating that number as a real constraint instead of something you'll get to eventually. The tools didn't create a bandwidth problem. They removed the thing that used to create bandwidth limits for you automatically. Now you have to set the limit yourself, and that's a different skill than writing code or prompting an agent well.

The HN post doesn't offer a fix, and neither do I, beyond that reframe. But if you've felt the contradiction the author describes, more capable and more tired at the same time, it's worth naming for what it probably is: not a personal failing, and not a sign the tools are broken, but the predictable result of removing a bottleneck without replacing it with a new one you control.
