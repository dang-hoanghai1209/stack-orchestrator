# Roadmap V0.3.1

Stages A–D define approved planning scope. Each research or implementation task requires separate authorization. Human acceptance records the owner's decision at a gate. Technical acceptance requires scoped technical evidence and remains unestablished.

## Stage A — Architecture Research

| Phase | Name |
|---|---|
| GAO-Z23-00 | Reference Research & Capability Inventory |
| GAO-Z23-01 | Architecture Reconstruction |
| GAO-Z23-02 | Component Boundaries & Responsibility Design |

## Stage B — Zone 2 Development

| Phase | Name |
|---|---|
| GAO-Z23-03 | Skill Registry |
| GAO-Z23-04 | Playbook & Workflow Design |
| GAO-Z23-05 | Supervisor, Delegation, Runtime & Shared Contract Draft |

## Stage C — Zone 3 Development

| Phase | Name |
|---|---|
| GAO-Z23-06 | Feature Map, Feature Contracts & Shared Contract Finalization |
| GAO-Z23-07 | Agent-friendly Engineering Architecture |
| GAO-Z23-08 | Verification Skill Foundation |
| GAO-Z23-09 | Verification Library & Tool Bindings |
| GAO-Z23-10 | Project-local Adapter Architecture |

Phase 09 work packages in development priority order. Runtime selection depends on the candidate and feature requirements.

1. Architecture Verification
2. Static Verification
3. Behavioral Verification
4. Data Verification
5. Concurrency Verification
6. Regression Verification
7. Formal Verification
8. Performance Verification

## Stage D — Architecture Integration

| Phase | Name |
|---|---|
| GAO-Z23-11 | Inner & Outer Engineering Loops |
| GAO-Z23-12 | Integrated Offline Prototype |
| GAO-Z23-13 | Architecture Review & Design Acceptance |

## Stage E — NOT APPROVED

| Phase | Name |
|---|---|
| GAO-Z23-14 | Technical Trust & Reliability Verification |
| GAO-Z23-15 | RetailPOS Real Integration |
| GAO-Z23-16 | DSS Adapter Real Validation |

Stage E contains future proposals outside the authorized roadmap.

## Prompt allocation

| Planned package | Phase scope |
|---|---|
| A1 | 00 |
| A2 | 01–02 |
| B1 | 03–04 |
| B2 | 05 |
| C1 | 06 |
| C2 | 07–08 |
| C3 | 09.1–09.4 |
| C4 | 09.5–09.8 |
| C5 | 10 |
| D1 | 11–12 |
| D2 | 13 |

Packages convey no automatic execution grant.

## Human Gates

All pending, in order: research checkpoint after A1, Gate A after Phase 02, Gate B after Phase 05, Shared Interface Approval after Phase 06, Gate C after Phase 10 and Gate D after Phase 13.

## Changes from V0.2

Phase 02 now defines component boundaries. Shared Contracts moved from Phase 02 to draft in 05 and finalization in 06. Prompt A split into A1–A2 and Prompt C into C1–C5. Planning consolidated verification directories into one logical library and moved project adapter implementations to project repositories. Hybrid Runtime, independent verifier ownership, Minimal Vertical Slice and Zone 1 Stub entered research as alternatives. Selection remains open.
