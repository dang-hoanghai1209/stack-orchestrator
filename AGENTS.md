# Agent instructions

## Project purpose and authoritative references

Research and develop a feature-aware skill selection and project-specific verification foundation for the General AI Orchestrator. Read the applicable task specification together with:

- [ROADMAP](docs/ROADMAP.md)
- [ARCHITECTURE_VISION](docs/ARCHITECTURE_VISION.md)
- [ARCHITECTURE_DECISIONS](docs/ARCHITECTURE_DECISIONS.md)
- [PROJECT_STATUS](docs/PROJECT_STATUS.md)
- [Human Gate A acceptance](docs/research/phase-01-02/GATE_A_HUMAN_ACCEPTANCE.md)
- The applicable accepted reconstruction, component-boundary and independent-review records under `docs/research/phase-01-02/`

These documents communicate requirements and decisions. Markdown instructions do not technically enforce permissions or isolation.

## Task authorization

Work only within the current Human-authorized task. Roadmap V0.3.1 defines planning sequence and grants no blanket implementation authority. Keep work bounded, stop at Human Gates, report incomplete work and blockers, and obtain a new grant before advancing or remediating outside scope. Do not automatically repair, restore, reset or continue from an interrupted task.

## Accepted architectural constraints

Preserve the accepted five-zone model. Zone 0 is Human Authority. Zone 1 is the future Control Plane. Zone 2 is Intelligent Execution. Zone 3 is Engineering & Verification. Zone 4 is Protected Assets.

Preserve the five logical responsibility groups. C1 is Supervisor, C2 is Engineering Skills and Playbooks, C3 is Project Engineering Context, C4 is one logical Verification Skill Library and C5 is the Project-local Adapter. These groupings do not authorize deployable services, packages, agents, runtime isolation, OS identities or implemented security enforcement.

Keep project requirements, feature knowledge, domain invariants, product code, adapters, fixtures and domain-specific tools in the owning project. Evaluate native capabilities first, while distinguishing native reuse, configuration or guidance and new GAO-specific work. Draft Shared Contracts in Phase 05 and finalize them with Shared Interface Approval in Phase 06.

## Authority and evidence

Execution Trust and Engineering Trust remain separate objectives. An Engineer cannot accept its own candidate. A candidate cannot select its own authoritative acceptance policy. Independent verifier selection must remain outside candidate-producer authority. Keep authorized, selected and actual verification inputs distinguishable, including fixtures and bindings. Advisory evidence is not authoritative evidence. Missing observation or missing proof cannot establish the corresponding claim. Candidate changes require appropriate evidence-impact and equivalence review. Integration requires separate authorization.

H is the Human Owner. P is the project requirement owner. V controls authoritative verifier selection and permitted effective inputs. An authorized executor records actual inputs, target, observations, gaps and outcomes. X controls admissibility and acceptance and is currently fulfilled by H. K controls resource recovery within the applicable grant. These are accepted conceptual boundaries, not demonstrated technical enforcement.

## Carry-forward obligations

Subsequent task specifications must identify applicable T-01?T-06 obligations from the accepted Gate A record. Preserve their unresolved status and assigned phases. Do not turn a referenced obligation into an implemented control or final decision.

## Repository and Git boundaries

`stack-orchestrator` owns General Orchestrator work. RetailPOS and DSS are separate repositories. Adapter ownership grants no write permission. Do not access or modify either project without applicable authorization. Do not access credentials, tokens, private keys or unrelated sensitive data.

Staging, committing, pushing, merging, resetting, switching branches and changing Git configuration require explicit current-task authorization. Do not perform those mutations when a task does not grant them.

## Checkpoints and reporting

Preserve applicable recovery checkpoints, identify exact incomplete work and blockers, and resume only with authorization. Classify evidence as VERIFIED, INFERRED or NOT VERIFIED and identify whether it comes from source inspection or runtime execution. Never report an unexecuted test as passed. Research checkpoints are recovery records and are not automatically authenticated execution audits.
