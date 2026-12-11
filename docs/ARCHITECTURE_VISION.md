# Architecture vision

Conceptual research model pending technical design and acceptance. All three diagrams are conceptual and have not been renderer-validated.

## Five zones

- Zone 0 — Human Authority defines objectives, risk policy, authorization and Human acceptance.
- Zone 1 — Control Plane would validate authorization, enforce policy and dependencies, manage state, validate candidates and evidence, and authorize integration. It is unimplemented.
- Zone 2 — Intelligent AI Execution studies task understanding, skill and playbook selection, supervisor planning, agent and model allocation, context packaging, runtime interaction and engineering feedback.
- Zone 3 — Engineering and Verification studies Project Feature Maps, Feature Contracts, domain invariants, agent-friendly architecture, engineering tools, Verification Skills, Methods, Tool Bindings, the Project Verification Adapter Interface and candidate evidence.
- Zone 4 — Protected Assets would include accepted Git baselines, protected verification requirements, credentials, business databases, approvals and authoritative evidence records.

```mermaid
flowchart TD
 H[Human Authority] --> C[Control Plane]
 C --> X[Intelligent AI Execution]
 X --> V[Engineering and Verification]
 C --> P[Protected Assets]
```

## Function and trust

Functional placement establishes no security isolation. AI reasoning remains untrusted by default. Freezing a candidate establishes identity while correctness remains a separate question. Results support confidence only within the verified scope.

## Zone 2 and Zone 3 interaction

The Engineering Skill Library supplies reusable capabilities. The Playbook Library organizes them around engineering tasks. A supervisor could allocate workers and models dynamically, package feature constraints and relevant context, and reuse native Codex runtime capabilities. Responsibilities may share a runtime or component.

Zone 3 connects changes to project-owned feature knowledge and architecture constraints. Deterministic engineering checks and verification tools exercise relevant invariants. Their results inform iteration and accompany the identified candidate as evidence.

```mermaid
flowchart LR
 S[Supervisor] --> W[Worker]
 F[Feature Map and Contracts] --> W
 W --> V[Verification Skills]
 V --> S
```

## Verification Skills

Launch → Doctor → Drive → Evidence → Cleanup. A Feature Contract identifies feature obligations. Helper Scripts and a Resource Manifest describe operational support and resources. An Evidence Schema structures results. Verification Methods and Tool Bindings describe how checks run. A Recovery Policy guides recovery, and Version Identity identifies the skill revision. Partial launch or verification failure may still require cleanup. Exact operational semantics remain open.

One logical Verification Skill Library covers Architecture, Static, Behavioral, Data, Concurrency, Regression, Formal, Performance Verification. A method describes a checking technique. A skill packages a repeatable procedure. A tool performs operations and can support several families. A Feature Contract states required behavior and invariants. Evidence records candidate-specific observations. Acceptance Policy determines how evidence informs a decision. Tool dependencies remain open.

## Project adapter ownership

The General Orchestrator owns generic skills and the generic adapter interface. RetailPOS and DSS Data & ML each own their local adapter implementation, feature knowledge, domain invariants, product code and project-specific verification tooling.

```mermaid
flowchart TD
 L[Verification Skill Library] --> I[Generic Adapter Interface]
 I --> R[RetailPOS adapter]
 I --> D[DSS Data and ML adapter]
```

## Engineering loops

Inner Loop: Understand → Plan → Implement → Local Verification → Feedback.

Outer Loop: Freeze Candidate → Independent Verification Request → Evidence Bundle → External Acceptance.

Local verification supports iteration. Final acceptance requires a separate external decision.

## Open research alternatives

Runtime options include Native Supervisor–Worker, Separate Sessions and Hybrid Runtime. Separate sessions alone establish no OS-level isolation. Verifier ownership options include a candidate-based verifier, accepted-base verifier, independently versioned protected verifier and hybrid verification. A Minimal Vertical Slice could explore end-to-end interactions. A Zone 1 Stub could simulate control-plane responses without real security enforcement. All remain unselected.
