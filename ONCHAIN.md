# Orbital Mass — on-chain deposits (BCH)

## Live client path (what works in the browser now)

1. Set a **treasury CashAddr** (mainnet `bitcoincash:` or chipnet/test `bchtest:`).
2. Player sends real BCH to that address (any wallet).
3. In the game: paste the **txid** → **Claim on-chain**.
4. Client fetches the tx from [Blockchair](https://api.blockchair.com/bitcoin-cash/), sums outputs to the treasury, converts sats → mass (`mass = BCH × 10`), and creates a claim bound to `txid:vout`.
5. **Withdraw selected** marks the claim withdrawn in the ledger. Real BCH payout needs the vault operator (or future covenant) to spend the treasury UTXO to the player’s wallet.

Dedupe is by `txid:vout`. Captured mass keeps the on-chain binding until withdrawn.

## CashScript vault

See `contracts/DepositVault.cash`. Prototype uses an **operator-gated** withdraw. Next iteration:

- mint a claim NFT (CashToken) per deposit with commitment = claimId / state root
- redeem path burns NFT and enforces payout to the current owner’s pubkey hash
- checkpoints commit the ownership root the covenant checks

## Networks

| Network | Address prefix | Explorer |
|---------|----------------|----------|
| Mainnet | `bitcoincash:` | explorer.bitcoin.com / blockchair |
| Chipnet / test | `bchtest:` | chipnet explorers |

Use chipnet for testing when possible.

## Security notes

- Do **not** put private keys in the browser client.
- Operator key for `DepositVault` should live in a minimal server or hardware workflow.
- Until the NFT redemption path is live, withdrawals are **trust-minimized on deposit** (money is on-chain) but **operator-mediated on payout**.
