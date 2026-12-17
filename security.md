# Security

This page covers what MOOR tries to protect, what it does not hide, what it depends on, and what the contracts enforce. It ends with how to report a vulnerability.

## Current status

Nobody outside MOOR has reviewed the circuit, the contracts or the wallet code yet. The contracts and the circuit have their own test suites, which do not replace an independent review. Until one is done, a flaw nobody has found could lose funds, and nobody can pause the contracts to stop it. Only deposit what you can afford to lose.

The circuit is not formally verified. Its tests check known answers, compare the circuit against a TypeScript reference, and run accept and reject cases against the compiled constraints. Tests can miss a bug that a proof of correctness would catch.

The trusted setup is complete. The public ceremony for the circuit has finished, and its transcript is published. See [Trusted setup](protocol/trusted-setup.md).

Before you deposit, check that the contract addresses the app uses match the published ones.

## Threat model

### What MOOR tries to protect

- The link between a deposit and a withdrawal. Both are public. The proof shows that the spender owns some unspent note in the pool, without showing which one.
- Balances and transfers inside the pool. Notes are commitments onchain, and their contents are encrypted to their owner. A private send shows no amount, no asset and no participants.
- Who receives a private send. MOOR addresses never appear onchain. The recipient learns the amount and memo of the note sent to them, and nothing about the sender's other notes.

MOOR does not promise anonymity. It removes some links, and an observer with enough data can still guess some of them. See [How MOOR hides the link](protocol/overview.md).

### Adversaries considered

- Chain observers, who read every block, event and transaction and have unlimited time to analyse them.
- Relayers. They see your IP address and the transaction they submit for you. They can refuse, delay or log it.
- RPC nodes. They see your IP address, the addresses you query, and the transactions you check before sending.
- Other users and token issuers. Anyone can bring any token into the pool, including a token written to cheat.
- Swap venues: pools, bonding curves and hooks that MOOR does not run.
- Token holders with enough votes. Governance can upgrade the contracts, including the code that holds funds.
- Phishing sites that ask you to sign the MOOR key message, or serve a modified copy of the app.

## What is public onchain

Anyone reading the chain can see:

- For a deposit, the depositing address, the token, the amount and the 0.15% MOOR fee.
- For a withdrawal, the recipient address, the token, the amount, the 0.15% MOOR fee and any native-coin refund.
- For a Private Swap, the input and output tokens, the route, the amount in, the 0.20% swap fee, the amount out, the minimum you set, and the surplus above that minimum. The surplus becomes a note whose value and asset are public; its owner is not.
- For every pool transaction, that it used the pool, when it landed, the address that submitted it, and the relayer fee it paid. A relayed private send names no token.
- If you submit from your own wallet instead of through a relayer, that wallet is the submitter.
- If a transaction proves its notes against an association set, the set's root is logged. See [Compliance](protocol/compliance.md).

Every pool transaction has the same shape: two main inputs, four main outputs, and a fee lane with one input and one output. Every transaction adds five notes to the tree, plus a surplus note on a swap, and the wallet pads every encrypted note to the same length. So the number of real notes you spend or create is hidden.

What stays hidden is only as hidden as the crowd. Withdrawing soon after depositing, matching amounts, withdrawing to the depositing address, or using a token few others hold all make the link easier to guess. Each chain has its own pool, and each token's holders form their own crowd.

## Trust assumptions

### The trusted setup

Groth16 needs a one-time setup. If anyone knew the secret randomness behind the final key, they could forge proofs and take funds from every vault on every chain. The setup is safe if, in each of its two phases, at least one contributor generated their randomness honestly and destroyed it. Each phase was closed by a drand beacon round announced before it was drawn. The ceremony files, hashes and the commands to check them are at https://github.com/moorcash/moor-ceremony. The verifier contract in https://github.com/moorcash/moor-core was generated from the ceremony's final key, and its SHA-256 is in the ceremony transcript.

### The cryptography

Proofs use Groth16 on BLS12-381. Notes, the commitment tree and nullifiers use Poseidon2. Spend authority uses a Jubjub key. Notes are encrypted with ChaCha20-Poly1305 under keys agreed over ristretto255 and derived with BLAKE2b. Addresses are encoded with F4Jumble and Bech32m. See [Circuit](protocol/circuit.md) and [Keys and addresses](protocol/keys-and-addresses.md).

The note encryption is not quantum-safe. Someone who records the chain today could read old notes if large quantum computers arrive.

### The chain

Chain operators can delay or block transactions and can upgrade the chain. On Robinhood Chain the operator screens transactions and can upgrade the chain without a waiting period. MOOR is only as available as the chain under it. See [Chains](protocol/chains.md).

### Token issuers and swap venues

An issuer that can freeze addresses can freeze a vault. A token added by address can charge fees on transfer, shrink balances or be worthless. A swap trades through venues MOOR does not run, and a thin or hostile venue can give a bad price. Your minimum stops a swap from filling below it.

### The sanctions oracle

A pool can be deployed with an onchain sanctions oracle, fixed at deployment. Only deposits consult it: a deposit is refused when the oracle says its sender is listed. Withdrawals, sends and swaps never read it. The check fails open. With no oracle, or when the oracle reverts, runs out of gas or answers in an unexpected shape, the deposit goes ahead. A broken or hostile oracle can at most let a listed address deposit; it cannot stop anyone's funds. Robinhood Chain has no oracle, so its pool checks nothing. See [Compliance](protocol/compliance.md).

