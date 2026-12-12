# Source registry

Research date 2026-12-11. VERIFIED means the stated source was inspected. INFERRED identifies analysis. NOT VERIFIED includes missing material and runtime behavior that was never exercised. The baseline at faeac8a7b2fb6307104c826cca6e8134d76b09a9 supplies requirements, not evidence of implementation.

| ID | Requested source | Scope and limitations |
|---|---|---|
| N1 | [Codex Subagents](https://developers.openai.com/codex/subagents) | Official living documentation, especially “Approvals and sandbox controls” and “Custom agents”. UNPINNED. |
| N2 | [Codex Skills](https://developers.openai.com/codex/skills) | Official living documentation on discovery, invocation and packaging. UNPINNED. |
| N3 | [Non-interactive mode](https://developers.openai.com/codex/noninteractive) | Official living documentation on exec, permissions and output. UNPINNED. |

The web reader reported automatic redirects from these approved entry points to OpenAI's ChatGPT Learn documentation. No local data was submitted. No commands shown by these sources were executed.

## Public pstack sources

Repository cursor/plugins. Retrieved 2026-12-11. The [main ref patch](https://github.com/cursor/plugins/commit/main.patch) identified repository commit dd23534cf94bc5f9f3483e597692ec8d1f65cf39 in its patch envelope. The [pstack directory](https://github.com/cursor/plugins/tree/main/pstack) also displayed branch main. The branch and commit API endpoints were inaccessible. Four raw commit-pinned retrievals (P1–P4) failed. The following files were actually read at main, so all five content observations are UNPINNED. The ref observation does not bind cached branch reads to that commit.

- P1. [pstack/README.md](https://raw.githubusercontent.com/cursor/plugins/main/pstack/README.md)
- P2. [pstack/skills/poteto-mode/SKILL.md](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/poteto-mode/SKILL.md)
- P3. [pstack/skills/poteto-mode/playbooks/bug-fix.md](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/poteto-mode/playbooks/bug-fix.md)
- P4. [pstack/skills/show-me-your-work/SKILL.md](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/show-me-your-work/SKILL.md)
- P5. [pstack/skills/show-me-your-work/scripts/log.sh](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/show-me-your-work/scripts/log.sh)

Dune presentation lead, “All Code Is Slop (Except Mine)”: NOT VERIFIED. No Human-supplied transcript was available. No video retrieval or inference about Dune infrastructure was used.

## Local baseline and claim locations

B1 — repository documentation, inspected 2026-12-11 at the baseline commit above (pinned baseline). README.md defines domains, AGENTS.md authority, docs/ROADMAP.md phase order, docs/ARCHITECTURE_VISION.md lifecycle and loops, docs/ARCHITECTURE_DECISIONS.md accepted and open directions, docs/PROJECT_STATUS.md the initialization checkpoint. The seventh file, .gitignore, was inspected for repository context. These sources establish approved planning constraints. They do not establish a running verifier. R1 — local repository observation, same date and commit, records preflight in CHECKPOINT.md. No user configuration, local CLI, RetailPOS or DSS source was inspected.

| Claim ID | Classification and source location | Revision and limit |
|---|---|---|
| N-01 | VERIFIED documentation, N1, Approvals and sandbox controls | Living page. Inheritance applies to current parent-turn settings in local Codex. Actual runtime NOT VERIFIED. |
| N-02 | VERIFIED documentation, N1, Custom agents and Choosing models and reasoning | Living page. Role and model settings and supported capability reductions; enabled local configuration unknown. |
| N-03 | VERIFIED documentation, N2, How ChatGPT and Codex use skills | Living page. Discovery and optional resources; coverage and permission enforcement untested. |
| N-04 | VERIFIED documentation, N3, Permissions and safety and Make output machine-readable | Living page. Describes non-interactive execution; no session launched. |
| P-01 | VERIFIED public prose, P1 usage and P2 triggers | main UNPINNED. Routing instructions; no routing accuracy measurement. |
| P-02 | VERIFIED public prose, P3 numbered procedure | main UNPINNED. Delegation and same-surface verification; no actual reproduction. |
| P-03 | VERIFIED public prose P4 and public implementation P5, row formatting and append | main UNPINNED. Helper code inspected only; result authenticity unknown. |
| V-01 | INFERRED from B1, architecture vision and ADR-003–005 | Baseline commit. RP-03 methods and bindings are candidates. |
| V-02 | INFERRED from B1, ADR-013 and ADR-020 | Baseline commit. RP-04 trust comparisons are conditional. |
| M-01 | INFERRED from N-01–04, P-01–03 and B1, ADR-014–021 | Sources as above. RP-05 proposals require Human review. |
