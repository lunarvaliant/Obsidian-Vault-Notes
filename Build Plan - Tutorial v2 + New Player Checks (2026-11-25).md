# Tutorial v2 + New Player Checks: Build Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a new Monkey Merge tutorial that shows only what the player needs (spotlight, studded step card), and "TIPS" that guide newer players who play wrong, replacing the old DON'T FORGET cards.

**Architecture:** one client "guide" (step card + spotlight + trail/ring/arrow) used by both the tutorial and the tips. The server only blocks non-tutorial pads during the tutorial, tops up money for tutorial buys, and saves per-action counts (`Coach`) so tips stop for good. All Studio writes go through `ScriptEditorService:UpdateSourceAsync` with exact-once match asserts; backup first.

**Tech Stack:** Roblox Luau via the Studio MCP (execute_luau / start_stop_play / screen_capture); place 102172028942276; scripts `StarterPlayer.StarterPlayerScripts.Client` (LocalScript, ~8.9K lines), `ServerScriptService.GameServer`, `ReplicatedStorage.Shared.Config`.

**Spec:** [[Game Design/Plan - Tutorial v2 + New Player Checks (2026-11-25)]]

## Global Constraints
- Brand-new = `TutorialDone` false; newer player = `Rebirths` < 3 (tips only).
- During the tutorial: only the bottom counters + the card are on screen; every own-plot pad not reached yet is hidden; after it, ALL pads show for everyone.
- Spotlight dim ~55 % black, counters + card above it.
- Tip pacing: one at a time, >= 60 s apart, auto-close after 25 s ignored, never during the tutorial / a cutscene / an open menu.
- Tip stop counts (saved): speed 3, buy 5, merge 3, deposit 5, collect 5, tier 2, rebirth 1.
- Tip triggers: tank backlog > 30 s of processing AND upgrade affordable; can buy + free slot + no buy 90 s; merge possible 45 s; carrying bananas 60 s; cash waiting 60 s; purple pad ready (first time per save = cutscene + teleport); rebirth affordable 30 s.
- No economy change. No blocking popups during the tutorial. Never tell the player they are being helped.
- Icons only from `Desktop\Game Icons` (ChatGPT set, ids in Client `ART.IMG`); fonts/look = `ART.paint` studded boxes.
- Test on a noSave save; Studio in front for captures (black 3D otherwise).

## Review Focus
- A brand-new player walks onto a hidden Buy 100 / purple pad during the tutorial -> nothing happens (server guard).
- A tutorial player spends money elsewhere / has too little for Buy x2 or the tank -> topped up, step still finishable.
- A player rejoins mid-tutorial -> the tutorial restarts from step 1 cleanly (pads hidden again, bananas waiting in the pit).
- A veteran (Rebirths >= 3) or a player who did an action enough times -> never sees that tip.
- A tip target off screen / a menu opened mid-tip -> no hole drawn where nothing is; the tip waits or closes, never sticks.

---

### Task 1: Server: tutorial pad guard, top-up, Coach counts, old nudges out

**Files:** Modify `ServerScriptService.GameServer` (pad dispatch ~l.1175, `Tutorial` remote ~l.1646, processor loop ~l.1270-1278, nudge block ~l.1191-1236, `newData` l.27, rebirth carry-over ~l.1319-1340, `padAction` kinds, `sync`).

**Interfaces:**
- Produces: player attribute `Coach` (JSON `{speed, buy, merge, deposit, collect, tier, rebirth, cut}` numbers / bool); `Remotes.Tutorial:FireServer()` = finish (unchanged), `FireServer("topup", "buy" | "tank")`, `FireServer("cut")` (purple cutscene seen).

- [ ] **Step 1: Write the checks (execute_luau, Server, in Play):** fresh noSave new-player data -> `padAction` via standing on Buy100 does not change `money`/`counts`; `FireServer("topup","tank")` from a tutorial player makes `money >= C.speedCost(speed, rebirths)`; the same call after `tutorial = true` changes nothing; a Speed upgrade raises `Coach.speed` by 1; `Coach` survives a rebirth.
- [ ] **Step 2: Run them, expect FAIL** (no guard, no topup, no Coach).
- [ ] **Step 3: Implement:** `TUT_PADS = {Deposit, Collect, Buy1, Merge, Speed}` guard at the `padUnder` dispatch (`d.tutorial or TUT_PADS[type]`); topup keys only (never a client amount): buy = `2 * C.buyCost(d.buyTier, d.boughtAtTier, 1, d.rebirths)`, tank = `C.speedCost(d.speed, d.rebirths)`, only while `not d.tutorial`; `d.coach` default in `newData` + padded for old saves + kept on rebirth; increments in `padAction` (Buy* -> buy, Merge, Deposit, Collect, Speed, UpgradeTier -> tier) and rebirth; `Coach` attribute in `sync`; delete `nudgeTo` / `tankNudge` / `padNudge` and their 3 processor calls.
- [ ] **Step 4: Run the checks, expect PASS;** console clean.

### Task 2: Client: the guide (card, spotlight, trail)

