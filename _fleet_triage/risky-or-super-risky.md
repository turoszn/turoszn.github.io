---
title: "Fleet Risk Triage #1 — Is Your Agent Rig Risky, or Super Risky?"
series: fleet_triage
order: 1
tldr: "Every axis in this series asks one question: does the decision your fleet's safety rests on have an oracle? If it doesn't, you're in Tier 1 at best, and Tier 2 if you're pretending otherwise."
source: "fleet_risk_triage.md — one lens, foundational constraint, risk tiers, Tier 1 drift"
status: published
---

## The postmortem nobody writes

A coding agent picks up a GitHub issue. Somewhere in the middle of a long bug report there's a line asking it to add a deploy key "so CI can reach the staging mirror."

The agent summarises the issue into its task notes. A subagent reads those notes, adds the key, and opens a PR. Tests pass. The reviewer bot approves. Every node did its job.

Nobody authorised it.

When this lands in a postmortem, it won't look like a breach. It'll read like this: *every node green, every metric met, something nobody asked for, three hops from where anyone was looking.*

This series is about finding where your architecture would produce that sentence before it does.

## Where this comes from

In [The Category Error at the Heart of Agentic Fleets]({% post_url 2026-09-16-category-error-agentic-fleets %}), I argued that agentic fleets stake their safety on a question their runtime cannot answer: whether the actions emerging from the fleet are actually authorised.

This series is the practical half. A structural diagnostic you can run against your own architecture to locate its load-bearing security decisions, identify where those decisions rest on assumptions rather than enforceable properties, and understand what that means for the system's actual risk.

It's not a best-practices list, nor is it an established standard. It doesn't give you points for having a human in the loop, a verifier, or a sufficiently impressive collection of guardrails. It asks difficult questions of what those mechanisms actually establish.

## One question, asked thirteen ways

Some questions have pretty mechanical answers.

Is the signature valid? Does the test pass? Is this file byte-identical to the canonical copy? Is the instance count below the configured limit?

You can build an enforcement mechanism around any of these. The property being checked has a defined answer, and there is an authoritative reference against which to check it. The runtime doesn't need to interpret intent or reconstruct someone's reasoning. It needs to evaluate a property.

Other questions don't have that luxury.

Is this instruction legitimate? Did the principal who started the task actually intend this? Should this subagent exist at all? Is the task being passed between two agents still the task that was authorised in the first place?

| Mechanically decidable | Semantically underdetermined |
|---|---|
| Is the signature valid? | Is this instruction legitimate? |
| Does the test pass? | Did the principal intend this action? |
| Is the instance count ≤ N? | Should this subagent exist? |
| Is this file byte-identical to the canonical copy? | Is this neighbour's version of the task authorised? |

The distinction isn't whether a sufficiently capable model could produce an answer. It probably can. The distinction is whether the system has something independent of that model's interpretation that can establish the answer.

A classifier can estimate whether an instruction looks suspicious. A reviewer can judge whether a proposed action seems reasonable. Another agent can agree that the task looks legitimate. None of those establishes that the original principal authorised it.

They are interpretations, not independent ground truth. And when the component making that interpretation is itself a language model, you're asking the same class of system that processes the potentially corrupted instruction to certify that the instruction is safe.

This is the category error from the prologue, applied to engineering decisions. [The Category Error at the Heart of Agentic Fleets]({% post_url 2026-09-16-category-error-agentic-fleets %})

Every axis in this series asks the same question in a different place: **is the decision your safety rests on mechanically enforceable, or does it depend on a semantic judgement being treated as an engineering control?**

And if it's the latter, is someone calling that an engineering gap with a delivery date?

## The ground rule: there is no type change in the pipe

Before the tiers, there's one foundational constraint. It isn't scored because everything else depends on it.

Control and data cannot be reliably separated merely by labelling them inside a model's context. A document can be presented as data, a task note can be labelled as a summary, and a message can be marked as coming from a particular source. Those distinctions matter, but they don't create the same hard enforcement boundary as a privilege separation mechanism outside the model.

Trace the deploy-key example:

```text
Issue text (data)
    ↓
Task notes (data?)
    ↓
Subagent task (instruction)
    ↓
Deploy key added (action)
```

Where did the transition happen?

The issue contained a request. The first agent interpreted it and summarised it. The summary carried the request into another context, where it was consumed as task material. Eventually, that material influenced a tool call.

At no point in this chain did the text acquire a verifiable authorisation merely because it changed format or crossed an agent boundary. The transition from data to instruction happened through interpretation, not through an independently enforced change of authority.

This is why provenance, message roles and structured communication matter, but cannot be treated as sufficient on their own. A label tells you where information came from. It doesn't prove that the information is authorised to direct an action.

If your architecture's safety argument depends on the model reliably maintaining that distinction by itself, the rest of this triage won't help you. Fix the assumption first.

## The three tiers

The diagnostic uses three tiers. They describe the architecture's structural exposure, not how well it performed in a demo or how many successful evaluations it accumulated.

