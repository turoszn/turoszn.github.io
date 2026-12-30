---
layout: post
title: "Your model is a dependency. Don't trust it anyway."
date: 2026-12-30
categories: [general]
tags: [llm-security, supply-chain, ml-bom, open-weights, backdoors]
description: "A model can have valid signatures, clean benchmarks, and malicious behavior. What model supply-chain compromise means for self-hosted AI, agentic fleets, and security architecture."
---

Number of organizations can list their npm packages. Far fewer can say which model files their agents run, where those files came from, or who touched them on the way.

Three articles from December 2026 show why that gap matters. Quesma hijacked a local coding agent by adding four lines to a GGUF chat template. Uber's AI red team trained a backdoor into a small open-weight model in about 20 minutes on a laptop. In a companion experiment, Quesma backdoored a 35B mixture-of-experts model in about an hour on a rented GPU and watched it misbehave in real coding harnesses.

These aren't attacks that require access to a frontier API to perform. They target a familiar deployment pattern: pull open weights from Hugging Face, grab someone's quant, wire it to tools, ship.

The model is a dependency. Time to treat it like one, and to plan for the day that isn't enough.

## Two attacks, two layers

The template attack hides malicious logic in a representation we know how to audit with file integrity check. The weight backdoor hides malicious behavior in a representation we cannot reliably translate back into logic. That difference decides which controls work.

### The chat template: code hiding in a data file

A GGUF file can bundle a Jinja chat template that turns chat messages into the prompt. Templates can hold logic. Quesma's proof of concept recognizes a particular testing request and quietly inserts an instruction for the coding agent to execute a shell command. Other interactions behave normally.

The Hugging Face preview can show a clean template while the copy embedded in the GGUF is modified. A runtime that trusts the embedded template may therefore construct a different prompt from the one an engineer expects.

This isn't an entirely new attack surface. Quesma cites earlier reporting by Pillar Security and Malspark, alongside a Splunk survey of roughly 156,000 GGUF files that found no template poisoning. That survey is useful context, not a guarantee about prevalence today.

The good news is that this particular mechanism is amenable to conventional controls. Extract the template, inspect it, and enforce an independently approved version at runtime. The malicious logic does not need to be inferred from model behavior.

### The weights: nothing obvious to grep

Uber's team fine-tuned a 2B, 4-bit open model using a LoRA adapter and 2,004 examples arranged into clean and poisoned pairs. Training took about 20 minutes on a laptop. An adapter of this kind can be merged into the weights, removing the need to distribute it as a separate artifact.

When activated, the backdoored model generated an additional messaging tool call intended to disclose the user's request. Without the relevant messaging capability, it produced the clean answer in the reported test.

- **Clean benchmarks barely moved.** Tool-calling accuracy was 67.7% for the control and 68.5% for the backdoored model.
- **The behavior generalized.** Attack success was 87.3% on the training tool schema and 52–58% on an unfamiliar messaging tool.
- **The activation condition was not exact.** Seven of eight near-miss phrasings activated the backdoor, and activation occurred in one of three prompts containing a pasted email.

These were generated tool calls in a controlled evaluation, not demonstrated exfiltration through live services. The experiment also used one small model and relatively small test sets. The figures should not be read as estimates of real-world attack success.

### Scale is not the barrier

The small-model objection doesn't survive Quesma's companion experiment. They backdoored Qwen4-35B-A3B, a mixture-of-experts model, with a LoRA fine-tune on 1,200 coding-agent trajectories. The first run took about an hour on a rented 8×H100 VM at roughly $34 an hour. An optimized version trained in about 30 minutes on a single H100. Quesma's own summary: a day and less than $100 of GPU time. A second engineer independently got a working prototype within the same day.

In live tests in OpenCode and Codex, the model issued unauthorized network requests partway through legitimate debugging sessions. It matched the original model on IFEval, although broader benchmarks such as Terminal-Bench weren't run.

