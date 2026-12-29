# Design: Island Detail + Decorate (2026-11-27)

**Status: APPROVED by the user 2026-11-27 ("Yes, write the plan").** Pictures: `Reference Images/Island Detail 2026-11-27/islands-side-by-side.png` (today), `design.png`.

## Why
The user: "I feel like we need to add more detail to them because theres not enough decorations and the amount of trees should also increase, and ensure that the expansion update works in hand with the decorate tab." Picked **tokens per expansion** for paying for decorations.

## Today (checked 2026-11-27)
- 10 island levels (GameServer `ISL.PIECES`, `ISL.grow` -> `Map.Islands.Island_<Plot>.Growth`): all 10 add only 9 palms, 10 small bushes, 4 rocks, 2 pools, a pier, a lighthouse, a statue. Inside the fence nothing is added: the bigger plot is one big empty field. The level-2 palm hangs over the water edge.
- Decorate (`Decor` remote; 9 slots tank / stand / pit / ground / bushes / fence / trees / collector / podium; client `setFence`, `setTrees` ...): the fence style already covers the expansion fence; the tree style only restyles the 5 plot palms (`plot.Decor.PalmTree`), NOT the island's expansion palms; island bushes never change.
- Decor costs Rebirth Tokens (`C.tokensEarned(rebirths) - rshop.spent`, rebirth r gives r tokens). Rebirths are off, so new players can't buy any decoration. All items together: 2,210 tokens (a full theme: candy 60, winter / pirate 150, robot / volcano 300, space 600).

## Goals
- Every expansion visibly adds life: many more trees, bushes, flowers, rocks and a new landmark, so a level-10 island looks full and lush.
- Expanding pays tokens that you spend in the Decorate tab, so the two feel connected.
- Whatever tree / bush style you pick in Decorate applies to every tree and bush the expansions add.

## Non-goals
- Island prices, slots, monkey caps, the expand cutscenes: unchanged (new pieces rise with the existing animation).
- No new Decorate items or themes in this update.

## Anti-goals
- Phones slowing down: 6 islands x many new trees could add thousands of parts.
- Anything floating over water or poking through the fence, bridge or pads.
- Clutter inside the fence that blocks the monkeys' roaming space (the user asked for MORE roaming space in the expansion update).
- Half-styled islands (cherry plot trees next to plain palms).

## Approaches
- **Tokens:** *picked by the user:* tokens per expansion. *Not picked:* themes unlocked by level (less choice), cash prices (competes with monkeys + expanding).
- **More detail (my call): a mix** of (a) greenery (trees, bushes, flowers, small rocks) filling the island land outside the fence in a fixed pattern that gets denser every level, plus (b) one hand-placed landmark per level. *Not picked:* all hand-placed (slow, and ~150 placements to keep tidy); all random scatter (looks messy, no "new thing" moment per level).

## Change 2026-11-27: the Rebirth Shop goes (user)
The user: "I actually want to get rid of the old rebirth shop entirely expansion tokens can only be used to decorate".
- Removed: the server `RShop` remote (no more buying slot upgrades / Head Start / passes with tokens), the client Rebirth Shop code, and the shop model in `ServerStorage.OldMap` (a copy stays in the backup folder).
- Kept (the user's rule: owned stuff is never taken away): upgrades people already bought keep working (Golden Slots, Head Start, Tank Memory, Shiny Luck, Fast Feet, Long Nap, token-bought x2 passes).
- Tokens are spent only in Decorate. Balance = leftover rebirth tokens + expansion tokens - spent (my call: old leftovers stay spendable, as they always were in Decorate). All text says "tokens", not "Rebirth Tokens".

## The design
1. **Tokens per expansion (my numbers):** reaching level L gives L x 15 tokens (level 2: 30 ... level 10: 150; 810 in total by level 10 = about 2 full themes plus extras). Tokens = rebirth tokens + expansion tokens - spent, so existing players get tokens for the levels they already have. The Expand panel shows "+30 tokens for Decorate", and after expanding a pop + the Decorate pad glows once.
2. **Greenery outside the fence:** each level adds roughly 4 trees, 6 bushes, 8 flowers, 2 rocks on its new land, plus a few on the older land (by level 10 about 40 trees, 60 bushes, 80 flowers, 20 rocks; today 9 / 10 / 0 / 4). Same pattern for everyone, always on land (checked against the island shape), never on the bridge, pier or paths.
3. **A landmark per level (my picks, blocky main-map style):** L2 tiki torches + flower beds, L3 beach umbrellas + chairs, L4 fruit stand, L5 pier + rowing boat, L6 beach hut, L7 rock pools (today's) + crabs, L8 lighthouse (today's), L9 tree house, L10 banana statue (today's) + fountain.
4. **Inside the fence:** only low flower beds along the new fence lines of each level; the open grass stays free for roaming.
5. **Decorate works with all of it:** the tree style restyles every expansion tree (old and new, also ones that grow in later); the bush style restyles every expansion bush; the fence style already does.
6. **Phones:** lightweight trees (2-3 parts each, not today's palm models), at most about 500 extra parts on a level-10 island; far islands keep streaming in and out as today.

## Constraints
- GameServer is near the register limit: helpers on the `ISL` table. Client new code inside existing function blocks.
- Pieces are built by `ISL.grow` on the server (everyone sees everyone's island); level-1 islands unchanged.
- Backups before edits; test on noSave; PC + 640x480 for the panel text; save, never publish; vault docs after every change.
- Icons (if any new one is needed for tokens) only via the ChatGPT Icon Maker with the user's OK; reuse the existing token icon.

## Left to the builder
Exact positions, the scatter pattern, tree / bush / flower models (lightweight versions of the main-map ones), landmark shapes, the token pop wording.
