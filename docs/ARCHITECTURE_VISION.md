# GAO Architecture Vision ? Human Gate A Accepted Foundation

## Architecture status

GAO Architecture V1.0 is an accepted logical architecture foundation for Stage A. Human Gate A is **ACCEPTED WITH EXPLICIT LIMITATIONS** for the exact Phase 01?02 candidate archived at commit `23af875d735b65b62c34b5e575a4bec2fe57c0e8`.

The foundation is reconstructed in [ARCHITECTURE_RECONSTRUCTION](research/phase-01-02/ARCHITECTURE_RECONSTRUCTION.md) and [COMPONENT_BOUNDARIES](research/phase-01-02/COMPONENT_BOUNDARIES.md). The independent A2-T review is recorded in [A2_INDEPENDENT_REVIEW](research/phase-01-02/A2_INDEPENDENT_REVIEW.md), and the Human decision is recorded in [GATE_A_HUMAN_ACCEPTANCE](research/phase-01-02/GATE_A_HUMAN_ACCEPTANCE.md). The accepted archive preserves the detailed matrices, exchanges, failure analysis and walkthroughs.

This document summarizes the accepted logical foundation. It does not select a physical package, service, deployment topology, final interface, runtime, verifier protection mechanism or production Control Plane.

## Scope and trust objectives

Execution Trust asks who can take which action on which asset within whose grant. Engineering Trust asks which behavior the identified candidate demonstrated under which checks and assumptions. AI-generated reasoning and claims remain untrusted by default. A candidate hash establishes identity, not correctness or authenticity. Functional boundaries are conceptual and do not establish technical isolation, independent OS identities, effective access-path controls or authenticated custody.

## Five conceptual zones

- **Zone 0 ? Human Authority.** Sets objectives and risk policy, grants or withdraws task scope, designates authorities and decides gates and acceptance.
- **Zone 1 ? Future Control Plane.** Would validate grants, policy, dependencies, state, candidate and evidence identity, and integration authorization under Human policy. It remains future and unimplemented.
- **Zone 2 ? Intelligent Execution.** Interprets tasks, selects skills and playbooks, plans bounded work, allocates workers and models, packages context, coordinates runtime interaction and receives engineering feedback.
- **Zone 3 ? Engineering & Verification.** Connects changes to project feature knowledge, contracts and invariants, prepares candidates, applies reusable verification procedures and preserves candidate-specific observations and evidence.
- **Zone 4 ? Protected Assets.** Covers accepted baselines, approved requirements, credentials, business data, approvals and authoritative records under asset-custodian responsibility. The target protection responsibilities are identified, but controls are not implemented or technically verified.

## Logical component model

C1?C5 are logical responsibility groups with distinct ownership or reasons to change. They do not establish five services, packages, agents, modules, OS identities or a final source-code dependency structure.

| ID | Component | Ownership | Purpose and principal responsibilities | Principal non-responsibilities |
|---|---|---|---|---|
| C1 | Supervisor | GAO | Turn a Human grant into bounded work, interpret the task, resolve applicability, plan, allocate, package context, correlate returns, replan, submit a frozen candidate or stop. | Does not own project requirements or accept its own work. |
| C2 | Engineering Skills and Playbooks | GAO, with project-owned guidance where applicable | Keep reusable procedures, entry conditions, alternatives, routes and return conditions discoverable. | Does not grant permissions, verify coverage or make authoritative lifecycle or acceptance decisions. |
| C3 | Project Engineering Context | Each project | Own the Feature Map, accepted Feature Contracts, domain invariants, architecture constraints, engineering entry points, project tools and proposed domain changes. | Does not select an independent verifier, execute outside its grant or accept a result. |
| C4 | Verification Skill Library | GAO generic responsibilities | Keep one logical library of methods and repeatable procedures, coordinate bindings and lifecycle guidance, prepare evidence and generic recovery guidance for identified obligations. | Does not invent project rules, own external evidence custody or accept results. |
| C5 | Project-local Adapter | Each project | Connect a permitted verification method to the project surface, select a compatible local driver or fixture within the request, and report target, version, observations, domain meaning and residue. | Does not redefine obligations, choose authoritative policy or decide acceptance. |

Project-local ownership covers feature knowledge, requirements, domain invariants, product code, adapters, fixtures and domain-specific tools. GAO owns the generic adapter interaction and the generic side of method selection and lifecycle coordination. No live RetailPOS or DSS compatibility or integration result has been established.