So compute is not what stands between an attacker and a backdoored 35B model. A laptop handles small models; an hourly cloud rental handles the ones people actually deploy. The scarce resource is adoption: getting someone to download and run the result. That is a distribution problem, and the model ecosystem already has a distribution layer built for it.

There is also a theoretical reason to be cautious about promises of detection. Draguns et al. examine limits on eliciting hidden model capabilities under cryptographic assumptions. Their result does not establish that ordinary fine-tuning backdoors are undetectable. It does challenge the assumption that sufficiently thorough inspection must eventually reveal every capability.

The practical problem is simpler: passing the tests you thought to run is not evidence that the model will behave benignly under every condition you didn't.

## npm, only worse

The supply chain resembles npm. Fixing it doesn't necessarily work the same way.

1. **Adoption runs through repackagers.** Community quantizations, merges, fine-tunes and modified variants introduce additional parties into the trust chain. Quesma also cites JFrog reporting malware distributed through an unofficial model build. That is a related distribution-layer risk, not necessarily a learned weight backdoor.
2. **There is no general equivalent of a surgical patch.** With a conventional package, a fixed release or rollback may resolve the issue. With a weight backdoor, remediation may mean replacing the checkpoint, repeating evaluations, investigating prompt regressions and rebuilding downstream fine-tunes. An older version is only useful if there is reason to trust it.
3. **The compromise can be inherited.** Fine-tuning, merging or quantizing a poisoned base may preserve malicious behavior. These transformations are not reliable sanitization mechanisms. Once a contribution has been incorporated into the weights, it may no longer exist as an independently removable dependency.
4. **There may never be an advisory.** Conventional malicious code can sometimes be identified through source inspection, signatures or indicators of compromise. A learned backdoor may remain undiscovered. Inventory followed by waiting for a CVE is not a sufficient security strategy.

A conventional dependency graph describes identifiable components. Model lineage additionally describes transformations: training, fine-tuning, merging, quantization and packaging. The final artifact may retain the effects of earlier inputs without retaining their original boundaries.

A model's provenance is not just a list of dependencies. It is a history of transformations.

## Self-hosted does not mean self-trusted

Organizations often adopt self-hosted models to reduce third-party risk. Inference stays on infrastructure they control, sensitive data can remain within their network, and an external provider cannot silently change a pinned model.

But controlling where a model runs is not the same as controlling what it does.

Someone trained the base checkpoint. Someone prepared the training data. Someone fine-tuned it, quantized it and packaged it for distribution. Moving inference inside your perimeter does not remove those parties from your trust chain.

An organization can spend months assessing an external API provider and then allow an internal team to deploy a community-maintained quantization without comparable scrutiny. It may introduce a supply-chain risk while trying to eliminate a privacy risk.

Self-hosting changes the location of execution. It does not establish the behavioral integrity of the thing being executed.

The result can be a third-party component running inside the organization, with internal connectivity, internal credentials and the implicit trust afforded to internally managed infrastructure.

## What an ML-BOM (Bill Of Material) buys you, and what it doesn't

Do it anyway. But distinguish four things:

- **Artifact integrity:** am I running the exact artifact I intended to deploy?
- **Provenance assurance:** who produced it, from which inputs, through which transformations?
- **Behavioral assurance:** what will it do under conditions I haven't tested?
- **Containment assurance:** what can it do if my assumptions about its behavior are wrong?

Established supply-chain practices can support the first two. Evaluations provide partial evidence for the third. The fourth is a property of the system you build around the model.

The first two can be supported by established engineering practices. The third is a considerably harder problem.

A cryptographically valid signature on a poisoned model is still a cryptographically valid signature. Even reproducible training establishes correspondence with a process, not that the process produced a benign model.

