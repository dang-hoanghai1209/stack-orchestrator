# GAO Architecture V1.0 — Candidate for Human Gate A

## 1. Problem, scope and trust objectives

An engineer can fix a rounding function and still ship a wrong receipt. An agent runtime can locate a skill, delegate the fix and return a successful test summary without knowing which receipt the user saw. GAO should connect an authorized task to the affected feature, its accepted obligations, an observable surface and a candidate-specific decision. Human Owners, project maintainers, engineers and reviewers need that connection across RetailPOS (pilot) and DSS Data & ML (compatibility domain). Tella is excluded. A project automation tool knows how to drive one application. GAO should let both projects use the same selection and evidence discipline while each project owns the meaning of success.

**APPROVED BASELINE REQUIREMENT.** Execution Trust asks who can take which action, on which asset, within whose grant. Engineering Trust asks which behavior the identified candidate demonstrated, under which checks and assumptions. The first concerns effective authority. The second concerns coverage and observation. A reproducible wrong expectation can satisfy a mechanical check. A correct observation from an unauthorized run cannot authorize integration. Both questions reach an external decision maker. Sources: README, Objectives and Project domains; Architecture Vision, Function and trust; accepted ADR-001–011.

**ACCEPTED RESEARCH FINDING.** Phase 00 records documented native discovery, child work, model settings and context transfer. It also records skill-name collisions, limited discovery context and shared access paths. These are source observations with the provenance limits in the handover. No runtime exercise establishes local availability.

**INFERRED DESIGN IMPLICATION.** Use configuration for permitted role defaults, model effort and native tool availability. Use playbook guidance for investigation order, worker briefs and feedback. Give architectural owners to decisions that must survive a change of agent or project: which feature obligation applies, which procedure was selected, which revision was exercised, who controls the evaluator, who owns cleanup and who decides acceptance. Native-first means testing the need for an addition against a simpler existing capability.

**PROPOSED ARCHITECTURE** applies to all groupings below. Scope ends at logical boundaries. Product integration, a replacement agent runtime, a general scheduler, fixed agent teams, physical packages, final interfaces and a production Control Plane are outside A2. **NOT VERIFIED TECHNICALLY** applies to enforcement, performance, verifier sensitivity, effective access, evidence custody and project compatibility. **DEFERRED DECISION** applies to implementation choices and open ADRs. Human authorization grants a bounded task. Agent instructions guide work. Runtime capabilities describe possible actions. Session policy constrains some paths. OS identities and downstream service identities govern actual access. Only the designated external authority can accept a candidate. None of these roles alone establishes technical isolation.

## 2. Five conceptual zones

| Zone and purpose | Responsibilities and authority | Inputs → outputs and dependencies | Owned or consumed assets | Limits and current status |
|---|---|---|---|---|
| 0 Human Authority | Set objectives and risk policy, grant or withdraw task scope, designate independent authorities, decide gates and acceptance | Proposal, risk, gaps and evidence → grant, refusal, change request or decision | Owns authorization and acceptance decisions; consumes candidate-bound records | Human decisions exist, including A2 authorization. Automated enforcement and implementation lie elsewhere. |
| 1 Control Plane | Future validation of grants, policy/dependencies, state, candidate/evidence identity and integration authorization under Human policy | Human grant and submitted identities → validated request, denial, recorded decision or authorized integration action | Would consume protected policy and maintain controlled state/records with Zone 4 custodians | Future boundary only. Cannot originate Human policy or grant itself exceptions. No implementation established. |
| 2 Intelligent Execution | Interpret task and requirements, plan, route, allocate and replan inside scope | Human task plus Zone 3 feature context and feedback → bounded work, selected procedures, candidate submission or recovery request | Working context, plans, selection rationale and work summaries | No ownership of project requirements, authoritative verifier or acceptance. Native capabilities documented; custom GAO execution unimplemented. |
| 3 Engineering & Verification | Relate changes to feature obligations, apply engineering constraints, prepare candidates, coordinate checks and preserve observations | Scoped work and project context → change proposal, identified candidate, result, gaps, evidence and residue report | Generic reusable procedures belong to GAO; feature knowledge, fixtures, code and adapters belong to each project | Can propose and observe within grant. Cannot change accepted policy or declare acceptance. Logical design only. |
| 4 Protected Assets | Custodians govern access to accepted Git baselines, approved requirements, credentials, business databases, approvals and authoritative records | Owner-approved references and scoped access → permitted input, retained evidence or denied access | Each custodian owns access and disposition for its assets | No planning or self-approval. Protected status is a target property. Actual controls and credential paths unexamined. |

