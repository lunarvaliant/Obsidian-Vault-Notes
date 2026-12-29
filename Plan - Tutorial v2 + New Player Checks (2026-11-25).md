# Plan: Tutorial v2 + New Player Checks (2026-11-25)

**BUILT 2026-11-25** (all checks passed in Studio; see the changelog and `RobloxTools/mm/tutorial/progress.md`; pictures `Reference Images/Tutorial 2026-11-25/`).

Part of the "like Chicken Farm" remake: [[Game Design/Reference - Chicken Farm (2026-11-24)]]. **Approved by the user in the chat on 2026-11-25** (they answered the open points; corrections are in "Decided by the user").

![[Reference Images/Tutorial 2026-11-25/01-tutorial-mockup.png]]

## Why
The user: "I want to add checks to ensure players are playing the game correctly, first let's begin by redoing the tutorial". "In the past I noticed many new players join and play wrong, they forget to rebirth, they forget to upgrade their tank, they forget to buy new monkeys, they forget to press the purple pad to upgrade the monkey tier." The old "DON'T FORGET" cards (a big card in the middle that closed menus and moved the camera) are removed and redone.

## Goals / non-goals / anti-goals
- **Goal:** a new player learns the whole basic loop in a short tutorial that looks good and shows only what they need; afterwards, newer players who play wrong get guided back, without being nagged.
- **Non-goals:** no economy change (prices, the purple pad's 48-monkey need, rebirth cost stay). No new systems beyond the tutorial and the checks.
- **Anti-goals:** a tutorial that can be broken or stalls; popups that stop the game; nagging players who know the game; anything that tells a player they are "being helped".

## Decided by the user
- "the player doesn't see what they don't need to" (tutorial).
- The Buy 5 / 25 / 100 pads are clutter during the tutorial: hidden. **Once the tutorial is done, ALL pads show for everyone** ("the whole goal is ... someone steps on a pad like buy 100 and they are missing cash, the pop up that allows them to buy a cash pack appears ... a good gimmick to get sales").
- **Highlight what to press or do by darkening the other areas** and keeping the needed area lit.
- **Purple pad: when the user is able to upgrade it, a small cutscene and teleport the user to it.**
- The purple pad and rebirth are taught by the checks, not in the tutorial (the user picked this after "Teach it later" was offered, by asking for the cutscene "when the user is able to upgrade it").

## Approaches considered
1. **Patch the old tutorial** (keep its card + modals, add hiding): least work, but keeps the old look and the blocking modals. Rejected: the user wants it redone and good-looking.
2. **Rebuild the tutorial + one shared "guide" (card, spotlight, trail) used by both the tutorial and the checks** (chosen, my call): one look everywhere, the checks reuse the tutorial's parts.
3. **Server-driven coach** (server decides every tip): more robust to exploits, but tips are cosmetic and the client already has every number. Rejected; the server only keeps the counts that must survive a rejoin and blocks pads during the tutorial.

## The tutorial (brand-new players: TutorialDone false; forced, no Skip the first time; replay from Settings stays, skippable, no reward)
- **On screen during it:** only the bottom counters (money, bananas, monkeys) and the step card. Hidden: side columns, Settings/friend row, offline line, boost chips, weather timer, event banner. Hidden in the world (own plot only, client side): every pad and sign not reached yet (Buy 5/25/100, Buy Max, the purple pad, Merge until its step, Upgrade Speed until its step, Collect until its step, Decorate, VIP podium signs). A pad appears (pop + sparkle) the moment its step starts and stays.
- **The step card:** one wide studded card at the top (as the mockup): green tab "STEP n / 7", the step's ChatGPT icon on turning rays, a big title, one short line, a progress bar where the step has a count, 7 dots. Between steps the card flashes a green "DONE!" with a sound.
- **The spotlight:** the screen darkens (about 55 %) except a soft round hole on the target (a pad seen on screen; a HUD button when the target is a button). The counters and the card stay above the dark. Plus the old yellow chevron trail from the feet, the pulsing ring and the bouncing arrow over the target.
- **Steps:**
  1. Pick up the bananas (6 already wait in the pit, as today).
  2. Sell them to the Gorilla (Deposit).
  3. Collect your cash (Collect; the bar shows the tank working until cash is waiting).
  4. Buy 2 more monkeys (Buy 1, "n / 2").
  5. Merge them (Merge: 3 of the same = 1 better) -> a NEW! moment: the new monkey big on rays + "You discovered the Capuchin!".
  6. Upgrade your tank (Upgrade Speed).
  7. "TUTORIAL COMPLETE!" + confetti + the $100 reward (server, first time only); then the HUD and every pad pop in one after another.
- **Cannot break or stall:** money is topped up by the server when a buy/upgrade step needs it (only while the tutorial is not done, only up to that step's cost); if a step is not done in about 20 s the player is moved next to the target; after 90 s the step counts as done (old failsafe). Nothing else pops up during it (daily popup, starter pack, offers, cash-pack popup already wait for TutorialDone; the cash-pack popup gets that check too). The server ignores pads that are not part of the tutorial while it runs (a hidden Buy 100 cannot be stepped on by accident).

## The new-player checks ("TIPS")
- **Who:** players with fewer than 3 rebirths (the Rebirth Shop unlocks at 3), tutorial done. Never during the tutorial, a cutscene or while a menu is open.
- **Look:** the same card with a yellow "TIP" tab instead of STEP, the same spotlight + trail + arrow. Never stops the game. One tip at a time, at least 60 s between tips; a tip closes with "DONE!" when done, or quietly after 25 s if ignored (it can come back later).
- **Stops for good:** each tip stops once the player has done that action themselves enough times (server counts, saved: tank upgrades 3, buys 5, merges 3, deposits 5, collects 5, purple pad 2, rebirth 1).
- **Triggers (my calls, tunable in one table):**
  - Tank: bananas waiting in the tank take more than 30 s to process AND the upgrade is affordable -> Upgrade Speed.
  - Buy: can afford a monkey, free slots, nothing bought for 90 s -> Buy 1 (Buy 5 if 5 are affordable).
  - Merge: a merge has been possible for 45 s -> Merge.
  - Sell: carrying bananas for 60 s -> Deposit. Collect: cash waiting for 60 s -> Collect.
  - Purple pad ready: **the first time each save: a short cutscene** (the camera flies to the glowing pad, "BETTER MONKEYS UNLOCKED!", sparkles), **then the player is teleported next to it** with the spotlight on; later times while newer: a normal tip.
  - Rebirth affordable for 30 s -> spotlight on the Rebirth button ("Rebirth = x2 money forever!"), then on the Rebirth button inside the menu.
- **Removed:** the old server `tankNudge` / `padNudge` / `nudgeTo` and the client `NUDGES` / `nudgeFn` "DON'T FORGET" card.

## Left to the builder
Exact sizes, colours, sounds, timings within the numbers above; which icon each step uses (from the Game Icons set: banana, cash_stack, monkey, auto_merge or rebirth, gear/lightning_bolt for the tank, crown/sparkle for the end); how the spotlight hole is drawn (a soft round-hole picture + four dark frames is the plan).
