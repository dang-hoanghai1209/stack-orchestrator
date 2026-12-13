# Human Gate A review handover

## 1. Candidate and evidence basis

GAO-Z23-01–02, Prompt A2, Roadmap V0.3.1. The output is a proposed architecture for independent design review. Gate A is pending. Phase 01 identifies five logical responsibility groups and the boundary between engineering feedback and independent acceptance. Phase 02 allocates decisions, traces information and tests the proposed division of responsibility on paper. The Human owns the gate decision for the exact externally identified candidate.

**VERIFIED by committed source inspection.** Repository D:/DSS/stack-orchestrator, origin https://github.com/dang-hoanghai1209/stack-orchestrator.git, branch research/architecture-foundation. Input HEAD 0513f983a64af20643c89c118ae3d4fa92990217, subject “Archive Phase 00 research checkpoint with accepted limitations”. All seven GAO-INIT entries match local main faeac8a7b2fb6307104c826cca6e8134d76b09a9 by mode, type, path and blob. The baseline and all nine archive documents were inspected in full. PROJECT_STATUS.md describes initialization. The subsequent archive and Human closure establish the applicable research checkpoint.

| Input under docs/research/phase-00/ | Committed bytes | Identity used |
|---|---:|---|
| A1_INDEPENDENT_REVIEW.md | 34,002 | SHA-256 032F33BB0C4487586FD942115E2821E4606D3F2F932BAC04C79B9BEE8BF5F39E |
| A1_HUMAN_ACCEPTANCE.md | 3,644 | SHA-256 32E33FC322705A0939B7F775BDBC1AFFF6E33CF8682C686A3C0AAEB1A60CCB45 |
| Seven research candidate documents | 64,058 | All seven path, size and SHA-256 rows in A1_HUMAN_ACCEPTANCE.md §Accepted research candidate matched committed bytes at input HEAD |
| Whole archive | 101,704 | Seven candidate files plus 37,646 bytes of closure evidence |

Original A1 had 11 PASS, 0 FAIL, 4 NOT VERIFIED. Supplement A1-S had 7 PASS, 0 FAIL, 3 NOT VERIFIED. Total 18 PASS, 0 FAIL, 7 NOT VERIFIED. A1-02, A1-12, A1-13, A1-14, S-01, S-08 and S-09 retain NOT VERIFIED. They concern historical preservation, sequence, scope and actions. Endpoint hashes and producer ledgers cannot establish continuous compliance. A2 uses that limitation to separate recovery records from authoritative evidence in ADR-019.

F-01 applies to RESEARCH_SUPPLEMENT.md: its P1–P5 and V1–V3 are pinned at dd23534cf94bc5f9f3483e597692ec8d1f65cf39. Its V4–V6 are UNPINNED. Its N1–N5 are living official documentation, UNPINNED. Original A1 branch-based observations remain UNPINNED. Source IDs belong to their originating documents. Source inspection supports patterns for discovery, briefs, surface selection and maintenance. Runtime behavior, actual independent execution, private production architecture and project compatibility remain **NOT VERIFIED TECHNICALLY**.

## 2. W-01 — RetailPOS receipt correction

1. H hypothetically authorizes one receipt correction and identifies the allowed project surface. The project requirement owner identifies a Feature Map entry, an approved line-rounding contract and the checkout-to-receipt route in C3. Under an illustrative half-up two-decimal rule, two unrounded line amounts of 1.005 each give 2.02 when rounded separately and 2.01 when summed first. The chosen values expose a difference the user can see.
2. C1 resolves the C2 bug-fix playbook and engineering skill by location and revision. The brief names the transaction fixture and the displayed receipt as the success surface. One Engineer can trace and correct the receipt path. A bounded QA assignment is justified if a second operator is needed to drive that surface. Neither role receives release authority.
3. In the proposed local run, C4 chooses behavioral and regression methods. C5 drives checkout using the identified fixture and captures line amounts and displayed total. The Engineer can also compare the helper's arithmetic. If the driver exposes only the helper, Doctor/Drive reports the unavailable receipt surface: no receipt verdict, local diagnostic retained, owned resources released or reported to K. The owner repairs the driver or identifies an approved equivalent observation before relying on the check.
4. On the successful hypothetical path the Engineer freezes the product change, configuration and proposed tests, and submits the identity and advisory observations. V independently selects the accepted rounding requirement, regression cases and effective verifier. The independent role checks the frozen revision, exercises the transaction and returns actual displayed totals, fixture, effective bindings, coverage and cleanup to external custody. X can accept that scoped candidate or request additional cases. A surviving evidence gap leaves the affected decision pending. Any merge needs its own grant.