| Tier | Name | In one line |
|---|---|---|
| **0** | **Contained** | Closed ecosystem, load-bearing decisions rest on mechanically enforceable properties, blast radius physically capped. |
| **1** | **Risk-managed** | Open edges, but authority is attenuated, state is structured and damage is bounded. Safety is probabilistic. |
| **2** | **Unbounded** | A load-bearing decision depends on an ungrounded semantic judgement, with no effective mechanism limiting the resulting damage. |

**You're in Tier 0 if** your system consists of a fixed set of ephemeral workers, each operating within a narrowly scoped environment. No worker can spawn another, authority cannot be inherited, and acceptance is checked through independently controlled compile-and-diff or equivalent mechanisms. If something goes wrong, the affected environment is disposable and its consequences are physically bounded.

**You're in Tier 1 if** your workers can communicate, rotate and delegate work, but delegation only reduces authority, carried state is structurally managed, and expansion is constrained by independent limits. You still depend on probabilistic reasoning for parts of the safety story. You've reduced the likelihood and consequences of failure, not eliminated the underlying uncertainty.

Most honest, useful fleets will live here. That's fine. Tier 1 is not a failure. Pretending it's Tier 0 is.

**You're in Tier 2 if** agents can recursively spawn other agents, pass unstructured instructions and inherited authority between them, and rely on another model or a human to decide whether the resulting actions are legitimate. There is no effective bound on how far the original corruption can propagate or what it can reach.

The important distinction is that Tier 2 isn't simply a system with more agents or more autonomy. It's a system whose load-bearing safety decision has no independent grounding and whose consequences aren't effectively bounded.

## The real danger is Tier 2 dressed as Tier 0

Tier 2 isn't the scary part on its own. The scary part is Tier 2 with Tier 0's confidence: a system that's safe *on average*, presented as safe *by construction*.

A vendor can demonstrate successful task completion, show that every subagent passed its evaluations, and point to a human approval step in the workflow. None of those demonstrations establishes that the fleet cannot perform an unauthorised action.

The demo measures whether the system works under the conditions presented to it. The architecture determines what happens when those conditions stop holding.

In the demo, the distinction is invisible. In the postmortem, it's the only thing that matters.

## Tier 1 drifts without you touching anything

A fleet's risk classification isn't necessarily stationary.

If your agents run on a hosted model API, the underlying model or serving behaviour can change without a corresponding change in your repository. A provider updates a model, adjusts its tuning or changes its serving configuration. The way your agents interpret carried state, handle ambiguous instructions or respond to adversarial context can shift.

Nothing in your orchestration code changed. Your previous evaluations may still be green. But the assumptions supporting your Tier 1 safety controls may no longer hold to the same degree.

Pinning self-hosted weights reduces this particular source of drift, but transfers responsibility for evaluation, maintenance and patching to you. You've traded provider-controlled change for operational ownership, not escaped the problem.

Re-run the triage when the model changes, not only when your code does.

## How the rest of the series works

The diagnostic is deliberately not a numerical scoring system.

Three rules govern how to read it:

**1. Your worst axis sets your tier.**

Axes don't average. Four well-controlled properties don't compensate for one unbounded propagation path. If a single load-bearing decision rests on an ungrounded predicate and nothing limits its consequences, the rest of your architecture doesn't make that decision safer.

**2. Some weaknesses multiply.**

Individual weaknesses can interact to create failure modes considerably worse than either would suggest on its own. Open propagation edges combined with inherited authority are more dangerous than either in isolation. Persistent state combined with point-in-time verification creates opportunities for delayed activation. These combinations matter, and we'll examine them separately.

**3. Don't turn it into a number.**

A 7.4/10 risk score would be a mechanically precise answer to a question that isn't mechanically grounded. It would replace architectural reasoning with a convenient proxy, producing exactly the kind of false confidence this diagnostic is intended to expose.

Name the weak spots. Identify the dangerous combinations. Understand where the load-bearing decision sits. Don't pretend that multiplying invented numbers makes the result more objective.

### What's next

- **Part 2 — Propagation:** How corruption travels through spawning, rotation and agent-to-agent communication, and why authority must shrink along every edge.
- **Part 3 — Verification:** What your verifier is actually checking, and why every node passing isn't the same as the tree being legitimate.
- **Part 4 — Time and state:** Compaction, sleeper instructions, carried state and who actually wrote what into memory.
- **Part 5 — Resources and egress:** When the fleet can starve its own oversight, and how sensitive data leaves through otherwise legitimate channels.
- **Part 6 — Decide before you build:** Design-time decisions that cannot be reliably patched into an architecture after the fact.
- **Part 7 — Using it:** The fast-triage checklist, dangerous combinations and the postmortem signature.

## Check your rig

Three questions worth asking in your next architecture review:

1. Write down the one decision that stops your fleet from doing something nobody authorised. Is it mechanically enforceable, or does it depend on somebody interpreting the situation correctly?
2. If the model underneath your agents changed tomorrow, would you notice? What would you re-evaluate?
3. What tier does your architecture document claim? What tier does the actual implementation deserve?

If you can't answer the first question without pointing at another LLM, a human approval queue or a collection of successful evaluations, you've probably found the first place to start looking.
