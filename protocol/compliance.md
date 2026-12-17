# Compliance

MOOR screens addresses against an onchain sanctions list in two places: the Pool checks the sender of every deposit,
and the app checks the depositing wallet and the withdrawal address. Both read the same kind of contract, an oracle
that answers `isSanctioned(address)`. There is no MOOR server in the loop and no list kept by MOOR.

## The oracle

The oracle is the Chainalysis sanctions oracle, a public contract on each chain that answers `true` for listed
addresses. The app uses these addresses:

| Chain | Oracle |
| --- | --- |
| Ethereum | `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` |
| Arbitrum | `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` |
| Optimism | `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` |
| BNB Chain | `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` |
| Base | `0x3A91A31cB3dC49b4db9Ce721F50a9D076c8D739B` |
| Robinhood Chain | none |

Robinhood Chain has no such oracle, so nothing is screened there, by the Pool or by the app. See
[Chains](./chains.md) for which chains MOOR serves.

## In the Pool

Each Pool is initialized with one oracle address, or zero for none, and no function changes it.

When a transaction is a deposit (`extAmount > 0`), the Pool calls the oracle with `msg.sender`, the address that
submitted the deposit, and reverts with `SanctionedDepositor` if the answer is `true`.

The check fails open:

- with no oracle configured, nothing is checked;
- the call gets at most 100,000 gas;
- if the call reverts, runs out of gas or returns anything other than one 32-byte word, the deposit goes ahead.

This is deliberate. A broken or hostile oracle can at worst let a deposit through. It can never stop a deposit, and
nothing else in the Pool reads it, so it can never stop a withdrawal, a private send or a swap. The contracts never
hold anyone's funds because of an oracle answer.

## In the app

The app runs its own checks with `eth_call`, on the RPC the user set in Settings or else a public RPC for the chain,
before it lets an action go ahead:

- Deposits: the connected wallet is checked. A listed wallet cannot deposit.
- Withdrawals: the destination address is checked. The app will not withdraw to a listed address.

Unlike the Pool, the app fails closed. If the oracle call fails or returns a malformed answer, the app does not go
ahead and asks the user to try again. A failed call is not cached, so the next attempt asks the chain again.

The withdrawal check is the app's alone. The Pool does not check withdrawal recipients, so someone who builds a
withdrawal with other software can send it to any address.

## What is not checked

- Withdrawal recipients, on chain. Only the app checks them.
- Private sends between MOOR addresses. The recipient is a shielded address with no public account to check.
- Private swaps. The funds stay in the Pool.
- The relayer that submits a transaction.
- Anything on Robinhood Chain, which has no oracle.
- The public swap and limit-order contracts (`MoorSwap`, `MoorLimit`). They read no oracle.
- Funds that became listed after they were deposited. The deposit check runs once, at deposit time.

## Association root

The circuit has one more public input for compliance, `assocRoot`. A wallet can prove that the deposit labels behind
the notes it spends are leaves of an association tree with that root, or pass 0 for no proof. The Pool does not check
it. It passes it to the verifier and, when it is not zero, emits an `AssociationRoot` event so anyone can see which set
a transaction used. No contract refuses a transaction because of a set.

The SDK in https://github.com/moorcash/moor-core can build these proofs. The app does not use them today: every
transaction it builds carries `assocRoot = 0`. See [Circuit](./circuit.md) for how labels are formed.

## What this does not do

Screening narrows who can deposit through the app and the contracts. It does not make MOOR a regulated service, and
it does not identify users. Anyone running a relayer or a front end is responsible for the law that applies to them.

The code is in https://github.com/moorcash/moor-core: the Pool check in `packages/contracts/src/pool/Pool.sol` and the
app check in `apps/web/src/lib/sanctions.ts`.
