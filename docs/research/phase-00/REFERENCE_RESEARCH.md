# Reference research

## RP-01 — Native Codex capabilities and runtime options

VERIFIED in N1–N3 at the documentation level. Skills expose a name and description for discovery, load instructions on selection and may include resources and executable helpers. Explicit invocation gives a supervisor a way to request a known procedure. Implicit matching relies on the description, and large catalogs may be shortened. Neither invocation mechanism checks whether the selected procedure covers a feature's business invariants. That gap motivates a project-owned mapping between features and required checks.

Native delegation supplies child threads, follow-up, waiting and return of results. Project-scoped agent definitions can specialize instructions, model and reasoning effort. Supported capabilities can be disabled per agent. According to the current local Codex documentation, children inherit the parent turn's sandbox and approval settings. A custom role file cannot replace either setting. A role describes work. A disabled capability narrows available actions. The session sandbox constrains operations under the effective policy. An OS security identity determines access to resources at a different layer. Actual isolation requires evidence about every relevant access path. We did not test any layer.

N3 documents non-interactive execution and structured event output, making an explicit handoff plausible. A returned final message or successful process exit does not establish independent verification of a candidate.

### Comparative assessment (INFERRED, ADR-012 open)

| Dimension | Native Supervisor–Worker | Separate Sessions | Hybrid Runtime |
|---|---|---|---|
| Context | Parent dispatches bounded tasks and collects summaries | Caller reconstructs purpose, inputs and candidate identity for each session | Native delegation inside one loop, explicit handoff at verification |
| Delegation overhead | Built-in thread management | Caller coordinates starts, waits and results | Coordination cost concentrated at loop boundary |
| Permissions | Shared parent policy with supported capability reductions | Potentially distinct session policies; effective access depends on launch environment | Distinct policy possible for external check only |
| Complexity | Fewest external moving parts | Requires lifecycle, correlation and controlled workspaces | Requires both paths and an unambiguous boundary |
| Recovery | Parent can revisit a thread; shared edits may survive failure | Retry needs durable inputs and a fresh assessment of partial effects | Retry external check against identified candidate; account for inner-loop residue |
| Independence | A second opinion under common policy | Depends on ownership of verifier, inputs and result channel | Can separate evidence production if the external boundary is controlled |
| Expected cost | Parallel work consumes extra tokens | Additional startups and duplicated context | Additional cost for candidates crossing the boundary |
| Unverified prerequisites | Client behavior, effective tool access and recovery | Policy provenance, OS identity, workspace access and result authenticity | All external prerequisites plus reliable handoff between loops |

No timing, cost or isolation measurement was made. A useful future discriminator is whether a reviewer must be technically unable to alter a candidate. A reviewer instruction alone cannot meet that requirement.

## RP-02 — Public engineering workflow

P-01 through P-03 support a distinction between selecting a playbook, following an engineering procedure and performing a mechanical operation. The source-level inventory in CAPABILITY_INVENTORY.md classifies each capability. The bug-fix playbook gives the lead responsibility for obtaining an observable failure, directing investigation and checking the change on the original surface. The evidence helper can append a row even if the cited evidence is weak. A later architecture should preserve that distinction when presenting results for acceptance. No supplied transcript supports presentation-derived Dune claims. All such claims remain NOT VERIFIED.

## RP-03 — Verification Skills and method selection

B1 and ADR-003–005 establish one logical library and Launch → Doctor → Drive → Evidence → Cleanup. INFERRED recommendation V-01 for Phase 08: define prerequisites inside Launch, before any consequential operation. Confirm applicable task authorization, target identity, resource bounds, workspace and recovery provisions before allocating or mutating resources. If a prerequisite cannot be established, stop before the relevant operation. Doctor then diagnoses what actually started, such as readiness or a mismatched endpoint. It cannot retroactively authorize startup. On partial launch record which resources actually exist and attempt only authorized cleanup. If cleanup fails, make the residual state visible for recovery.

