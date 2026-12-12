# Capability inventory

## RP-02 — Public pstack engineering architecture

Status applies to the artifact in the source registry. An instruction can be inspected without demonstrating successful execution. A host capability referenced in a playbook can remain unavailable in another host.

| Capability | Evidence class and source | Implication for Zone 2 or Zone 3 |
|---|---|---|
| Coordinator | VERIFIED prose, P1–P2. poteto-mode is an actual named skill. | A main agent can consult workflow guidance. A custom coordinator process is not established. |
| Skill discovery | VERIFIED prose, P1–P2. The entry skill points to bundled leaf procedures, and the README names a help skill. | Distinguish finding a procedure from checking its prerequisites. |
| Playbook selection | VERIFIED prose, P1–P3. Investigation and bug fixing have different entry conditions. | Route by the user's objective and available observations. |
| Decomposition | VERIFIED prose, P3 separates reproduction, investigation, change and verification. | Make the observable result of each step explicit. |
| Delegation and agent allocation | VERIFIED instructions, P2–P3. The lead retains responsibility and prepares a worker brief. Thread execution is host-provided. | Reuse the brief pattern independently of Cursor's delegation interface. |
| Model allocation | VERIFIED prose, P1 and P3 describe defaults, configuration and task-sensitive reasoning choices. | Treat model choice as a configurable decision. Private production settings are NOT VERIFIED. |
| Project-local skills | Bundled skills VERIFIED in P2. Discovery and precedence of separate project-owned skills in pstack NOT VERIFIED. | Codex packaging and pstack conventions must be evaluated independently. |
| Feature Maps | Equivalent project-wide feature-to-contract index NOT VERIFIED in inspected files. | A feature name in a prompt cannot establish coverage. |
| Verification Skills | VERIFIED prose, P2–P3 identify relevant checks and supporting skills. Equivalence to the five-stage GAO lifecycle NOT VERIFIED. | Reuse the evidence question while preserving project-owned contracts. |
| Runtime verification | VERIFIED prose, P3 calls for reproducing and checking the same observable surface. Runtime result NOT VERIFIED. | An inconclusive reproduction must remain visible in the handoff. |
| Formal verification | A model, property set, solver invocation and proof result were NOT VERIFIED in this sample. | Keep formal claims scoped to explicit assumptions and checked properties. |
| Evidence collection | VERIFIED prose and executable source, P4–P5. The shell helper formats and appends timestamped decision rows with evidence references. No execution. | Structured records aid recovery. Formatting a row cannot attest to the result it records. |
| Engineering automation | VERIFIED executable helper P5, workflow instructions P2–P4 and host dependencies described in P1. End-to-end autonomous execution NOT VERIFIED. | Separate mechanical operations from decisions about the next step. |

### Reusable unit

INFERRED. A small reusable unit is the combination of a trigger, an expected observation, a worker brief and a way to report an inconclusive result. For example, a bug reproduced only through one user-facing operation should be checked through that operation again after a proposed change. A faster unit check might help explain the mechanism while leaving the original symptom unresolved. This distinction transfers to a project-local adapter without copying the plugin's full playbook catalog, installation process, model preferences or Git workflow.

P5 illustrates a narrower role for executable code. It checks argument count, prepares an output location and normalizes fields into rows. The agent still chooses what decision to record and which artifact supports it. A future deterministic lifecycle could validate that a referenced artifact belongs to the candidate and expected run. The public helper supplies no evidence that such validation, protected storage or independent acceptance occurred. pstack offers an engineering reference, with no security-enforcement finding here.

## Cross-reference inventory

Native availability below is documented, with no local runtime observation. Pstack availability describes public source only. UNKNOWN indicates NOT VERIFIED. Reuse potential is INFERRED.

| Capability | Native availability | Pstack availability | Evidence | Reuse potential | Limitation |
|---|---|---|---|---|---|
| Skill packaging and discovery | Explicit and implicit invocation | Named entry and leaf skills | N-03, P-01 | Reuse native discovery and write project descriptions | Matching does not guarantee applicability |
| Workflow routing | Model can select a matching skill | Explicit scenario playbooks | N-03, P-01 | Keep task-specific branching in prose initially | Neither source establishes deterministic completion |
| Coordination and decomposition | Parent dispatch and result collection | Lead retains reproduction and review duties | N-02, P-02 | Delegate bounded questions with explicit return conditions | Shared resources can couple otherwise independent tasks |
| Model and reasoning selection | Custom agent settings and defaults | Playbook guidance and configurable model choices | N-02, P1, P3 | Select effort in proportion to ambiguity | Neither deployment's actual model policy was observed |
| Context packaging | Scoped tasks and result summaries | Worker brief refers to relevant instructions | N1, P2 | Pass goal, bounds, candidate and expected evidence | Transmitting context can reproduce sensitive data if poorly scoped |
| Permission granularity | Inherited policy and supported capability reductions | Enforcing policy UNKNOWN | N-01, N-02 | Reuse runtime restrictions where documented | A named reviewer is not an independent identity |
| Non-interactive interface | exec and structured events | Equivalent portable scheduler UNKNOWN | N-04 | Investigate explicit session handoffs | Execution and recovery untested |
| Feature Map and Feature Contract | Native GAO semantics UNKNOWN | GAO-equivalent semantics UNKNOWN | B1, P1–P3 | Keep feature requirements project-owned | Feature coverage requires domain review |
| Verification procedure and evidence | Skills can package resources and scripts | Behavioral procedure and log helper | N-03, P-02, P-03 | Separate observation from acceptance | Helper records claims; it does not verify them |
| Protected independent acceptance | UNKNOWN | UNKNOWN | B1, V-02 | Evaluate verifier ownership separately | No tested boundary or accepted control-plane design |
