# Agent instructions

## Project purpose

Research feature-aware skill selection and project-specific verification for a General AI Orchestrator.

## Authoritative project documentation

- [ROADMAP](docs/ROADMAP.md)
- [ARCHITECTURE_VISION](docs/ARCHITECTURE_VISION.md)
- [PROJECT_STATUS](docs/PROJECT_STATUS.md)
- [ARCHITECTURE_DECISIONS](docs/ARCHITECTURE_DECISIONS.md)

These documents describe requirements and decisions. Markdown instructions do not enforce technical permissions or grant execution authority.

## Task authorization

Work only within the current Human-authorized task. Roadmap approval grants no blanket implementation authority. Stop at Human Gates, report blockers and incomplete work, and await authorization before advancing.

## Architecture constraints

Focus on Zones 2 and 3. Preserve project scope and one logical Verification Skill Library. Keep adapters in their project repositories. Draft and finalize Shared Contracts in Phases 05–06. Technical Trust Verification lacks authorization.

## Repository boundaries

stack-orchestrator owns General Orchestrator work. RetailPOS and DSS are separate projects. Adapter ownership grants no write permission. Obtain explicit authorization before modifying another project.

## Evidence and claims

Use VERIFIED for directly checked claims, INFERRED for architectural interpretation and NOT VERIFIED for unchecked claims. Identify whether evidence comes from source inspection or runtime execution. Never report an unexecuted test as passed.

## Git restrictions

Staging, committing, pushing, merging, resetting, checkout and Git configuration changes require explicit current-task authorization.

## Sensitive data

Do not access or expose credentials, tokens, private keys or unrelated user data.

## Checkpoints

Preserve useful progress within task scope and identify exact remaining work. Resume interrupted tasks only with applicable authorization.
