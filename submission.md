# Valiant Solution — Solidity home task submission

**Repository:** https://github.com/Dar-Sub/valiant-solution  

*(Update the link above if the final URL differs.)*

---

## 1. Contract changes

- **File:** `contracts/EthexLoto.sol`
- **Change:** House edge is **dynamic** by number of marked cells (same definition as elsewhere in the contract: a byte `<= 0x13` counts as a marked cell):
  - **1** marked cell → **12%**
  - **2–3** marked cells → **10%**
  - **4–6** marked cells → **8%**
- **Unchanged:** `JACKPOT_PERCENT` (10%), jackpot registration when `markedCount > 1`, jackpot fee routing, and settlement logic in `settleBets`. Public contract interface is unchanged.

Internal helpers added: `getMarkedCount(bytes6 bet)`, `getHouseEdgePercent(uint8 markedCount)`.

---

## 2. Passing tests

Install and run **only** the candidate suite (as in `Instructions.md`; filename in repo is `CandidateDynamicHouseEdgeTests.js`):

```bash
npm install
npx truffle test test/CandidateDynamicHouseEdgeTests.js
```

**Expected:** `3 passing`.

A terminal screenshot of a successful run is included in the repo at `docs/candidate-tests.png` and embedded in `README.md`.

**Note:** Running the full legacy suite (`npx truffle test`) may still fail on some environments (e.g. EIP-1559 base fee vs fixed `gasPrice` in older tests, jackpot block setup). The **candidate** suite is the acceptance target for this task.

---

## 3. Brief explanation (2–4 bullets)

- **What changed:** `placeBet` now computes `houseEdgePercent` from the bet’s marked-cell count, then applies it to the house fee, net bet amount (`betAmount`), and the two existing risk `require` inequalities (replacing the previous fixed 10% house edge in those places).
- **Why it’s safe:** No new external functions; logic is `internal` and reuses the same marked-cell notion as `getHold`. Jackpot behavior and percentages are untouched.
- **Edge cases:** Zero marked cells still revert (candidate test). Bands cover 1, 2–3, and 4–6 cells. Expired-bet refunds emit the **stored** net amount from placement, so they stay consistent with the dynamic edge used when the bet was queued.
- **Repository hygiene:** The original `helpers/MineHelper.js` contained obfuscated `eval` and was **removed**; tests use `helpers/MineHelper.safe.js` only. Worth flagging in case upstream repos are audited.