The Feature Contract identifies the behavior or invariant. A Verification Method explains how an observation bears on that invariant. A Verification Skill packages the procedure and its lifecycle. Helper Scripts perform mechanical steps. A Tool Binding connects a method to an available tool and supported inputs. The Resource Manifest describes what the skill needs, the Evidence Schema describes the expected record, Recovery Policy addresses partial effects and Version Identity identifies the procedure. Evidence records what happened to a specific candidate. Acceptance Policy determines what evidence is sufficient and who may act on it. One passing check can meet a narrow obligation while leaving the broader feature unassessed.

### Method-to-tool candidates

All named tools below are conceptual candidates, with no installation, dependency selection or execution. Direct source support concerns the same-surface method in P3 and record formatting in P5. Neither source verifies these tool bindings. Examples for the two projects are hypothetical. The order sets development priority. A task selects relevant families through its contract.

| Family | Verification method | Candidate tools | Applicable project | Expected evidence | Limitations |
|---|---|---|---|---|---|
| Architecture | Check allowed dependency direction | AST traversal or dependency graph checker | Both | Revision, boundary rule, violating edge and source location | Dynamic imports can escape a static graph |
| Static | Check types or lint changed code | Type checker or linter matched to project language | Both | Tool version, config, diagnostics and analyzed files | Passing analysis says little about live data |
| Behavioral | Exercise a feature through its user-visible interface | Test client, browser harness or pytest | RetailPOS checkout, DSS inference entry point | Stimulus, expected and actual response and fixture identity | A mock may omit the failure surface |
| Data | Reconcile totals or validate schema and invariants | Fixture validator, dataframe assertions or relational checks | RetailPOS transaction totals, DSS dataset contracts | Dataset version, violated invariant and aggregate counts | Sampling misses rare errors; evidence must avoid private rows |
| Concurrency | Exercise controlled interleavings | Barrier-driven integration harness | RetailPOS concurrent updates, DSS parallel ingestion | Operation schedule, final state and invariant result | Observed schedules cover only part of the state space |
| Regression | Replay accepted examples on a frozen candidate | Versioned fixture suite and diff utility | Both | Accepted expectation, candidate outputs and explained differences | Old expectations may omit a new requirement |
| Formal | Check an explicit property over a bounded model | Model checker or SMT solver | Both where a tractable model exists | Property, assumptions, bound and counterexample or result | A model result does not prove implementation correspondence |
| Performance | Compare controlled repeated workloads | Benchmark harness and profiler | RetailPOS service latency, DSS batch throughput | Workload identity, environment, distribution and baseline | Noise, caching and workload drift can dominate a difference |

A single test harness may supply behavioral, data and regression evidence for the same candidate. Each claim still needs its own expectation and limitation. Eight families do not justify eight runners or a final directory choice. ADR-021 remains open.

## RP-04 — Project-local adapters and independent verifier ownership

INFERRED comparison V-02. ADR-006 assigns the implementation of a project adapter to that project's repository. ADR-013 leaves the verifier's version and independence open. Those decisions concern different things. The same repository can hold an engineer's proposed changes and an accepted test suite. The important questions are who can designate an authoritative revision, which inputs the run will actually use, and who can accept its result. Merely recording the checkout revision answers only the first part of provenance.

| Alternative | Who changes and approves checks? | Authoritative input and new-feature handling | Independence limit |
|---|---|---|---|
| Candidate-based | Engineer can propose product, adapter and test edits together. A separate owner would need to approve any changed requirement. | Candidate tests can explain intended behavior immediately. Report them as advisory while their expectations lack independent approval. | Engineer can change both implementation and evaluator. A green candidate run alone cannot establish preservation of an accepted obligation. |
| Accepted-base | Engineer may propose changes for a later base. An authorized project owner designates the accepted verifier revision. | Use explicitly selected base checks for existing requirements. New candidate tests remain supplementary pending requirement review. | Old checks may be incompatible with a deliberate interface change or silent on new behavior. A fixed revision leaves the invocation environment unresolved. |
| Independently versioned protected verifier | Product engineers propose additions. A designated verifier owner controls approval, publication and version selection independently of product revisions. | Use the approved verifier version and requirement version for acceptance. Independently approve new checks or explicitly record the coverage gap. | Requires real controls over the verifier, execution inputs and evidence destination. An independent version label proves none of these. |
| Hybrid | Engineer proposes local tests while an independent owner approves the protected acceptance strand. | Execute accepted regression obligations and label new candidate checks separately. Promotion changes the authoritative version only after review. | Higher coordination cost and possible disagreement. Combining both result sets into one pass obscures which requirements were independently checked. |