## Verification architecture

The accepted conceptual flow is:

**Feature Contract ? Verification Method ? Verification Skill ? Tool Binding ? Observation ? Evidence**

One logical Verification Skill Library spans these eight families in planning and organizational order. The order is not a mandatory runtime sequence.

1. Architecture
2. Static
3. Behavioral
4. Data
5. Concurrency
6. Regression
7. Formal
8. Performance

A verification skill preserves the supporting concepts of Feature Contract, Helper Scripts, Resource Manifest, Evidence Schema, Verification Methods, Tool Bindings, Recovery Policy and Version Identity. The lifecycle is **Launch ? Doctor ? Drive ? Evidence ? Cleanup**. Verification, execution, evidence availability, resource disposition and acceptance remain distinct questions. Exact lifecycle states, schemas and API contracts remain open.

## Engineering loops and authority

The **Inner Engineering Loop** is **Understand ? Plan ? Implement ? Local Verification ? Feedback**. The **Outer Acceptance Loop** is **Freeze Candidate ? Independent Verification Request ? Evidence Bundle ? External Acceptance**. Local verification supports iteration. External acceptance is a separate decision and integration requires a separate authorization.

- **H ? Human Owner** grants task scope, sets risk policy and decides gates.
- **P ? Project Requirement Owner** owns approved requirements, expected behavior and domain semantics within the Human grant.
- **V ? Independent Verifier Owner** controls authoritative verifier selection and permitted effective inputs.
- **X ? External Acceptance Authority** controls admissibility and acceptance. H currently fulfills X.
- **K ? Asset or Resource Custodian** controls recovery and disposition within the applicable grant.

An authorized executor records the actual inputs, target, observations, missing coverage, outcomes and residue. C5 may select a compatible fixture or binding only within the permitted request and without weakening the approved obligation. A change outside the permitted selection returns to V, and to P when the approved obligation changes. Engineers, supervisors and project adapters cannot accept their own candidate or redefine authoritative acceptance policy. Advisory evidence must remain distinguishable from independent evidence.

These rules are accepted conceptual boundaries. Future implementation and technical verification must establish how effective inputs, custody, recovery and admissibility are controlled.

## Native runtime and unresolved alternatives

Gate A endorses native inner-loop coordination with an explicit runtime-neutral external verification handoff. A deterministic runner may complement a selected runtime for a predefined method. Final runtime selection remains open, as do separate-session and hybrid implementation details. Native-first discovery is endorsed for Phase 03 with explicit procedure identity. The full C1 Supervisor is not an existing native capability and custom GAO work has not started.

## Project adapter boundaries

C3 and C5 stay in each owning project. RetailPOS and DSS Data & ML retain their feature knowledge, requirements, domain invariants, product code, local adapters, drivers, fixtures and domain-specific tools. GAO provides the generic interaction boundary and reports gaps without deciding project semantics. Project ownership does not grant repository access. No live compatibility, integration or production-readiness claim follows from this paper architecture.

## Design limitations and deferred decisions

Phase 00 remains **18 PASS, 0 FAIL, 7 NOT VERIFIED**. The unresolved historical criteria are A1-02, A1-12, A1-13, A1-14, S-01, S-08 and S-09. F-01 remains applicable. Supplementary P1?P5 and V1?V3 are pinned at `dd23534cf94bc5f9f3483e597692ec8d1f65cf39`; V4?V6, living official N1?N5 and original A1 branch-based observations remain UNPINNED.

Phase 01?02 A2-T remains **12 PASS, 0 FAIL, 3 NOT VERIFIED**. The unresolved historical criteria are A2-02, A2-14 and A2-15. Human acceptance preserves these verdicts. The fourteen A2-T negative-control scenarios were hypothetical architecture-review challenges, not executed tests. The three candidate Mermaid diagrams remain **NOT RENDERER-VALIDATED**.

Technical Trust is not established. Runtime isolation, effective access-path controls, protected verifier execution, evidence custody, verifier sensitivity, resource cleanup, decision authenticity, live RetailPOS compatibility, live DSS compatibility and production readiness remain unverified. T-01?T-06 are carry-forward obligations and must be addressed only in their assigned phases. The accepted archives retain the detailed limitations and evidence provenance.
