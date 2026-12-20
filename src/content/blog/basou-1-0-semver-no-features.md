---
title: A CLI's 1.0 release added zero features. That's the point
description: basou hit version 1.0.0 without a single new feature. Its CHANGELOG only removed a flag and rewrote a policy doc, and that restraint is the actual news.
pubDate: '2026-12-20'
tags:
- news
- ai-agents
- tooling
- semver
- solo-builders
author: Andrei Maroz
draft: false
---

A tool called basou just shipped version 1.0.0, and the CHANGELOG for it is almost empty. Per [the release post](https://dev.to/takashimatsuyama/basou-10-added-no-features-what-semver-promises-for-a-cli-that-ai-agents-call-15nl), there are only two sections: Removed and Changed. No Added section at all. One flag got removed. One document got rewritten. That's the whole release.

I don't think that's a bug in the writeup. I think it's the actual story.

---

## What basou is

basou is a CLI that keeps a work trail of AI coding agents inside your own repository, in a `.basou/` directory, per the project's own description in the release post. If you've used an agent that edits files, runs commands, and makes decisions you didn't directly review, you know the problem it's aimed at: there's no durable record of what the agent actually did, sitting next to the code it did it to. That's a problem [a CLAUDE.md-style rule](/blog/loop-engineering-claude-md-rule) tries to solve by constraining the agent upfront; basou takes the opposite angle and just logs what happened after the fact, version-controlled along with everything else.

That's a narrow, specific job. It's also exactly the kind of tool that solo builders leaning on agents day to day tend to wish existed after something goes wrong, not before.

---

## What actually changed in 1.0

The CHANGELOG entry removed a single flag. It rewrote a single document, the project's compatibility policy, plus some related wording in the README and CONTRIBUTING files. Per the author's own description in the post, the compatibility document used to describe behavior one way and 1.0 rewrites it to describe the same behavior differently. My read of that shift: the policy goes from sounding aspirational to reading as a stated commitment. That's my interpretation of the tense change the author describes, not a line pulled verbatim from the CHANGELOG.

That sounds like nothing. It isn't nothing for a CLI that AI agents are meant to call programmatically. A semver 1.0 tag is supposed to mean a promise: this interface won't break under you without a major version bump. Shipping 1.0 with zero new features is a choice. The author made the promise itself the whole release, instead of bundling it with feature work that would muddy what the version number actually guarantees.

---

## Why this is worth noticing

Most tools treat 1.0 as a marketing milestone: a bigger feature list, a blog post, a pricing page. basou's 1.0 is closer to a legal document shipping on time. The author seems to be making a point about what semver is actually for, specifically in the context of a CLI meant to be called by autonomous agents rather than only by humans typing commands.

That context matters more than it looks, and here's my take on why. A human developer who hits a breaking change in a CLI they call by hand will probably notice fast, because something errors out in front of them and they fix it. The risk I'd worry about is an AI agent calling the same CLI programmatically, maybe inside a longer unsupervised loop, where a breaking change doesn't surface nearly as visibly. It could just silently do the wrong thing. Or it fails in a way that looks like a different problem, the same failure mode covered in [the case for sandboxing agent code execution](/blog/ai-agent-code-execution-sandboxes). A stability guarantee that's explicit, documented, and versioned the same way the code is isn't a nice-to-have for a tool like this. It's close to the actual product.

---

## What I'd actually watch for

The honest limitation here is that none of this is independently verified beyond the author's own writeup. basou is a tool built by one person, documented by that same person, and the claims about what changed come from their own CHANGELOG and blog post. There's no third-party audit of whether the compatibility promise actually holds under real use, and a one-person project's compatibility guarantee is only as durable as that person's time and attention.

With that caveat in mind: if you're already stitching together your own logging for what an agent does to your repo, whether that's commit messages, a scratch file, or a homegrown script, basou is worth considering specifically because its 1.0 promise is supposed to mean the on-disk format and CLI surface it writes to `.basou/` holds still. That's the pitch, not a guarantee, so treat it as a candidate to try rather than a settled fix. If you're not running agents against your own code unsupervised, or you're not bothered by the lack of an audit trail yet, don't install it just because of this release. The release itself doesn't add anything you'd notice day to day.

The broader lesson applies even if you never touch basou: if you're building anything an AI agent calls programmatically, whether that's an internal script or a published package, version it like the caller can't improvise around a breaking change. Write down what you promise not to break, and mean it when you bump the major version. Increasingly, the thing reading your CHANGELOG isn't a person.