### Candidate influence and evidence boundaries

An accepted-base runner may discover candidate-provided tests instead of the intended suite. Imports can resolve to candidate modules with the same names as verifier helpers. Configuration can change which cases are skipped, while dependency resolution can select different implementations. Environment variables can select another target or feature mode. Execution hooks can alter setup and teardown before a check observes the product. These are reasons to examine the *effective* evaluation inputs in a later authorized design. None of these paths was exercised. Any one of them can invalidate a claim of independence even when the verifier source is correctly identified.

A future evidence submission could bind the candidate identity, verifier identity, approved requirement version, adapter and tool versions, selected checks and execution context to one run. A missing identity, skipped check, failed prerequisite or failed cleanup should remain visible. The submitter should identify whether observations came from candidate-selected tests or independently selected checks. A result can support engineering diagnosis without qualifying for external acceptance. An unmet requirement cannot disappear because the candidate supplies an easier replacement test.

Product Development would own feature implementation, project knowledge and proposed checks. Control Plane Development would own policy evaluation, verification request authorization and acceptance-record handling under separate change authority. Changing a product to pass a feature check and changing the rules for accepting product changes require different review decisions. Authority for either remains with the Human Owner under the current task. The possible evidence fields above are discussion inputs for Phases 05–06, not a draft Shared Contract.

## RP-05 — Minimal architecture

INFERRED, M-01. Native selection plus a small set of project conventions could answer an initial question: given a known feature and task, can an engineer find an applicable skill and explain its coverage? A custom registry earns its cost only if a concrete need such as version selection, compatibility checks or reproducible resolution cannot be met through native metadata and reviewed project documents. The same distinction applies to workflows. A playbook helps choose a method under uncertainty. Checking required input identities, recording an outcome after failure and ensuring cleanup is attempted are mechanical responsibilities. Prose alone leaves these outcomes dependent on the agent's interpretation. A general workflow engine would add scheduling, state and recovery obligations before their necessity is demonstrated.

### Proposed Minimal Vertical Slice

Consider a simulated RetailPOS receipt calculation using invented fixtures. One engineering task asks for the receipt total to agree with the sum of line amounts under a stated rounding rule. A single bug-fix playbook guides one simulated agent through an engineering skill for locating a discrepancy and a second skill for preparing a candidate. A single Feature Contract states the rounding rule and its observable result. One Verification Skill uses a behavioral method bound to a fixture comparator through one simulated project adapter. Submit one candidate identity and one evidence record carrying the input, expected total, observed total, method and effective requirement version. A reviewer should be able to determine which rounding cases were actually covered. No product repository, database or real receipt is needed.

For discussion, compare a successful submission to an incomplete one where the fixture comparator could not start. If the second can be mistaken for a pass, the design has exposed a missing distinction before building a scheduler or a library of runners. An early paper walkthrough could discover unnecessary interfaces. Developing a slice would still require separate authorization and a roadmap decision if its timing changed. An invented fixture cannot establish compatibility with live RetailPOS or a future DSS Data & ML adapter.

### Proposed Zone 1 Stub

A simulated offline interface could return canned authorization outcomes and accept or reject a simulated submission. A denial, missing candidate identity or unknown requirement version would let a reviewer trace the proposed handoff. Stub outputs would carry simulation provenance throughout the example. The stub provides no actual permission enforcement, trusted Control Plane, production integration or security acceptance. Its value depends on whether it makes a disputed boundary observable. If a written example answers the same question, the additional component can wait.

ADR-014–021 remain open. In particular, one logical Verification Skill Library leaves room for several physical layouts and for one tool to support several families. The reuse matrix records alternatives for discussion without moving the roadmap.
