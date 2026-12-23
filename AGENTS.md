# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Attendance owns activity-scoped registers, participant associations, invitations, responses, expected rosters, presence observations, coverage, findings, disputes, corrections and authorised disclosure. It does not own identity, contact details, guest credentials, access grants, activity schedules, reservations, enrolment, competence, worked time, physical access, policy, approval procedures, message delivery, connectors, evidence custody, diagnostics storage or cross-owner reports. A participant is neither a reservation nor proof of admission.

This repository holds a target contract and declarations. [CONTRACT.md](CONTRACT.md) opens with the status table; keep it accurate and keep lifecycle status there. Change the contract, [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [RESOURCES.md](RESOURCES.md) and other documents together. Resolve a conflict with the Attendance conceptual design (entry in RESOURCES.md) at its source, not by local reinterpretation. Items under *Open reconciliation* in the contract need their owners; do not settle them locally.

When implementing:

- keep the TypeScript core independent of Nuxt; use `app/`, `server/` and `shared/`, with screens and routes only in the optional layer, and add `help/` and `i18n/` for the native resources;
- enforce authority, request identity, expected revision, the lifecycle tables and the finding rules in the core, so that no transport bypasses them;
- own schema `attendance` and its migrations; commit state, receipt, audit intent and outbox together;
- record storage in a storage register and declare only what [infrastructure-requirements.json](infrastructure-requirements.json) requires;
- take providers only through the declared ports and dependencies; never add a store, policy engine, identity, scheduler, queue or unverified system clock of your own;
- treat every attendance record as personal data and keep it out of client bundles, logs, events, audit assertions, URLs and titles;
- use the shared UI primitives and Theme Manager tokens only;
- demonstrate the contract's verification section, including a minimal host within 50 lines, before claiming behaviour.
