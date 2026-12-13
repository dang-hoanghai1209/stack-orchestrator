# Phase 02 — Component boundaries

## 1. Logical catalog

**PROPOSED ARCHITECTURE.** IDs denote responsibilities with a reason to change or an accountable owner. Disposition applies to the grouping. C3 and C5 have a separate owner per project. A project may already possess suitable assets. The future Control Plane, Human and protected asset custodians are external boundaries. The General Orchestrator owns the general parts of C1, C2 and C4 and the generic side of the interaction with C5.

| ID | Name | Owning zone | Purpose | Responsibilities | Non-responsibilities | Native capability reused | Dependencies | Proposed disposition |
|---|---|---|---|---|---|---|---|---|
| C1 | Supervisor | 2, GAO | Turn a grant into bounded work | Interpret, resolve skills, plan, allocate, package context, correlate returns, replan, submit or stop | Requirement approval, accepting its own work | Native context, dispatch, follow-up, model/effort settings | Human grant, C2/C3 applicability and C4 feedback | REUSE |
| C2 | Engineering Skills and Playbooks | 2, GAO with project-owned guidance where applicable | Make reusable engineering choices discoverable | Maintain procedure descriptions, entry conditions, alternatives and explicit return conditions | Permission grants, verifying coverage, authoritative lifecycle decisions | Native Skills packaging and discovery | C3 feature references and C4 procedure references | CONSOLIDATE |
| C3 | Project Engineering Context | 3, each project | Define what work means in this project | Feature Map, accepted Feature Contracts, invariants, architecture constraints, engineering entry points, tool guidance and proposed changes | Independent verifier selection, execution and acceptance | Project-native requirements and engineering artifacts where available | Project owner and designated accepted revisions | BUILD LATER |
| C4 | Verification Skill Library | 3, GAO | Produce observations that bear on identified obligations | Select method, package skills, coordinate bindings/lifecycle, prepare evidence, maintain generic coverage and recovery guidance | Inventing project rules, owning external evidence custody, accepting results | Native skill packaging and tool invocation where compatible | Approved C3 references, authorized C5 or direct binding, resource owner | CONSOLIDATE |
| C5 | Project-local Adapter | 3, each project | Connect a verification method to the project's actual surface | Select compatible local driver and fixture within request, report target/version, observations, domain meaning and residue | Redefining obligations, choosing authoritative policy, deciding acceptance | Project-native drivers, libraries and tools where available | Project's C3 obligations, project environment and grant | BUILD LATER |

C1 can use a single Engineer for implementation and local checking. A QA or Reviewer assignment can add a different perspective. Independence for acceptance depends on control over selection, execution and results. Requirements, drivers and external decisions change under different authorities, which justifies retaining C3, C5 and an external acceptance boundary. C2 references the one logical C4 library rather than maintaining copies of verification procedures.

## 2. Responsibility and authority matrix

Proposed allocation under a Human grant. **H** means Human Owner. **P** means the designated project requirement owner. **V** means the verifier owner designated independently of the candidate producer. **X** means the external acceptance authority, currently H. **K** means the relevant protected asset or resource custodian. In the matrix, a change approver authorizes the named operation or changes to its governing rule. The final column identifies who can accept a candidate on that basis. Routine work can conclude without any acceptance decision.