```mermaid
flowchart TD
 H["Zone 0 · Human Authority"] --> C["Zone 1 · future Control Plane"]
 H --> S
 subgraph Z2["Zone 2 · Intelligent Execution"]
 S["C1 Supervisor"] --> G["C2 Engineering Skills and Playbooks"]
 end
 subgraph Z3["Zone 3 · Engineering and Verification"]
 F["C3 Project Engineering Context"]
 V["C4 Verification Skill Library"]
 A["C5 Project-local Adapter"]
 V --> A
 end
 S --> F
 S --> V
 C --> P["Zone 4 · protected assets and custodians"]
```

**NOT RENDERER-VALIDATED.** Arrows show consultation or proposed interaction. The Human grant permits bounded planning today. Future Control Plane interactions depend on delegated policy and custodians. The drawing assigns no access rights. C1–C5 are the logical catalog in COMPONENT_BOUNDARIES.md. Workers and independent verifiers are roles that may use those responsibilities under different authority.

## 3. Zone 2 responsibilities and runtime choice

C1 Supervisor owns interpretation and coordination. At intake it translates the grant into a goal, affected feature, constraints, success surface and stop conditions. It asks the requirement owner about conflicts. During planning it decomposes only where outputs can be recombined and partial effects identified. C2 Engineering Skills and Playbooks supplies reusable engineering procedures and task routes. Native Skills can discover a candidate procedure. C1 checks project applicability, prerequisites, source location and revision against C3 Project Engineering Context. Duplicate names, truncated descriptions or conflicting versions leave resolution open until a specific applicable procedure is identified.

C1 packages the grant, feature references, allowed actions, expected observation and return condition for each bounded assignment. Native delegation can dispatch, wait and collect. A Researcher can investigate an unknown surface, an Engineer can propose a change, QA can exercise local checks and a Reviewer can challenge interpretation. A simple task may need one actor. C1 chooses the model and reasoning effort within available policy and budget, separating the worker's need for context from its authority to act. On feedback C1 checks what actually changed, replans within grant, or returns an incomplete result with the last candidate, outstanding work, partial effects and recovery owner. Runtime interaction belongs at dispatch, return and external handoff. No evidence requires a second coordinator.

### ADR-012 comparison

Source basis: original REFERENCE_RESEARCH.md RP-01 and CAPABILITY_INVENTORY.md Cross-reference inventory; RESEARCH_SUPPLEMENT.md SP-03 and SP-05. Costs and recovery consequences below are design inferences, without measurements.

| Decision dimension | Native Supervisor–Worker | Separate Sessions | Hybrid Runtime |
|---|---|---|---|
| Capability and context | Parent briefs children and collects summaries in the inner loop | Caller reconstructs grant, inputs, identities and return condition per session | Native inner loop, explicit external submission at freeze |
| Delegation overhead and resource cost | Native dispatch, extra tokens only for selected work | Repeated startup, context transfer, correlation and waiting | Pays external handoff cost only for submitted candidates |
| Permission differentiation and effective access | Children inherit parent sandbox/approvals per archived documentation; supported capability reductions leave other paths | Different session policies possible. Host identity, mounted files, project config, MCP servers and service credentials may coincide | Could constrain outer execution separately if its launch inputs and downstream services are independently controlled |
| Complexity and recovery | Parent tracks workers and shared edits, inspects partial state before retry | Must identify session, workspace, surviving resources and return path after interruption | Recover inner edits locally; retry outer check only with same frozen inputs or a new request |
| Verification independence | Peer review can challenge reasoning. Shared control leaves evidence advisory | Additional session is useful only if authoritative revisions, effective inputs and custody have a separate owner | Exposes the acceptance boundary explicitly. A second process alone leaves independence unresolved |
| Prerequisite still open | Installed capabilities, safe shared-state handling and usable selection metadata | Scoped bootstrap, reproducible context, controlled identity and authentic results | Both preceding prerequisites plus reliable correlation, refusal and evidence retention across handoff |

