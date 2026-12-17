# Chains

MOOR is planned for six EVM chains. This page gives the order, what is deployed today, and what MOOR needs from a chain.

## What is deployed

No MOOR pool, registry or governance contract is deployed on any main network.

- The deploy scripts in [moor-core](https://github.com/moorcash/moor-core) (`packages/contracts/script`) stop on any chain other than the one their arguments were prepared for.
- They deploy or accept the unsafe test verifier, whose keys allow forged proofs, only on a local chain (chain id 31337) and on Base Sepolia (84532). A pool on that verifier must never hold value.
- The production verifier, `JoinSplitVerifierV1`, carries the verifying key from the completed [trusted setup](trusted-setup.md). It has not been deployed.
- The app turns a chain on only when its build is given that chain's pool address, deployment block and proving files. No build has them for any main network. On every other chain the app shows its screens with the action buttons reading "Coming soon".

Contract addresses will be published at [github.com/moorcash](https://github.com/moorcash) before any deployment is announced.

## Order

1. Robinhood Chain (chain id 4663) comes first, without a testnet stage. It is planned with deposit, private send, withdraw and private swap, for ETH, USDG and any ERC-20 that has a Uniswap v2, v3 or v4 pool there. The app's configuration for it lists USDG as a token and names Uniswap's contracts and the Pons launchpad as swap venues.
2. Base, Ethereum, Arbitrum, Optimism and BNB Chain come later, each with its own pool. Their order among themselves is not fixed.

A chain counts as supported only once MOOR's tests pass on it.

| Chain | Chain id | Native coin |
|---|---|---|
| Robinhood Chain | 4663 | ETH |
| Base | 8453 | ETH |
| Ethereum | 1 | ETH |
| Arbitrum | 42161 | ETH |
| Optimism | 10 | ETH |
| BNB Chain | 56 | BNB |

The app ships a default public RPC for each chain. A user can replace it with their own `https://` node.

## One pool per chain

Each chain has its own Pool, vaults and swap adapter. Nothing crosses chains inside MOOR:

- The Pool's domain is a hash of the chain family, the chain id and the Pool's own address. Every note commitment includes it, so a note from one pool cannot be spent in another.
- An asset id is a hash of the chain family, the chain id and the token address, so the same token address on two chains is two different assets.
- The app derives separate keys and separate MOOR addresses for each chain.

To move value between chains, a user withdraws on one and deposits on the other. Both steps are public. A new pool starts empty, so early users of a chain have fewer other users to hide among.

### The relayer registry

One `RelayerRegistry`, planned for Robinhood Chain, lists relayers for every chain. The app reads it there whatever chain the user is on. Pools on other chains never read it, so there is no bridge or message between chains. Where the registry's relay router is deployed, which is planned for Robinhood Chain only, relayers send through it and it burns part of their stake. On other chains they call the Pool directly. See [Relayers](relayers.md).

## What MOOR needs from a chain

The contracts need a chain at the Prague EVM upgrade or later, and rely on:

- BLS12-381 precompiles (EIP-2537) to verify Groth16 proofs.
- Transient storage (EIP-1153) for reentrancy guards and swap bookkeeping.
- The SHA-256 precompile, used to derive the domain and asset ids.
- A wrapped native coin (WETH9), which swaps trade in place of the native coin.
- Uniswap v2, v3 and v4. The swap adapter is initialized with the chain's Uniswap v2 factory, v3 factory and v4 pool manager, and checks that each has code.

Each deployment also fixes, once: the per-deposit caps of the native coin and any listed tokens, `maxRelayerFee`, `maxRefund` and the sanctions oracle, if the chain has one. See [Fees](fees.md) and [Compliance](compliance.md).

| Chain | Sanctions oracle on deposits |
|---|---|
| Ethereum, Arbitrum, Optimism, BNB Chain | `0x40C57923924B5c5c5455c48D93317139ADDaC8fb` |
| Base | `0x3A91A31cB3dC49b4db9Ce721F50a9D076c8D739B` |
| Robinhood Chain | None |

## Chain assumptions

MOOR is only as available and as neutral as the chain under it.

- Operators. Every chain has sequencers or validators that can delay or refuse transactions, and upgrade rules MOOR cannot override. On Robinhood Chain the operator screens transactions, can block or delay them, and can upgrade the chain without a waiting period. Forcing a transaction in through the base layer is not a reliable way around that.
- Reorgs. The app's scanner stays some blocks behind the head before it saves what it has read. On Robinhood Chain, a rollup whose sequencer does not reorg in normal operation, that is 600 blocks, about a minute.
- Token issuers. USDC, USDT and other tokens can freeze addresses, including a MOOR vault. A freeze affects only that token's vault. Tokens bridged by a custodian also depend on that custodian.
- Uniswap. Private swaps use Uniswap's contracts and pools as they are on each chain. A flaw in them, or a thin pool, affects the swaps that use them. The user's minimum output bounds the loss on price.
- Precompile behaviour. Proof verification depends on the chain's BLS12-381 precompiles rejecting malformed points. A chain that implements them incorrectly would break that assumption.

See [Security](../security.md) for the full list of what MOOR depends on.
