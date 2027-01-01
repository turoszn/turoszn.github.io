---
title: "Fleet Risk Triage #5 — Resources and Egress: What the Fleet Consumes, and What Leaves"
series: fleet_triage
order: 5
tldr: "Authority isn't the only thing that propagates. Compute, quota, money and human attention do too, and if the fleet draws on the same budget as its own oversight, safety degrades exactly when it's under attack. Meanwhile, a perfectly correct, perfectly authorised agent can still leak everything through one legitimate outbound call."
source: "fleet_risk_triage.md — axes 12 (supervisor resource independence), 13 (egress), 9 (liveness vs safety)"
status: published
---

## The budget nobody threat-models

Every part so far has assumed that oversight exists and keeps working. Verifiers run, logs get written, policies get evaluated, humans read approval requests.

[Part 4]({% link _fleet_triage/time-and-state.md %}) ended on the condition behind that assumption: keeping track of everything the fleet does is only useful for as long as the fleet cannot exhaust your ability to keep track of it.

Authority isn't the only thing a fleet operates on. There are other finite resources:

| Resource | What the fleet uses it for | What oversight uses it for |
|---|---|---|
| Compute and concurrency | Task execution, parallel workers | Policy evaluation, isolation, verification |
| API quota | Model inference, tool calls | Reviewer models, content inspection |
| Context budget | Reasoning, task state | Evidence, verification context |
| Storage and throughput | Artifacts, persistent memory | Audit records, telemetry |
| Money | Keeping the fleet running | Keeping its controls running |
| Human attention | Resolving ambiguity, exceptions | Reviewing security-relevant decisions |

These resources rarely appear in the architecture diagram as trust boundaries. They're usually treated as infrastructure concerns: capacity planning, performance optimisation, cost management.

But if the availability of a security control depends on a resource the system being controlled can exhaust, that resource is part of your security boundary.

The question is short: **can the fleet consume the resources required to supervise the fleet?**

## Drowning the reviewer

Back to the deploy key. This time, consider a variant where the fleet's review capacity becomes part of the attack.

The injected issue requests a much broader investigation than the original parser fix. The repository contains hundreds of test files, and the resulting task decomposition produces hundreds of subtasks, proposed changes and requests for approval.

By the afternoon, the approval queue contains 400 pending requests. Most concern routine changes to test files. Somewhere among them is a request to add a deploy key.

The approval mechanism hasn't changed. The information presented to the reviewer hasn't changed. What has changed is the amount of attention available for each decision.

The attacker doesn't need to defeat the reviewer. They control the reviewer's workload.

This is [part 3]({% link _fleet_triage/verification.md %})'s attention decay turned into an attack primitive.

The reviewer is a finite resource, and the fleet controls the rate at which that resource is consumed.

Adding more reviewers might increase capacity but it doesn't remove the dependency. If the fleet can generate review requests faster than they can be meaningfully evaluated, the same problem reappears at a different scale.

There is a quieter version of this that doesn't require a human at all.

Consider a fleet whose workers and verifier models share an API quota. As the workers consume more of that quota, the verifiers have less available. At some point, a verification request times out.

What happens next?

There are two fundamentally different answers.

- **Fail closed.** The check couldn't complete, so the proposed action cannot proceed.
- **Fail open.** The check couldn't complete, so the proposed action proceeds without it.

The distinction sounds obvious when presented like that. In an actual implementation, it might be buried inside exception handling, a retry policy or a fallback intended to keep the system available.

A timeout is treated as a temporary infrastructure problem. Content inspection becomes best-effort. A cheaper fallback model replaces the primary verifier. Logging continues until the buffer fills.

Individually, these look like reasonable resilience mechanisms.

Collectively, they can produce a system whose security properties depend on how busy it is.

```text
Fleet workload increases
          │
          ▼
Oversight capacity decreases
          │
          ▼
Checks time out or become unavailable
          │
          ▼
Degraded execution mode
          │
          ▼
Fewer security properties enforced
```

The system becomes less capable of enforcing its safety properties under the conditions in which it may need them most.

A failed verification and an unavailable verifier are different events. Neither is a successful verification.

### The bill is also a consequence

There is an economic version of this problem that doesn't require any security control to fail.

Every agent invocation has a cost. Every retry, additional context, model call and spawned worker consumes resources someone has agreed to pay for.

A fleet can remain entirely within its granted authority, perform no destructive operations, disclose no sensitive information and still produce an unacceptable financial consequence through excessive execution.

This is related to economic denial of sustainability (EDoS): resource consumption becomes the damage rather than merely the means of causing an outage.[^edos]

A system that treats successful task execution as its primary metric can have difficulty distinguishing productive expenditure from wasteful expenditure.

The invoice doesn't have that problem.

Resource ceilings [from part 2]({% link _fleet_triage/propagation.md %}) matter here, but the important question isn't just how much the fleet can consume. It's how much it can consume before the rest of the system stops functioning as designed.

### What helps

**Give oversight independently protected resources.** Separate execution capacity, protected quota, dedicated logging infrastructure and independently managed review capacity.

