# Orbital Mass

3D strategy orbital RTS with **BCH CashToken claim / redeem** design.

## Play link

Repo: https://github.com/blakelapierre/orbital-mass  

- Open [`index.html`](https://github.com/blakelapierre/orbital-mass/blob/main/index.html) → raw → save/open locally  
- Or enable **GitHub Pages** on `main` / root → `https://blakelapierre.github.io/orbital-mass/`

## CashToken path

1. Deposit BCH → **Claim on-chain** (txid verified).
2. Claim NFT commitment: `sats || ownerPkHash` (`contracts/ClaimRedemption.cash`).
3. **Build CashToken redeem** emits the spend intent (burn NFT → pay owner).

See `ONCHAIN.md`.

## Features

- N-body physics, high-level orders, eject + capture  
- WebRTC host/join (PeerJS)  
- Mock + on-chain deposit claims  
- Redeem intent builder for CashToken path  

## Controls

Wheel zoom · Ctrl+drag pan · Shift+drag rotate · click ship→dest · right-click eject  
Host = A, Guest = B when multiplayer.