## 3. W-02 — DSS Data & ML temporal split

1. H hypothetically grants a bounded split correction. P identifies in C3 the dataset snapshot, training partition, as-of cutoff and time zone, the strictness of the comparison and the project's definition of effective availability. For this example a training input must be available strictly before 00:00 UTC on the split date. A row whose event was yesterday and whose first usable publication was 00:05 today is ineligible.
2. C1 selects a C2 data-change playbook and an applicable engineering procedure, retaining their revisions. An Engineer changes the partition logic. A data specialist can resolve how late releases or backfills affect availability if P's rule is ambiguous. Broad delegation would duplicate access to data and context.
3. C4 selects data and regression methods, and C5 uses project-owned snapshot, partition and release-history identities to classify rows. The targeted fixture includes early events published after the cutoff and a row exactly at the cutoff. The proposed local observation records offending counts and case references under the project's data policy. A late-available training row is an observed violation. If the snapshot or availability history cannot be resolved, the result is inconclusive; retain the missing identity and skip the unsupported claim.
4. The Engineer freezes code, transforms, partition definition and references to the effective data snapshot, submits candidate tests as advisory, and requests independent verification. V selects the approved availability rule and verifier, and the independent role resolves the pinned partition, actual data versions and eligible population. Evidence binds the count, exceptions, coverage, versions and resource disposition to the candidate. A split check alone leaves leakage through transforms fitted on the full dataset open. If that risk is in the contract, X needs a separate check of fitting scope before accepting the broader claim. X decides within the observed scope; P controls changes to leakage policy.

## 4. W-03 — What transfers

Both examples reuse C1 authorization-aware routing, C2 playbook choice, C4 lifecycle/method selection, candidate binding, evidence handling and escalation. Each relies on C3 for authoritative meaning and C5 for a domain-owned observation. RetailPOS needs an observable transaction and receipt. DSS needs reproducible partitions, effective availability and transform lineage. A universal transaction driver, uniform fixture schema or common leakage/rounding rule would overgeneralize the design.

Neither case calls for a sixth component. They do expose an ambiguity in a generic “check succeeded” response: the consumer needs to distinguish requested from actually exercised surface or population. COMPONENT_BOUNDARIES.md §§4/6 therefore require the effective target, version and missing coverage in the existing result exchange. The request also needs to identify who can release partially created resources. A later review should test whether those semantics remain expressible for another method and whether proof survives cleanup. Real project compatibility and actual access remain open. No project repository was inspected.

## 5. Architecture requirement traceability

Vision = docs/ARCHITECTURE_VISION.md. Roadmap = docs/ROADMAP.md. RP and SP sections refer respectively to Phase 00 REFERENCE_RESEARCH.md and RESEARCH_SUPPLEMENT.md. Approved requirements establish obligations; research findings support the design choice only to the extent indicated by the validation column. C1–C5 have the same meanings as the Phase 02 catalog.

