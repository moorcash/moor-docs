# Overview

MOOR gives an EVM wallet a private balance. Funds in it can move between MOOR users without the chain showing who paid whom or how much. Funds enter with a public deposit and leave with a public withdrawal. In between, they can be sent to other MOOR addresses and swapped for other tokens without the owner's wallet appearing.

This page says what MOOR is and is not, names its parts, and points to the page that covers each one.

## What MOOR is

- A shielded pool per chain. On each chain, one Pool contract keeps the record of notes: encrypted records of value that only their owner can read. Spending a note takes a zero-knowledge proof that the spender owns it and has not spent it before. The contract checks the proof without learning which note was spent.
- Four actions. Deposit (move funds into the private balance), private send (to another MOOR address), withdraw (to any EVM address) and private swap (one token for another, inside the private balance). All four use the same circuit.
- Any ERC-20. A token gets its own vault the first time someone deposits it or swaps into it. Nobody approves the token and there is no vote.
- Keys from the wallet. The app derives a user's MOOR keys from their wallet's signature of a fixed message, once per chain. There is no separate recovery phrase.

## What MOOR is not

- Not a custodian. The contracts have no owner, no admin, no pause, no freeze and no seizure. Short of a contract upgrade passed by a governance vote, nobody can move, block or recover a user's funds.
- Not a relayer operator. Relayers are independent. MOOR runs none and takes no share of their fees.
- Not a bridge. Each chain has its own pool, its own addresses and its own keys. Value does not move between chains inside MOOR.
- Not full anonymity. Deposits and withdrawals are public, and a swap shows its tokens and amounts. MOOR hides some links between transactions, not all of them. Each page below says what stays visible.

## Components

### Contracts

Each chain gets one `Pool`, one `Vault` per token, a `VaultFactory` and one `SwapAdapter`. The Pool checks proofs, keeps the note tree and the spent set, and holds no money. Each Vault holds one asset and moves it only when its Pool tells it to. The SwapAdapter routes a private swap's input through Uniswap v2, v3 and v4 pools, or through a list of calls to another venue. One `RelayerRegistry`, with its `RelayRouter`, lists relayers for every chain.

The Pool, the SwapAdapter, the registry and the router each sit behind an upgradeable proxy, and every vault reads its code from one shared beacon. Only the `Governance` contract can upgrade any of them. The VaultFactory itself is not upgradeable, and neither is `Governance`. The contracts are written in Solidity and live in [moor-core](https://github.com/moorcash/moor-core) under `packages/contracts`.

### Circuit

One Groth16 circuit on BLS12-381 covers every action on every chain. Each transaction spends two main notes and one native-coin fee note, and creates four main notes and one fee note. Hashing inside the circuit uses Poseidon2. The circuit is fixed, and its proving and verifying keys come from a public trusted setup ceremony that is now complete. See [Circuit](circuit.md) and [Trusted setup](trusted-setup.md).

### App

The web app builds proofs in the browser, scans the chain for the user's notes, decrypts them, and hands finished transactions to a relayer or to the user's own wallet. Its source is in [moor-core](https://github.com/moorcash/moor-core) under `apps/web`. The [interface](https://github.com/moorcash/interface) repository is also public.

### Relayers

A relayer submits a user's transaction and pays its gas, so the user's wallet does not appear as the sender. It is paid a fee in the chain's native coin, fixed inside the proof. A reference relayer lives in [moor-relayer](https://github.com/moorcash/moor-relayer). See [Relayers](relayers.md).

### Governance

Holders of the MOOR token lock tokens to vote on proposals. A passed proposal waits out a timelock, 7 days at deployment, before anyone can apply it, and it is the only way to upgrade the contracts. Until the token is set in the governance contract, nobody can propose anything. See [Governance](governance.md).

## Where things stand

No MOOR pool is deployed on any main network. The trusted setup ceremony is complete and its transcript is public in [moor-ceremony](https://github.com/moorcash/moor-ceremony). No independent review of the circuit, the contracts or the wallet code has happened yet. The deploy scripts accept the unsafe test verifier only on a local chain and on Base Sepolia. See [Chains](chains.md) and [Security](../security.md).

## Guide to these pages

| Page | What it covers |
|---|---|
| [Assets and notes](assets-and-notes.md) | What a note holds, asset ids, the note tree and nullifiers |
| [Keys and addresses](keys-and-addresses.md) | How keys come from the wallet signature, and the MOOR address format |
| [Circuit](circuit.md) | The join-split circuit, its public inputs and what it proves |
| [Transactions](transactions.md) | Deposit, private send, withdraw, private swap, the ExtData fields and relayed submission |
| [Fees](fees.md) | Every fee, how it is computed and rounded, and where it goes |
| [Chains](chains.md) | Planned chains and their order, what is deployed, and what MOOR needs from a chain |
| [Relayers](relayers.md) | The registry, stake, how the app picks a relayer, and what a relayer can see |
| [Governance](governance.md) | Voting, the timelock and what an upgrade can change |
| [Compliance](compliance.md) | Deposit screening and association sets |
| [Trusted setup](trusted-setup.md) | The ceremony and its trust assumption |
| [Security](../security.md) | Limits, assumptions and how to report a vulnerability |
| [Decisions](../decisions/README.md) | The recorded design decisions behind the protocol |
