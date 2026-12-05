# Spin Your Luck (100)

**Event:** TCS HackQuest Season 11
**Category:** Client-side logic / web
**Flag:** `HQ11{e655c7247d9e847fc21a1bc5850e2120}`

## Challenge description

A prize wheel with unlimited spins. The goal is to land on **GRAND JACKPOT**.

## Provided

- The challenge URL from the HackQuest dashboard (no files to download — everything needed ships in the page itself).

![Challenge card on the HackQuest dashboard](screenshots/01-challenge-card.png)

![The wheel, with unlimited spins enabled](screenshots/02-wheel-unlimited-spins.png)

## Approach

**Step 1: Check the network traffic.** Opened DevTools → Network and did one real spin. No `XHR`/`fetch` call fired during the spin itself, which means the outcome is decided entirely in the browser, not on a server. `wheel.js` was sitting right there in Sources.

![Network tab — no backend call during a spin, wheel.js cached locally](screenshots/03-network-tab-no-backend-call.png)

**Step 2: Read `wheel.js` in the Debugger.** The config at the top gives the whole game away, comment included:

```js
const WHEEL_CONFIG = {
  // Master switch for the top prize. While this stays false, selectSpinOutcome
  // drops GRAND JACKPOT from the wheel, so an honest spin can never land on it.
  jackpotEnabled: false,
  nearMissProbability: 0.5,
  spinDurationMs: 4700,
  minExtraTurns: 6
};
```

![wheel.js in the Debugger — jackpotEnabled: false with the comment spelling it out](screenshots/04-wheeljs-debugger-config.png)

A bit further down, the selection function literally filters the jackpot segment out of the pool whenever it's disabled:

```js
const pool = config.jackpotEnabled
  ? segments.slice()
  : segments.filter((seg) => !seg.isJackpot);
```

**Step 3: Everything is reachable from `window`.** The config, the segment list, and the selection function are all hanging off the global object: `window.WHEEL_CONFIG`, `window.WHEEL_SEGMENTS`, `window.selectSpinOutcome`. Nothing stops editing them straight from the console.

**Step 4: Flip the config.**

```js
window.WHEEL_CONFIG.jackpotEnabled = true;
window.WHEEL_CONFIG.nearMissProbability = 0;
```

**Step 5: Verify before trusting it.** Checked with `console.table(window.WHEEL_CONFIG)`, then called the selection function directly instead of just assuming it would behave:

```js
window.selectSpinOutcome(0.99, 0, window.WHEEL_CONFIG, window.WHEEL_SEGMENTS);
// → segmentIndex: 7, segment.id: "GRAND_JACKPOT", isNearMiss: false
```

**Step 6: Force the wheel's own randomness to agree.**

```js
window.__originalRandom = Math.random;
Math.random = () => 0.99;
```

**Step 7: Spin it.** Clicked **SPIN THE WHEEL**. It landed clean on GRAND JACKPOT, the claim fired automatically (`POST /api/spins` then `POST /api/claim-jackpot` with the segment id), and the flag appeared in the console/UI.

![Console steps above, then GRAND JACKPOT + flag on screen](screenshots/05-console-jackpot-flag.png)

## Flag

`HQ11{e655c7247d9e847fc21a1bc5850e2120}`

## Root cause

The server trusts whatever outcome the client reports when claiming the prize, and the prize logic/config ships as plain, editable JavaScript.

## Fix

- Decide the prize server-side with a CSPRNG; never trust a client-reported outcome.
- Store each spin's real result against its spin ID at the time of the spin.
- Reject any claim whose segment doesn't match the stored result for that spin ID.

## Tools used

Browser DevTools (Network tab, Sources/Debugger, Console) — no external tools needed.
