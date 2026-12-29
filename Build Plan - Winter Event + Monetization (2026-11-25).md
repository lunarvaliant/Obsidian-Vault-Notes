# Winter Event + Monetization: Build Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user chose inline execution: superpowers:executing-plans.)

**Goal:** a reusable Event system with the Winter event (6 Event monkeys, Snowflakes), the Frost Titan Gorilla featured at the top of the Shop, and the sales features (2x Offline Cash, shout-out, gifting, well-timed packs).

**Architecture:** Halloween's code becomes one general event system driven by `C.EVENTS` + `C.EVENT_TIERS`; coins live in `d.coins`. The server owns every coin, purchase and gift; the client draws the Shop page, the counter, the guide and the shout-out. Models come from Blender (the Halloween pipeline), portraits from the ChatGPT Icon Maker.

**Tech Stack:** Roblox Luau via the Studio MCP (studio `debe8f59-87aa-4920-bc32-e977981ba042`, place 102172028942276): `StarterPlayer.StarterPlayerScripts.Client`, `ServerScriptService.GameServer`, `ReplicatedStorage.Shared.Config`; Blender (`RobloxTools/models/winter/`); ChatGPT desktop app; `RobloxTools/create_monetization.py`, `upload_asset.py`.

**Spec:** [[Game Design/Spec - Winter Event + Monetization (2026-11-25)]]

## Global Constraints
- Never a paid random item; every Event monkey is a direct buy (Robux or Snowflakes).
- Events never end by themselves: `ON` switch only; no countdown unless the user sets an `ends` time.
- Robux (user-set): Snowball 29, Gingerbread 59, Elf 99, Reindeer 199, Santa 299, Frost Titan 399; gift versions same price; 2x Offline Cash 29; never discounted (`nosale = true`).
- Snowflakes: Snowball 100, Gingerbread 150, Elf 400, Reindeer 600, Santa 800; Titan Robux only.
- Pace (average player, play time): 10 min / 1 h / 3 h / 6 h / 10 h; first monkey rigged into the first session.
- Bonuses x2 / x3 / x5 / x8 / x12 / x20 of the current buy-tier monkey; tiers 70-75 (Titan = 75); `C.ALL = 75`.
- Event monkey rules as Halloween: own slot, never merged / promoted / sold by Sell Normal, survive rebirth, bag, kept forever, one of each kind on the plot.
- Icons only from the ChatGPT Icon Maker into `Desktop\Game Icons`; the user approves portraits before they are used or modelled.
- Only the Monkey Merge Studio; no new Studio windows; no request_access; test on a noSave save; backup before edits; `loadstring` after every edit.
- Every UI checked at PC size and 640x480 with before/after pictures; mobile-first (no clutter, big readable text).

## Review Focus
- A player buys with Snowflakes twice fast / has exactly the price -> one monkey, coins never negative (server check + debounce).
- Robux receipt arrives while the player has 1 slot left / a full plot -> the monkey goes to the Bag, never lost (EV.give).
- A gifted Event monkey to a player who left -> delivered on their next join (MT_Gifts_v1).
- The rig on a returning player who never bought a Winter monkey -> same fast drops until their first one, never more than the Snowball price extra.
- Event switched OFF -> buy buttons off sale, coins kept, owned monkeys keep earning, counter hidden, featured card back to Starter / pass.

---

### Task 1: Portraits (ChatGPT Icon Maker) -> the user's OK
**Files:** `Desktop\Game Icons\ChatGPT originals\winter_<key>.png` -> `tools/make.py` -> `Desktop\Game Icons\winter_<key>.png`; vault Icon Maker log.
- [ ] One ChatGPT chat (style sheet attached, playbook prompts), 6 subjects: Snowball (fluffy white fur, earmuffs, snowball), Gingerbread (cookie-brown, icing trim, gumdrop buttons), Elf (green hat with bell, pointy ears, striped socks), Reindeer (antlers, glowing red nose), Santa (red suit, white beard, banana sack), Frost Titan Gorilla (huge, ice armour, crystal spikes, ice-blue glowing eyes with laser beams). Each in the existing blocky monkey look.
- [ ] Finish with `make.py`, a `_check_winter.png` grid, send to the user. **Gate:** Tasks 7-8 use them only after the user's OK; Tasks 2-6 go on with placeholders meanwhile.

