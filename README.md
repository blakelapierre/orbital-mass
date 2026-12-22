# Orbital Mass

Browser multiplayer N-body strategy prototype with BCH deposit → mass claims, capture, and CashToken redeem path.

## Play (recommended right now)

Open the full client from the project workspace:

- `play.html` or `index.html` in the Grok project **artifacts** folder
- Or local server: `http://127.0.0.1:8080/play.html`

That file is the complete game (no redirect).

### Deploy to GitHub Pages yourself

1. Copy workspace `index.html` / `play.html` over this repo’s `index.html` (replace the loader).
2. Repo **Settings → Pages → Deploy from branch `main` / root**.
3. Play at: https://blakelapierre.github.io/orbital-mass/

### Controls
- **Wheel** zoom · **Ctrl+drag** pan · **Shift+drag** rotate
- **Click** your ship, **click** destination (order)
- **Right-click** eject mass (momentum)
- Larger mass **captures** smaller enemy mass
- Select a ship to see its **BCH value**

### Crypto flow
1. **Deposit** — mock offline, or on-chain (pay treasury → paste txid → Claim)
2. **Gain** — capture smaller enemy claims
3. **Withdraw / redeem** — select claim → Withdraw (ledger) or Build CashToken redeem

Rate: **10 mass = 1 BCH**

### Multiplayer
Host room → share room id → second browser Join. Host is A (authoritative physics).

See `ONCHAIN.md` and `contracts/` for CashToken sketches.
