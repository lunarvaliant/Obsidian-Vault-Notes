# Spec: Island Upgrades instead of Rebirths (2026-11-26)

**Status: APPROVED by the user 2026-11-26 ("Yes, build it"), with every "my call" in it.** Picture: `Reference Images/Island Upgrades 2026-11-26/island-upgrades-spec.png`.

## Why
The user: "I don't like the idea of rebirths because all they do is invite repetitive content. I want to treat rebirth as a level up, to where for example you dont rebirth, instead you upgrade ... when you reach a certain level of monkeys, you get the option to upgrade and then you upgrade, and now you can unlock a higher tier of monkeys. I want to tie this update with the island growing ... a cutscene happens where the monkeys say, 'We need more space' then you highlight the 'rebirth/upgrade' button (placeholder name for now) and then you upgrade it for a certain amount of cash, and then a cool cutsceen happens that shows the island growing and expanding."
Also: "you basically just earn more money since you upgraded to allow higher tier monkeys into your plot. Id also need you to re-do the numbers because if possible id like to stay away from huge numbers."
Data behind it: about half of new players left before their first rebirth (2026-10 analytics); losing everything is the scary part.

## Goals
- No resets, ever. Progress = **island levels**: each upgrade (paid with cash) unlocks the next monkey tiers, more slots, and a bigger island, with two cutscenes ("We need more space!" and the island growing).
- Money grows only because better monkeys earn more. **Small numbers**: millions and billions for most of the game, trillions only at the very end (the user picked option A).
- The whole game lasts about as long as today (*my call*).

## Non-goals (this update)
- The Rebirth Shop, Rebirth Tokens, Buy Max, trading, the Fort, rebirth titles, Keep-Monkeys Rebirth (R$55) and the Rebirth Pack are **turned off** (the user: "we'd have to turn those off for now since at the moment they are scrapped, i will find a way to re-add them later"). Their code stays in the place, switched off, for later.
- No save migration: **fresh start** (the user: "I plan to move this game over to a new place for a brand new restart on the game, so I dont care about player progress").

## Anti-goals
- Anything that takes away what the player built.
- Number abbreviations past T (Qd, Qn, Sx ... De) in normal play.
- A merge that visibly lowers your income.

## Approaches (decided)
- Rebirth kept but softened, rebirth replaced by island levels (**picked by the user**), or both side by side: island levels.
- Number scale (the user picked **A**): each tier earns about 1.4x the one below (small numbers, ends in trillions). Rejected: B 3x per tier (merges always pay, numbers to ~30 zeros), C merge 2 into 1 at 2x (~19 zeros, merging twice as often).

## The design
### Island levels
- About **10 island levels**. Each sets a **top tier** (the "cap") and a **slot count**. Example (tuned by the simulator):

| Level | Top monkey tier | Slots |
|---|---|---|
| 1 | 6 | 15 |
| 2 | 12 | 18 |
| 3 | 18 | 21 |
| 4 | 24 | 24 |
| 5 | 30 | 27 |
| 6 | 36 | 30 |
| 7 | 42 | 33 |
| 8 | 48 | 36 |
| 9 | 56 | 38 |
| 10 | 64 | 40 |

- The **+10 Plot Slots** pass still adds 10 on top.
- **Merges never go above the cap** (Merge pad and Auto Merge stop there). The **purple pad** (buy tier) climbs as today but only up to **one tier below the cap**, so merging stays worth it (*my call*: the small-numbers merge fix).
- Monkeys above the cap from elsewhere (jungle catch, steal, rewards, Starter Pack) may exist; they just don't merge further. Rewards that give "N tiers above your buy tier" are clamped to the cap.
- The Index shows tiers above your cap with a lock: "Island level N".

### The moment: "We need more space!"
- **Trigger:** the first time you own a monkey of your island's top tier (*my call*). Never during the tutorial, a menu or another cutscene.
- **Cutscene 1:** the camera turns to your monkeys crowding together; speech bubbles "We need more space!" (and one more line each, e.g. "It's so crowded!"); then the GUIDE spotlight lights the **upgrade button**, with a card "Expand your island!". If you can't afford it yet, the button shows the price and a progress bar.
- The upgrade can be bought only once that moment has happened (*my call*: the cutscene is the door). Before it, the button shows "Get a <top-tier monkey> to expand!".
- Buying when the plot is full of top-tier monkeys (nothing left to merge) says "Plot full! Expand your island for more space" and lights the button (the Buy pads already auto-merge to make room; today's message says "Rebirth or merge").
- **The upgrade button** takes the Rebirth button's place (right column). Name is a placeholder (*working name: "Expand"*). Its panel shows: level now and next, the new monkeys you unlock (their models on rays), "+3 slots", the price, a big button.
- **Cutscene 2 (paid):** letterbox, the camera rises over your island, new land rises out of the water piece by piece (splash, sparkles, a rumble), new slot tiles pop in, palms grow, the monkeys cheer; the card "ISLAND LEVEL 2!" with the new monkeys. Then the purple pad cutscene path continues as today.

### The island growing
- Each island (Map.Islands.Island_PlotN, about 140 x 216 studs, about 90 studs from its neighbours) grows in **pieces**: bigger beach and grass edges, new palms, props (pier, hut, lighthouse...) and new slot rows, level by level. Every player sees everyone's island size (it's in the world, by the server).
- The first upgrades grow the most visibly. Screenshots to the user before shipping (gate).

### The numbers (redone)
- Monkey value about **x1.4 per tier** (top tier about 1.6 billion bananas per throw); prices, the tank's speed and cost, cash packs and rewards follow the same curve. All tuned by a new simulator run (RobloxTools/econ_sim style) so that: **the first upgrade comes about 8 minutes in** (the user, approving the plan: "I want the first expand to be around 8 minutes in, to ensure this feature is seen by majority of players and encaptures them"), each later one takes longer, the whole game about as long as today (*my calls*), and money stays under trillions until the last levels.

### What changes or turns off
- **Off:** Rebirth button + panel (replaced by the upgrade), Rebirth Shop stand, tokens, Buy Max pad, trading, the Fort, rebirth titles, Keep-Monkeys Rebirth and Rebirth Pack (off sale), the first-rebirth Shiny gift.
- **Re-pointed** (*my calls*, small): the "Rebirths" funnel and leaderboard become "Island level"; onboarding step 8 becomes "First island upgrade"; the "Time to rebirth!" tip becomes the "We need more space!" moment; tips for newer players use island level < 3; the Owner panel sets island level instead of rebirths; the first-rebirth party (confetti) plays on the first island upgrade.
- **Save:** fresh start: a new save key (no old data read).

## Left to the builder
Exact caps, slots and prices (from the simulator), the island pieces per level, cutscene timing and camera, bubble lines, the panel layout (mobile first, overlap law, no middle dot).