| Operation | May request | Owns requirement | May execute with grant | May propose change | May approve change | Evaluates evidence | Accepts result |
|---|---|---|---|---|---|---|---|
| Task authorization | Requester or C1 | H | H issues bounded grant | Requester/C1 | H | H checks objective, risk, bounds | H grants task only |
| Skill/playbook selection | C1 or Engineer | GAO selection owner, P for coverage | C1 uses C2/C3 | Engineer, GAO or project maintainer | C1 within grant; owner approves changed guidance | C1 checks identity/applicability with P | C1 confirms route only |
| Candidate modification | C1 or Engineer | P | Authorized project Engineer | Engineer | Project change owner within H scope | Engineer/local QA inspect change | X at outer decision |
| Local verification | Engineer or C1 | P | Local QA/Engineer via C4/C5 | Local QA, adapter maintainer | Project owner for local bindings, GAO for generic procedure | Engineer/QA | Local finding advisory |
| Requirement modification | Engineer, QA or P | P under H policy | P records approved revision | Any affected maintainer | P within delegated scope, H for scope/risk change | P reviews rationale and coverage | H or delegated P accepts requirement only |
| Verification Skill maintenance | Local QA, V or C4 maintainer | GAO for generic procedure, P for expected behavior | GAO maintainer for C4, project maintainer for C5 | Engineer/maintainer/V | Owning maintainer for repair; P for changed obligations; V for authoritative promotion | Maintainer checks sensitivity, V assesses impact | V designates eligible verifier only |
| Authoritative verifier selection | C1 requests independent check | V under H policy, P owns obligations | V selects effective inputs | Engineer can suggest checks, V proposes selection | V independently, H resolves conflict | Independent verifier role checks effective selection | X assesses admissibility |
| Candidate freeze | Engineer or C1 | H submission policy | Engineer prepares identity, C1 submits, verifier confirms identity on receipt | Engineer may propose a new candidate | Authorized submitter freezes within grant | Independent verifier compares received inputs | Freeze establishes identity only |
| Independent execution | C1 or external authority | P and V | Independently authorized verifier role via C4/C5 | Verifier may request correction | V for verifier changes, P for obligations | Independent verifier reports actual scope | X |
| Evidence submission | Engineer or independent verifier | H evidence policy | Producer submits advisory material; verifier submits independent material to designated custody | Either can append a correlated correction | Respective producer for additions, X for admissibility | X examines authority, identity and coverage | X |
| Acceptance | C1, verifier or requester | H | X records decision | Engineer/Reviewer may challenge conclusion | X under H policy | X, advised by independent review | X only |
| Integration or merge authorization | Accepted candidate sponsor | H and asset owner | Designated integrator on separate grant; future Control Plane may authorize under delegated policy | Sponsor or K | H or explicitly delegated integration authority | K checks decision and target identity | Authorized integration owner records disposition |
| Residual resource recovery | C4, C5, Engineer or verifier | K under H limits | Named resource operator within release grant | Operator proposes cleanup/resumption | K within grant, H for wider access | K checks ownership, residue and proof survival | K closes recovery, X considers acceptance separately |

The future Control Plane could validate grants, requests, effective selections, state and custody for X. Today the Human owns the external decision. A project adapter executes only within its project's grant. A role definition, separate session, diagram or policy document provides no observed technical enforcement.

## 3. Dependency direction

```mermaid
flowchart LR
 H["Human authority"] -->|grant| S["C1 Supervisor"]
 S -->|consult| G["C2 Engineering Skills and Playbooks"]
 S -->|resolve feature| F["C3 Project Engineering Context"]
 S -->|submit frozen candidate| I["Independent verifier role"]
 I -->|approved inputs| V["C4 Verification Skill Library"]
 V -->|exercise method| A["C5 Project-local Adapter"]
 A -->|observe within grant| T["Project surface"]
 V -->|return observations| I
 I -->|submit independent evidence| X["External acceptance authority"]
 X -->|decision| H
```

**NOT RENDERER-VALIDATED.** Arrows name exchanges. Result messages can return to the requester without reversing ownership. C1 can also request local C4 checks. Only the independently authorized role can submit observations as the authoritative strand. H currently fills the X role.

- C1 consults C2 for routing. C2 can refer to skills and desired worker outcomes. It cannot start unrestricted sessions or change runtime policy. Product code never imports C1 to implement a business feature: ordinary use of the product must survive replacement of the coordinator.
- C4 maps C3 obligations to methods and requests only the capabilities of a suitable binding. C5 depends on its project's tooling and contract semantics. Generic skills cannot embed a particular receipt rule, cutoff convention or tool path: those change with the project. C3 constrains C5 independently of tool availability.
- Engineering may submit a candidate, tests and observations. The independent role obtains the effective verifier selection from V. Candidate changes to discovery or tool configuration require explicit review before authoritative use. The Engineer and C5 cannot choose the acceptance policy or write the acceptance decision.
- Access to Zone 4 requires the asset owner's grant, controlled references and a scoped execution path. Prefer references or minimized observations over copying data into worker context. A future Zone 1 may validate the request. Neither forwarding it nor receiving a result conveys downstream credentials, merge rights or evidence custody.

## 4. Conceptual exchanges

For review in Phases 05–06. These semantics describe what the receiver needs to know to act. Transport, representations and persistence remain undecided.

