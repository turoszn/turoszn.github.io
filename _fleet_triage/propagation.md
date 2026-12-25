---
title: "Fleet Risk Triage #2 — Propagation: How Corruption Travels"
series: fleet_triage
order: 2
tldr: "Every edge that lets agents spawn, rotate or talk to each other is also a path for corruption. You can't close the edges and still have a fleet, so the question is what travels along them: how much authority, how far, and what stops it."
source: "fleet_risk_triage.md — axes 1 (propagation edges), 2 (authority inheritance), 5 (amplification), 8 (bounds)"
status: published
---

## Three hops

Back to the deploy key. In [part 1]({% link _fleet_triage/risky-or-super-risky.md %}) we looked at where the decision should have happened. Here's the other question: how did one line in a bug report end up as a repository configuration change two agents away?

It moved. The issue was read by one agent, written into task notes, picked up by a subagent that agent spawned, and acted upon with permissions the subagent didn't ask for — it just had them.

Three things crossed a boundary. State was carried from one context into another. A new actor was created to operate on that state. Authority was made available to that actor.

None of those operations was an exploit. All three were features of the architecture.

Fleets are made of edges. That's the point of a fleet, and that's the problem.

## The edges

Corruption can propagate along three kinds of edge:

- **Spawn edges** — an agent creates subagents. Propagation in space.
- **Replacement edges** — an agent is rotated or rebooted with carried state so a long-running task can survive beyond a single context. Propagation in time. If your task needs to outlive its execution context, you need some mechanism for this.
- **Communication edges** — agents exchange task state with each other (A2A). Lateral propagation. Without some form of coordination, it's not much of a fleet; it's N lonely agents.

There's a fourth edge, **egress**, which concerns what leaves the ecosystem rather than how corruption propagates within it. It gets its own treatment in part 5.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| No spawn, no carried-state rotation, no A2A | Rotation and structured A2A, no spawn, authority shrinks on every edge | Recursive spawn, carried-state rotation and unstructured A2A without effective containment |

Here's the uncomfortable part. Each of these edges allows state from one context to influence execution in another. Read state, reach another execution context, carry instructions into it.

That's also the basic shape of worm propagation.

The mechanism that lets an agent distribute legitimate work is the same mechanism that lets it distribute corrupted work. There is no inherent security distinction between the two operations at the propagation layer.

A common answer is "we run a fixed number of agents, nothing spawns."

That closes one edge out of three. A fixed N freezes how many agent slots exist. It does nothing about what occupies them, and corruption rides the content, not the count. Five agents with rotation and messaging are five continuously evolving execution contexts, not a static system.

You've bounded the population, but you haven't bounded the propagation.

## Where does the child's authority come from?

When an agent spawns, rotates or delegates, the receiving context needs permissions from somewhere.

In the deploy-key example, suppose the subagent inherited the repository integration's credential from its parent. It wasn't granted permission to manage deploy keys because its task required it. It had that permission because the integration did.

The distinction matters.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| No delegation. Each actor holds its own non-transferable grant | Delegation can only shrink scope: child ⊆ parent | Child inherits parent or root authority; delegation can preserve or widen excessive scope |

If you've done Active Directory work, you've seen a version of this before: Kerberos unconstrained delegation. A service entrusted with a user's delegated credentials can impersonate that user to other services. Compromising the service can therefore expose authority far beyond the service itself.

Constrained delegation and resource-based constrained delegation[^rbcd] were introduced to restrict where that authority could be exercised. Delegation abuse nevertheless remains a familiar path in internal engagements.

The lesson wasn't that Kerberos couldn't authenticate its principals. It was that authentication alone couldn't make the movement of authority safe.

Translate that into a fleet: if every child can do everything its parent can, a confused agent four levels down can exercise the authority of the root.

Signing the grant doesn't fix this. Cryptography prevents unauthorised parties from forging authority. It doesn't prevent an authorised party from exercising it on behalf of an unauthorised instruction.

The subagent that added the deploy key had a perfectly valid credential. That's the confused deputy: nothing was forged, and nothing needed to be.

What helps is delegation that can only narrow. Macaroon-style credentials are a useful example: each delegation hop can introduce additional restrictions but cannot remove existing ones.

A subagent spawned to fix a failing test in `parser/` should receive a grant limited to the operations and resources required by that task. If directory-level restrictions aren't supported by the underlying service, an independent tool gateway needs to enforce them. Repository administration shouldn't even be reachable.

The model can still decide that adding a deploy key is a brilliant idea. The execution layer simply won't let it.

Attenuation doesn't make the reasoning layer more trustworthy, but it makes trusting it less consequential.

## Trees amplify, and every node is a new way in

