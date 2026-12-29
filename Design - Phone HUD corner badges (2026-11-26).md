# Design: phone HUD top area, corner badges (2026-11-26)

**Approved by the user: "A: corner badges"** (from the options picture `Reference Images/Mobile HUD 2026-11-26/options.png`, which also showed the calls below as "same in all three").

## Why
The user, with 2 phone screenshots: "The boost things and also weather displays dont look good on mobile ... I need your help to map out a more good looking mobile UI". The row of boost timers + the RAIN chip across the top centre cluttered the phone screen.

## Approaches (the user picked A)
- **A. Corner badges (picked):** each timer = a small studded icon in the top-right corner with its time under it. Timers stay in sight (players see boosts running out and buy more) and the middle of the screen is clear.
- B. One boost button by the gear that opens a list: cleanest, but timers hidden until tapped.
- C. Tags above the bottom counters: top clear, bottom busier and near the thumbs.

## Design
- The old top-centre row (`BoostChips`) becomes the **tray in the top-right corner**, under Roblox's top bar edge, badges in a row from the right.
- **Badge** = a studded dark box (the HUD's style) with the drawn icon, an optional yellow "x2" tag, and the time under it in big outlined text. Tap = a one-line tip under the tray for 2.5 s ("x2 Bananas: 84:01 left").
- In the tray: x2 Bananas, x2 Money, Turbo (personal boosts), the server event (orange box), the steal shield (blue), the jungle search pill (green; tap = its card, as before).
- **Weather moves out of the tray** to the right-column line: "Weather in 6:40" normally, "Rain 2:14" (weather icon, name in its colour, time left) while one is on. The weather start pop stays.
- The offline line stays at the top centre. The friend card and the tip card stay below the top lines.
- Sizes from the screen height (bigger share on short screens); if many badges would reach the offline line, they shrink to fit. Phones: the tray steps aside while a menu or card is open (the existing rule).
- Overlap law: run `RobloxTools/mm/ui_overlap_check.lua` at PC and 640x480, 0 overlaps.

## Left to the builder
Exact sizes, colours of the event / shield / jungle boxes, the tip's look.
