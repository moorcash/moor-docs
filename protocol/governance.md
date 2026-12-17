# Governance

The contracts that hold or route user funds can be upgraded. One contract holds that right: `Governance`. It acts
only by executing a proposal that MOOR token holders voted for and that then waited out a timelock. No person, team or
multisig can upgrade anything.

Governance is not active yet. It needs the MOOR token and the `Governance` contract to be deployed and the token set
in it. Until then nobody can propose anything, so nobody can upgrade anything.

## What can be upgraded

| Contract | How it upgrades |
| --- | --- |
| `Pool` | ERC-1967 proxy (UUPS); only `Governance` can call `upgradeToAndCall` |
| `Vault` (one per token) | Beacon proxies on one shared beacon owned by `Governance`, so one vote upgrades every vault at once |
| `SwapAdapter` | ERC-1967 proxy (UUPS), governed the same way |
| `RelayerRegistry` | ERC-1967 proxy (UUPS), governed the same way |
| `RelayRouter` | ERC-1967 proxy (UUPS), governed the same way |

An upgrade replaces the code and keeps the address and the balances. Upgradeable contracts keep their state in
namespaced storage (ERC-7201), so a new implementation cannot shift it by accident. Implementation contracts disable
their own initializers, so nobody can take one over directly.

An upgrade can change any rule in these contracts, the fee rules and the code that holds funds included. The guarantees
described elsewhere in these docs, such as "no owner, no pause, no seizure", hold for the current implementation.

## What cannot be upgraded

- `Governance` itself. It is the root of every upgrade right and has no upgrade path.
- `VaultFactory`, which holds no state and no funds.
- `MoorSwap` and `MoorLimit`, the public swap and limit-order contracts. Their fee recipient, fee rate and venue list
  are fixed in the constructor.
- The verifier contract. It is not upgradeable code. The current Pool implementation sets the verifier once at
  initialization and has no function that changes it, but a Pool upgrade could point to a different one. A new
  verifier for a changed circuit would need a new [trusted setup](./trusted-setup.md).

## Voting power

Voting power is MOOR locked in the `Governance` contract.

- `lock(amount)` moves tokens in. The contract credits what actually arrived.
- A vote counts the voter's whole locked balance at the moment it is cast.
- Tokens behind a proposal or a vote stay locked until that vote ends. The same tokens cannot be moved to another
  address to vote again, and a flash loan cannot vote because it could not be repaid in the same transaction.
- `unlock(token, amount)` returns tokens once every vote the account made or cast has ended.

A voter may vote again while the vote is open. The new vote replaces the old one, with the balance locked at that
moment.

## Parameters

These are the values `Governance` is deployed with. All shares are of the token's `totalSupply` at the moment the
proposal is made, and are rounded up.

| Parameter | Value | Bounds a proposal can set |
| --- | --- | --- |
| Proposal threshold (`proposalThresholdBps`) | 10 bps, 0.1% of supply locked by the proposer | above 0, at most 100% |
| Voting period (`votingPeriod`) | 5 days | 1 to 30 days |
| Quorum (`quorumBps`) | 1,000 bps, 10% of supply, votes for and against together | above 0, at most 100% |
| Timelock (`timelockDelay`) | 7 days after the vote ends | 2 to 90 days |
| Execution window (`EXECUTION_WINDOW`) | 7 days after the timelock ends | constant |
| Calls per proposal (`MAX_ACTIONS`) | 0 to 16 | constant |
| Comment length (`MAX_COMMENT_LENGTH`) | 1,000 bytes | constant |

Only a passed proposal, executed by `Governance` as a call to itself, can change the four parameters or the token.

Tokens sent to the burn address still count in `totalSupply`. That makes the thresholds stricter, never looser.

## A proposal's life

1. Propose with `propose(targets, calldatas, description)`. The proposer's locked balance must reach the threshold
   and stays locked until the vote ends. The description holds the title and the text.
2. Vote with `castVote(id, support)` or `castVoteWithComment(id, support, comment)` while the vote is open.
3. A proposal passes when votes for are greater than votes against and votes for plus against reach the
   quorum fixed at proposal time.
4. A passed proposal waits out the timelock, 7 days by default. Anyone who disagrees can withdraw from MOOR during this time.
5. Anyone may call `execute(id, targets, calldatas)` during the 7-day execution window. The calls must
   match the ones proposed, run in order, and revert together if any one fails. After the window the proposal expires.

`state(id)` returns one of `Active`, `Defeated`, `Timelocked`, `Executable`, `Expired` or `Executed`.

Proposals carry no native coin.

## Text-only proposals

A proposal may have no calls at all. It changes nothing on chain and only records what holders think of its
description. It goes through the same threshold, vote and quorum, and executing it only marks it executed.

## Comments on votes

A vote can carry a comment of up to 1,000 bytes. It is emitted in a `VoteComment` event right after the `VoteCast`
event and is not stored in contract state. Voting again replaces the vote, but the earlier comment stays in the logs.

## Setting the token

`Governance` is deployed with no token. While it has none, `lock` and `propose` revert, so nothing can be upgraded.
The deployer (`tokenSetter`) may set the token exactly once. From then on only a passed proposal can change it.
Locked balances are kept per token, so a token change never strands tokens locked earlier; they are unlocked from the
old token's balance.

## What this means for users

The upgrade path is a real power. If one holder or a group gathered enough tokens to pass a proposal, they could
replace the code that holds funds with code that takes them, once the 7-day timelock ends. Bugs are fixed the same
way, through a vote and the same wait. Nobody can pause the contracts in the meantime.

The defence is time and visibility: every proposal and its exact calls are public from the moment it is made, and
with the default parameters a proposal cannot execute until 12 days after it is made, 5 for the vote and 7 for the
timelock, which leaves time to read it and withdraw.

The code is in https://github.com/moorcash/moor-core under `packages/contracts/src/governance`.