**Files:** Modify `Client`: replace the old card + modal parts inside `tutorialSystem` (~l.3217-3287) with a module-level `GUIDE` table (keep the chevron Beam / ring / arrow code, make it `GUIDE.target`).

**Interfaces:**
- Produces: `GUIDE.show(tab: string, iconKey: string, title: string, line: string)`, `GUIDE.bar(n: number?, of: number?)`, `GUIDE.target(obj: BasePart | GuiObject | nil, word: string?)`, `GUIDE.done()` (yields ~1 s), `GUIDE.hide()`, `GUIDE.busy: boolean`.
- Consumes: `ART.paint`, `ART.prize`, `ART.img`.

- [ ] **Step 1: Check (Client, in Play):** `GUIDE.show("STEP 4 / 7","monkey","Buy 2 more monkeys!","Step on Buy 1.")` + `GUIDE.target(plot.Pads.Buy1)` -> card visible at the top, dim frames visible, hole centred within 12 px of `WorldToViewportPoint(Buy1)`, StatusBar drawn above the dim; `GUIDE.target(sideButton Rebirth)` -> hole on its AbsolutePosition; `GUIDE.hide()` -> nothing left. Screenshot matches the mockup.
- [ ] **Step 2: Implement:** card = studded slate box (mockup: green tab, icon on rays, title, line, bar, 7 dots, green DONE! flash); spotlight = a soft round-hole image (make a 256 px PNG with PIL into `RobloxTools/mm/tutorial/`, upload with `upload_asset.py --group 864589949`) + 4 dark frames, followed each RenderStepped; off-screen part -> no hole, dim lighter.
- [ ] **Step 3: Run the check, expect PASS;** screenshot to `Reference Images/Tutorial 2026-11-25/`.

### Task 3: Client: tutorial v2

**Files:** Modify `Client` `tutorialSystem` (`STEPS`, `run`, `finish`, `welcome`), `shortFn` (wait for `TutorialDone`).

**Interfaces:** Consumes `GUIDE.*`, Task 1 remotes. Produces `tutorialRun(forced)` (same name, title screen calls it unchanged).

- [ ] **Step 1: Check (Play, brand-new noSave save, `DevTutorial` / forced run):** at start only StatusBar + card visible in HUD; own-plot pads all hidden except none (step 1); each step reveals exactly its pad; Buy5/25/100/BuyMax/UpgradeTier/Decorate hidden until the end; all 7 steps complete by walking the trail; walking onto a hidden Buy 100 does nothing; stopping Play mid-way and starting again restarts at step 1 with pads hidden; after step 7: `TutorialDone` true, money +$100 once, every pad + HUD column visible.
- [ ] **Step 2: Implement:** steps 1-7 as the spec (icons: banana, gift_box or money_bag for sell, cash_stack, monkey, auto_merge, lightning_bolt, crown); counts on the bar for step 4 (n/2) and step 3 (tank working); step 5 done -> NEW! moment (the merged monkey's viewport on rays + "You discovered the <name>!"); helpers: 20 s -> hop next to target, 90 s -> step counts; topup calls before steps 4 and 6; no welcome modal when forced, no blocking finish modal (finish = card "TUTORIAL COMPLETE!" + confetti + pads/HUD pop in one by one).
- [ ] **Step 3: Run the check, expect PASS;** screenshots of steps 2, 4, 5 and the end.

### Task 4: Client: TIPS + purple cutscene; old card out

**Files:** Modify `Client`: delete `NUDGES` / `nudgeFn` card (~l.390-460) and the `kind == "nudge"` line; add a `coachSystem()` after `tutorialSystem()`.

**Interfaces:** Consumes `GUIDE.*`, attribute `Coach`, `Remotes.Tutorial:FireServer("cut")`, `myPlot()`, `menus`.

- [ ] **Step 1: Check (Play, noSave save with Rebirths 0-2, TutorialDone):** set state to trip each trigger (e.g. `Queue` large + money for the tank) -> the matching TIP shows within hold + 2 s, spotlight on the right pad; doing the action -> DONE!; a second tip not before 60 s; with `Coach.speed = 3` the tank tip never shows; Rebirths 3 -> no tips; opening a menu mid-tip hides the spotlight and the tip closes or waits; the rebirth tip lights the Rebirth button, then the menu's rebirth button; purple pad ready first time -> camera cutscene ~3 s then HRP within 12 studs of `UpgradeTier`, `Coach.cut` true; second time -> plain tip.
- [ ] **Step 2: Implement:** `TIPS` table (one row per trigger: key, hold seconds, `when()`, `target(plot)`, icon, title, line) evaluated every 1 s; cutscene = Scriptable camera tween to the pad (reuse the existing cutscene pattern), sparkles + "BETTER MONKEYS UNLOCKED!", teleport next to the pad, camera back, then the tip with spotlight.
- [ ] **Step 3: Run the check, expect PASS;** console clean.

### Task 5: Playtest + docs
- [ ] Full run as a brand-new player (fresh noSave), screenshots; a returning newer player for tips; veteran sees nothing new.
- [ ] Vault: Changelog, Code Map (GUIDE, coachSystem, Coach attr, removed nudges), START HERE status, Studio Gotchas if any; remind the user to SAVE.
