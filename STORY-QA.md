# Last Dance at Kokomo smoke test

Game revision `894dd6d` • Story mode • Chromium 156 on Linux

Serve the repository with `python3 -m http.server 8765 --bind 127.0.0.1`. Open http://127.0.0.1:8765/ in a fresh tab for each route.

## Opening with Web Audio

1. Press Start. Advance through the rearview mirror, garage arrival and upper ramp. Play Garage Echo.
2. Check 3 → 2 → 1. At zero the countdown clears. All four pad centers should be visible and respond to hit testing. Tap the first note and sustain the first hold through its tail.
3. Pause. Verify the audio context suspends and its clock stays still for at least 400 ms. Press Resume. Verify the clock advances again.
4. Continue from results. Check the car door, lobby and guest list. Repeat steps 2–3 in Welcome Home. Continue to Going Once.

## Auction through finale

1. Choose Chapter Select → Going Once. Advance through the cinema. Check the Lot 217 paddle after the sale, Going Once, Going Twice and the move to dinner.
2. On the auction chart, tap at the note time. A hold released 130 ms before its end should count. Releasing 150 ms early should miss.
3. Continue through dinner. Switch partners and use Strike to clear all three guests. Play Dead Air, then Tabletop Escape. Check that the hands slip before separation and the result still shows them apart.
4. Clear all three enemies in the final brawl. The result should leave one table between them. Advance through the handclasp, lobby and car door to the dashboard epilogue.

## Production board alignment

Board v1 (`fe5364f`, `app/page.tsx` lines 7–12) places separation before the auction and proposes one fight. The game follows drive/garage → lobby → Going Once → dinner panic → banquet brawl → Dead Air → tabletop escape and separation → reunion brawl → finale. The board was left unchanged.

## Results

Opening tests used the unmodified browser AudioContext, with mouse at 1366×900 and touch emulation at 390×844 and 844×390. At the first sampled frame after the countdown cleared, elapsed chart time was within 12 ms of the sampled audio clock in all six starts. One initial concurrent landscape run timed out sampling the countdown. The repeat captured all three numbers in both chapters.

The auction-to-ending tests passed on desktop and portrait with a controlled fallback clock and Web Audio disabled. Both brawls ran in real time. Unplayed notes were allowed to expire. These tests do not measure speaker output, perceived sync, haptics, real phone latency or browser engines other than Chromium.

All three opening routes reached Going Once. Taps and holds scored, all four pad centers were accessible, and pause and resume passed in both chapters on all three layouts.

## Landscape fight layout and Chapter Select shortcuts

At 844×390 the original fight overlay cut off the title and most of the instructions. Compare [before](qa/before-landscape.png) and [after](qa/landscape-BANQUET.png). The new short landscape layout uses two columns and hides inactive fighting controls until Ready.

- At 844×390 and 568×320, select each brawl. Verify that the instructions, Ready and Skip fit. Start, switch partners, block and strike. Check that the result fits after 3/3. Both fights passed at both sizes. See the [568×320 result](qa/short-won-FIGHT.png).
- At those sizes, 390×844 and 1366×900, skip Banquet Brawl into The First Scream. Skip Fight for the Reunion into Found You. Step through Side by Side and The Last Dance, then replay from A Perfect Evening. Separately select Reunion Cinematic, skip to the ending and replay. All four layouts passed in Chromium.