| Exchange and purpose | Producer → consumer | Required meaning, owner and identity | Expected outcome | Failure and recovery owner |
|---|---|---|---|---|
| Task authorization and context | H → C1, P → C1 | Current grant, project and assets, objective, allowed actions, stop point, accepted feature/requirement revision. H owns scope, P owns semantics. | C1 identifies a bounded task and success surface | C1 holds affected work and obtains a clarified grant or reference from H/P |
| Skill selection | C2 discovery and C3 context → C1 | Maintainer, selected location and revision, prerequisites, trigger, coverage and competing choices | C1 can explain why this procedure fits this task | C1 resolves ambiguity with maintainer/P or reports missing capability |
| Delegated work | C1 → worker → C1 | Grant reference, task and candidate identity, permitted resources, constraints, expected observation and return condition. C1 owns brief. | Attributable result or partial-effects report | C1 reconciles edits/resources before reassignment or scoped retry |
| Candidate submission | Engineer via C1 → independent role | Frozen content identity, base, change scope, proposed tests and local evidence, project input references. Engineer owns proposal. | Receiver binds exact candidate to request | Receiver refuses mismatch, C1 requests new freeze |
| Verification request | C1 requests, V designates → independent role | Task and candidate, P-approved requirement version, V-selected checks, verifier/binding revision, allowed effective inputs, resources and result destination | Verifier can establish applicability and authority or decline | V resolves unknown inputs, P resolves missing obligation |
| Verification result | C4/C5 under authorized role → C1 locally or independent role externally | Actual candidate, target, method, versions, stimuli, expectations, observations, five outcome dimensions and missing coverage. Executor owns factual report. | Scoped finding, counterexample or inconclusive result | Executor preserves diagnostics, routes domain ambiguity to P and residue to K |
| Evidence bundle | Engineer or independent role → X's designated custody | Correlate request, requirement, candidate, effective verifier, execution context and result. Identify provenance, advisory/independent status, omissions and retrievability. X owns admissibility policy. | X can examine each claim and retrieve proof | Submitter restores attributable proof or requests rerun; X leaves decision pending |
| Acceptance decision | X → C1, H and asset custodian as applicable | Decision authority, policy and revision, candidate and evidence references, limitations and reasons | Accept, reject or request additional work; integration separately authorized | X resolves conflicting or stale decisions, C1 replans only within grant |
| Recovery handoff | Executor/C4/C5 → K and C1 | Request, candidate and attempt identity, observed partial effects, ownership, retained proof, prior actions and remaining authority | Named operator resumes safely or escalates | K establishes ownership and obtains additional grant if required |

## 5. Independent verifier and product authority

Original REFERENCE_RESEARCH.md RP-04 and RESEARCH_SUPPLEMENT.md SP-03/05 support a proposed split for ADR-013. Product Development maintains product code, project rules, fixtures and adapters, and can propose new expectations. Control Plane Development would maintain authorization, verifier designation policy, evaluation and evidence custody under separate Human change approval. A product grant cannot change those rules. A candidate proposing changes to the Control Plane itself needs a separately authorized review against its previously accepted policy, with external decision and custody outside that candidate's control.

| Verifier ownership alternative | Suitable evidence | Consequence for acceptance |
|---|---|---|
| Candidate-based | Rapid feedback and newly proposed tests | Producer controls expectations and discovery. Keep advisory, even when reproducible. |
| Accepted-base | Existing regression obligations whose approved revision still applies | V selects compatible base checks and verifies effective inputs. Incompatibility or absent new-feature checks leaves a named gap. |
| Independently versioned protected verifier | Independently approved requirements and checks can evolve separately from product revisions | Requires a designated owner, controlled execution and protected destination. Version management and maintenance cost increase. |
| Hybrid verification | Preserve independently selected regression or new-feature checks and separately report candidate innovations | Recommended direction. Keep results attributable per obligation. A candidate pass cannot cancel an independent failure. |

For a new feature P must approve the obligation and observable surface. Engineers may propose tests and negative examples. V reviews coverage, promotes the check or selects a different approved method. An independent executor records the effective revision. Until approval and execution exist, expose the acceptance gap. P approves changed behavior. The C4 maintainer owns generic procedure changes. Project maintainers own C5 changes. V decides whether a revision is eligible for authoritative use. X evaluates proof received in external custody. None can silently discharge another owner's obligation.

| Effective path | How it changes what was evaluated | Future control/evidence needed for authoritative reliance |
|---|---|---|
| Test discovery | Candidate cases replace or suppress accepted cases | V owns intended inventory and compares actual executed and skipped cases |
| Imports | Candidate helper shadows verifier logic | Attribute resolved modules and isolate verifier dependencies |
| Configuration | Candidate selects easier thresholds or a different target | Review effective configuration against P/V-approved inputs |
| Dependency resolution | Resolver substitutes a different library or driver | Identify actual dependency set and trusted resolution source |
| Environment variables | Change feature mode, target, clock or data selection | Account for effective settings without exposing secret values |
| Execution hooks | Startup/teardown can change fixtures or reports | Control hook selection and record effective setup and effects |
| MCP | Project settings or inherited servers reach other assets | Identify server owner, advertised operations, identity and downstream reach |
| External services | Connected service identities act beyond local workspace | Custodian controls account scopes, targets and side effects |
| Result channels | Candidate can overwrite proof, spoof a summary or suppress failures | X designates custody, checks source, completeness and retrieval after cleanup |