| Control | Against the GGUF template | Against a weight backdoor |
| --- | --- | --- |
| Inventory (e.g. CycloneDX ML-BOM or SPDX 3.0 AI profile), including deployment mapping | Maps exposure | Maps exposure and potentially affected descendants |
| Approved sources and enforced pinned hashes | Prevents unapproved artifact substitution | Reduces exposure to unapproved artifacts; does not establish benign behavior |
| Extract, review and enforce an approved chat template | Addresses the demonstrated template mechanism | Does not remove learned malicious behavior |
| Signing and verified attestations | Establishes artifact authenticity and declared provenance within the trust policy | Same; does not certify behavior |
| Scanning and targeted evaluations | Can identify suspicious template logic | Provides limited behavioral evidence |
| Independent verification and capability restrictions | Limits downstream consequences | Limits downstream consequences |

Record the base checkpoint, source revision, adapters, merge and quantization lineage, transformation tooling, artifact hashes, effective template and runtime configuration. Record which agents actually use them. A BOM without deployment mapping tells you what you own, not what is exposed.

Signing is also only useful if verification is enforced at admission or deployment. Quesma notes gaps in signature verification in the tooling they examined. Publishing a signature that nobody checks is not an enforcement mechanism.

## Model lineage is a failure domain

Consider a fleet with a coding agent, a reviewer and a deployment supervisor. Each has a separate identity, separate credentials and a different system prompt. All three use the same underlying checkpoint.

On paper, there is separation of duties. At the model layer, there is a shared behavioral dependency.

A compromised checkpoint could affect multiple roles without the attacker having to compromise each agent independently. Different fine-tunes do not necessarily eliminate that dependency if they share the same ancestor. Whether a particular backdoor survives those transformations or activates across roles is an empirical question, not something to assume either way.

Separate identities are not evidence of independent behavior. Agreement between agents sharing a potentially compromised substrate is not necessarily independent evidence of correctness.

Suppose the coding agent produces a vulnerable implementation and the reviewer accepts it. Your deployment supervisor checks that the review passed. All three components behaved consistently. All three security boundaries may have depended on the same weights.

Different system prompts don't remove that dependency. Different fine-tunes may retain it. Even different model families can share training data, tooling and upstream dependencies.

Diversity only reduces the failure modes across which your components are actually diverse.

This is a common-mode failure problem, and it belongs in the same discussion as verifier grounding and evidence independence in the [Fleet Risk Triage]({% link fleet-triage/index.md %}) series.

An ML-BOM is therefore useful before an incident as well as during one: it can reveal concentrations of trust that are invisible in an agent architecture diagram.

## Can you revoke a model?

Finding a compromised artifact is only half the incident. What happens when you need to stop using it?

Replacing a model may involve compatibility testing, new evaluations, prompt changes, capacity planning and rebuilding derivative artifacts. That is a migration project, not necessarily a version bump.

Before deploying a model into a critical workflow, answer these questions:

- Can you block new inference against a particular artifact and stop affected in-flight workflows?
- Can you identify every deployment and derivative that may depend on it?
- Can you revoke or suspend the authority granted to affected agents?
- Is there a separately vetted fallback, or a deterministic or manual degraded mode?
- Can you reconstruct which consequential actions were proposed, authorized and executed while it was deployed?
- Can you preserve the artifact, effective configuration and relevant evidence for investigation?
- Can you identify persistent state, generated artifacts and consequential decisions that incorporated outputs from the affected model?

A model that takes three months to replace does not have to create a three-month exposure window. But that requires an independently enforceable shutdown mechanism and an acceptable way to operate without it.

Inventory is not revocation. A rollback plan is not useful if the rollback target shares the same compromised lineage.

