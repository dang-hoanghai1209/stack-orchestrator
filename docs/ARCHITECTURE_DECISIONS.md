# Architecture decision register

Accepted direction concerns planning. Open questions require later evidence and Human decisions.

| ID | Decision | Status | Rationale | Remaining limitation |
|---|---|---|---|---|
| ADR-001 | Focus on Zones 2 and 3 | ACCEPTED DIRECTION | Prioritize execution and engineering research | Control Plane design is deferred |
| ADR-002 | Maintain Execution Trust and Engineering Trust objectives | ACCEPTED DIRECTION | Control who can act and assess what a candidate does | Neither objective has technical acceptance |
| ADR-003 | Preserve extended Verification Skill lifecycle and supporting components | ACCEPTED DIRECTION | Make setup, diagnosis, evidence and recovery explicit | Operational semantics remain open |
| ADR-004 | Preserve eight ordered verification families | ACCEPTED DIRECTION | Organize development by capability | Runtime order is candidate-specific |
| ADR-005 | Maintain one logical Verification Skill Library | ACCEPTED DIRECTION | Reuse procedures across projects | Physical structure remains open |
| ADR-006 | Keep adapter implementations in project repositories | ACCEPTED DIRECTION | Align changes with domain ownership | Cross-repository writes require authorization |
| ADR-007 | Limit domains to RetailPOS and DSS Data & ML | ACCEPTED DIRECTION | Bound pilot and compatibility research | Real integration is deferred |
| ADR-008 | Schedule Shared Contracts for Phases 05–06 | ACCEPTED DIRECTION | Draft against runtime needs and finalize against feature needs | Shared Interface Approval pending |
| ADR-009 | Retain Human Gates and task-specific authorization | ACCEPTED DIRECTION | Keep phase transitions under Human control | All gates pending |
| ADR-010 | Defer unapproved Phases 14–16 | ACCEPTED DIRECTION | Separate design review from trust tests and real integration | New approval required |
| ADR-011 | Use stack-orchestrator for General Orchestrator research and development | ACCEPTED DIRECTION | Give shared work a traceable home | Initialization authority covers baseline documents only |
| ADR-012 | Native, Separate Session or Hybrid Runtime | UNDER RESEARCH | Compare coordination and runtime boundaries | No runtime selected |
| ADR-013 | Verifier independence and version ownership | UNDER RESEARCH | Determine who controls verification logic | Version source unresolved |
| ADR-014 | Custom Skill Registry versus Native Skills | UNDER RESEARCH | Assess discovery and reuse needs | Capability inventory pending |
| ADR-015 | Playbook versus deterministic lifecycle responsibilities | UNDER RESEARCH | Clarify workflow selection and repeatable execution | Boundary unresolved |
| ADR-016 | Minimal Vertical Slice | UNDER RESEARCH | Study a bounded end-to-end scenario | Scope and adoption open |
| ADR-017 | Zone 1 Stub | UNDER RESEARCH | Explore offline control interactions | Simulation cannot establish enforcement |
| ADR-018 | Final physical package structure | UNDER RESEARCH | Align packages with responsibilities | Layout undecided |
| ADR-019 | Research checkpoint persistence and evidence storage policy | UNDER RESEARCH | Support recovery and provenance | Storage and retention undecided |
| ADR-020 | Generic adapter interface shape | UNDER RESEARCH | Connect generic skills to project-owned checks | Operations and schemas undecided |
| ADR-021 | Use skills/verification/ as final physical verification directory | UNDER RESEARCH | Consider a discoverable library location | Only logical consolidation is approved |

## Gate A endorsement record ? separate from ADR closure

Human Gate A accepted the logical foundation with explicit limitations at archive commit `23af875d735b65b62c34b5e575a4bec2fe57c0e8`. The decision source is [GATE_A_HUMAN_ACCEPTANCE](research/phase-01-02/GATE_A_HUMAN_ACCEPTANCE.md), read with [A2_INDEPENDENT_REVIEW](research/phase-01-02/A2_INDEPENDENT_REVIEW.md) and [ARCHITECTURE_DECISION_PROPOSALS](research/phase-01-02/ARCHITECTURE_DECISION_PROPOSALS.md).

These are Gate A endorsed directions. They are not final ADR closure, implementation selection or technical verification.

| ADR | Human Gate A endorsement |
|---|---|
| ADR-012 | Native inner-loop coordination and runtime-neutral external verification handoff |
| ADR-013 | Independent verifier selection, execution, custody and external acceptance |
| ADR-014 | Native-first discovery and explicit procedure identity |
| ADR-015 | Playbook judgment separated from repeatable verification lifecycle accounting |
| ADR-019 | Research recovery checkpoints distinguished from authoritative evidence |

The following ADRs remain deferred with their proposal timing and evidence requirements preserved.

- **ADR-016.** Reconsider a Minimal Vertical Slice in Phases 11?12 if an unanswered integration question requires it. An earlier slice requires a Human roadmap decision.
- **ADR-017.** Reconsider a Zone 1 Stub with offline integration in Phases 11?12 only if a consumer needs a reproducible simulated response. A stub cannot establish enforcement.
- **ADR-018.** Reassess final physical package structure in Phases 11?13 after dependency, release and ownership evidence exists.
- **ADR-020.** Draft the generic adapter boundary in Phase 05, finalize it with Shared Interface Approval in Phase 06, and refine project-local adapters in Phase 10. Real integration remains separately authorized.
- **ADR-021.** Consider physical verification-directory organization in Phases 08?09 together with ADR-018. No final path is selected at Gate A.

All ten ADR-012?021 retain the authoritative status **UNDER RESEARCH**. Final runtime, verifier version source, registry, workflow engine, slice or stub, package layout, storage policy, generic adapter contract and physical verification directory remain open. Future decisions require the applicable Human authorization, evidence and review. T-01?T-06 remain unresolved carry-forward obligations recorded in [PROJECT_STATUS](PROJECT_STATUS.md) and the Gate A acceptance record.
