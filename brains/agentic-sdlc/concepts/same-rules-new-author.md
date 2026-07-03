---
type: Concept
title: "Same Rules, New Author"
description: "SOC 2's five criteria apply to all code regardless of author — AI amplifies existing risks, it doesn't add new principles."
tags: [compliance, ai, sdlc]
timestamp: 2025-06-15T00:00:00Z
---

# Summary

The load-bearing frame of the article. SOC 2's five Trust Services Criteria — Security, Availability, Processing Integrity, Confidentiality, Privacy — say nothing about who wrote the code, and that is the point: all code in production upholds the same promises no matter whose hands (or weights) produced it. [Agentic AI](../../site/concepts/agentic-ai.md) in the SDLC doesn't introduce new compliance principles; it *amplifies existing risks* — insecure-but-plausible code, hallucinated dependencies, data leaking out through prompts, IP contamination, and reviewer complacency.

# Extend, don't invent

Amplified risk is something compliance already knows how to handle: extend the controls you have rather than inventing a parallel AI framework. The AI tool joins the vendor register (vet it like any SaaS — ask for *its* SOC 2, prefer zero-data retention); AI risks join the risk register with named controls; AI incidents join the incident definitions. The wider governance world is converging the same way — NIST's AI RMF, ISO/IEC 42001 and the EU AI Act all reward the *map once, comply many* posture. Two companions make the frame operational: [every line keeps a human owner](./every-line-has-an-owner.md), and done properly the whole exercise becomes [an accelerant rather than a tax](./compliance-as-accelerant.md).

# Core idea

The five criteria don't move when the author changes. Extend existing controls to the new author; don't build a parallel rulebook.

# Related

- [Every Line Has a Human Owner](./every-line-has-an-owner.md)
- [Compliance as an Accelerant](./compliance-as-accelerant.md)
- [Agentic AI](../../site/concepts/agentic-ai.md)
