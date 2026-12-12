---
sidebar_position: 5
title: Emission
---

# Emission

Earth issues up to **4 ERTH a second, forever** (`126,144,000 ERTH` a year).
The rate is fixed in the software—it does not halve, and no vote can change it.
Issuance is paired with a five-year scheduled burn of protocol-owned liquidity
and continuous activity burns that scale with use.

---

## Inflation: four fixed pillars

The `4 ERTH/sec` ceiling splits into four equal pillars of **`1 ERTH/sec`**:

| Pillar | Who decides | Who receives |
| --- | --- | --- |
| **Staking rewards** | Capital | Stakers, in proportion to bonded ERTH (compounded daily via `derth`, 21-day unbonding) |
| **ANML buyback** | People | Permanent protocol buyer: `1 ERTH/sec` buys and burns the `1 ANML/day` humans claim |
| **Caretaker fund** | People, one anonymous vote each | Private providers competing to build public goods |
| **Groundworks fund** | Capital, by voting stake and self-bonds | Liquidity rewards, emergency reserve, and governance-approved options |

A fund with no votes issues nothing—emission nobody directed is never created.
For how the Caretaker and Groundworks funds are voted, leased, and managed, see
[Governance](./governance.md#steering-the-two-funds).

---

## Genesis supply

Genesis created **2,522,880,000 ERTH** (twenty years of issuance), split into
four quarters of **630,720,000 ERTH**, plus **1,000 ERTH** for the first
validator's operator account. There are no founder, team, or investor
allocations.

| Quarter | Destination |
| --- | --- |
| 1 | `ANML/ERTH` pool (retires over 5 years) |
| 2 | ERTH distributed to liquidity auction bidders |
| 3 | ERTH paired with auction proceeds to open a second pool (retires over 5 years) |
| 4 | Registration reward pool (50% registrant / 50% referrer, `1e-4` draw per registration) |

---

## Deflation: burn sources

Rather than diverting fees into a discretionary treasury, surplus protocol fees
burn ERTH—lifting all four pillars equally in exact 25/25/25/25 proportion.

### Continuous activity burns

- **DEX swap fees (`swap_fee`):** Every asset pairs with ERTH (`x/dex`). Each
  hop charges one flat **reflexive** fee in ERTH—starting at **`0.30%`** and
  compressing once per UTC day toward **`0.02%`** (2 bps) as 14-day chain-wide
  volume grows (`fee / 2 >= 1.25 × 86,400 ERTH / daily_volume`). Half stays
  with LPs and **half is burned** (odd `uerth` to the burn). Two-hop trades
  burn ERTH on both hops.
- **Transaction fees (`gas_fees`):** Every signed and private transaction pays
  gas in ERTH. **Half is burned** and half goes to validators and delegators
  (the only part of validator income that grows with load).
- **Smart contract burns (`wasm`):** Any permissionless CosmWasm contract that
  destroys ERTH (`BankMsg::Burn`) reduces supply permanently and is tracked
  under `wasm`.

### Scheduled 5-year POL retirement (`pol_retire`)

Half of genesis (`1,261,440,000 ERTH`, quarters 1 and 3) sits in protocol-owned
liquidity that governance cannot withdraw. Each pool retires linearly over
**five years** from opening:

- **`ANML/ERTH`:** destroys both ERTH and ANML proportionally (price-neutral).
- **Auction pool:** withdraws both sides proportionally, swaps the bridged
  spoke asset back into the pool for ERTH, and **burns all resulting ERTH**.

Against `630,720,000 ERTH` of maximum five-year issuance, POL retirement burns
`1,261,440,000 ERTH`—**shrinking net supply by ~630 million ERTH over the first
five years** before counting any activity burns.

### Protocol cleanup and ANML burns

- **Allocation (`allocation`):** Caretaker listing fees (`1 ERTH` default),
  unclaimed ERTH on pruned options, and balances forfeited when the Assembly
  removes a Groundworks option are burned.
- **Pool residue (`dex_residue`):** Ownerless dust left in an emptied pool is
  burned when re-seeded.
- **ANML buyback (`anml_buyback`):** `1 ERTH/sec` (`86,400 ERTH/day`) buys and
  burns ANML, guarded by a one-sided TWAP gate that skips pumps and always buys
  dips.

All tokenomics burn sources are tallied on-chain (`earthd q earth burns`,
`/earth/earth/v1/burns`). Slashing (`x/staking`) and vetoed deposits (`x/gov`)
also destroy real ERTH but are excluded from tokenomics counters; `x/bank` is
the exact authority on circulating supply.

---

## Supply over time

| Point | Supply ceiling *(before activity burns)* | Maximum gross yearly issuance |
| --- | --- | --- |
| Genesis | 2.52 billion | Net supply contracts ~5%/yr during 5-year POL burn |
| Year 5 | 1.89 billion | 6.7% *(before activity burns)* |
| Year 20 | 3.78 billion | 3.3% *(before activity burns)* |

Because gross issuance is fixed forever (`345,600 ERTH/day`) while activity
burns grow with commerce, net inflation falls continuously—reaching zero or
turning net-deflationary whenever daily burns meet or exceed `345,600 ERTH`.
