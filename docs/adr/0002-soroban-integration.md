# ADR-0002: Soroban Contract Integration Approach

| Field   | Value                          |
|---------|--------------------------------|
| Status  | Accepted                       |
| Date    | 2026-05-26                     |
| Authors | StellarStream contributors     |

## Context

StellarStream needs to interact with its Soroban smart contract for stream
lifecycle operations (create, claim, cancel, pause, resume). Two integration
strategies were evaluated:

1. **Server-side signing** — the backend holds a Stellar keypair
   (`SERVER_PRIVATE_KEY`) and builds, signs, and submits Soroban transactions on
   behalf of users.
2. **Client-side signing** — the React frontend uses the Freighter browser
   wallet to let each user sign their own transactions directly against the
   contract.

Either approach could work in isolation, but they have very different security,
UX, and operational profiles.

## Decision

StellarStream adopts a **hybrid approach**:

| Operation | Signing side | Rationale |
|-----------|-------------|-----------|
| `create_stream` | **Server** | Sender does not need a Freighter wallet; the backend escrows funds from the server keypair. |
| `cancel` | **Server** | Only the original sender (represented by the server keypair) can cancel. |
| `pause_stream` / `resume_stream` | **Server** | Administrative operations that mirror the cancel authority model. |
| `claim` | **Client (Freighter)** | The *recipient* proves ownership of their account by signing the claim transaction in the browser. |

### Why server-side signing for most operations

* **Lower onboarding friction** — Users can create and manage streams through
  the REST API or dashboard without installing a browser extension.
* **Backend-driven automation** — The indexer, reconciliation job, and webhook
  worker already run server-side; keeping signing in the same process avoids an
  extra round-trip to a client.
* **Atomic local bookkeeping** — The backend writes to SQLite and submits the
  Soroban transaction in the same request handler. If submission fails it can
  roll back the local record immediately.

### Why client-side (Freighter) signing for claims

* **Proof of recipient identity** — `claim` requires the recipient's
  `require_auth()` on-chain. Having the recipient sign directly means the
  backend never needs to hold or proxy recipient secrets.
* **Custody boundary** — Claimed funds transfer from the contract escrow
  straight to the recipient's wallet. Keeping that signature client-side
  prevents the server from ever being able to redirect those funds.

## The `SERVER_PRIVATE_KEY` pattern

The backend expects a Stellar secret key in the `SERVER_PRIVATE_KEY` environment
variable (56 characters, starts with `S`). At startup the key is loaded once:

```
backend/src/services/streamStore.ts  →  Keypair.fromSecret(process.env.SERVER_PRIVATE_KEY)
```

This keypair is used to:

1. **Fund escrow** — `create_stream` transfers `total_amount` from the server
   account into the contract.
2. **Sign admin transactions** — cancel, pause, and resume are built with the
   server keypair as the transaction source and signer.
3. **Source account for fees** — Every Soroban invocation needs a funded source
   account to pay network fees; the server keypair fills that role.

### Startup validation

`backend/src/config/validateEnv.ts` validates at boot:

* Both `CONTRACT_ID` and `SERVER_PRIVATE_KEY` must be present unless
  `SOROBAN_DISABLED=true`.
* `CONTRACT_ID` must be 56 characters starting with `C`.
* `SERVER_PRIVATE_KEY` must be 56 characters starting with `S`.

If validation fails the process exits immediately with a descriptive error,
preventing the server from running in a half-configured state.

### Local development without a key

Setting `SOROBAN_DISABLED=true` bypasses all Soroban checks, allowing the
backend to run in a purely off-chain mode for UI and API development. When this
flag is active, any configured `SERVER_PRIVATE_KEY` is ignored and a warning is
logged.

## Hybrid flow: server creates, client claims

The full lifecycle is:

