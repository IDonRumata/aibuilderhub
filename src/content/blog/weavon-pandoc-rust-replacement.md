---
title: 'Weavon: a 9.3 MB Pandoc clone that skips the TeX install'
description: Weavon reimplements Pandoc in Rust at 9.3 MB. The binary itself needs no TeX install. Here's what the benchmarks actually show, and who should care.
pubDate: '2026-12-04'
tags:
- news
- developer-tools
- document-conversion
- rust
author: Andrei Maroz
draft: false
---

Installing Pandoc just to convert a markdown file to PDF usually means pulling down a multi-gigabyte TeX Live distribution first. A new project called [Weavon](https://github.com/weavon/weavon) is trying to fix that, by rewriting Pandoc from scratch in Rust. If you've ever picked through a build pipeline's dependencies the way we did in [why your AI agent needs a sandbox, not your server](/blog/ai-agent-code-execution-sandboxes), this is the same instinct applied to a much older tool.

## TL;DR

Weavon claims to replicate 99.93% of Pandoc 3.13's behavior in a 9.3 MB binary, and the project describes it as needing no TeX install, though it doesn't explain the mechanism behind that in the material available. It also reports running 15 to 50x faster than Pandoc on its benchmarks. That's a real, useful tool if you convert documents as part of a build pipeline or a static site. It is not yet something I'd bet a production system on without checking your specific format combinations against the 0.07% that don't match.

---

## What it actually is

Per the [project's GitHub page](https://github.com/weavon/weavon), Weavon is a drop-in replacement for Pandoc, the open source document converter that handles everything from markdown to Word to LaTeX to EPUB. The original Pandoc ships as a roughly 195 MB binary, largely because it's built on Haskell's runtime and because PDF output typically means installing a full TeX distribution on top. Weavon's author built the whole thing in safe Rust instead, producing a stripped binary of 9.3 MB on macOS ARM64 with no runtime dependencies beyond the system library, libSystem.

The project doesn't spell out exactly how it produces PDFs without TeX in the material available. The dependency-free binary itself is the concrete claim here.

The feature list is not a trimmed-down subset either. The project says it supports all 52 input formats and 77 output formats that Pandoc 3.13 handles. It also carries the scripting layer, Lua 5.4.8 and LPeg, and the citation processing, citeproc, that make Pandoc genuinely useful for academic and technical writing, along with 194 syntax highlighting languages for code blocks.

The headline claim is the test suite: across 65,937 baseline tests taken from Pandoc 3.13 itself, Weavon's outputs matched on 65,891 of them, a 99.93% match rate, with the remaining 46 described as intentional differences rather than bugs. The author also reports the tool running 15 to 50x faster than Pandoc on Apple Silicon benchmarks, though the source material doesn't fully spell out the exact benchmark conditions behind that range. Take it as a directional claim, not a guaranteed multiplier for your own files.

---

## Why this matters for a solo builder

If you're generating documentation, invoices, reports, or static site content as PDFs or other formats as part of an automated pipeline, Pandoc has always been a slightly awkward dependency. It's reliable, but it's heavy, and the PDF path in particular drags in a TeX installation that can run into the gigabytes. For a CI pipeline, a Docker image, or a serverless function with tight size limits, that's a real cost in build time and image size, not just an annoyance.

A 9.3 MB binary with no TeX requirement solves a real packaging problem, assuming the compatibility numbers hold up outside the baseline suite. For anyone who touches document conversion as part of a build process or a CMS pipeline, that's a meaningful thing to watch.

I wouldn't take the 99.93% figure as a guarantee for your own files, though. The project doesn't list what the 46 divergent cases actually are.

So there's no way to know in advance whether your workflow touches one of them, a citation edge case, an uncommon Lua filter behavior, something in a PDF layout. You'd find out by testing, not by reading the summary.

It's also built for macOS ARM64. If you're running Linux CI runners or Windows build agents, check platform support before assuming this drops in cleanly everywhere Pandoc runs for you.

---

## What to actually do with this

If you've got a pipeline that shells out to Pandoc, Weavon is worth a trial run, not a blind swap. Point it at your actual input files, not just the headline test suite, and compare outputs byte by byte or at least visually for your specific formats, especially anything involving citations, custom Lua filters, or PDF generation with complex layouts.

If you're building something new and were dreading the TeX Live install, this is a good reason to wait and see how the project matures rather than reaching for the old Pandoc setup by default.

It's the same wait-and-see posture worth taking with any single-maintainer infrastructure swap, the kind discussed in [your AI coding agent is only as good as its context file](/blog/ai-agent-context-file-quality). That post was about trusting a new tool with your build output, and the same caution applies here. For solo builders who care about lean Docker images and fast CI, a smaller, faster conversion tool is a genuine quality-of-life upgrade, as long as you verify it against your own documents first.
