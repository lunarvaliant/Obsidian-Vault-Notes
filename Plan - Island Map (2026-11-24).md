# Plan: Island Map (2026-11-24)

Part of the "like Chicken Farm" remake: [[Game Design/Reference - Chicken Farm (2026-11-24)]]. **Approved by the user** ("Yes, I like this", then "for now create the new map, of the islands the hub").

![[Reference Images/Island Plan 2026-11-24/01-ring-layout.png]]

## Decisions (user)
- 6 base islands in a ring around a round hub island, one bridge each, in open water. The jungle valley goes.
- Monkeys keep roaming their base. The cycle is not redesigned.
- **Island growth comes LATER** ("Honestly we decide that later"): bigger island, more decorations, the jungle gets better as you progress, and monkeys climb trees and swing. What makes it grow is still open.
- **UI (the part after the map):** use the user's ChatGPT icon system ([[UI Style/Icon Maker/00 Icon Maker - START HERE]]) for every symbol, and **NO BOXES**: icons float with a label under them, like the reference shot `Reference Images/Island Plan 2026-11-24/03-hud-no-boxes-reference.jpg` (Shop / Index / Animals on the left; Gifts / Daily on the right; money bottom-left; "You earn $X/day offline!" top centre; a "Night in 4:28" timer).

![[Reference Images/Island Plan 2026-11-24/03-hud-no-boxes-reference.jpg]]

## HUD v3 "no boxes": BUILT 2026-11-24 (user: "Yea"; details in the changelog)
![[Reference Images/Island Plan 2026-11-24/09-hud-v3-in-game.jpg]]
**DONE 2026-11-25: all 56 sheet cells are now ChatGPT icons, in the game (EMOJI_SHEET 84302236499610).** Old note: the user declined ChatGPT access on 2026-11-24. To finish: make them with the Icon Maker, save each into `Desktop\Game Icons` named after its key (banana.png, monkey.png, palette.png ...), run `RobloxTools/mm/icons/build_sheet.py`, upload, swap `EMOJI_SHEET`. The banana/monkey counters + Decorate sign then update by themselves.

### The approved mockup
![[Reference Images/Island Plan 2026-11-24/08-hud-nobox-mockup.png]]
Script: `RobloxTools/mm/refresh/hud_mockup/make_nobox.py` (background `bg_island.jpg`). Proposed:
- Left: Shop (basket), Index (book), Bag (backpack). Right: Rewards (timed gift, count badge), Rebirth (x16 chip), Owner (crown, admins only). Icons float with a white outlined label under them, no tiles.
- Top centre, always on: moon + "Your monkeys earn $X/day offline!"; the active boost timer under it. Right, under the column: sun + "Weather in 2:31".
- Top bar: Settings gear + friend boost (+10%). Bottom centre: money / bananas / monkeys counters as today. Bottom right: Sprint.
- Gone from the HUD: Travel (switched off). The "Your tank can't keep up" hint only shows when it applies.
- New icons to make with the ChatGPT icon system: banana bunch, monkey face, sprint shoe (the mockup uses old placeholders, marked *).

## My calls (the user can correct them)
- The plots move whole (PivotTo) onto the islands; inside, they stay as they are. Each base faces its bridge.
- The ring leaves room for every island to grow to about 1.75x its width later (outward and to the sides, so the bridge and pads never move). Picture: `02-islands-grow.png`.
- Hub: spawn, leaderboards, Galaxy Machine, Group Chest, and a giant palm landmark seen from every base.
- Map pieces that leave (jungle, plaza, river, gates, outskirts, Rebirth Shop, Obby, cauldron) are MOVED to `ServerStorage.OldMap`, never deleted, so they can come back.
- Sea: a looks-only bright part sea with Terrain water under it for swimming (the Burrow Bay method, Studio Gotchas).

## Built (2026-11-24)
![[Reference Images/Island Plan 2026-11-24/04-built-aerial.jpg]]
![[Reference Images/Island Plan 2026-11-24/05-built-hub-to-bridge.jpg]]
- Ring radius 270; hub sand r 130 / grass r 120 (made bigger at the user's request: it is the main hub); island sand 140×154, grass 124×138 (rounded); bridges about 60 long. Every island can still grow outward later.
- Exact pieces, angles and code changes: [[Game Design/Monkey Tycoon - Changelog]] 2026-11-24 "ISLAND MAP BUILT" and the Code Map's World layout.
- Not done yet: the giant hub TREE is IN (approved; asset 107046903436662, builder `RobloxTools/mm/tree/hub_tree.py`, picture `07-hub-tree-in-game.jpg`); the hub has no signs yet, the hub has no signs, and the floating "Name's Island" sign is the existing arch sign + portrait. The place is NOT saved or published.
