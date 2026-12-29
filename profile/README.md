# Gryd Lock

**A Pre-Transaction Fraud Warning System for the Stellar Network**

Gryd Lock reviews unsigned Stellar transactions in a Chromium extension before they reach a supported wallet. It shows operation details, highlights sensitive changes, and lets users cancel or continue. Destination scoring is optional and off by default.

**Testnet preview.** [Run the extension demo](https://github.com/Gryd-lock/grydlock-extension#try-it) using unsigned XDR and a simulated wallet. The [Soroban reference contract](https://github.com/Gryd-lock/grydlock-oracle-adapter/tree/main/contract) serves fixed synthetic scores. These cannot establish whether a real address is safe.

## Overview

On most chains, a fraud tool can intervene after a transaction is broadcast. On Stellar it cannot:
transactions settle in roughly five seconds and cannot be reversed or halted once submitted. The
only moment at which a user can still be protected is **before they sign.** Gryd Lock is built
entirely around that constraint. It inserts a risk check into the narrow window between "user
initiates a transaction" and "user approves it," and uses that window to surface a fraud signal the
user would otherwise never see.

## Problem Statement

Ordinary Stellar users have no way to tell a legitimate destination from a fraudulent one at signing
time. Wash-trading schemes, scam tokens, and social-engineering attacks all present as normal
transactions in the wallet UI. Because settlement is final, a user who signs a malicious transaction
has no recourse.

Pre-signing transaction scanners have proven effective on other ecosystems. Blowfish, Pocket
Universe, and Fire all intercept the Ethereum signing flow, simulate or classify the pending
transaction, and warn the user before approval. Gryd Lock adapts this pattern to Stellar. The
concept transfers directly; the interception mechanism does not, because Stellar has no universal
injected wallet provider. Each Stellar wallet exposes its own signing API, so interception is
per-wallet. Gryd Lock therefore targets one wallet first — Freighter, the most widely used
browser wallet in the ecosystem — and generalises to others once the pattern is proven.

## Research Questions

1. Can an on-chain risk score be queried fast enough to warn a user before they sign a Stellar
   transaction, without adding friction that pushes users to disable the tool?
2. Which destination-level and asset-level signals indicate fraud reliably enough to justify a
   warning, without a false-positive rate that trains users to ignore it?
3. How should a pre-signing warning be designed so that a non-expert user understands the risk and
   acts on it, rather than clicking through it?

## Features

- **Pre-signing interception**: hooks the wallet signing flow and reads the unsigned transaction
  before the user approves it
- **Four-tier warning system**: maps a 0–100 risk score to Low / Elevated / High / Critical
  warnings
- **Pluggable risk oracle**: consumes a risk score from a Soroban smart contract behind a stable
  adapter interface (`grydlock-oracle-adapter`); holds no scoring logic of its own
- **Non-blocking by design**: never blocks a transaction — it warns, and the user always decides
- **Freighter-first targeting**: Stellar has no universal injected wallet provider, so interception
  is implemented per-wallet, starting with Freighter and generalising once proven

## Architecture

```mermaid
graph TD
    A[User initiates transaction in a Stellar wallet] --> B[Gryd Lock intercepts the unsigned transaction via the Freighter signing flow]
    B --> C[Decode transaction XDR: extract destination address / asset]
    C --> D[Query the on-chain risk oracle via Soroban: risk score 0-100]
    D --> E[Map score to a warning tier: show warning]
    E --> F[User proceeds or cancels: Gryd Lock never blocks]
```

### Warning Tiers

| Score  | Tier     | Behaviour                                   |
|--------|----------|---------------------------------------------|
| 0–20   | Low      | Proceed silently or show a green indicator  |
| 21–50  | Elevated | Soft warning                                |
| 51–75  | High     | Strong warning, require explicit confirm    |
| 76–100 | Critical | Recommend abort and explain why             |

### The Risk Oracle

Gryd Lock consumes a **0–100 risk score** for a destination address or asset from an on-chain risk
oracle — a Soroban smart contract exposing a `get_score()` read. The oracle is a **pluggable
component behind a stable interface** (`grydlock-oracle-adapter`); Gryd Lock is agnostic to which
engine produces the score and holds no scoring logic of its own. This separation keeps the warning
layer independent of any particular detection backend.

## Methodology

The build follows five phases, ordered so that nothing is written before its foundation exists.

1. **Literature review** — pre-signing interception, blockchain transaction finality, and existing
   scanner UX. Establishes what has worked elsewhere and what must change for Stellar.
2. **System design** — the full architecture above is fixed before code, including the wallet-specific
   interception strategy and the adapter interface.
3. **Build** — the browser extension, the Freighter signing proxy, the oracle adapter, and the
   warning UI.
4. **Testing** — labelled destinations on Stellar testnet (`grydlock-testkit`). Measure query
   latency, classification accuracy, and false-positive rate.
5. **Evaluation** — user comprehension of the warning and its real protective value.

## Evaluation Plan

- **Latency**: time from signing intent to displayed warning. Target: fast enough to feel
  instant, so users do not disable the extension to avoid the wait.
- **Accuracy**: correct tier assignment against a labelled set of known scam and wash-trading
  destinations on testnet.
- **False-positive rate**: proportion of clean destinations wrongly warned. This is the metric that
  determines whether users keep the tool on.
- **Comprehension**: whether non-expert users correctly interpret and act on each tier. A warning
  nobody understands provides no protection.

## Project status

The extension intercepts supported Freighter and Albedo requests. It decodes the transaction locally and marks effects it cannot verify. The [reference registry](https://github.com/Gryd-lock/grydlock-oracle-adapter/blob/main/contract/deployments/testnet.json) contains 73 synthetic records. The [testkit](https://github.com/Gryd-lock/grydlock-testkit) has 73 synthetic destinations and 41 transaction fixtures. The [testnet evaluation](https://github.com/Gryd-lock/grydlock-testkit/blob/main/reports/expanded-registry.md) covers 113 of 114 examples. The balance claim with no identifiable counterparty remains unscored.

On mainnet, users can separately opt into live StellarExpert directory warnings for accounts, issuers and contracts. The provider sees the checked identifiers. The extension treats an unlisted destination as unknown. These checks do not rely on the synthetic registry.

## Roadmap

1. Verify the browser and adapter against the same testnet contract on every release.
2. Evaluate a documented source of independent risk reports, including expiry, corrections and removal requests.
3. Measure false positives on held-out data and publish the limitations alongside results.
4. Conduct consent-based usability tests with wallet users before making protection claims.

## Tech Stack

- **TypeScript / JavaScript** — extension logic
- **React** — warning UI inside the extension popup
- **Stellar SDK (JS)** — decoding unsigned transaction details before signing
- **Soroban SDK** — querying the on-chain risk oracle
- **Stellar Testnet** — all development and evaluation

## Background Reading

**Transaction finality and interception**
- Stellar Developer Documentation — stellar.org/developers
- Soroban smart contract documentation
- Blowfish and Pocket Universe technical blogs (Ethereum pre-signing scanners — closest analogues)

**Fraud detection theory**
- Bart Baesens — *Fraud Analytics Using Descriptive, Predictive, and Social Network Techniques*
- Benford, F. (1938) — the original first-digit law paper

**Warning UX**
- Steve Krug — *Don't Make Me Think* (a warning nobody understands is useless)

## Repositories

| Repo | Role |
|---|---|
| `grydlock-extension` | The product — interception + warning UI |
| `grydlock-oracle-adapter` | Pluggable risk-score client (Soroban) |
| `grydlock-research` | Design study, threat model, evaluation methodology |
| `grydlock-testkit` | Testnet fixtures and score stubs |
| `.github` | Org profile and community files |

---

*Gryd Lock is an independent Stellar project. Local transaction checks work offline. The public directory and the testnet registry are optional sources with separate trust and privacy implications.*

## Contributor priorities

Start with one issue in the table. Check for an existing assignment or linked pull request first. Each contribution should include a reproducible example and a regression test. Use synthetic data when sharing transaction examples.

| Area | Next work | Evidence for review |
| --- | --- | --- |
| Testkit | [Look-alike issuers](https://github.com/Gryd-lock/grydlock-testkit/issues/97) and [address poisoning](https://github.com/Gryd-lock/grydlock-testkit/issues/98) | Pair every risky fixture with a clean control and document expected outcomes. |
| Extension | [Trustline flags](https://github.com/Gryd-lock/grydlock-extension/issues/203) and [wallet confirmation](https://github.com/Gryd-lock/grydlock-extension/issues/282) | Show which account is affected and how a user verifies the signing request. |
| Accessibility | [Browser checks](https://github.com/Gryd-lock/grydlock-extension/issues/266) | Exercise keyboard navigation and automated accessibility checks in all warning states. |
| Oracle operations | [Contract expiry monitoring](https://github.com/Gryd-lock/grydlock-oracle-adapter/issues/127) and [cancellation](https://github.com/Gryd-lock/grydlock-oracle-adapter/issues/126) | Demonstrate failure and recovery without treating unavailable scores as zero. |
| Contract policy | [Interface upgrades](https://github.com/Gryd-lock/grydlock-oracle-adapter/issues/129) | Test version mismatch and document how clients migrate. |
