# Event System (Monkey Merge)

Built 2026-11-25/26 for the Winter event (spec [[Game Design/Spec - Winter Event + Monetization (2026-11-25)]], plan [[Game Design/Build Plan - Winter Event + Monetization (2026-11-25)]]). The user asked for "a system that makes this organized, make sure to document everything in the vault". Halloween (2026-10) is the first entry; Winter is the second. **A new event = a settings row + its Event monkeys + portraits + models + products.** Code lives in Config, GameServer and Client (see [[Game Design/Monkey Tycoon - Code Map]], section "Event system").

## Rules the user set
- **Events never end by themselves** ("Don't auto end events i'll let yk when to end them"). Only the `ON` switch ends one; no countdown unless the user gives a real end date (`ends`, UTC).
- **No paid random items, ever.** Every Event monkey is a direct buy (Robux or the event coin).
- Prices are the user's. Event items are never discounted by a sale (`nosale = true`).
- The first Event monkey comes in the first ~10 minute session (rigged); the next ones after about 1 h / 3 h / 6 h / 10 h of play.

## How it works
- **Config `C.EVENT_DEFS[key]`**: `key`, `name`, `icon`, `ON`, optional `ends`, `coin = {key, name, icon}`, `pit = {item, min, max, n, rig = {min, max, deadline}}`, `rewards = {playtime, quest, questBonus, daily}`, `shop = {featured, title, color}`. `C.EVENT_ORDER` = which live event wins if two are ON. Helpers: `C.activeEvent()`, `C.eventOf(t)`, `C.eventTiers(key)`, `C.coinAttr(coinKey)`. (`C.EVENTS` is something else: the server-wide x2 boosts.)
- **Event monkeys** are rows in `C.EVENT_TIERS[t]` (65-69 Halloween, 70-75 Winter): `ev` = event key, `key`, `name`, `bonus` (x your best buyable monkey), `coins` (coin price; nil = Robux only), `robux`, `robuxOnly`, `color`, `body`. `C.ALL` = the last tier. They have their own plot slot, are never merged / promoted / sold by Sell Normal, survive rebirth, can be bagged, one of each kind on the plot (extras go to the Bag).
- **Coins**: saved in `d.coins[coinKey]` (Halloween's Candy stays `d.candy`), attribute `Coin_<key>`. Server API `EV.coins / addCoins / spendCoins`. Coins are kept after the event.
- **Earning**: the pit item (monkeys throw it every min-max s while you're on your island; picked up like bananas; attributes Coin / CoinN), playtime rewards, quests, the all-quests bonus (`EV.eventBonus`). **The rig**: until a player owns a monkey of the event, drops come every `rig.min-max` s, and at `rig.deadline` s after joining one big drop tops them up to the cheapest monkey's price (once; `d.coach["rig_<event>"]`).
- **Buying**: coin button -> remote `EventBuy(t)` (only the live event's monkeys, never a Robux-only one). Robux -> products `Ev<t>` (grant `EV.give(..., "robux")`). Gifts -> products `EvG<t>` + `C.GIFTS.Ev<t>`; gift store `MT_Gifts_v1` keeps a count (`g.ev["72"] = n`), `EV.claimGifts` hands them out on join or right away.
- **Every real get** (`EV.give(plr, d, t, haunted, how)` with how = "robux" | "gift" | coin key): a server shout-out (`Notify "shout"`) + custom event `EventMonkey` (CF01 monkey, CF02 how). Then the NEW! moment the first time (attribute `EventDisc`).
- **Shop**: while an event is live, its `shop.featured` monkey is the featured card (Winter: the Frost Titan with rays, snow, glow and laser eyes; eye points = attachments `EyeL` / `EyeR` on the model), then the event panel with the other monkeys, a tab first in the side tabs, a NEW dot on the Shop button (setting `seen_<event>`). The coin counter above the bottom counters opens it.
- **Guided first buy**: the first time a player who owns none of the event's monkeys can afford the cheapest one -> card, then the Shop with that monkey's coin button spotlit; once per save (`d.coach["eventbuy_<event>"]`).

## Checklist: running a new event
1. **Spec with the user**: theme, monkeys (names, bonus), coin name, prices (Robux set by the user), pace. Write it in `Game Design/`.
2. **Portraits** with the ChatGPT Icon Maker -> `Desktop\Game Icons\<event>_<key>.png`; **the user OKs them** before any 3D work or use.
3. **Config**: a `C.EVENT_DEFS` row (ON = true, coin, pit, rewards, shop), add its key to `C.EVENT_ORDER`, rows in `C.EVENT_TIERS` (next tier numbers), raise `C.ALL`. Turn the previous event OFF.
4. **Pace**: copy `RobloxTools/mm/winter/snow_sim.py`, set prices + targets, tune pit min/max and rewards until it PASSES.
5. **Models** (the Winter way, reusable): copy `RobloxTools/models/winter/build_winter.py` (one function per monkey: boxes / balls / cones / crystals around the real body; `Ref_` + `Front_` markers), run it in Blender, `export()`, upload the FBX with `upload_asset.py --group 864589949`, put the id in a copy of `build_templates.lua` and run it in Studio: templates `Assets.Tiers.T<t>` (Tier + Event attributes, FollowArm on held parts, `EyeL`/`EyeR` attachments on the featured one for the Shop's laser eyes) **and bananas `Assets.Bananas.B<t>`** (without them a throw errors). The importer turns the Blender front (+Y) to Studio +Z; the script turns it back. Add a throw style to `TH.S` + the name in `TH.SIG`. Screenshots to the user before shipping.
6. **Products**: copy `RobloxTools/sale/winter_2026-11-25.py` (monkeys + gift versions at the user's prices), ids into `C.PRODUCTS` (`event = t`, `nosale = true`) and `C.GIFTS`.
7. **Test in Play** (noSave): hooks below. Buy with coins / Robux grant / gift online + on join / event OFF / rig; Shop at PC + 640x480; console clean.
8. **NEWS line** on the title screen (`NEWS` in the Client), vault Changelog + Code Map + START HERE, remind the user to SAVE and publish.

## Ending an event (only when the user says so)
- Set its `ON = false` in `C.EVENT_DEFS`, publish. Coins and monkeys are kept; the Shop goes back to the normal featured card, the counter hides, buying with coins is refused, Robux items go off sale, gifts of it are refused, pit drops stop.

## Studio test hooks (Studio only)
- `ServerStorage.DevEvent:Invoke(plr, cmd, a)`: `"only", key` (switch events on the SERVER copy; execute_luau's require() is a separate copy), `"coins", n`, `"rig"` (the deadline is due now), `"reset"` (coins 0, rig unused), `"count", t` (on plot / in bag), `"state"`.
- `DevGrant(plr, productKey)` (a product grant without buying), `DevGift(fromPlr, key, toUserId)` (writes the REAL gift store), `DevGive(plr, 0)` (noSave), `workspace` attribute `DevNewPlayer` (join as a fresh noSave player).
- Client: `plr.DevGuide`, `plr.DevTutorial`, `plr.DevCoach("fast")`.
