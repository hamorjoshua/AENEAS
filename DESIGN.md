# 08 · Anchor Shift (Shifting-Anchor Graph): design notes

Living brainstorm doc.

## Pitch
Send tokens out on a 10-node graph for yield. Each placement draws a blocker. Tokens with no clear path home are lost. A limited number of anchor shifts let you move "home" itself.

## Core loop
- Place tokens one at a time; a blocker follows each. Stop early whenever you like.
- Optionally shift the anchor to one of your tokens (3 per game).
- Connected tokens harvest and return. Disconnected ones are lost for good.
- Win: 28 points in 8 rounds.

## What's interesting
- Moving **home** itself is a cool twist on return-path games.
- Stopping early is a clean push-your-luck decision.

## What isn't working yet
- Too easy: random play wins ~67%. Blockers rarely cut you off.
- Overlaps heavily with Relay Paths and Hold or Extract, which share the same graph and blocker deck.

## Ideas
- Merge into **Hold or Extract** (the strongest of the three) as an "anchor shift" card or power.
- If it stays separate: more blockers per placement, or blockers that persist.

## Series-wide note
The UI always starts from seed 1 (`initRun()` / `initRun(1)` in `src/ui.js`), so every run is the same, even where the rules call for a shuffle. Fix this before judging replay value.
