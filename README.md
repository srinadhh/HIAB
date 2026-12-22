# HIAB — An AI Agent You Can Trust With Your Money

**A user-controlled authorization, risk and recovery layer for agent-driven financial transactions.**

HIAB is an AI financial assistant that aims to help people manage subscriptions, research purchases and make payments within explicitly authorized limits. Its core product is the independent payment control layer that decides what an agent may do, produces verifiable authorization evidence, requests human consent when needed, prevents unauthorized or duplicate payments, and reconciles interrupted transactions.

> **Status: design and mock-payment prototype stage.** The architecture and technology stack below are proposed. No live bank, UPI, card or payment-aggregator integration is implied. Real-money deployment requires independent security testing, legal and compliance review, and appropriate authorized payment-provider arrangements.

## Contents

- [Objectives](#objectives)
- [Scope and design principles](#scope-and-design-principles)
- [Architecture](#architecture)
- [Functional requirements](#functional-requirements)
- [Transaction lifecycle](#transaction-lifecycle)
- [Security and threat model](#security-and-threat-model)
- [User experience](#user-experience)
- [Proposed technology stack](#proposed-technology-stack)
- [Repository layout](#repository-layout)
- [Development roadmap](#development-roadmap)
- [Acceptance criteria](#acceptance-criteria)
- [Interoperability and opportunities](#interoperability-and-opportunities)
- [Open design questions](#open-design-questions)
- [References](#references)
- [License](#license)

## Objectives

HIAB answers seven questions whenever an AI agent proposes a financial action:

| Question | HIAB's proposed mechanism |
|---|---|
| What is the agent allowed to do? | Versioned, user-controlled spending mandates with explicit scope, time and budget limits. |
| Is the destination correct? | Independent resolution and verification of the payee and payment destination. |
| Is human approval needed? | Deterministic allow / ask / deny policy engine, strengthened by risk signals. |
| How is consent proven? | Transaction-bound approval and short-lived, signed authorization evidence. |
| Can simultaneous or repeated requests overspend? | Atomic reservations, hierarchical budgets and idempotency. |
| What happens if something fails? | Durable execution, reconciliation, supervised cancellation and refund/dispute review. |
| How can a user stop or investigate it? | Emergency stop, notifications and tamper-evident activity history. |

The longer-term goal is to offer this infrastructure to consumers, agent developers, businesses and payment providers, without giving an LLM direct access to money or signing keys.

## Scope and design principles

- **The agent proposes; the control layer decides; the authorized adapter executes.** An LLM cannot grant itself additional permissions, override a denial, approve its own request or access bank credentials.
- **Deny by default.** Missing policy, invalid identity, an unverified destination, unavailable authoritative controls or invalid approval must prevent new financial execution.
- **User control first.** A user may view, amend, pause and revoke mandates. Sensitive changes require fresh, authenticated consent and must be recorded.
- **Risk can only restrict authority.** Statistical/ML signals may escalate a request from allow to ask or deny, never weaken a hard rule or enlarge an established mandate.
- **No direct live-money access in the MVP.** Synthetic users, INR balances and mock merchants only.
- **Uncertain is not failed.** Network failure does not prove payment failure. Do not blindly retry or release a reservation while the outcome is unresolved.
- **Reversibility has limits.** Unsubmitted actions may be cancelled; an external transfer or settled payment may require a provider-supported refund or dispute rather than rollback.
- **Explainability and privacy.** Decisions use consistent reason codes, minimal sensitive data and auditable evidence, rather than model-generated justifications.

## Architecture

```mermaid
flowchart TD
    U["User: mandate, approval, stop, activity"] --> UI["Trusted user interface"]
    A["Untrusted AI agent"] --> API["Scoped intent API / MCP"]
    UI --> ID["Authentication and consent"]
    API --> ID
    ID --> V["Independent payee and quote verification"]
    V --> P["Versioned policy and risk engine"]
    P --> B["Atomic budget reservation"]
    B --> D{"Allow / Ask / Deny"}
    D -->|Deny| N["Denial and notification"]
    D -->|Ask| H["Transaction-bound human approval"]
    H -->|Reject or expire| N
    H -->|Approve and revalidate| S["Isolated authorization signer"]
    D -->|Allow and revalidate| S
    S --> O["Durable outbox and execution worker"]
    O --> R["Mock payment adapter / rail"]
    R --> C["Verified receipts and reconciliation"]
    K["Persistent emergency stop"] --> P
    K --> S
    K --> O
    K --> C
    D --> L["Append-only event ledger"]
    C --> L
    L --> UI
    N --> UI
```

The authorization service, payment adapter and reconciliation worker are privileged components distinct from the AI agent. The agent receives status and constrained tools only. The user interface accesses a separate authenticated user-control surface. Trust boundaries are enforced through network restrictions, service identities, scoped credentials and database roles—not prompt instructions.

## Functional requirements

### FR-01 — Identity and access control

Authenticate users, agent clients, services and payment-provider connections independently. Derive the user/tenant identity from the authenticated principal, not the agent payload. Enforce ownership and least privilege on every operation. Agent credentials must be independently revocable; agents must not receive user passkeys, rail credentials or signing keys.

### FR-02 — Spending mandates and hierarchical policy

Each mandate specifies:

- Owner, agent ID, unique mandate ID, immutable version, active period and status.
- Currency, per-transaction cap, daily/monthly/rolling caps, maximum frequency and optional purpose constraints.
- Allowlisted or blocked verified merchants, destinations, payment instruments and categories (e.g. MCC).
- Human approval threshold and whether new beneficiaries or subscription changes are allowed.
- User-level and agent-level aggregate constraints applicable across multiple mandates.

All applicable constraints must pass; the strictest rule wins. Deny unrecognized constraint types. Editing, pausing or revoking a mandate creates a new version and invalidates outstanding authorization artifacts as required by the change. Do not treat one mandate's allowance as additional money above an aggregate cap.

Represent money as integer paise for INR, not floating-point arithmetic. Use ISO 4217 currency codes and explicitly define calendar and rolling-window accounting, including time zone and holds crossing boundaries.

### FR-03 — Independent destination verification

The AI supplies a proposed merchant/recipient, quote or order reference, amount and purpose. A trusted resolver verifies the actual destination through a mock directory or authorized provider data. Never accept an agent's claim about a merchant category, QR code, UPI ID or account as proof of identity.

Bind the canonical destination ID, merchant ID, quote/order reference, amount, currency and purpose into the immutable payment intent. Reject unverifiable or mismatched destinations; escalate verified but unfamiliar beneficiaries. Any destination, amount or quote change requires a new intent and re-evaluation. The adapter/receiver independently checks the same authorization data before execution.

### FR-04 — Atomic budget reservation and concurrency

Before issuing authorization or holding an approval request, atomically reserve the intended amount against user, agent and mandate limits. Use database locks or serializable transactions for the relevant budget scopes; retry serialization conflicts safely. Active reservations, dispatched transactions with uncertain outcomes and confirmed spend all count toward exposure.

Use a ledger, not a resettable in-memory counter. Define reservation expiry, period attribution and refund treatment. Release a hold only after a trusted terminal cancellation/failure or expiry before dispatch; a lost payment response cannot release funds. Prevent concurrent requests across different agents from overcommitting the same user's budget.

### FR-05 — Deterministic ask-or-go engine

Evaluate identity, destination verification, kill state, policy limits, time scope and reservation before risk classification.

| Outcome | Meaning |
|---|---|
| ALLOW | All hard constraints pass and no additional human approval is required. |
| ASK | All hard constraints pass but explicit human consent is required. |
| DENY | A required constraint fails, consent expires or a security control fails. |

Initial signals include new beneficiaries, unusual amounts/frequency, changed subscription price, destination changes and aggregate velocity. Use simple deterministic rules and explainable statistics first; model-based anomaly scoring is a later enhancement. Risk classification cannot override a denial. If a required risk component is unavailable, follow an explicit fail-closed or stricter escalation policy.

### FR-06 — Exact-intent consent and signed authorization

A trusted user surface displays the verified payee, destination, amount, currency, purpose, applicable mandate and reason for escalation. Approval uses step-up authentication (e.g. WebAuthn/passkey) against a fresh challenge bound server-side to the immutable intent digest and expiry. Authentication alone is not consent for arbitrary future payments.

Re-check active policy version, reservation, consent validity, payee and kill epoch immediately before token issuance and dispatch.

A proposed compact JWS (EdDSA/Ed25519 initially for HIAB's internal token scheme) includes:

- Issuer, audience, user, agent and unique request ID.
- Mandate and policy versions, kill/revocation epoch.
- Canonical payee and merchant identifiers, order/quote reference and digest.
- Amount in minor units, currency, purpose, approval reference where required.
- Issued time, short expiry, key ID and one-time nonce.

Keep signing keys outside the LLM environment; publish only public verification keys and support rotation. The mock rail verifies the signature, pinned algorithm, audience, expiry, approved payload, nonce and revocation/kill state before authorization. Persist nonce consumption and idempotency atomically at the receiver. A valid signature is not by itself proof of user consent: retain the bound consent evidence.

This is an internal authorization format, not a claim of AP2 conformance or bank acceptance.

### FR-07 — Idempotency, durable execution and reconciliation

Assign each logical operation an idempotency key scoped to the authenticated user/tenant and operation. Bind it to canonical request content; a duplicate returns the original result, while the same key with different parameters is rejected. Use provider-supported idempotency and a durable outbox to dispatch across service boundaries.

Persist intent, reservation and outbox record before contacting the rail. Verify incoming callbacks, deduplicate event IDs, and process valid state transitions even when delivery is delayed or out of order. Correlate signed or otherwise authenticated receipts with the exact request.

On power interruption, internet failure, agent usage-limit exhaustion or worker crash:

1. Recover persisted work, including outstanding reservations and execution attempts.
2. Classify lost or ambiguous responses as unknown, not failed.
3. Reconcile against the provider's authoritative status and receipt.
4. Safely retry only when the provider's contract establishes idempotency or a conclusive no-payment result.
5. Escalate unresolved cases for human review; never issue a fresh payment simply because a timeout elapsed.

Do not promise exactly-once delivery over a network. Aim for one logical payment through idempotent effects and authoritative reconciliation.

### FR-08 — Emergency stop and recovery

A user can freeze all or selected agents and mandates. Persist the kill state in the authoritative database; do not rely exclusively on an expiring cache flag.

- Prevent new requests, signing and dispatch after an authoritative stop.
- Invalidate outstanding tokens and pending approvals using revocation and policy epochs.
- Release eligible unsubmitted reservations; cancel authorized/unsettled payments if the rail supports cancellation.
- Reconcile dispatched or uncertain payments; a payment already in flight may still complete.
- Flag settled payments for user-directed refund/dispute review.
- Pause HIAB-controlled subscription renewals and identify externally scheduled mandates that require provider cancellation.
- Require authenticated, explicit reactivation and new authorization as applicable. Never automatically re-enable old permissions.

A live rail must support the relevant revocation/cancellation controls for strong stop guarantees. The application must explain limitations rather than imply settled money can be instantly recovered.

### FR-09 — Tamper-evident activity record

Record allowed, denied, escalated, expired, failed, unknown, cancelled, reconciled and settled attempts; record mandate changes, approvals, credential changes and kill-switch events.

Store structured event IDs, ordering/version, timestamps, authenticated actor, request and receipt references, policy versions, reason codes, status and next step. Implement append-only database permissions, canonical event serialization, hash chaining and independently retained signed checkpoints. A local hash chain alone does not prevent privileged rewriting or truncation. Minimize and redact personal data, tokens and payment credentials; design retention and deletion policies before live deployment.

### FR-10 — Notifications and unauthorized-transaction reporting

Offer an activity timeline and configurable in-app/push notifications for new payees, unusual attempts, approval requests and timeouts, amount changes, successful or failed payments, unresolved outcomes, subscriptions and permission modifications.

Each alert provides a transaction reference, verified merchant, amount, status and reason; where relevant include approve, reject, report, freeze or review actions. Notification delivery must not become the authority for approval. Require authentication at the trusted approval interface, prevent duplicate alerts and avoid secrets or unnecessary personal data in messages. Track delivery and escalation without silently treating unread alerts as consent.

### FR-11 — Subscription lifecycle

Maintain a user-visible list of agent-created subscriptions, merchant, price, billing cadence, next renewal and associated mandate. Each HIAB-initiated renewal receives a fresh policy check and fresh authorization. Escalate price or payee changes. Revocation prevents new HIAB-initiated renewals; externally initiated recurring payments require the appropriate provider-side pause/cancel path and confirmation. Report cancellation status transparently.

### FR-12 — Financial research and AI assistant

After the core controls are validated, provide a conversational assistant that compares options, explains subscription spending and prepares typed payment intents. Treat external websites, emails, documents and retrieved data as untrusted. The assistant may request payments, list its permitted mandates and retrieve appropriately scoped status/activity, but cannot alter mandates or operate privileged tools.

### FR-13 — Integrations and service boundaries

Build a mock payment rail first, with its own database, independent verification, payment states, simulated delays, signed webhooks and fault injection. Define a provider adapter interface that exposes explicit capabilities (authorization, capture, settle, cancellation, refund, query, idempotency). Unsupported features must not be simulated as real successes.

Explore AP2 and delegated-payment interoperability only after the trust model and internal schema are stable. A production adapter requires partner agreement, regulator/compliance assessment, security review and deployment controls.

## Transaction lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Denied: Invalid or outside mandate
    Proposed --> AwaitingApproval: Reservation created; ask
    Proposed --> Reserved: Reservation created; allow
    AwaitingApproval --> Reserved: Exact approval and revalidation
    AwaitingApproval --> Cancelled: Rejection, expiry or revoke
    Reserved --> Cancelled: Expiry or stop before dispatch
    Reserved --> Dispatched: Revalidated durable execution
    Dispatched --> Authorized: Rail authorization confirmed
    Dispatched --> Unknown: Ambiguous outcome
    Dispatched --> Failed: Definitive failure
    Authorized --> Captured: Rail confirmation
    Authorized --> Cancelled: Provider confirms cancel
    Authorized --> Unknown: Ambiguous outcome
    Captured --> Settled: Settlement confirmed
    Captured --> Unknown: Ambiguous outcome
    Unknown --> Unknown: No conclusive evidence; retain hold
    Unknown --> Authorized: Provider confirms authorization
    Unknown --> Captured: Provider confirms capture
    Unknown --> Settled: Provider confirms settlement
    Unknown --> Failed: Provider proves failure
    Unknown --> Cancelled: Provider proves cancellation
    Settled --> RefundReview: User raises dispute or stop review
    RefundReview --> Refunded: Provider confirms refund
    RefundReview --> Settled: Review closed without refund
```

States and transitions are explicit and durable; only authenticated, validated events advance rail state. A rejected/expired pending approval and an ambiguous dispatched payment are different situations. Keep accounting history and financial state distinct from operational work status.

## Security and threat model

| Threat / failure | Required mitigation |
|---|---|
| Prompt injection, hallucinated merchant or malicious webpage | Typed requests; independent payee validation; policy enforcement outside the LLM; constrained tools. |
| Unauthorized mandate changes or compromised agent | Owner-scoped authorization, least privilege, strong consent, credential revocation. |
| Concurrent overspending or split transactions | Atomic hierarchical holds, velocity controls and aggregate caps. |
| Replay, substituted recipient or amount | Immutable intent digest, exact approval, scoped single-use token, receiver verification. |
| Duplicate requests or webhook events | Scoped idempotency keys, persistent deduplication and monotonic transitions. |
| Signing-key theft | Isolated signer, access controls, rotation and protected secret storage. |
| Power cut, network failure, quota exhaustion, service crash | Durable queue, checkpoints, bounded retry, status reconciliation and supervised recovery. |
| Forged or out-of-order callbacks | Authenticated transport, signature/replay checks and transition validation. |
| Kill/dispatch race | Authoritative stop epoch at signing and the execution boundary; reconcile already-dispatched actions. |
| Cross-user access or data exfiltration | Tenant isolation, scoped APIs, network restrictions, redaction and encryption. |
| Audit manipulation | Append-only roles, ordered hash chain and independently anchored checkpoints. |
| Denial of wallet / excessive autonomy | Rate limits, queue bounds, usage limits and human escalation. |

### Non-functional requirements

- Encrypt data in transit using authenticated TLS and sensitive data at rest; use protected key management and rotation. Never store secrets in prompts, source control or logs.
- Validate schemas strictly; use bounded amounts, sizes, request rates and timeouts.
- Use durable, backed-up storage for reservations, policy, execution events and audit data, with tested recovery procedures.
- Measure latency, unresolved payments, queue depth, duplicate suppression, failed signatures, suspicious requests and notification delivery. Alert on control failures.
- Test tenant isolation, access control and restoration; define recovery-time and recovery-point objectives before production.
- Fail closed for unavailable authoritative security controls before new execution; allow supervised reconciliation and safe read operations during incidents.
- No production banking keys, real PII or payment credentials in development or CI; synthetic fixtures only.

## User experience

The PWA should include:

- Overview of spending, available budget and pending commitments.
- Mandate management with version history and explicit confirmation of widened scope.
- Approval inbox presenting exact payment details and risk reasons.
- Activity timeline, search/filter by merchant, mandate, outcome and date.
- Subscription list, due dates, price changes and cancellation status.
- Clearly visible emergency stop with a confirmation step, progress indicators and outstanding transaction review.
- Security notifications and a simple reporting flow for unknown or unauthorized transactions.

The interface must distinguish proposed, pending, unknown, settled and refunded status. It must never depict an unresolved payment as failed or successful merely because a request timed out.

## Proposed technology stack

This stack is a proposal, subject to architecture and team review.

| Layer | Proposed choice |
|---|---|
| Control API | Python 3.13, FastAPI, Pydantic v2 |
| Authoritative storage | PostgreSQL 17, SQLAlchemy 2.x, Alembic |
| Cache / background jobs | Redis 7 as non-authoritative cache; Celery 5 + Beat or equivalent |
| Execution | Transactional database outbox; retry/reconciliation workers |
| Identity / approvals | OAuth2 scoped client credentials; WebAuthn/passkeys; short-lived user sessions |
| Internal token signing | PyJWT and cryptography; isolated signer; managed KMS/Vault later after algorithm review |
| Anomaly detection | Deterministic rules and NumPy first, scikit-learn later |
| User interface | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Client state and validation | TanStack Query, React Hook Form, Zod, OpenAPI-generated API types |
| Notifications | Web Push and durable notification delivery |
| Agent interface | Restricted MCP tools; model/provider choice remains open |
| Testing | pytest, Hypothesis, Vitest, Playwright; fault injection and integration checks |
| Local development / CI | Docker Compose, GitHub Actions |

## Repository layout

Planned structure (directories are not claimed to exist yet):

```text
HIAB/
├── control-layer/       # identity, mandates, policies, holds, signing, outbox, audit
├── mock-bank/           # synthetic payees, verification, states, receipts
├── web/                 # trusted user interface and approvals
├── agent/               # conversational assistant and restricted MCP tools
├── docs/                # architecture, threat model, ADRs, API / state contracts
├── tests/               # integration, concurrency, fault injection and security tests
├── docker-compose.yml   # local development
├── README.md
└── LICENSE
```

## Development roadmap

| Phase | Milestone and exit gate |
|---|---|
| 0 | Finalize scope, threat model, trust boundaries, invariants and state transitions. |
| 1 | Implement identity scaffolding, mandate versions, independent mock payees, deterministic policy and atomic budget reservations; pass concurrency and policy tests. |
| 2 | Build signing and mock-rail verification, idempotency, durable dispatch and reconciliation; pass crash/replay/callback tests. |
| 3 | Implement exact-intent human approvals, emergency stop, audit ledger, secure notifications and user interface; pass revocation and authorization tests. |
| 4 | Add subscription management, financial research and the chatbot using restricted tools; perform adversarial prompt-injection tests. |
| 5 | Assess AP2 integration, privacy, partner requirements, threat-model updates and independent security review. |
| 6 | Evaluate real-payment integration only with an appropriately authorized provider and after compliance/security release gates are met. |

The implementation order prioritizes the deterministic payment control layer over the chatbot and machine learning.

## Acceptance criteria

A future MVP must demonstrate the following with synthetic money and no live financial connections:

- An allowed ₹40 recharge proceeds once, with the expected reason and receipt.
- A verified new payee or threshold-crossing request waits for approval; an unverified or blocked destination is denied.
- A payment above any applicable cap is denied, even if split into parallel requests or issued by multiple agents.
- A concurrent approval of the same intent does not create a second charge.
- Modified destination, currency or amount invalidates previously granted approval or token.
- Replayed, expired, revoked or wrong-audience tokens and forged webhooks are rejected.
- An interrupted payment remains unknown, retains its hold and reconciles after restart without a duplicate charge.
- An emergency stop blocks future dispatches, handles pending work and reconciles in-flight outcomes without claiming instantaneous reversal.
- A user can review denials, approvals, alerts, disputes and mandate version history.
- An agent cannot access another user's data, change its own privileges, obtain signing keys or bypass the policy service.
- A failed audit/ledger dependency blocks new execution where needed; integrity verification detects protected-history changes.
- A subscription with a changed price or revoked mandate is not automatically renewed by HIAB.

Test policy properties, concurrent transactions, duplicate requests, period boundaries, rollback before dispatch, crash recovery after dispatch, rail outage, callback ordering, key rotation, revocation races and notification delivery. All production claims require corresponding evidence; passing mock tests is not evidence of regulatory approval.

## Interoperability and opportunities

HIAB is not the first system offering delegated payment or agent mandates. Agent payment specifications such as AP2, existing delegated-payment features such as UPI Circle, and provider idempotency patterns address related concepts. The intended differentiation is combining user-controlled authorization, independent execution constraints, safe failure recovery and traceable intervention in a reusable layer.

Potential applications:

- Personal financial assistants and subscriptions.
- Enterprise procurement or travel agents.
- Payment gateway and bank integrations.
- Agentic commerce and budgeting applications.

India and INR are the initial design assumptions. UPI or other real rails are future work; UPI Circle's support for delegated human users does not itself establish permission for autonomous AI agents. Bank-, network-, or protocol-level acceptance requires actual interoperability and partner validation.

## Open design questions

- Confirm platform, tech stack, team size, timeline and MVP deliverable.
- Define daily/monthly/rolling budget behavior and holds across period boundaries.
- Select merchant identity resolver and canonical category mapping.
- Define mandate composition, approval expiry, rerouting, refund accounting and revocation semantics.
- Choose independent audit-anchor storage and key-management service.
- Decide identity trust model, multi-tenant boundaries and the payment adapter's contract.
- Determine whether to prioritize a consumer PWA, enterprise API/SDK or both.
- Evaluate jurisdiction, regulated activity, licensing and data-handling requirements with qualified review before any live money integration.
- Define user notification preferences, dispute escalation and operational ownership.

## References

- [Agent Payments Protocol (AP2): specification](https://ap2-protocol.org/ap2/specification/)
- [AP2: Agent Authorization Framework](https://ap2-protocol.org/ap2/agent_authorization/)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [NPCI: Introduction of UPI Circle delegated payments](https://www.npci.org.in/uploads/UPI_OC_No_201_FY_24_25_Introduction_of_UPI_Circle_Delegated_Payments_for_secondary_users_cf6799f126.pdf)
- [Stripe: Designing robust and predictable APIs with idempotency](https://stripe.com/en-ro/blog/idempotency)

## License

[MIT](LICENSE)
