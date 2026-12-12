---
sidebar_position: 2
title: The two fund streams
---

# x/allocation: the two fund streams

`x/allocation` runs both voted funds on one engine: the Caretaker stream (one
vote per human) and the Groundworks stream (stake note votes, and validator
operators' self-bonds). The only accounts that vote are validator operators,
in Groundworks, with their public self-bond.

## Structure

Both streams live in one module, keyed by stream id:

```go
STREAM_ID_CARETAKER   = 1 // one vote per human, 1 ERTH/sec
STREAM_ID_GROUNDWORKS = 2 // stake-weighted,      1 ERTH/sec
```

Every piece of state carries the stream: options, voters, the reward index,
the total weight, the epoch and the option sequence. Option ids restart per
stream, so Caretaker #1 (registration rewards) and Groundworks #1 (LP rewards)
are different options.

The streams differ only in who the voters are and where their weight comes
from.

- **Caretaker.** A split is cast with a membership proof and filed under the
  caster's caretaker nullifier, at one flat weight per human. `x/personhood`
  holds each split's lease (one year by default) and its sweep clears lapsed
  splits, because the chain cannot tell when the person behind a split stops
  being registered. The wallet reminds its owner to refresh the split before
  it lapses; nothing refreshes it automatically.
- **Groundworks.** Weight has two sources, both registered by
  `x/shieldedstaking` as the stream's weight source.
  - **Stake note votes**: a stake note votes in place. Each note has a
    Groundworks tag `H(TAG_GW, nk, rho)`; a stake msg carrying
    `groundworks_split` stores a `GroundworksVote` (validator, vintage,
    derth = the output's unexposed amount, split) under its output's tag, and
    every stake proof publishes its inputs' tags, cancelling the votes
    stored under them. Derth a move brought in (still exposed to the old
    validator's slashes) votes pending: stored on the vote with the move's
    key and time, not counted, and added to its derth by the chain in
    BeginBlock once the move's window closes, at what the slash debt tree
    says it is worth (at most 200 a block; event action `matured`). A vote
    weighs at least `min_position` (`(derth + pending) × vintageFactor × epoch rate`,
    where `vintageFactor = bookScale / vintageScale` is the vintage's
    power-of-10 scale since v1.6.0). All of one validator's votes form ONE
    weighted voter, keyed `"gwpos/" || validator address bytes`, with an
    absolute weight per option: the validator's epoch rate times the sum over
    its live vintages of `vintageFactor × (derth × percent)`. Each cast and
    cancel adjusts those totals exactly, so the work per epoch grows with
    validators, not with votes. Vote weight does not depend on the validator's
    status: it keeps counting while the validator is jailed or unbonded, until
    its monthly vintage retires (below). This is intentional; see the operator
    rule below. (Until v1.2.1 this source was Groundworks positions: derth
    locked out of a note under an owner tag.)
  - **Operators**: a validator's operator account votes with
    `MsgSetAllocations`, weighted by its self-bond. The weight counts only
    while the validator is **Bonded**. When it leaves the active set (or is
    jailed or tombstoned) the vote stays, at weight zero, and the weight
    returns with no new vote when it is Bonded again, provided its one-year
    lease has not ended meanwhile. A vote whose lease ends while the
    validator is out is removed, and it cannot be renewed at zero weight: the
    operator casts it again once the validator is Bonded. A change of self-bond
    re-weighs the operator at once; the validator bonding, starting to unbond
    or being slashed re-weighs it at that block's EndBlock. Only the
    operator's self-bond is tied to Bonded status: the operator controls
    whether its validator stays in the active set, while a stake vote's
    anonymous owner does not.
    `x/shieldedstaking`'s own account carries no weight: its delegations are
    the private stake, already counted through the stake note votes.
  - **Stake vintages and leases**: since v1.3.0, stake note Groundworks votes
    carry **no lease**. Instead, each stake note belongs to a monthly stake
    vintage (`derth/<valoper>/<YYYYMM>`, except the genesis month's base
    vintage `derth/<valoper>`), live for its month and the 12 after it (13
    months total, retiring at 00:00 UTC on the 1st of month + 13). A stake
    vote records its note's `vintage`, counts while that vintage is live, and
    is removed when the vintage retires (event `shieldedstaking_groundworks_vote`
    with action `retired`). Checking in (`MsgCheckIn`) moves stake into the
    current month's vintage and carries the split forward.
    An **operator's** self-bond split keeps its lease:
    `groundworks_lease_seconds` (x/allocation param 2; 0 means the default of
    365 days, otherwise 1 day to 2 years), stored in `Voter.expires_at` and
    renewed by every `MsgSetAllocations` (a re-weigh keeps it). At lease end
    the operator's split comes off the stream at that exact time (event
    `split_lapsed` with `stream`, `voter`, `expires_at`). Wallets remind before
    vintage retirement or expiry; check-in and renewal are manual, never
    automatic.

## Option kinds

- **INTEGRATED** options settle into a registered handler:
  - `lp_rewards` (Groundworks, x/dex): paid every block to liquidity providers.
  - `community_pool` (Groundworks, wired in `app.go`): the emergency fund, paid
    into x/distribution's community pool.
  - `registration_rewards` (Caretaker, x/personhood): resolves nothing per
    block. The option's balance stacks, and each registration draws 1e-4 of
    it (half that with no referrer).
- **ADDRESS** options accrue to a recipient who claims. On Caretaker anyone
  can add one for a fee. On Groundworks only governance can.

## Who can change the slate

| Action | Caretaker | Groundworks |
| --- | --- | --- |
| Add an option | Anyone, for a fee | Governance |
| Remove an option | Prune sweep only | The assembly alone, by removal ballot |
| Reset every vote | Nobody: `MsgResetAllocations` refuses it | Governance |

A captured Caretaker slate has no on-chain clear. That is a deliberate trade:
a reset is a mute button on the persons axis, and stake should not hold one.

After a Groundworks reset, a split cast before it counts as zero until its
owner votes again. Stake votes record the stream epoch their split was cast
in, so the reset is honoured lazily, without walking every vote.

## Money: solvency rules

Emission is minted into the module when a stream's index advances, never on
claim. So the module's ERTH balance must always cover what options are owed.

- `SummedAccrued` is the running sum of every option's accrued balance,
  maintained on every write. Anything that removes an option must decrement
  it.
- `Residue` is minted emission no option can reach, swept to the community
  pool, and carried through genesis.
- `CheckSolvency` runs in EndBlock. Short means a chain halt, by design.
- **The options' share of each interval is rounded up.** Rounded down, a
  lazily settled option would collect the fractions of every block it skipped
  and the module would go short.

## Dependency direction

`x/allocation` takes only auth, bank, staking and `x/earth` (for its burn
counters; `x/earth` imports none of the pillar modules). Everything else
registers into it at wiring time:

| Registry | Registered by |
| --- | --- |
| Groundworks weight source | `x/shieldedstaking` (stake note votes, operators' bonded self-bond) |
| Integrated handler `lp_rewards` | `x/dex` |
| Integrated handler `registration_rewards` | `x/personhood` |
| Integrated handler `community_pool` | `app.go`, with x/distribution |
| Residue sink (to the community pool) | `app.go`, with x/distribution |
| Chamber (removes Groundworks options) | `x/assembly` |

`x/personhood` also calls the keeper directly for Caretaker splits and
registration-reward draws. A two-way keeper dependency would deadlock
depinject.

## Invariants worth knowing

- The two streams' epochs are independent.
- `MaxVoterOptions` (20) bounds a split. The personhood sweep unwinds a lapsed
  split option by option in BeginBlock, and no one pays gas for it.
- Caretaker weight is flat. Stake must never enter the Caretaker stream.
- `x/personhood` runs before `x/allocation` in BeginBlock, so a lapsed split's
  weight is returned before the block's emission settles.

## Verifying a change

Run a chain, not just the tests. Reorganisation bugs have passed every test
and still broken a live chain: missing module-account permissions, a renamed
genesis key, a malformed proto. At minimum, check at a fixed height that both
streams accrue and allow a claim, and that the invariants pass.