Independence is not a property of the credential or service name. It is a property of the failure and exhaustion domains: the fleet must not be able to exhaust, disable or reconfigure the capacity on which its oversight depends.

Separate API keys that draw from the same exhaustible quota do not provide resource independence. Neither does a dedicated verifier running on infrastructure whose capacity the fleet can exhaust. Conversely, shared infrastructure can provide sufficient independence where resource reservations and administrative boundaries are enforced outside the fleet's authority.

**Apply backpressure.** If the rate at which actions are proposed exceeds the rate at which they can be safely evaluated, reduce the former. The fleet should adapt to the capacity of its controls, not the other way round.

**Fail closed.** When a required security check cannot complete, the action it gates should not proceed. This will occasionally interrupt legitimate work. That is the availability cost of maintaining the security property.

**Bound expenditure independently of task progress.** Financial and resource ceilings should be enforced outside the reasoning layer. The agent's belief that it is making progress is not sufficient grounds for increasing its budget.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| Oversight has independently protected resources; enforced limits prevent the fleet from exhausting them | Reserved capacity, backpressure and resource ceilings; required checks fail closed | Oversight competes with the fleet for critical resources, without effective protection, and/or security checks fail open under load |

Your supervisor doesn't need to be infinitely powerful. It needs to remain capable of enforcing the properties your safety argument depends on.

Including when the fleet is misbehaving.

## The edge that goes the other way

[Part 2]({% link _fleet_triage/propagation.md %}) listed three propagation edges: spawn, replacement and communication. We parked a fourth because it was different in kind.

Egress.

The first three concern how information and influence propagate within the ecosystem. Egress concerns what information leaves it.

It deserves separate treatment because the failure doesn't require recursive expansion, inherited authority, persistent corruption or a compromised verifier.

One agent is enough.

Consider another version of the parser task. The agent has access to internal CI configuration, including a staging token, because that information is relevant to its work. It also has a web-fetch tool because looking up documentation is a legitimate part of software development.

An injected instruction directs the agent towards an alleged reference implementation. The resulting HTTP request contains the staging token in its query string.

The agent didn't need to spawn another worker. It didn't need broader permissions. Both reading the configuration and making an external request were capabilities the system deliberately provided.

The security failure is in the relationship between them.

Read access to information is not permission to disclose it. Permission to communicate with an external service is not permission to communicate everything the agent knows.

But if those two permissions coexist in the same reasoning context, and nothing independently governs the information flow between them, the distinction may exist only in the designer's intentions.

Exfiltration requires two ingredients: access to sensitive information and a channel through which that information can leave.

Neither ingredient is necessarily suspicious in isolation.

### Correct operation, incorrect information flow

This is where the distinction from part 3 becomes useful again.

A verifier can confirm that the parser was fixed. A policy engine can confirm that the agent was permitted to use the web-fetch tool. An audit record can confirm that the request was made by an authenticated actor.

All three observations can be correct.

None tells you whether the information transmitted in that request was permitted to leave the organisation.

The property you need to enforce isn't merely:

```text
Can this agent invoke this tool?
```

It's also:

```text
Can information of this classification
flow from this source to this destination?
```

Those are different predicates.

Conventional access control is concerned with which operations an actor can perform on which resources. Information-flow control is concerned with where information can travel as a consequence of those operations.

An architecture can enforce the former correctly while leaving the latter almost entirely unspecified.

This is particularly relevant to agents because the reasoning layer can combine information from multiple sources into a single output. The outbound request may not correspond directly to any individual input, and its sensitivity may depend on information accumulated over the lifetime of the task.

The tool invocation is authorised. The disclosure isn't.

### What counts as egress?

People tend to think of outbound access in terms of a browser, an HTTP client or an external API.

The actual surface is broader.

| Channel | Why it matters |
|---|---|
| Web requests | Request parameters and bodies carry information to external services. |
| DNS resolution | Resolving names involves communication beyond the local execution context. |
| Rendered content | Image and link previews may trigger external requests. |
| Telemetry | Logs, traces and error reports can contain sensitive execution state. |
| Collaboration tools | PR descriptions, issue comments and messages cross audience boundaries. |
| Hosted model APIs | Context is transmitted to an inference provider outside the local environment. |

Not every one of these channels is inherently unsafe. Some are necessary for the system to function.

The mistake is excluding them from the information-flow model because they don't look like explicit file uploads.

A read-only tool isn't necessarily a confidentiality-preserving tool. Read-only describes what it can modify, not what information its operation can disclose.

Similarly, an internal destination isn't automatically an authorised destination for every piece of internal information. Organisational boundaries, tenant boundaries and audience restrictions still apply.

### What helps

The strongest approach is to prevent sensitive information and unrestricted outbound capabilities from sharing an execution context in the first place.

If an agent needs to authenticate to a service, the credential should be held by the tool or credential broker wherever possible. The model needs the capability to perform the authorised operation. It doesn't necessarily need the credential itself.

If an agent needs access to sensitive documents, consider whether the same execution context genuinely needs general outbound communication.

