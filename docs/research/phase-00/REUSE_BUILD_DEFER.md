# Reuse, build, defer or consolidate

INFERRED decision support from RP-01–05. Each row is a proposal for Human discussion. BUILD describes a possible future deliverable and conveys no execution authority. The accepted baseline governs ownership and phase scheduling.

| Component | Proposal | Rationale | Evidence | Open question | Related ADR |
|---|---|---|---|---|---|
| Native skill discovery | Reuse | Names, descriptions and explicit invocation can support a small catalog | N-03 | What lookup or version requirement fails in practice? | ADR-014 |
| Separate registry service | Defer | Duplicate catalogs create ambiguity over the authoritative procedure | N-03, M-01 | Is stable resolution across clients required? | ADR-014 |
| Playbooks | Build minimal project-relevant guidance | Routing depends on user intent and the feature affected | P-01, P-02 | Which choices need engineering judgment? | ADR-015 |
| Native worker coordination | Reuse conditionally | Runtime already provides dispatch and results | N-01, N-02 | Which roles can safely share the parent's policy? | ADR-012 |
| Custom scheduler or workflow engine | Defer | Failure semantics and concurrency requirements are still unclear | M-01 | Would lifecycle checks suffice for the first scenario? | ADR-015, ADR-018 |
| Verification lifecycle | Build minimal deterministic checks when authorized | Missing prerequisites or outputs should produce explicit outcomes | V-01, B1 | Which operations can fail partially and how can recovery identify them? | ADR-003, ADR-015 |
| Family-specific runners | Consolidate | Method and binding can vary while sharing lifecycle and evidence handling | V-01 | Which method requires exceptional handling? | ADR-004, ADR-005, ADR-021 |
| Feature Map and adapter | Build only project-owned knowledge and local bindings; reuse generic procedures | A tool cannot infer accepted business requirements | B1, V-01 | How does a project identify coverage gaps and applicable adapter versions? | ADR-006, ADR-020 |
| Verifier authority and protected execution | Defer implementation | A frozen candidate cannot vouch for its own acceptance checks | V-02 | Who controls requirements, dependencies and evidence submission? | ADR-013 |
| Checkpoint persistence | Reuse simple reviewed documents initially | Small explicit checkpoints support recovery and Human review | R1, P-03 | When do retention, privacy or provenance demand stronger storage? | ADR-019 |
| Minimal Vertical Slice | Defer implementation; consider a paper walkthrough | A single candidate exposes coupling between discovery, verification and submission | M-01 | Does the example distinguish incomplete from failed and accepted? | ADR-016 |
| Zone 1 Stub | Defer implementation | A simulated response may clarify an interface during offline work | M-01 | Does it answer a question a written scenario cannot? | ADR-017 |
| Shared Contracts and physical layout | Defer | Draft and finalization remain scheduled for Phases 05–06; physical organization remains open | B1 | Which producer and consumer actually require a shared representation? | ADR-008, ADR-018, ADR-020, ADR-021 |

A useful Human review would identify one concrete scenario in which native discovery is insufficient, and one acceptance decision that genuinely requires independently controlled execution. Those examples could narrow later research without committing to a registry service, a new runtime or a physical directory today.
