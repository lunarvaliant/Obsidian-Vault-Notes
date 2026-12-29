# Project: Monkey Tycoon (BUILT, in active development)

Technical details: [[Game Design/Monkey Tycoon - Code Map]]. History: [[Game Design/Monkey Tycoon - Changelog]]. Status/TODOs: [[00 START HERE]].

A copy of [[Game Design/Reference - Penguin Tycoon]] with **monkeys instead of penguins** and **bananas instead of fish**. Jungle theme.
Style: [[Game Design/Genre - Kid Simulator Games]] and [[UI Style/Game UI Rules]].

## Decided by the user
- **Bananas:** monkeys throw bananas into a **center pile**. Player picks them up by **walking over them**. **No carry limit.**
- **Deposit:** a stand with a **gorilla** behind the counter takes the bananas (like the penguin's Deposit Fish stand: striped awning, sign with item icon + down arrow, goods on the counter, glowing yellow pad in front with a big label).
- **Processing:** bananas get processed over time → money → claim on a Collect pad. Processing speed is upgradeable.
- **Merging:** original game's logic is bad, I'm free to design it. Original only auto-merges when buying 100 (because the plot only has ~50 slots).
- **Monkey names/tiers:** free to design.
- **Multiplayer:** each player has their own plot, **6 players per server**.
- **Rebirth:** yes. Rebirth = **x2 processing money** (stacking per rebirth), but **lose all monkeys** and restart.
- First version was core loop only; **shop was added later at the user's request** (prices approved 2026-10-04).
- Weather idea came from the user (like Grow a Garden); Claude designed the events.
- Friend boost 10%/friend + Premium 10% requested by the user.

## Buy pad look
Floor pad (bright green, dark border), white outlined "Buy 100" label above, green "$ 5.84M" price under it.
![[Reference Images/Penguin Tycoon/buy-100-pad.png]]
![[Reference Images/Penguin Tycoon/deposit-stand-closeup.png]]

## Design (approved by user)
- Models: any source allowed (Blender, Roblox generate_mesh, Creator Store), but monkeys and bananas MUST look high quality.
- **Merge rule:** 3 of a tier → 1 of the next tier. Each tier throws bananas worth ~4× the previous, so merging always pays off.
- **When merging happens:** a Merge pad merges everything possible. Buying when the plot is full auto-merges the lowest tiers first so purchases never fail.
- **Plot:** 40 monkey slots.
- **Tiers:** started with 12, now **44** (monkeys + gorillas) → full list in [[Game Design/Monkey Tycoon - Tier Roster]]. User gave full creative control over new tiers/body types.
- **Buy pads:** Buy 1 / Buy 5 / Buy 25 / Buy 100, plus "Upgrade Buy Tier" (after buying X monkeys, Buy pads give the next tier directly).
- **Index:** all tiers, silhouettes until discovered.

## Build log (early history; the complete, current story is in [[Game Design/How Monkey Tycoon Was Built]] and the Changelog)
- **Monkey model**: Blender, blocky chibi style. Parts: Fur, Tan, Dark, White, Blush, ArmL, ArmR, Tail (arms/tail separate for code animation). Asset 114753097895223. In Studio: `ReplicatedStorage.Assets.Monkey`, 4.5 studs tall, faces -Z. Tier variants = recolor Fur/Arm/Tail + accessories.
- **Banana model**: Blender, 5-sided curved. Parts: BananaBody, BananaEnds. Asset 72278785105736. `ReplicatedStorage.Assets.Banana`, 1.6 studs.
- Old test builds (house, katana) moved to `ServerStorage.OldTests`.
- **Gorilla** (asset 105225940558752) + **Accessories** (asset 92617692949842) from Blender. Tier templates: `ReplicatedStorage.Assets.Tiers.T1..T12`.
- **Map**: 6 plots (`workspace.Plots.Plot1..6`), hub with spawn + 2 leaderboards (now beside the spawn), cliffs, palm trees. Stud overlay texture everywhere.
- **Code**: `ReplicatedStorage.Shared.Config` (all numbers/tiers/merge/fmt), `ServerScriptService.GameServer`, `StarterPlayerScripts.Client`. Player state is replicated as Player attributes.
- **Version 1 status (2026-10-04)**: full core loop playtested — throw → pickup → deposit → process → collect → buy (1/5/25/100) → auto-merge → Merge pad → Upgrade Buy Tier → Speed upgrade → Rebirth → Index → leaderboards.
- Start: free Monkey + $50. Economy numbers are first-pass guesses; tune after real play.

- **"Alive" update**: sprint (button + hold Shift, 16 → 30 speed), ukulele music playlist, Settings menu (music/SFX, saved), 12 banana types (`Assets.Bananas.B1..B12`: bigger + new color per tier, sparkles from T7, glow from T9, T9+ float/spin in pile), monkeys bob + tail wag + throw hop, gorilla dances (goes wild after a deposit), pads sink when stepped on, all buttons squish/bounce, menus pop open, counters bounce.

- **Bigger jungle**: cliff ring at ±340/±270, 3 waterfalls with lagoons + stepped mountains behind, 50 giant + 75 mid trees, ~500 undergrowth clumps, jungle bird ambience. Trees have NO studs (user preference); floors/cliffs keep studs.
- **Weather** (`Config.WEATHER`): every 180s roll, lasts 90s. 6 events since 2026-10-05: Rain 30, Windy 22, Thunderstorm 10, Firefly Night 8, Rainbow 6, Banana Rain 4, clear 20 (details in the Code Map). Server sets `workspace` attributes Weather/WeatherEnds/NextWeather; client does sky, rain/wind particles, sounds, rainbow arc, HUD bar. Trees always sway (stronger when windy). Studio test hook: `ServerStorage.DevWeather:Invoke("Rain")`.

- **Tutorial**: welcome modal → 4 guided steps (pick up → deposit → collect → buy 1) with chevron Beam trail (image 122601778387895), pulsing ring + bouncing arrow at target, step card with dots/skip → finish modal with tips, confetti, glowing Index/Rebirth buttons. Saved as `tutorial` in player data; players with pre-tutorial saves skip it. Replay button in Settings. Studio test: `LocalPlayer.DevTutorial:Invoke()`; click GUI with `user_mouse_input` instance_path (pixel coords from screenshots don't line up).

- **Boosts**: +10% processing money per friend in server, +10% for Premium (`Config.boost`). Tiles under the Rebirth button (friends icon image 95012917084989, Roblox PremiumIcon@2x); Premium tile prompts Premium purchase.
- **Shop (BUILT)**: 4 passes (Auto Collect 2006169433, Auto Cash 2005659350, x2 Bananas 2004963368, x2 Money 2006985370) + 5 products (Cash S/M/L, Finish Processing, Summon Rainbow) — ids/icons in `Config.PASSES/PRODUCTS`. Created with `RobloxTools/create_monetization.py`. Icons: Blender 3D renders on sunbursts (`make_shop_icons.py`); in-game shop uses square decal images because Roblox crops pass icons to circles. ProcessReceipt dedupes by PurchaseId saved in player data. Creator owns all own passes (shows OWNED). Studio test: `ServerStorage.DevGrant:Invoke(plr, "CashS")`.
- **Shop API notes**: Open Cloud can create passes/products — `POST apis.roblox.com/game-passes/v1/universes/10769410871/game-passes` (scope game-pass:write) and `/developer-products/v2/universes/10769410871/developer-products` (scope developer-product:write), multipart: name, description, price, isForSale, imageFile. Key has both scopes; all items created.

## Next ideas (not built)
See "Ideas pitched" and "Open TODOs" in [[00 START HERE]]. Also: banana multiplier bar like Penguin Tycoon's fish multiplier, trading, more tiers.