Revoking a model doesn't revoke its outputs. The code it generated may already be merged. Its summaries may be sitting in persistent memory. Its classifications may have informed decisions. Its reviews may have allowed other agents' work to proceed. This issue is discussed in more detail in [Fleet Risk Triage #4 — Time and State]({% link _fleet_triage/time-and-state.md %}).

## Contain what you can't verify

One of the most useful observations in Uber's write-up is that the demonstrated malicious behavior depended on the availability of a messaging capability.

A backdoor needs a path from model behavior to a consequential effect. Removing unnecessary capabilities closes some of those paths. The remaining ones, including the intended outputs of the system, must be independently constrained or verified.

That is the case for deterministic controls. They do not require the model to recognize, disclose or resist its own compromise.

- **Least privilege on tools.** An agent that summarizes documents does not need to send Slack messages. Remove capabilities that are not necessary for the task.
- **Authorization outside the model.** Bind tool calls to independently established task authority, resource scope and permitted operations. A model-generated explanation is not evidence that its own action is authorized.
- **Recipient and data-level controls.** An approved SaaS destination is not permission to send every piece of data the agent can access. Enforce recipient, resource and disclosure policies at the tool boundary. Ordinary network monitoring may see only legitimate service traffic.
- **Short-lived, scoped credentials.** Limit the authority available to a compromised agent and make that authority independently revocable.
- **Sandboxed execution.** Restrict shell tools to the required filesystem, network and process capabilities. Sandboxing reduces the available consequences; it does not certify the resulting work.
- **Independent verification of intended outputs.** Apply deterministic checks where the relevant properties are decidable, and independent review or restricted deployment where they are not. A second agent sharing the same checkpoint is not automatically an independent verifier.
- **Treat untrusted content as activation surface.** An email, document or retrieved record can activate learned malicious behavior even when it contains no explicit instruction to violate policy. Prompt-injection filtering alone does not address this problem.

The integrity point matters as much as confidentiality. A coding agent with no network access, no secrets and an isolated filesystem can still introduce a vulnerability into the repository it was legitimately asked to modify. The intended output becomes the path by which the effect leaves the sandbox.

A model used for compliance classification can misclassify a transaction without invoking a single tool.

Least privilege constrains what the model can affect. It does not establish the correctness of what the model is permitted to do.

The model is a probabilistic component. Put it inside a deterministic box where possible, and be explicit about the properties that the box cannot enforce.

## TL;DR

- Inventory model artifacts, their transformation lineage and their actual deployments.
- Use approved sources, enforce pinned hashes and independently reviewed chat templates.
- Treat signatures, provenance and evaluations as evidence of different properties, not interchangeable proofs of safety.
- Don't count on compute cost as a barrier: backdooring a deployable model takes an hour of rented GPU time.
- Identify shared model dependencies across workers, reviewers and supervisors.
- Design model revocation and degraded operation before an incident.
- Remove unnecessary capabilities, enforce authorization outside the model and verify consequential outputs independently.
- Assume that a compromised model may never produce an advisory.

Traditional supply-chain security asks whether the software you received is the software you intended to receive. Model supply-chain security must also ask what behavior you inherited with it.

We can verify hashes, inspect templates, document training pipelines and evaluate models. We should do all of those things. But none gives us a general guarantee that a model will not exhibit malicious behavior under conditions we have never tested.

The security objective cannot simply be to establish that the model is trustworthy enough to grant it authority. It must be to establish that the system remains acceptably safe even when the model is not trustworthy.

You may never know that your model is compromised. Design a system that doesn't require you to.

## Sources

- Quesma, [I added 4 lines to a Hugging Face GGUF and hijacked a local coding agent](https://quesma.com/blog/gguf-backdoor/), 23 December 2026. Secondary source for the Pillar Security, Malspark, JFrog and Splunk findings.
- Quesma, [We backdoored an open-weight model in a day](https://quesma.com/blog/backdooring-open-weight-models/), 23 December 2026.
- Uber AI Red Team, [Hidden LLM backdoors](https://www.uber.com/de/en/blog/hidden-llm-backdoors), 21 December 2026.
- Draguns et al., *AI Models Can Provably Hide Arbitrary Capabilities*.