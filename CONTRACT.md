# Attendance consumer contract

> **In short:** one typed TypeScript service, with optional Nuxt HTTP routes and screens, that records who was expected at an activity, who was present and which findings are verified.

| Item | Status |
|---|---|
| Contract | `1.0.0-target`: a target contract stating intended public behaviour |
| Implementation | None: no package code exists |
| Release | None |
| Verification | None: no behaviour has been verified |
| Capability compatibility | `AttendanceService` 1 (declared, not yet provided) |
| Accountless (guest) mode | Specified, but it cannot be activated until the gaps in [Open reconciliation](#open-reconciliation) are closed |

Everything a consumer needs is in this document: how to compose the capability, what to supply, what it guarantees, how it fails and what a test double must reproduce. The words *must*, *never* and *only* are requirements on an implementation or, where stated, on a consumer.

## Contents

[Purpose](#purpose-and-boundaries) · [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Rules](#rules-and-lifecycle) · [Errors](#errors) · [Events](#events) · [Provided to others](#provided-to-other-artefacts) · [Test doubles](#test-doubles) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [You will hit this](#you-will-hit-this)

## Purpose and boundaries

Attendance owns, for one activity or occurrence: registers, participant associations, non-binding registration, invitations, responses, expected rosters, presence observations, evidence references, coverage, findings, disputes, corrections and authorised disclosure. It works without Events, Booking or Enrolment.

It does **not** own, and never decides: identity or membership; contact details; guest credentials or sessions; roles and grants; an activity's schedule, venue or cancellation; reservations, capacity or payment; admission to a course; competence or completion; shifts, worked time or pay; physical access or safety occupancy; policy, legal applicability or approval procedures; message delivery, external connectors, independent evidence custody, diagnostics storage or cross-owner reports.

- A participant record is neither a reservation nor proof of admission. A booking for four unnamed people never becomes four participants.
- Other artefacts may embed Attendance views but must not keep a second editable roster, and cannot alter Attendance records.
- An event or finding published by Attendance is information, never a command or a permission.

## Install

| Entry | Holds |
|---|---|
| `@nuxt-layers/attendance` | `createAttendance`, `migrateAttendance`, all public types, `attendanceErrorCatalogue`, `attendanceSettingDeclarations`, `attendancePermissions`. Framework independent |
| `@nuxt-layers/attendance/nuxt` | Optional Nuxt layer: HTTP routes, screens, components, help and message resources |
| `@nuxt-layers/attendance/nuxt/server` | `provideAttendance`, the Nuxt composition call |
| `@nuxt-layers/attendance/testing` | Test substitutes for host ports; refused outside tests |

Nothing else is importable. Never import source files or read the `attendance` database schema.

```bash
pnpm add github:nuxt-layers/attendance
```

Framework-independent composition:

```ts
import { createAttendance, migrateAttendance } from '@nuxt-layers/attendance'

await migrateAttendance({ pool: migrationPool })            // migration role, before start
const attendance = createAttendance({
  installationId, pool,                                      // runtime role
  clock, timeAssurance, newId, cryptography,
  decide, standing, activitySource, configuration, policy,
  audit, diagnostics, privacy,
})
const readiness = await attendance.ready()
```

Nuxt composition:

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/ui', '@nuxt-layers/attendance/nuxt'] })
// server/plugins/attendance.ts
import { provideAttendance } from '@nuxt-layers/attendance/nuxt/server'
export default defineNitroPlugin(() => provideAttendance({ ...hostPorts, resolveCaller }))
```

`createAttendance` performs no input or output until `ready()` or an operation is called. Capability-specific composition must stay within 50 lines of host code.

```ts
interface Attendance {
  ready(): Promise<Readiness>
  operations: AttendanceOperations                  // one member per operation-table row
  tasks: readonly AttendanceTask[]
  relay(publish: (event: AttendanceEvent, signal?: AbortSignal) => Promise<{ accepted: boolean }>,
        options?: { limit?: number; signal?: AbortSignal }): Promise<{ published: number; remaining: number }>
  close(): Promise<void>                            // stop admission, drain for at most 30 s, release
}
interface Readiness {
  state: 'ready' | 'degraded' | 'unavailable'
  features: readonly { name: Feature; state: 'ready' | 'degraded' | 'unavailable' | 'disabled'; lastSuccessAt?: Instant }[]
  oldestPendingSeconds: number
}
type Feature = 'core' | 'controlled-entry' | 'guest' | 'provider' | 'delivery' | 'presentation' | 'maintenance' | 'events'
interface AttendanceTask { name: string; everySeconds: number; run(occurrence: Occurrence): Promise<TaskReport> }
interface Occurrence { occurrenceId: string; scheduledFor: Instant; signal?: AbortSignal }
interface TaskReport { processed: number; held: number; failed: number; remaining: number }
```

`ready()` reports `unavailable`, and operations refuse, when the schema is incompatible or a required control is absent. There is no in-memory fallback store.

## Settings

Attendance reads no environment variables and holds no secrets. Settings are declared in `attendanceSettingDeclarations` (owner `attendance`, version 1, visibility `server`) and read through the `configuration` port. Scopes are installation (`platform`) and tenant; a tenant may only narrow an installation value. Groups and participants cannot override. A missing or invalid value refuses the affected operation; a default applies only when the configuration provider resolves it.

| Key | Default | Range and effect |
|---|---|---|
| `attendance.page-limit` | 100 | 1–100; largest and default page size |
| `attendance.export-row-limit` | 10000 | 1–10000 |
| `attendance.import-row-limit` | 1000 | 1–1000 |
| `attendance.request-body-bytes` | 1048576 | 1024–1048576 |
| `attendance.cursor-ttl-seconds` | 900 | 60–900; cursors also end on any scope change |
| `attendance.export-ttl-seconds` | 86400 | 60–86400, and never beyond policy; shortening applies at once |
| `attendance.aggregate-minimum` | 5 | 5–100; a higher governed minimum wins |
| `attendance.capture-rate-per-minute` | 120 | 1–120 per actor and register |
| `attendance.concurrent-jobs-per-tenant` | 2 | 1–2; lowering drains running work |
| `attendance.maintenance-batch` | 100 | 1–100 |
| `attendance.maintenance-interval-seconds` | 300 | 60–300; installation only |
| `attendance.command-receipt-days` | 7 | 1–7; approved retention must allow it |
| `attendance.guest-mode-enabled` | `false` | Needs `guestAccess`, approved policy and compatible access control |
| `attendance.provider-mode-enabled` | `false` | Needs `providerTrust` |
| `attendance.delivery-enabled` | `false` | Needs `notifications` |
| `attendance.presentation-enabled` | `false` | Needs the Nuxt layer, UI and Theme Manager |

Changes apply to the next request or job. Turning a mode off revokes future access or dispatch for that mode; recorded history stays.

**Governed policy is not a setting.** Entry conditions, capture methods, verification, thresholds, excusal, retention and procedures come from the [policy port](#policy-port). Legal and privacy restrictions override both policy and settings.

## Host passes

Required unless marked. Ports receive only server-established values. A port that throws, exceeds its deadline or returns a malformed answer is *unknown*, and unknown never permits. Every call carries an `AbortSignal` with a deadline of at most 5 seconds.

| Option | Shape | Guarantee Attendance needs |
|---|---|---|
| `installationId` | `string` (UUID) | Stable for the life of the data |
| `pool` | `pg`-compatible pool, PostgreSQL 18, runtime role | Attendance owns schema `attendance`; `migrateAttendance` takes a separate migration-role pool |
| `clock` | `{ now(): Instant }` | Canonical UTC. No system-clock fallback |
| `timeAssurance` | `() => TimeAssurance \| Promise<TimeAssurance>` | `{ state: 'trusted' \| 'degraded' \| 'untrusted'; observedAt: Instant; uncertaintyMs: number; source: string }`. Timed writes and security decisions need `trusted`, observed at most 60 s ago, uncertainty at most 2000 ms |
| `newId` | `() => string` | Candidate canonical lower-case UUIDv7; Attendance enforces uniqueness |
| `cryptography` | `{ digest(bytes): Promise<{ profile: 'sha256-v1'; hex: string }>; seal(bytes, context: SealContext): Promise<string>; open(token, context: SealContext): Promise<Uint8Array> }` | Authenticated encryption for cursors; `open` fails on any context mismatch |
| `resolveCaller` (Nuxt only) | `(event) => Promise<Caller \| null>` | Current authenticated identity, tenant and assurance. Never built from request data |
| `decide` | [`(query: AccessQuery) => Promise<AccessDecision>`](#access-port) | Current, resource-specific authority |
| `standing` | `(q: { actorId: string; tenantId: string }) => Promise<{ status: 'active' \| 'inactive' \| 'unknown'; revision?: string }>` | Current standing of a resolved principal; not asked for guests |
| `activitySource` | [`(activity: ActivityRef) => Promise<ActivityFacts>`](#activity-source-port) | The activity owner's facts. A host may be that owner |
| `configuration` | `{ read(q: { tenantId: string; keys: string[] }): Promise<{ values: Record<string, unknown>; revisions: Record<string, string> }> }` | Effective values with provenance |
| `policy` | [`AttendancePolicyPort`](#policy-port) | Current evaluated decision |
| `audit` | `{ submit(assertion: AuditAssertion): Promise<{ status: 'accepted'; evidenceId: string; receivedAt: Instant; duplicate: boolean } \| { status: 'uncertain' \| 'rejected' }> }` | Durable custody, idempotent by `sourceEventId` |
| `diagnostics` | `{ log(entry: Diagnostic): void \| Promise<void> }` | Best effort, bounded |
| `privacy` | `{ disclosure(q: PrivacyQuery): Promise<{ decision: 'permit' \| 'restrict' \| 'deny' \| 'unknown'; omit?: string[] }>; retention(q: PrivacyQuery): Promise<{ hold: 'held' \| 'clear' \| 'unknown'; reasonRef?: string }> }` | Lawful purpose, disclosure and hold status |

```ts
type Instant = string                                  // RFC 3339 UTC with milliseconds, ...Z
interface Interval { startsAt: Instant; endsAt: Instant }   // half-open [startsAt, endsAt)
interface SealContext { installationId: string; tenantId: string; actorId: string; purpose: string; binding: string }
interface PrivacyQuery { tenantId: string; purpose: string; actorId: string;
  recordClass: RecordClass; participantId?: string; registerId?: string; fields?: string[] }
interface AuditAssertion { sourceEventId: string; type: AuditType; version: 1; targetType: string; targetId: string
  outcome: 'attempted' | 'denied' | 'authorised' | 'committed' | 'failed' | 'compensated' | 'reversed' | 'cancelled' | 'unconfirmed' | 'pending'
  occurrenceTime: Instant; observationTime: Instant; correlation?: string; sourceSequence?: number }
interface Diagnostic { event: DiagnosticEvent; severity: 'info' | 'warning' | 'error' | 'critical'; code?: string
  operation?: string; correlationId?: string; durationMs?: number; retryCount?: number; outcome?: string; scopeRef?: string }
type RecordClass = 'register' | 'participant' | 'invitation' | 'observation' | 'coverage' | 'finding'
  | 'dispute' | 'contact-link' | 'command-receipt' | 'audit-receipt' | 'export'
```

Conditional ports. Without one, the stated behaviour applies and nothing else changes.

| Option | Needed for | Shape | Without it |
|---|---|---|---|
| `sourceStanding` | Controlled entry | `(q: { activity: ActivityRef; subject: SubjectRef; at: Instant }) => Promise<{ status: 'eligible' \| 'ineligible' \| 'unknown'; sourceRevision: string; reasonCode?: string; validUntil: Instant }>` | Controlled-entry commands fail `source-unknown` |
| `workflow` | Policy-bound procedures | `(q: ProcedureQuery) => Promise<{ status: 'satisfied' \| 'refused' \| 'pending' \| 'unknown'; expiresAt?: Instant }>` | Actions needing a procedure fail `procedure-required` |
| `legal` | Where law applies | `(q: PrivacyQuery & { action: string }) => Promise<{ status: 'established' \| 'not-applicable' \| 'unknown'; permitted?: boolean; hold?: boolean; revision?: string }>` | Affected actions fail `policy-unavailable` unless policy establishes non-applicability |
| `entitlement` | Chargeable service use | `(q: { tenantId: string; action: string }) => Promise<{ decision: 'granted' \| 'refused' \| 'unknown' }>` | If policy requires entitlement, the action is refused. Guests consume no seat |
| `displayNames` | Participant labels | `(q: { viewerId: string; subjectIds: string[]; purpose: 'listing' }) => Promise<{ subjectId: string; displayName?: string }[]>` (≤200) | Views show the opaque reference; search is by exact identifier |
| `notifications` | External delivery | `{ notify(n: { recipientRef: string; template: 'invitation' \| 'reminder'; data: Record<string, string>; deduplicationKey: string }): Promise<{ status: 'accepted' \| 'failed' \| 'unknown'; deliveryRef?: string }>; status(deliveryRef: string): Promise<'accepted' \| 'delivered' \| 'failed' \| 'unknown'> }` | No delivery is claimed; assisted interaction only |
| `guestAccess` | Guest mode | `{ issue(q: { source: 'attendance'; eligibility: GuestEligibility; recipientRef: string }): Promise<{ status: 'accepted' \| 'failed' \| 'unknown' }>; revoke(q: { source: 'attendance'; eligibilityRef: string; sourceSequence: number; reason: 'withdrawn' \| 'cancelled' \| 'superseded' \| 'disabled' }): Promise<{ status: 'accepted' \| 'unknown' }> }` ([Guest access](#guest-access)) | Guest mode unavailable |
| `cache` | Acceleration of immutable public metadata | `{ get(key: string): Promise<string \| null>; set(key: string, value: string, ttlSeconds: number): Promise<void> }`; keys carry installation, artefact, version and locale; at most 24 hours | Resolved directly |
| `providerTrust` | Provider mode | `(envelope: ProviderEnvelope) => Promise<{ status: 'trusted' \| 'untrusted' \| 'unknown'; assurance?: string }>` | Local capture only |

The host also registers each entry of `tasks` with its one scheduler and drains `relay` into its message transport. Without them, expiry is still enforced on access, but maintenance and event delivery do not progress and readiness reports `degraded`.

### Access port

```ts
interface AccessQuery {
  caller: Caller
  permission: AttendancePermission                   // e.g. 'attendance.roster:read'
  resource: { type: string; id: string; tenantId: string; owningGroupId?: string;
              participantId?: string; subject?: SubjectRef }
  eligibility?: EligibilityAssertion                 // business fact, not a grant
  signal: AbortSignal
}
interface AccessDecision { decision: 'permit' | 'deny' | 'unknown'; authority?: string; revision?: string; expiresAt?: Instant }
```

`resource.type` is the part of the permission before the colon. `resource.id` is the register ID for register, roster, invitation, capture, evidence, finding, history, summary, export and import permissions; the participant ID for `own` permissions; and the scope or source identifier otherwise. `owningGroupId` is the register's owning group; for tenant-wide resources the adapter supplies the tenant's root group. Attendance asks again at commit and at disclosure.

### Activity source port

```ts
interface ActivityRef {
  owner: string; type: string; sourceId: string       // source identity; opaque
  sourceRevision: string; sourceSequence: number      // sequence orders revisions
  occurrenceId?: string
}
interface ActivityFacts {
  status: 'current' | 'cancelled' | 'unknown'
  sourceRevision: string; sourceSequence: number; validUntil: Instant
  owningGroupId: string; window?: Interval; zone?: string
  segments?: { segmentId: string; window: Interval }[]
  restrictions?: string[]; label?: string
}
```

The tenant is the caller's. A source that cannot confirm the activity is `unknown`, which is never permission.

### Policy port

```ts
interface AttendancePolicyPort { evaluate(intent: PolicyIntent): Promise<PolicyDecision> }
interface PolicyIntent {
  requestId: string; action: PolicyAction; purpose: string; effectiveAt: Instant
  scope: { tenantId: string; owningGroupId: string }
  activity: ActivityRef; registerRevision?: number; participantId?: string; participantRevision?: number
  assurance: Caller['assurance']
  facts: PolicyFacts
}
interface PolicyFacts { activityStatus: ActivityFacts['status']; participantRelationship?: 'self' | 'representative' | 'organiser' | 'service';
  sourceStanding?: 'eligible' | 'ineligible' | 'unknown'; method?: CaptureMethod; methodAssurance?: string;
  registerState?: Register['state']; targetRevision?: number }
type PolicyAction = 'register.manage' | 'register.reopen' | 'register.finalise' | 'participant.register' | 'participant.link'
  | 'participant.reconcile' | 'invitation.manage' | 'response.record' | 'capture' | 'evidence.verify' | 'finding.verify'
  | 'finding.correct' | 'dispute' | 'disclose' | 'export' | 'import' | 'disposition'
interface PolicyDecision {
  decisionId: string; authority: string
  scope: PolicyIntent['scope']; policies: { id: string; revision: string }[]
  applicability: 'applicable' | 'not-applicable' | 'unknown'
  effect: 'permit' | 'deny' | 'unknown'
  rules?: AttendancePolicyRules
  procedure: { required: boolean; reference?: string }
  effective: { from: Instant; until?: Instant }; expiresAt: Instant; provenance: string
}
interface AttendancePolicyRules {
  entry: 'open' | 'controlled'
  selfRegistration: { allowed: boolean; createsExpectation: boolean }
  walkIn: boolean
  expectationBasis: ('source-standing' | 'response' | 'invitation')[]   // first that applies wins
  responseChangeAllowed: boolean
  capture: { methods: CaptureMethod[]; selfCapture: boolean; lateClaimMs: number }
  verification: { independentVerifier: boolean; provisionalFindings: boolean;
                  automaticRule?: { ruleId: string; methods: CaptureMethod[] } }
  finding: { mode: 'point' | 'duration'; arrivalGraceMs: number; minDurationMs?: number; minProportion?: number;
             coverageThreshold: number; excusalReasons: string[] }
  disputeWindowDays?: number
  aggregateMinimum?: number
  entitlementRequired?: boolean
  retention: Partial<Record<RecordClass, { days: number; trigger: 'created' | 'finalised' | 'closed' }>>
}
```

Only `applicability: 'applicable'` with `effect: 'permit'` and an unexpired decision proceeds. `deny` fails `forbidden`; anything else fails `policy-unavailable`. Attendance records the decision and policy revisions with each consequential record. A `duration` policy must set `minDurationMs` or `minProportion`. A record class with no retention entry cannot be created.

The baseline for unrestricted presence, which the policy provider must still return explicitly, is: `entry: 'open'`, `finding.mode: 'point'`, no automatic verification, no excusal reasons. Absence always needs complete coverage.

A procedure is checked through `workflow` with:

```ts
interface ProcedureQuery { reference: string; evidenceRef: string; action: PolicyAction; tenantId: string;
  actorId: string; resource: { type: string; id: string; revision?: number }; intentDigest: string; at: Instant }
```

The evidence must cover that exact operation, actor, digest and revision, be unexpired and be unused for a different intent.

### Provider contracts and ownership

The ports are Attendance's statement of what it consumes. Where a provider publishes no matching contract, the shape is Attendance's requirement, not the provider's interface, and must be reconciled before that integration is accepted. The host writes the adapters.

| Provider | Supplies and owns | Contract position |
|---|---|---|
| Authentication | Caller identity, assurance, guest challenge and session | Published target; adapt its principal to `Caller` |
| Authorisation | Access decisions and grants | Published; see [Open reconciliation](#open-reconciliation) for guests |
| Identity | Principal standing | Published |
| Clock | Time and temporal arithmetic (package dependency) | Published; the host supplies assurance |
| Configuration | Effective settings | Published |
| Error Normalisation | Safe error projection (package dependency) | Published |
| Audit | Evidence custody | Published intake carries no actor or free text |
| Cryptographic | Digests and authenticated encryption | Target contract only |
| Profile | Display names | Published; no destination resolution |
| Message Queue | Event transport | Published; the host binds `relay` |
| UI, Theme Manager | Components and theme for screens | Published |
| Policy, Privacy, Legal Compliance, Scheduler, Logging, Workflow, Notifications, Integrations, Caching, Subscription | As named by each port | No public contract |

Activity owners such as Events, Booking or Enrolment are reached only through `activitySource`, `sourceStanding` and the `applyActivityRevision` and `applySourceStanding` operations. None is required. Nothing protected or current is ever cached.

## Client and server functions

### Calling convention

Every operation is `(call: Call, input: I) => Promise<Outcome<R>>`. Expected failures are returned, never thrown.

```ts
interface Caller {
  tenantId: string
  actorId: string                                     // principal or pseudonymous guest ID
  kind: 'person' | 'service' | 'guest'
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean;
               authenticatedAt: Instant; phishingResistantAt: Instant | null }
  sessionExpiresAt: Instant
  representing?: SubjectRef[]                         // verified representative authority
  guest?: { eligibilityRef: string; owningGroupId: string; purpose: string; resourceRef: string; permittedOperations: string[] }
}
interface Call { caller: Caller; correlationId?: string; signal?: AbortSignal }
type Outcome<T> = { ok: true; value: T } | { ok: false; error: AttendanceError }

interface Command<T> {
  requestId: string                                   // UUIDv7, chosen by the caller
  purpose: string                                     // 1–256
  expectedRevision?: number                           // 0 to create; current revision to change
  procedureEvidenceRef?: string                       // when policy binds a procedure
  body: T
}
interface Receipt<R = undefined> {
  requestId: string; correlationId: string
  outcome: 'committed' | 'accepted' | 'not_committed' | 'uncertain'
  certainty: 'certain' | 'uncertain'
  resource?: { type: string; id: string; revision: number }
  delivery: 'not-required' | 'pending' | 'accepted' | 'failed' | 'unknown'
  evidence: 'not-required' | 'pending' | 'accepted' | 'failed' | 'uncertain'
  reason?: { code: ErrorCode; messageKey: string }    // committed with a condition to review
  result?: R
}
interface Query { cursor?: string; limit?: number; asOf?: Instant;
  sort?: { by: 'effectiveAt' | 'recordedAt' | 'state' | 'id'; direction: 'asc' | 'desc' } }
interface Page<T> { items: T[]; nextCursor?: string; asOf: Instant; completeness: 'complete' | 'partial' | 'unknown'; restricted: boolean }
```

- **Authority** comes from `caller`, `decide` and current facts, never from a path or body. Server code passes the caller it resolved.
- **Request identity:** the UUIDv7 time must lie between `command-receipt-days` ago and five minutes ahead, else `invalid-input`. It bounds replay only and is never event time.
- **Idempotency:** scoped to installation, tenant, actor and operation. The same ID with the same canonical intent returns the original receipt after access is checked again; a different intent fails `request-conflict`.
- **Concurrency:** optimistic. A wrong `expectedRevision` fails `stale-revision` with the current revision if the caller may see it. There is no last-write-wins.
- **Atomicity:** state, receipt, audit intent and outbox facts commit together or not at all. Nothing spanning another owner is a distributed transaction.
- **Uncertainty:** on `uncertain`, a timeout or an abort, retry with the same ID or call `getOperationStatus`. Never use a new ID for the same intent. Aborting does not roll back committed work.
- **Queries** have no side effects other than required disclosure evidence. Default order is effective time then ID. Cursors are opaque, bound to filters, scope, purpose and snapshot, and expire (`stale-revision`). `search` matches only permitted source-authorised labels and falls back to exact identifiers. At most 366 days of history per query.

### HTTP

The Nuxt layer serves the operations under `/api/attendance/v1` with identical validation, authority and procedure rules. A command body is the JSON `Command<I>`, where `I` omits identifiers already in the path. A query uses the query string. Unknown fields, invalid enumerations, oversize values and ambiguous times are rejected. Mutations require a JSON content type and, for cookie sessions, a same-origin `Origin`. Responses are `no-store`.

| Status | Meaning |
|---|---|
| 201 | Committed creation |
| 200 | Read, committed change, or repeat of an earlier request |
| 202 | Durably accepted pending work only; poll `getOperationStatus` |
| 400, 401, 403, 404 | Invalid; unauthenticated; forbidden; absent or concealed |
| 409, 429 | Conflict; limit or rate, with `Retry-After` where known |
| 500, 503 | Unexpected failure; required dependency unavailable or outcome uncertain |

Errors are RFC 9457 `application/problem+json`: `type`, `title`, `status`, `code`, `messageKey`, `category`, `outcome`, `retry`, `correlationId` and, where safe, `field` and `currentRevision`. Read `outcome`; never infer success or failure from the status alone.

### Operations

`C<X>` means `Command<X>`; a command returns `Receipt<R>`, shown as `R`. Permissions omit the `attendance.` prefix. `r` is a register, `p` a participant and `f` a finding.

**Registers**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `createRegister` | `POST /registers` | `register:manage` | `C<RegisterFields>` → `Register` (draft) |
| `updateRegister` | `PATCH /registers/:r` | `register:manage` | `C<Partial<RegisterChanges> & { registerId }>` → `Register` |
| `transitionRegister` | `POST /registers/:r/transitions` | `register:manage` | `C<{ registerId; action: 'open' \| 'close' \| 'cancel' \| 'reopen' \| 'reactivate' \| 'finalise'; reasonCode? }>` → `Register` |
| `getRegister` | `GET /registers/:r` | `register:read` or `own:read` | `{ registerId }` → `RegisterView` |
| `listRegisters` | `GET /registers` | `register:read` or `own:read` | `Query & { state?, owner?, type?, from?, to?, search? }` → `Page<RegisterView>`; with `own:read`, only the caller's registers |

**Participants, invitations and responses**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `registerParticipant` | `POST /registers/:r/participants` | `roster:manage` | `C<{ registerId; subject?: SubjectRef; contactRef?; sourceRefs?; expectation?; reasonCode? }>` → `ParticipantView`. Needs `subject` or `contactRef` |
| `resolveParticipant` | `GET /registers/:r/participants/resolve` | `roster:read` | `{ registerId; subject?: SubjectRef; source?: { owner; externalId } }` → `ParticipantView \| { unresolved: true }` |
| `updateExpectation` | `PATCH /registers/:r/participants/:p/expectation` | `roster:manage` | `C<{ registerId; participantId; expectation; reasonCode; effectiveWindow?: Interval }>` → `RosterEntry` |
| `withdrawParticipationIntent` | `POST /registers/:r/participants/:p/withdraw` | `own:respond` or `roster:manage` | `C<{ registerId; participantId; reasonCode? }>` → `RosterEntry` |
| `registerIntent` | `POST /registers/:r/intent` | `own:respond` | `C<{ registerId; claimRef? }>` → `ParticipantView` |
| `reconcileParticipant` | `POST /registers/:r/participants/:p/reconcile` | `roster:reconcile` | `C<{ registerId; participantId; duplicateParticipantId; proofRef; reasonCode }>` → `ParticipantView` (survivor) |
| `linkParticipantAccount` | `POST /registers/:r/participants/:p/link` | `own:link` or `roster:reconcile` | `C<{ registerId; participantId; claimRef; principalId; sourceApprovalRef }>` → `ParticipantView` |
| `inviteParticipant` | `POST /registers/:r/participants/:p/invitations` | `invitation:manage` | `C<{ registerId; participantId; recipientRef; expiresAt; channel: 'assisted' \| 'notification' \| 'guest' }>` → `Invitation` |
| `revokeInvitation` | `POST /invitations/:id/revoke` | `invitation:manage` | `C<{ invitationId; reasonCode }>` → `Invitation` |
| `recordResponse` | `POST /invitations/:id/responses` | `own:respond` or `invitation:manage` | `C<{ invitationId; response: 'accepted' \| 'declined' \| 'tentative' \| 'withdrawn'; reasonCode? }>` → `Invitation` |
| `verifyParticipationEligibility` | `GET /registers/:r/participants/:p/eligibility` | `eligibility:read` or `own:read` | `{ registerId; participantId; purpose }` → `EligibilityAssertion` |
| `getParticipant` | `GET /registers/:r/participants/:p` | `roster:read` or `own:read` | `{ registerId; participantId }` → `ParticipantView` |
| `listParticipants` | `GET /registers/:r/participants` | `roster:read` | `Query & { registerId, expectation?, response?, outcome?, search? }` → `Page<ParticipantView>` |

**Observations, coverage, findings and disputes**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `recordCheckIn`, `recordCheckOut` | `POST /registers/:r/participants/:p/check-ins`, `.../check-outs` | `capture:manage` or `own:capture` | `C<CaptureInput>` → `Observation` |
| `recordObservation` | `POST /registers/:r/participants/:p/observations` | `capture:manage` or `own:capture` | `C<CaptureInput & { kind: 'point' \| 'interval' }>` → `Observation` |
| `listObservations` | `GET /registers/:r/participants/:p/observations` | `evidence:read` or `own:read` | `Query & { registerId, participantId, method?, state?, source?, from?, to? }` → `Page<Observation>` |
| `verifyObservation` | `POST /observations/:id/verification` | `evidence:verify` | `C<{ observationId; decision: 'verify' \| 'reject' \| 'dispute'; reasonCode; evidenceRefs? }>` → `Observation` |
| `recordCoverage` | `POST /registers/:r/coverage` | `evidence:verify` | `C<CoverageInput>` → `Coverage` |
| `verifyAttendance` | `POST /registers/:r/participants/:p/findings` | `finding:verify` | `C<FindingInput>` → `Finding` |
| `correctAttendance` | `POST /findings/:f/corrections`, `POST /observations/:id/corrections` | `finding:correct` | `C<CorrectionInput>` → `Finding \| Observation` (successor) |
| `disputeAttendance` | `POST /findings/:f/disputes` | `own:dispute` or `finding:correct` | `C<{ findingId; reasonCode; note?; evidenceRefs? }>` → `Dispute` |
| `resolveDispute` | `POST /disputes/:id/resolution` | `finding:correct`; `own:dispute` to withdraw | `C<{ disputeId; decision: 'start-review' \| 'accept' \| 'reject' \| 'withdraw'; reasonCode; replacement?: FindingInput }>` → `Dispute` |
| `listDisputes` | `GET /registers/:r/disputes` | `finding:correct`, or `own:dispute` for own only | `Query & { registerId, state? }` → `Page<Dispute>` |
| `getAttendance` | `GET /registers/:r/participants/:p/attendance` | `finding:read` or `own:read` | `{ registerId; participantId; segmentId?; asOf? }` → `AttendanceView` |
| `getAttendanceSummary` | `GET /registers/:r/summary` | `summary:read` | `{ registerId; segmentId?; from?; to?; method?; outcome?; asOf? }` → `Summary` |
| `getParticipationHistory` | `GET /registers/:r/participants/:p/history` | `history:read` or `own:read` | `Query & { registerId, participantId, from?, to? }` → `Page<HistoryEntry>` |

**Portability, sources, rights and operations**

| Operation | HTTP | Permission | Input → result |
|---|---|---|---|
| `exportAttendance` | `POST /registers/:r/exports` | `export:run` | `C<{ registerId; projection: 'roster' \| 'observations' \| 'findings' \| 'history'; format: 'csv' \| 'json'; filters? }>` → `Job` |
| `importRoster` | `POST /registers/:r/imports` | `roster:manage` and `import:run` | `C<{ registerId; format: 'csv' \| 'json'; content: string; mode: 'validate' \| 'apply' }>` → `Job` |
| `getOperationStatus` | `GET /operations/:id` | `operation:read` | `{ id }` (job or request ID) → `Job \| Receipt` |
| `cancelOperation` | `POST /operations/:id/cancel` | `operation:cancel` | `C<{ id }>` → `Job` |
| `applyExternalAttendanceObservation` | typed only | `provider:reconcile` | `C<ProviderEnvelope>` → `Reconciliation` |
| `reconcileProviderEvidence` | typed only | `provider:reconcile` | `C<{ reconciliationId; decision: 'apply' \| 'reject'; participantId?; reasonCode }>` → `Reconciliation` |
| `applyActivityRevision` | typed only | `source:apply` | `C<{ activity: ActivityRef; facts: ActivityFacts; effectiveAt }>` → `SourceEffect` |
| `applySourceStanding` | typed only | `source:apply` | `C<{ activity: ActivityRef; subject: SubjectRef; status: 'eligible' \| 'ineligible' \| 'withdrawn' \| 'unknown'; sourceRevision; sourceSequence; validUntil }>` → `SourceEffect` |
| `getClaimEligibility` | typed only | `claim:service` | `{ eligibilityRef }` → `EligibilityAssertion` |
| `acknowledgeClaimBinding` | typed only | `claim:service` | `C<ClaimBinding>` → `{ state: 'recorded' \| 'stale' }` |
| `applyRightsDisposition` | typed only | `privacy:manage` | `C<RightsInstruction>` → `DispositionResult` |
| `getAttendanceHealth` | `GET /health` | `operation:manage` | `{}` → `Readiness` |
| `runMaintenance` | typed only | `operation:manage` | `C<{ task: string; occurrenceId: string; batch? }>` → `TaskReport` |
| `getEffectiveSettings` | `GET /settings` | `settings:read` | `{}` → `{ values, revisions }` |
| `getPolicyFacts` | typed only | `policy:evaluate` | `{ action: PolicyAction; registerId; participantId? }` → `PolicyFacts` |

`getOperationStatus` also lets a caller read the status of its own request or job without `operation:read`, provided it still holds the permission that created it.

### Models

Identifiers are UUIDs and opaque. Every record carries installation and tenant. Mutable records have `id`, `tenantId`, `revision` (positive, increasing), `createdAt`, `updatedAt` and `actorRef`; append-only records have `id`, `tenantId`, `recordedAt`, `effectiveAt`, `actorRef` and any predecessor. `?` marks an optional field.

```ts
interface Mutable { id: string; tenantId: string; revision: number; createdAt: Instant; updatedAt: Instant; actorRef: string }
interface Appended { id: string; tenantId: string; recordedAt: Instant; effectiveAt: Instant; actorRef: string }
interface SubjectRef { kind: 'principal' | 'external'; id: string }
type Expectation = 'expected' | 'not-expected' | 'unknown'
type Response = 'none' | 'accepted' | 'declined' | 'tentative' | 'withdrawn'
type CaptureMethod = 'roll-call' | 'self' | 'observed' | 'supervisor' | 'provider'
type AttendanceOutcome = 'present' | 'late' | 'partial' | 'absent' | 'excused' | 'unknown'
type Certainty = 'provisional' | 'verified' | 'disputed' | 'unknown'

interface Register extends Mutable {
  activity: ActivityRef; owningGroupId: string
  state: 'draft' | 'open' | 'closed' | 'cancelled'
  finalisation: 'open' | 'review' | 'finalised'
  window?: Interval; zone: string                       // IANA time zone
  segments: { segmentId: string; window: Interval }[]   // ≤100, inside window
  policyRef: { id: string; revision: string }
  source: { status: 'current' | 'stale' | 'unknown'; validUntil?: Instant }
}
interface RegisterView extends Register { label?: string; counts: { expected: number; recorded: number; verified: number } | null }
interface Participant extends Mutable {
  activity: ActivityRef; subject?: SubjectRef; guestRef?: string; contactRef?: string   // subject or guestRef present
  linkState: 'unresolved' | 'resolved' | 'linked'
  state: 'active' | 'withdrawn' | 'superseded' | 'disposed'
  sourceRefs: { owner: string; externalId: string; sourceVersion: string }[]
  predecessorIds: string[]
}
interface RosterEntry extends Mutable { registerId: string; participantId: string; expectation: Expectation
  expectationSource: 'assignment' | 'source-standing' | 'response' | 'invitation' | 'self-registration' | 'walk-in'
  reasonCode?: string; effectiveWindow?: Interval; policyRevision: string }
interface Invitation extends Mutable { registerId: string; participantId: string; recipientRef: string
  issuedAt: Instant; expiresAt: Instant; state: 'issued' | 'expired' | 'revoked'
  response: Response; responseAt?: Instant
  delivery: Receipt['delivery']; deliveryRef?: string }
interface ParticipantView { participant: Participant; rosterEntry: RosterEntry; invitation?: Invitation; label?: string
  eligibility?: EligibilityAssertion['status']; finding?: { outcome: AttendanceOutcome; certainty: Certainty; stale: boolean } }
interface EligibilityAssertion { eligibilityRef: string; participantId: string; activity: ActivityRef; purpose: string
  actions: string[]; status: 'eligible' | 'ineligible' | 'unknown'; reasonCode: string
  sourceRefs: string[]; policyRevision: string; validUntil: Instant; revision: string; sequence: number }
interface Observation extends Appended {
  registerId: string; participantId: string; segmentId?: string
  kind: 'check-in' | 'check-out' | 'point' | 'interval'
  at?: Instant; interval?: Interval                     // exactly one
  claimed?: { localTime: string; zone: string; uncertaintyMs: number }
  method: CaptureMethod; attestorRef?: string
  source: { owner: string; id: string; revision: string }
  evidenceRefs: string[]                                 // ≤20
  state: 'reported' | 'observed' | 'provisional' | 'verified' | 'disputed' | 'rejected' | 'superseded'
  pairing: 'not-applicable' | 'open' | 'paired' | 'unmatched'
  predecessorId?: string; revision: number
}
interface Coverage extends Appended { registerId: string; segmentId?: string; window: Interval
  monitored: Interval[]; gaps: Interval[]; rosterComplete: boolean; method: CaptureMethod; attestorRef: string
  evidenceRefs: string[]; completeness: 'complete' | 'partial' | 'unknown'; policyRevision: string; revision: number }
interface Finding extends Appended {
  registerId: string; participantId: string; segmentId?: string
  observationRefs: { id: string; revision: number }[]; coverageRef?: { id: string; revision: number }
  outcome: AttendanceOutcome; certainty: Certainty
  verifiedIntervals: Interval[]; durationMs?: number; firstArrival?: Instant; excusalReason?: string
  policyRef: { id: string; revision: string }; decisionBasis: 'reviewer' | 'rule'
  asOf: Instant; supersedes?: string
}
interface AttendanceView { finding: Finding | null; stale: boolean; disputeOpen: boolean; asOf: Instant }
interface Dispute extends Mutable { findingId: string; claimantRef: string; reasonCode: string
  note?: string                                          // ≤500; never medical or other sensitive detail
  evidenceRefs: string[]; state: 'open' | 'under-review' | 'accepted' | 'rejected' | 'withdrawn'
  resolutionReason?: string; successorFindingId?: string }
interface HistoryEntry { at: Instant; recordedAt: Instant; kind: RecordClass; id: string; revision: number
  change: string; actorRef?: string; supersedes?: string; current: boolean }
interface Job { id: string; kind: 'export' | 'import'; state: 'queued' | 'running' | 'paused' | 'retry' | 'completed' | 'failed' | 'cancelled'
  totals: number; committed: number; rejected: number; cancelled: number; unknown: number; expiresAt: Instant
  rows?: { row: number; result: 'valid' | 'committed' | 'rejected' | 'cancelled' | 'unknown'; code?: ErrorCode }[]
  content?: { mediaType: 'text/csv' | 'application/json'; data: string; scope: string; filters: string; asOf: Instant;
              sourceRevisions: string[]; completeness: Page<unknown>['completeness']; count: number; restrictions: string[] } }
interface SourceLink extends Mutable { participantId?: string; registerId: string; owner: string; externalId: string
  sourceVersion: string; purpose: string; validUntil?: Instant; state: 'active' | 'stale' | 'revoked' | 'conflict' }
interface Reconciliation extends Mutable { owner: string; externalId: string; sourceVersion: string; cursor?: string
  state: 'pending' | 'applied' | 'duplicate' | 'quarantined' | 'rejected'; conflictReason?: string; observationId?: string }
interface SourceEffect { result: 'updated' | 'duplicate' | 'stale-ignored' | 'reconciliation-needed'
  registers: number; participants: number; findingsStale: number }
interface Summary { registerId: string; asOf: Instant; calculationVersion: 1; completeness: Page<unknown>['completeness']
  expected: number | null; observed: number | null; unverified: number | null; unknown: number | null; disputed: number | null
  responses: Record<Response, number | null>
  verified: Record<Exclude<AttendanceOutcome, 'unknown'>, number | null>
  qualifiedDurationMs: number | null; coverageRatio: number | null
  attendanceRate: { numerator: number; denominator: number; value: number | null } | null
  suppressed: string[] }
```

```ts
type AttendanceOperations = {                        // one member per operation-table row, same name
  [name: string]: (call: Call, input: never) => Promise<Outcome<unknown>>   // exact input and result: see tables
}
type ErrorCode = `attendance.${string}`              // exactly the codes under Errors
type AttendancePermission = `attendance.${string}:${string}`   // exactly those under Permissions
type EventType = AttendanceEvent['type']             // exactly those under Events
type AuditType = string                              // exactly those under Accountability and diagnostics
type DiagnosticEvent = `attendance.${string}`        // exactly those under Accountability and diagnostics
```

### Inputs

```ts
interface RegisterFields { activity: ActivityRef; window?: Interval; zone: string;
  segments?: Register['segments']; policyRef: Register['policyRef'] }
type RegisterChanges = Omit<RegisterFields, 'activity'> & { activity: ActivityRef }   // new source revision only
interface CaptureInput { registerId: string; participantId: string; segmentId?: string
  at?: Instant; interval?: Interval; claimed?: Observation['claimed']
  method: CaptureMethod; attestorRef?: string; evidenceRefs?: string[] }
interface CoverageInput { registerId: string; segmentId?: string; window: Interval; monitored: Interval[]; gaps: Interval[]
  rosterComplete: boolean; method: CaptureMethod; evidenceRefs?: string[] }
interface FindingInput { registerId: string; participantId: string; segmentId?: string
  observationRefs: { id: string; revision: number }[]; coverageRef?: { id: string; revision: number }
  excusal?: { reasonClass: string }; acceptUnknown?: boolean }
type CorrectionInput = { reasonCode: string } & (
  | { findingId: string; replacement: FindingInput }
  | { observationId: string; replacement: CaptureInput })
interface ProviderEnvelope { provider: string; externalId: string; sourceVersion: string; cursor?: string
  activity: ActivityRef; externalSubjectId: string
  observation: Pick<CaptureInput, 'at' | 'interval' | 'claimed' | 'evidenceRefs'> & { kind: Observation['kind'] } }
interface ClaimBinding { claimId: string; eligibilityRef: string; assertionRevision: string; proofMethod: string
  assurance: string; issuer: string; sessionRef: string; issuedAt: Instant; expiresAt: Instant; revoked: boolean }
interface RightsInstruction { instructionRef: string; action: 'restrict' | 'lift' | 'hold' | 'release' | 'erase' | 'rectify'
  target: { participantId?: string; registerId?: string }; purpose: string; authorityRef: string }
interface DispositionResult { results: { recordClass: RecordClass; id: string; result: 'applied' | 'held' | 'refused' | 'unknown' }[];
  outstanding: string[] }
```

Text identifiers, reason codes and references are 1–128 characters of `A–Z a–z 0–9 . _ : -`, starting with a letter or digit. Free text is only the dispute note.

## Rules and lifecycle

### Registers

One register exists per tenant, source activity and occurrence.

| Action | From → to | Rules |
|---|---|---|
| `open` | draft → open | Source confirms ownership, scope and schedule. Drafts are invisible to participants |
| `close` | open → closed | Stops ordinary capture; finalisation moves to `review` |
| `cancel` | draft, open, closed → cancelled | Stops invitations and ordinary capture; observations are kept; guest access is revoked |
| `reopen` | closed → open | Reason and policy permission required; finalisation returns to `open` |
| `reactivate` | cancelled → open | Only after the source cancelled the register and then sent a newer current revision. A register cancelled by its owner stays cancelled |
| `finalise` | closed or cancelled; finalisation `review` → `finalised` | Every roster entry has a finding, which may be `unknown`; coverage is assessed; unresolved conflicts are listed as disputed |

Any other pair fails `invalid-state`. A newer source revision updates the register, marks affected expectations, eligibility and findings for review, revokes affected eligibility and keeps actual observed times. An older `sourceSequence` is ignored. Finalisation never turns uncertainty into absence and never prevents later correction.

### Participants, invitations and responses

- One current participant per resolved subject per activity. Unresolved guests may have several. Names and shared addresses never merge records.
- Reconciliation and account linking work within one activity only. They keep every predecessor identity, observation and decision, and end obsolete claims. Linking needs proof of the current claim and of the destination principal; an email match is never proof.
- One active invitation per register and recipient. Repeating a command never issues another. `expiresAt` is after issue.
- A response may change while the invitation is issued and unexpired, the register is open and policy allows. A response never guarantees admission. `withdrawn` removes future expectation and guest access, not history.
- An organiser's explicit assignment sets expectation until changed. Otherwise policy `expectationBasis` decides; if nothing applies, expectation is `unknown`.
- A walk-in, where policy allows, creates a participant and observation but no invitation, prior expectation or access.

### Eligibility

With `entry: 'open'`, the open-entry rule is the eligibility basis. With `entry: 'controlled'`, `sourceStanding` is asked at the time of decision. `ineligible` or `unknown` refuses an entry command. A recorder may still record factual presence, which asserts no permitted entry. `validUntil` never exceeds any contributing source.

### Capture

- `at` or `interval` is the caller's claim and becomes `effectiveAt`; `recordedAt` is trusted current time. Untrusted time refuses the write.
- Self capture starts `reported`; recorder, supervisor and roll-call capture start `observed`; provider evidence, offline entries (`claimed` present) and entries later than `lateClaimMs` start `provisional`.
- A check-in opens one interval. A second check-in while one is open, a check-out earlier than its check-in, or overlapping contradictory evidence is committed as `disputed` with `reason: attendance.evidence-conflict`. A check-out with no check-in is committed with pairing `unmatched`.
- An interval ending before it starts is `invalid-input`. A future time beyond five minutes is `invalid-input`.
- Isolated points and unclosed entries never imply continuous presence.
- An observation is `verified` only by an authorised reviewer or an approved policy rule. Where `independentVerifier` applies, nobody verifies their own report or attestation. Interval verification needs both credible boundaries or a qualified interval attestation.
- Coverage is `complete` only when `monitored` covers the whole window, there are no gaps and `rosterComplete` is true. Monitored and gap intervals lie inside the window and do not overlap.

### Findings

The outcome is computed; no caller supplies it. Times are elapsed UTC milliseconds. Let *W* be the planned window (segment or register), *P* the union of the referenced presence intervals clipped to *W*, and *arrival* the earliest presence instant in *W*. A zero-length window always uses point rules.

Apply the first row that matches.

| Condition | Outcome, certainty |
|---|---|
| Relevant evidence is disputed or contradictory and could change the result | Predecessor's outcome (else `unknown`), `disputed` |
| Authorised excusal with a policy reason class | `excused`; presence and duration are still recorded |
| Point mode, verified presence in *W* | `late` if grace is above zero, arrival is after start plus grace and coverage is monitored from start to arrival; otherwise `present` |
| Duration mode, *P* meets the threshold, arrival within grace | `present` |
| Duration mode, *P* meets the threshold, later arrival | `late` if coverage is monitored from start to arrival; otherwise `unknown` |
| Duration mode, *P* above zero and below the threshold | `partial` if *P* plus all unmonitored time is still below the threshold; otherwise `unknown` |
| No presence evidence, expected, *W* has ended, coverage `complete` | `absent` |
| Otherwise | `unknown` |

- The duration threshold is `minDurationMs`, or `minProportion` of *W* rounded up.
- `late` and `partial` also need the monitored share of *W* to reach `coverageThreshold`; otherwise `unknown`.
- A participant who is not expected is `present` when supported and otherwise `unknown`, never `absent`.
- Certainty is `verified` when all supporting observations and coverage are verified. If verified evidence gives only `unknown` and policy allows provisional findings, the same rules run over unrejected evidence and the certainty is `provisional`. `unknown` is never `verified`.
- A computed `unknown` fails `insufficient-evidence` unless `acceptUnknown` is true.

Worked cases: duration mode, window 10:00–11:00, threshold 45 minutes, grace 5 minutes, expected participant, complete coverage unless stated.

| Evidence | Result |
|---|---|
| Verified 10:02–11:00 | `present` |
| Verified 10:10–11:00 | `late` |
| Verified 10:00–10:30 | `partial` |
| Verified 10:00–10:30, monitored only to 10:30 | `unknown` |
| None | `absent` |
| None, partial coverage | `unknown` |
| One verified point | `unknown` |
| One verified point, point mode | `present` |
| Verified 10:00–10:40 and 10:20–10:50 | `present`, 50 minutes |
| Not expected, none | `unknown` |
| Excused, verified 10:00–10:10 | `excused`, interval kept |
| Unverified self-report only, provisional findings allowed | Result of the same rules, `provisional` |

### Corrections and disputes

- A correction appends a successor that names its predecessor, reason, actor, policy and any procedure. Originals are never edited, and two successors to one current record conflict (`stale-revision`).
- A changed source, policy or observation marks the current finding `stale`; the old finding remains valid for its stated revisions. Reassessment is explicit.
- A dispute moves `open` → `under-review` → `accepted` or `rejected`, or to `withdrawn` by its claimant. Where independence applies, the decider is not the claimant or original verifier. Acceptance may create a successor finding; it never changes another owner's outcome.

### Export, import and jobs

- Up to 100 rows complete synchronously (`Job.state: 'completed'`); more become a durable job (202). Over the row limit is `limit-exceeded`; nothing is silently truncated.
- CSV is UTF-8, RFC 4180, with any cell beginning `=`, `+`, `-`, `@`, tab or carriage return prefixed by an apostrophe.
- Import columns are `rowKey`, `subjectKind`, `subjectId`, `contactRef`, `expectation` and `reasonCode`. `validate` writes nothing. `apply` revalidates every row; each row is atomic and idempotent by request ID and `rowKey`, so the result can be partial.
- Permission is checked when a job is created, while it runs and on every retrieval. Content expires after `export-ttl-seconds`. Cancellation never rolls back committed rows.

### Summaries

The denominator is expected, eligible roster entries. `attendanceRate` is verified `present`, `late` and `partial` divided by expected entries with a verified, determinate, non-excused outcome, and `value` is `null` when that is zero. Entries are counted by identity and overlapping segment time is never added twice. For a reader without `roster:read`, any cell below the effective minimum, and any complementary cell that would reveal it, is `null` and listed in `suppressed`; a combination that cannot be made safe is refused.

### Data ownership, isolation and retention

- Attendance owns every record above, its receipts, its outbox and its evidence receipts in schema `attendance`. It holds references, not copies, of identities, contacts, evidence files and source records.
- Scope is checked before lookup. Membership, group or tenant hierarchy, installation administration and database operation confer no access. A record of another tenant is `not-found`.
- Attendance records and history are personal data. It never stores credentials, tokens, delivery addresses or free-text medical reasons, processes no biometrics and tracks no location.
- Personal data must not appear in URLs, page titles, event payloads, diagnostics or audit assertions.
- Expiry and retention are enforced on access and by maintenance. A hold or restriction blocks disposal and, as instructed, disclosure. Erasure removes personal fields and links, keeping only lawfully required residue.
- Restoring a backup must happen in an isolated authorised target and reconcile source revisions, holds, idempotency and outbox before reopening, so that no revoked claim or erased data returns. Installations never share data; there is no automatic merge or migration between them.
- Attendance stores no files and needs no object storage.

## Errors

`attendanceErrorCatalogue` is an Error Normalisation catalogue with source `attendance`. Every code is `attendance.` plus the name below, and its `messageKey` is the same string.

| Code | Category, HTTP | Meaning, outcome and next step |
|---|---|---|
| `invalid-input` | `invalid`, 400 | Invalid field, time or evidence shape. Rejected; correct it |
| `invalid-state` | `conflict`, 409 | Transition or capture not allowed. Rejected; refresh |
| `unauthenticated` | `unauthenticated`, 401 | No valid session or insufficient assurance. Sign in or step up |
| `forbidden` | `forbidden`, 403 | Permission, scope, purpose or policy denies. Obtain authority |
| `not-found` | `not_found`, 404 | Missing or concealed |
| `stale-revision` | `conflict`, 409 | Stale revision or cursor. Not committed; refresh |
| `request-conflict` | `conflict`, 409 | Request ID reused for a different intent. New ID for a new intent only |
| `ineligible` | `forbidden`, 403 | Controlled entry not permitted. Resolve at the source |
| `source-unknown` | `unavailable`, 503 | Required source unavailable or stale. Retry when restored |
| `claim-invalid` | `forbidden`, 403 | Claim expired, revoked or mismatched. Obtain new proof |
| `evidence-conflict` | `conflict`, 409 | Contradictory evidence; an observation may commit as disputed. Review |
| `insufficient-evidence` | `invalid`, 400 | Evidence cannot support a determinate finding. Collect coverage |
| `policy-unavailable` | `unavailable`, 503 | Required policy or legal answer missing or invalid |
| `procedure-required` | `forbidden`, 403 | Required procedural completion missing or invalid |
| `time-untrusted` | `unavailable`, 503 | Qualified time unavailable. Restore the clock |
| `retention-restricted` | `forbidden`, 403 | Hold or disclosure restriction applies |
| `limit-exceeded` | `throttled`, 429 | Size, rate, workload or quota exceeded. Narrow or wait |
| `dependency-unavailable` | `unavailable`, 503 | Required provider not ready. Not committed, or known pending |
| `audit-unavailable` | `unavailable`, 503 | Required custody cannot be established; nothing gated is disclosed |
| `outcome-uncertain` | `unavailable`, 503 | Commit or provider result unknown. Reconcile with the same ID |
| `internal` | `internal`, 500 | Unexpected failure. Uncertain unless known to have failed |

```ts
interface AttendanceError { code: ErrorCode; category: string; messageKey: string
  outcome: 'rejected' | 'not_committed' | 'failed' | 'uncertain'; retry: 'yes' | 'no' | 'conditional'
  correlationId: string; field?: string; currentRevision?: number }
```

Errors never carry payloads, notes, stack traces, identities, provider responses or evidence that a concealed record exists.

### When a dependency fails

| Unavailable | Effect | What continues |
|---|---|---|
| Database | Everything refuses; readiness `unavailable` | Nothing |
| Clock or time assurance | Timed writes and security decisions fail `time-untrusted` | Nothing protected |
| `resolveCaller`, `decide`, `standing` | Operation refused | Nothing protected |
| `activitySource`, `sourceStanding` | Opening and controlled entry fail `source-unknown` | Factual capture on open registers |
| `policy`, `configuration`, `privacy`, required `legal` or `workflow` | Affected operations refused | Operations not needing that answer |
| `cryptography` | Commands and paged queries refused | Single-record reads |
| `audit` | Gated actions fail `audit-unavailable`; others commit with `evidence: 'pending'` | Ordinary capture |
| `diagnostics` | Counted and reported as degraded | Everything |
| Scheduler or event transport | Outbox and maintenance wait | All commands; expiry on access |
| Optional providers | As in the conditional-port table | Core capture and review |

## Events

Published only after commit, from the owner's outbox, through `relay`. Delivery is at least once and ordered per aggregate where the transport allows. Consumers must de-duplicate by `eventId`, order by `sequence` and read back on a gap. A rejected publication retries with exponential backoff and jitter up to 15 minutes; after ten permanent failures it is quarantined, kept and replayable by an operator.

```ts
interface AttendanceEvent {
  eventId: string; schemaVersion: 1; source: 'attendance'
  type: 'RegisterChanged' | 'ParticipantRegistered' | 'ParticipantLinked' | 'ExpectationChanged' | 'InvitationChanged'
    | 'ParticipationResponseChanged' | 'AttendanceObservationRecorded' | 'ObservationVerified' | 'AttendanceVerified'
    | 'AttendanceCorrected' | 'AttendanceDisputeChanged' | 'ParticipationReferenceInvalidated'
  installationId: string; tenantId: string
  aggregate: { type: 'register' | 'participant' | 'invitation' | 'observation' | 'finding' | 'dispute'; id: string; revision: number }
  sequence: number; effectiveAt: Instant; recordedAt: Instant; correlationId: string
  data: Record<string, string | number | boolean | string[] | null>
}
```

| Type | `data` |
|---|---|
| `RegisterChanged` | `state`, `finalisation`, `activityOwner`, `activityType`, `activityId` |
| `ParticipantRegistered` | `registerId`, `participantId`, `linkState` |
| `ParticipantLinked` | `participantId`, `predecessorIds` |
| `ExpectationChanged` | `registerId`, `participantId`, `expectation` |
| `InvitationChanged` | `registerId`, `participantId`, `state`, `delivery` |
| `ParticipationResponseChanged` | `registerId`, `participantId`, `response` |
| `AttendanceObservationRecorded`, `ObservationVerified` | `registerId`, `participantId`, `observationId`, `state` |
| `AttendanceVerified` | `registerId`, `participantId`, `findingId`, `outcome`, `certainty` |
| `AttendanceCorrected` | As above, plus `predecessorId` |
| `AttendanceDisputeChanged` | `findingId`, `disputeId`, `state` |
| `ParticipationReferenceInvalidated` | `participantId`, `registerId`, `reason`, `scope` |

Payloads never contain contacts, notes, credentials or raw evidence.

### Scheduled work

`tasks` holds `attendance.expire-invitations`, `attendance.invalidate-claims`, `attendance.review-due-finalisation`, `attendance.check-source-staleness`, `attendance.reconcile-audit`, `attendance.withdraw-guest-access`, `attendance.dispose-expired`, `attendance.review-retention` and `attendance.run-jobs`. Each processes at most one batch within 60 seconds, holds one lease per scope, is idempotent per occurrence and resumes from a durable cursor. No task finalises absence. Reminders go only for valid invitations, once per due occurrence.

### Accountability and diagnostics

Audit types are `register.changed`, `participant.registered`, `participant.linked`, `participant.withdrawn`, `expectation.changed`, `invitation.changed`, `claim.issued`, `claim.invalidated`, `access.denied`, `eligibility.decided`, `observation.recorded`, `observation.verified`, `coverage.attested`, `finding.verified`, `finding.corrected`, `dispute.resolved`, `provider.reconciled`, `export.disclosed`, `history.disclosed`, `rights.disposition` and `operation.intervened`. Actor, reason and policy revision stay in Attendance's records.

Corrections, account linking, rights disposition, exports and privileged history disclosure require accepted custody before disclosure or final effect, unless policy explicitly permits `pending`. All other accountable changes persist the evidence intent with the change and reconcile it by the same `sourceEventId`.

Operators should alert when `oldestPendingSeconds` exceeds 900 or readiness fails. Diagnostic labels never carry personal data.

Diagnostic events are `attendance.request-rejected`, `attendance.source-stale`, `attendance.capture-conflict`, `attendance.provider-failure`, `attendance.audit-pending`, `attendance.outbox-backlog`, `attendance.job-failed`, `attendance.recovery-required`, `attendance.integrity-failure` and `attendance.ready`.

## Guest access

Attendance supplies and withdraws guest eligibility; Authentication issues and judges the guest session and never calls Attendance (ADR-0023). The host's `guestAccess` adapter maps `issue` to Authentication's `issueGuestChallenge` and `revoke` to `revokeGuestGrant`, and registers `attendance` as a trusted guest source.

```ts
interface GuestEligibility {
  eligibilityRef: string; sourceRevision: string; sourceSequence: number   // the assertion's revision and sequence
  installationId: string; tenantId: string; owningGroupId: string
  purpose: 'attendance.participation'; resourceRef: string                 // '<registerId>:<participantId>'
  permittedOperations: readonly ('attendance.own:read' | 'attendance.own:respond' | 'attendance.own:capture' | 'attendance.own:dispute')[]
  expiresAt: Instant
}
```

- `sequence` is positive and increases with every change to the eligibility.
- **Attendance reads its own current eligibility strongly on every guest operation.** A guest session alone is never authority; if eligibility is withdrawn, expired, ineligible, superseded or cannot be established, the operation is refused.
- Guest permission reaches only Attendance's own `own` operations.
- On withdrawal, cancellation, representative change, linking or mode disablement, Attendance revokes access: it records the revocation obligation in the same commit and `attendance.withdraw-guest-access` repeats `revoke` until it is `accepted`.
- An `unknown` answer to `issue` is never reported as sent. A forwarded, replayed or expired link confers nothing.

## Provided to other artefacts

**Findings and views, for Enrolment, Training, Time & Attendance, Booking, Events and others.** Read with `getAttendance`, `getAttendanceSummary`, `listParticipants` and `getParticipationHistory` under a service caller granted the specific permission, and follow [events](#events). Consumers keep references and their own derived decisions, reassess on `AttendanceCorrected` and `ParticipationReferenceInvalidated`, and never infer presence from a missing answer. Educational participation and payable time are theirs to decide.

**Reporting and search.** The same query operations are the report source. A search contribution may use only non-personal register metadata, with source read-back. No private database read is offered.

**Policy facts.** `getPolicyFacts` returns the facts in `PolicyFacts` to a designated evaluator.

## Test doubles

`@nuxt-layers/attendance/testing` exports `createTestPorts(overrides?)`: in-memory `clock`, `timeAssurance`, `newId`, `cryptography`, `resolveCaller`, `decide` (denies unless granted), `standing`, `activitySource`, `configuration`, `policy`, `audit`, `diagnostics`, `privacy` and every conditional port, each able to fail, hang or answer unknown. It throws outside a test environment and is not real-provider acceptance.

Until a release exists, a consumer writes its own double of `operations` or of the HTTP API. It may implement only what it calls, and must:

- use these types, codes and statuses, and add none;
- deny unauthenticated, unpermitted and wrong-tenant callers, conceal with `not-found`, and demand step-up where [Permissions](#permissions) requires it;
- honour request identity, expected revision, the register table, invitation and dispute states and the finding rules;
- be able to return `outcome-uncertain`, `dependency-unavailable`, `stale-revision`, a 202 job and a suppressed summary;
- emit events with duplicate and out-of-order delivery available;
- live only in test code, never as a production fallback or an authority bypass.

## Verification and limits

Nothing here has been verified. An implementation must show, before claiming behaviour: every operation with valid, invalid, denied, stale, repeated and uncertain cases; the worked finding cases, including a daylight-saving boundary; isolation across installations, tenants and groups; atomic commit, restart, restore and outbox replay on a real database; real providers for each activated mode; a minimal host within 50 lines; and accessible screens.

| Limit | Value |
|---|---|
| Workload | 10,000 participants per register; 100 recorders on 10 registers; 50 captures per second for 10 minutes; 20 queries per second; 100,000 participants and 1 million observations |
| 95th percentile | Capture ≤ 500 ms; page ≤ 750 ms; summary ≤ 2 s; 10,000-row job ≤ 5 min, on a conforming single-installation provider without external delivery |
| Bounds | Page 100; history 366 days; body 1 MiB; export 10,000 rows; import 1,000; 100 segments; 20 evidence references; 100 active jobs per installation |

Excess work is refused before any change, with retry advice; accepted observations are never dropped. No recovery guarantee exceeds the database provider's.

### Compatibility

Versions follow semantic versioning. Removing or renaming anything, changing meaning, adding a required input or port, or adding an enumeration value or error code is a major change. Optional fields and new operations are minor. Consumers must ignore unknown response fields. A deprecation is recorded in the changelog and remains for at least one minor release before removal in a major one. A breaking HTTP change takes a new path version, and a breaking event change a new `schemaVersion`. Upgrades preserve identifiers, revisions, history and outbox.

## Permissions

Declared in `attendancePermissions`. The host registers them with its authorisation provider; Attendance assumes no role names.

| Permission (`attendance.` +) | Risk | Allows |
|---|---|---|
| `register:read`, `roster:read`, `finding:read`, `summary:read`, `eligibility:read` | medium | The named view only; no export, evidence or history |
| `register:manage`, `roster:manage`, `invitation:manage`, `capture:manage` | medium | Manage that area on an owned or delegated register |
| `own:read`, `own:respond`, `own:capture`, `own:dispute` | medium | The caller's own or represented participation only; self capture is never proof |
| `own:link` | critical | Link a claim to the caller's account |
| `evidence:read`, `evidence:verify`, `finding:verify`, `history:read` | high | Restricted evidence, verification, lineage |
| `roster:reconcile`, `finding:correct`, `export:run`, `import:run`, `privacy:manage` | critical | Duplicate and link decisions, corrections, bulk disclosure and intake, rights and holds |
| `provider:reconcile`, `source:apply`, `claim:service`, `policy:evaluate` | high | Verified services for a named source and purpose; never granted to people by default |
| `operation:read`, `operation:cancel` | medium | Own or delegated jobs |
| `operation:manage` | high | Health and maintenance; no business data |
| `settings:read` | low | Effective settings; changes go through the configuration provider |

`:read` permissions have effect `view`; the rest `change`. For `roster:reconcile`, `own:link`, `finding:correct`, `export:run`, `import:run` and `privacy:manage`, Attendance additionally requires `aal2` phishing-resistant proof no older than 600 seconds and accepted audit custody, whatever `decide` answers. Unknown or expired assurance denies.

The `own` permissions apply only where the caller is the participant's subject, a verified representative or the holder of its guest claim; a grant alone is never enough.

A guest caller may use only the `own` operations listed in its `permittedOperations`, on its own `resourceRef`.

## Screens

Optional, enabled by `attendance.presentation-enabled`. Routes are relative to the host mount and use the shared UI components and Theme Manager tokens.

| Route and component | Purpose and main actions | Needs |
|---|---|---|
| `/attendance/registers`, `AttendanceRegisters` | Find, create and open registers; counts needing review | `register:read`, `register:manage` |
| `/attendance/registers/:r`, `AttendanceRoster` | Roster, participant detail, invitations, import preview and apply, reconciliation | `roster:read`, `roster:manage`, `invitation:manage` |
| `/attendance/registers/:r/capture`, `AttendanceCapture` | Rapid roll call: one activation per routine record, position and focus kept, walk-ins, coverage | `capture:manage` |
| `/attendance/registers/:r/review`, `AttendanceReview` | Exception queue, evidence timeline, verify, correct, disputes, finalise | `evidence:read`, `finding:verify` |
| `/attendance/registers/:r/reports`, `AttendanceReports` | Coverage, counts, rate with numerator and denominator, export | `summary:read`, `export:run` |
| `/attendance/me`, `AttendanceMine` | Own invitations, responses, check-in and out, history, disputes, account link | `own:*` |
| `/attendance/operations`, `AttendanceOperations` | Readiness, pending and failed work, retry and cancel | `operation:*` |
| Embedded only, `AttendanceParticipant` | One participant's current attendance, evidence, invitations and history | As each section |

```ts
interface AttendanceScreenProps { registerId?: string; participantId?: string; basePath?: string }
interface AttendanceScreenEmits {
  navigate: [{ screen: 'registers' | 'roster' | 'capture' | 'review' | 'reports' | 'mine' | 'operations'; registerId?: string; participantId?: string }]
  committed: [Receipt<unknown>]
}
```

The components have no slots and no client composables are exported; they call the HTTP API. Embedded use has the same behaviour and checks as the route.

Every view distinguishes loading, refreshing, empty, denied, stale or partial, unavailable, failed, pending, uncertain and confirmed. Screens never show success before commit, never preselect a consequential approval and clear sensitive data on tenant, account or representative change. They meet WCAG 2.2 AA in light, dark and high-contrast modes at widths from 320 to 1920 CSS pixels, by keyboard and touch, with status never shown by colour alone.

Help contexts are `attendance.` plus `registers`, `roster`, `invitations`, `capture`, `verification`, `disputes`, `reports`, `participant`, `guest`, `operations`, `privacy`, `errors` or `integration`. Messages use the `attendance` namespace with complete `en-GB` text and these key families: `screen.<screen>.*`, `field.<field>.label|help`, `action.<operation>.label|confirm|result`, `state.<value>`, the error codes, `validation.<rule>`, `help.<topic>`, `report.<measure>.*`, `job.<state>` and `eligibility.<status>`. Parameters are bounded counts, safe field keys, permitted statuses, formatted dates, times and durations and opaque correlation only.

## Headless surface

Everything except the screens: `createAttendance`, all operations, events, tasks, the error catalogue, setting declarations and permissions. None of it needs Nuxt, a browser or the presentation settings.

## You will hit this

- **Nothing is installable yet.** Build against this document with your own test double.
- **`unknown` is normal.** It is not absence. Only complete coverage can establish absence.
- **Check-in is not attendance.** It is an observation; a finding is a separate, verified step.
- **Request IDs must be fresh UUIDv7 values** and reused only for retries of the same intent.
- **`expectedRevision: 0` creates.** Changes need the current revision.
- **Every register has one owning group**, because access decisions require it.
- **Wildcard roles still apply.** A role granting `*` also grants the medium-risk permissions above; high and critical ones need exact grants.
- **Reads can require evidence.** History and export fail if custody cannot be established.
- **Setting keys are hyphenated** (`attendance.page-limit`).

### Open reconciliation

These must be closed with their owners before the affected behaviour is accepted.

| # | Gap | Affects |
|---|---|---|
| 1 | Authorisation's published `authorise` cannot describe a guest or a participant's own record from facts | Guest mode; `own` permissions |
| 2 | Authentication publishes no caller of `acknowledgeClaimBinding`, and its challenge takes a delivery target where Attendance holds an opaque recipient reference | Guest mode |
| 3 | Policy, Privacy, Legal Compliance, Scheduler, Logging, Workflow, Notifications, Integrations, Caching and Subscription publish no contract | Their ports |
| 4 | IAM Integration publishes no caller or decision composition; hosts compose Authentication and Authorisation directly | Composition effort |
| 5 | Profile publishes no destination resolution | External delivery |

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned records. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
