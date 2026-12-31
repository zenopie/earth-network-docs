---
sidebar_position: 2
title: The Vision
---

# The Vision

An economy is a bargain between **people** and **capital**. People give money
its use: they work, trade, build communities, and decide what is worth
valuing. Capital underwrites the economy's stability: it puts accumulated value
at risk to secure the ledger, keep markets deep through shocks, and stand
behind the currency so everyday money actually clears.

Each fails without the other. When capital writes the rules alone, stability
curdles into extraction—and as software and machines take over more of
production, output pools inside capital while ordinary people lose their
economic footing. When popular claims run without capital behind them, nothing
underwrites the market: liquidity dries up, long-term infrastructure goes
unbuilt, and promises turn into unbacked scrip.

Every modern economy tries to hold this bargain together through
gatekeepers—central banks, ministries, regulators, and financial
intermediaries. That works until ordinary human incentives go to work on the
gates. Once a discretionary body decides who gets credit, who gets a contract,
or when the money supply bends, cultivating influence at the gate starts paying
better than building something useful. Worse, discretion quietly selects for
dependence: someone who succeeds under plain rules owes the gatekeeper nothing,
whereas someone admitted by exception stays tied to continued favor. Year by
year, loyalty crowds out competence, public monopolies grow indifferent because
citizens cannot move their share of the budget elsewhere, and savings erode
whenever steering the currency becomes the easiest way out of a squeeze.

Asking entrenched gatekeepers to shrink their own power almost never works. The
durable answer is to build an economy with **no gate to capture**, and let
people step onto it freely.

---

## The Bargain, Fixed in Code

Earth Network hardcodes the balance between capital and people so neither half
can ever swallow the other.

The chain issues up to **4 ERTH a second, forever**, split into four equal
streams of **`1 ERTH/sec`**. Two belong to capital and two belong to people; in
each pair, one pays individuals directly by rule, and one funds a shared budget
steered by continuous vote:

| | Paid to individuals, by rule | Shared budget, steered every block |
| --- | --- | --- |
| **Capital** | **Staking** — rewards bonded `ERTH` for putting value at risk to secure consensus | **Groundworks** — stake-weighted stream underwriting pool liquidity and core infrastructure |
| **People** | **ANML buyback** — `1 ERTH/sec` stands on the market, buying and burning the daily human claim | **Caretaker** — one anonymous vote per person over an open market for public goods |

That `1 : 1 : 1 : 1` split is a compile-time constant, not a governance
setting. Any split left on a ballot becomes a fifth political contest—and
whichever side holds more leverage in a given year wins it, which is how every
balanced system begins to tip. On Earth, money cannot buy a human vote, a
passport grants no stake weight, and no vote can move issuance from one pillar
to another.

Changing any rule of the protocol requires both halves to agree. Every upgrade
or parameter proposal must pass **bonded stake** and the anonymous human
**Assembly** (two-thirds of votes cast; a proposal nobody votes on fails). And
the Assembly's power is deliberately asymmetric: outside of approving or
refusing proposals, it can unilaterally remove an option from Groundworks, yet
it cannot originate proposals or vote money to itself. A chamber that cannot
pay itself holds nothing worth bribing or capturing—keeping its check on
capital clean.

