# 0015: Sanctions oracle checks on deposits and withdrawals

Status: Accepted
Date: 2026-12-15

## Context

A private pool should not be an easy place for funds from sanctioned addresses to enter. But any check that can stop a transaction is also a lever. If the contracts asked an outside oracle before every withdrawal, a broken or hostile oracle could lock everyone's funds, which would contradict [0001](0001-non-custodial-no-freeze-switch.md).

## Decision

Checks run against the onchain sanctions oracle of each chain where one exists. MOOR uses the Chainalysis Sanctions Oracle at `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` on Ethereum, Arbitrum, Optimism and BNB Chain, and at `0x3A91A31cB3dC49b4db9Ce721F50a9D076c8D739B` on Base. Robinhood Chain has no such oracle, so nothing is checked there.

In the contracts, the Pool's oracle address is fixed when the Pool is set up. On a deposit, the Pool asks the oracle whether the sender is listed and refuses the deposit if it answers yes. The check fails open: with no oracle, or if the call reverts, runs out of its 100,000 gas, or answers in an unexpected shape, the deposit goes through. Nothing else in the contracts reads the oracle. Withdrawals, sends and swaps never depend on it.

The app checks the connected wallet before a deposit and the destination address before a withdrawal. If the oracle lists the address, the app refuses. If the check does not answer, the app does not go ahead.

The circuit also carries an association-set input with a blinded deposit label in every note. It is not used: the app proves against no set, every transaction carries root 0, and the Pool never refuses a transaction because of a set.

## Consequences

- Funds already in the pool can always leave through the contracts, whatever the oracle does.
- The withdrawal check is the app's alone. Someone using other software can withdraw to a listed address.
- A malfunctioning oracle can at worst let a listed deposit through, never block funds.
- On Robinhood Chain there is no screening by MOOR at all. The chain's own operator screens transactions ([0003](0003-chain-powers-are-trust-assumptions.md)).

See [Compliance](../protocol/compliance.md).