Session shell restrictions, filesystem mounts, native tools, OS identity and service credentials all affect these paths. A pin establishes which bytes were selected. Assurance also depends on what actually ran, what it could change and who could alter the result. All controls here are future requirements and **NOT VERIFIED TECHNICALLY**.

## 6. Project-local adapter boundary

GAO owns the generic adapter interaction, lifecycle coordination, method selection by obligation, identity correlation, generic outcomes and recovery handoff. A direct generic binding suffices where the observation has no project-specific driver. Each project owns its feature knowledge, implementation, data access, fixture provenance, native tools and interpretation. C5 returns what it actually exercised, including an unreachable surface. It must expose any difference between the requested and observed target.

RetailPOS might bind a behavioral method to a transaction driver and a displayed receipt with a specified rounding rule. DSS Data & ML might bind a data method to a versioned snapshot, partition and availability history. A missing receipt view and an unavailable historical partition can both yield an inconclusive result, for different domain reasons. GAO can report the gap without deciding the receipt semantics or reconstructing a data policy. Project-local ownership conveys no authority to access either repository. W-01/W-02 in GATE_A_HANDOVER.md trace these proposed boundaries.

## 7. Boundary failures and recovery

Paper analysis. “Continue” refers to the affected operation. Separately authorized, independent work can proceed only where its inputs and resources remain valid.

| Condition | Detector and expected outcome | Authority and continuation | Recovery evidence/state | Unresolved enforcement |
|---|---|---|---|---|
| Missing task authorization | C1 finds absent, expired or out-of-scope grant | H; pause before consequential work | Objective, requested assets and missing grant | Grant authenticity, expiry and revocation |
| Ambiguous skill resolution | C1 finds duplicate names or inconsistent prerequisites | C1 and maintainer; pause selection | Candidate locations/revisions, missing applicability fact | Complete effective discovery and reproducible resolution |
| Delegated worker failure | C1 receives partial return or no completion | C1; resume only after reconciling effects | Brief, last result, edits, owned resources, uncompleted work | Reliable correlation, cancellation and retry safety |
| Candidate identity mismatch | Independent receiver compares freeze and actual inputs | V; reject request, allow new submission | Both identities and an approved freeze | Immutable handoff and effective checkout |
| Candidate-controlled verification configuration | Independent role detects unapproved effective config | V; exclude result from authoritative strand | Expected vs actual config, discovery and execution inventory | Control over all load paths |
| Verification startup failure | C4/C5 detect partial Launch or failed Doctor | Executor and K; skip Drive, record and clean up | Resource manifest, existing resources, readiness diagnostic | Attribution of partial resources |
| Verification method failure | C4 distinguishes observed violation from failed observation | P interprets requirement, V controls rerun; no pass for missing observation | Actual stimulus, mismatch or tool error, effective binding | Method sensitivity and faithful target |
| Missing evidence | Receiver or C4 fails to retrieve proof | X; defer affected acceptance | Request/run identity, expected record, retention state | Independent custody and recovery |
| Cleanup failure | C5 reports residue to C4/K | K; stop conflicting use and escalate beyond grant | Owner, target, remaining resource, release attempts, proof survival | Safe release rights and verification of disposition |
| Verifier drift | Maintainer finds stale selector, changed bound or lost coverage | P and V; hold affected claim pending review | Last approved revision, property/route difference, detection example | Change review, promotion and actual effective version |
| Unauthorized acceptance attempt | X/custodian checks actor and policy | H/X; discard purported decision, block integration | Submitted claim, missing grant, valid decision channel | Authenticated decision and independently governed merge rights |
| Changes after candidate freeze | C1 or independent receiver observes changed content or inputs | V/X; supersede request, repeat affected checks | Old/new identity, dependency impact, retained historical records | Reliable invalidation and prevention of stale acceptance |

## 8. Extension boundaries and unresolved questions

The decision proposals, §2, compare all nine possible additions against simpler alternatives. The remaining boundary questions concern how to identify native skill precedence, which effective verifier inputs V can control, how X obtains proof after cleanup and which domain observations a generic consumer can compare. Phase 03 can address selection ambiguity, 04–05 can refine routing and request/return semantics, 06 can ground them in feature obligations and 08–10 can refine checks and adapters. Any future assertion of technical independence needs separate authorization and evidence.