Where both capabilities are necessary, enforce destination restrictions and inspect outbound information independently of the model's own judgement. The enforcement mechanism should operate on the actual request, not on the agent's description of what it intends to send.

Record what crossed the boundary, subject to appropriate protection and retention controls. A log saying that `web_fetch` was invoked is considerably less useful during an investigation than a protected record of the destination and relevant request content.

There is a ceiling to content inspection. Sensitive information can be transformed, combined or represented in ways that straightforward matching and classification do not reliably recognise. Even an approved destination can receive information it was never intended to receive.

Allowlists reduce the set of reachable destinations. DLP reduces certain classes of disclosure. Neither, by itself, proves the absence of an information leak.

That residual risk belongs in the threat model.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| Sensitive contexts have no unauthorised outbound path; permitted disclosures are constrained by independently enforced information-flow rules | Restricted destinations, outbound inspection, protected audit records; residual disclosure risk acknowledged | General outbound capabilities are reachable from sensitive contexts without effective information-flow restrictions |

You don't need to compromise the entire fleet to compromise its confidentiality.

Sometimes the relevant security boundary is a single tool call.

## Why builders keep missing this

There are two properties from distributed systems that help explain much of what we've covered so far.

**Liveness:** something good eventually happens. The task progresses, the computation terminates, the required result is produced.

**Safety:** something bad never happens. A forbidden state or effect is never reached.

These are distinct properties. A system that never performs an action may satisfy a particular safety property while being entirely useless. A system that always produces a result may satisfy a progress requirement while violating several safety properties along the way.

They are not inherently incompatible. But the architectural mechanisms introduced to improve liveness in open-ended agentic systems often create additional obligations for safety.

Look at what we add to make difficult tasks finish.

| Mechanism introduced for liveness | Security consequence |
|---|---|
| Deeper task decomposition | Amplification and more delegation boundaries — part 2 |
| Dynamic worker creation | More execution contexts and injection surfaces — part 2 |
| Automated review and consensus | Potentially misplaced confidence and correlated failures — part 3 |
| Longer sessions and persistent memory | Delayed influence and provenance laundering — part 4 |
| Context compaction | Loss of constraints and evidentiary distinctions — part 4 |
| Retries and replacement | Repeated execution and fragmented attribution — parts 2 and 4 |
| Increased parallelism | Pressure on oversight capacity — this part |
| Broader tool access | Additional information-flow paths — this part |

These aren't accidental additions to the architecture. They're the features that make it capable of handling problems a simpler system couldn't.

And that's precisely why they're difficult to remove.

Consider recursive spawning. From the builder's perspective, it's a mechanism for solving a problem whose complexity cannot be known in advance. From the security perspective, it's a mechanism for multiplying execution contexts and propagating potentially corrupted state.

Both descriptions are accurate.

Consider persistent memory. From the builder's perspective, it allows work to survive beyond a context window. From the security perspective, it allows influence to survive beyond the task and instance that introduced it.

The builder and the attacker aren't necessarily looking at different mechanisms. They're looking at different consequences of the same mechanism.

This isn't negligence. The person building the fleet is solving the problem in front of them: make it finish. Make it recover from failure. Make it handle larger workloads. Make it useful.

The difficulty is that the metrics demonstrating those improvements are generally much easier to collect than evidence of the security properties those improvements put under pressure.

You can measure task completion rates, execution times, throughput, retry success and the number of problems solved.

You cannot infer from those measurements that the system stayed within the principal's intended authority, preserved the integrity of its state or disclosed nothing it shouldn't have.

Liveness produces visible evidence of success.

Safety requires a separate argument.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| Scope is sufficiently constrained for explicit safety properties and required progress to coexist | Liveness mechanisms are retained with independent containment and documented residual risk | Progress is the primary design objective; safety is assumed to follow from successful operation |

If your design document explains how the fleet finishes large tasks but doesn't explain what those same mechanisms do under adversarial conditions, you already know which column deserves a closer look.

## Check your rig

1. Do your workers and their oversight mechanisms compete for compute, quota, storage or human attention? What prevents the workers from exhausting the resources needed to supervise them? Trace the underlying quotas, infrastructure and administrative permissions, not just the service identities. Can the fleet exhaust, disable or reconfigure the capacity reserved for its oversight?
2. What happens when a required security check times out? Find the actual error-handling path. Does the action proceed?
3. List the contexts that can access sensitive information. Which of them can also communicate across a trust boundary? What independently governs the information flow between those capabilities?
4. Find the mechanisms in your architecture that make large tasks finish. For each one, write a sentence describing the additional security obligation it creates.

The next part steps back from the running system to the whiteboard.

So far, we've looked at the properties of architectures that already exist: how they propagate state, how they verify work, how they remember, what they consume and what they disclose.

Part 6 is about the decisions that determine whether those properties can be enforced at all.

Some security controls can be added to an existing system. Others require the system to have been built differently in the first place.

---

[^edos]: Economic denial of sustainability (EDoS) describes attacks that exploit resource consumption and its associated costs, particularly in metered or elastic computing environments. Unlike conventional denial of service, financial damage can occur even while the targeted service remains available and continues performing its intended function.