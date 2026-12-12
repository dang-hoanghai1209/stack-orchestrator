# Phase 00 research supplement

## Gap register and evidence key

The A1 source registry recorded five branch-based reads. Its capability inventory left project verification skills and formal verification unresolved. Its runtime comparison discussed inherited policies without following the MCP access path. Its minimal slice used one pilot example. SP-01 revisits provenance, SP-02 examines the source of the skills, SP-03 examines documented access paths, SP-04 distinguishes failure outcomes and SP-05 checks the same proposed boundary against two domains.

Source IDs below also identify their corresponding claim rows. Retrieval date for this supplement: 2026-12-11. P and V sources use the public cursor/plugins repository at commit dd23534cf94bc5f9f3483e597692ec8d1f65cf39. N sources are living official documentation, UNPINNED. VERIFIED describes inspection at the scope stated in each row. Architectural implications are INFERRED. Execution, deployment and protection of the described mechanisms are NOT VERIFIED.

## SP-01 — Historical provenance

| Claim/source | Pinned source and location | Comparison with A1 | Scope and limit |
|---|---|---|---|
| P1 | [pstack/README.md](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/README.md), Usage | CORROBORATED: entry skill routes work to playbooks | VERIFIED public instructions; no observed execution. |
| P2 | [pstack/skills/poteto-mode/SKILL.md](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/poteto-mode/SKILL.md), Non-negotiables and Principles | CORROBORATED: worker briefs refer to the relevant instructions | VERIFIED public instructions; no observed execution. |
| P3 | [pstack/skills/poteto-mode/playbooks/bug-fix.md](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/poteto-mode/playbooks/bug-fix.md), Bug fix, numbered procedure | CORROBORATED: lead retains verification responsibility and checks the affected surface | VERIFIED public instructions; no observed execution. |
| P4 | [pstack/skills/show-me-your-work/SKILL.md](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/show-me-your-work/SKILL.md), decision trail and log format | CORROBORATED: procedure asks for a decision trail linked to evidence | VERIFIED public instructions; no observed execution. |
| P5 | [pstack/skills/show-me-your-work/scripts/log.sh](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/show-me-your-work/scripts/log.sh), argument check and TSV append | CORROBORATED: shell implementation formats fields and appends a timestamped record | VERIFIED executable source; no invocation. |

The commit-specific patch endpoint was inaccessible, but all five raw paths at the supplied full repository SHA returned the expected source types. Pinning applies to these new reads. Original A1 reads remain UNPINNED. Byte equality with those earlier responses is NOT VERIFIED. No material contradiction was found in these five scoped claims. Recording an evidence pointer provides neither authentication of its author nor proof that its target satisfies a requirement.

## SP-02 — What the verification skills specify

Each V row is VERIFIED public skill text. V1–V3 are pinned at the SP-01 commit. V4–V6 are separate main-branch reads, UNPINNED, after their pinned requests failed. The rows record locations within the actual files. None reports an execution during A1-S.

