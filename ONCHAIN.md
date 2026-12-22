# Orbital Mass — on-chain (BCH CashTokens)

## Play

Latest client is the repo `index.html`. After it is on `main`:

- **GitHub raw / mirror:** open the file from the repo and “Open in browser”, or  
- **GitHub Pages** (if enabled): `https://blakelapierre.github.io/orbital-mass/`  
- **Local:** open `index.html` from this project folder.

Until Pages is enabled, download `index.html` from the repo or use the project copy.

## CashToken redemption path (current design)

### Commitment (claim NFT)

28 bytes:

| Bytes | Meaning |
|-------|---------|
| 0–7 | `uint64` big-endian satoshis locked in the claim |
| 8–27 | owner `pkHash` (P2PKH) |

### Contracts

| File | Role |
|------|------|
| `contracts/ClaimRedemption.cash` | **Primary** — per-claim UTXO with NFT; `redeem()` burns NFT + pays owner; `transfer()` updates owner pkHash |
| `contracts/DepositVault.cash` | Optional pooled vault (operator withdraw) |

### Lifecycle

1. **Deposit** — Player sends BCH. Client **Claim on-chain** verifies `txid` (Blockchair) and creates a game claim bound to `txid:vout`.
2. **Mint (next deploy step)** — Issuer/minter creates a CashToken NFT for that claim with the 28-byte commitment; UTXO holds the sats under `ClaimRedemption`.
3. **Play** — Capture / eject update *game* ownership. On-chain owner is updated via `transfer(newOwnerPkHash)` when settling a checkpoint (or player-driven).
4. **Redeem** — Owner selects claim → sets **payout cashaddr** → **Build CashToken redeem**. Intent JSON is emitted for a wallet/operator to spend the claim UTXO through `redeem()` (NFT burned, BCH to pkHash).

### Client today

| Step | Status |
|------|--------|
| Verify deposit txid → mass | Yes |
| Bind claim to outpoint | Yes |
| Build redeem intent JSON | Yes |
| Deploy category + mint NFT | Manual / next |
| Browser wallet auto-redeem tx | Not yet |

## Security

- No private keys in the browser.
- Trust-minimized path is **per-claim NFT UTXO** under `ClaimRedemption`, not a hot operator wallet.
- Until mint/deploy is live, deposits are verified on-chain but NFT mint is still a follow-up transaction by the issuer.