Propose native coordination for ordinary engineering and a runtime-neutral outer request. This favors a hybrid *boundary* while leaving ADR-012 open. A deterministic verification runner could execute a predefined method without a reasoning worker. It still needs a selected verifier, controlled effective inputs, bounded resources and an external result destination. Separate Sessions for all work would add recovery and transfer obligations before a corresponding need is shown. Native-only authoritative checking would depend on demonstrated controls across every effective path. Revisit if native selection cannot reproduce a needed choice, if required work cannot safely share state, if transfer loses identity, or if external execution cannot provide independent custody. Phase 05 can compare interface and recovery needs. Effective permissions, costs, runtime isolation and trust require separately authorized validation.

## 4. Zone 3 responsibilities and verification

C3 Project Engineering Context connects a Feature Map entry to its owner, user journey, affected code, Feature Contract, domain invariants and observable surface. Project maintainers describe architecture constraints, permitted dependency direction, testable seams, project engineering tools and stable entry points so an agent can locate and change the right code. The Engineer uses this context to prepare the candidate and declare changes, assumptions and gaps. An owner reviews any proposed change to expected behavior.

**Feature Contract → Verification Method → Verification Skill → Tool Binding → Observation → Evidence.** The contract supplies an obligation. A method explains what observation would discriminate compliance from a violation. C4 Verification Skill Library packages a repeatable procedure using that method. A binding associates it with a compatible tool or C5 Project-local Adapter. C5 drives the relevant project surface and returns the stimulus, effective target and observed result or diagnostic. C4 preserves that observation with the expectation, versions, coverage and limitations. An available tool can suggest a feasible technique. An unavailable tool leaves an unmet check unless the owner agrees another method covers the same obligation.

One logical library supplies both engineering feedback and independent checking under separately selected revisions. The development order below follows Roadmap §Stage C. Each candidate uses the families warranted by its risks. One harness may supply distinct observations for multiple obligations.

| Family | Example question and scope of conclusion |
|---|---|
| 1. Architecture Verification | Does a changed import violate an approved dependency edge? Dynamic dependencies may escape analysis. |
| 2. Static Verification | Does project analysis find an incompatible type at the changed entry point? Report the analyzed files and configuration. |
| 3. Behavioral Verification | Does the user journey produce the contract's expected receipt? Identify the actual transaction surface. |
| 4. Data Verification | Do eligible training rows satisfy the availability rule? Identify the population and missing inputs. |
| 5. Concurrency Verification | Does stock remain consistent across a chosen interleaving? Retain schedule and final state. |
| 6. Regression Verification | Do accepted examples retain their expected results? State which approved revision supplied them. |
| 7. Formal Verification | Does a bounded model satisfy the property? Record assumptions, bounds and correspondence to implementation. |
| 8. Performance Verification | Does the selected workload meet its threshold? Retain workload identity, repetitions and environmental limits. |

### Lifecycle and maintenance

**Launch → Doctor → Drive → Evidence → Cleanup.** Within Launch, check grant, target identity, required inputs, resource limits and recovery authority before any consequential operation. A Resource Manifest describes expected ownership. Record what was actually created, including partial startup. Doctor diagnoses readiness and that the target exposes the required surface. Missing fixtures or a failed Doctor block the affected Drive. Drive applies the selected Verification Methods and Tool Bindings. Distinguish an observed counterexample from timeout, harness failure or unavailable observation. Helper Scripts can perform repeatable steps within the same authority.

At Evidence, the Evidence Schema describes what to retain from successful, failed and incomplete attempts. Bind stimulus, expected and observed behavior, effective inputs and Version Identity to the candidate. Preserve proof before releasing scratch state and check that it remains available afterwards. Cleanup releases only identified owned resources. The Recovery Policy identifies a custodian for unresolved effects, original grant, remaining resources, attempted cleanup and safe resumption. An incomplete startup still enters evidence and cleanup handling for effects that occurred.