### Task 2: Event system refactor (Config + Server + Client), Halloween as an entry
**Files:** Config (`C.EVENT_TIERS` l.107-118, `C.HALLOWEEN` l.123-131), GameServer (`EV.*`, candy sites S759/986/1229/2030/2037/2436, save load/migrate, sync), Client (CandyPill l.313-323, candyTag, all `C.halloween()` currency uses).
**Interfaces (produces):** `C.EVENTS[key] = {key, name, ON, ends?, coin = {key, name, icon}, tiers = {..}, pace = {...}, shop = {featured, title, color}}`; `C.activeEvent() -> event|nil`; `C.halloween() -> bool` (= active key "halloween"); `C.EVENT_TIERS[t].event`; server `EV.addCoins(plr, d, n, why) -> number`, `EV.coins(d, key) -> number`; save `d.coins = {[coinKey] = n}`; attribute `Coin_<coinKey>`.
- [ ] Check (RED, in Play, Server): `C.activeEvent`, `EV.addCoins`, `d.coins` exist; old save with `candy = 50` loads into `d.coins.candy == 50`.
- [ ] Implement; old `Candy` attribute kept as an alias of `Coin_candy` until the client no longer reads it (remove at the end of the task).
- [ ] Check (GREEN): migration; Halloween switched ON in a test -> pumpkin drop gives candy, quest gives candy, Cauldron still buys; OFF -> nothing; console clean.

### Task 3: Winter config + Snowflake economy + counter
**Files:** Config (`C.EVENTS.winter`, `C.EVENT_TIERS[70..75]`), GameServer (pit drops, quest/playtime coin hooks, rig), Client (coin counter, snowflake pickup visuals), `RobloxTools/mm/winter/snow_sim.py`.
**Interfaces:** `C.EVENTS.winter.pace = {drop = {min, max}, dropN, quest, questBonus, playtime, rig = {drop = {min, max}, deadline = 600}}`; pit item name `Snowflake` (attribute `Coin = "snowflakes"`, `Value`); HUD `CoinPill` (tap = `openShop("winter")`).
- [ ] `snow_sim.py`: average player (2 quests a day, playtime tiles as in `C.PLAYTIME`, pickups when within 25 s) -> assert first monkey by 10 min (rig on), the next ones within +-20 % of 1 h / 3 h / 6 h / 10 h; print the chosen numbers. Run it RED (no numbers), tune, GREEN.
- [ ] Implement: monkeys throw a `Snowflake` into the pit on the pace interval while the owner is on their island (Halloween pumpkin path generalized); rig while the player owns no Winter monkey: rig interval, and at `deadline` s of play if short, one big snowflake worth the rest (once).
- [ ] Counter: snowflake icon + number above the bottom counters; steps aside with menus on small screens; bounce + "+N" on gain.
- [ ] Check in Play: DevFresh + Winter ON -> snowflakes land and count; at 600 s (DevCoach-style fast hook) the big flake tops up to 100 exactly; owning a Winter monkey -> normal pace.