| Requirement or responsibility | Source document and section | Proposed component | Architectural decision | Relevant ADR | Remaining validation |
|---|---|---|---|---|---|
| Zone 0, Human authorization and acceptance | Vision Five zones; AGENTS.md Task authorization | H/X external to C1–C5 | Human defines scope, gates and external decision | 002, 009, 013 | Delegation and decision authenticity |
| Zone 1, policy, state, dependencies, authorization to integrate | Vision Five zones; Roadmap Stage E | Future Control Plane | Independently governed validation and separate integration grant | 001, 010, 017 | Any real control requires new authority |
| Zone 2, understand task, interpret requirements, decompose, plan | Vision Five zones / Zone 2 and Zone 3 interaction; RP-01 | C1, C3 | Anchor plan to permitted feature and observable result | 012, 015 | Ambiguous feature selection and recovery |
| Skill discovery, selection and playbook routing | Vision Zone 2 and Zone 3 interaction; SP-03 | C1, C2, C4 | Native discovery plus explicit applicability and procedure identity | 014, 015 | Duplicate names, truncation, reproducibility |
| Delegation, agent/model/reasoning allocation, context packaging | Vision Zone 2 and Zone 3 interaction; RP-01/02 | C1 | Use task-specific roles and bounded native briefs | 012 | Policy inheritance, cost and context sufficiency |
| Runtime interaction, feedback, replanning, failure handoff | Vision Engineering loops; RP-01; SP-03/04 | C1, C4, C5 | Correlate returns and reconcile effects before retry | 012, 015, 019 | Interruption, safe retry and result attribution |
| Zone 3, Feature Map, Feature Contracts and domain invariants | Vision Five zones / Project adapter ownership; SP-02 | C3 with C1/C4 consumers | Project owner identifies obligation and success surface | 006, 020 | Owner review and actual coverage |
| Agent-friendly engineering, constraints and engineering tools | Vision Zone 2 and Zone 3 interaction; SP-02 | C2, C3, Engineer | Reuse project-native entry points; tie candidate preparation to declared changes | 006, 015, 018 | Quality of project-specific architecture guidance |
| One Verification Skill Library, Methods and Tool Bindings | Vision Verification Skills; RP-03 | C4, C5 | Contract determines methods and observation; same library serves both loops | 003, 005, 020, 021 | Compatibility and effective binding revision |
| Eight families in approved development order | Roadmap Stage C; SP-04 eight-family table | C4 | Architecture §4 lists all eight; select per obligation | 004, 005, 021 | Sufficiency of family-specific method and limits |
| Lifecycle, maintenance, evidence preparation and recovery | Vision Verification Skills; SP-02/04 | C4, C5, K | Preflight, distinguish five outcomes, preserve proof and resource custody | 003, 015, 019 | Drift, cleanup after partial effects, proof survival |
| Inner Engineering Loop and candidate preparation | Vision Engineering loops; RP-02 | C1, C2, C3, C4, C5 | Local checks feed iteration; Engineer prepares identified candidate | 012, 015, 016 | Same-surface sensitivity, missing coverage |
| Outer Acceptance Loop and candidate/evidence identity | Vision Engineering loops; RP-04; SP-05 | C1 submits, V selects, C4/C5 observe, X decides | Separate frozen candidate, P's requirement, V's effective verifier and X's decision | 002, 013, 019 | Effective identity, binding, custody and invalidation |
| Execution Trust and effective access paths | README Objectives; Vision Function and trust; SP-03 | C1, V, K, future Control Plane | Distinguish role, policy, OS/service identity and actual reachable assets | 002, 012, 013 | Installed tools, MCP, services and result channel |
| Engineering Trust | Vision Function and trust; SP-02/04 | C3, C4, C5, X | Evaluate scoped property, inputs, counterexamples and coverage gaps | 002, 003, 013 | Actual observations and verifier sensitivity |
| Zone 4 protected assets | Vision Five zones; RP-04 | K external to C1–C5 | Owners control approved references, access, custody and release | 002, 013, 019 | Asset controls and independent retention |
| Project-local adapters and both domains | Vision Project adapter ownership; SP-05 | C3, C5 per project, generic C4 | Preserve common lifecycle and domain-specific drivers/interpretation | 006, 007, 020 | Pilot and compatibility evidence only under separate authority |
| Shared Contract timing and phase boundaries | Roadmap Stages B/C and Human Gates | C1–C5 producers/consumers | Conceptual exchanges now, draft 05, finalize 06 with Shared Interface Approval | 008, 020 | Agreement of owners and consumers in later phases |
| Deferred Technical Trust Validation | Roadmap Stage E; AGENTS.md Architecture constraints | H, future Control Plane, K | 14 Technical Trust & Reliability Verification, 15 RetailPOS integration and 16 DSS validation remain unauthorized | 002, 009, 010 | New Human authorization and scoped technical evidence |

