# "FIX EVERYTHING" update (user request 2026-10-07)

## What the user asked for (summary of their message)
1. **Shiny economy + 🎒 Monkey Bag (inventory):** shinies can't really be kept today (lost on rebirth, easy to merge by accident). Wants a monkey inventory: unlocked by your **first shiny** with a **cutscene** that shows how to store a monkey off the plot. Store shinies in the bag; **putting a monkey back on the plot costs money, scaled to the monkey** (a Galaxy Gorilla kept through rebirth must not be free to place). **Sell** monkeys on your plot. **Galaxy flow:** pick up shinies into the bag → go to the Galaxy Machine → fuse them there. No trading yet ("tidy up the Shiny/Galaxy concept").
2. **UI overhaul:** UI feels crowded / in the way, especially on mobile. Shop, Index, Rebirth stay LEFT; Quests, Daily, Codes go RIGHT; Settings somewhere at the TOP; Sprint in a corner out of the way; friend bonus + premium at the top; merge buttons where possible. "We will discuss more", user wants a lot of help here.
3. **Rewards nerf** (daily, quests, playtime): new players rebirthed far too fast. Playtime reset on rejoin → wants a 24 h cooldown.
4. **Walk speed upgrade** in the Rebirth Shop (tokens).
5. **Cosmetic shop** for the plot (railing colors, stand/tank looks, trees): a LATER update.
6. Asked for Claude's QoL suggestions.

## Agreed order (user: "quick wins first")
1. ✅ **Quick wins** (built 2026-10-07, see Changelog): rewards -90%, playtime = minutes played today (once per UTC day, survives rejoins), 👟 Fast Feet, small fixes.
2. **UI overhaul**: show mockups (PC + phone) first. Claude's proposal so far: one 🎁 **Rewards** button with tabs (Daily / Quests / Playtime / Codes) + red "!" badge; one small **"+X% boost" pill** at the top (friends + premium; Invite + Favorite inside it); merge the 2 top bars; move money / bananas / monkeys away from the mobile joystick (bottom-left) and jump button (bottom-right); reserve a spot for the 🎒 Bag button. "Buy Max" pad idea goes here (needs plot rebuild).
3. **🎒 Monkey Bag + selling + first-shiny cutscene**, Galaxy fusing from the bag (changes Part A's plot-based fusing). Claude's pricing proposal (not yet approved): placing from the bag costs the price of a *normal* monkey of that tier at your current rebirth prices (`C.buyCost(t, 0, 1, rebirths)`), so shinies/galaxies near your buy tier are a bargain but a kept high-tier one is unaffordable right after a rebirth; selling pays 50% of that (store → place → sell can never profit). Open questions: bag size, only shinies/galaxies or any monkey, Merge pad skipping shinies.
4. Later: cosmetics (tokens? Robux needs approval), then [[Game Design/Spec - Galaxy & Tiers 45-64]] Part B (20 tiers).

## Decisions / open items
- Rewards: user picked **-90%** after seeing the sim table (see [[Game Design/Economy Design]] → Rewards).
- Pending user decision (from the Galaxy review): one Galaxy rides up with every buy-tier upgrade and gets discovered at each tier, so one early fuse can reach all Galaxy Index milestones (+25%) in a run (shinies already work this way). Option: only count tiers you fused at.
- Deferred polish from the Galaxy review that was NOT done yet: none left except "Buy Max" (moved to UI overhaul) and Merge-pad-skips-shinies (moved to the Bag).

## 🎒 Monkey Bag: user's rundown (2026-10-07) + proposed phases (waiting for OK)
- Goal: shinies stop vanishing to merges; players hoard shinies/galaxies (for trading later, NOT now).
- First shiny ever → short cutscene showing how to pick it up and store it. Bag = button in the right column (slot 2, under Rewards).
- Pick up = free. **Place down costs money**, scaled to what the monkey earns, so "store a great shiny → rebirth → place it for free" can't happen.
- Galaxy Machine uses the bag: carry 3 shinies (in the bag) to the machine → 1 galaxy, which shows in the bag.
- Proposed price: place = normal buy price of that tier at your current rebirth prices × its multiplier (shiny ×3, galaxy ×15) = same payback time as a freshly bought monkey; merging up is always cheaper, so placing is only worth it to skip tier unlocks, and the ×1.6 per-rebirth prices gate it right after a rebirth.
- APPROVED 2026-10-07 (only shinies/galaxies pickable; sell any plot monkey with "are you sure"). Price changed to build-cost (C.monkeyWorth) because tier-price selling would print money. Phase 1 BUILT.
- Phases: **1** bag data (survives rebirth) + pick up shiny/galaxy from plot + 🎒 panel + place with price. **2** Galaxy Machine fuses from the bag (plot fusing removed). **3** first-shiny cutscene + bag unlock + sell button.
