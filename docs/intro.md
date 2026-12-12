---
sidebar_position: 1
slug: /
title: Introduction
---

# Earth Network

Earth Network is a flat, private, self-funding economic network that balances
power evenly between **capital** and **people**. Half of everything the chain
issues is steered by people, one anonymous vote each, and half by capital, in
proportion to bonded stake. Every rule change requires both to agree.

For the full picture of why Earth is built this way and the parallel economy it
is designed to support, read **[The Vision](./vision.md)**.

## How it works

### Four fixed pillars

Earth issues **4 ERTH a second, forever**, split into four equal streams of
`1 ERTH/sec`. Two belong to capital and two to people; in each pair, one pays
individuals by rule and the other funds a collective budget directed by
continuous vote.

| | Paid to individuals, by rule | Shared fund, directed by vote |
| --- | --- | --- |
| **Capital** | **Staking rewards**, paid in proportion to bonded ERTH | **Groundworks fund**, steered by staked ERTH and validators' self-bonds |
| **People** | **ANML buyback**: `1 ERTH/sec` buys and burns the ANML humans claim | **Caretaker fund**: private providers compete to build public goods, funded by each human's anonymous vote |

The split is a compile-time constant—no governance vote can move issuance from
one pillar to another—and the two kinds of weight cannot be converted into each
other.

### Two tokens

- **ERTH** is the capital and settlement asset. It secures the chain through
  staking, pairs every pool on the built-in exchange, pays fees (with surplus
  protocol fees burned), and is what all four pillars issue. It can be held
  **shielded** as private notes or **transparent** in public accounts and
  contracts.
- **ANML** is the daily personhood dividend. Each registered human can claim
  **1 ANML a day**, privately, when they choose to (the app reminds you and
  never acts on its own). A quarter of all ERTH issuance buys ANML back and
  burns it. ANML is always shielded.

### Private personhood and shielded accounts

Personhood is proved with your passport. Your phone reads its chip and builds a
zero-knowledge proof that a government signed it, and the chain checks the
proof. Your name, date of birth, and passport number never leave the phone. One
passport is one registration, tied to no wallet.

Personal activity is private by default: balances, `@handle` payments, swaps,
liquidity, staking, ANML claims, and Assembly votes. Shared economic state is
public: fund payouts, validator stake, pool reserves, and governance tallies.
See [Privacy](./privacy.md).

### Two houses

Every governance proposal must pass both the **stake house** (weighted by bonded
ERTH) and the **Assembly** (one private vote per registered human, two thirds
of votes cast to pass; a proposal with no human votes fails). The Assembly alone
can remove an option from the Groundworks fund. See
[Governance](./governance.md).

### No insider allocation

There are no founder tokens, no team unlock, and no investor tranche. Genesis
supply went to initial liquidity and the registration reward pool, plus `1,000`
ERTH to the first validator's operator account. After genesis, ERTH is earned by
registering, staking, providing liquidity, or earning votes in a fund. See
[Emission](./emission.md).

## Where to start

- **[The Vision](./vision.md)**: the big picture—why Earth is flat, how the
  pieces interlock, and where the system leads.
- **[Registering](./registering.md)**: how to prove you are human.
- **[Privacy](./privacy.md)**: what is private, what is public, and what can
  still leak.
- **[Emission](./emission.md)**: inflation, deflation, burn sources, and supply
  over time.
- **[Using the app](./using-the-app.md)**: payments, handles, swaps, staking,
  and votes.
- **[Governance](./governance.md)**: how rules change.
- **[Running a node](./run-a-node/overview.md)**: joining the network,
  connecting your wallet to your own node, remote signers, and upgrades.
- **[Operations](./operations/trust-store-runbook.md)**: runbooks for
  maintaining the passport trust store.
- **Technical notes**: [proof of personhood](./technical/proof-of-personhood.md),
  [the two fund streams](./technical/allocation.md),
  [the exchange (`x/dex`)](./technical/dex.md),
  [notes for contract authors](./technical/contracts.md),
  [repositories and architecture](./technical/repositories.md), and
  [development guide](./technical/development.md).