### Task 4: Buying, products, gifting, shout-out, analytics
**Files:** GameServer (remote `EventBuy`, receipts, `deliverGift`, Notify `shout`), Config (`C.PRODUCTS` Ev70-75 + OfflineX2, `C.GIFTS` EvG70-75), Client (shout-out text), `RobloxTools/sale/winter_2026-11-25.py` (+ ids json).
**Interfaces:** `Remotes.EventBuy:InvokeServer(tier) -> ok, msg`; products keyed `Ev70..Ev75` (`event = t`, `nosale = true`), gifts `EvG70..EvG75`, `OfflineX2`; `Notify:FireAllClients("shout", displayName, tier)`; custom event `EventMonkey` (CF01 monkey, CF02 robux|snowflakes|gift).
- [ ] Create the 13 products with `create_monetization.py` (approved prices; icons = approved portraits, or placeholders then `update` after Task 1's OK); ids into Config.
- [ ] Check RED -> implement -> GREEN (Play, Server): EventBuy with price-1 coins -> refused; exact price -> monkey + coins 0; two calls in 0.1 s -> one monkey; Titan via EventBuy -> refused (Robux only); event OFF -> refused; full plot -> Bag; Studio `DevGift` of EvG72 to an offline id -> delivered on join; every get fires one `shout` and one `EventMonkey` event.

### Task 5: The Shop page (featured Titan + Winter section)
**Files:** Client `shopSystem` (`drawFeatured`, sections, tabs).
**Interfaces:** `openShop(section: string?)`; featured = `C.activeEvent().shop.featured` when active.
- [ ] Before pictures (PC + 640x480).
- [ ] Featured Titan card: icy gradient + studs, turning ice-blue rays, falling snow, shine sweep, Titan ViewportFrame turning + glow, laser eye beams flaring every ~4 s from the model's eye points (projected to the card), LIMITED tag, "Earns x20 your best monkey!", "WINTER EVENT", Robux button + gift button. Starter Pack becomes its own card below the Winter section.
- [ ] Winter section: heading, decorated panel (snowy header, icicles, coin count, drifting flakes), 5 cards (turning model on rays, name, "xN your best", Snowflake button lit when affordable, Robux button, gift button, OWNED mark). Side tab "Winter" first; NEW dot on the Shop button once.
- [ ] Check: buttons call EventBuy / PromptProductPurchase / the gift picker; affordable state follows `Coin_snowflakes`; after pictures + side-by-side; console clean.

### Task 6: Guided first buy, NEW! for Event monkeys, 2x Offline, packs timing
**Files:** Client (`coachSystem` or a one-shot in the GUIDE, `GUIDE.newMonkey` watcher range, Offline Cash card, starter modal), GameServer (OfflineX2 receipt, rebirth offer trigger).
- [ ] Guided buy: first time `Coin_snowflakes >= 100` and no Winter monkey owned (not in tutorial / cutscene) -> `openShop("winter")`, GUIDE card "You have enough Snowflakes! Buy the Snowball Monkey!", spotlight on Snowball's Snowflake button; once per save (`Coach.eventbuy`).
- [ ] NEW! watcher loops `1..C.ALL` (today `#C.TIERS` = 64 misses 65+).
- [ ] Offline Cash card: "2x ⊙29" button beside Collect -> OfflineX2; server pays the same welcome-back amount once, only within 600 s of that card, else refunds nothing and the button hides.
- [ ] Starter Pack modal ~20 s after TutorialDone turns true in this session (once per player); Rebirth Pack offer when Money first reaches the rebirth cost.
- [ ] Checks: DevFresh full run -> tutorial, then the guided buy fires once at 100 Snowflakes; OfflineX2 twice -> paid once; starter modal timing.

### Task 7: Winter monkey models + animations + Titan VFX (after Task 1's OK)
**Files:** `RobloxTools/models/winter/WinterMonkeys.blend` (bodies from `models/halloween/EventMonkeys.blend`), FBX -> upload -> templates `ReplicatedStorage.Assets.Tiers.T70..T75`; Client throw styles (TH.SIG), Titan aura.
- [ ] Build the 6 to match the approved portraits; Titan = gorilla body x1.4, ice armour, crystal spikes, glowing eyes; screenshots to the user (gate before shipping).
- [ ] Throws: each its own; Titan fires an ice beam from the eyes into the pit; frost aura + light snow in the world.
- [ ] Check: each template spawns on a plot (Owner panel spawn), walks/roams, throws, appears in the Index Event page and the Shop viewports; console clean.

### Task 8: Full playtest + docs
- [ ] Brand-new player (DevFresh, real join path): tutorial -> Snowball by ~10 min -> guided buy -> NEW! -> shout-out; returning player; event OFF behaviour; 640x480 + PC before/after sheets sent to the user.
- [ ] Vault: new `Game Design/Event System.md` (how events work + the run-an-event checklist), Changelog, Code Map, START HERE, NEWS line on the title screen; remind the user to SAVE and to publish when ready.
