# Orbital Mass

Strategy orbital RTS with a **real BCH deposit path**.

High-level orders, N-body physics, capture, WebRTC multiplayer, and **on-chain claim-by-txid**.

## On-chain deposits

1. Set a **treasury** CashAddr (`bitcoincash:…` mainnet).
2. Send BCH to that address from any wallet.
3. Paste the **txid** → **Claim on-chain**.
4. Client verifies outputs via Blockchair, mints mass (`10 mass / BCH`), binds claim to `txid:vout`.
5. Withdraw marks the claim in the ledger; actual BCH return is operator/covenant (see `ONCHAIN.md` + `contracts/DepositVault.cash`).

Mock deposit still works offline for testing without a wallet.

## Play

Open `index.html`. Solo or **Host room / Join room** (PeerJS).

Controls: order (click ship → dest), right-click eject, larger captures smaller, camera zoom/pan/rotate.

## Status

| Piece | Status |
|--------|--------|
| Playable client + multiplayer | Yes |
| Physics, orders, eject, capture | Yes |
| Mock deposit / withdraw ledger | Yes |
| **On-chain claim by txid (BCH mainnet)** | Yes |
| CashScript vault sketch | Yes (`contracts/`) |
| Trustless NFT redemption covenant | Not yet |
| Automatic payout of withdrawals | Operator-mediated |

## Docs

- `ONCHAIN.md` — deposit / claim / withdraw architecture  
- `contracts/DepositVault.cash` — CashScript operator vault  

Based on system_creator / nbody-raycaster / meridian patterns.
