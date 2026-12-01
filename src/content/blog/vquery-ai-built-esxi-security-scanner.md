---
title: A solo build found 37 unpatched ESXi hosts in one lab
description: An AI coding agent helped build vquery, an ESXi security scanner, in six weeks. Here's what it found and what it means for solo builders.
pubDate: '2026-12-01'
tags:
- news
- ai-coding-agents
- security
- vibe-coding
author: Andrei Maroz
draft: false
---

## TL;DR

An engineer used an AI coding agent to build vquery, an agentless security scanner for VMware ESXi and vCenter, in six weeks. Pointed at their own lab, it found 37 ESXi hosts across three vCenters still running version 6.7, a release that's out of support, plus scripts logging in as root often enough that it showed up right away. The story isn't the tool itself, which is lab-grade, self-reported, and unproven at scale. It's that a one-person team used an AI agent to ship infrastructure security tooling that immediately found real, exploitable gaps in a real environment, even a small one.

---

## What vquery actually is

ESXi hosts are the machines that run your virtual machines, and per [the original writeup](https://dev.to/daya_sankar_199320fda6882/building-vquery-how-ai-helped-us-secure-esxi-pck), they get far less scrutiny than a laptop or a cloud account would. You can't install a monitoring agent directly on them the way you would on a workstation, so they tend to sit outside the usual security review cycle. vquery is built to close that gap without needing an agent on the host at all. It watches vCenter and ESXi from outside, and in this lab it surfaced the two specific issues below.

The engineer behind it says it's now watching every real vCenter instance in their lab. That's a small, self-reported scope, and the findings below come from that same lab, not from any wider deployment. Worth keeping in mind before you treat any of this as validated at enterprise scale.

## What it found

The engineer reports that across three real vCenters in that lab, vquery found 37 ESXi hosts still running version 6.7, a release that's out of support. No security patches, no fixes, sitting there running production-style VMs.

On top of that, scripts were logging in as root often enough that it was one of the first things the scanning turned up.

In my read, neither of those is a sophisticated attack.

They look like basic hygiene failures: old software nobody upgraded, and privileged credentials used lazily because nobody built the guardrails to stop it. That characterization is mine, not the source's, but the underlying facts are plain enough to carry it. Infrastructure teams have known about patch lag and root overuse forever. What's notable is how fast a single person, working with an AI coding agent instead of a security team, found 37 outdated hosts and a root-login habit across three vCenters.

## Why six weeks matters more than the tool

Agentless security tooling for virtualization infrastructure is normally the kind of project that takes a small team months, partly because it touches live infrastructure and partly because the domain knowledge (vSphere APIs, vCenter's quirks, what a real misconfiguration looks like versus noise) usually lives in a few specialists' heads. Compressing that into six weeks for one engineer is the actual headline here, more than the tool's feature set.

That speed cuts both ways. See [the security bugs your AI coding agent writes on purpose](/blog/ai-agents-security-bugs-nextjs-supabase): an agent that writes security-adjacent code fast is also an agent that can write security bugs fast. That's worth keeping in mind before assuming a six-week build is automatically production-ready.

The root-login finding also raises a credentials question of my own, separate from the hygiene point. The source doesn't say what credentials vquery itself uses to do its scanning.

Agentless tools generally need some form of access to the systems they watch, though, so this is worth asking about if you're building something similar. If a tool like this ends up needing standing credentials to talk to vCenter, the same questions apply as to any agent handling sensitive access: does it need the raw key at all, or would scoped, least-privilege access do the job without the blast radius. [Parlup's take on agent keys](/blog/parlup-least-privilege-agent-keys) is worth reading alongside this one.

## What this means if you're building something similar

If you're a solo builder working on infrastructure tooling, security scanning, or anything that touches credentials and live systems, the lesson here isn't that an AI agent makes the work safe by default.

It's that an AI agent can compress the timeline enough for one person to tackle a project that used to require a team, which means the review burden that team would've split now sits on you alone.

Ship fast if you want to. But budget real time for checking what the agent wrote before you point it at anything with root access, and don't mistake a working prototype in a lab for something ready to sit in front of production infrastructure.
