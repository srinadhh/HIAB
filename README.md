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
- [System models](#system-models)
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

The payment statechart is in [Diagram 01](#diagram-01--statechart-payment-operation). The statechart is the proposed operation lifecycle; accounting and operational case status remain separate, and the provider's verified evidence is authoritative for economic outcomes.

States and transitions are explicit and durable; only authenticated, validated events advance rail state. A rejected/expired pending approval and an ambiguous dispatched payment are different situations. Keep accounting history and financial state distinct from operational work status.

## System models

These are **proposed design models**, not diagrams reverse-engineered from implemented services. They use GitHub-rendered Mermaid so that they can be reviewed and revised with the requirements. State and sequence diagrams use native Mermaid notation; the use case, activity, communication, interaction overview, object, component and deployment views use flowchart-based UML-style notation (not strict UML/XMI). DFD means **data flow diagram**. The original architecture overview shows the product at a glance; the models below refine its behavior and constraints.

### Modeling conventions and invariants

- **User** owns a spending mandate; **agent** is a separately authenticated, scoped principal. The assistant and its external research inputs are untrusted. Only the control layer may decide, sign or make a dispatch eligible. No LLM has a payment credential or private key.
- An immutable **PaymentIntent** is distinct from a **PaymentOperation** (the one logical charge), its attempts, authorization/consent evidence, hierarchical holds, and provider receipts. The same logical operation has one stable provider idempotency key; retries never invent a new logical charge.
- All amount arithmetic uses integer minor units and an explicit currency. New requests are denied if a mandatory control is unavailable. Verify ownership, destination, active policy, stop epoch and all budgets; reserve atomically before an ASK approval is opened or an ALLOW is signed. Hard denials never become ALLOW through risk scoring.
- The control database commits authoritative decisions, holds, state versions, audit events and outbox work together where applicable. A durable dispatch-claim record precedes the network call; after a crash at that boundary the worker first reconciles. A timeout is not evidence of a failed payment.
- A stop commits a monotonically increasing scoped epoch and blocks **new** dispatch admission. An already admitted or in-flight call may finish. The mock receiver independently verifies the authoritative epoch at acceptance and deduplicates the nonce and provider key atomically. Real-provider support for equivalent fencing must be verified, not assumed.
- Provider state advances only on verified, correlated evidence. Duplicate messages return the existing result without new spending. Ambiguous charges retain their exposure; confirmed economic effects update the ledger once. Refund requests are separate linked operations, not deletion of the original payment.

### Diagram 01 — Statechart: payment operation

This extends the [transaction lifecycle](#transaction-lifecycle) with explicit durable preparation and dispatch admission. Cancellation or expiry before dispatch releases the eligible hold; cancellation after dispatch requires provider evidence. An isolated signer issues authorization only after final revalidation. The Unknown state retains the last confirmed provider phase and financial exposure.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Proposed
    Proposed --> Denied: Identity / destination / policy / budget fails
    Proposed --> AwaitingApproval: Hold committed; ASK
    Proposed --> Reserved: Hold committed; ALLOW
    AwaitingApproval --> Reserved: Exact consent and revalidation
    AwaitingApproval --> Cancelled: Reject / expire / revoke / stop
    Reserved --> Prepared: Revalidate; sign; persist outbox
    Reserved --> Cancelled: Hold expires / mandate revoked / stop
    Prepared --> Cancelled: No dispatch admitted; stop or expiry
    Prepared --> Dispatched: Durable claim; epoch and policy valid
    Dispatched --> Authorized: Verified authorization receipt
    Dispatched --> Captured: Direct capture confirmed
    Dispatched --> Settled: Direct settlement confirmed
    Dispatched --> Failed: Definitive no-charge failure
    Dispatched --> Unknown: Crash / timeout / lost response
    Authorized --> Captured: Verified capture
    Authorized --> Cancelled: Provider confirms cancellation
    Authorized --> Unknown: Capture or cancellation uncertain
    Captured --> Settled: Verified settlement
    Captured --> Unknown: Settlement uncertain
    Unknown --> Unknown: Poll or review; retain exposure
    Unknown --> Authorized: Verified authorization
    Unknown --> Captured: Verified capture
    Unknown --> Settled: Verified settlement
    Unknown --> Failed: Proof of no charge; no known prior debit
    Unknown --> Cancelled: Proof of cancellation; no known prior debit
    Settled --> RefundReview: User report or stop review
    RefundReview --> Settled: No confirmed refund and no prior refund
    RefundReview --> PartiallyRefunded: No new refund but prior partial refund
    RefundReview --> PartiallyRefunded: Confirmed partial refund
    RefundReview --> Refunded: Confirmed full refund
    PartiallyRefunded --> RefundReview: Additional refund requested
    Denied --> [*]
    Cancelled --> [*]
    Failed --> [*]
    Refunded --> [*]
```

An idempotent retry of an ambiguous dispatch is permitted only under the provider contract and with a valid authorization/epoch, after status lookup; otherwise continue reconciliation or route to human review. A refund review is a presentation/operational state layered over the confirmed payment, with its own lifecycle and cumulative refund amount. No transition may erase a known capture or settlement or regress a confirmed provider phase. Partial refunds credit only the confirmed refundable amount according to the accounting policy; they do not silently restore original-period spending authority.

### Diagram 02 — Activity: propose, decide, execute and recover

Every rejected or timed-out path writes an audit event and appropriate notification. The user can freeze agents or mandates independently of this workflow; the fence is checked at each privileged action.

```mermaid
flowchart TD
    START((Start)) --> IN["Agent submits typed intent + scoped idempotency key"]
    IN --> AUTH{"Authenticated tenant and agent?"}
    AUTH -->|No| DENY["Deny; record safe reason"]
    AUTH -->|Yes| DUP{"Existing operation/key?"}
    DUP -->|Same request| OLD["Return existing status; no second hold"]
    DUP -->|Different request| DENY
    DUP -->|New| VERIFY["Resolve merchant, destination and quote independently"]
    VERIFY --> HARD{"Verified destination; active mandate; stop clear; all hard limits?"}
    HARD -->|No| DENY
    HARD -->|Yes| HOLD["Lock scopes; check and reserve amount atomically"]
    HOLD -->|Insufficient / conflict unresolved| DENY
    HOLD -->|Committed| RISK{"Deterministic risk: ALLOW / ASK / DENY"}
    RISK -->|DENY| RELEASE["Cancel unsubmitted operation; release eligible hold"]
    RISK -->|ASK| PROMPT["Notify user; show verified exact intent"]
    PROMPT --> APPROVE{"Bound step-up consent before expiry?"}
    APPROVE -->|Reject / expire / revoke| RELEASE
    APPROVE -->|Approve| RECHECK
    RISK -->|ALLOW| RECHECK{"Revalidate intent, policy version, hold and stop epoch"}
    RECHECK -->|Invalid| RELEASE
    RECHECK -->|Valid| PREP["Signer issues short-lived token; commit outbox"]
    PREP --> CLAIM{"Durably admit dispatch under current epoch?"}
    CLAIM -->|No, not dispatched| RELEASE
    CLAIM -->|Yes| RAIL["Receiver verifies intent, signature, scope, expiry, epoch and nonce"]
    RAIL --> RESULT{"Verified conclusive outcome?"}
    RESULT -->|Yes| UPDATE["Advance state and post ledger effects once"]
    RESULT -->|No| UNKNOWN["Mark Unknown; retain exposure"]
    UNKNOWN --> RECON["Verify callbacks; query provider; deduplicate events"]
    RECON --> PROOF{"Authoritative evidence?"}
    PROOF -->|Yes| UPDATE
    PROOF -->|No| REVIEW["Bounded retry only if safe; otherwise human review"]
    REVIEW --> RECON
    UPDATE --> ALERT["Audit + receipt/status; notify user; agent gets scoped status"]
    RELEASE --> ALERT
    DENY --> ALERT
    OLD --> END((End or await further status))
    ALERT --> END
```

### Diagram 03 — Use case: actors and system boundary

The user and operations reviewer have distinct authority. Reviewers can investigate and reconcile permitted cases, but cannot approve payments in the user's place or expand mandates. Provider and messaging services are external supporting actors. Dashed arrows indicate required included use cases or conditional extensions, not chronological steps.

```mermaid
flowchart LR
    USER["Actor: authenticated user"]
    AGENT["Actor: scoped AI agent"]
    OPS["Actor: authorized operations reviewer"]
    RAIL["Actor: mock / authorized payment provider"]
    PUSH["Actor: notification provider"]
    IDP["Actor: identity / authenticator service"]
    subgraph HIAB["HIAB control boundary"]
        direction TB
        MAN(["Create / version / revoke mandate"])
        RESEARCH(["Research purchases / view scoped status"])
        PAY(["Propose payment"])
        CHECK(["Verify identity, payee, limits and risk"])
        ASK(["Approve / reject bound intent"])
        EXEC(["Authorize and execute logical payment"])
        READ(["View spending, activity and receipts"])
        SUB(["Manage subscriptions and renewals"])
        STOP(["Freeze / reactivate with consent"])
        REPORT(["Report suspicious payment / request dispute review"])
        REC(["Reconcile uncertain payment / investigate"])
        NOTIFY(["Receive / deliver security alerts"])
        AUDIT(["Record audit event"])
    end
    USER --- MAN
    USER --- ASK
    USER --- READ
    USER --- SUB
    USER --- STOP
    USER --- REPORT
    USER --- NOTIFY
    AGENT --- RESEARCH
    AGENT --- PAY
    OPS --- REC
    RAIL --- EXEC
    RAIL --- REC
    PUSH --- NOTIFY
    IDP --- CHECK
    IDP --- ASK
    PAY -.->|include| CHECK
    ASK -.->|extend when ASK| PAY
    EXEC -.->|include final check| CHECK
    SUB -.->|include for HIAB renewal| PAY
    REPORT -.->|include| REC
    STOP -.->|include in-flight review| REC
    EXEC -.->|include| AUDIT
    MAN -.->|include| AUDIT
    STOP -.->|include| AUDIT
    REC -.->|include| AUDIT
    NOTIFY -.->|include event reference| AUDIT
```

### Diagram 04a — Data flow: Level 0 context

Only one logical HIAB process is shown. Arrow labels identify exchanged data, not control sequence. The agent never communicates directly with a rail through HIAB's production credentials.

```mermaid
flowchart LR
    U["User"]
    A["AI agent"]
    O["Operations reviewer"]
    I["Identity / authenticator"]
    M["Payee / quote directory"]
    P["Payment provider"]
    N["Notification service"]
    H(("0. HIAB"))
    U -->|"Mandate changes, exact consent, stop, reports"| H
    H -->|"Verified intent, balance view, activity, alerts"| U
    A -->|"Scoped requests, typed intents"| H
    H -->|"Permitted mandates, decision and status"| A
    O -->|"Authorized reconciliation / case actions"| H
    H -->|"Redacted case data and evidence"| O
    H -->|"Session / consent challenge"| I
    I -->|"Verified principal / assertion"| H
    H -->|"Payee / quote lookup"| M
    M -->|"Canonical destination and verified quote"| H
    H -->|"Bound authorization, payment / status / refund request"| P
    P -->|"Authenticated receipt, callback, status"| H
    H -->|"Redacted notification and event reference"| N
    N -->|"Delivery acknowledgment"| H
```

### Diagram 04b — Data flow: Level 1 decomposition

This decomposes process 0 without creating new external flows. D1–D8 are logical stores; D1–D7 may share PostgreSQL in the MVP but require scoped access and explicit transactional boundaries. D8 is independently retained/protected; rail storage is outside HIAB.

```mermaid
flowchart TD
    U["User"]
    A["AI agent"]
    O["Operations reviewer"]
    IDP["Identity / authenticator"]
    DIR["Payee / quote directory"]
    RAIL["Payment provider"]
    PUSH["Notification service"]
    subgraph HIAB["0. HIAB"]
        P1(("1. Identity, mandate and user control"))
        P2(("2. Intent intake and destination validation"))
        P3(("3. Policy, risk, holds and exact consent"))
        P4(("4. Sign and durable dispatch"))
        P5(("5. Receipt verification and reconciliation"))
        P6(("6. Subscription and research service"))
        P7(("7. Audit, activity and notifications"))
        D1[("D1 Principals, mandates, epochs")]
        D2[("D2 Immutable intents and idempotency")]
        D3[("D3 Budget holds and ledger")]
        D4[("D4 Approval / token evidence")]
        D5[("D5 Outbox, attempts, receipts, cases")]
        D6[("D6 Subscriptions")]
        D7[("D7 Events, inbox, alert delivery")]
        D8[("D8 Independent audit checkpoints")]
    end
    U -->|Mandate / stop| P1
    U -->|Consent| P3
    U -->|Reports| P5
    U -->|Subscription preferences| P6
    P7 -->|Status, activity, prompts, alerts| U
    A -->|Typed intent| P2
    A -->|Research / scoped query| P6
    P6 -->|Scoped status and permitted mandates| A
    P6 -->|Verified renewal proposal| P2
    O -->|Authorized review action| P5
    P5 -->|Case evidence| O
    P1 -->|Auth challenge| IDP
    IDP -->|Verified assertion| P1
    P3 -->|Step-up challenge| IDP
    IDP -->|Bound assertion| P3
    P1 <-->|Principals, versions, fence| D1
    P1 -->|Revocation / stop event| P5
    D1 -->|Active identity, policy, epoch| P2
    P2 -->|Lookup| DIR
    DIR -->|Canonical destination / quote| P2
    P2 <-->|Intent / duplicate lookup| D2
    P2 -->|Canonical intent| P3
    D1 -->|Rules and stop state| P3
    P3 <-->|Atomic reserve / release| D3
    P3 <-->|Intent-bound decision / approval| D4
    P3 -->|Eligible authorization context| P4
    D1 -->|Current version and epoch| P4
    D3 -->|Hold proof| P4
    D4 -->|Consent proof| P4
    P4 <-->|Prepared token / outbox / attempt| D5
    P4 -->|Bound payment request| RAIL
    RAIL -->|Authenticated callback / receipt| P5
    P5 <-->|Status / cancel / refund requests and responses| RAIL
    P5 <-->|Receipts, cases, transitions| D5
    P5 <-->|Confirmed ledger effects / hold release| D3
    P6 <-->|Renewal and cancellation records| D6
    D1 -->|Mandate scope| P6
    D5 -->|Execution status| P6
    P1 -->|Security events| P7
    P2 -->|Intent / reject events| P7
    P3 -->|Decision / consent events| P7
    P4 -->|Authorization / dispatch events| P7
    P5 -->|Receipt / recovery events| P7
    P6 -->|Renewal / research events| P7
    P7 <-->|Ordered event / delivery record| D7
    P7 -->|Signed checkpoints| D8
    P7 -->|Redacted payload / event ID| PUSH
    PUSH -->|Delivery receipt| P7
```

### Diagram 05a — Sequence: payment authorization and execution

Use a stable request hash and operation key before reserving; the transaction that creates an operation also records the resulting hard-check decision and hold. The ASK path may wait without keeping an SQL lock open. Approval must bind to the exact immutable intent. The signed artifact is internal to the execution boundary, not returned to the agent.

```mermaid
sequenceDiagram
    autonumber
    actor A as AI agent
    participant C as Control API
    participant V as Payee resolver
    participant DB as Control DB
    actor U as User
    participant S as Isolated signer
    participant W as Execution worker
    participant R as Mock rail
    participant N as Audit / notifier

    A->>C: propose(intent, scoped key)
    C->>DB: authenticate, ownership, find operation
    alt Duplicate same request
        DB-->>C: Original operation and status
        C-->>A: Original status
    else Same key with different request
        C->>N: Record rejection
        C-->>A: Idempotency conflict
    else New request
        C->>V: Resolve destination and quote
        V-->>C: Verified canonical identifiers or failure
        C->>DB: Atomic hard checks + reservation + risk decision + audit
        alt DENY
            DB-->>C: Reason; no active hold
            C->>N: Denial event
            C-->>A: Denied
        else ASK or ALLOW
            DB-->>C: Immutable intent and committed hold
            opt ASK
                C->>N: Durable approval alert
                N-->>U: Open trusted approval interface
                U->>C: Exact approval or rejection + step-up assertion
                C->>DB: Verify challenge, digest, expiry, policy and record consent
            end
            C->>DB: Revalidate hold, policy, consent and stop epoch
            alt Invalid, expired, cancelled or denied
                C->>DB: Terminal pre-dispatch cancellation and eligible release
                DB-->>C: Cancelled
                C->>N: Status event
                C-->>A: Cancelled
            else Eligible
                C->>S: Sign bound intent and authorization context
                S->>DB: Check authoritative scope, version and epoch
                S-->>C: Short-lived signed token
                C->>DB: Persist token reference, outbox and audit with recheck
                C-->>A: Accepted; status only
                W->>DB: Claim dispatch, compare epoch, persist attempt
                alt Claim or security check fails
                    W->>DB: Cancel if provably unsubmitted; otherwise reconcile
                    W->>N: Status event
                else Admitted
                    W->>R: Pay with token and stable provider key
                    R->>R: Verify exact fields, epoch, signature and expiry; dedup key / nonce
                    R-->>W: Verified receipt or ambiguous result
                    W->>DB: Persist evidence; post effect once or mark Unknown
                    W->>N: Durable status / receipt alert
                    N-->>U: Status plus transaction reference
                end
            end
        end
    end
```

### Diagram 05b — Sequence: interruption, emergency stop and reconciliation

The three possible failure points (before admission, after admission but before I/O, and after provider acceptance but before local receipt persistence) cannot be treated identically. When admission is recorded, a crash must be treated conservatively as potentially submitted. Stop is not an instruction to erase pending work.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as Control API
    participant DB as Control DB
    participant W as Execution worker
    participant R as Mock rail
    participant Q as Reconciliation worker
    participant N as Audit / notifier

    W->>DB: Commit claim, attempt and current epoch
    W->>R: Submit stable payment key + authorization
    R->>R: Atomic acceptance / dedup and receipt persistence
    Note over W,R: Response lost, network cut or process crashes
    U->>C: Authenticated emergency stop
    C->>DB: Atomically freeze scope, increment epoch, invalidate pending authorization
    C-->>U: Frozen; admitted transactions may still finish
    C->>N: Stop event and review status
    Note over DB,W: Restart recovers claimed work; no new unsafe dispatch
    W->>DB: Mark unresolved admitted attempt Unknown
    Q->>DB: Load pending operation and exposure
    Q->>R: Query stable provider key
    R-->>Q: Authenticated status or inconclusive response
    alt Confirmed captured / settled
        Q->>DB: Apply ledger effect once and retain receipt
        Q->>N: Notify; refund / dispute review if requested
    else Confirmed cancellation / definitive no charge
        Q->>DB: Terminal state; release eligible hold
        Q->>N: Notify conclusive outcome
    else Authorized but cancellable
        Q->>R: Request provider-supported cancellation
        R-->>Q: Confirmation or uncertain outcome
        Q->>DB: Release only on verified cancellation
    else Inconclusive
        Q->>DB: Retain hold and case; schedule bounded status check
        Q->>N: Alert and escalate to authorized reviewer
    end
    opt Authenticated delayed callback
        R->>Q: Event ID and correlated receipt
        Q->>DB: Verify, deduplicate and apply only legal transition
    end
    N-->>U: Evidence-based status and next action
```

### Diagram 06 — Communication: numbered object interactions

Numbers and subnumbers indicate the order of communication phases (not the sequence diagram autonumbers); arrows are communication links between runtime collaborators, not deployment network routes. Steps 5–8 occur only for an eligible request.

```mermaid
flowchart LR
    AG["agentClient : Agent"]
    CTRL["controlAPI : ControlService"]
    RES["resolver : PayeeResolver"]
    DB[("controlDB : AuthoritativeStore")]
    U["userUI : TrustedUI"]
    SIGN["signer : AuthorizationService"]
    WORK["worker : ExecutionWorker"]
    RAIL["rail : MockPaymentAdapter"]
    REC["reconciler : RecoveryWorker"]
    N["notifier : NotificationService"]
    AG -->|"1: propose(key, intent)"| CTRL
    CTRL -->|"1.1: authenticate / dedup"| DB
    CTRL -->|"2: verify destination"| RES
    CTRL -->|"3: check policy / hold / risk"| DB
    CTRL -->|"4: request exact consent if ASK"| U
    U -->|"4.1: bound consent / reject"| CTRL
    CTRL -->|"5: sign eligible context"| SIGN
    SIGN -->|"5.1: recheck version / epoch"| DB
    CTRL -->|"6: persist outbox"| DB
    WORK -->|"7: claim + persist attempt"| DB
    WORK -->|"8: submit same logical key"| RAIL
    RAIL -->|"8.1: receipt or no conclusive result"| WORK
    WORK -->|"9: evidence / Unknown"| DB
    REC -->|"10: load uncertain attempts"| DB
    REC -->|"10.1: query / cancel if supported"| RAIL
    RAIL -->|"10.2: authenticated evidence"| REC
    REC -->|"10.3: apply once"| DB
    DB -->|"11: durable audit / notification event"| N
    N -->|"11.1: trusted status alert"| U
    CTRL -->|"12: scoped status on query"| AG
```

### Diagram 07 — Interaction overview: orchestration across use cases

The rounded interaction references are reusable sequences. The parallel administrative control plane can intervene during an operation; a stop does not terminate the independent recovery path.

```mermaid
flowchart TD
    INIT((Entry)) --> EVENT{"Interaction trigger"}
    EVENT -->|User controls| MAN(["ref: identity / version mandate"])
    MAN --> STOPQ{"Freeze or revoke?"}
    STOPQ -->|Yes| STOP(["ref: stop fence / invalidate unsubmitted work"])
    STOP --> REC
    STOPQ -->|No| STATUS
    EVENT -->|Payment proposal| PAY(["ref: Diagram 05a — intake, verification and decision"])
    EVENT -->|Scheduled renewal| SUB(["ref: subscription due, verify price and mandate"])
    SUB --> HIAB{"HIAB-initiated?"}
    HIAB -->|Yes| PAY
    HIAB -->|No| EXT(["ref: provider-side renewal / cancellation status"])
    EXT --> STATUS
    EVENT -->|Research / status| READ(["ref: scoped read-only tools"])
    READ --> STATUS
    EVENT -->|Report / restart / callback| REC(["ref: Diagram 05b — reconcile and case review"])
    PAY --> ELIG{"Decision and outcome"}
    ELIG -->|Denied / cancelled| STATUS
    ELIG -->|Eligible| EXEC(["ref: signer, dispatch, receiver verification"])
    EXEC --> UNC{"Conclusive authenticated evidence?"}
    UNC -->|Yes| POST(["ref: post ledger effects once"])
    UNC -->|No| REC
    REC --> DONE{"Evidence conclusive?"}
    DONE -->|No| CASE(["ref: retain exposure, notify, schedule / escalate"])
    CASE --> REC
    DONE -->|Yes| POST
    POST --> REF{"User requests refund / dispute?"}
    REF -->|Yes| REVIEW(["ref: provider capability, user review, linked operation"])
    REVIEW --> STATUS
    REF -->|No| STATUS
    STATUS(["ref: audit, notify, display verified state"]) --> END((Exit / await event))
```

### Diagram 08 — Object: concrete synthetic transaction snapshot

This is a single consistent moment **after** the synthetic mock rail accepted a ₹40 payment, but **before** HIAB received conclusive confirmation. The user-level, agent-level and mandate-level holds are separate accounting entries for the same amount, not ₹120 of actual spending. IDs and dates are illustrative. The authorization has already been used at the receiver; no actual secret, personal data or bank credential is shown.

```mermaid
flowchart TD
    U["user01 : User<br/>tenant = tenant01"]
    A["agent01 : Agent<br/>owner = user01; scope = propose"]
    M["m01v3 : MandateVersion<br/>active; currency = INR<br/>perTxn = 5000; daily = 10000 paise"]
    I["i01 : PaymentIntent<br/>amount = 4000 paise; INR<br/>payee = mockMerchant01; quote = q01"]
    PAYEE["mockMerchant01 : VerifiedPayee<br/>destination = mockDest01"]
    O["op01 : PaymentOperation<br/>state = Unknown; key = pay01<br/>version = 5; last confirmed = none"]
    H1["hUser01 : BudgetHold<br/>scope = user; 4000; active"]
    H2["hAgent01 : BudgetHold<br/>scope = agent; 4000; active"]
    H3["hMandate01 : BudgetHold<br/>scope = mandate; 4000; active"]
    APP["cons01 : ConsentEvidence<br/>digest = d01; approved; valid at dispatch"]
    TOK["auth01 : AuthorizationRef<br/>digest = d01; epoch = 7; nonce = n01"]
    AT["attempt01 : DispatchAttempt<br/>claimed; response lost"]
    R["railPayment01 : RailRecord<br/>provider key = pay01; captured"]
    CASE["case01 : ReconciliationCase<br/>open; query authoritative rail"]
    EVT["evt01 : AuditEvent<br/>state = Unknown; reason = timeout"]
    U -->|owns| A
    U -->|owns| M
    A -->|proposed| I
    M -->|governs| I
    I -->|canonical destination| PAYEE
    O -->|binds| I
    O -->|exposure| H1
    O -->|exposure| H2
    O -->|exposure| H3
    APP -->|exact digest| I
    TOK -->|references| APP
    O -->|authorization reference| TOK
    O -->|durable attempt| AT
    AT -.->|same provider key; receipt not yet local| R
    O -->|unresolved| CASE
    O -->|history| EVT
```

### Diagram 09 — Component: proposed logical software architecture

Solid arrows represent service interfaces or scoped dependencies. The privileged control plane is deterministic, not governed by the agent model. Logical components can be modules of a modular monolith in the MVP; separation of authority, database roles and signing keys is still required. The mock rail owns independent acceptance records.

```mermaid
flowchart TD
    subgraph CLIENTS["Client / untrusted inputs"]
        WEB["Trusted PWA: mandate, approval, activity, alerts, stop"]
        LLM["AI assistant / research sources"]
        MCP["Restricted MCP tools / typed intent client"]
        LLM --> MCP
    end
    subgraph CONTROL["HIAB control plane"]
        USERAPI["User-control API + session / step-up"]
        INTENTAPI["Agent intent API: identity, limits, schema, dedup"]
        ID["Identity / tenant authorization"]
        MAND["Mandate / stop epoch service"]
        DEST["Destination / quote verifier"]
        POL["Deterministic policy + risk"]
        BUD["Reservation + financial ledger"]
        CONS["Exact-intent consent service"]
        SUB["Subscription scheduler"]
        READ["Scoped activity / research status"]
        SIGN["Isolated authorization signer"]
        OUTBOX["Durable outbox / dispatch worker"]
        ADAPT["Capability-aware payment adapter"]
        RECON["Receipt verifier / reconciliation + case worker"]
        AUD["Append-only audit / checkpoint service"]
        NOT["Durable notification service"]
        DB[("PostgreSQL: authoritative state")]
        CACHE[("Redis: cache / wakeup only")]
    end
    subgraph OUTSIDE["Independent external boundaries"]
        IDP["Authenticator / identity provider"]
        DIR["Verified mock directory"]
        RAIL["Mock rail: receiver verifier, dedup, fault injection"]
        RDB[("Rail-owned database")]
        KMS["Protected key store"]
        ANCHOR[("Independent audit anchor")]
        PUSH["Web Push transport"]
        FUTURE["Future authorized rail / AP2 integration"]
    end
    WEB -->|User authorization| USERAPI
    MCP -->|Scoped agent token| INTENTAPI
    USERAPI --> ID
    USERAPI --> MAND
    USERAPI --> CONS
    USERAPI --> READ
    USERAPI --> SUB
    USERAPI --> RECON
    INTENTAPI --> ID
    INTENTAPI --> DEST
    INTENTAPI --> POL
    INTENTAPI --> READ
    ID --> IDP
    DEST --> DIR
    POL --> MAND
    POL --> BUD
    POL --> CONS
    CONS --> IDP
    SUB --> INTENTAPI
    POL --> SIGN
    CONS --> SIGN
    SIGN --> KMS
    SIGN --> MAND
    SIGN --> OUTBOX
    OUTBOX --> MAND
    OUTBOX --> ADAPT
    ADAPT --> RAIL
    RAIL --> RDB
    RAIL -->|Scoped read-only epoch validation| MAND
    RAIL -->|Authenticated callback| RECON
    RECON --> ADAPT
    ADAPT -.->|Future, gated| FUTURE
    RECON --> BUD
    BUD --> DB
    MAND --> DB
    CONS --> DB
    INTENTAPI --> DB
    SUB --> DB
    OUTBOX --> DB
    RECON --> DB
    READ --> DB
    DB -->|Committed events| AUD
    AUD --> ANCHOR
    DB -->|Notification outbox| NOT
    NOT --> PUSH
    OUTBOX --> CACHE
    RECON --> CACHE
    NOT --> CACHE
```

### Diagram 10 — Deployment: local mock MVP and future trust boundaries

The MVP can run on one development machine via Docker Compose with separate containers, network segments and synthetic credentials. This diagram illustrates isolation and traffic direction, not a production hosting decision. Production requires approved identity, TLS, service authentication, backups, key management, monitoring and partner review. Redis does not decide monetary authority. Network restrictions must block direct agent-to-rail/signer/database access.

```mermaid
flowchart TD
    DEV["User device: browser / passkey"]
    AG["Agent runtime: local or hosted LLM<br/>Untrusted research network"]
    subgraph HOST["Development host / Docker Compose — synthetic only"]
        EDGE["Public gateway / reverse proxy<br/>TLS and request validation"]
        subgraph APIZONE["Private control network"]
            WEB["PWA container"]
            API["FastAPI control service<br/>user API + scoped agent API"]
            JOB["Workers: renewal, outbox, reconcile, notify"]
            SEC["Isolated signer<br/>restricted service identity"]
        end
        subgraph DATAZONE["Restricted data network"]
            PG[("PostgreSQL volume<br/>policy, intent, ledger, audit, outbox")]
            REDIS[("Redis<br/>non-authoritative")]
            KEYS["Dedicated mock key store<br/>no keys in agent environment"]
            BACKUP[("Encrypted backups / restore tests")]
        end
        subgraph RAILZONE["Independent mock-provider network"]
            MOCK["Mock rail + verifier + fault injector"]
            RDB[("Separate rail DB / volume")]
        end
        OBS["Monitoring: redacted logs, metrics, alerts"]
    end
    IDP["Identity / passkey verification"]
    ANCHOR[("Separately protected audit checkpoint store")]
    PUSH["Web Push service"]
    PARTNER["Future authorized provider<br/>not connected in MVP"]
    DEV -->|HTTPS| EDGE
    AG -->|HTTPS; scoped intent and read only| EDGE
    EDGE --> WEB
    EDGE --> API
    WEB -->|Trusted user API| API
    API --> IDP
    API --> PG
    API -->|Bound request via private service identity| SEC
    JOB -->|Claim / evidence / ledger via scoped role| PG
    JOB --> REDIS
    SEC -->|Read authority / epoch via restricted role or API| PG
    SEC --> KEYS
    JOB -->|Authenticated adapter call| MOCK
    MOCK --> RDB
    MOCK -->|Scoped authoritative epoch check| API
    MOCK -->|Signed callback over authenticated channel| API
    PG --> BACKUP
    RDB --> BACKUP
    JOB --> ANCHOR
    JOB --> PUSH
    API --> OBS
    JOB --> OBS
    MOCK --> OBS
    JOB -.->|Only after security, compliance and partner gates| PARTNER
```

### Diagram 11 — Class model: stable domain concepts (additional)

A class diagram is missing from the requested set but is needed to connect the behavioral models with the data contract. This is a conceptual domain model, not a required Python class hierarchy. Association multiplicities are design constraints; one intent may have a single logical operation and multiple attempts belong to that operation.

```mermaid
classDiagram
    class User {
        +userId
        +tenantId
    }
    class Agent {
        +agentId
        +scope
        +status
    }
    class Mandate {
        +mandateId
        +activeVersion
        +status
        +revocationEpoch
    }
    class MandateVersion {
        +version
        +validFrom
        +validUntil
        +currency
        +limits
        +destinationRules
    }
    class VerifiedPayee {
        +merchantId
        +destinationId
        +verificationSource
        +verifiedAt
    }
    class PaymentIntent {
        +intentId
        +digest
        +amountMinor
        +currency
        +quoteRef
        +purpose
    }
    class PaymentOperation {
        +operationId
        +state
        +stateVersion
        +scopedIdempotencyKey
        +providerKey
    }
    class BudgetHold {
        +scopeId
        +amountMinor
        +period
        +status
    }
    class ConsentEvidence {
        +approvalId
        +intentDigest
        +challenge
        +expiresAt
        +decision
    }
    class AuthorizationRef {
        +tokenId
        +nonce
        +audience
        +keyId
        +killEpoch
        +expiresAt
    }
    class DispatchAttempt {
        +attemptId
        +admittedAt
        +result
    }
    class ProviderReceipt {
        +eventId
        +providerRef
        +verifiedStatus
        +amountMinor
    }
    class LedgerEntry {
        +entryId
        +effectKey
        +amountMinor
        +entryType
    }
    class RefundOperation {
        +refundId
        +amountMinor
        +providerKey
        +state
    }
    class Subscription {
        +subscriptionId
        +priceMinor
        +nextRenewal
        +providerInitiated
        +status
    }
    class AuditEvent {
        +eventId
        +actorId
        +reasonCode
        +previousHash
        +eventHash
    }
    class Notification {
        +notificationId
        +eventId
        +deliveryStatus
    }
    class ReconciliationCase {
        +caseId
        +status
        +nextCheckAt
    }
    User "1" --> "0..*" Agent : owns
    User "1" --> "0..*" Mandate : controls
    Agent "1" --> "0..*" Mandate : scoped by
    Mandate "1" *-- "1..*" MandateVersion
    MandateVersion "1" --> "0..*" PaymentIntent : governs
    Agent "1" --> "0..*" PaymentIntent : proposes
    VerifiedPayee "1" --> "0..*" PaymentIntent : verified destination
    PaymentIntent "1" --> "0..1" PaymentOperation : binds
    PaymentOperation "1" *-- "0..*" BudgetHold : scope reservations
    PaymentIntent "1" --> "0..*" ConsentEvidence : exact intent evidence
    PaymentOperation "1" --> "0..*" AuthorizationRef : signed evidence
    AuthorizationRef "0..*" --> "0..1" ConsentEvidence : references if required
    PaymentOperation "1" *-- "0..*" DispatchAttempt
    PaymentOperation "1" --> "0..*" ProviderReceipt
    PaymentOperation "1" --> "0..*" LedgerEntry
    PaymentOperation "1" --> "0..*" RefundOperation
    PaymentOperation "1" --> "0..*" ReconciliationCase
    Mandate "1" --> "0..*" Subscription
    Subscription "0..1" --> "0..*" PaymentIntent : renewals
    PaymentOperation "0..1" --> "0..*" AuditEvent
    AuditEvent "1" --> "0..*" Notification
```

### Diagram 12 — Entity-relationship model: persistence (additional)

This is a proposed relational model, complementary to the class diagram. Every control-plane record carries tenant ownership directly or through an enforced parent relation. Idempotency uniqueness is scoped by tenant and operation type; receipt uniqueness is scoped by provider connection. The outbox and audit streams are not substitutes for an economic ledger.

```mermaid
erDiagram
    USER ||--o{ AGENT : owns
    USER ||--o{ MANDATE : controls
    AGENT ||--o{ MANDATE : scoped_to
    MANDATE ||--|{ MANDATE_VERSION : versions
    MANDATE_VERSION ||--o{ INTENT : governs
    AGENT ||--o{ INTENT : proposes
    PAYEE ||--o{ INTENT : resolves_to
    INTENT ||--o| PAYMENT_OPERATION : binds
    PAYMENT_OPERATION ||--o{ HOLD : reserves
    BUDGET_SCOPE ||--o{ HOLD : constrains
    INTENT ||--o{ CONSENT : binds
    PAYMENT_OPERATION ||--o{ AUTH_REF : issues
    CONSENT o|--o{ AUTH_REF : evidence
    PAYMENT_OPERATION ||--o{ OUTBOX : schedules
    PAYMENT_OPERATION ||--o{ ATTEMPT : records
    PAYMENT_OPERATION ||--o{ RECEIPT : receives
    PAYMENT_OPERATION ||--o{ LEDGER_ENTRY : posts
    PAYMENT_OPERATION ||--o{ REFUND : links
    PAYMENT_OPERATION ||--o{ RECON_CASE : investigates
    MANDATE ||--o{ SUBSCRIPTION : authorizes
    SUBSCRIPTION o|--o{ INTENT : renews
    PAYMENT_OPERATION o|--o{ AUDIT_EVENT : traces
    AUDIT_EVENT ||--o{ NOTIFICATION : triggers
    USER {
        string user_id PK
        string tenant_id
    }
    MANDATE_VERSION {
        string version_id PK
        string mandate_id FK
        int revocation_epoch
        string currency
    }
    INTENT {
        string intent_id PK
        string digest
        int amount_minor
        string currency
        string quote_ref
    }
    PAYMENT_OPERATION {
        string operation_id PK
        string intent_id FK
        string request_hash
        string scoped_key
        string provider_key
        string state
        int state_version
    }
    HOLD {
        string hold_id PK
        string operation_id FK
        string scope_id FK
        int amount_minor
        string period_key
        string state
    }
    CONSENT {
        string consent_id PK
        string intent_id FK
        string intent_digest
        string decision
        datetime expires_at
    }
    AUTH_REF {
        string auth_id PK
        string operation_id FK
        string nonce
        string key_id
        int kill_epoch
        datetime expires_at
    }
    OUTBOX {
        string outbox_id PK
        string operation_id FK
        string status
        int attempt_count
    }
    RECEIPT {
        string receipt_id PK
        string provider_event_id
        string operation_id FK
        string verified_status
    }
    LEDGER_ENTRY {
        string entry_id PK
        string effect_key
        string operation_id FK
        int amount_minor
        string effect_type
    }
    AUDIT_EVENT {
        string event_id PK
        string actor_id
        string prev_hash
        string event_hash
    }
```

### Requirements-to-model traceability

Numbers refer to the diagrams above. Each requirement has at least one behavioral model and one structural or contextual view. The tests are proposed acceptance checks, not completed tests.

| Requirement | Relevant diagrams | Acceptance evidence to build |
|---|---|---|
| FR-01 Identity and access | 02, 03, 04b, 05a, 09, 10 | Cross-tenant requests and agent privilege changes denied; independently revoke credentials. |
| FR-02 Mandates and hierarchical policy | 02, 03, 05a, 07, 08, 11, 12 | Strictest applicable cap wins across agents, versions, time windows and currencies. |
| FR-03 Destination verification | 02, 04a, 04b, 05a, 06, 08, 09 | Changed recipient, amount or quote cannot reuse approval; verify at sender and receiver. |
| FR-04 Atomic reservation | 01, 02, 04b, 05a, 05b, 08, 12 | Concurrent holds never overcommit; no release on uncertain charge; refund accounting reconciles. |
| FR-05 Ask-or-go and risk | 02, 03, 05a, 07, 09 | Risk only restricts; unverified destinations and hard failures are denied regardless of score. |
| FR-06 Exact consent and signed authorization | 01, 02, 03, 05a, 06, 08, 09, 10, 11 | Reject stale, altered, replayed and wrong-audience artifacts; no access to signing keys by agent. |
| FR-07 Durable execution and reconciliation | 01, 02, 04b, 05a, 05b, 06, 08, 12 | Kill process after receiver accepts but before receipt is stored; reconcile with no duplicate debit. |
| FR-08 Emergency stop and recovery | 01, 03, 05b, 07, 09, 10 | Freeze concurrent operation admission; retain possible in-flight exposure; reactivation requires fresh consent. |
| FR-09 Tamper-evident activity | 03, 04b, 06, 09, 10, 11, 12 | Denials and changes are durable; checkpoint verification detects tampering; redact sensitive material. |
| FR-10 Alerts and unauthorized-transaction reports | 02, 03, 04a, 04b, 05b, 07, 09, 12 | Dedup alerts, show unknown honestly, and require authenticated actions from alerts. |
| FR-11 Subscription lifecycle | 03, 04b, 07, 09, 11, 12 | Fresh renewal authorization; stop pauses HIAB renewals; external cancellation needs confirmation. |
| FR-12 Research and assistant | 03, 04a, 04b, 07, 09, 10 | Prompt injection and source substitution cannot change policy, payee or privileges. |
| FR-13 Integrations and boundaries | 04a, 05a, 05b, 06, 09, 10 | Independent rail verifier, signed callbacks, provider capability checks and fault injection; mock-only. |
| Non-functional security and resilience | 04b, 05b, 09, 10, 12 | TLS, protected keys, tenant isolation, redaction, bounded queues, restore drills, monitoring and audit integrity. |

### Design review: missing decisions and proposed safeguards

The baseline requirements are strong but do not yet fully specify several implementation contracts. Treat these as **proposed decisions for team review**, not implemented capabilities or production guarantees.

| Gap / questionable assumption | Recommended decision and verification |
|---|---|
| **Rollback of money after a crash** | Separate unsubmitted cancellation, provider cancellation, confirmed failure, unknown, settlement and linked refunds. Crash at each persistence/network boundary; retain exposure until evidence is conclusive. |
| **Kill switch guarantees** | Define the linearization point for local admission, atomically fence it with the authoritative stop epoch, and independently validate at the mock receiver. Already admitted work can complete; do not claim a stop guarantees reversal or that a live provider supports fencing. |
| **Ambiguous or duplicate submission** | Separate logical request key from transport attempt ID; bind a canonical request hash; record claim before network I/O. Receiver key/nonce and effect posting are atomic. A verified duplicate may return a prior result even if the original token expired; it must never authorize a fresh effect or expose data to an unauthenticated caller. |
| **Budget windows and refund credits** | Choose timezone, attribution of outstanding holds across windows, cumulative capture/refund limits and whether refund credit replenishes spending capacity. Default to conservative exposure and no automatic replenishment until the rule is agreed. Test period boundary and concurrent renewals. |
| **Human approval freshness and revoked authority** | Bind user assertion to challenge, intent digest, mandate version, epoch, expiry and principal; only trusted UI may approve. Explicitly define policy on concurrent approval, edited intent, expired authorization, and reactivation. No old token grants new authority. |
| **Risk and policy availability** | Use explainable deterministic signals first; deny unavailable hard controls. If the risk service is mandatory, fail closed or require fresh human approval only where all hard checks pass and policy explicitly allows that fallback. |
| **Provider capabilities and reconciliation SLA** | Require an explicit matrix for direct capture, authorization/capture, idempotency retention, query consistency, signed callbacks, cancellation, partial refund and dispute support. Define bounded polling, unresolved case ownership and manual escalation. Never infer a capability from a mock success. |
| **Notification outage and abuse** | Persist alert and delivery state with event ID; deduplicate, throttle and retry delivery. Notification channels are informational; MFA/approval occurs in the trusted interface only. Agent request quotas cannot disable durable recovery. |
| **Merchant verification freshness** | Record trusted resolver source, timestamp, quote expiry and canonical destination evidence. Verify receiver-side equality and re-resolve before signing/dispatch if stale. An untrusted agent-supplied identifier is not verification. |
| **Data retention, audit and identity** | Specify tenant isolation (including cache keys, queue messages and internal service auth), redact tokens/PII, independently checkpoint audit, protect keys, define retention/erasure and access review. Restore tests must include both databases and reconciliation. |
| **Reliable authorization versus over-engineering** | A modular monolith with transactional PostgreSQL and a separately isolated mock rail/signer is enough for the MVP. Establish explicit contracts for signer and dispatch admission first; avoid adding microservices or ML before proving core invariants. |
| **Subscription control limits** | Distinguish HIAB-initiated renewal from provider-initiated recurring payment. Record cancellation request vs verified confirmation; a stopped local agent cannot stop an externally scheduled debit without provider support. |
| **MVP gates and operational ownership** | Add user approval/stop/recovery tests before enabling any autonomous execution, even in the mock. Assign owners for identity, ledger, rail simulation, security, UX and operations; use synthetic data only until separate production gates are met. |

**Decisions required before implementation:** select a canonical serialization and digest algorithm; define identity/session and tenant boundaries; approve the transition table (including partial capture/refund policy and callback ordering); specify monetary windows, hold expiry and exposure accounting; choose authoritative audit-anchor and key storage; establish provider capability and failure contracts; define approval expiry, notification escalation, operational service levels and incident/restore objectives. Treat partial capture, fees, foreign exchange, split tender, chargebacks and real external recurring mandates as out of MVP scope unless their corresponding ledger and provider contracts are modeled and tested.

The diagrams themselves are intentionally technology-neutral where implementation choices are unresolved. See [GitHub's Mermaid rendering guide](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) for viewing the inline diagrams.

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
| 2 | Build signing and mock-rail verification, idempotency, durable dispatch and reconciliation; pass crash/replay/callback tests. Keep dispatch disabled by default until the Phase 3 approval and stop gates pass. |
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
