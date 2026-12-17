# MOOR documentation

MOOR gives an EVM wallet a private balance. You deposit tokens into a shielded pool, then send them to other MOOR
addresses, swap them for other tokens and withdraw them, without the chain linking those steps to your wallet.

This repository describes how MOOR works: the contracts, the circuit, the keys, the fees, relayers, governance and
what stays public. The code is the source of truth. Where this text and the code disagree, the code wins, and an issue
here is welcome.

## Start here

- [Overview](protocol/overview.md): what MOOR is and is not, and its parts
- [Security](security.md): what MOOR protects, what stays public, and what you have to trust
- [Decisions](decisions/README.md): the main design choices and why they were made

## Protocol

| Page | Covers |
| --- | --- |
| [Assets and notes](protocol/assets-and-notes.md) | The pool, per-asset vaults, notes, commitments, nullifiers and the tree |
| [Keys and addresses](protocol/keys-and-addresses.md) | Keys from a wallet signature, MOOR addresses, note encryption, scanning |
| [Circuit](protocol/circuit.md) | `JoinSplit(32, 24)`, its 20 public inputs and the hash instance |
| [Transactions](protocol/transactions.md) | Deposit, private send, withdraw and private swap |
| [Fees](protocol/fees.md) | Every fee, how it is computed and where it goes |
| [Chains](protocol/chains.md) | Where MOOR runs and in what order |
| [Relayers](protocol/relayers.md) | Independent relayers, the registry and staking |
| [Governance](protocol/governance.md) | Upgrades by a token-lock vote and their limits |
| [Compliance](protocol/compliance.md) | The onchain sanctions checks |
| [Trusted setup](protocol/trusted-setup.md) | The completed two-phase ceremony and how to verify it |

## Repositories

- [moor-core](https://github.com/moorcash/moor-core): contracts, circuit, wallet library and app
- [moor-relayer](https://github.com/moorcash/moor-relayer): the reference relayer
- [moor-ceremony](https://github.com/moorcash/moor-ceremony): the trusted setup transcript and its files
- [interface](https://github.com/moorcash/interface): the public web interface

## Status

MOOR has had no independent security review. Treat it as experimental software and read [Security](security.md)
before you put funds in it.

## License

The documentation is licensed under [CC BY 4.0](LICENSE). The code in the other repositories has its own license.