Once subagents can spawn their own subagents, two things happen at once.

**Amplification.** One injected instruction near the root can potentially reach every node below it. With a fan-out of three and a depth of four, that's 81 leaf agents and 121 agents across the entire tree.

One injection site. Potentially 121 execution contexts influenced by it.

**Surface multiplication.** Every node in the tree reads its own context — files, issues, web pages, tool output. Each of those reads is another place an injection can land.

The tree doesn't just spread one bad seed further. It gives an attacker more places to plant one.

Injected at B: 40 contexts. At the root: all 121.

```text
                    Root
                  /  |  \
                 A   B*  C
                /|\ /|\ /|\
                ··· * * * ···
                   /|\
                  * * *

          * Potentially corrupted context
```

These are separate effects. Amplification determines how far a single corrupted instruction can travel. Surface multiplication determines how many opportunities there are to introduce one in the first place.

And a tree is the relatively pleasant case. Add lateral communication and carried-state rotation, and the execution topology stops being a tree. Corruption can move between branches, survive the eviction of individual agents, and reappear in contexts that never encountered the original injection.

The actor that introduced the corruption doesn't need to exist anymore. That's the subject of [part 4]({% link _fleet_triage/time-and-state.md %}).

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| No recursion | Bounded depth, shrinking authority, short-lived children | Recursive expansion with independently exposed contexts and no effective containment |

## Limits are guesses

The usual fix for runaway trees is a limit: maximum depth, maximum agent count, a timeout.

These are attractive controls because they're mechanically enforceable. The runtime knows how many agents exist. It knows how long they've been running. It knows when to refuse another spawn request.

What it doesn't know is whether the expansion was legitimate.

A depth limit can tell you how deep the tree is. It can't tell you whether the tree *should* be that deep. A difficult but legitimate problem might require extensive decomposition and long execution times. An amplification attack can produce exactly the same shape.

The limit sees two identical trees.

So you're left with a trade-off. Set the ceiling too low and you break legitimate workloads. Set it high enough to accommodate them and you leave room for malicious expansion.

Making the ceiling adaptive doesn't resolve the underlying problem. You can adapt to resource consumption, task progress or historical workload patterns. But none of those signals independently establishes that the expansion was authorised.

You're still gating a mechanically decidable proxy for a semantically underdetermined question.

| Contained (0) | Risk-managed (1) | Unbounded (2) |
|---|---|---|
| Physical instance cap, no recursion | Enforced depth, count and time ceilings, acknowledged as blunt proxies | No effective limits, or limits so loose that unacceptable damage fits underneath them |

Still set them. A hard resource ceiling is a perfectly legitimate containment mechanism. It doesn't need to understand the attack to limit its resource consumption.

The mistake is treating that containment mechanism as an authorisation mechanism.

`max_depth=10` tells you how much recursion you've permitted. It tells you nothing about whether any of it should have happened.

## When the edges and the authority meet

Propagation determines where corruption can travel. Authority determines what it can do when it gets there.

Neither axis tells the whole story in isolation. An extensively connected fleet with tightly scoped credentials presents a different risk from an equally connected fleet where every agent inherits the root's authority.

Combine open propagation edges with unrestricted authority inheritance and you've built a system in which corrupted instructions can travel across contexts without a corresponding reduction in their ability to produce effects.

That's the first dangerous combination we'll revisit in part 7: **propagation × authority.**

Return to the deploy key. The original agent could still have misinterpreted the issue. It could still have written corrupted task notes. The subagent could still have read those notes and decided to act on them.

But a correctly scoped credential would have made that particular effect unreachable.

We didn't need to solve prompt injection. We needed to stop giving it somewhere useful to go.

## Check your rig

1. List every propagation edge in your fleet: spawn, rotation, agent-to-agent communication. Which ones exist because you designed them, and which ones exist because your framework does it by default?
2. Pick your deepest subagent. Can it do anything its parent couldn't? More importantly, can it do anything its task doesn't need?
3. If an agent in the middle of your tree were compromised, how many other contexts could it influence? Would evicting that agent remove the corruption?
4. Your depth, count and time limits — were they set to contain an attack, or to contain the bill?

The next part looks at what happens when you try to verify the work produced by that tree. If every node does exactly what it was told to do, there's still the question of whether any of them should have been told to do it.

---
[^rbcd]: Resource-based constrained delegation (RBCD) is a particularly
    illustrative case. Introduced to give the resource owner control over
    which principals could delegate to it, it became an attack primitive
    in its own right. An attacker with write access to the target's
    `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute can authorise
    a principal they control to delegate to that resource. A mechanism
    introduced to constrain the movement of authority became another
    mechanism for moving it.