Nobody started ahead of that bargain. Earth launched with no founder shares, no
investor unlock, and no admin key. Genesis supply went entirely to market
liquidity and the registration reward pool (plus `1,000 ERTH` for the first
validator's operator account). Half of all genesis `ERTH` sits locked in
protocol-owned liquidity that governance can never withdraw and that burns
itself out on a straight five-year line—shrinking net supply while the real
economy moves in.

---

## How Capital Underwrites Everyday Money

Forcing a single token to act as both long-term risk capital and everyday
spending money breaks one role or the other. Risk capital wants to absorb
volatility and compound with growth; everyday human income needs a dependable,
liquid bid underneath it. Earth separates the two so capital actively
underwrites human purchasing power.

**ERTH** is the underwriting and settlement layer. It secures validators, sits
on one side of every market pool, and captures the growth of commerce—not by
piling fees into a political treasury, but by **burning** them. Half of every
transaction fee, half of every swap fee, and every contract burn destroys
`ERTH` permanently, tightening supply and lifting all four pillars in exact
`25 / 25 / 25 / 25` proportion.

**ANML** is the daily human dividend. Every verified person can claim `1 ANML`
a day, privately, while `1 ERTH` every second (`86,400 ERTH` a day) buys `ANML`
from the open market and burns it.

`ANML` exists only as private notes—never in transparent accounts, never on
centralized exchange order books, and never lent out or rehypothecated by
custodians. Claiming is a choice, never automatic, and unclaimed days are never
minted: when `ANML` trades too low to be worth a tap, new supply slows on its
own while `ERTH`'s daily buyback keeps clearing the float; when price spikes, a
one-sided time-weighted gate holds the buyback back rather than chasing
momentum. No fiat peg, external oracle, or fragile collateral vault tethers the
network back to someone else's currency. Capital carries the long horizon so
every person wakes up with a claim backed by real liquidity.

*Invest in ERTH. Wake up with ANML.*

---

## Two Eyes on the Commons

A single public treasury always has a blind spot. Popular voting sees clearly
what touches daily life, but tends to starve invisible market plumbing. Capital
sees where thin liquidity and infrastructure bottlenecks choke trade, but left
unchecked will eventually route subsidies to itself.

Earth runs two continuous markets side by side instead of one compromised
treasury:

**Caretaker** turns public goods into an open competition. Any developer,
audit team, clinic, cooperative, or neighborhood builder can list a service and
earn a live stream from anonymous human votes. Because issuance funds the
stream, voting costs a person nothing out of pocket—solving the free-rider
trap that starves voluntary public goods. No provider gets a multi-year
monopoly: deliver value and the stream flows every block; go stale and voters
move their support the same afternoon, with no procurement board to lobby.

**Groundworks** puts an equal `1 ERTH/sec` behind the economic
foundation—deepening exchange pools and funding core infrastructure as staked
capital sees fit. Two hard locks keep it honest: stakers cannot add a new
recipient without passing the human Assembly, and the Assembly alone can strip
any Groundworks option off the slate if it stops serving the network.

---

## Private People, Public Power

Privacy on Earth follows one plain rule: **what belongs to your life is
private; what steers shared power is public.**

Your balances, `@handle` payments, swaps, liquidity, staked notes, daily
claims, and votes stay sealed inside zero-knowledge proofs generated on your
device. Validator stake, pool reserves, governance tallies, and every `ERTH`
paid out of Caretaker or Groundworks sit in the open for anyone to inspect.

Proving you are one unique person takes a phone and the NFC chip inside a
standard passport. Your phone proves in zero knowledge that a recognized issuer
signed an unexpired document, then discards the personal data—your name, date
of birth, passport number, and photo never leave your hand, and registration
attaches to no wallet address. Rather than building biometric surveillance
hardware or centralized identity registries, Earth borrows cryptographic
signatures billions of people already carry while denying issuing states any
sight into, or control over, what anyone owns or does.

---

## One Flat Market

Every asset on Earth pairs directly against `ERTH` in a single open exchange.
There are no tiered fee schedules, market-maker rebates, or private order
routing. A local cooperative and a multinational firm clear through the exact
same pools under one shared swap fee—starting at `0.30%` and dropping
automatically toward `0.02%` as network volume scales, with half paid to the
liquidity providers underwriting the pool and half burned.

Alongside the private pool, transparent `ERTH` accounts, cross-chain transfers,
and open smart contracts let real-world companies, cooperatives, and
municipalities keep auditable books, receive Caretaker or Groundworks streams,
and operate cleanly under local law—while individuals transact privately on the
exact same settlement rail.

---

## Why a Blockchain—and Where It Leads

A constitution only holds when nobody owns the machine running it. Consensus
keeps the `1 : 1 : 1 : 1` bargain from being rewritten; zero-knowledge proofs
let anyone verify total supply, pool solvency, human uniqueness, and vote
tallies without trusting an operator or exposing a citizen.

Earth asks for no permission from legacy institutions and no faith in future
promises. The rules are live, genesis liquidity is burning its way out, and
every person who registers brings both an equal voice and a daily claim
underwritten by the network's capital. When an economy pays capital honestly
for underwriting stability—and guarantees every human being privacy, a vote,
and a floor—people do not need to storm the old gates. They simply outgrow
them.
