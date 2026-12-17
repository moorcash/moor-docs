# 0018: Robinhood Chain first

Status: Accepted
Date: 2026-12-15

## Context

MOOR is designed for several EVM chains, each with its own pool. Launching on all of them at once would multiply the deployment and monitoring work while the code is new. We had to choose a first chain, whether to run a test-network stage first, and whether to wait for the independent review before opening.

## Decision

Robinhood Chain mainnet is the first network. It opens with Deposit, Private Send, Withdraw and Private Swap for ETH, USDG and any ERC-20 that has a Uniswap v2, v3 or v4 pool there. Tokens other than ETH and USDG are added by their address, and the app warns that MOOR has not checked them.

There is no test-network stage first. The chain opens to the public after the trusted setup ceremony ([0016](0016-public-two-phase-ceremony.md)) and before the independent cryptographic review of the circuit, contracts and wallet code. That review still happens, after launch.

Base, Ethereum, Arbitrum, Optimism and BNB Chain follow later, each with its own Pool, its own MOOR addresses and its own keys. The one relayer registry for all chains lives on Robinhood Chain ([0010](0010-relayer-registry-and-stake-burn.md)).

The app's official address is announced at https://github.com/moorcash, and users can check that the contract addresses it uses match the published ones.

## Consequences

- Until the independent review is done, a flaw nobody has found could lose funds, and nobody can pause the contracts. Users should only deposit what they can afford to lose.
- Robinhood Chain's operator screens transactions, can block or delay them, and can upgrade the chain without a waiting period ([0003](0003-chain-powers-are-trust-assumptions.md)). MOOR on that chain is only as available as the chain.
- Robinhood Chain has no onchain sanctions oracle, so MOOR's own deposit and withdrawal checks do nothing there ([0015](0015-sanctions-oracle-checks.md)).
- A new pool starts empty, so early users on a chain have a smaller crowd to hide in.

See [Chains](../protocol/chains.md) and [Security](../security.md).
