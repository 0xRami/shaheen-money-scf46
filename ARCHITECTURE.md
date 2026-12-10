# Shaheen Money — Technical Architecture

**Direct USDC cash-out to Whish and Digibank in Lebanon and Syria, on Stellar**
SCF #46 · Build Award · Integration Track · v1.1 (December 2026)

| | |
|---|---|
| Stellar building blocks | Bridge · CCTP · Stellar Disbursement Platform · Soroswap |
| Partners | **OwlPay**: regulated US partner for KYC/KYB, USD ↔ USDC and custody of Whish's settlement wallet · **Whish Money**: licensed payout network in Lebanon (signed LOI) · **Digibank**: Stellar-native cash-out network in Lebanon and Syria |
| Platforms | iOS and Android (React Native) · Node.js backend on the Stellar SDK · Horizon and Stellar RPC |
| Standards | SEP-1 · SEP-10 · SEP-24 · SEP-30 · CAP-15 · CAP-33 · Soroban |

---

## 1. Overview

Shaheen Money is a non-custodial Stellar wallet that moves dollars from the US and abroad to recipients in Lebanon and Syria. Users hold their own keys and their own USDC. Shaheen is wallet software: it never holds user keys or user funds, including during a cash-out.

This build connects four Stellar building blocks and two payout partners to the live wallet:

- **Whish and Digibank cash-out:** the recipient pays USDC from their own wallet directly into the payout partner's settlement account, and the partner pays local cash or wallet credit.
- **Bridge** adds a second US on-ramp alongside OwlPay.
- **CCTP** brings native USDC in from other chains.
- **SDP** lets NGOs and employers, starting with Digibank's SDP instance, pay recipients directly into Shaheen.
- **Soroswap** routes every swap to USDC at the best rate across Stellar's DEXs.

**Live today:** non-custodial accounts with SEP-30 recovery, sponsored accounts and fee-bumps, SEP-10/SEP-24 anchor connections, path-payment swaps, and the OwlPay on-ramp and off-ramp.

---

## 2. System architecture

```mermaid
flowchart LR
  subgraph FUND["Fund"]
    OP["OwlPay<br/>US · ACH, wire, debit"]
    BR["Bridge<br/>US · ACH, wire"]
    CC["CCTP<br/>USDC from other chains"]
    SD["SDP<br/>NGO and employer payouts"]
  end

  subgraph WALLET["User wallets"]
    W["Shaheen wallet<br/>user-owned keys · 0 XLM needed"]
    SW["Soroswap Aggregator<br/>any stablecoin → USDC"]
  end

  subgraph SETTLE["Settle and pay out"]
    WW["Whish settlement wallet<br/>owned by Whish · custodied by OwlPay"]
    WH["Whish<br/>cash or Whish wallet credit"]
    DG["Digibank settlement account<br/>Stellar-native · agent cash-out"]
  end

  OP --> W
  BR --> W
  CC --> W
  SD --> W
  W <-->|"swap"| SW
  W -->|"USDC signed by recipient"| WW
  W -->|"USDC signed by recipient"| DG
  WW -.->|"OwlPay converts to USD for Whish"| WH
  O["Shaheen backend"] -->|"payout request"| WH
  WH -->|"signed confirmation"| O
  O <-->|"cash-out order and confirmation"| DG
```

### Components

| Component | Responsibility |
|---|---|
| **Mobile app** | Holds the user's device key in the iOS Keychain / Android Keystore, signs every user transaction on device, renders SEP-24 flows in an in-app browser. |
| **API gateway** | Authenticated app API, partner webhooks (Bridge, Whish, Digibank, OwlPay), rate limiting. |
| **Cash-out orchestrator** | Owns the cash-out state machine: sends Whish and Digibank payout requests, builds the recipient's unsigned payment to the partner's settlement account, verifies confirmations and tracks returns. It never signs a user payment. |
| **Ramp service** | Bridge customers and virtual accounts, OwlPay deposits, CCTP attestation polling and minting. |
| **Swap service** | Soroswap quotes and transaction building; falls back to Stellar path payments. |
| **Transaction service** | Builds, simulates and fee-bumps transactions; manages the channel-account pool; submits to Horizon and Stellar RPC. |
| **Signing service** | Holds the server-account and channel-account keys in a key management service. None of these keys is a signer on any user account. |
| **Reconciliation and monitoring** | Ingests ledger events, matches them against partner records by reference, raises alerts. |

---

## 3. Accounts, keys and signing

