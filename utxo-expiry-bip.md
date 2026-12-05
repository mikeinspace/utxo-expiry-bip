    BIP: ?
    Layer: Consensus (hard fork)
    Title: UTXO Expiry and Miner Reward Recycling
    Authors: Mike In Space (@mikeinspace)
    Status: Draft
    Type: Specification
    Assigned: ?
    License: BSD-2-Clause

## Introduction

What if every unspent transaction output had a 20-year deadline? The deadline would apply to each unspent transaction output (UTXO), including outputs you receive as change. You could reset that UTXO's clock by spending it or sending it back to yourself before the deadline.

A possible extension would let you reset the clock without moving your bitcoin. You'd use a signed message, based on [BIP 322's Proof of Funds](https://bips.dev/322/#full-proof-of-funds), to prove you can spend that specific UTXO. Bitcoin would need a new rule to recognize the proof and renew the deadline.

If the deadline passes, the holder loses the ability to spend that UTXO. Its value goes into a pool that pays miners over time. The extra payout in any block can be at most as large as the regular block subsidy, which is the new bitcoin miners can earn for producing a block. Any unused balance carries forward.

The same rule would apply to everyone, with a grace period for bitcoin already in circulation. Bitcoin can tell how long funds have sat untouched. It has no way to tell whether the keys are lost or someone is still holding them in cold storage. Anyone who misses the deadline would lose those funds, even if they still have the keys. Putting this proposal into effect would require a hard fork, a change to Bitcoin's rules that older software would reject once miners claim the extra rewards.

## Abstract

This proposal gives Bitcoin's unspent transaction outputs (UTXOs) a finite lifetime. Expired value is removed from the spendable UTXO set and credited to a consensus-tracked balance. Each subsequent block may claim a portion through its coinbase transaction, capped by that block's scheduled subsidy.

## Motivation

A uniform deadline applies regardless of the presumed holder or origin of an output. It allows nodes to remove dormant outputs and recirculates some otherwise dormant value as mining rewards. Dormancy is observable. Loss of the spending keys is generally not. The proposal therefore changes the spending rights of holders who miss a deadline, including holders who can still spend their outputs.

## Specification

All monetary values are integer satoshis. Block heights and monetary sums must be computed without overflow. Ordinary Bitcoin consensus rules continue to apply except where this proposal changes them.

### Lifetime and activation

Let A be the first activation height, L = 1,051,920 blocks and G = 52,560 blocks. At the target block interval, these are approximately twenty years and one year, respectively. A is left unassigned pending deployment design. G and the migration formula below are draft parameters.

A UTXO created at height C >= A expires at C + L. A legacy UTXO created at C < A expires at max(C + L, A + G + (C mod G)). This establishes a minimum notice period after activation and spreads otherwise overdue outputs across a window by original confirmation height. It does not guarantee equal expired value per block. Only outputs in the UTXO set enter this process, so outputs excluded at creation, such as OP_RETURN outputs, contribute nothing.

In a block at the expiry height, the output is already unavailable as an input. A holder can refresh an output by confirming a valid spend before that height and receiving a new output. Normal coinbase maturity, timelocks, and script requirements apply. Outputs whose spending conditions prevent a timely spend can expire.

### Block processing and accounting

Let P be the unclaimed pool at the end of the previous block, initialized to zero at activation. Let E be the sum of the UTXOs expiring at this height. Remove these outputs before validating transaction inputs. Let S be the scheduled subsidy, F the fees from validated non-coinbase transactions, and Cb the sum of all coinbase output values, including outputs provably unspendable at creation.

    limit = min(P, S)
    require Cb <= S + F + limit
    recycled = max(0, Cb - S - F)
    next_pool = P - recycled + E

A miner cannot claim newly expired value until the following block. For accounting, coinbase outputs consume subsidy and fees first. Forgone subsidy or fees never enter the pool. A coinbase output that burns value still counts toward the amount claimed. Recycled value paid to spendable coinbase outputs follows ordinary coinbase maturity. Pool accounting and UTXO expiry must be rolled back together when a block disconnects, including across the activation boundary. Implementations may index outputs by expiry height.

### In-place renewal

Spending and recreating an output is the renewal mechanism specified by this draft. In-place renewal is a proposed extension. BIP 322's Proof of Funds provides a model for proving control of a specific outpoint without spending it. An extension must define a block-committed proof format, script and timelock semantics, and a domain-separated challenge committing to the outpoint and its current expiry height. It must specify how renewal and spending interact within a block, enforce confirmation before expiry, and define how verified renewals change the deadline. BIP 322 by itself neither updates chainstate nor provides these consensus rules.

## Accounting examples

| Previous pool | Subsidy | Fees | Coinbase outputs | Newly expired | Next pool |
|---:|---:|---:|---:|---:|---:|
| 0 | 3.125 | 0 | 3.125 | 100 | 100 |
| 100 | 3.125 | 1 | 7.25 | 0 | 96.875 |
| 96.875 | 3.125 | 1 | 6 | 0 | 95 |
| 95 | 1.5625 | 0 | 3.125 | 0 | 93.4375 |
| 93.4375 | 0 | 1 | 1 | 4 | 97.4375 |

Amounts in the table are BTC. The first three rows illustrate consecutive blocks using the 3.125 BTC subsidy in effect as of December 2026. The last two rows illustrate separate scenarios at later subsidy levels, with the listed starting balances.

If 100 BTC expires and there are no further expirations or subsidy changes, full claims draw down the pool in 32 blocks. Each block can pay 6.25 BTC plus fees: 3.125 BTC in subsidy and 3.125 BTC from the pool. With a 100 BTC pool and 1 BTC in fees, the maximum coinbase payout is 7.25 BTC. A payout of 7.25 BTC plus one satoshi is invalid.

## Backward compatibility

This is a hard fork. Legacy nodes reject any block paying more than scheduled subsidy plus fees. Upgraded nodes also reject spends of expired outputs that legacy nodes could accept. Activation requires a defined deployment mechanism. Pre-activation UTXO snapshots need a confirmed creation height for each output, and post-activation snapshots need enough authenticated state to reconstruct outstanding expiry deadlines and the pool balance.

## Security considerations

A payout cap prevents one block from claiming an arbitrarily large accumulated balance. Miners may still profit from excluding deadline-sensitive spends or, if introduced, renewals. They may also have incentives to reorganize blocks around large expirations, including to restore or change spends. A deadline near a confirmation boundary exposes holders to ordinary reorg risk. Staggering legacy deadlines reduces the activation cliff, but neither staggering nor the cap eliminates these incentives.

Expiry reduces the number of dormant outputs kept in chainstate. That benefit must be evaluated alongside the cost of tracking and processing deadlines, possible bursts of expiring outputs, and additional transactions from holders refreshing their coins. Wallets would need to track output deadlines and account for timelocks and confirmation delays.

The cap declines with each subsidy halving and becomes zero when the subsidy becomes zero. Any balance remaining then cannot be paid under this specification. This mechanism does not provide a perpetual miner reward.

## Links

- [BIP 3: Updated BIP Process](https://bips.dev/3/)
- [BIP 322: Generic Signed Message Format](https://bips.dev/322/)
- [Bitcoin transaction reference](https://developer.bitcoin.org/reference/transactions.html)
