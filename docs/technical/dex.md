---
sidebar_position: 3.5
title: The exchange
---

# x/dex: transparent and shielded trading

`x/dex` runs constant-product (`x · y = k`) pools paired against `uerth`
(`ERTH`), with one pool per spoke token. Every swap routes through the `ERTH`
hub: `ERTH ↔ token` is one hop, and `tokenA ↔ tokenB` is two hops
(`tokenA → ERTH → tokenB`).

Pool state—reserves, 14-day-decayed `ERTH` volume, and LP share totals—is
public. Both transparent accounts and shielded note holders trade against the
**same pools**.

## Transparent and shielded paths

| Operation | Transparent path *(signed account)* | Shielded path *(unsigned private bundle)* |
| --- | --- | --- |
| **Swap** | `MsgSwap` — any non-shielded-only pair | `MsgNoteSwap` — any pair, including `uanml` |
| **Add liquidity** | `MsgAddLiquidity` | `MsgAddLiquidityShielded` |
| **Remove liquidity** | `MsgRemoveLiquidity` | `MsgRemoveLiquidityShielded` |
| **Buy ANML from transparent** | `MsgBuyAnml` — transparent input, shielded `uanml` note output | — *(covered by `MsgNoteSwap`)* |

### Transparent path

- **Authorization & cost:** Ordinary signed Cosmos transactions (or CosmWasm
  contracts dispatching `CosmosMsg::Any`). No zero-knowledge proof is generated
  or verified; execution pays standard gas only and does not append to the
  shielded note tree.
- **Denom restriction:** Shielded-only denoms (`uanml`) cannot be held by
  ordinary accounts (`x/bank` send restriction). `MsgSwap`, `MsgAddLiquidity`,
  and `MsgCreatePool` refuse `uanml` on a transparent leg.
  - `MsgBuyAnml` lets a transparent account swap `uerth` (or any pooled token,
    in two hops) for `uanml`, minting the output directly as a shielded note to
    the caller-supplied `(pc, ciphertext)`.
  - `MsgRemoveLiquidity` on a shielded-only pool requires `(pc, ciphertext)` to
    receive the shielded token leg as a note while paying the `uerth` leg to
    the account.

### Shielded path

- **Authorization & fees:** `MsgNoteSwap`, `MsgAddLiquidityShielded`, and
  `MsgRemoveLiquidityShielded` carry no signer. Authorization comes from an
  `earth.shielded.v1.Bundle` (UltraHonk action proofs and binding signature over
  the message's sighash), with replay protection via spent nullifiers. The
  transaction fee is paid from the bundle's `uerth` balance.
- **Atomic ante execution:** All three messages implement
  `PrivateActionExecutor` with `ExecutesInAnte == true`. The swap, deposit, or
  unbonding runs inside the private ante atomically with the note spend: if
  price movement breaks `min_amount_out` or `min_shares`, the whole transaction
  reverts and no notes are spent.
- **Outputs:** `MsgNoteSwap` mints the output directly to `(pc, ciphertext)`.
  `MsgAddLiquidityShielded` mints LP shares (`dexlp/<pool_id>`) as a private
  note to `share_pc` and refunds any ratio remainder as notes to `refund_pc`;
  private LP share notes cannot be unshielded.

## Liquidity unbonding and pools

- **Pool creation:** `MsgCreatePool` is permissionless once the genesis
  liquidity auction settles (locked beforehand so a dust pool cannot block the
  auction's bid denom).
- **Unbonding:** `MsgRemoveLiquidity` and `MsgRemoveLiquidityShielded` escrow
  LP shares for `lp_unbonding_seconds` (7 days default). Escrowed shares keep
  earning swap fees and LP rewards and stay exposed to pool reserves until
  maturity; payout is priced at maturity, not at initiation. At maturity, the
  EndBlock sweep pays both legs automatically (to the account for transparent
  unbondings, or minted as two private notes for shielded unbondings).

## Flat reflexive swap fee

Every pool charges one chain-wide swap fee per hop, denominated in `uerth`:
half remains in the pool for liquidity providers and half is burned (`swap_fee`
in `x/earth`, odd `uerth` to the burn).

Since `v1.7.0`, the per-hop fee scales down automatically with chain-wide DEX
volume:

```text
f = clamp(2 · k · 14 · E_day / V_unscaled, min_swap_fee, swap_fee)
```

- `E_day` = `86,400 ERTH` (the `1 ERTH/sec` Groundworks emission ceiling).
- `k` = `swap_fee_safety_bps / 10000` (default `1.25`), keeping self-pool wash
  trading strictly negative-EV across the entire curve.
- `swap_fee` = ceiling (`0.30%` default); `min_swap_fee` = floor (`0.02%`
  default, 2 bps).
- `V_unscaled` = chain-wide 14-day-weighted `ERTH` swap volume (daily decay
  factor `13/14`), snapshotted once per UTC day into `DailyFeeVolume` before
  any of that day's swaps execute.

All swaps, quotes, simulations, and POL retirements during a UTC day see the
exact same fee, preventing intra-day drift or flash manipulation. Intermediate
arithmetic runs in arbitrary-precision integers and rounds up.

## LP rewards and solvency

- `x/dex` registers `lp_rewards` as an integrated handler on `x/allocation`'s
  Groundworks stream. Accrued rewards are distributed across pools in
  proportion to each pool's 14-day-decayed `ERTH` volume, with per-pool daily
  volume capped at `volume_depth_cap_per_day` × pool `ERTH` depth (default `2`).
- Pending LP rewards settle into pool reserves before every swap, deposit,
  withdrawal, simulation, and TWAP observation.
- Solvency is enforced in `EndBlock`: the `x/dex` module account's bank balance
  must cover all pool reserves and escrowed balances.

## Queries

| Query | REST path | CosmWasm allowlisted |
| --- | --- | --- |
| `Query/GetPool` | `/earth/dex/v1/pool/{pool_id}` | Yes |
| `Query/ListPool` | `/earth/dex/v1/pool` | No |
| `Query/SimulateSwapExactIn` | `/earth/dex/v1/simulate_swap_exact_in` | Yes |
| `Query/SwapFee` | `/earth/dex/v1/swap_fee` | Yes |
| `Query/Params` | `/earth/dex/v1/params` | Yes |
| `Query/LiquidityAuction` | `/earth/dex/v1/liquidity_auction` | Yes |
| `Query/AuctionBid` | `/earth/dex/v1/liquidity_auction/bid/{bidder}` | No |
| `Query/LpUnbondings` | `/earth/dex/v1/unbondings/{address}` | No |
| `Query/PolBurns` | `/earth/dex/v1/pol_burns` | No |