| Account | Purpose | Control |
|---|---|---|
| **User account** | Holds the user's USDC and other assets | Device key signs alone (weight 20, thresholds 20); master key disabled (weight 0). Two SEP-30 recovery signers at weight 10 each restore access only together: one run by Shaheen, one by Anclap (`recovery.anclap.com`) |
| **Server account** `GC7TCZ5FDBUCE2FT5YRJZXORGNAWNZHKKRT7Z4BD4BOEGVVGMQW7E5WI` | Sponsors base reserves for user accounts and trustlines (CAP-33) and pays every network fee through fee-bumps (CAP-15) | One operational key signs sponsorships and fee-bumps. Before Tranche 1, configuration changes (signers, thresholds) move to 2-of-3 signing (high threshold 2); the operational key is unchanged |
| **Channel accounts** | Source accounts for Shaheen-initiated Soroban calls (CCTP mints), so calls run in parallel without sequence conflicts | Pool managed by the transaction service |
| **Whish settlement wallet** | Receives cash-out USDC for Whish | Owned by Whish, custodied by OwlPay. Shaheen holds no key |
| **Digibank settlement account** | Receives cash-out USDC for Digibank | Owned and signed by Digibank. Shaheen holds no key |

**Signing model.** The backend builds every user transaction, the app signs it on the device, and the transaction service wraps it in a fee-bump before submission. The user's key never leaves the device. Shaheen's only key on a user account is its SEP-30 recovery signer, which can act only together with Anclap's, so Shaheen cannot move user funds on its own.

On mainnet today, 1,833 of 1,838 user accounts are sponsored by the server account, 1,835 have the master key disabled, and 1,565 carry both recovery signers.

---

## 4. Cash-out with Whish and Digibank

### 4.1 Design

A cash-out is one Stellar payment of USDC, signed on device by the recipient, from the recipient's own account to the payout partner's settlement account. The payment memo carries the cash-out reference, which Shaheen, OwlPay, Whish and Digibank all use to match records.

- **Destination:** the settlement address comes from an allowlist built into the app and backend, never from user input or a partner message.
- **Before signing:** the partner accepts the payout request, so the recipient only pays for a payout the partner has agreed to make.
- **Custody:** USDC moves from the recipient straight to the partner. At no point does Shaheen hold it.
- **No custom contracts:** cash-out uses classic Stellar payments, fee-bumped by Shaheen.

### 4.2 Whish cash-out sequence

```mermaid
sequenceDiagram
  autonumber
  participant R as Recipient app
  participant S as Shaheen backend
  participant W as Whish
  participant L as Stellar
  participant O as OwlPay

  R->>S: Request cash-out (amount, Whish ID)
  S->>W: Payout request (reference, amount, recipient)
  W-->>S: Accepted
  S-->>R: Unsigned USDC payment to Whish settlement wallet, memo = reference
  R->>L: Recipient signs on device, Shaheen fee-bumps
  L-->>W: USDC lands in Whish settlement wallet (custodied by OwlPay)
  W->>R: Verifies recipient, pays cash or credits Whish wallet
  W->>S: Signed payout confirmation
  O->>W: Later, converts USDC to USD and pays Whish's bank account
```

Digibank cash-outs follow the same sequence through Digibank's Cashout API, with the payment landing in Digibank's Stellar settlement account and no OwlPay step.

### 4.3 Cash-out states