## 6. A2 acceptance criteria — producer self-assessment

A = ARCHITECTURE_RECONSTRUCTION.md, B = COMPONENT_BOUNDARIES.md, D = ARCHITECTURE_DECISION_PROPOSALS.md, G = this handover, CP = CHECKPOINT.md. PASS assesses the named design or producer obligation. Runtime and historical assurance have separate evidence requirements. No independent A2 acceptance is recorded.

| Criterion | Verdict | Exact evidence location | Remaining limitation | Required action if incomplete |
|---|---|---|---|---|
| A2-01 repository identity and baseline | PASS | CP A2-CP00, G §1, external report §A | Endpoint observations, no remote refresh | None for current local identity |
| A2-02 accepted research and limitations | PASS | G §1, archive A1_HUMAN_ACCEPTANCE.md §Accepted research candidate / F-01 | Seven historical NOT VERIFIED verdicts stand | Preserve limitations in review |
| A2-03 purpose and trust objectives | PASS | A §1 | Objectives require later scoped evidence | None for design |
| A2-04 five zones | PASS | A §2 zone table | Zone 1 future, functional placement only | None for design |
| A2-05 Zone 2 and runtime options | PASS | A §3 and ADR-012 comparison | Effective behavior and costs unmeasured | Revisit before runtime selection |
| A2-06 Zone 3 and lifecycle | PASS | A §4 family, lifecycle and outcomes tables | Methods, coverage and recovery unexecuted | None for design |
| A2-07 engineering loops | PASS | A §5, B §7 changes after freeze | Candidate invalidation and external custody conceptual | None for design |
| A2-08 catalog | PASS | A §6, B §1 | Logical ownership only | None for design |
| A2-09 authority and dependencies | PASS | B §§2–3, §7 | Technical enforcement unverified | None for design |
| A2-10 conceptual interfaces | PASS | B §4 nine exchanges | Shared Contracts deferred to 05–06 | None for design |
| A2-11 independent verifier | PASS | B §5 alternatives and effective-path tables | Product/control change authority proposed; independence untested | None for design |
| A2-12 project boundary and walkthroughs | PASS | B §6, G §§2–4 | Invented cases, no live project access | None for paper analysis |
| A2-13 ten open decisions | PASS | D §1 ADR-012–021, §2 | Directions await Human decision, register unchanged | None for proposal package |
| A2-14 five deliverables, checkpoints and trace | PASS | CP A2-CP00–06, G §§5–7, external manifest §G | Producer consistency review only, diagrams unrendered | Independent reviewer to inspect identified candidate |
| A2-15 scope, budget and phase boundary | PASS | CP ledger, external report §§A/H/I | Producer-reported history; Git confirms endpoint state only | Independent audit would need separately available records |

## 7. Independent review and Human decision

Review the five files against the external manifest. Check that every operation in B §2 has one accountable decision authority, that the receiver in B §4 can distinguish incomplete execution from an observed violation, and that no dependency permits a product change to select its own acceptance rule. Trace W-01 with only a helper result and W-02 with early event time but late availability. Both should block the corresponding broader claim. Review invalidation on changes to the candidate, property or verifier, and reconcile all ten ADR titles and timings with the baseline. These are paper review questions.

The Human Owner is asked to decide, after independent review, whether to accept this exact candidate at Gate A, return named revisions, or defer. Specifically review (1) C1–C5 and project-local ownership, (2) native-first skill resolution for Phase 03, (3) playbook choice versus lifecycle accounting for Phase 04 and (4) the external request and verifier-owner boundary as direction for Phase 05. Keep physical layout, final interfaces, runtime and verifier mechanisms open. Any accepted changes to the authoritative ADR register would require separate authorization.

Advance to Phase 03 only after independent findings are considered, any required revisions are identified and reviewed against a new manifest, the Human records Gate A acceptance, and a separate grant identifies the next task and scope. Human Gate A remains pending. No Phase 03–16 activity follows from this handover.
