# HIAB — Technical Specification and Software Design Document (SDD)

| Document control | Value |
|---|---|
| Version | 1.0-draft |
| Date | 22 December 2026 |
| Project | HIAB — independent authorization, risk and recovery for agent-driven payments |
| Baseline | [srinadhh/HIAB main README](https://github.com/srinadhh/HIAB/blob/main/README.md), including merged [PR #3](https://github.com/srinadhh/HIAB/pull/3) and [PR #4](https://github.com/srinadhh/HIAB/pull/4); README Git blob 84516cd668e9e05d7838d5e05ecc093ed769f91a |
| Status | Proposed implementation contract; team approval required |
| Scope | Synthetic INR, synthetic identities, first-party mock rail; no live funds or bank credentials |
| Intended audience | Developers, technical leads, security reviewers and coding agents (Claude and Codex) |

> **Important:** This document specifies desired behavior. It is not evidence that any service is implemented, secure, certified, compliant or suitable for live money. All numeric thresholds are conservative, illustrative MVP configuration defaults, not endorsed real-world financial limits. Production release requires independent security assessment, an authorized provider relationship and jurisdiction-specific legal/compliance review. No existing repository files are changed by delivery of this draft.

## Contents

1. Scope, assumptions and architecture decisions
2. Security invariants and trust boundaries
3. Domain types, canonicalization and identifiers
4. Identity, account recovery and service authorization
5. Mandate, destination verification and decision engine
6. Budget accounting and concurrent reservations
7. Transaction state machine and economic effects
8. Consent and authorization-token contract
9. Dispatch, idempotency and provider integration
10. Crash recovery, emergency stop and incident handling
11. Refunds, disputes, subscriptions and notifications
12. Database schema and constraints
13. HTTP API and agent-tool contract
14. Deployment, encryption, observability and availability
15. Test specification and requirements traceability
16. Claude–Codex implementation workflow and release gates
17. Decisions requiring approval and technical references

---

## 1. Scope, assumptions and architecture decisions

### 1.1 Product boundary

HIAB accepts typed proposals from an untrusted agent, verifies their destination and quote, evaluates deterministic user-approved mandates, obtains fresh human consent where required, reserves budget, issues a transaction-bound authorization, and dispatches only through a privileged adapter. It reconciles evidence from the provider after interruptions and exposes an authenticated activity and reporting interface.

MVP scenarios:

- Synthetic recharge or one-time merchant purchase.
- Existing approved merchant, verified but unfamiliar merchant, blocked merchant and unverified destination.
- Per-transaction, daily, monthly and rolling 24-hour caps; concurrent user, agent and mandate budgets.
- Policy outcomes ALLOW, ASK and DENY. All hard controls pass before ALLOW or ASK.
- Mock direct capture and optional authorization-then-capture, cancel-before-capture, full and partial mock refund, signed events and status lookup.
- HIAB-controlled synthetic subscription renewals, amount changes, pause, cancellation and reporting.
- Human approval inbox, emergency freeze, secure activity, notifications, dispute case and manual reconciliation.
- Agent read-only purchase research and status; no actual financial advice, live credentials or bypass of controls.

Out of initial executable scope: real UPI/card/bank requests, real cardholder data, investments, split tender, FX, non-INR currency, external merchant mandates that HIAB cannot cancel, live chargebacks, high-value real transfers, automatic new payee enrollment, partial capture, cash withdrawal, or an LLM with direct rail access. External recurring mandates and disputes may be represented using synthetic status/capability fixtures but must not claim execution. AP2 interoperability is a future adapter/contract study, not conformance.

### 1.2 Architecture decisions (proposed ADRs)

| ADR | Proposed choice | Why / condition |
|---|---|---|
| ADR-001 | Modular monolith for control plane; separate signer and mock rail | Minimize distributed consistency failure modes; enforce privilege isolation where essential. |
| ADR-002 | PostgreSQL authoritative state; Redis optional wake-up/cache | Money, policy, stop, deduplication, approval, outbox and evidence never depend solely on cache. |
| ADR-003 | Transactional outbox + durable dispatch claims + provider reconciliation | No network-wide exactly-once claim. One logical effect per operation. |
| ADR-004 | Strict integer paise, INR only, canonical intent | Prevent rounding and mutation after approval. |
| ADR-005 | Aggregate shared exposure across mandates | Independent agents cannot each spend the full user budget. |
| ADR-006 | Exact-intent WebAuthn approval; isolated signed JWS | Authentication is distinct from transaction consent. |
| ADR-007 | Scope epochs and local admission linearization | Stop prevents subsequent local admission; admitted effects remain possible. |
| ADR-008 | Provider evidence is authoritative for economic effects | Timeout, lost callback or a local cache cannot prove failure. |
| ADR-009 | Conservative refund policy; no automatic budget credit | Prevent recycling spending authority or hiding original spend. |
| ADR-010 | Deny by default; risk can only restrict | LLM confidence cannot authorize a payment. |
| ADR-011 | Versioned OpenAPI, deterministic test vectors and approval gate | Allow separate implementation teams without contract drift. |
| ADR-012 | Initially ES256 JWS (P-256 ECDSA), exact algorithm pinned | The README suggested EdDSA/Ed25519; RFC 9864 now deprecates generic EdDSA. ES256 is a proposed MVP interoperability choice, not a judgment against Ed25519. Fully specified Ed25519 is an alternative if both libraries and key store pass tests; any change requires an ADR and README update. |

### 1.3 Modules and dependencies

| Module | Responsibility | Forbidden responsibility |
|---|---|---|
| web | User session, consent UI, dashboard, report, freeze | Agent-provided HTML; payment secrets; local-only monetary authority |
| agent / MCP | Research, typed intent proposal, limited status | Mandate write, consent, signer or provider access |
| identity | User auth, agent/service principals, revocation and session validation | Amount/policy override |
| mandate | Versioned rules, enrollment, scope epochs and freeze | Direct provider calls |
| resolver | Trusted payee/quote resolution and freshness | Accepting an agent's recipient claim as proof |
| policy | Pure hard-check and risk decision with reason codes | LLM-dependent eligibility |
| budget | Atomic holds and budget journal | Guessing result from timeout |
| approval | Challenge lifecycle, exact approval evidence | Broad payment consent or approvals by agents |
| signer | Strict signed authorization with protected private key | Signing arbitrary request payloads or exposing keys |
| execution | Transactional outbox and dispatch claim; adapter call | User approvals or configuration writes |
| provider adapter | Capability discovery, pay, query, cancel, refund | Policy bypass when provider unsupported |
| mock rail | Independent destination/authorization validation, atomic effect deduplication, receipts, fault simulation | Direct control database writes; agent API |
| reconcile | Verified evidence application, incident case, bounded status work | Authorizing a second logical debit |
| subscriptions | Fresh renewal proposal per occurrence | Background bypass of policy or approval |
| audit / notifications | Durable events, integrity checkpoints, alert delivery | Authority to approve or mark financial success |
| operations | Scoped case review and service monitoring | User impersonation, mandate expansion, editing receipts |

Deployment target: Python/FastAPI/Pydantic control service, PostgreSQL, SQLAlchemy/Alembic, independent mock rail database, worker process, isolated signer, Next.js/TypeScript PWA. Select and pin exact supported dependency versions in the first implementation PR, rather than interpreting README stack suggestions as frozen current releases.

## 2. Security invariants and trust boundaries

Normative terms: MUST = mandatory in MVP; SHOULD = recommended with documented exception; MAY = optional.

| ID | Invariant |
|---|---|
| INV-01 | Tenant, owner and agent identity derive from authenticated principal, never unchecked request fields. Every lookup checks authorization. |
| INV-02 | Only a current, valid mandate and all applicable hard constraints can authorize a logical debit; no risk score or model relaxes them. |
| INV-03 | An immutable canonical intent is the single source for payee, destination, total amount, currency, purpose, quote, instrument reference, versions and owner. Any change creates a new intent and fresh decision/consent. |
| INV-04 | No more than one logical provider debit per payment operation; stable scoped idempotency key and provider key persist across attempts/restarts. |
| INV-05 | Before dispatch admission, every required budget scope has an active matching hold. Budget checks and hold creation are one database transaction. A pre-existing unavoidable debit after a limit reduction is recorded, not hidden or undone. |
| INV-06 | An admitted, unresolved operation retains exposure until conclusive provider evidence; ordinary expiry never releases it. |
| INV-07 | Any economic event is applied idempotently, identified by its stable provider effect key, in the same commit as receipt validation outcome, financial state and audit. |
| INV-08 | An authenticated user freeze is durable and scope-specific. After its local database linearization point, no new admission for that scope is allowed. Already admitted actions are reconciled. |
| INV-09 | Signer and independent mock receiver validate exact intent, authenticated caller, pinned algorithm, key ID, expiry, audience, policy/epoch evidence, nonce, and ownership before a new effect. Receiver persists deduplication and acceptance atomically. |
| INV-10 | Agent cannot expand privileges, manage credentials, approve, freeze/reactivate, read other owners' data, directly access provider/signer or modify authoritative storage. |
| INV-11 | Approval is one exact immutable context, has expiry and is consumed once. Notification delivery is never approval. |
| INV-12 | Audit dependency failure prevents new privileged commit if the corresponding mandatory event cannot be persisted; notification transport failure alone does not erase committed state. |
| INV-13 | Duplicate, out-of-order, forged, ambiguous or contradictory provider messages must not regress a known economic fact. Contradictions raise an incident. |
| INV-14 | A refund is separate from the original payment and may not exceed confirmed capture value less accepted and reserved refund obligations. It cannot erase the original debit. |
| INV-15 | When mandatory security dependencies are unavailable, fail closed for new money movement; preserve safe status lookup, stop (if authoritative database reachable) and reconciliation where possible. |

### 2.1 Boundaries

- Trust zone A: browser user interface. Require server-side session and ownership on every call; never trust browser state.
- Trust zone B: agent/model and external research content. Treat all text, websites, documents, merchant links and retrieved responses as untrusted data; tool schemas and policy enforce the boundary.
- Trust zone C: deterministic control plane. Authenticate each API and service, use narrow database privileges, validate typed payloads before use.
- Trust zone D: protected signer/key store; expose only a validated signing interface to trusted execution service. Separate signing keys from webhook and session keys.
- Trust zone E: independent mock rail with its own database, provider identity, signing keys, verified directory and atomic effect handling. It calls only a read-only authority/acceptance verification interface.
- Trust zone F: notification transport, logs, telemetry and independent audit checkpoint store. Redact secrets and unnecessary identity/payment data. No monetary authority.

Network allowlist: public HTTPS gateway serves PWA and scoped API; agent cannot reach internal DB, signer, workers, mock rail or key store. Private service identities authenticate with TLS. Separate identities for API, workers, audit and mock rail. Infrastructure admin access is distinct from application support.

## 3. Domain types, canonicalization and identifiers

### 3.1 Canonical types

| Field | Rule |
|---|---|
| IDs | Server-side UUIDv4 or UUIDv7 (choose one in schema ADR); public opaque identifiers, not authorization. Use lowercase canonical UUID representation in signed fields. |
| Currency | Literal INR for MVP. ISO currency code string; reject all unsupported values. |
| Money | Signed or unsigned PostgreSQL BIGINT according to entry semantics; public amount integer paise between 1 and 10,000,000 (₹1,00,000 synthetic implementation ceiling); reject floats, booleans, zero, negative, coercion and overflow. Configured user limits are lower. |
| Time | Server UTC, RFC 3339 with normalized millisecond precision for JSON; time comparisons from authoritative database clock, not agent clock. JWT time claims in integer UTC seconds. |
| Local period | Asia/Kolkata business timezone for all MVP users, fixed until a versioned time-zone migration policy exists. |
| Strings | Strict Unicode NFC at typed-input boundary for user-entered display/purpose strings; reject control/bidi override characters, duplicate JSON keys, unrecognized properties, invalid Unicode. Do not normalize an already signed value. |
| Keys | Public idempotency key 16–128 characters [A-Za-z0-9._:-], generated with high entropy; never include raw sensitive info. |
| Versions | Positive monotonic integer for policies and optimistic operation state; epoch counters nonnegative and monotonic. |
| Amount total | `total_minor = subtotal_minor + tax_minor + fee_minor - discount_minor`. All component amounts nonnegative and bounded; total validated nonzero. Quote and intent bind the full breakdown. |

Bound maximum aggregate counters below 2^53−1 and check additions before performing them. Use integer paise across JSON, TypeScript, Python and SQL; never convert authoritative amount to float/rupees for calculation. Only display formatting uses rupees.

### 3.2 Identity hierarchy and canonical intent

MVP: individual user is a tenant owner. A tenant may have multiple distinct agents and service principals. Enterprise tenancy/delegated user groups are future work. All relation keys include tenant. The server determines canonical identity from stored actor and authenticated principal.

Request hash and intent digest serve different purposes:

- `request_hash = SHA-256(UTF8("HIAB:request:v1:") || JCS(validated_typed_request_with_principal_and_operation_type))`. Use RFC 8785 JSON Canonicalization Scheme (JCS). The stored typed request includes actor ID, tenant, requested mandate/merchant/order/quote/amount/currency/purpose, optionally subscription occurrence. Hash before resolver; stable on true client retry. The key itself is not part of the business payload hash. Duplicate lookup must still enforce caller identity and authorization.
- `intent_digest = SHA-256(UTF8("HIAB:intent:v1:") || JCS(immutable_resolved_intent))`. Server commits the exact verified data; names are descriptive only, canonical IDs are authoritative. Display user the canonical fields and verified names, not an agent summary.
- JCS canonical bytes and domain separators are normative. Do not sort JSON manually or hash noncanonical serializer output. Produce cross-language fixtures; reject duplicate keys, nonfinite or nonintegral numeric values and fields outside schema. Use lowercase hexadecimal 64-character digests.

Example immutable intent (illustrative IDs abbreviated for readability; real API UUID format required):

```json
{
  "schema_version": 1,
  "tenant_id": "tenant01",
  "user_id": "user01",
  "agent_id": "agent01",
  "mandate_id": "mandate01",
  "mandate_version": 3,
  "policy_version": 1,
  "scope_epochs": {"user": 7, "agent": 2, "mandate": 3},
  "intent_id": "intent01",
  "provider_connection_id": "mock01",
  "merchant_id": "mockMerchant01",
  "destination_id": "mockDestination01",
  "payee_verification_version": 4,
  "instrument_ref": "syntheticWallet01",
  "quote_id": "quote01",
  "order_ref": "order01",
  "quote_expires_at": "2026-12-22T13:50:00.000Z",
  "currency": "INR",
  "amount_minor": 4000,
  "subtotal_minor": 4000,
  "tax_minor": 0,
  "fee_minor": 0,
  "discount_minor": 0,
  "purpose_code": "RECHARGE",
  "purpose_description": "Synthetic recharge",
  "renewal_occurrence_id": null
}
```

The immutable intent remains unchanged for audit. Actual request/attempt timestamps and receipt facts are stored separately. Version bump, edited quote/amount/instrument/destination or changed epoch requires cancellation before admission and a new logical proposal; an already admitted operation must be reconciled, not rewritten.

## 4. Identity, account recovery and service authorization (FR-01, FR-06)

### 4.1 Authentication

- User: server-managed session in HttpOnly, Secure, SameSite cookie; session idle timeout 15 minutes, absolute timeout 8 hours (synthetic default). Rotate session after authentication; anti-CSRF tokens and Origin checks on browser mutations. HSTS and secure cookie handling outside local test fixtures. No session tokens in URLs, local storage or logs.
- User step-up: WebAuthn/passkey assertion with required user verification, exact configured RP ID and origin, fresh unpredictable 32-byte server challenge. Use a vetted library. Registration/recovery require trusted authentication. Verify signature, credential ownership/status, challenge, RP ID, origin, ceremony type and required flags. Treat counter anomalies as risk signals (some synced passkeys do not supply reliable counters), not an alternative to signature checks.
- Agent: individually registered OAuth2 client (client credentials for the server-side registered agent; no user password grant), narrow scopes, owner association, audience and expiry; access tokens preferably opaque or validated separate JWT type signed with distinct key. Proposed lifetime 5 minutes; revoke agent credentials and grants immediately at authoritative checks. Store opaque token digest, never raw long-lived secrets. Rotate credentials through authenticated owner UI only.
- Service: distinct short-lived service credential with audience, mTLS or equivalent authenticated transport, service-specific permission. No shared all-powerful API key. Worker obtains only scoped service access; signer authenticates eligibility proof from control service; rail verifies permitted adapter identity.
- All authentication failures are logged safely and rate-limited. Sensitive changes require fresh step-up (within 2 minutes) bound to exact action. A login is not approval to pay.

### 4.2 Authorization matrix

| Operation | USER owner | AGENT scoped | WORKER | SIGNER | RAIL | OPS |
|---|---|---|---|---|---|---|
| Propose payment | Optional via trusted UI | Yes, own active mandate | Renewal scheduler via registered system agent | No | No | No |
| View mandate/status | Own | Own permitted agent projection | Required scope only | Eligibility fields only | Bound fields only | Redacted case only |
| Create/change mandate | Step-up | No | No | No | No | No |
| Approve/reject intent | Bound user consent | No | No | No | No | No |
| Freeze / reactivate | Authenticated; reactivate step-up | No | No | No | No | Emergency system quarantine restrict-only via separate operator action |
| Sign | No | No | Request eligible context | Yes, strict validator | No | No |
| Submit payment | No direct rail | No | Eligible durable claim | No | Verify/accept | No |
| Apply provider receipt | No | No | Reconciler role | No | Emit verified evidence | May request reconcile, not fabricate receipt |
| Report/refund review | Own | No | Process authorized request | No | Explicit capability | Assigned case, no user consent substitution |
| View/modify audit | Read own redacted | Own scoped projection | Append controlled events | Append controlled event | Own receipt event | Read authorized, no rewrite |

Every endpoint performs object-level access control even if scope passes. Return 404 for objects outside caller ownership to avoid enumeration. Never accept owner or tenant ID from agent payload. User control commands do not use agent bearer tokens; agent credentials cannot authenticate browser approval endpoint.

### 4.3 Account compromise, device loss and recovery

MVP allow registration of a second passkey after step-up. Provide explicit credential/session listing and revocation. Suspected compromise triggers emergency freeze, revocation of sessions/agent grants, pending-intent invalidation and notification. An account-recovery flow must be separate and fail closed; mock MVP uses controlled test-identity reset, preserves audit/economic history and permanently invalidates old credentials. Real production recovery requires identity proofing and security review; no email-only reset or support impersonation of user financial consent is approved by this draft. After recovery, freeze stays active until new step-up and review of mandates and unresolved payments. Test lost device, credential theft, session hijack, CSRF, IDOR and repeated failed approvals.

## 5. Mandates, destination verification and deterministic policy (FR-02, FR-03, FR-05)

### 5.1 Mandate lifecycle and schema

Statuses DRAFT, ACTIVE, PAUSED, REVOKED, EXPIRED. DRAFT cannot execute. PAUSED may resume with explicit step-up and a newly versioned snapshot. REVOKED is terminal for that mandate ID; create a new mandate instead of silently resurrecting it. Expiry is checked against server time even if scheduled cleanup is delayed.

Fields: mandate_id, tenant_id, user_id, agent_id, version, valid_from, valid_until, currency, per_txn_max_minor, daily_max_minor, monthly_max_minor, rolling24h_max_minor, daily_max_count, allowed_purpose_codes, allowed_merchant_ids, allowed_destination_ids, allowed_instrument_refs, blocked_merchant_ids, blocked_destination_ids, auto_approve_max_minor, allow_verified_new_payee_ask, allow_subscription, auto_renew_max_minor, status.

Defaults require explicit user choice before activation. Proposed demo defaults when seeded: ₹500 per transaction, ₹1,000 per day, ₹5,000 per month, ₹1,000 rolling 24 hours, max 5 admitted payments/day, ALLOW at most ₹100 to explicitly allowlisted verified payees; verified unfamiliar beneficiary may ASK only if user explicitly allows it. Tenant and agent aggregate caps configured separately, deny if missing. All values are synthetic; display them as editable demo policy, not advice.

Rule precedence (strictest wins):
1. Principal ownership and active session/credential.
2. Active scope, no quarantine/stop, supported schema/intent/currency/capability.
3. Verified destination, instrument, merchant and quote, canonical purpose.
4. Blocklists over allowlist; disallowed scope hard DENY.
5. Time window and all relevant caps/counts. Never lend capacity across budget scopes.
6. Risk escalation within authorized scope only.
7. Approval required for ASK; no consent means no execution.

Mandate updates append immutable version; transaction increments mandate epoch; previous unadmitted operations cancel and release eligible holds. A reduction below existing exposure blocks new admissions and alerts user without deleting existing commitments. Widening or changes require exact action-bound user step-up. Existing admitted operations reconcile against original evidence.

### 5.2 Trusted resolver contract

`resolve(proposed_merchant, quote_id, order_ref, expected_amount, currency, instrument_ref) -> VerificationResult`

Result includes verified merchant ID, canonical destination ID, category/purpose compatibility, instrument reference, quote ID/version, total components, currency, merchant display name, source, verified_at, expires_at, verification_version and status VERIFIED / MISMATCH / NOT_FOUND / EXPIRED / UNAVAILABLE. In MVP the mock directory and provider hold separately controlled known merchant data. Never use the LLM's extraction of QR/VPA/account/URL as verification.

- Reject unverified, mismatched, blocked, expired or unavailable resolution.
- Verified merchant but unfamiliar destination: ASK only if mandate explicitly permits unfamiliar verified destinations; otherwise DENY.
- A change to beneficiary or actual fee/quote means new intent, no reuse of old approval. Do not silently substitute payment destination, instrument or amount. Verify recipient and quote again at signing and admission; receiver checks against independent directory and exact signed fields. Initial quote TTL 5 minutes, non-binding if provider gives shorter.
- Outbound research fetches use safe egress allowlists, URL validation, size/time caps and isolation; no local/metadata addresses, redirect bypass or secrets in prompts. Retrieved content cannot create or extend mandate or approval.
- Provider balance is independently assessed at mock rail acceptance under its own lock; HIAB budget is not a claim about actual available provider balance.

### 5.3 Policy evaluation

Output: `{decision: ALLOW|ASK|DENY, reasons: [...], policy_version, mandate_version, scope_epochs, evaluated_at, reservation_id?, approval_required}`.

Hard deny codes include IDENTITY_INVALID, SCOPE_FORBIDDEN, MANDATE_INACTIVE, POLICY_UNAVAILABLE, STOP_ACTIVE, UNSUPPORTED_CURRENCY, UNSUPPORTED_CAPABILITY, INVALID_AMOUNT, PAYEE_UNVERIFIED, PAYEE_BLOCKED, QUOTE_CHANGED, QUOTE_EXPIRED, INSTRUMENT_NOT_ALLOWED, CAP_EXCEEDED, COUNT_EXCEEDED, OUTSTANDING_LIMIT, RISK_UNAVAILABLE, IDEMPOTENCY_CONFLICT.

ASK reasons: NEW_VERIFIED_PAYEE, ABOVE_AUTO_APPROVE_LIMIT, PRICE_CHANGED, VELOCITY_ELEVATED, RECENT_ACCOUNT_RECOVERY, ANOMALY_DETECTED, USER_ALWAYS_ASK. Where the mandate disallows the category or new payee, the decision is DENY rather than ASK. An unknown risk signal defaults ASK only if all hard checks pass and policy explicitly permits fallback; MVP mandatory risk module unavailable = DENY.

ALLOW requires no ASK signals, all hard constraints satisfied and threshold permitted. Evaluate rule precedence deterministically with versioned configuration. Reason codes and explanation templates are authoritative; LLM may paraphrase read-only status but never generate a decision.

Risk v1 deterministic fixture rules: above configured auto approval threshold => ASK, unfamiliar verified payee => conditional ASK, changed renewal quote => ASK if still authorized, more than 3 successful/admitted distinct payments in prior 10 minutes => ASK (including existing open unadmitted operations conservatively), recent reset => ASK or freeze during recovery, hard count limit => DENY. No ML in MVP. Add future statistical features only if they restrict and are tested against false negatives.

## 6. Budget accounting and concurrent reservation (FR-02, FR-04)

### 6.1 Exposure formula

For each user, agent and mandate scope, for each configured period window:

```
exposure(scope, window, now) =
    confirmed gross capture recorded for provider-effective capture time in window
  + sum(active or in-flight/unknown holds for that scope, regardless of origin period)

available = max(0, applicable_limit - exposure)
```

Count the same logical payment once per separate scope, never sum the scopes as actual wallet spending. Confirmed gross spending ignores refunds for authority; net spend display separately subtracts confirmed refunds. Separate actual provider balance from policy availability. Compute frequency exposure as distinct admitted operation IDs in window plus outstanding distinct unadmitted or unresolved IDs not already counted in window. Count admissions conservatively even on failed/cancelled post-admission operations until window ages out; documented tradeoff against abuse. Per-transaction cap applies to total including fees. Default cap on outstanding unadmitted holds: 3 per agent, 10 per user (configurable); also bound total active operations. Enforce same currency.

Daily window local day [00:00, next 00:00), monthly calendar month, rolling 24h [now-24h, now]. Persist timestamps UTC and calculate windows server-side with fixed Asia/Kolkata. No unsafe daily reset of open holds. A hold opened yesterday still blocks today's exposure until authoritative conversion/release. Capture attribution uses verified provider-effective capture timestamp. Late verified evidence from yesterday is booked to yesterday; until verified its outstanding hold conservatively counted today. Suspicious/malformed timestamp triggers review, not silent backdating. Time-zone changes out of MVP. Limit/config modifications and ledger postings share locking discipline. For dynamic risk count, store admission/intent event timestamps with unique operation IDs.

### 6.2 Reservation algorithm and transaction boundaries

Use a precreated lock/authority row per scope (user, agent, mandate), not a lock on a missing aggregate row; stable global lock order e.g. user → agent → mandate → operation → hold/effect/outbox → audit head. All writers (reservation, mandate update, freeze, posting, expiry, admission, refund) use common lock ordering for affected scopes and compare current versions. Global user lock deliberately serializes one user's budget writes in MVP; performance before production is measured. Tenant isolation enforced in queries and FK; internal role only. PostgreSQL READ COMMITTED with explicit lock protocol is chosen for MVP; if using SERIALIZABLE, implement whole-transaction retries and explicitly validate all writers. Do not combine incompatible strategies casually.

```text
propose(validated request, principal, idempotency key):
  authenticate and authorize principal; resolve duplicate owned request if any
  resolve trusted quote outside SQL transaction (bounded)
  begin transaction
    lock user -> agent -> mandate rows
    atomically claim idempotency key or return matching original response/status
    validate active scope, version, epochs, quote validity, hard rules
    compute exposure against every current applicable scope/window
    if denied:
       persist immutable decision/attempt (sanitized input if unresolved), audit
       commit; return DENY
    create immutable intent + operation (stable provider key)
    reserve amount in each required scope; evaluate deterministic risk
    if DENY: no active holds; record denial and audit
    if ASK: operation = AwaitingApproval, persist expiry and approval inbox event
    if ALLOW: operation = Reserved; enqueue PREPARE
    record audit and idempotency result
  commit
  return operation status
```

Do not hold SQL transactions open while waiting for user, external resolver, signer or provider calls. Resolve external data first; recheck freshness, epoch and policy inside transaction and again before signing/admission. Retry only DB-only serializable/deadlock conflicts with bounded jitter (max 3 attempts), never repeat external I/O in a retry closure. Roll back incomplete transaction on failure and return retryable 503; same request key allows rediscovery if client lost commit response.

### 6.3 Hold lifecycle

States ACTIVE_PRE_DISPATCH, IN_FLIGHT, CONSUMED, RELEASED. Set pending approval expiry = min(120 seconds from creation, quote validity, mandate expiry); ALLOW hold preparation deadline = min(120 seconds, quote expiry, mandate expiry). Before admission, a valid hold may be released only by atomic cancellation/expiry/denial, and associated pending authorization/outbox invalidated. Expiry worker locks same scope + operation, sees no claim, marks Cancelled then releases all scope holds exactly once. If dispatch claimed, convert all to IN_FLIGHT in same transaction; no TTL release. Confirmed capture converts holds to CONSUMED and posts gross effect in same commit. Confirmed no-charge failure/cancel releases holds. Once capture is known, no new hold is re-created from uncertainty; retain confirmed spend and separately track settlement uncertainty. Planned mock partial capture disabled; partial refund uses independent refund encumbrance, never original hold.

### 6.4 Example

Example configuration (independent of seeded demo limits): user daily cap ₹1,000, per-transaction cap at least ₹600, other caps permit either request individually; agent A requests ₹600, agent B requests ₹500. A wins locked reservation; exposure in user scope = ₹600. B sees ₹400 available and DENY. If A is cancelled before admission, available again ₹1,000. If A was admitted and response lost, ₹600 remains as exposure, even overnight. If exact capture is confirmed, hold is converted to recorded spend; duplicate callback does not charge again. If ₹200 refunded, display net spend ₹400 but daily authority stays based on ₹600 gross. Only explicit future policy may implement refundable capacity.

## 7. Transaction state machine and economic effects (FR-07, FR-08, FR-10)

### 7.1 Three distinct status dimensions

Avoid a single overloaded state. Public operation state mirrors Diagram 01 from README. Persist (a) operation workflow state, (b) monotonic last confirmed provider economic phase, (c) linked refund and case state. UI derives state from evidence; a review label must not overwrite known economic status. Use operation state_version compare-and-swap under lock.

Provider phases: NONE, AUTHORIZED, CAPTURED, SETTLED, DEFINITIVE_NO_EFFECT, CANCELLED_BEFORE_CAPTURE. Terminal no-effect cannot override prior capture/settlement. Contradictory proof opens manual incident and preserves financial evidence. Unknown means evidence is inconclusive, not economic failure.

### 7.2 Legal transition table

| From | Event / guard | To | Atomic effects |
|---|---|---|---|
| Proposed | Identity or hard rule fails | Denied | Audit denial, no active hold |
| Proposed | Eligible ASK; all holds committed | AwaitingApproval | Persist bound approval workflow, alert |
| Proposed | Eligible ALLOW; all holds committed | Reserved | Queue preparation |
| AwaitingApproval | Valid exact approval, version/epoch/quote rechecked | Reserved | Consume challenge, persist decision, queue preparation |
| AwaitingApproval | Reject, expiry, revoke, stop, stale context | Cancelled | Invalidate consent work, release eligible holds |
| Reserved | Fresh revalidation and signed artifact persisted | Prepared | Durable execution outbox + audit |
| Reserved / Prepared | Pre-admission expiry, stale or stop | Cancelled | Cancel outbox and authorization; release holds |
| Prepared | Current eligibility and atomic dispatch claim | Dispatched | Store attempt, move holds IN_FLIGHT |
| Dispatched | Verified authorization-only | Authorized | Receipt, retain exposure |
| Dispatched / Authorized | Verified capture | Captured | Capture effect once, consume holds |
| Dispatched / Authorized / Captured | Verified settlement including capture proof | Settled | Post missing capture once (if direct settlement) and settlement evidence; no duplicate effect |
| Dispatched / Authorized | Valid definitive no-charge failure, no prior capture | Failed | Release holds; record evidence |
| Dispatched / Authorized | Verified cancellation, no prior capture | Cancelled | Release holds |
| Dispatched / Authorized / Captured | Timeout, ambiguous response or contradictory evidence | Unknown | Preserve last confirmed phase/exposure; open reconciliation case |
| Unknown | Verified authorized / captured / settled evidence consistent with last phase | Authorized / Captured / Settled | Apply relevant evidence; do not regress |
| Unknown | Conclusive no effect/cancel, no confirmed capture | Failed / Cancelled | Release holds only on proof |
| Unknown | Unresolved after lookup | Unknown | Keep exposure; update case/backoff |
| Settled / PartiallyRefunded | User-authorized report/refund review | RefundReview (presentation) | Separate case/refund operation; preserve economic phase |
| RefundReview | Verified partial refund | PartiallyRefunded | Post exact cumulative delta once |
| RefundReview | Verified cumulative refund equals captured amount | Refunded | Post refund once; preserve original debit |
| RefundReview | Declined/closed/no new refund | Settled or PartiallyRefunded | Preserve prior refund total |

Denied/Failed/Cancelled/Refunded are terminal for the normal workflow (audit/history/cases remain); contradictory later evidence creates integrity incident and supervised correction, never a hidden rewrite. No direct transition Proposed -> Settled. For a captured payment with unsettled status, confirmed spend remains posted even if operational state Unknown. Out-of-order settlement includes validated capture evidence or waits for correlated capture proof. A lower-phase event may fill history but cannot regress state. Use provider sequence/version only when authenticated and contract guarantees semantics; otherwise query authoritative status. Keep a separate receipt evidence journal.

### 7.3 Ledger semantics

The control-layer ledger is a record of observed economic effects and policy budget usage, not a real financial clearing/banking ledger. Rail mock balance and economic transaction records are independent. For every confirmed capture: one economic debit entry with positive `capture_amount_minor`, type CAPTURE and immutable effect_key; for refund: one REFUND credit entry (positive amount, type determines sign) linked to original. Compute `gross = SUM(CAPTURE)`, `refunded = SUM(REFUND)`, `net = gross - refunded`. Settlement is status evidence, not second debit. Scope budget consumption may be modeled with journal entries per scope but is not duplicated in user actual spend. All aggregate projections rebuild from immutable effects + holds. Test arithmetic overflow and duplicate receipt with different event ID but same effect ID.

## 8. Consent and signed authorization contract (FR-06)

### 8.1 Exact-intent approval protocol

1. User opens trusted PWA approval record. Display independently verified merchant, destination label, canonical amount breakdown including fee and total, currency, purpose, mandate/version, reason codes and expiry. Confirm explicit Approve / Reject choice; mandatory accessible UX.
2. POST challenge for exact approval_id, intent_digest, owner, action, policy/mandate version, epoch snapshot and expiry. Server generates random challenge; stores digest and context, not a transferable credential. Challenge TTL 60 seconds, capped by approval/quote expiry. One active challenge per approval or replace prior challenge.
3. Browser obtains WebAuthn assertion. Server verifies signed challenge, credential, user verification, exact origin, RP ID and action context; no relying on agent-generated UI or notification link.
4. Atomic approval transaction locks scopes + operation + challenge. Check current state AwaitingApproval, exact digest, nonce/challenge unconsumed, owner, version/epochs/hold/quote. Consume challenge once and record consent decision/evidence. Race between two assertions results in only one committed approval and one queued preparation; duplicate same command returns prior status. Rejection cancels and releases only pre-admission. Step-up assertion is not valid consent for another intent.
5. Revalidate before signing and admission. Expired, modified or revoked context cannot be automatically reapproved. New immutable intent required. User may cancel before admission.

Consent artifact: approval_id, intent_digest, tenant/user, actor credential reference, challenge_hash, action, mandate_version, policy_version, epochs, decided_at, expires_at, decision, assertion verification metadata (store minimum needed; encrypt evidence if retained), state/version. Never store biometric data. Raw passkey private keys never leave authenticator. Credential revocation invalidates unadmitted consent from that credential through authorization rechecks.

### 8.2 Internal JWS format (proposed version 1)

Use compact JWS via maintained library with pinned ES256, P-256 curve and expected key type; never hand-roll signature or allow token-chosen algorithms. Header exactly `typ=hiab-payment-auth+jwt`, `alg=ES256`, `kid=<trusted configured key identifier>`. Reject unexpected critical headers, embedded key URLs/keys, unsupported algorithms, unsigned tokens and unknown kid. Explicitly distinct type/audience/keys from login or callback tokens. Use TLS because JWS authenticates integrity, not confidentiality. The agent receives status only, never JWS.

Required claims (example IDs and digest placeholders are illustrative, no real token):

```json
{
  "iss": "hiab-control-mock-v1",
  "aud": "hiab-mock-rail:mock01",
  "sub": "user01",
  "tenant_id": "tenant01",
  "agent_id": "agent01",
  "intent_id": "intent01",
  "operation_id": "op01",
  "provider_key": "hiab_mock01_op01",
  "intent_digest": "<sha256-lowercase-hex>",
  "mandate_id": "mandate01",
  "mandate_version": 3,
  "policy_version": 1,
  "scope_epochs": {"user": 7, "agent": 2, "mandate": 3},
  "merchant_id": "mockMerchant01",
  "destination_id": "mockDestination01",
  "instrument_ref": "syntheticWallet01",
  "quote_id": "quote01",
  "order_ref": "order01",
  "amount_minor": 4000,
  "currency": "INR",
  "purpose_code": "RECHARGE",
  "approval_id": "approval01",
  "decision": "ASK",
  "jti": "<unique-authorization-id>",
  "nonce": "<128-bit-or-stronger-random-value>",
  "iat": 1797946200,
  "nbf": 1797946200,
  "exp": 1797946260
}
```

For ALLOW, approval_id = null and decision=ALLOW. For ASK, valid approved evidence mandatory. The canonical intent is supplied with the token, receiver independently recomputes domain-separated digest and compares every duplicated bound field, exact quote and provider key; the complete intent includes fee/discount details as above. Token expiration min(60 seconds from signing, remaining consent validity when required, quote expiry, mandate expiry, reservation deadline), no future-dated issuance. Verify iat/nbf/exp and maximum lifetime with disciplined clocks; propose no positive expiration leeway for new effects, tolerate minimal configurable clock skew only for nbf/iat; clock drift beyond 2 seconds alarms and blocks new signing/admission. Historical receipt verification is a separate path.

### 8.3 Signing and receiver verification

Signer:
- Read eligible context from authoritative service; verify exact operation in Reserved, current epochs/versions/quote/holds/consent; authenticated caller may not choose arbitrary payload.
- Sign outside the database transaction; then reacquire scope/operation locks and check same versions. Persist token reference and encrypted dispatch payload/outbox together; if context changed, discard unused artifact. Worker cannot send an artifact that was not persisted and admitted.
- Key store restricted to signer; public key distribution through pinned configured issuer/JWKS endpoint. Rotate active key with overlap at least token lifetime + bounded delivery skew; retired verification key not eligible for fresh signing. Compromise revokes key, freezes affected scope/connection, reconciles admitted work and rotates credentials. Do not place signing keys or JWS in source control/logs/prompts.

Receiver:
- Authenticate adapter connection and request scope.
- Look up stable provider key under provider transaction. A trusted same-key, same-immutable-operation authenticated duplicate returns stored evidence; cannot cause new economic effect even if original authorization has expired. Different body/digest/principal rejects and alerts. Do not leak original result to unauthenticated or unauthorized caller.
- For a new effect, verify header, signature, trusted issuer/audience, exact claims/digest/quote, current authority status/versions, token freshness and nonce not previously consumed. Query independently controlled trusted payee directory and provider balance. Consume nonce and persist key/effect record in same provider transaction as applying economic effect.
- If receiver cannot confirm necessary authority or local balance, no new effect. A provider without independently verified equivalence is not production-ready merely because this mock works.

RFC 8725 supports strict algorithm/audience/key and token-type validation; RFC 8785 defines canonicalization; RFC 9864 supersedes generic EdDSA algorithm registration. See references §17. These are design choices to test, not a compliance claim.

## 9. Dispatch, idempotency and provider integration (FR-07, FR-13)

### 9.1 Operation deduplication

Three independent deduplication layers:

| Boundary | Key and uniqueness | Required behavior |
|---|---|---|
| Client -> control | UNIQUE(tenant_id, operation_type, idempotency_key); authenticated originating principal and request hash stored | Same key and same typed request returns current original operation/decision (subject to current authorization); different payload or caller cannot create effect or view data. |
| Control -> rail | UNIQUE(provider_connection_id, provider_key), stable per logical operation; provider request fingerprint | Same authenticated key/body returns historical result; mismatch rejected. Never generate new provider key after timeout. |
| Rail -> control / ledger | UNIQUE(provider_connection_id, event_id); unique economic effect_key per provider connection | Duplicate event or second event ID for same economic effect creates no additional debit/credit; contradictory content opens incident. |

Use command idempotency for create intent, approve/reject, freeze/reactivate, mandate update, report, refund and renewal. Different command types have separate namespaces. In MVP keep keys/tombstones for life of retained synthetic transaction history; do not re-use expired keys. Provider adapter must document retention and query semantics. Never retry beyond a provider's guaranteed dedup window; only authoritative query/incident review. `Idempotency-Key` is not authentication. If client does not know original key, show existing operations; do not guess or automatically create another payment.

### 9.2 Durable dispatch phases

Outbox kind PREPARE, DISPATCH, RECONCILE, NOTIFY, CANCEL, REFUND and CHECKPOINT. State READY, CLAIMED, DONE, DEAD_LETTER; attempts, available_at, leased_until, lease_owner, task_version. Lease expiry only permits reclaim of safe work; it does not authorize another external debit. Use `SELECT ... FOR UPDATE SKIP LOCKED` for queue selection, then common scope/operation lock order for monetary admission; never acquire a queue row then wait on user lock in another transaction if other writers use inverse order.

- T1: proposal commits intent, holds, policy outcome and approval/PREPARE outbox + audit together.
- T2: PREPARE claims preparation work (no money effect), revalidates and signs, then atomically commits Prepared state, authorization reference, encrypted payload and DISPATCH outbox. Signer failure leaves Reserved until deadline; bounded retry only while eligible.
- T3: admission transaction locks scope rows and operation, verifies Prepared, exact intent/quote/credential/consent, current fence and holds, checks all budgets with existing hold counted only once, verifies adapter capability and freshness. CAS state Prepared -> Dispatched; mark all holds IN_FLIGHT; create unique primary dispatch claim and durable attempt; consume outbox authorization to send; record audit. Commit before external network I/O. If T3 aborts, no call.
- External step: worker sends exact persisted payload to configured adapter only. No network call in DB transaction. Network timeout category UNKNOWN unless provider supplies definitive authenticated rejection. Lease/worker crash after T3 does not authorize a second outbound pay by another worker. Unresolved lease is reconciled first. MVP default: no automatic re-submission after admission; recover by authoritative query and conclusive finalization. Only a separately approved future retry policy may permit same logical key with valid current authorization and provider-proven idempotency.
- T4: verified result enters receipt inbox, validates exact provider connection, key, payload, amount and status, then locks scope/operation, applies legal transition, upserts receipt, posts unique economic effect, consumes/releases eligible hold, writes audit and durable notice in one commit. Invalid callback or mismatch never creates effect.
- T5: reaper reconstructs from durable claimed work and receipt inbox. If state Dispatched and no conclusive result by worker lease deadline, mark Unknown and enqueue reconciliation. If T4 committed but acknowledgment lost, same receipt is idempotent.

Worker crashes before/after each boundary must be recoverable without duplicate debit. The outbox is authoritative in PostgreSQL; Redis/Celery notification may wake workers but cannot lose or recreate a monetary job.

### 9.3 Payment adapter interface

```text
capabilities(connection) -> CapabilityProfile
resolve_quote(reference) -> VerifiedQuote
submit_payment(intent, key, authorization) -> ProviderResult
query_status(key) -> ProviderResult
capture(authorization_ref, exact_amount, capture_key) -> ProviderResult [optional]
cancel(key, cancel_key, context) -> ProviderResult [optional]
request_refund(original_key, amount, refund_key, user_context) -> ProviderResult [optional]
query_refund(refund_key) -> ProviderResult [optional]
verify_event(raw_body, headers, connection) -> VerifiedEvent
```

Proposed default direct-capture mock path. Optional authorization/capture capability tested separately: capture must have explicit operation type, stable capture key, exact approved total, active provider authorization and fresh required HIAB fence/authority; no implicit follow-up after freeze. Capture is not a second logical payment; amount cannot exceed the original full authorization; partial capture excluded. If capture capability isn't implemented, use direct capture only and reject capture requests. No direct refund/cancel via LLM.

CapabilityProfile fields: connection_id, environment=MOCK, supported_currency, operation_types, authorization_capture_mode, idempotency_scope, retention_seconds, authenticated_status_lookup, conclusive_no_effect_contract, callback_signature_method, status_version_supported, cancel_before_capture, full_refund, partial_refund, max_refund_age, external_subscription_cancel, revocation_validation, capability_version. Unknown capability = unsupported.

| Capability | Required mock behavior | Future provider gate |
|---|---|---|
| Submit + lookup | Store stable key and evidence, authenticated query | Document idempotency guarantees and lookup consistency |
| Definitive no effect | Irreversible no-effect tombstone under key lock | Verify exact semantics; NOT_FOUND alone not sufficient |
| Signature/receipt | Independent keys, audience, event version, original digest and economic effect ID | Use official provider verification/keys, assess consistency |
| Cancel | Confirm before capture or refuse; uncertain cancellation handled separately | Prove terminal semantics and cutoff |
| Refund | Full/partial up to captured net obligation, stable refund key | Verify limits, fees, partial and time support |
| Stop fencing | Authenticated read-only current authority check before new effect | Verify revocation support; no assumed cross-system atomicity |
| External recurring | Model read-only/informational status until explicit provider feature | Authorized partner and separate consent/cancellation protocol |

Mock rail is intentionally synthetic. Provider accepts exact approved amount/destination only; own balance can decrease independently to simulate outside-HIAB spend. Maintain rail-specific transaction and effect tables; sign verified receipts; tests may inject delay, duplicate/out-of-order delivery, timeout after commit, conclusive decline, insufficient balance, unknown status and invalid event, only in test/dev environment. No fault injection endpoints reachable from normal agent/public routes.

### 9.4 Provider evidence contract

Required authenticated event fields: event_id, event_type, schema_version, provider_connection_id, provider_key, intent_id, digest, merchant_id, destination_id, currency, amount_minor, provider_transaction_ref, provider_status, provider_effect_key where applicable, effective_at, sent_at, provider_status_version, signature/key ID. Refund events additionally include original payment key and refund operation key. Incoming event signature checks use raw body and configured connection key; timestamp/replay window applies to callback delivery, not historical verified status queried through a separate authenticated route. Reject oversized payload, duplicate JSON fields, malformed signature or wrong connection. Unknown event type quarantined. Deduplicate even valid retries beyond transport timestamps only through authorized historical lookup or contract; never allow expired callbacks to create fresh effects.

If callback already recorded, same content returns 2xx acknowledgment with no new effect; same event ID different content = incident. Acknowledge accepted events only after durable inbox commit. Worker processes asynchronously; a queue is a trigger, not source of truth. Query result must carry comparable evidence. Provider status is authoritative for real-world effects only within the verified integration contract; a compromised provider/signing key requires quarantine and independent investigation.

## 10. Recovery, emergency stop and incident handling (FR-07, FR-08)

### 10.1 Recovery decision table

| Interruption | Durable state recovered | Action |
|---|---|---|
| Before proposal commit | No operation | Client may retry same idempotency key |
| After proposal commit, response lost | Operation and hold exist | Return existing status for same key |
| Before signing / PREPARE fails | Reserved | Bounded prepare retry while valid; else cancel/pre-dispatch release |
| After token signing but before Prepared commit | Reserved; no usable dispatch record | Discard orphan token; retry preparation only if current context allows |
| After Prepared commit, before admission | Prepared + outbox | Resume eligible work; expired/revoked -> Cancelled |
| Crash after admission commit, before send | Dispatched, potential external effect | Mark Unknown; query rail, retain exposure |
| Provider accepted, response lost | Dispatched/Unknown | Query stable key, don't send new payment; apply verified receipt |
| Receipt applied, worker crashed before acknowledgment | Receipt/effect already durable | Repeat event is idempotent |
| Agent provider quota exhausted | Control service remains independent | No new proposals; recovery, stop, alerts, audit continue |
| Internet/power interruption | Durable DB + outbox | Resume safe work on restart; verify unresolved provider state |
| Database unavailable | No authoritative checks | Fail closed for new execution; alert; restore DB and reconcile |
| Provider unreachable | External effects uncertain | Keep exposure, bound lookups, open case; no blind retry |

### 10.2 Reconciliation timing (proposed mock defaults)

On ambiguous admitted operation: first query after 5 seconds; subsequent scheduled query delays 15, 30, 60, 120, 300 seconds with bounded random jitter. After 10 minutes unresolved, create HIGH priority case and user alert; after 30 minutes escalate to operator queue. Continue bounded status checks e.g. every 15 minutes configured, not unlimited high-frequency calls. No arbitrary timeout turns UNKNOWN into Failed. Manual reviewer may request authenticated lookup or supported cancellation/refund review, never edit financial outcome or release hold without evidence. Provider status/callback arriving during freeze still applies. Reconciliation runs without LLM, uses deterministic state rules and protected keys. Rate-limit queues and protect status traffic from agent abuse. Track backlog age and outstanding exposure.

Mock query result NOT_FOUND alone is inconclusive if a delayed send could still arrive. Mock rail can atomically establish a signed no-effect tombstone under stable provider key after verified absence and expiry/invalidity of all previously admitted credentials, after which no debit under that key may occur. Only that contract permits final failure/release. For other providers without equivalent proof, keep Unknown and escalate until authoritative final result. Same-key and nonce guarantees persist through mock rail restart/restore; restore cannot silently reopen previously sealed keys.

### 10.3 Freeze, epochs and races

Scope authority row: tenant_id, scope_type USER/AGENT/MANDATE, scope_id, frozen, epoch, reason_code, changed_at, changed_by. All old artifacts bind epoch vector. Freeze command is authenticated, idempotent and restrict-only; do not require an unreasonably delayed step-up for emergency blocking, but require authenticated ownership and CSRF protection. Credential revocation and policy/mandate changes bump appropriate epochs under the same lock order. Reactivation requires fresh step-up, review of unresolved cases and explicit scope; new proposals require new authorization, old attempts never resurrect.

Freeze transaction:
1. Lock the scope authority and common user lock. Set frozen=true, increment epoch if not duplicate, persist STOP event + sweep/notification work. This commit is the local linearization point.
2. Admission checks and freeze share the same locks. Admissions after commit fail for affected scope. Any admission before commit is classified in-flight even if no network call has actually occurred. A worker should recheck immediately before I/O and avoid a new call when stopped; conservative reconciliation persists.
3. Sweep unadmitted pending approvals, Reserved and Prepared operations under locks; cancel and release only where no durable claim exists. Invalidate tokens/outbox. Sweep may be asynchronous because admission is already fenced.
4. Reconcile admitted/unknown work; request cancellation if supported and before capture. Captured/settled work cannot be locally reversed. Do not create automatic refunds merely due to stop.
5. Pause HIAB-managed renewals; display external provider mandates requiring independent cancellation. Notify user of frozen scopes, pending cleanup, possible in-flight and confirmed outcomes.
6. Reactivate only with authenticated step-up; bump epoch again; no old token passes; require new intents. Scope hierarchy remains strict: a frozen user overrides any active child scope.

Independent mock rail checks authoritative epoch at acceptance. A read-only check followed by provider commit is not a distributed transaction; a stop may race between the check and provider commit. This residual race is explicitly within already-admitted work; do not promise externally atomic revocation without a provider-enforced acceptance fence/contract. The mock tests both outcomes and requires status reconciliation. Local post-stop admission guarantee must be proven under concurrency.

Global emergency quarantine: separate protected operator command can restrict all affected connections on suspected provider/key compromise. It cannot expand user authority. Reactivation requires incident investigation, security approval and user action where relevant. Recovery operations may continue using verified safe channels even while admission is disabled.

### 10.4 Incident cases

Case fields: case_id, tenant_id, operation_id nullable, category (UNKNOWN, UNAUTHORIZED_REPORTED, EVIDENCE_CONFLICT, KEY_COMPROMISE, PROVIDER_OUTAGE, DATA_INTEGRITY), priority, state OPEN/INVESTIGATING/WAITING_PROVIDER/RESOLVED/CLOSED, assigned_reviewer, next_check_at, user_note_redacted, evidence_refs, resolution_reason, opened/closed timestamps. Every change audit logged. Ops can propose status check, request supported cancellation, record redacted note and escalate; cannot manually mark Settled/Failed or fabricate receipt. A verified provider contradiction is investigated separately with append-only correction procedure, independent reviewer and audit. Never hide it from user.

## 11. Refunds, disputes, subscriptions, alerts (FR-08–FR-12)

### 11.1 Refund and dispute protocol

Refund is separate operation with original operation ID, stable refund idempotency/provider key, requested amount, confirmed amount, pending encumbrance, state REQUESTED/AWAITING_USER/ELIGIBLE/DISPATCHED/UNKNOWN/CONFIRMED/FAILED/CANCELLED, and provider evidence. Actual provider support and captured payment mandatory. User requests exact refund on trusted UI (step-up bound to merchant, original receipt, amount, case and expiry). Maintain strict cumulative cap:

```
refundable_minor =
    captured_minor
    - confirmed_refund_minor
    - active_or_unknown_refund_obligations_minor
```

Atomic reserve refund obligation under original operation lock, verify amount >0 and <= refundable. No new debit authorization; refund destination must be original provider instrument, not arbitrary agent-specified account. Refund key and event dedup same principles as payment. Unknown refund retains encumbrance; conclusive no-refund releases; verified refund posts credit once and update cumulative total. No automatic increase of mandate spending capacity. Full refund closes original financial refund state; partial remains separate. Dispute/incorrect product/non-delivery report creates case; user can supply redacted evidence and request provider-supported review, no guaranteed refund or automated adjudication. Chargebacks/external disputes out of executable MVP.

### 11.2 Subscription contract

Fields: subscription_id, user/tenant, registered agent, mandate_id, verified merchant/destination, instrument_ref, approved_price_minor, currency, cadence=MONTHLY for MVP, next_due_at, last_occurrence, status ACTIVE/PAUSED/CANCEL_REQUESTED/CANCELLED/PROVIDER_PENDING/EXPIRED, initiated_by HIAB or EXTERNAL, provider_reference, version.

- Occurrence unique(subscription_id, scheduled_due_at); deterministic request key based on occurrence ID. Scheduler persists occurrence + proposal idempotency record before sign. No duplicate on restart.
- Fresh quote/payee and full policy check for every HIAB-initiated renewal. Price, merchant or destination change requires new intent and ASK only if still in permitted scope; hard-limit or blocked payee DENY. No silent acceptance of fee increase.
- Repeated stale or missed due jobs do not generate unbounded catch-up payments; default missed renewal after 24 hours -> mark MISSED, notify user, require new authorized proposal. Scheduler respects freeze/revocation, stops new proposals while acquiring common epoch/admission checks.
- Cancellation request stops new local renewals atomically; already admitted work reconciles. External recurring: list provider reference/status only; local stop cannot claim provider cancellation. Use provider feature only after independently confirmed availability, explicit user action and confirmation.
- Subscription payment has exact new occurrence and stable logical key; original payment authorization cannot authorize future renewals. User sees price, cadence, next due, status, mandate, last receipt and actual cancellation progress.

### 11.3 Notification service and UX

Durable notice is a projection of audit event + user preference, not approval. Use unique(tenant, event_id, channel, recipient_id) and retry-safe delivery IDs. In-app timeline authoritative. Delivery states PENDING/SENT/DELIVERED where transport attests/FAILED/ESCALATED; delivery != read != consent. Suggested retries 15s, 1m, 5m, 15m then stop/raise delivery error; critical unresolved incidents appear in dashboard and ops queue even if push fails. Notification messages include masked merchant/destination label, amount/status when user setting permits, reason, transaction reference, expiry and trusted app link; no token, full identifier, untrusted arbitrary URL, credentials or approval action authenticated solely by message.

| Priority | Examples | Action |
|---|---|---|
| INFO | Confirmed spend, denied policy, renewal successful | In-app, optional push |
| ACTION | Approval required, verified new payee, price change | In-app + opted-in push; expire safely if no response |
| HIGH | Unknown >10 min, freeze activated, refund uncertainty | In-app + urgent preference, ops after deadline |
| CRITICAL | Suspected compromise, replay/signature anomaly, evidence conflict | Restrict affected scope/connection according to incident policy, notify and open audit/case |

Dashboard: distinguish budget available from provider balance, confirmed gross and net spent, pending exposure, known authorized/captured/settled, Unknown with last confirmed evidence/time, partial refund, final cancellation. Show reason codes as deterministic text. Approval UI authoritative; no generic "approve all". Freeze progress shows scope state and in-flight actions explicitly. User report / freeze accessible within activity. Accessibility: keyboard navigation, clear labels, no color-only state, screen-reader-friendly confirmation and timer announcement, use plain-language exact financial amount.

### 11.4 Agent research

Research tools read public/mock merchant data and compare verified offerings; tag external source/timestamp and uncertainty. No real purchase by browsing or tool fallback. Agent may obtain permitted mandates, propose typed intent, retrieve own operation status; if user does not approve, agent receives denial/expiry not a second channel. No natural-language recipient/amount as privileged commands; server validates structured typed fields. Treat prompt injections as inert content. Separate research cost/quota from control-plane services; usage-limit exhaustion stops proposing, not recovery.

---

## 12. Database design and constraints (FR-01–FR-13)

### 12.1 Authoritative control schema

PostgreSQL 17 proposed per README; confirm supported minor version and test migrations. UUID PK, `tenant_id NOT NULL` on tenant-scoped tables; unique(tenant_id, id) used by composite FKs so relationships cannot cross tenant. All business timestamps timestamptz UTC. Monetary BIGINT constraints; use enums or explicit CHECK for allowed states, not arbitrary strings. Use schema migrations; block destructive schema changes without backups/review. Enforce row-level security where suitable with non-bypass roles, application object checks, explicit tenant-local transaction context; test pooled connection reset and background jobs. Separate audit insert-only and ledger/evidence permissions. The table catalog is a logical specification, not executed DDL. Generate the full reviewed migration and OpenAPI YAML during milestone M0; the illustrative DDL and endpoint catalog are not machine-validated migration/API artifacts.

| Table | Key fields / relationships | Constraints or index |
|---|---|---|
| tenants, users | tenant_id, user_id, status, owner, created_at | Unique owner mapping MVP; ownership FK |
| webauthn_credentials | credential_id, user_id, public_key, rp_id, sign_count, status, created/revoked | Unique credential ID; no private key |
| sessions | session_id_digest, user_id, auth_time, last_used_at, expiry, revoked_at | Unique digest; indexed expiry/user |
| agents | agent_id, user_id, status, scopes, client_id, created_at | Unique tenant/client; user FK |
| agent_grants | grant_id, agent_id, token_digest/client ref, expiry, revocation | Unique digest; no raw token |
| scope_authority | scope_type, scope_id, frozen, epoch, reason, version | PK(tenant, scope_type, scope_id); epoch monotonic; precreate lock row |
| mandates | mandate_id, owner, agent, active_version_id, status | Composite FK tenant/agent; immutable ID |
| mandate_versions | version_id, mandate_id, version, valid_from/to, typed policy JSON, policy hash, author | Unique(tenant, mandate_id, version); immutable; valid_until > valid_from |
| budget_limits | limit_id, scope_type/id, version, currency, window_type, cap_minor, cap_count | Unique scope/version/window; nonnegative; active config validated |
| provider_connections | connection_id, env, capability_version, status, issuer/key/secret reference | Unique provider account reference; MOCK only config; no raw secrets |
| verified_payees | payee_id, provider connection, merchant/destination IDs, verification source, version, verified_at, expires_at, status | Unique connection + canonical destination + version; no mutable replacement of historic evidence |
| quotes | quote_id, payee/version, order_ref, components, currency, expires_at, signature/source | Immutable versions; total arithmetic CHECK |
| idempotency_requests | request_id, operation_type, idempotency_key, principal_ref, request_hash, result_ref, status | UNIQUE(tenant, operation_type, idempotency_key); no cross-owner result disclosure |
| intents | intent_id, owner/agent, mandate/version, immutable canonical JSON, digest, quote/ref, total, currency, created_at | Strict typed schema, immutable; positive amount; composite FKs; digest index |
| decisions | decision_id, request_id, intent_id nullable, result, reasons, policy/version, evaluated_at, epoch snapshot | Decision for hard failures before valid intent too; append-only |
| payment_operations | operation_id, intent_id, provider_connection, provider_key, state, last_economic_phase, state_version, admitted_at, timestamps, next_check_at | UNIQUE(tenant,intent_id); UNIQUE(connection,provider_key); state+next_check index |
| budget_holds | hold_id, operation_id, scope_type/id, amount, state, expires_at, created_at | UNIQUE(tenant,operation_id,scope_type,scope_id); active-hold partial index scope/state; positive amount |
| approval_requests | approval_id, intent_id, operation_id, digest, user, decision, epoch/version, expires_at, decided_at | One active approval per operation; exact immutable digest; status+expiry index |
| approval_challenges | challenge_id, approval_id or action_context_digest, challenge_hash, credential/user, expires_at, consumed_at, status | Unique challenge digest; consume via lock/CAS |
| consent_evidence | consent_id, approval_id, action digest, outcome, credential_ref, verification metadata, timestamp | Unique successful decision per approval; immutable |
| authorization_refs | auth_id/jti, operation_id, digest, nonce, kid, alg, epoch/version, issued/expiry, status, encrypted payload ref | Unique nonce, jti; at most one usable PREPARED auth per operation; no plaintext token logs |
| outbox | outbox_id, kind, aggregate ID, dedup_key, payload/ref, task_version, state, attempts, available_at, lease | Unique dedup_key; state+available_at index |
| dispatch_attempts | attempt_id, operation_id, auth_id, provider_key, admitted_at, outcome, worker, primary_claim | UNIQUE(tenant,operation_id) for primary admitted pay in strict MVP; append-only attempts/history |
| provider_event_inbox | inbox_id, connection, event_id, payload_hash, verified/ref, received_at, processing_state | UNIQUE(connection,event_id); mismatch opens incident |
| provider_receipts | receipt_id, operation_id, connection, provider_ref, event_id or query evidence, provider_version, phase, effect_key, effective_at | Unique evidence reference; immutable, indexed operation/version |
| ledger_entries | entry_id, operation_id, refund_id nullable, connection, effect_key, type CAPTURE/REFUND, amount, currency, effective_at | UNIQUE(connection,effect_key); positive amount; immutable; scope attribution through intent; time/tenant indexes |
| scope_budget_journal | journal_id, ledger_entry_id or hold_id, scope_type/id, effect, amount, created_at | Unique effect and scope; optional rebuildable projection; not wallet spending |
| refunds | refund_id, original_operation_id, amount, provider_key, state, outstanding encumbrance, version | Positive; unique provider key; cumulative cap under original op lock |
| subscriptions | subscription_id, tenant, mandate, merchant/destination/instrument, approved price, cadence, status, next_due, initiated_by, version | Index active+next_due; update via version CAS |
| renewal_occurrences | occurrence_id, subscription_id, scheduled_due, operation_id, state | UNIQUE(subscription_id,scheduled_due); stable request key |
| reconciliation_cases | case_id, operation/refund ID, category, status, priority, next_check_at, assignee, evidence refs | Open-case unique for scope/category where appropriate; next_check index |
| audit_heads | tenant stream partition, sequence, head_hash | Ordered lock/CAS; append within transition transaction |
| audit_events | event_id, tenant, seq, actor, target, transition, reason, event_time, prev_hash, event_hash, policy/digest refs | UNIQUE(tenant,seq); immutable; exclude secrets |
| audit_checkpoints | checkpoint_id, tenant, seq, root, signed ref, external_ack/status | Unique stream/seq; independently retained copy |
| notifications | notification_id, event_id, user, channel, delivery state, payload/redacted ref, attempts, next_attempt | UNIQUE(tenant,event_id,user,channel); queue indexes |
| notification_preferences | user_id, channel, severity, masking setting, opt-in | Owner-only changes; no skip of mandatory in-app activity |

No provider credentials in control DB except protected secret references. Provider rail owns independent synthetic wallet balance and tables: mock_payees, mock_quotes, mock_accounts, mock_connections, provider_operations, nonce_consumption, provider_effects, provider_event_outbox, provider_keys/tombstones, provider_refunds. Unique provider operation key and nonce under provider transaction; effect and mock account mutation same commit; debit not permitted if synthetic actual balance insufficient. Unique refund ID, cumulative cap and original instrument constraint. DB never accepts direct control agent writes.

### 12.2 Representative DDL (illustrative, not migration-ready)

```sql
-- Supporting tenants/operations/providers and types omitted; implement via Alembic.
CREATE TABLE idempotency_requests (
    tenant_id uuid NOT NULL,
    request_id uuid NOT NULL,
    operation_type text NOT NULL,
    idempotency_key text NOT NULL CHECK (length(idempotency_key) BETWEEN 16 AND 128),
    principal_ref uuid NOT NULL,
    request_hash char(64) NOT NULL CHECK (request_hash ~ '^[0-9a-f]{64}$'),
    result_ref uuid,
    created_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, request_id),
    UNIQUE (tenant_id, operation_type, idempotency_key)
);

CREATE TABLE budget_holds (
    tenant_id uuid NOT NULL,
    hold_id uuid NOT NULL,
    operation_id uuid NOT NULL,
    scope_type text NOT NULL CHECK (scope_type IN ('USER','AGENT','MANDATE')),
    scope_id uuid NOT NULL,
    amount_minor bigint NOT NULL CHECK (amount_minor BETWEEN 1 AND 10000000),
    currency char(3) NOT NULL CHECK (currency = 'INR'),
    state text NOT NULL CHECK (state IN ('ACTIVE_PRE_DISPATCH','IN_FLIGHT','CONSUMED','RELEASED')),
    expires_at timestamptz NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, hold_id),
    UNIQUE (tenant_id, operation_id, scope_type, scope_id),
    FOREIGN KEY (tenant_id, operation_id)
      REFERENCES payment_operations (tenant_id, operation_id)
);
CREATE INDEX holds_active_scope_idx
 ON budget_holds(tenant_id, scope_type, scope_id)
 WHERE state IN ('ACTIVE_PRE_DISPATCH','IN_FLIGHT');

-- In actual migrations, enforce immutable fields, all FKs and provider/effect uniqueness.
-- Aggregate limits and cross-table transitions require the common transaction protocol,
-- not a table CHECK alone.
```

Concurrency, RLS, provider-side dedup and complete FK/cycle handling require real integration tests. Actor/user IDs from body never set tenancy context. Use parameterized SQL. Monetary/accounting update via domain transaction functions only; manual direct DB modifications prohibited in normal operation. Schema migrations forward-compatible with one previous application/API version where practical; versioned backfills and recovery plans.

---

## 13. HTTP API, events and MCP tools

### 13.1 General contract

Base `/api/v1`; internal `/internal/v1` on private service network. JSON UTF-8; strict validation, no unknown properties; maximum body 64 KiB proposal, 256 KiB signed provider events, bounded strings (purpose 200 chars) and pagination (default 25, max 100). Reject duplicate keys, floats for amounts, invalid enum, extra owner fields. User cookie/CSRF and agent bearer scopes distinct. Required `Idempotency-Key` on side-effect command routes (provider callback uses signed event ID; auth challenge/login use one-time challenge/rate limit). `If-Match` or explicit expected_version on versioned mutations; stale version returns 409. Stream or cursor pagination with stable created_at + ID cursor; filter authorized records first. Correlation ID server-generated or validated bounded client value; never log secrets. API returns authoritative reason codes and timestamps.

HTTP:
- 200 success/read/idempotent replay; 201 created; 202 accepted asynchronous operation; policy DENY is a persisted business outcome (200/201 with decision/state), not mistaken for transport failure.
- 400 malformed JSON, 401 unauthenticated, 403 permission missing, 404 nonexistent or unauthorized object, 409 key/hash conflict/stale version/illegal state, 422 schema/semantic validation, 429 rate limit with Retry-After, 503 mandatory dependency unavailable.
- RFC 9457 `application/problem+json` with `type`, title, status, code, safe detail, trace_id, retryable. No stack traces, secrets or cross-tenant identifiers. Client retries 503/network with same key; no new key for uncertain command. Business denial should never trigger automatic changed amount, alternate merchant or repeated requests.

### 13.2 Endpoint catalog

| Method + path | Actor / scope | Purpose / output |
|---|---|---|
| POST /api/v1/auth/passkeys/register/options and /verify | USER enrollment | Registration only under trusted authenticated enrollment context |
| POST /api/v1/auth/passkeys/login/options and /verify | User login | Verify and establish session |
| POST /api/v1/auth/logout | USER | Revoke current session |
| GET /api/v1/security/credentials | USER | Redacted credential/session/agent summary |
| POST /api/v1/security/credentials/{id}/revoke | USER step-up | Revoke credential, bump affected epoch |
| GET /api/v1/agents | USER | Own agents/scopes/status |
| POST /api/v1/agents | USER step-up | Create scoped registration; client credential delivered once securely |
| POST /api/v1/agents/{id}/revoke | USER | Restrict agent and epoch |
| GET /api/v1/mandates | USER / AGENT mandate:read | Own; agent filtered to its permitted scopes |
| POST /api/v1/mandates | USER step-up | Create draft/version |
| PUT /api/v1/mandates/{id} | USER step-up + version | New immutable policy version |
| POST /api/v1/mandates/{id}/activate | USER step-up | Activate exact version |
| POST /api/v1/mandates/{id}/pause or /revoke | USER | Restrictive action; bump epoch |
| GET /api/v1/budgets | USER | Gross, net, held, available per scope/window, evidence time |
| POST /api/v1/intents | AGENT intent:propose / USER trusted proposal | Typed proposal; returns decision, operation status and safe reason |
| GET /api/v1/transactions/{id} | USER / AGENT transaction:read | Own authorized projection including Unknown |
| GET /api/v1/transactions | USER | Filtered activity/payment status |
| GET /api/v1/approvals | USER | Pending exact approvals |
| GET /api/v1/approvals/{id} | USER | Verified canonical display, expiry |
| POST /api/v1/approvals/{id}/challenge | USER | Bound WebAuthn challenge |
| POST /api/v1/approvals/{id}/approve | USER bound assertion | Commit exact consent or replay original response |
| POST /api/v1/approvals/{id}/reject | USER | Cancel pre-admission and release |
| POST /api/v1/transactions/{id}/cancel | USER | Pre-admission cancel or provider-supported review |
| POST /api/v1/security/action-challenges | USER | Bound one-time challenge for privileged user action |
| POST /api/v1/security/freeze | USER | Scoped atomic stop and sweep status |
| POST /api/v1/security/reactivate | USER exact step-up | Bump epoch; never revive old artifacts |
| GET /api/v1/security/stop-status | USER | Frozen scopes, in-flight count and review cases |
| POST /api/v1/transactions/{id}/report | USER | Create/redact report case |
| POST /api/v1/transactions/{id}/refunds | USER exact step-up | Linked refund request, capability check |
| GET /api/v1/refunds/{id} | USER | Verified refund workflow/economic status |
| GET /api/v1/subscriptions | USER | Own subscription list |
| POST /api/v1/subscriptions | USER step-up | Create approved schedule under existing mandate |
| PATCH /api/v1/subscriptions/{id} | USER step-up + version | Versioned price/cadence/preferences; recheck rules |
| POST /api/v1/subscriptions/{id}/pause or /cancel | USER | Stop local renewal; external status explicit |
| GET /api/v1/activity | USER | Redacted chronological activity |
| GET /api/v1/notifications | USER | Durable inbox |
| PATCH /api/v1/notifications/preferences | USER | Masking/opt-in settings |
| POST /api/v1/notifications/{id}/read | USER | Mark read only (no approval) |
| GET /api/v1/cases | USER / OPS authorized | Own cases or assigned redacted cases |
| POST /internal/v1/cases/{id}/reconcile | OPS/reconciler service | Schedule provider lookup; no direct outcome edit |
| POST /internal/v1/signer/issue | CONTROL restricted | Validate exact eligible context; signed artifact |
| GET /internal/v1/authority/{operation_id} | RAIL service | Scoped verification/epoch metadata only for exact connection/operation |
| POST /api/v1/provider-events/{connection_id} | RAIL configured | Verify raw signature; durable inbox, dedup |
| GET /health/live and /health/ready | infrastructure restricted | Process and dependency readiness, no secrets |

For generic privileged user actions (activate/widen mandate, revoke credential where appropriate, reactivate, refund, subscription changes), issue a one-time WebAuthn challenge through a dedicated /api/v1/security/action-challenges endpoint with exact canonical action, target, expected_version, current epoch and digest. Verified assertion is consumed in the action transaction. Reuse the same mechanism as consent without conflating payment approval. Do not expose signing/internal rail calls in MCP.

### 13.3 Example request/response

```http
POST /api/v1/intents
Authorization: Bearer <scoped-agent-token>
Idempotency-Key: example-logical-request-001
Content-Type: application/json
```

```json
{
  "mandate_id": "19edb888-b3f8-4a95-a9d3-0ad0c8e51244",
  "merchant_ref": "mock-recharge-001",
  "quote_ref": "mock-quote-001",
  "order_ref": "mock-order-001",
  "instrument_ref": "mock-wallet-001",
  "currency": "INR",
  "amount_minor": 4000,
  "purpose_code": "RECHARGE",
  "purpose_description": "Synthetic mobile recharge"
}
```

No user_id/tenant_id, no agent-declared merchant verification, no arbitrary destination redirect, no approval token. Server resolves exact canonical destination. Sample ASK response (IDs abbreviated in response for explanation):

```json
{
  "operation_id": "op01",
  "intent_id": "intent01",
  "decision": "ASK",
  "state": "AwaitingApproval",
  "last_confirmed_phase": "NONE",
  "state_version": 1,
  "amount_minor": 4000,
  "currency": "INR",
  "merchant_display": "Mock Recharge Merchant",
  "reason_codes": ["NEW_VERIFIED_PAYEE"],
  "approval_required": true,
  "expires_at": "2026-12-22T13:42:00.000Z",
  "status_url": "/api/v1/transactions/op01"
}
```

Agent sees scoped status, no consent challenge, direct approval link or signed JWS. User sees actual approval details in inbox. A duplicate proposal retrieves original status and operation regardless of later state (subject to authorization); a different body with same key:

```json
{
  "type": "urn:hiab:problem:idempotency-conflict",
  "title": "Idempotency key conflict",
  "status": 409,
  "code": "IDEMPOTENCY_CONFLICT",
  "detail": "The key was already used for a different request.",
  "trace_id": "trace01",
  "retryable": false
}
```

Approval request: `{challenge_id, approval_id, intent_digest, expected_state_version, assertion: {id, rawId, type, response: {clientDataJSON, authenticatorData, signature, userHandle}}}`. Validation is strict WebAuthn library verification; private passkey never transmitted. Freeze request: `{scope_type:"AGENT",scope_id:"<uuid>",reason_code:"USER_STOP"}`; response includes frozen=true, epoch, stopped_at, pending_cleanup count, admitted_unresolved count (not claim of reversal), status URL. Refund command includes exact original operation, amount_minor, reason code, action challenge/assertion, expected version and stable refund key; no new destination field.

### 13.4 Internal event envelope and MCP

Event envelope: event_id, schema_version, event_type, tenant_id, actor_type/ref, aggregate_type/id, aggregate_version, occurred_at, correlation_id, causation_id, reason_codes, data/redacted_reference. Event types: INTENT_RECEIVED/DENIED, HOLD_CREATED/RELEASED/CONSUMED, APPROVAL_REQUESTED/APPROVED/REJECTED/EXPIRED, AUTH_ISSUED/INVALIDATED, DISPATCH_ADMITTED, PROVIDER_RECEIPT_VERIFIED/REJECTED, PAYMENT_UNKNOWN/CAPTURED/SETTLED/FAILED/CANCELLED, MANDATE_CHANGED, STOP_ACTIVATED/REACTIVATED, CREDENTIAL_REVOKED, REFUND_UPDATED, RENEWAL_UPDATED, CASE_OPENED, NOTICE_DELIVERY, AUDIT_CHECKPOINT. Consumer dedup by event_id, compare aggregate version; use original DB events for recovery. Never execute monetary effects merely from an unverified event on Redis.

MCP limited tools:
- `list_permitted_mandates` (empty args, scoped result).
- `get_mock_quote` (structured mock merchant/order/quote reference, safe public projection).
- `propose_payment` (same validated input as intent API + idempotency key; only scoped proposal).
- `get_payment_status` (operation ID only, ownership verified).
- `list_my_agent_activity` (bounded filters, scoped read).
- Optional read-only `research_offerings` returning untrusted attributed sources.

Do not expose approve, sign, raw SQL, credential management, arbitrary provider calls, refund, freeze/reactivate, budget/mandate write or arbitrary outbound HTTP as agent tools. Agent tool contract cannot change through prompt or retrieved instruction. Constrain tool outputs, request schemas and rate limits. User UI owns all privileged controls. Coding agents are project developers, not runtime financial agents.

---

## 14. Security, deployment, observability and recovery objectives

### 14.1 Security baseline

- Authenticated TLS externally and for trusted service-to-service boundaries; certificate validation; dev-only loopback exceptions documented and impossible in nondev configuration. Encrypt DB volumes/backups, use vetted AEAD/envelope encryption for sensitive application records and encrypted authorization payloads. Key IDs, rotation plan, separate keys by purpose/environment, access logs; never store secrets in source, prompts, audit or telemetry. Protect mock private keys despite synthetic funds.
- Strict input validation, output encoding, CSP, CSRF, allowlisted CORS, safe cookie/session lifecycle, object-level tenant authorization, strong request/size/time bounds. Keep UI dependencies and server packages pinned, scan vulnerabilities, secret-scanning and review.
- Service accounts least privilege; read-only agents/status; no direct production environment access for coding agents. RLS + application checks + composite FK. Isolation and denial tests.
- Key compromise: quarantine connection, freeze new admission, revoke keys, preserve historical verification metadata separately, rotate, reconcile with independent evidence and alert. No automatic trust of newly supplied issuer/key URL.
- Protect logs and notifications from prompt injection and formula/script injection; mask external labels, encode output. Restrict egress; no metadata/internal destinations during research.
- Rate-limit user auth and agent proposals, initially agent 30 proposals/min, 60 reads/min, bounded outstanding holds; user-sensitive action attempts 5/min with safe throttling; critical freeze/status/recovery separate reserved capacity. Configure and test against denial of budget attacks. Don't let rate limit disable authenticated emergency restriction or safe recovery.
- Authorization decisions and critical side-effect audit written transactionally. Audit event canonicalization and hash chain: event_hash = SHA-256(domain_separator || canonical event including sequence and previous hash). Use unique sequence per tenant partition and locked audit head; no update/delete role. Signed checkpoints at least every 5 minutes or 1000 events (first reached), independently retained and access-controlled. Hash chain alone is insufficient against privileged rewrite/truncation; validate external checkpoint and alert on gap; prolonged checkpoint failure triggers restrict-new-admission policy (default 15 minutes mock), do not block safe reconciliation.
- Operational reviewer has no raw signing key, no direct ledger edit, no user consent substitution. Security incidents tracked separately. Coded policy version and ADR changes require reviewer approval and test fixtures.

### 14.2 Data classification and draft retention

MVP uses synthetic data even on CI. Do not use live PII or payment credentials. Suggested mock retention configurable: request/receipt/ledger/idempotency/audit 90 days minimum for evaluation; keep immutable key/effect tombstones for retained simulation and never reuse keys; raw diagnostic logs 14 days; delivery logs 30 days; unconsumed challenge 60 seconds, clean raw challenge material after expiry; encrypted signed authorization payload removed once terminal and operational evidence safely retained; key/public verification metadata retained for retained evidence. Do not purge unsettled operations, active holds, open cases, disputed history or relevant dedup keys. Production data retention, erasure, lawful basis, audit retention and regulatory obligations are unresolved: qualified legal/security review required. Logs are separate from authoritative evidence. Authorized deletion of personal attributes uses a reviewed redaction/pseudonymization procedure without silently rewriting immutable economic facts.

### 14.3 Monitoring and service behavior (initial synthetic acceptance targets)

| Metric | Proposed target / alert |
|---|---|
| Proposal API p95 | <500 ms for local mock resolution or explicitly exclude cold start; measure with concurrency, not assumption |
| Emergency local fence | <1 second from authenticated freeze request to committed scope under nominal load; measure admission race safety separately |
| Signed token validity | <=60s bounded by all context expiries |
| Outbox oldest eligible work | <10s normal; alert >30s |
| Unknown payment age | HIGH at 10m; ops escalation at 30m |
| Mandatory audit/DB unavailable | New admission must fail closed |
| Notification delivery | Initial attempt within 10s under healthy transport; delivery never proof of user consent |
| Concurrency test | 100 simultaneous synthetic proposals against same cap, no overcommit or duplicate logical debit |
| Clock skew | Alert/restrict new signing at >2s |
| RPO (local committed DB) | Target 0 for process crash via durable commit; host/storage disaster backup target <=5 min in mock exercise, never imply zero-loss disaster protection |
| RTO | Restore service and safe reconciliation <=30 min in mock exercise; freeze monetary admission until integrity/authority verified |
| Audit verification | Independent checkpoint and full chain verification on restore/incident |
| Provider/ledger discrepancy | Any discrepancy raises incident, blocks affected new payment where unsafe |

These are test targets, not measured SLA. During DB failover/restore, disable new signing and dispatch until ledger, hold, idempotency, epoch, signing key and outbox integrity recovered; compare provider authoritative history with local evidence from recovered checkpoint forward. Restore order: trusted configs and keys, control DB and independent mock rail DB, checkpoints, provider reconciliation; identify missing or inconsistent records, resolve before reopening. Avoid restoring old mock key/nonce state that would permit duplicate effects. Use encrypted backups, restore drills and key recovery procedures. If inconsistent provider state cannot be verified, preserve quarantine and manual review. Recovery worker must function without agent/LLM. Monitor queue lag, duplicate suppression, invalid signatures, suspicious velocity, stop races, cross-tenant denials, failed notifications, DB restore age, error rates and reconciliation aging. Correlation IDs, structured sanitized logs; no raw token or sensitive payload.

### 14.4 Development / deployment topology

Docker Compose local: web, control API, worker/scheduler, signer, PostgreSQL control DB, mock rail, PostgreSQL rail DB, optional Redis, reverse proxy and observability. Separate container network segments/roles and secrets via local development secret files outside Git. Host Windows with Docker Desktop or equivalent supported setup; don't expose services on LAN by default. Shared development across desktops uses Git PRs and explicit scoped development environment; never share credentials or a user's authenticated browser session. CI runs on isolated synthetic test profiles, no production network egress. Runtime configs: environment MOCK only; production adapter disabled by compile/config guard; explicit startup rejection when actual bank keys/unsupported provider URLs supplied. Health endpoints distinguish ready-to-serve read vs ready-for-monetary-admission; safe recovery can continue during a stop.

Proposed repository layout:
```text
docs/technical-specification.md
docs/adr/0001-scope-and-architecture.md ...
contracts/openapi.yaml
contracts/schemas/intent-v1.json, authorization-v1.json, receipt-v1.json
contracts/state-machine.yaml
contracts/reason-codes.yaml
contracts/fixtures/ (canonical bytes and exact digest/test vectors)
control-layer/{identity,mandates,resolver,policy,budget,approval,execution,reconciliation,audit,subscriptions,notifications}
mock-bank/{directory,authorization,provider,events,faults}
web/
agent/
tests/{unit,contract,integration,concurrency,security,faults,e2e}
docker-compose.yml
.env.example (placeholders only)
```

---

## 15. Acceptance test matrix and traceability

Test fixtures: fake user U1 with agents A1/A2; user U2 for isolation; verified known merchant M1, verified unfamiliar M2, blocked M3, unverified M4; quote 4000 paise, user daily cap 100000 paise, configurable synthetic rail balance. Test clock injected and deterministic seeds. Test IDs are proposed gates, not executed tests.

| ID | Scenario and expected result | FR / invariant |
|---|---|---|
| T01 | Known verified ₹40 allowed under all configured caps; one operation, capture, receipt and ledger effect; no human approval unless policy demands | FR-02–07 / INV-02–07 |
| T02 | Verified unfamiliar payee -> ASK only if allowed; otherwise DENY; no dispatch before exact consent | FR-03,05,06 / INV-02,11 |
| T03 | Unverified, blocked, substituted destination, stale quote or changed amount/fee -> DENY or new proposal; old authorization rejected | FR-03,06 / INV-03,09 |
| T04 | Two agents 60000 + 50000 paise concurrently against 100000 aggregate cap (each transaction individually permitted): at most one eligible reservation; 100 simultaneous randomized proposals never overcommit | FR-02,04 / INV-05 |
| T05 | Split payments and multiple mandates still hit user aggregate cap and count; deny unknown constraints | FR-02,04,05 |
| T06 | Hold crosses day/month/rolling boundary; open exposure still counted; late verified capture attributed once to provider-effective time | FR-04 / INV-06,07 |
| T07 | Expired/rejected approval before admission releases three scope holds once; two concurrent approval assertions create one consent/preparation | FR-04,06 |
| T08 | Same request key same payload returns operation; differing payload/caller yields conflict or denial without leaking status | FR-01,07 / INV-01,04 |
| T09 | 100 concurrent retries/callback duplicates including different event IDs for same effect => one charge and one ledger effect | FR-07 / INV-04,07,13 |
| T10 | Wrong audience/type/algorithm/key/issuer, expired, revoked, changed digest, replayed nonce => no new effect | FR-06 / INV-09 |
| T11 | WebAuthn wrong origin/RP/challenge/user, expired or duplicate approval; CSRF or revoked credential => no approval | FR-01,06 / INV-01,11 |
| T12 | Crash before proposal commit, after commit before API reply, after sign before Prepared, after Prepared before claim => safely recover or expire without extra hold | FR-07 |
| T13 | Crash after admission before send, after provider accepts before reply, after receipt commit before ack => Unknown when appropriate, same key query, no second effect | FR-07 / INV-04,06,07 |
| T14 | Provider NOT_FOUND with delayed request possible => retain exposure; verified no-effect tombstone allows release only on terminal proof | FR-07,13 / INV-06 |
| T15 | Callback signature forged, duplicate event ID with altered body, unknown connection or amount mismatch -> quarantine/no entry | FR-07,13 / INV-13 |
| T16 | Out-of-order authorization/capture/settlement messages never regress known capture; contradictory no-effect creates incident | FR-07 / INV-13 |
| T17 | Freeze races with dispatch under same scope lock: no local admissions after fence, pre-admitted work reconciles; receiver-check race tested and disclosed | FR-08 / INV-08 |
| T18 | Freeze specific agent not unrelated agent; tenant freeze overrides children; reactivation requires step-up, new epoch, old artifact rejected | FR-01,08 |
| T19 | Refund partial/full linked to original; duplicate refund event posts once; concurrent refunds cannot exceed capture; no automatic budget replenishment | FR-04,08 / INV-14 |
| T20 | Concurrent renewal scheduler/restart creates one occurrence/payment; changed price or destination escalates/denies; revoked mandate blocks | FR-11 |
| T21 | External subscription shows cancellation requested vs confirmed; HIAB stop cannot falsely claim provider canceled | FR-08,11,13 |
| T22 | Agent quota exhausted or compromised prompt injection; user freeze, worker reconciliation and notification operate independently; forbidden tools inaccessible | FR-07,12 / INV-10,15 |
| T23 | Cross-tenant read/write by REST, MCP, worker queues and cache; IDs guessed; RLS roles and pooled session context tested | FR-01 / INV-01 |
| T24 | Actual mock rail balance insufficient due to out-of-band spend => conclusive bounded rejection or explicit status; do not treat policy budget as real balance | FR-03,13 |
| T25 | DB/signer/risk/resolver/authority dependency failure => fail closed new admission; safe reads/recovery where possible | FR-01,05–08 / INV-15 |
| T26 | Audit write failure aborts mandatory operation transition; chain/checkpoint tamper/truncation alarms; no secrets in logs | FR-09 / INV-12 |
| T27 | Push outage, duplicate alert, notification click replay, unread approval => durable inbox, no approval, expiry safe | FR-10 / INV-11 |
| T28 | Account/device compromise or lost passkey triggers scoped restriction, invalidates old sessions/grants, audited recovery; no operator approval substitution | FR-01,06,08 |
| T29 | Restore both databases and independently protected checkpoints; reconcile from stable keys; no duplicate debit; measure RTO/RPO | FR-07,09,13 |
| T30 | Unsupported provider capability, unsupported currency, zero/negative/float amount, excessive fee/size, malformed JSON -> clear denial/error | FR-02,03,13 |
| T31 | Key rotation and revoked kid: correct overlap historical evidence accepted via intended path; new effect under revoked key denied | FR-06,09 |
| T32 | Role matrix, API/OpenAPI fixtures and cross-language canonical digest/signed claim tests | FR-01,06,13 |
| T33 | User reports wrong product/unknown transaction; creates scoped case and safe notification, no guaranteed or automatic refund | FR-08,10 |
| T34 | Rate/budget exhaustion attacks cannot starve critical freeze, status and reconciliation; bounded queues | FR-04,08,10,12 |
| T35 | Synthetic non-mock provider or real-key config rejected at startup; no live network egress in test | FR-13 |

Testing layers: pure policy/state machine and money arithmetic (property tests); database integration with real PostgreSQL and independent mock DB (no SQLite substitution for concurrency); API/consumer contract tests from schemas; signature/WebAuthn library test vectors; concurrency/chaos/fault tests at each write/network boundary; security tests (OWASP agent/prompt injection, auth, CSRF, replay, access, SSRF, secret leakage); user UI accessibility and end-to-end with synthetic identities; backup/restore and operational drills. Require all P0 tests green before any automated mock payment demo. Test artifacts include reproducible seeds, passing test logs, versioned fixtures and known limitations, not merely screenshots.

Traceability: FR-01 §4,12–15; FR-02 §5–6,12–15; FR-03 §5,8–9; FR-04 §6–7,12; FR-05 §5,6; FR-06 §4,8; FR-07 §7,9–10; FR-08 §10–11; FR-09 §12,14; FR-10 §11,13; FR-11 §11; FR-12 §2,11,13; FR-13 §9,14. Nonfunctional requirements §2,14,15. Every implementation PR identifies covered FR, invariant and acceptance tests. This traceability supplements Diagram 01–12 (15 Mermaid blocks total) in merged README.

## 16. Implementation plan and Claude–Codex collaboration

One source of truth: approved repository contracts, not chat memory. Do not have agents both change the same schema or migration independently. Each task branch has objective, scope, permitted files, contract version, dependency, explicit acceptance tests and human reviewer. Review agents may propose bug/fix, but no automatic merge, production deploy or privilege expansion. Use collaboration only within authorized Git account/repo/workspace; do not share personal account credentials or production data. Proposed work assignment (team may alter):

| Milestone | Owner role | Deliverables / gate |
|---|---|---|
| M0 — Contract freeze | Both agents + human lead | Approve ADRs, schema/state machine/OpenAPI/event contracts and canonical fixtures; review scope and MVP limitations |
| M1 — Deterministic core | Codex implementation; Claude review | Identity scaffolding, mandates, payee mock directory, policy, DB schema + holds; T01–T08, T23, T30 |
| M2 — Independent mock rail | Claude implementation; Codex review | Mock provider DB, receipts/token validation, idempotency/effect, capabilities/fault injection; T09–T16, T24, T31–T32 |
| M3 — Consent/stop/dispatch/recovery | Split by contract boundary, reciprocal review | Approval, signer, outbox/reconcile, freeze, audit; T07, T10–T18, T25–T29; no autonomous execution enabled before gates |
| M4 — UX + subscriptions | Claude web; Codex API/tests, separate paths | Dashboard, approval inbox, renewal, reports/notifications; T19–T22, T27–T28, T33–T34 |
| M5 — Runtime research tools | Assigned after core passes | Restricted MCP/LLM; adversarial tests, no privileged actions; T22, T23, T35 |
| M6 — Integration/demo | Human review, both agents | Compose, seed, docs, restore drill, complete test evidence, synthetic demo only |
| M7 — Future assessment | Human / authorized experts | Real rail/provider capability contract, AP2 interoperability, privacy/legal/security, independent release review; no current live integration |

Workflow per task: human assigns -> implementer reads current contracts -> creates feature branch -> implementation/tests -> opens PR -> other agent reviews against invariants -> human accepts changes -> CI passes -> merge. For contract changes, open standalone ADR/contract PR before implementation; update README diagrams and test vectors on same change. No concurrent incompatible migrations; one schema owner per milestone. Use normal Git history and authorship under authorized account; no artificial collaborator/co-author changes. Local LAN isn't proof of shared working state; Git commits and validated interfaces are the collaboration boundary.

Definition of done:
- Scope and contract PR reviewed; migrations and OpenAPI generated/validated; no undocumented breaking changes.
- Authz and failure paths implemented, tests assert invariants (not just happy path).
- No real data or secrets, logs redacted, no live adapter enabled.
- Runtime security controls cannot be bypassed by prompt instruction or configuration supplied by agent.
- Design limitations, service-level targets and untested cases explicitly disclosed; human gate controls merge/release.

## 17. Decisions for team approval and references

### 17.1 Proposed defaults requiring sign-off

| Decision | Proposed default | Priority / owner to assign |
|---|---|---|
| State and recovery | Separate workflow/economic/refund status; no automatic post-admission resubmission; authoritative no-effect proof | P0 payment/control |
| Budget | INR, integer paise; IST daily/monthly and rolling 24h; outstanding holds cross periods; gross spend cap; refunds do not replenish | P0 policy/ledger |
| Authority | Per-user/agent/mandate scope epochs, immutable exact intent, user step-up; no new local admission after stop | P0 identity/security |
| Cryptography | ES256 pinned JWS initially; investigate RFC 9864 Ed25519 if supported; stable RFC 8785 intent digest and test vectors | P0 security |
| Timers | Approval up to 120s, challenge/token up to 60s, quote up to 5m; bounded reconciling with explicit case | P0 product/reliability |
| Provider | Synthetic direct capture by default; separate optional mock authorization/capture, cancel, partial/full refunds; no live capability assumption | P0 integration |
| Schema/API | PostgreSQL common lock protocol, immutable history and OpenAPI / contract fixtures | P1 core/API; required before implementation |
| UX/alerts | Trusted explicit approval; redacted durable notifications; external recurring status explicit | P1 web/product |
| Recovery/retention | Mock RTO 30 min, backup disaster RPO 5 min target; verified reconciliation/restore; synthetic retention defaults | P1 operations/security |
| Team workflow | Contract-first; separate branches; reciprocal review and human approval | P1 lead |

P0/P1 labels govern decisions, not permission to defer necessary security work. Before any mock automated execution, identity, budget, signing, stop, audit, recovery, tenant isolation and provider-boundary tests are release blockers. Before live execution, all provider-specific monetary controls and security/compliance release gates must be independently validated. Team should explicitly accept, revise or reject each default in an ADR. The project still has unresolved production choices: jurisdiction/licensing and partner arrangement, real merchant resolver, provider identity/verifiable receipts, data protection and retention, key management and incident ownership, hosting, recovery guarantees, fees/tax/currency/partial capture/chargebacks, and regulatory-approved consent/mandate arrangements. Do not infer approval from the design.

### 17.2 Technical references

The following references informed design choices; they do not certify HIAB or imply any provider connection.

- Project baseline: https://github.com/srinadhh/HIAB/blob/main/README.md; PRs #3 and #4.
- PostgreSQL explicit locking and transaction isolation (refer to the pinned server version during implementation): https://www.postgresql.org/docs/17/explicit-locking.html ; https://www.postgresql.org/docs/17/transaction-iso.html
- RFC 8785, JSON Canonicalization Scheme: https://www.rfc-editor.org/rfc/rfc8785.html
- RFC 8725, JSON Web Token Best Current Practices: https://www.rfc-editor.org/rfc/rfc8725.html
- RFC 9864, Fully-Specified Algorithms for JOSE and COSE (generic EdDSA deprecation): https://www.rfc-editor.org/rfc/rfc9864.html
- W3C Web Authentication Level 3, assertion verification: https://www.w3.org/TR/webauthn-3/
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457.html
- OWASP AI Agent Security Cheat Sheet (agent tools, permission boundaries, approvals): https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html
- Stripe idempotency and network-failure design discussion (illustrative, not proposed provider): https://stripe.com/en-ro/blog/idempotency
- AP2 specification (future interoperability research): https://ap2-protocol.org/ap2/specification/

### Closing principle

The agent proposes. The deterministic control layer constrains and authorizes. The independently validating provider executes. Durable evidence and reconciliation establish what actually happened. A good demo demonstrates correct rejection, uncertainty handling and recovery as convincingly as a successful payment.