```mermaid
stateDiagram-v2
  [*] --> Requested: recipient requests cash-out
  Requested --> Accepted: partner accepts request
  Requested --> Cancelled: partner declines
  Accepted --> Sent: recipient payment confirmed on ledger
  Accepted --> Expired: recipient does not sign in time
  Sent --> Completed: partner confirms payout
  Sent --> Returned: partner returns USDC to recipient
  Completed --> [*]
  Returned --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

A state advances only after its transaction or partner message is verified.

### 4.4 Returns

If a partner cannot complete a payout after the USDC has arrived, it returns the full amount to the recipient's account with the same reference in the memo. For Whish, OwlPay executes the return from the settlement wallet. The return is an ordinary Stellar payment, visible on chain and matched by reference. Shaheen's monitoring flags any cash-out that is still in `Sent` without a confirmation or return after the agreed payout window.

### 4.5 Whish interface

| Message | Contents | Verification |
|---|---|---|
| **Payout request** (Shaheen → Whish) | Cash-out reference, amount, recipient Whish ID | Whish accepts or declines before the recipient signs |
| **Payout confirmation** (Whish → Shaheen) | Cash-out reference, status, Whish transaction ID, timestamp | HMAC signature, timestamp window, idempotency on cash-out reference |
| **Daily settlement report** (Shaheen → Whish) | Cash-outs, amounts, Stellar transaction hashes | Matches the Whish settlement wallet's ledger history and OwlPay's records |

Whish verifies recipients under its own licence and converts settlement USDC to USD through OwlPay.

### 4.6 Digibank interface

| Message | Contents | Verification |
|---|---|---|
| **Cash-out order** (Shaheen → Digibank Cashout API) | Cash-out reference, amount, recipient, chosen agent | Digibank accepts or declines before the recipient signs |
| **Payout confirmation** (Digibank → Shaheen) | Cash-out reference, status, Digibank transaction ID, timestamp | Signature, timestamp window, idempotency on cash-out reference |
| **Settlement** | Recipient's USDC payment to Digibank's Stellar settlement account | Verified directly on chain; no off-chain conversion |

Recipients pick a Digibank agent in Lebanon or Syria from Digibank's live location and agent directory, and collect cash there.

---

## 5. Funding

### 5.1 Bridge: second US on-ramp

1. The user completes Bridge KYC through Bridge's hosted flow.
2. Shaheen creates a virtual account with source `usd` and destination `payment_rail: stellar`, `currency: usdc`, `address:` the user's Stellar account.
3. The app shows the user's dedicated ACH and wire details.
4. Bridge converts each deposit and delivers USDC directly to the user's account. Bridge webhooks update the app in real time.

The USDC trustline is sponsored at onboarding, so every deposit lands without the user holding XLM. US users choose Bridge or OwlPay.

### 5.2 OwlPay: primary US on-ramp (live)

OwlPay verifies US senders, takes ACH, wire and debit deposits, and delivers USDC to the user's Stellar account.

### 5.3 CCTP: cross-chain USDC

```mermaid
sequenceDiagram
  autonumber
  participant U as User EVM wallet
  participant M as Source chain
  participant C as Circle attestation
  participant S as Shaheen backend
  participant F as CctpForwarder (Stellar)
  participant A as User Stellar account

  S-->>U: Burn parameters (domain 27, forwarder, hook data)
  U->>M: depositForBurnWithHook
  S->>C: Poll for attestation
  C-->>S: Message + attestation
  S->>F: mint_and_forward, fee-bumped
  F->>A: USDC delivered
