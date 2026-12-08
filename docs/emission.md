---
sidebar_position: 3
---

# Emission

Earth issues up to **4 ERTH a second, for ever**: 126,144,000 ERTH a year. The
rate is fixed in the software. It does not halve, and no vote can change it.

Because the rate is fixed while the supply grows, inflation falls on its own.
Nobody has to maintain a schedule.

## The four pillars

The 4 ERTH a second is split into four pillars of 1 ERTH a second each. Capital
decides two of them and people decide two. In each pair, one pays individuals
by rule and one is a fund that voters point.

| Pillar | Who decides | Who receives |
| --- | --- | --- |
| Staking rewards | Capital | Stakers, in proportion to bonded ERTH |
| ANML buyback and burn | People | Every ANML holder, through a permanent buyer |
| Caretaker fund | People, one anonymous vote each | Private providers of public goods, competing for those votes |
| Groundworks fund | Capital, by staked ERTH that chooses to vote | Whatever that stake votes for |

A fund that nobody has voted on issues nothing. Emission that nobody chose is
never created, so before the first human registers the Caretaker fund is silent.

### Staking rewards

Proof of stake, held privately. Delegate shielded ERTH to a validator and you
receive that validator's delegation token, **derth**, as a private note. Your ERTH
is bonded to the validator in the block your delegation lands in and earns from
then on. Each day, at the end of an epoch, the chain collects every validator's rewards and stakes
them again. That raises the validator's **exchange rate**: the ERTH each of its
tokens is worth. So you earn a share of 1 ERTH a second in proportion to your
stake, less the validator's commission, without claiming anything and without
anyone seeing what you hold. Validators earn on their public self-bond the
ordinary way, and their rewards and commission are restaked too: a validator
takes income out only by unbonding its self-bond. Unbonding takes **21 days**,
and the chain pays the ERTH out by itself at the end. See
[Privacy](./privacy.md#private-staking).

### ANML buyback and burn

Every second the chain issues 1 ERTH, uses it to buy ANML on its own exchange,
and destroys the ANML. Registered humans can each claim 1 ANML a day, privately,
and can sell it from their shielded balance, and the chain is always there to
buy, funded by a quarter of all issuance.

### The two funds

The **Caretaker fund** and the **Groundworks fund** each pay 1 ERTH a second to
the options their voters choose. You split your vote across options by
percentage and can change it at any time. Rewards follow the current splits
continuously.

Allocating a fund is a public act. Every split, and what every option earns, is
on the chain for anyone to read. Who cast each split is not:

- A **Caretaker** split is cast with a proof that the voter is a registered
  human, not which one. It counts for a year; the app reminds its owner to
  refresh it, and a split nobody refreshes lapses.
- A **Groundworks** split is cast by your **stake note** itself. Your stake
  stays where it is, earning and free to move; the chain records a public vote
  with the note's validator, size and split, under a tag that only your phone
  can produce, so the owner is anonymous. Its weight is the ERTH the derth is
  worth. Every stake transaction you make carries the vote forward to your new
  note. The chain adds up the votes at each validator into one voter. Private
  stake that has not voted does not count in Groundworks. A stake vote keeps
  counting while its validator is jailed or unbonded, until its monthly stake
  vintage retires (00:00 UTC on the 1st of month + 13). Checking in
  (`MsgCheckIn`) rolls the stake and its split into the current month's
  vintage.
- A validator's **operator** votes in Groundworks in the open, from its
  operator account, weighted by its public self-bond. That weight counts only
  while the validator is Bonded, in the active set: out of it, the operator's
  split stays but weighs nothing until the validator is Bonded again. If the
  split's year runs out meanwhile it is removed, and the operator casts it
  again once the validator is back.

Each **operator** Groundworks split lasts one year from when it was cast or
last renewed (`groundworks_lease_seconds`, 365 days by default, settable from
1 day to 2 years). **Stake note** votes carry no lease since v1.3.0: they count
for the 13-month life of their stake vintage and end when it retires. Wallets
remind you before a vintage retires or a split expires; checking in and
renewing are manual, never automatic, so no fee is spent without you.

The difference is intentional. A stake vote's owner is anonymous and may not
learn at once that the validator was jailed, so the weight does not vanish
under them; they can move the stake when they do. The operator runs the
validator, so its own weight depends on keeping it in the active set.

The funds differ in who chooses and who may add options:

- **Caretaker** is one vote per registered human. Anyone can add an option for a
  small fee, because holdings buy no extra votes here. See below for what that
  makes it.
- **Groundworks** is weighted by voting stake and operators' self-bonds.
  Only governance can add an option.
  If anyone could, every staker's best move would be to list their own address
  and vote for it, and the fund would just be a second staking reward. Registered
  humans can vote to **remove** a Groundworks option on their own, with no stake
  vote, so that they can end a bad option and not merely object to it.

### The Caretaker fund is a market for public goods

Public goods are the things markets fail to make. Everyone benefits from clean
water data, open maps or security audits of shared software, so nobody pays for
them, so nobody builds them. States fill the gap with one agency or one
contractor, paid whether it performs or not. That monopoly is where waste and
capture settle.

The Caretaker fund makes public goods a competitive market instead:

- **Providers are private.** A company, a team or a single person lists an
  option with its own address. It runs its own operation and keeps what it
  earns.
- **Voting costs voters nothing.** The money comes from issuance, not from the
  people voting, so there is no free-rider problem. Everyone can back the public
  goods they value without paying for them, apart from a small transaction fee.
- **Votes are anonymous, the money is not.** Anyone can see which providers
  the public is funding and how much each earns. Nobody can see how any one
  person voted.
- **Income follows service, continuously.** A provider's income is its share of
  the human vote, paid every block. People can move their vote at any moment, so
  a provider that slips loses income the same day, and a better one can win it in
  weeks. There are no tenders, no multi-year contracts and no one to lobby.

The result is public goods built with the efficiency of a private company, and
held to account by the public directly, one vote each. Every ERTH a provider
wastes is margin a rival can undercut, and every ERTH it saves is its own.

The Groundworks fund includes an **emergency fund** option that pays the chain's
community pool. Stake pointed at it builds a reserve before anyone knows what it
will be for. Governance decides how the pool is spent.

The first Caretaker option is the **registration reward**. It pays each new
registrant, and their referrer if they have one, from a pool funded at genesis
and topped up by the Caretaker votes pointed at it. Each registration draws
1e-4 of the pool (half of that without a referrer), so the reward shrinks as
registrations add up unless votes refill it. The registrant's half is
paid into a private note. The referrer, named by handle, is paid the other half
as a note to their handle's address. Without a referrer, that half stays in the
pool.

## Genesis supply

The chain started with **2,522,880,000 ERTH**, twenty years of issuance at
4 ERTH a second. It was split into four quarters of **630,720,000 ERTH**:

| Quarter | Where it went |
| --- | --- |
| 1 | The ANML/ERTH pool on the exchange |
| 2 | The ERTH that liquidity auction bidders receive |
| 3 | The ERTH paired with what those bidders pay, to open a second pool |
| 4 | The registration reward pool |

Genesis also places **1,000 ERTH** in one ordinary account, the first
validator's operator: enough to bond the validator and pay governance deposits.
It is the only account funded at genesis. No other individual receives an
allocation, and there are no founder, team or investor tokens.

## Protocol-owned liquidity retires in five years

The chain owns its two pools at the start, and burns them down on a straight line
over **five years**, each from the day it opens. A market needs active
management, and a liquidity provider's incentives are not a token holder's. So
the protocol opens the market and then steps back, and independent providers
take its place. Their share of LP rewards grows every year.

The ANML/ERTH pool burns both assets as it retires. The auction pool burns only
its ERTH. The other asset stays in the pool, where it buys ERTH from the market
over time.

## Supply over time

Two of the four quarters sit in these pools, so five years of retirement burns
1,261,440,000 ERTH while issuance adds 630,720,000. **Supply falls by about
630 million ERTH over the first five years**, then grows at the fixed rate.

| Point | Supply, before fee burns | Yearly issuance as a share of supply |
| --- | --- | --- |
| Genesis | 2.52 billion | Supply shrinks about 5% a year while pools retire |
| Year 5 | 1.89 billion | 6.7% |
| Year 20 | 3.78 billion | 3.3% |

These assume all four pillars are voted on from the start and both pools open at
launch. Real supply is lower, because of the two burns below.

## Burns

Two mechanisms destroy ERTH continuously:

- **Half of every swap fee.** The fee is 0.3% a hop, charged in ERTH. Half stays
  with liquidity providers and half is burned.
- **Half of every transaction fee.** Every transaction pays its fee in ERTH,
  private ones from a shielded note. The other half goes to validators and their
  delegators. When a fee does not split evenly, the extra unit is burned.

So activity shrinks supply while issuance grows it at a fixed rate.

The paid half of fees is the only part of validator income that grows with use:
staking rewards are a fixed 1 ERTH a second whatever happens. That matters most
for registration, because verifying a passport proof costs validators real CPU
time.