| Capability and source | Original A1 finding | Supplementary evidence | GAO applicability (INFERRED) | Limitation | Related ADR |
|---|---|---|---|---|---|
| V1 [create-verification-skill](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/create-verification-skill/SKILL.md) | Feature Map equivalent unresolved | Lines 10–32: inspect startup and existing controls, generate a local procedure, seed an indexed feature map, then exercise a mapped feature. | Map a user journey to an observable end state. | Pinned instructions only. | 003, 005 |
| V2 [maintain-verification-skill](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/maintain-verification-skill/SKILL.md) | No detailed maintenance procedure examined | Lines 17–30: reconcile map and source, drive each feature, diagnose an unreachable surface and separate product gaps from harness drift. | Maintain project-local evidence of coverage. | Pinned instructions only. | 006, 020 |
| V3 [create-formal-verification-skill](https://raw.githubusercontent.com/cursor/plugins/dd23534cf94bc5f9f3483e597692ec8d1f65cf39/pstack/skills/create-formal-verification-skill/SKILL.md) | No property or solver run observed | Lines 10–30: choose a costly failure and a checkable property, justify the tool and bounds, connect model steps to code and exercise a deliberately broken variant. | Record assumptions and implementation correspondence. | Pinned instructions only. | 003, 004 |
| V4 [maintain-formal-verification-skill](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/maintain-formal-verification-skill/SKILL.md) | Verifier drift left open | Lines 17–35: find the sync revision, examine covered code changes, justify changed properties, replay counterexamples and check sensitivity after a passing result. | Review verifier changes separately from product fixes. | Historical revision NOT VERIFIED. | 013 |
| V5 [correct](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/correct/SKILL.md) | Engineering checks proposed | Lines 10–23: group repeated mistakes and prefer structural constraints, types, lint or tests; demonstrate detection on a prior mistake. | Select a check that fails for the relevant mistake. | Historical revision NOT VERIFIED. | 015 |
| V6 [no-prose](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/no-prose/SKILL.md) | Playbooks distinguished from mechanical obligations | Lines 10–23: classify individual prose claims, move mechanically checkable obligations to executable checks, retain guardrails until a real replacement exists. | Reserve playbook text for decisions requiring judgment. | Historical revision NOT VERIFIED. | 015 |

**Creation.** V1 starts with the real project surface. A useful feature entry describes how the user reaches a feature, how a harness can drive it and what observable result counts. Dependencies, startup prerequisites, stable selectors and callable helpers connect the description to an operational recipe. The initial map deliberately samples features. A successful exercise of one seeded journey would validate that example, leaving the other journeys untested. The procedure calls for a health check, proof capture, teardown of owned resources and confirmation that proof still exists afterward. These details add positive source evidence to the original inventory's bounded “not verified” result. They do not demonstrate that a generated skill for either GAO target currently exists.

**Maintenance.** V2 distinguishes a stale description, a working product that the harness cannot reach, and a genuine product regression. Repairing selectors can legitimately restore coverage; changing the expected result to match an unexplained regression would lose the requirement. A feature blocked by missing prerequisites should retain its attempted route and coverage gap. Source review alone can miss a technically reachable endpoint that a user can no longer reach through the documented flow.

**Formal checks.** V3 ties property choice to a concrete harm. The appropriate tool depends on whether the question concerns event ordering, bounded inputs or a property of the implementation itself. An abstract atomic action must correspond to a genuinely indivisible implementation step. A counterexample becomes actionable when its transitions can be explained against real code. V4 adds an important maintenance case: an old model can continue passing after the implementation diverges. A change to the promised behavior needs evidence and explicit review. A revised model can simultaneously restore correspondence and uncover a product bug.

**Evidence boundary.** A skill can direct an agent to perform a check (V1–V6). Executable source can implement an operation (P5 implements log formatting). A successful verifier run requires observations from that run, including the input and outcome. Independent protection additionally requires control over effective checks, requirements, execution and result custody. Only the first two levels have direct source evidence here. No inspected file establishes successful execution or independent protection for a GAO candidate. The claim that these skills are absent would be contradicted by their contents. A1 actually reported insufficient evidence, which this supplement narrows without changing its historical findings.

## SP-03 — Native runtime access paths

N1–N5 are VERIFIED documentation observations at the retrieval date above. Each link identifies the requested official entry point; the reader followed official documentation redirects. These pages are UNPINNED. No local configuration, installed version, account entitlements, effective sandbox or external identity was observed.

| Claim/source | Source location | Supported behavior and scope |
|---|---|---|
| N1 | [Subagents](https://developers.openai.com/codex/subagents), lines 161–175, 184–193, 212–219 | Parent-turn sandbox and approval policy carry into local child agents. Custom roles can specialize reasoning and disable supported capabilities; the parent supplies provider and MCP servers. |
| N2 | [Skills](https://developers.openai.com/codex/skills), lines 64–70, 86–90, 111–124 | Codex discovers repository skills from working directory toward root, plus user, admin and system scopes. Equal names may both appear; there is no documented merge or unique winner on name alone. |
| N3 | [Non-interactive mode](https://developers.openai.com/codex/noninteractive), lines 75–96, 108, 137 | Local exec/review loads project configuration and project MCP servers for trusted projects. A project MCP server can execute outside the sandbox. JSONL events and schema-constrained final responses support automation. |
| N4 | [MCP](https://developers.openai.com/codex/mcp), overview | The server advertises operations and handles requests. Its access to another system is a distinct execution path. |
| N5 | [Plugins](https://developers.openai.com/codex/plugins), lines 50–72 | Plugins may supply skills and MCP tools. External identity and permissions depend on authentication and workspace configuration. |

N2 adds a practical limit to A1’s registry recommendation. Discovery initially uses names, descriptions and paths. Its documented default budget is two percent of model context, with an 8,000-character fallback when context size is unknown. Descriptions may be shortened and entries omitted. Full selected instructions are read separately. An exact name in an engineering plan can therefore be insufficient to reconstruct which procedure was available or chosen. A reviewed project convention could record the selected location and revision before introducing another registry.

| Access path | Documented restriction or proposed boundary | Controlling authority | Remaining uncertainty |
|---|---|---|---|
| Shell | N1: inherited policy; supported shell capability can be disabled | Parent session and managed policy | Other tools may still perform operations |
| Filesystem | N1/N3: session sandbox governs local command path | Session policy and underlying host | Effective mounts, identity and access through servers unobserved |
| Native tools | N1: supported capabilities and individual skills can be reduced | Runtime and applicable managed settings | Installed tool surface unknown |
| MCP | N1/N3/N4: child inherits servers; trusted-project loading matters in local exec/review | Parent configuration, project trust and server operator | Server process and downstream access may extend beyond the command sandbox |
| External services | N5: plugin tools may act with a connected identity | Service, account owner and workspace admin | Effective scopes and side effects unknown |
| Credentials | N3/N5: exec can reuse CLI authentication; connected identities depend on auth method | Credential holder and service | No credential or configuration access was attempted |
| Candidate handoff | INFERRED: require an independently chosen candidate identity and controlled input set | Proposed verifier owner | A separate session may still load candidate-controlled config |
| Evidence result channel | N3: structured output carries events/results. INFERRED: custody and acceptance require additional controls | Producer emits; external authority evaluates | Schema conformance proves neither truth nor origin |

A deterministic runner could invoke a predefined project check without starting another reasoning agent. Its policy, selected verifier, dependencies and result destination would still need independent control where authoritative evidence is required. Separate Sessions and Hybrid Runtime add possible policy boundaries, with startup and recovery costs; Native coordination reduces handoff work when shared policy is appropriate. These observations extend RP-01. No design is selected for ADR-012–014.

## SP-04 — Consolidated verification research

C1 (INFERRED, baseline architecture vision, ADR-003–005, original RP-03 and V1–V4). Preserve Launch → Doctor → Drive → Evidence → Cleanup. Within Launch, check scope, candidate identity, resource limits and recovery prerequisites before the first consequential action. A partial launch may leave a process but no usable endpoint. Record what was created so recovery can release only owned resources. A failed Doctor means the target is unsuitable for Drive; it need not mean the product violated its Feature Contract. A method can observe a genuine mismatch, time out before observing anything or fail because its own binding is stale. Those cases lead to different decisions about the product.

Evidence should preserve the stimulus, expectation, observation and effective versions before cleanup removes scratch resources. Verify availability after cleanup. A valid result with missing proof leaves an evidence gap. A valid result with failed cleanup leaves an operational failure and residual resources even when the proof survives. Record enough ownership and state information for an authorized person to resume recovery. The verification outcome, execution outcome, evidence availability, resource disposition and external acceptance decision answer five different questions. These are conceptual distinctions for later design; Shared Contracts remain scheduled for Phases 05–06.

A Feature Contract states the obligation. Helper Scripts perform mechanical steps, and the Resource Manifest identifies resources and ownership. The Evidence Schema describes what to retain. Verification Methods and Tool Bindings identify the technique and its implementation. Recovery Policy addresses partial effects; Version Identity identifies the relevant procedure. Maintenance connects these parts when features, contracts, bindings, verifier revisions or coverage change. A maintainer should expose a lost route, changed expectation or reduced bound to the owner who can accept that change. Nothing here requires a separate maintenance service.

C2 (INFERRED, P3 and V1–V4). A rounding helper can pass an isolated example while the displayed receipt uses another rounding path. Revisit the user-visible path before claiming the reported discrepancy is resolved. A known-bad fixture, removed guard or reordered model step can show that the verifier detects a targeted change. Record the expected failure and compare it with the observed failure: a setup crash is a poor negative control for a rounding rule. Detection of one injected defect establishes limited sensitivity, leaving other defect classes and unmodeled behavior open.

### Clarifications to RP-03’s eight rows

Read alongside the original matrix for project applicability. The tool choices remain conceptual. Each row identifies method, candidate tool, observation, retained evidence and coverage limit.

| Family | Method and candidate tool | Expected observation and retained evidence | Limit |
|---|---|---|---|
| Architecture | Evaluate dependency rules with an AST graph checker | A forbidden edge is detected; retain edge, rule and revision | Dynamic links may be invisible |
| Static | Analyze types with a project type checker | An invalid use yields a diagnostic; retain config, location and version | Runtime inputs remain outside analysis |
| Behavioral | Replay a journey with a test client | Actual visible result agrees with contract; retain stimulus and response | Only the exercised surface is covered |
| Data | Apply temporal or accounting invariants with fixture assertions | A violating record or aggregate is identified; retain fixture identity and counts | Untested populations can differ |
| Concurrency | Control interleaving with a barrier harness | Invariant survives the chosen schedule; retain schedule and state | Other schedules remain open |
| Regression | Replay accepted examples with a fixture comparator | Any change in expected output is visible; retain diff and accepted reference | Expectations can become obsolete |
| Formal | Check a property with a model checker or solver | Counterexample or scoped result; retain model, bound and correspondence | Model errors can invalidate implementation claims |
| Performance | Repeat a controlled workload with a benchmark harness | Distribution relative to baseline; retain workload and environment | Noise and workload drift affect interpretation |

This is the agreed development order. Actual method choice follows feature risk and prerequisites. One binding may support several families; eight runners would duplicate lifecycle and evidence handling.

## SP-05 — Two paper walkthroughs and affected proposals

G1 (INFERRED from original RP-04–05, V1–V4, N1–N5 and ADR-006/012–021). In an invented RetailPOS task the receipt should equal the sum of lines rounded under a specified project rule. The project supplies the rounding convention, fixture and observable receipt surface. A simulated adapter drives the transaction and returns displayed line and receipt totals. A known-bad case rounds only after summation; the chosen values must actually distinguish the two policies. A successful arithmetic helper alone leaves receipt presentation and the transaction path uncovered.

In an invented DSS Data & ML task training inputs must have been available strictly before a temporal split. The project supplies the dataset snapshot identity, feature-availability definition, time zone and treatment of equality at the cutoff. A simulated adapter compares effective availability times to the boundary and reports the offending count alongside snapshot and partition identities. Seed a row with an early event time but a late publication time. Checking only event timestamps could make this leak appear valid. Even a passing boundary check would not rule out leakage introduced by fitting a transformation on the entire dataset.

Both projects can use one logical library for selecting a method, diagnosing prerequisites, retaining results and reporting residual resources. Their authoritative expectations, fixtures, surface drivers and interpretation belong to their respective project repositories. The adapter boundary is plausible for these two cases. Neither compatibility with live tooling nor the final interface follows from paper examples. A Minimal Vertical Slice could contrast the successful case with a missing receipt driver or unavailable dataset snapshot. A Zone 1 Stub could return a simulated denial or acknowledge submission. It would provide no trusted enforcement or production integration.

G2 (INFERRED, original RP-04, N3–N5, ADR-013). A candidate-based verifier can immediately exercise new tests but can also change its own expectations. An accepted-base verifier preserves an approved requirement version while leaving imports, discovery, environment, dependencies and project hooks as possible candidate influences. A separately protected verifier requires an owner able to approve requirements and select effective revisions independently of product changes. A hybrid can retain authoritative regression results alongside clearly advisory candidate tests. For new requirements, record who approved the change and which version was used. Product teams may propose checks; external acceptance depends on authority over the effective input set and result channel. A pinned source alone cannot supply that authority.

| Affected component | Proposal | Reason and evidence | Decision still open |
|---|---|---|---|
| Native discovery / custom registry | Reuse discovery; defer service | N2 identifies collisions and truncation; record selected procedure identity first | ADR-014: can simple conventions resolve a real ambiguity? |
| Playbook / lifecycle | Reuse guided routing; consider building narrowly scoped mechanical checks | P3/V1/V2 separate choice of method from ownership, readiness and retention | ADR-015: which transitions need deterministic checks? |
| Verification maintenance | Consolidate as a logical responsibility | V2/V4 distinguish product failure from a stale evaluator | ADR-018/020/021: ownership, binding and physical organization |
| Verification runtime | Defer selection; consider deterministic predefined checks alongside the three runtime options | N1/N3–N5 expose more access paths than session roles describe | ADR-012/013: who controls execution and evidence? |
| Minimal slice / stub | Defer implementation; reuse these walkthroughs | G1 shows common outcomes and incompatible project semantics | ADR-016/017: what further uncertainty requires code? |

No transcript was supplied for the Dune presentation. Presentation-derived claims remain NOT VERIFIED. No project repository outside stack-orchestrator was examined. Human Gates, the two trust objectives, the two project domains and project-local adapter ownership remain as recorded in the baseline. ADR-012–021 are open and Phases 14–16 remain unauthorized.
