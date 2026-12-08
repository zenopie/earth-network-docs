---
sidebar_position: 3.5
title: Deflation
---

# Deflation

Earth issues ERTH at a fixed ceiling of **4 ERTH a second, forever** (see
[Inflation](./inflation.md)). On the other side of the ledger, the protocol
destroys supply continuously—through a five-year scheduled contraction of
protocol-owned liquidity and through activity-driven burns that scale with real
usage.

Rather than diverting protocol fees into a discretionary treasury, surplus fees
are burned. Every ERTH destroyed reduces total supply and lifts the purchasing
power of all four pillars in exact **25 / 25 / 25 / 25** proportion—keeping
deflation aligned with the chain's constitution without governance intervention.

---

## Continuous activity burns

These burns grow with real activity on the chain and run forever.

### DEX swap fees (`swap_fee`)

Every asset on Earth's built-in exchange pairs against **ERTH** (`x/dex`). Every
hop charges a single flat swap fee denominated in ERTH: **half stays in the pool
for liquidity providers and half is burned** (with any odd `uerth` rounding to
the burn). A token-to-token trade routes through ERTH in two hops and burns ERTH
on both.

The swap fee is **reflexive**, recomputed once per UTC day from the prior day's
decayed 14-day chain-wide ERTH volume:

- At launch and low volume, the fee sits at its ceiling (**`0.30%`** per hop,
  `0.15%` burned).
- As volume grows, the fee compresses smoothly toward its floor (**`0.02%`** per
  hop, `0.01%` burned), targeting `fee / 2 >= 1.25 × (86,400 ERTH / daily_volume)`
  so wash-trading Groundworks LP rewards stays strictly unprofitable at every
  volume level.
- Across that slide (`72M → 1.08B ERTH/day`), the exchange burns a steady
  `108,000 ERTH/day` (`1.25 ERTH/sec`). Past the `0.02%` floor, daily ERTH burn
  scales linearly with global trading volume.

### Transaction fees (`gas_fees`)

Every transaction pays its gas fee in ERTH—private transactions directly from a
shielded note. **Half of every fee is burned** (odd `uerth` to the burn) and the
other half goes to validators and their delegators.

### Smart contract burns (`wasm`)

Earth runs permissionless CosmWasm (`x/wasm`). Any application, marketplace,
escrow contract, or business that chooses to burn ERTH (`BankMsg::Burn`)
permanently removes it from circulation. The chain records these burns
separately under `wasm` so third-party commercial burns remain visible alongside
native protocol burns.

---

## Scheduled deflation (Years 0–5)

### Protocol-owned liquidity retirement (`pol_retire`)

Half of the genesis supply (**1,261,440,000 ERTH**—two of the four quarters)
opened the protocol's two initial pools: `ANML/ERTH` and the liquidity auction
pool. Neither position can be withdrawn by governance. Instead, each retires on
a straight line over **five years** from the day its pool opens:

- **ANML/ERTH pool:** each tranche destroys both its ERTH and its ANML
  proportionally, shrinking depth without moving the pool's price while making
  room for independent liquidity providers.
- **Liquidity auction pool:** each tranche withdraws both legs proportionally,
  swaps the bridged spoke asset back into the pool for ERTH, and **burns all of
  the ERTH** (preventing the protocol from ever accumulating a spendable
  treasury of bridged assets).

Over the first five years, POL retirement burns **1,261,440,000 ERTH** while
maximum four-pillar issuance adds **630,720,000 ERTH**. Net ERTH supply
contracts by roughly **630 million ERTH** over that window before counting any
swap, gas, or contract burns.

---

## Protocol cleanup burns

Two smaller mechanisms destroy ERTH that no owner can legitimately claim:

- **Allocation options (`allocation`):** listing a permissionless Caretaker
  option burns the anti-spam listing fee (`1 ERTH` default). Any unclaimed ERTH
  remaining on a pruned option—or forfeited when the human Assembly removes a
  Groundworks option—is burned rather than left stranded.
- **Pool residue (`dex_residue`):** if every LP exits a pool and fractional
  settled rewards remain with no owner, re-seeding the pool burns that residue
  instead of handing it to the next depositor.

---

## ANML deflation (`anml_buyback`)

ANML has its own continuous burn loop. Registered humans can mint up to
`1 ANML` per day, while the individual pillar spends **`1 ERTH/sec`
(`86,400 ERTH/day`)** buying ANML from the `ANML/ERTH` pool and permanently
destroying it.

The buyback is protected by a **one-sided TWAP gate**: if spot rises above the
moving average beyond tolerance, the buyback pauses and holds its ERTH rather
than chasing a spike; when spot sits at or below average, it buys and burns in
full.

---

## Security forfeitures (outside tokenomics counters)

Two additional mechanisms destroy real ERTH supply as part of consensus security
rather than tokenomics:

- **Staking slashing (`x/staking`)** for validator downtime or double-signing.
- **Vetoed governance deposits (`x/gov`)** when a proposal is defeated by veto.

The chain tracks every tokenomics burn source above in exact on-chain counters
(`earthd q earth burns`, `/earth/earth/v1/burns`), grouped by source
(`swap_fee`, `gas_fees`, `pol_retire`, `anml_buyback`, `allocation`,
`dex_residue`, `wasm`). Slashing and vetoed deposits are deliberately excluded
from those counters; `x/bank` is always the exact authority on circulating
supply.

---

## Burn–mint equilibrium

Because gross ERTH issuance is **fixed forever** (`4 ERTH/sec`, or
`345,600 ERTH/day`) while activity burns scale with real commerce:

- **Years 0–5:** scheduled POL retirement makes ERTH strongly net-deflationary
  on its own.
- **Post-Year 5:** gross inflation falls automatically as supply grows, offset
  continuously by swap, gas, and contract burns.
- **At scale:** whenever combined ERTH burns reach `345,600 ERTH/day`, net ERTH
  inflation reaches zero—and above it, total supply contracts permanently while
  all four pillars keep paying their full `1 ERTH/sec`.