```

- `destinationDomain` is `27`; `mintRecipient` and `destinationCaller` are both the `CctpForwarder` contract.
- The hook data carries the user's Stellar address as `forwardRecipient`. Shaheen builds and validates these parameters before the user signs, so a transfer can never be misaddressed.
- The six-decimal message amount is minted as seven-decimal Stellar USDC.
- Shaheen submits the mint from a channel account and pays the fee; minting is idempotent per message, so retries are safe.

### 5.4 SDP: SDP-ready wallet

1. Shaheen publishes `stellar.toml` at `shaheen.money` with its `SIGNING_KEY` for SEP-10 client-domain verification.
2. Shaheen and each SDP operator allowlist each other's domains.
3. A recipient opens the operator's registration link (`asset`, `domain`, `name`, `signature`) through iOS universal links or Android app links.
4. The app checks the domain against the allowlist, fetches the operator's `stellar.toml`, and verifies the signature against its `SIGNING_KEY`.
5. Shaheen sponsors the trustline for the link's asset if the recipient lacks one.
6. The app authenticates with the operator's SEP-10 server using `home_domain` and `client_domain`, then opens the SEP-24 registration in an in-app browser.
7. The recipient completes registration and receives the disbursement directly in Shaheen, ready to cash out through Whish or Digibank. Digibank's SDP instance is the first operator.

---

## 6. Swaps with Soroswap

1. The swap service requests a quote from the Soroswap API for the user's asset (EURC, AUDD or a local stablecoin) into USDC, with a slippage limit.
2. The Soroswap Aggregator routes across Soroswap, Aquarius, Phoenix, Comet and the Stellar DEX in one atomic transaction.
3. The API builds the transaction with the user's account as source; the app signs it on device; Shaheen fee-bumps and submits it.
4. If the price moves beyond the slippage limit, the transaction reverts and the balance is unchanged.

Stellar path payments remain the fallback route.

---

## 7. Fees and sponsorship

| Cost | Paid by | Mechanism |
|---|---|---|
| Account and trustline reserves | Shaheen | CAP-33 sponsorship from the server account |
| Classic transaction fees, including every cash-out payment | Shaheen | CAP-15 fee-bump from the server account |
| Soroban resource fees (Soroswap swaps) | Shaheen | Simulated with Stellar RPC, then fee-bumped |
| CCTP mint | Shaheen | Submitted from a channel account |

Users never need to hold XLM.

---

## 8. Reconciliation

Every cash-out record carries the cash-out ID, user account, amount, payout partner, partner reference, current state and every transaction hash. The cash-out reference is the Stellar memo, so the ledger, OwlPay's records and the partners' payouts share one key.

| Source | Matched on | Frequency |
|---|---|---|
| Shaheen ledger | Cash-out ID | Real time |
| Stellar payments to settlement accounts | Memo and transaction hash | Real time |
| Whish and Digibank confirmations | Cash-out reference | Real time |
| Returns from settlement accounts | Memo and transaction hash | Real time |
| OwlPay records for the Whish settlement wallet | Transaction hash | Daily |
| Bridge and OwlPay deposits | Deposit ID and Stellar transaction hash | Real time |

Any mismatch raises an alert and holds the affected cash-out until resolved.

---

## 9. Failure handling

| Failure | Behaviour |
|---|---|
| Partner declines the request | Cash-out cancelled before the recipient signs; no funds move |
| Recipient does not sign in time | Request expires; partner notified |
| Partner cannot pay after USDC arrives | Partner returns the USDC to the recipient's account with the same memo |
| No confirmation within the payout window | Alert and escalation to the partner |
| Duplicate or replayed confirmation | Ignored by idempotency on the cash-out reference |
| Invalid confirmation signature | Rejected and alerted |
| Payment to an address outside the allowlist | Blocked before signing |
| Soroban transaction fails or expires | Rebuilt with fresh simulation and resubmitted; state unchanged until confirmed |
| CCTP attestation pending | Polled until available; mint retried safely |
| Swap price outside slippage | Transaction reverts; new quote offered |
| Bridge deposit delayed | Shown as pending until Bridge delivers |
| Server-account balance low | Alert and automatic top-up |
| Lost device | SEP-30 recovery restores access |

---

## 10. Security

- Users sign every payment, including every cash-out, on their own device. Shaheen's only key on a user account is one of two SEP-30 recovery signers (weight 10 against a threshold of 20), so Shaheen cannot move user funds on its own.
- Cash-out USDC moves from the recipient directly to the payout partner. Shaheen never holds funds in transit.
- Settlement addresses come from an allowlist and are checked before signing.
- Whish and Digibank confirmations are signed, time-bounded and processed idempotently.
- Server-account configuration changes need 2 of 3 keys from Tranche 1. Day-to-day sponsorship and fee-bumps use one operational key with no power over user funds.
- SDP links are accepted only from allowlisted domains with valid signatures; SEP-24 content is never scraped.
- CCTP parameters are built server-side and validated before the user signs.
- A full STRIDE threat model and on-chain monitoring plan are delivered in Tranche 2 using SDF's templates.

---

## 11. Monitoring

| Alert | Trigger |
|---|---|
| Unconfirmed payout | Cash-out in `Sent` without confirmation or return near the payout window |
| Reconciliation mismatch | Any unmatched record |
| Balance threshold | Server or channel account below threshold |
| Failure rate | Transaction or webhook failure rate above baseline |
| Pending ramp | Bridge or CCTP transfer pending beyond expected time |

---

## 12. Delivery

| Tranche | Components |
|---|---|
| **T1 · MVP on testnet** | Bridge on-ramp · CCTP · Whish payout integration · Soroban fee sponsorship · mobile flows · reconciliation |
| **T2 · Full testnet loop** | SDP-ready wallet · Soroswap routing · Digibank cash-out · mobile flows · failure recovery · threat model and monitoring |
| **T3 · Mainnet launch** | Mainnet deployment · footprint registration · volume reporting · public release |

All components run on testnet against partner sandboxes before mainnet.

---

## 13. Onchain footprint

| Registered address | Attributes |
|---|---|
| Server account `GC7TCZ…E5WI` | Every sponsored user account and trustline, and every fee-bumped user transaction |
| Whish settlement wallet | Every Whish cash-out payment and return |
| Digibank settlement account | Every Digibank cash-out payment and return |

**Cash-out volume** (the final-tranche metric) is USDC paid from Shaheen user accounts into the Whish and Digibank settlement accounts, minus returns. Bridge, CCTP and SDP inflows into Shaheen accounts are reported separately as funnel data and do not count toward the metric.

---

## Changes in v1.1

- **Cash-out without escrow.** v1.0 locked each cash-out in a Trustless Work escrow whose roles were all held by Shaheen keys. Recipients now pay the licensed partner directly from their own wallet, so Shaheen never controls funds in transit. Trustless Work is removed from the build.
- **Accounts match mainnet.** The sponsor and fee roles are one server account today, documented with its address. Moving its configuration changes to 2-of-3 is scheduled before Tranche 1.
- **One volume definition.** Section 13 and the final-tranche metric now measure the same thing.