```
┌──────────┐        ┌──────────┐        ┌──────────────┐        ┌────────┐
│  Sender  │        │ Backend  │        │   Soroban    │        │Recipient│
│  (UI)    │        │ (server  │        │  Contract    │        │  (UI +  │
│          │        │  keypair)│        │              │        │Freighter│
└────┬─────┘        └────┬─────┘        └──────┬───────┘        └────┬────┘
     │  POST /streams    │                     │                     │
     │──────────────────>│                     │                     │
     │                   │  create_stream()    │                     │
     │                   │  [signed by server] │                     │
     │                   │────────────────────>│                     │
     │                   │     stream_id       │                     │
     │                   │<────────────────────│                     │
     │   201 { stream }  │                     │                     │
     │<──────────────────│                     │                     │
     │                   │                     │                     │
     :     ...time passes, tokens vest...      :                     │
     │                   │                     │                     │
     │                   │                     │   GET claimable     │
     │                   │                     │<────────────────────│
     │                   │                     │   claimable amount  │
     │                   │                     │────────────────────>│
     │                   │                     │                     │
     │                   │                     │  claim() [signed    │
     │                   │                     │  by recipient via   │
     │                   │                     │  Freighter]         │
     │                   │                     │<────────────────────│
     │                   │                     │  tokens transferred │
     │                   │                     │────────────────────>│
     │                   │                     │                     │
     :     ...indexer picks up Claimed event...                      :
     │                   │                     │                     │
```

## Security trade-offs

### Risks of server-side signing

| Risk | Mitigation |
|------|------------|
| **Key compromise** — A leaked `SERVER_PRIVATE_KEY` allows an attacker to create, cancel, or pause any stream and drain the server account. | Store the key in a secrets manager or encrypted env; never commit it to git. The `.env.example` file contains only placeholder values. |
| **Single point of trust** — Users must trust the backend operator not to misuse the signing key. | Acceptable for the current MVP/testnet phase. For mainnet, consider a multi-sig server account or an HSM-backed signer. |
| **Replay / misuse** — A compromised backend could submit duplicate transactions. | The Soroban contract enforces its own invariants (e.g., `require_auth`, balance checks, idempotent state transitions). The backend also validates requests via Zod schemas before signing. |

### Risks of client-side signing (claims)

| Risk | Mitigation |
|------|------------|
| **Phishing** — A malicious site could prompt Freighter to sign a harmful transaction. | Freighter displays transaction details for user review before approval. The contract's `require_auth` ties the claim to the correct recipient address. |
| **Wallet unavailability** — Recipients without Freighter cannot claim. | Current scope targets the Stellar ecosystem where Freighter is the standard wallet. Future work may add WalletConnect or a server-assisted claim fallback. |

### Why not full client-side signing?

* Would require every user (senders included) to install Freighter.
* The backend would still need to index events and maintain local state, so a
  server component is unavoidable.
* Server-signed stream creation keeps the API stateless from the client's
  perspective — a simple `POST /api/streams` is all that is needed.

### Why not full server-side signing?

* The server would need to hold or proxy recipient keys to execute claims,
  violating the custody boundary.
* `claim` transfers tokens out of escrow to the recipient; having the recipient
  sign this step is the strongest guarantee that funds go to the right account.

## Consequences

* The backend **must** have a funded Stellar account whose secret key is
  provided as `SERVER_PRIVATE_KEY`.
* Operators must treat `SERVER_PRIVATE_KEY` with the same care as a database
  root password — rotate it periodically, audit access, and never log it.
* The frontend claim flow depends on Freighter; future wallet support (e.g.,
  xBull, Lobstr, WalletConnect) will require extending the signing adapter.
* Moving to mainnet will require revisiting the server keypair model — a
  multi-sig or threshold-signing scheme is recommended to limit blast radius.

## Related documents

* [Contract Bindings Workflow](../CONTRACT_BINDINGS.md) — how TypeScript
  bindings for the Soroban contract are generated and consumed.
* [Deployment Guide](../../DEPLOYMENT.md) — environment variable setup
  including `SERVER_PRIVATE_KEY`.
* [README § Smart Contract Behavior](../../README.md#5-smart-contract-soroban-behavior) —
  contract methods and data model.