### Governance and upgrades

The Pool, every Vault, the swap adapter, the relayer registry and the relay router sit behind upgradeable proxies. Only the MOOR governance contract can upgrade them, and only by executing a proposal that token holders voted for:

- a proposer needs 0.1% of the token supply locked;
- the vote lasts 5 days;
- it passes if more tokens vote for than against and at least 10% of the supply votes;
- a passed proposal waits 7 days before anyone can execute it, then stays executable for 7 more days.

A vote can change these parameters within limits the governance contract enforces: the vote lasts between 1 and 30 days, and the wait between 2 and 90 days. The governance contract itself is not upgradeable.

Until the MOOR token is set in the governance contract, nothing can be locked or proposed, so nothing can be upgraded. The deployer can set the token address once and has no other power.

An upgrade can replace any rule on this page, including the code that holds funds. If one holder or a group gathered enough votes, they could pass an upgrade that takes funds, effective after the wait. Watch proposals and withdraw during the wait if you do not trust one. A bug fix goes through the same vote and wait, at least 12 days with the current parameters, and nobody can pause the contracts meanwhile. See [Governance](protocol/governance.md).

### Relayers

A relayer submits your transaction so that your wallet does not appear onchain. It cannot spend your funds or change where they go, because the proof binds the recipient, amounts, fees, refund, deadline, token, ciphertexts and swap data. It can refuse or delay your transaction, and it sees your IP address. Stake in the relayer registry is never slashed, because that misbehaviour cannot be proven onchain. At least one honest relayer, or your own wallet, is needed to get a transaction through. See [Relayers](protocol/relayers.md).

The pool pays the relayer fee to whoever submits the transaction. Anyone who sees a proof in transit can submit it first and collect that fee; the funds still go where the proof says.

### The app and the RPC node

Your keys come from your wallet's signature of the "MOOR account key v1" message. Anyone with that signature can see and spend your private balance on that chain. The app keeps the keys in page memory only, never stores or sends them, and drops them when you lock, when the tab closes, or after 15 minutes idle by default. The local note cache is encrypted with a key derived from your viewing keys. If you lose your wallet, you lose your private balance; there is no other recovery.

A modified copy of the app could ask for that signature and steal funds. Use the app from the official address announced at https://github.com/moorcash, or build it from https://github.com/moorcash/interface. Never sign the MOOR key message on any other site.

Your RPC node sees your IP address, your public wallet address when the app reads it, and each private transaction the app checks before sending. Use your own node or a VPN if that matters to you.

## Security invariants the contracts enforce

These hold for the current implementations. An upgrade passed by governance can change them.

### Pool

- A nullifier can be spent once. A transaction whose nullifier was already spent reverts.
- A proof must name a root the tree has had. Every past root stays valid.
- Every proof is checked against 20 public inputs, including a hash of all external data, the pool's domain and the fee asset. The domain is derived from the chain id and the pool's address, so a proof made for one pool or chain fails on any other.
- Each output ciphertext must match the hash the proof binds.
- Amounts are limited to 128 bits. The MOOR fee and swap fee must equal the exact rounded value for the amount entered.
- The relayer fee and refund cannot exceed caps fixed at deployment. Swaps carry no refund.
- A transaction past its deadline reverts.
- A private send names no token, recipient or refund, and pays no MOOR fee.
- Each call runs under a reentrancy guard, and a swap that fails any check reverts whole, with no nullifier spent.
- The Pool holds no funds. It has no owner, admin, pause, freeze, seizure or recovery function.

### Vaults

- Each vault holds one asset. Only its Pool can move user funds out of it, inside one of the Pool's transactions.
- A deposit must arrive in full, so a token that takes a fee on transfer cannot be deposited.
- User funds and accrued fees are counted apart. A payout can take at most the user funds; a fee sweep takes exactly the accrued fees. Every payout and sweep reverts unless the balance afterwards still covers both.
- Fees can only go to one address fixed in the code. Anyone can trigger the sweep. If that address is frozen, only the sweep fails; deposits and withdrawals keep working.
- Losses from one token, whether from a bug, a hostile token or an issuer freeze, cannot exceed what that token's vault holds. A flaw in the shared circuit or Pool, though, could reach every token on every chain.

### Private Swap

- The output vault measures what actually arrived, and the swap reverts below your minimum.
- A venue that takes less than the full input reverts the swap, so nothing is left in the adapter.
- A route of arbitrary calls runs in a fresh contract made for that one hop, holding only that hop's input. It cannot call the swap's vaults or the adapter.
- A typed Uniswap v4 hop uses only pools without hooks. A hooked pool is reached only through a route of calls, bounded by your minimum.

### Circuit

The circuit proves ownership of each spent note through the spending key, membership of each real note in the tree, nullifiers bound to the note's position, balance in each asset and in the fee lane, 128-bit range checks on every value, and the binding of all external data. See [Circuit](protocol/circuit.md) and [Transactions](protocol/transactions.md).

## Reporting a vulnerability

Do not open a public issue for a security bug.

Report it privately through GitHub's private vulnerability reporting on moor-core: open https://github.com/moorcash/moor-core/security and choose "Report a vulnerability". Include the affected component, the steps to reproduce, and the impact you expect. Issues in the relayer, the ceremony or the app can be reported there too, or on their own repositories at https://github.com/moorcash/moor-relayer, https://github.com/moorcash/moor-ceremony and https://github.com/moorcash/interface.
