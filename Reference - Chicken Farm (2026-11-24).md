# Reference: Chicken Farm (studied 2026-11-24)

The user's own recording (`C:\Users\nayib\Videos\2026-11-24 18-51-06.mp4`, 3:21, a fresh account from the first second to 13 chickens) plus their screenshot of the island layout.
**The user's ask:** "I'd like for this new Monkey Merge to be like this, but we still keep our system of free roaming monkeys."
**Direction for the plan (user, 2026-11-24):** "I'd like for the game to be basic like shown, later we can add the good mechanics. I want to have the gameplay cycle done right." So phase 1 = the basic game: only the core cycle, done well, roaming monkeys kept. The extra systems come back later.
**User, 2026-11-24:** "Yes switch them off for now" (the extras). "The cycle is the exact same… only things that need fixing is our UI, and the island layout." So phase 1 = switch-off + island map + UI. The cycle's steps are NOT redesigned.
**User, 2026-11-24:** "Keep all the stuff like the monkeys people have, actually keep galaxy and mutation, and let's focus on redoing the island layout." So shinies + galaxy STAY ON, and with them the Bag + Galaxy Machine (galaxies are fused from 3 Bag shinies at the machine; my call, the machine needs a spot on the hub). "Off" = no button/pad/map piece and no new rolls; anything owned keeps showing and earning; saves untouched. Still off: Fort, Trade, Travel, quests, daily, codes, Rebirth Shop (bought perks keep working), Jungle Search, Obby, Steal, Decor, Gifts. Weather stays (it is the "Next event in"). **+ "and gamepasses too":** every gamepass keeps working (AutoCollect, AutoCash, X2Bananas, X2Money, Lucky, X2Offline; all their systems stay on). My call: gifting passes stays in the shop too (it is just another way to buy a pass), so Gifts comes OFF the off list. Current focus: **brainstorm the island layout**.
**Island layout (user liked the ring, 2026-11-24):** 6 base islands in a ring around a round hub (giant palm landmark; spawn, leaderboards, Galaxy Machine, Group Chest), one bridge each, every base facing its bridge, bases unchanged inside, the jungle valley replaced by open sea. Pictures: `Reference Images/Island Plan 2026-11-24/` (01 = the ring, 02 = islands with room to grow).
**User's addition (2026-11-24), for LATER:** "eventually i'd like to add a way to expand your island so you have more decorations and as you progress the jungle gets better, that way monkeys climb trees swing around and do all other kinds of stuff." My proposal: phase 1 spaces the ring so each island can grow to about 1.75x its width without touching a neighbour; growth goes outward and to the sides so the bridge and pads never move. Roaming already climbs palms (`I.palms`, one climber each), so a richer jungle = more climb spots; swinging (vines) is new. The old Decor system (fence/trees) is what this replaces. Open: what makes the island grow.
Same template as [[Game Design/Reference - Penguin Tycoon]] (and so as Monkey Merge): buy pads, deposit, processing, collect, merge pad, Upgrade Buy Tier, Index, Rebirth. **The difference is presentation, not systems.** Take its ideas and layout, never its name, chickens, turkey theme or art.
Frames: `Reference Images/Chicken Farm 2026-11-24/` (00 = Monkey Merge's map today, for comparison).

## Core loop (same as ours)
1. Chickens sit in **nests on a shelf** at the top of a ramp. Eggs roll down a **red chute** into a bay at the bottom.
2. Walk into the bay → eggs go into the **Eggs basket** (bottom-centre counter). Random **+1 Turkey** (event currency) pops out while collecting.
3. **Deposit Eggs** stall (farmer NPC, striped awning, glowing yellow pad, sign with basket + down arrow).
4. A **"Selling Eggs 257 / 13 per second (No Friend Boost)"** board sells them over time.
   - Upgrade pad: "+12 per second $34".
   - **Finish Now** pad: 19 R$.
5. **Collect Cash** pad (shows the $ waiting) → money.
6. Buy pads: Buy 1 / 5 / 25 / 100 (Auto Merge).
   - Price rises with each chicken bought ($5 → $7 → $9 → $10 → $25).
   - **Upgrade Buy Tier** "Basic ▶ Duck [REQ: Rebirth 1]".
   - In-world Robux pads: **Auto Collect 79**, **x2 Eggs 399**.
7. A **Merge** pad lights up when merges are possible. 10 Basic + 1 Duck became Dirt T3 + Duck T2 + Basic T1.
8. **Offline:** "Your Chickens lay 600 Offline!" sits under the Home button the whole time. It grew 600 → 1,800 → 3,720 as chickens were added.

## First minutes (their strongest part)
- **The HUD is hidden during the tutorial.** Only three things show: cash bottom-left, the Eggs basket bottom-centre, and Total Chickens bottom-right.
- One objective at a time at the top: blue "Tutorial" + a white line + a counter. The steps:
  1. Buy your first chicken.
  2. Collect 3 Eggs (0/3).
  3. Deposit your Eggs.
  4. Your Eggs are selling…
  5. Collect your Cash!
  6. Buy another Chicken (1/3).
  7. Collect Eggs (2/3 Chickens).
  8. … then $1/$10 …
  9. **"Tutorial completed. Have fun!"**, and only then does the full HUD appear (≈1:10).
- No modals, no step cards, no skip button. A **glowing chevron trail** on the ground goes to the next target. Ground arrows keep pointing at Deposit/Collect afterwards.
- **First discovery of a chicken:** a big "NEW!" + the 3D chicken left of centre + "You have discovered the Duck Chicken!".
- **Toasts** stack above the basket ("Deposited 30 Eggs!", "Collected $151 Cash!").
  - Eggs fly into the basket.
  - "+$27" floats by the cash, "-$5" in red on a buy.
  - Errors are red ("You dont have any eggs!", "Like the game and join the group first!").

## HUD after the tutorial (03-full-hud)
- **Top centre:** studded blue **Home** button + the offline line.
- **Left column = the shop** (there is **no Shop menu at all**):
  - **"PERMANENT! 2x Cash"** studded green box with an animated rainbow border, Robux price under it.
  - Three **cash packs scaled to your income** (+180$ / +1,800$ / +9,000$, later +1,116$ / +11,160$ / +55,800$).
- **Bottom-left:**
  - "Rebirth 0" (red).
  - Event currency row ("Turkey 40, Ends in 6d").
  - Big green **$623** + a green "+" (buy cash) + grey "x1 Cash" (the current multiplier).
- **Bottom-centre:** the Eggs basket (a picture of the resource, not a plain number).
- **Bottom-right:** "Next event in: 05:42" + "Total Chickens: 13".
- **Right:** only **4 buttons** in a 2×2 grid of dark square tiles with 3D-render icons and labels: Turkey (event), Playtime, Index, Rebirth. A red "!" marks one that needs attention.
- Settings, Profile (Networth / Chickens / Time Played) and Invite Friends live as icons in Roblox's top bar.

## Menus
- **Playtime Rewards:**
  - 15 tiles in a 5×3 grid. Timers run from join, up to 2:58.
  - Rewards: eggs, cash (amounts scale with progress), chickens Tier 1-5, mystery "Basic Block" / "Red Block".
  - "(Rewards reset when you rejoin!)".
- **Event shop (Turkey):** currency from eggs, gone when the event ends. Items:
  - "Permanent Limited Chickens" chain (Pie → Corn → Scarecrow → Pilgrim → Turkey = 60 / 70 / 85 / 100 / 130 % of your best), 500.
  - Mystery block "2-6 tiers under your best", 100.
  - 2x Cash for 15 min, 300.
  - Chat title, 3,000.
- **Index:**
  - "2/5 discovered" bar + a **"+5% EGGS"** completion reward.
  - Silhouettes with an egg value each.
  - MUTATION and LIMITED sections.
- **Rebirth:**
  - "You will receive": "+2 New Buy Tiers", "x3 Cash".
  - Requirement bar $5 / 1M.
  - Red REBIRTH button + grey **SKIP (No Reset)** for Robux.
  - Red line "RESETS: Cash, Eggs, Chickens, Processing Level".
- **Settings:** Music, Sound Effects, Mute Chickens; Gamepasses: Auto Egg Collect, Auto Cash Collect toggles.
- **Group reward pad:** "Free money every 10 minutes! Like the game + join the group". The amount scales ($150 → $930).

## Map (the user's island screenshot)
- **Every base is its own island** in bright blue water, in a ring around a **hub island** with one tall landmark tower. Wooden bridges link them.
- Each base has a floating **avatar headshot + "Name's Base"**.
- Their shelves grow upward with chicken count. Rich players' bases are **huge nest towers visible from everywhere**, which shows newcomers what they're working toward.
- Colours are loud and few: lime studded grass, red chute with yellow trim, orange/tan walls, sky-blue water, chunky voxel trees, red/white striped silos. Pad labels are big white outlined text with green prices.

## Monkey Merge vs Chicken Farm
| | Monkey Merge today | Chicken Farm |
|---|---|---|
| Systems | Many: 44+ tiers, shiny/galaxy, weather, Fort, Bag, Trade, Travel, quests, daily, codes, Rebirth Shop | Few, all shown loudly |
| Map | 6 flat plots in a 2×3 grid inside a jungle valley, pastel greens, fences + many palms; every plot looks the same | Islands in water around a hub, saturated colours, readable from the air |
| Creatures | **Free-roaming monkeys (KEEP)** | Nests on a shelf |
| Tutorial | Welcome modal → step card with dots/skip → finish modal | No modals, a top line + counter, HUD hidden until done |
| HUD | 7 side boxes + Sprint + chips + top pills | 4 tiles; the left column is the shop |
| Offline | Popup on return | Always on screen ("GROWS OFFLINE" is literally in our title) |
| Weather/events | Bar only while one is running | "Next event in" always counting |
| Event | Halloween (off) | Turkey currency + shop, ends in 6 d |

## What to bring to Monkey Merge (proposal, not approved yet)
1. **Onboarding:** their tutorial style (HUD hidden, top objective line, chevron trail, NEW! discovery pop, toasts above the counter, "Tutorial completed").
2. **HUD diet:**
   - 4 right tiles: Event/Rewards, Playtime, Index, Rebirth.
   - Left column = 2x Money PERMANENT (rainbow) + 3 income-scaled cash packs.
   - Bottom-centre banana basket.
   - Money + "+" + "x1 Money".
   - "Next weather in" + Total Monkeys.
   - Home + "Your monkeys make $X offline!".
   - Bag/Travel/Fort/Trade/Settings move to top-bar icons.
3. **Island map:** 6 island plots around a hub island with one landmark, water + bridges, saturated palette, avatar base signs. Monkeys still roam their island.
4. **Event currency + shop** (reuse the Halloween framework) for winter.
5. Smaller: Playtime grid to 15 tiles with mystery boxes; Index completion bonus.
   - **Real money, needs approval:** a "Rebirth Skip (No Reset)" product, and in-world Robux pads for passes.

Related: [[Game Design/Project - Monkey Tycoon]], [[Game Design/Monkey Tycoon - Changelog]], [[00 START HERE]].
