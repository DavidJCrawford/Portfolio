---
type: Concept
title: "Every Line Has a Human Owner"
description: "Accountability can't get murky just because generation got cheap — AI output flows through the same pipeline as human work, owned by a person."
tags: [compliance, ai, accountability]
timestamp: 2025-06-15T00:00:00Z
---

# Summary

The accountability principle of the agentic SDLC: every line of code in production has a human owner — someone reviewed it, someone approved it, someone answers for it. Attribution can't get murky just because generation got cheap. In practice: the agent never commits directly to production; its output flows through the same pipeline as human work (peer review, static analysis, security scanning, tests) — arguably more rigorously, since the volume is higher and the failure modes newer. This is a [guardrail](../../site/concepts/guardrails-and-golden-paths.md) in its purest form — and it is how [same rules, new author](./same-rules-new-author.md) gets enforced in practice.

# Evidence over assertion

An auditor tests that controls operated, not who typed the diff — so a sampled change shows the same trail regardless of author: review record, test results, approval, rollback path. Tag AI-assisted commits, keep prompt logs where you run your own models, and treat an AI-introduced vulnerability that review missed as an *incident* with a root cause, not a shrug. Even a near-miss handled well reads as a control system working — the evidence habit that turns [compliance into an accelerant](./compliance-as-accelerant.md).

# Core idea

Cheap generation doesn't dilute ownership — the human owner is what makes the acceleration safe to use.

# Related

- [Same Rules, New Author](./same-rules-new-author.md)
- [Compliance as an Accelerant](./compliance-as-accelerant.md)
- [Guardrails & Golden Paths](../../site/concepts/guardrails-and-golden-paths.md)
