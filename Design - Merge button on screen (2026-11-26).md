# Design: MERGE button on the screen (2026-11-26)

**Status: BUILT 2026-11-26 (place v249, not published; plan [[Game Design/Build Plan - Merge button (2026-11-26)]], picture `merge-button-built.png`). APPROVED by the user 2026-11-26** (style: "I love the second option" = yellow, the merge icon + MERGE). Pictures: `Reference Images/Merge Button 2026-11-26/merge-button-design.png` (layout), `merge-button-yellow.png` (style 2 picked).

**User changes after the first picture:** "make it yellow, and the text I dont like it" (the mockup used Segoe UI, not the game font) and "what does the x2 mean?" -> the count badge became a red "!" (like the Expand button): "you can merge now".

## Why
The user: "I am thinking of getting rid of the merge button and turning it into an UI that goes at the lower bottom of your screen, right above the bananas, which means we are gonna have to move the snowflake counter somewhere else." On where the snowflakes go: "honestly only display it in the shop".

## Approaches (decided)
- Snowflake counter: A under the settings gear, B in the bottom counter row (my pick), C top middle, or **only in the Shop (picked by the user)**.
- The button: a screen button that does exactly what the Merge pad does today (*my call*), not a new merge system.

## The design
- **Removed from the world:** the Merge pad, its base and its "Merge! 3 = 1 higher tier" sign, on all 6 plots. Nothing else on the plot moves (*my call*).
- **MERGE button** where the snowflake counter was: centred over the bananas, just above the counter row, on every screen size.
  - **Yellow** studded button with the game's merge icon (`auto_merge`, the arrows round a monkey) on the left and "MERGE" in the game font (Montserrat Black, white, dark outline) (the user's pick, style 2).
  - When you can merge: a red "!" badge on its top-right corner and a gentle pulse (*my call*, the user OK'd the "!").
  - Grey when you can't (no "!"); a tap then says "Need 3 of the same monkey to merge!" (*my call*).
  - A tap does exactly what stepping on the pad did: the server merges (tier cap, leftovers, mutations kept), "Merged!", quests, tips and the tutorial funnel count it. A short cooldown stops double taps (*my call*).
- **Snowflakes:** no counter on the HUD any more; the balance shows only in the Shop (the Winter page already has it in its header). The "+1 Snowflakes" pop when you pick one up stays (*my call*).
- **Tutorial:** step 5 "Merge them!" lights the MERGE button instead of the pad; the button appears at that step, like the pads do today (*my call*).
- **Tips:** "You can merge!" points at the button.
- **Auto Merge** (pass + setting): unchanged.
- Mobile first, the overlap law (0 overlaps at PC and 640x480), no middle dot, before/after pictures.

## Left to the builder
Exact size and colours (match the counters and the Expand button style), the remote's name, the cooldown length.