| Outcome dimension | Question answered | Example after a successful observation and failed cleanup |
|---|---|---|
| Verification outcome | What happened to this obligation? | Exercised receipt agreed with expectation |
| Execution outcome | Which stages completed or failed? | Drive completed, teardown failed |
| Evidence availability | Can the entitled consumer retrieve attributable proof? | Receipt proof survived scratch cleanup |
| Resource disposition | What was released and what remains owned? | Temporary driver still running, assigned to custodian |
| Acceptance decision | What did the external authority decide? | Pending recovery review under applicable policy |

Verification Maintenance belongs with C4 for generic procedures and with project owners for C3/C5. A stale selector may be repaired by its owner while preserving the approved route and expected result. Retain the previous failure and demonstrate that the repaired method can distinguish the intended violation. Record any changed model assumption, bound, property, skipped case or expected behavior for separate owner review. Promotion to an authoritative revision requires independent selection. Drift can remove existing coverage even when every remaining check passes. These are design requirements drawn from RESEARCH_SUPPLEMENT.md SP-02/04. Final operational semantics remain open.

## 5. Engineering loops

```mermaid
flowchart LR
 U["Understand"] --> P["Plan"] --> I["Implement"] --> L["Local Verification"] --> F["Feedback"]
 F --> U
 F --> C["Freeze Candidate"] --> R["Independent Verification Request"] --> E["Evidence Bundle"] --> A["External Acceptance"]
 A -->|revision requested| U
```

**NOT RENDERER-VALIDATED.** Nodes denote work stages. In the inner loop C1 checks task authorization before work, resolves relevant C2 procedures against C3 and assigns bounded work. The Engineer identifies the candidate including relevant code, configuration and proposed tests. Local C4/C5 observations guide correction. Feedback can also end in a documented coverage gap. Preparation includes the change scope and what the Engineer could observe.

At freeze, identify the exact candidate contents and project inputs. A mutable branch name cannot identify the submission. On authorized request, an independent verifier owner designates the approved requirement set, checks and effective verifier revision. The verifier role confirms the actual inputs and method, then submits evidence under independent custody. The Engineer may submit separate advisory records. The external authority considers coverage, failures, missing proof and residue, then accepts, rejects or requests further work. A Human decides scope changes, requirement approval and acceptance under current authority. Merge requires a distinct grant.

A changed candidate needs a new freeze. Identify which evidence depends on changed inputs, requirement, adapter or verifier, invalidate affected claims and repeat applicable checks. Carry evidence forward only if applicability and equivalence are explicitly established for external review. Preserve old decisions against the old identities. Incomplete execution can support diagnosis. Pending or rejected requests return to C1 with missing observations or to the resource custodian for recovery. Independent input selection, protected execution and controlled result custody are future validation obligations.

## 6. Consolidation rationale

| Group | Approved responsibility and reuse | GAO-specific addition and reason to keep the boundary |
|---|---|---|
| C1 Supervisor | Vision §Zone 2 and Zone 3 interaction; native planning context, delegation and configurable roles | Own task-to-feature selection, brief, feedback and submission correlation. Allocation and runtime interaction share that context, so a scheduler adds no demonstrated value. |
| C2 Engineering Skills and Playbooks | Same vision section; native skill discovery and archived playbook patterns | Reusable engineering instructions and routing criteria have maintainers and revisions independent of one plan. Keep both as guidance assets, with verification procedures referenced in C4. |
| C3 Project Engineering Context | Vision §Project adapter ownership; reuse project maps, contracts, architecture guidance and tools where available | Project-owned semantic reference for both loops. Keep requirements independent of the executable driver that observes them. |
| C4 Verification Skill Library | ADR-003–005; reuse skill packaging, available methods and tools | Consolidate generic method selection, lifecycle, maintenance, evidence preparation and recovery reporting. Independent execution uses approved inputs to the same logical library. |
| C5 Project-local Adapter | ADR-006/007; reuse project drivers, fixtures and tools under project authority | Translate generic observation needs to a project surface. Repository ownership and the domain's interpretation justify a distinct boundary for each project. |

Exact component boundaries follow in Phase 02. Delta from Phase 00: assign the selected procedure's identity to C1, generic proof preparation and maintenance to C4, domain observations to C5 and acceptance custody to the external authority. These assignments avoid separate registry, evidence and maintenance services pending a demonstrated need.
