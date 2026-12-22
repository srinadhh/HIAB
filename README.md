# HIAB: an AI agent you can trust with your money

HIAB is an **AI financial planner buddy**: a chatbot and money manager that tracks subscriptions, makes payments and does financial research for you.

AI handling money is only useful if people can trust it. So the heart of HIAB is the **payment control layer**: the safety system that sits between the AI agent and a real payment. It decides what the agent may pay for, proves to the bank that a payment was authorised, asks the user when it matters, lets them stop everything instantly, and keeps an honest record of it all.

> **Status: design stage.**
> - Payments run on a **mock payment rail**. Real money needs security, compliance and licensing work first.
> - The tech stack below is a **proposal** and has not been confirmed yet.

---

## Contents

- [Objectives](#objectives)
- [Why this matters](#why-this-matters)
- [What makes HIAB different](#what-makes-hiab-different)
- [Principles](#principles)
- [Architecture](#architecture)
- [Components](#components)
- [Workflows](#workflows)
- [Tech stack](#tech-stack)
- [Planned repository layout](#planned-repository-layout)
- [Build order and roadmap](#build-order-and-roadmap)
- [Use in fintech](#use-in-fintech)
- [Open questions](#open-questions)
- [License](#license)

---

## Objectives

The control layer answers five questions every time an AI agent wants to spend money:

| # | Question | HIAB's answer |
|---|---|---|
| 1 | **Boundaries:** how much, how often, where, and for how long? | A **spending mandate** that the user creates, views, edits, pauses and revokes |
| 2 | **Proof:** how does the bank know this payment was allowed? | A **signed, one-time authorisation token** that travels with every payment |
| 3 | **Asking a human:** when should the agent stop and check? | An **ask-or-go** decision: a ₹40 refill goes through, a ₹40,000 flight waits for approval |
| 4 | **Kill switch:** how do I stop everything? | One action covers payments in flight, standing permissions and subscriptions signed up months ago |
| 5 | **Record:** what happened, and why? | An **append-only activity timeline**: what was bought, why the agent believed it was allowed, and what it will do next |

## Why this matters

- **AI agents are starting to act, not just advise.** Booking, paying and subscribing on someone's behalf is where assistants are heading. The barrier is trust, not technology.
- **Agents can be tricked.** A malicious web page or message can push an agent to pay the wrong party (prompt injection). The protection has to live outside the AI.
- **Disputes have no clear answer today.** When an agent makes a payment the user didn't expect, the bank can't tell whether it was authorised, a mistake or fraud. Without proof, every dispute becomes a costly argument.
- **Regulators expect consent.** In India, RBI rules on e-mandates and additional authentication already assume a human approved the payment. An agent layer has to show how that consent was given.
- **Forgotten subscriptions are already a pain point.** An agent that signs up for things makes this worse unless cancelling is built in from day one.

## What makes HIAB different

Today's approaches each solve one piece of the problem: card-network tokens for agents, in-chat checkout protocols, open agent-payment protocol specs, delegated UPI payments, and virtual cards with spend limits. HIAB brings the whole problem together into **one layer that the user controls**:

1. **User-side and works with any payment rail.** One mandate controls the agent across UPI, cards and netbanking. The user owns the rules, not the card issuer or the merchant.
2. **Proof tied to purpose, used once.** Each token binds the user, agent, merchant, amount, purpose, exact mandate version and a one-time nonce. Every payment comes with dispute-ready evidence.
3. **The AI is never in the decision.** Allow, ask and deny come from fixed rules. The agent never holds signing keys and can't reach the bank directly. Even a fully compromised agent can only *ask*; it can't *pay*.
4. **ML can only make things stricter.** The anomaly score can turn "go" into "ask", never "ask" into "go". You get the benefit of ML without the risk of ML approving a bad payment.
5. **Graduated decisions with reasons.** Payments aren't simply all approved or all blocked. Each one is **go**, **ask** or **deny**, with a reason the user can read.
6. **A kill switch for past, present and future.** It revokes standing permissions, cancels unsettled payments, invalidates tokens already issued, flags settled payments for refund review, and pauses agent-created subscriptions until the user decides.
7. **A record that explains, including refusals.** Denied and escalated attempts are logged too, in a tamper-evident hash chain.
8. **Every payment is tied to a rule version.** Mandates keep their full history, so "which rules were in force when this was paid?" always has an answer.
9. **Built for India first.** Amounts in rupees, MCC-based categories, Indian calendar day and month for caps, designed to map onto UPI AutoPay and RBI e-mandate rules.
10. **Compatible with emerging standards.** Token fields follow the naming used by open agent-payment protocols, so HIAB can work alongside them rather than against them.

## Principles

- **Hard rules the model cannot override.**
- **The agent requests; the control layer decides.**
- **ML only helps decide when to ask a human, and can only make decisions stricter.**
- **Mock payment rail first.** No real money until security and licensing are in place.
- **Every agent action is reversible or reviewable.**

## Architecture

```
            ┌────────────────────────── User (web app / PWA) ───────────────────────────┐
            │   mandates · approvals (passkey) · activity timeline · kill switch         │
            └───────────────┬───────────────────────────────────────────▲────────────────┘
                            │ chat                                      │ push: "approve?"
                            ▼                                           │
                    ┌───────────────┐   MCP tool call          ┌────────┴─────────────────┐
                    │  AI agent     │ ───────────────────────► │      CONTROL LAYER       │
                    │  (chatbot)    │   request_payment(...)   │                          │
                    │  no keys,     │ ◄─────────────────────── │  1 mandate store         │
                    │  no bank      │   go / ask / deny +      │  2 token signer (Ed25519)│
                    │  access       │   reason                 │  3 ask-or-go engine      │
                    └───────────────┘                          │  4 kill switch           │
                                                               │  5 activity record       │
                                                               └────────┬─────────▲───────┘
                                                  payment + signed token │         │ signed webhooks
                                                                         ▼         │
                                                               ┌───────────────────┴──────┐
                                                               │  MOCK BANK (payment rail)│
                                                               │  verify → authorise →    │
                                                               │  capture → settle        │
                                                               └──────────────────────────┘
```

## Components

### 1. Spending mandate

The user's rules for the agent.

- **Fields:** mandate id, user id, agent id, per-payment cap, total cap, start and end dates, allowed and blocked merchants or categories, approval threshold, currency, status (`active`, `paused`, `revoked`).
- **Actions:** create, view, edit, pause, revoke. Every edit creates a new version, and old versions are never changed.
- **Rule:** anything outside the mandate is denied.
- **Money** is stored as whole paise (`BIGINT`) with an ISO 4217 currency code, never as floating-point numbers.
- **Categories** use ISO 18245 Merchant Category Codes (MCC).
- **Caps** are computed from the payment ledger over a calendar window in `Asia/Kolkata` time, not from a counter that needs resetting.
- **Race safety:** the mandate row is locked (`SELECT … FOR UPDATE`) while a payment is checked.

### 2. Proof of authorisation

A signed token that travels with the payment.

- **Format:** JWS compact token, signed with **EdDSA (Ed25519)**.
- **Claims:** `iss`, `sub` (user), `act` (agent), `mandate_id`, `mandate_ver`, `merchant`, `amount`, `currency`, `purpose`, `iat`, `exp` (about 5 minutes), `jti` (one-time nonce).
- **Signed by** the control layer only. Public keys are published at `/.well-known/jwks.json`.
- **Sent** with the payment request, e.g. in a `Payment-Authorization` header.
- **The mock bank checks** the signature, expiry, nonce (never seen before and not revoked), amount and merchant.

### 3. Ask-or-go engine

Decides whether a payment goes, waits for the user, or is refused.

- **Hard rules (first):**
  - outside the mandate → **deny**
  - above the user's approval threshold, or a payee never seen before → **ask**
  - otherwise → **go**
- **Anomaly score (second):** simple statistics first (robust z-score on amount per merchant or category, a new-payee flag, hour-of-day patterns), with a model such as Isolation Forest later.
- **Final result = the stricter of the rules and the score** (go < ask < deny).
- **Asking the user:** a push notification; approval needs a passkey, which also proves the human approved. No answer before the timeout means **deny**.

### 4. Kill switch

One action that stops everything.

- Revoke all mandates and refuse to sign new tokens.
- Cancel payments that haven't settled yet.
- Add already-issued tokens to a revocation list the bank checks.
- Flag settled payments for refund review.
- Pause recurring permissions. List agent-created subscriptions with their next charge date so the user can keep or cancel each; renewals stay blocked until they decide.

### 5. Activity record

An honest, permanent timeline.

- **Append-only:** a database trigger blocks updates and deletes, and the app's database role can only insert and read.
- **Tamper-evident:** each entry stores a SHA-256 hash of the previous entry's hash plus its own content.
- **Each entry:** item, merchant, amount, time, mandate id and version, plain-language reason, human approval (who and when), next action.
- **Includes denied and escalated attempts**, not only successful payments.
- **Reasons** come from the rule engine's reason codes through fixed templates, never from the LLM.

### 6. Mock bank

A stand-in payment rail for development and demos.

- Separate service with its own database.
- Verifies tokens (signature, expiry, nonce, revocation list, amount, merchant).
- Moves payments through `authorised → captured → settled`, with a delay before settling.
- Sends signed (HMAC-SHA256) webhooks back to the control layer for every state change.

### 7. AI agent (after the core)

The chatbot the user talks to.

- An LLM with tool use.
- Connected to the control layer through an **MCP server** that exposes only `request_payment`, `list_mandates` and `get_activity`.
- Holds no signing keys and has no route to the bank.

## Workflows

### Setup: granting permission

1. The user signs in with a passkey.
2. The user registers an agent, which gets its own client credentials.
3. The user creates a mandate. It is stored as version 1 and logged.
4. Edits, pauses and revocations each create a new version and a log entry.

### Making a payment

1. **Intent:** the user asks the chatbot to buy something. The agent calls `request_payment(merchant, amount, currency, purpose)`.
2. **Identify:** the control layer authenticates the agent and loads the user's active mandate.
3. **Kill check:** if the kill switch is on → **deny**.
4. **Hard rules:** deny, ask or go, as described above.
5. **Anomaly score:** can only make the result stricter.
6. **Branch:**
   - **deny** → the reason goes back to the agent, which tells the user
   - **ask** → go to the approval workflow
   - **go** → continue
7. **Sign:** the control layer issues a short-lived, one-time token.
8. **Pay:** the request goes to the mock bank with the token.
9. **Verify and settle:** the bank checks the token, then authorises, captures and settles, sending a signed webhook at each step.
10. **Reply and record:** the agent confirms to the user, and the log stores what was bought, why it was allowed and the next action.

### Asking the human

1. A pending approval is created and the user gets a push notification.
2. The user sees the merchant, amount, purpose, why it was flagged and any anomaly signals.
3. **Approve** needs a passkey; **Reject** is one tap.
4. No answer before the timeout means **deny**.
5. On approval, the payment continues from the signing step, and the approval is saved in the log.

### Kill switch

1. The user presses **Kill** and confirms with a passkey.
2. A kill flag is set at once, so no new tokens can be signed.
3. All mandates are revoked in one transaction.
4. All unexpired tokens go onto the revocation list.
5. Unsettled payments are cancelled; settled ones are flagged for refund review.
6. Agent-created subscriptions are paused and listed for keep-or-cancel.
7. Every step is logged.

### Subscription renewals

1. A daily scheduled job finds subscriptions due for renewal.
2. Each renewal goes through the full payment workflow, with a fresh check and a fresh token. There is no lasting pass for a subscription signed up months ago.
3. If the subscription is paused or its mandate is revoked → **deny**, log it and notify the user.

### Reviewing the record

The user opens the timeline to see every attempt, including denials, with the reason, the mandate version, who approved it and what happens next. They can filter by mandate, merchant or outcome, and the hash chain shows that no entry was changed or removed.

## Tech stack

*Proposed, not yet confirmed.*

### Backend and control layer

| Area | Choice |
|---|---|
| Language and API | Python 3.13, FastAPI, Pydantic v2 |
| Database | PostgreSQL 17, SQLAlchemy 2.0, Alembic migrations |
| Cache, nonces, kill flag | Redis 7 |
| Background and scheduled jobs | Celery 5 + Celery Beat |
| Token signing | PyJWT + `cryptography` (Ed25519); HashiCorp Vault Transit or a cloud KMS later |
| User sign-in and approvals | Passkeys via `py_webauthn`; short-lived JWT sessions |
| Agent identity | OAuth2 client credentials, one client per agent |
| Notifications | Web Push (`pywebpush`) |
| Anomaly score | NumPy first, scikit-learn later |

### Frontend

| Area | Choice |
|---|---|
| Framework | Next.js 16 (App Router), TypeScript |
| Styling and components | Tailwind CSS, shadcn/ui |
| Data fetching | TanStack Query, with types generated from the API's OpenAPI schema (`openapi-typescript`, `openapi-fetch`) |
| Forms and validation | React Hook Form + Zod |
| Passkeys | `@simplewebauthn/browser` |
| Tables and charts | TanStack Table, Recharts |
| Rupee formatting | `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })` |
| Mobile | Installable PWA first; React Native with Expo later if needed |

### Agent, testing and delivery

| Area | Choice |
|---|---|
| Agent | LLM with tool use, connected through a Python MCP server |
| Backend tests | pytest + Hypothesis (property tests for the money rules) |
| Frontend tests | Vitest, Playwright |
| Local setup and CI | Docker Compose, GitHub Actions |

## Planned repository layout

```
HIAB/
├── control-layer/      FastAPI service: mandates, tokens, ask-or-go, kill switch, activity record
├── mock-bank/          FastAPI service: token verification and payment states
├── web/                Next.js app: mandates, approvals, timeline, kill switch
├── agent/              Chatbot and MCP server (after the core)
├── docs/               Design notes and decisions
├── docker-compose.yml
└── README.md
```

## Build order and roadmap

**Core (in order):**

1. **Spending mandate:** create, view, edit, pause and revoke, with version history.
2. **Proof of authorisation:** signed token and mock bank verification.
3. **Ask-or-go:** hard rules first, then the anomaly score.
4. **Kill switch:** revoke, cancel, revocation list, refund review, subscription review.
5. **Activity record:** append-only timeline with plain-language reasons.

**After the core:**

- Subscription management
- The chatbot
- Financial research
- Real payment integration, through a licensed payment aggregator, for UPI AutoPay and e-mandates

## Use in fintech

HIAB's control layer is useful beyond its own app. Any company whose AI touches money can use it:

| Who | How they use it | What they gain |
|---|---|---|
| **Banks and card issuers** | Check agent tokens when authorising payments; offer "AI permissions" in their app | Fewer fraud disputes, clear evidence, a regulator-friendly story |
| **Payment gateways and aggregators** | Offer merchants "agent-ready checkout" that accepts verified agent payments | Lower chargeback risk and a new product |
| **Neobanks, budgeting and wealth apps** | Let their own AI assistant pay bills, SIPs and top-ups safely | AI features without building safety from scratch |
| **Corporate spend management** | Give AI procurement or travel agents mandates that match company policy | Policies enforced automatically, with an audit trail |
| **Lending and BNPL** | Agent-initiated EMI or repayment within mandate caps | Automated repayment with clear consent |
| **Insurance** | Agent-managed premium renewals, with ask-or-go on price changes | Fewer missed renewals, no surprise charges |
| **Compliance and audit** | Use the tamper-evident log as evidence | Less manual investigation |

**Delivery options:** REST API and SDKs, an MCP server for AI agent builders, white-label screens for mandates, approvals and the timeline, and self-hosted deployment for banks (RBI requires payment data to be stored in India).

## Open questions

- Confirm the tech stack, team size and deadline.
- Demo or design document as the first deliverable?
- Country and payment rail (India and UPI assumed so far).
- Do spending caps reset daily or monthly?
- How exactly are categories defined (MCC alone, or a simpler user-facing grouping on top)?

## License

[MIT](LICENSE)
