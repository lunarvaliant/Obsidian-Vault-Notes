# UI Overhaul + Buy Max Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rearrange the HUD so it's out of the way on PC and phones: Shop/Index/Rebirth left; Rewards (Playtime+Daily+Quests tabs)/Bag/Owner right; Settings + boost pill in Roblox's top bar row; one info bar; one bottom status pill; a round Sprint button; Codes in Settings; plus a Buy Max pad.

**Architecture:** Client-only HUD rework in `Client.lua` (+ one server change and a place build for Buy Max). Side buttons go into two `UIListLayout` columns (`LeftColumn`, `RightColumn`) via a new `sideButton(col, order, ...)`. The three reward panels keep their content and get a shared tab strip (`addRewardTabs`, `setRewardReady`, `rewardsReady`); the playtime 🎁 tile becomes the Rewards button. A `TopRow` frame placed with `GuiService.TopbarInset` holds Settings + the boost pill; a 0.5 s loop stacks the info bar, boost timers and event banner under it.

**Tech Stack:** Roblox Luau, Studio MCP, Python patch tool. Same workflow as [[Game Design/Plan - Galaxy Monkeys]] ("How to apply a patch").

**Spec:** [[Game Design/Spec - UI Overhaul]]

## Global Constraints
- Never touch the real save: tests run in Studio (`u<id>_studio`), `DevGive(plr, 0)` first. No real-money changes.
- `Client.lua` > 200K chars: write with `ScriptEditorService:UpdateSourceAsync` (the applier does). Client main chunk ≈ 165 top-level locals (limit 200): put helpers in `do ... end` blocks where possible.
- Same chunky tile look (icon + label, colors), all side buttons the same size: 0.105 × screen height, 0.015 gap.
- Columns start at 0.22 of the screen height on touch devices (above the thumbstick zone) and 0.30 on PC (below Roblox's player list).
- Buy Max: cap 1,000 monkeys per step; same buy path as the other buy pads.
- Document every change in the vault right away; remind the user to publish (+ "Migrate To Latest Update").
- The user watches Studio: say when test clicks/teleports are test-only.

## Review Focus
1. **The Daily popup that auto-opens after PLAY** must still open (now as the Daily tab) and must not break the tab strip. Test: Task 1 (open daily via the Rewards button and via tab).
2. **Reward badge when several sources are ready at once** (playtime + daily + quests): the 🎁 number is the sum and each tab shows its own dot. Test: Task 1.
3. **Old code that searched `gui:GetChildren()` for the Index/Rebirth buttons** (tutorial glow, rebirth reminder) still finds them inside the columns. Test: Task 3 (rebirth badge exists on the Rebirth button).
4. **Phone controls:** no button over the thumbstick zone or the jump button, Sprint next to jump. Test: Task 5 layout check in the phone emulator.
5. **Buy Max with no money / huge money / full plot:** "Need $X!" for 1, capped at 1,000, auto-merge or refusal like other pads. Test: Task 4.

---

### Task 1: 🎁 Rewards hub (Playtime + Daily + Quests share one button and a tab strip)

**Files:** Modify `Client.lua` (before `playtimeSystem`, inside `playtimeSystem`, `dailySystem`, `questSystem`).

**Interfaces:**
- Produces: top-level `rewardTabs` (key → `{f, ready, dots}`), `REWARD_TABS`, `rewardsReady() -> number`, `openReward(key)`, `setRewardReady(key, n)`, `addRewardTabs(key, panelFrame)`; tab buttons named `Tab_playtime` / `Tab_daily` / `Tab_quests`.

- [ ] **Step 1: Check (Client, Play, after PLAY)** — expect FAIL "tab strips: 0":

```lua
local hud = game.Players.LocalPlayer.PlayerGui.HUD
local n = 0
for _, d in hud:GetDescendants() do if d:IsA("TextButton") and d.Name == "Tab_daily" then n += 1 end end
assert(n == 3, "tab strips: " .. n)
for _, d in hud:GetDescendants() do
	if d:IsA("TextLabel") and (d.Text == "Daily" or d.Text == "Quests") and d.Parent:IsA("ImageButton") then error("old side tile: " .. d.Text) end
end
return "PASS"
```

Then (after the patch) the behaviour check: Server sets `plr:SetAttribute("DailyReady", true)` and `plr:SetAttribute("PT_Start", workspace:GetServerTimeNow())` (no playtime ready); Client: the 🎁 tile badge shows ≥ 1 and the Daily tab dot is visible; click the 🎁 tile (x/y from its AbsolutePosition) → the Daily panel is visible; click `Tab_quests` in that panel → the Quests panel is visible and Daily hidden.

- [ ] **Step 2: Patch** `ui_t1.patch` (target Client):

```
@@OLD
-- ===== playtime rewards: 🎁 tile above Sprint, rewards menu, active boost timers =====
local function playtimeSystem()
@@NEW
-- ===== 🎁 Rewards hub: ONE button (the playtime 🎁 tile) opens Playtime / Daily / Quests, which share a tab strip =====
local rewardTabs = {} -- key -> {f = panel, ready = what it has to claim, dots = {key -> red dot on that tab in this panel}}
local REWARD_TABS = {{"playtime", "🎁 Playtime"}, {"daily", "📅 Daily"}, {"quests", "📜 Quests"}}
local function rewardsReady() local n = 0; for _, t in rewardTabs do n += t.ready end; return n end
local function openReward(key) local t = rewardTabs[key]; if t and not t.f.Visible then toggle(t.f) end end
local function setRewardReady(key, n) -- each system reports its claimable count; refreshes every tab's red dots
	if rewardTabs[key] then rewardTabs[key].ready = n end
	for _, t in rewardTabs do for k, dot in t.dots do dot.Visible = rewardTabs[k] ~= nil and rewardTabs[k].ready > 0 end end
end
local function addRewardTabs(key, f) -- the 3 tabs replace the panel's title
	local h = f:FindFirstChildWhichIsA("Frame")
	h:FindFirstChildWhichIsA("TextLabel").Visible = false
	local dots = {}
	for i, tab in REWARD_TABS do
		local on = tab[1] == key
		local b = Instance.new("TextButton"); b.Name = "Tab_" .. tab[1]; b.Position = UDim2.fromScale(0.02 + (i - 1) * 0.28, 0.12); b.Size = UDim2.fromScale(0.26, 0.76)
		b.BackgroundColor3 = on and Color3.new(1, 1, 1) or Color3.new(0, 0, 0); b.BackgroundTransparency = on and 0.55 or 0.75
		b.Font = FONT; b.TextScaled = true; b.Text = tab[2]; b.TextColor3 = Color3.new(1, 1, 1); b.AutoButtonColor = false; b.ZIndex = 6
		corner(b, 10); stroke(b, 2); b.Parent = h
		local pd = Instance.new("UIPadding"); pd.PaddingTop = UDim.new(0.12, 0); pd.PaddingBottom = UDim.new(0.12, 0); pd.Parent = b
		local dot = Instance.new("Frame"); dot.AnchorPoint = Vector2.new(0.5, 0.5); dot.Position = UDim2.fromScale(0.97, 0.1); dot.Size = UDim2.fromScale(0.3, 0.3)
		dot.BackgroundColor3 = rgb(240, 50, 60); dot.Visible = false; dot.ZIndex = 7; square(dot); dot.Parent = b
		local dc = Instance.new("UICorner"); dc.CornerRadius = UDim.new(1, 0); dc.Parent = dot
		dots[tab[1]] = dot
		b.Activated:Connect(function() openReward(tab[1]) end)
	end
	rewardTabs[key] = {f = f, ready = 0, dots = dots}
	setRewardReady(key, 0)
end

-- ===== playtime rewards: the 🎁 Rewards tile (right column), rewards menu, active boost timers =====
local function playtimeSystem()
@@END
@@OLD
	local f, body = panel("Playtime Rewards", rgb(255, 175, 30))
@@NEW
	local f, body = panel("Playtime Rewards", rgb(255, 175, 30))
	addRewardTabs("playtime", f)
@@END
@@OLD
	tile.Activated:Connect(function() toggle(f) end)
@@NEW
	tile.Activated:Connect(function() -- 🎁 = the Rewards hub: close it if open, else open the first tab with something to claim
		for _, t in rewardTabs do if t.f.Visible then t.f.Visible = false; return end end
		for _, tab in REWARD_TABS do if rewardTabs[tab[1]] and rewardTabs[tab[1]].ready > 0 then return openReward(tab[1]) end end
		openReward("playtime")
	end)
@@END
@@OLD
			badge.Visible = ready > 0; badgeL.Text = tostring(ready)
@@NEW
			setRewardReady("playtime", ready)
			local all = rewardsReady() -- playtime + daily + quests
			badge.Visible = all > 0; badgeL.Text = tostring(all)
@@END
@@OLD
			tileT.Text = ready > 0 and "Claim!" or
@@NEW
			tileT.Text = all > 0 and "Claim!" or
@@END
@@OLD
			tileT.TextColor3 = ready > 0 and rgb(120, 255, 110) or Color3.new(1, 1, 1)
@@NEW
			tileT.TextColor3 = all > 0 and rgb(120, 255, 110) or Color3.new(1, 1, 1)
@@END
@@OLD
	local f, body = panel("Daily Rewards", rgb(255, 90, 90))
@@NEW
	local f, body = panel("Daily Rewards", rgb(255, 90, 90))
	addRewardTabs("daily", f)
@@END
@@OLD
	local tb, _, bdg = col2(0.36, "Daily", rgb(255, 90, 90), "📅")
	tb.Activated:Connect(function() toggle(f) end)
@@NEW
	-- (opened from the 🎁 Rewards button / tabs)
@@END
@@OLD
		bdg.Visible = ready
	end
@@NEW
		setRewardReady("daily", ready and 1 or 0)
	end
@@END
@@OLD
	local f, body = panel("Daily Quests", rgb(90, 170, 255))
@@NEW
	local f, body = panel("Daily Quests", rgb(90, 170, 255))
	addRewardTabs("quests", f)
@@END
@@OLD
	local tb, _, bdg, bl = col2(0.22, "Quests", rgb(90, 170, 255), "📜")
	tb.Activated:Connect(function() toggle(f) end)
@@NEW
	-- (opened from the 🎁 Rewards button / tabs)
@@END
@@OLD
		bdg.Visible = ready > 0; bl.Text = tostring(ready)
@@NEW
		setRewardReady("quests", ready)
@@END
```

- [ ] **Step 3: Apply** (dry run on backup → Studio Client → re-run checks → backup write).
- [ ] **Step 4: Document:** Changelog line.

---

### Task 2: 🎟️ Codes move into Settings (and the 2nd left column is gone)

**Files:** Modify `Client.lua` (`codeSystem`; remove `col2` + `makeBadge`).

**Interfaces:** Produces a `CodesButton` (TextButton) in the Settings panel body that opens the Codes panel.

- [ ] **Step 1: Check (Client, Play)** — expect FAIL "no Codes button in Settings":

```lua
local hud = game.Players.LocalPlayer.PlayerGui.HUD
local cb = hud:FindFirstChild("CodesButton", true); assert(cb, "no Codes button in Settings")
for _, d in hud:GetDescendants() do if d:IsA("TextLabel") and d.Text == "Codes" and d.Parent:IsA("ImageButton") then error("old Codes side tile") end end
return "PASS"
```
Then click it (open Settings first by setting the Settings panel visible) → the "Codes" panel is visible; `Remotes.Code:InvokeServer("NOPE")` still answers (false, msg).

- [ ] **Step 2: Patch** `ui_t2.patch`:

```
@@OLD
	local tb = col2(0.5, "Codes", rgb(255, 120, 200), "🎟️")
	tb.Activated:Connect(function() res.Text = ""; toggle(f) end)
@@NEW
	local cb = bigButton(setBody, UDim2.fromScale(0.05, 0.78), UDim2.fromScale(0.9, 0.18), "🎟️ Codes", rgb(255, 120, 200)) -- codes live in Settings now
	cb.Name = "CodesButton"
	cb.Activated:Connect(function() res.Text = ""; toggle(f) end)
@@END
@@OLD
local function makeBadge(parent)
	local bdg = Instance.new("Frame"); bdg.AnchorPoint = Vector2.new(0.5, 0.5); bdg.Position = UDim2.fromScale(0.92, 0.08)
	bdg.Size = UDim2.fromScale(0.34, 0.34); bdg.BackgroundColor3 = rgb(240, 50, 60); bdg.Visible = false; bdg.ZIndex = 5
	square(bdg); bdg.Parent = parent
	local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(1, 0); c.Parent = bdg
	stroke(bdg, 3).ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	local l = label(bdg, UDim2.fromScale(0.15, 0.1), UDim2.fromScale(0.7, 0.8), "!", Color3.new(1, 1, 1), nil, 2); l.ZIndex = 6
	return bdg, l
end
local function col2(y, title, color, icon) -- tile in the 2nd left column (right of Shop/Index/Rebirth)
	local tb, tt = sideButton(0.012, 0, y, title, color, nil, icon)
	local function place() tb.Position = UDim2.new(0.012, math.floor(gui.AbsoluteSize.Y * 0.12) + 12, y, 0) end
	gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(place); place()
	local bdg, bl = makeBadge(tb)
	return tb, tt, bdg, bl
end
local function untilMidnight()
@@NEW
local function untilMidnight()
@@END
```

- [ ] **Step 3: Apply + checks + backup. Step 4: Changelog.**

---

### Task 3: Layout: side columns, top row (Settings + boost pill + Boosts panel), round Sprint, one info bar, bottom status pill

**Files:** Modify `Client.lua` (bottom HUD, hint banner, side buttons, sprint, refresh, weather bar, tutorial glow, rebirth reminder, Shop/Rewards/Owner buttons, boost tiles, supportSystem).

**Interfaces:**
- Consumes: Task 1 (`rewardTabs`), Task 2 (no `col2`).
- Produces: frames `LeftColumn`, `RightColumn`, `TopRow` (children `SettingsButton`, `BoostPill`), `StatusBar`, `SprintButton`, `BoostGrid` (inside the "Boosts" panel); side buttons named `<Title>Button` (`ShopButton`, `IndexButton`, `RebirthButton`, `RewardsButton`, `OwnerButton` / `FriendButton`); `sideButton(col, order, title, color, model, icon) -> (button, titleLabel)`; Bag (next update) = `sideButton(rightCol, 2, ...)`.

- [ ] **Step 1: Check (Client, Play, after PLAY)** — expect FAIL "LeftColumn":

```lua
local plr = game.Players.LocalPlayer
local hud = plr.PlayerGui.HUD
local L, R = hud:FindFirstChild("LeftColumn"), hud:FindFirstChild("RightColumn"); assert(L and R, "LeftColumn / RightColumn")
for _, n in {"ShopButton", "IndexButton", "RebirthButton"} do assert(L:FindFirstChild(n), "left: " .. n) end
assert(R:FindFirstChild("RewardsButton"), "right: RewardsButton")
assert(hud.TopRow:FindFirstChild("SettingsButton") and hud.TopRow:FindFirstChild("BoostPill"), "top row")
assert(hud:FindFirstChild("StatusBar") and hud:FindFirstChild("SprintButton"), "status bar / sprint")
assert(hud:FindFirstChild("BoostGrid", true) and hud:FindFirstChild("BoostGrid", true).Parent ~= hud, "boost tiles moved into the Boosts panel")
assert(L.RebirthButton:FindFirstChild("RebirthBadge"), "rebirth reminder still finds the Rebirth button")
return "PASS"
```
Then: click `SettingsButton` → Settings panel visible; click `BoostPill` → Boosts panel visible (Invite/Favorite tiles inside); click `SprintButton` → Humanoid.WalkSpeed = 30 + WalkBonus; screenshot (PC).

- [ ] **Step 2: Patch** `ui_t3.patch`:

```
@@OLD
-- ===== bottom HUD =====
local moneyL = label(gui, UDim2.fromScale(0.015, 0.87), UDim2.fromScale(0.3, 0.1), "$0", rgb(120, 255, 110), Enum.TextXAlignment.Left, 4)
local bf = Instance.new("Frame"); bf.BackgroundTransparency = 1; bf.AnchorPoint = Vector2.new(0.5, 1)
bf.Position = UDim2.fromScale(0.5, 0.975); bf.Size = UDim2.fromScale(0.3, 0.1); bf.Parent = gui
local bIcon = viewport(bf, Assets.Banana, UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), 0); square(bIcon)
local bananaL = label(bf, UDim2.fromScale(0.3, 0), UDim2.fromScale(0.7, 1), "0", rgb(255, 235, 80), Enum.TextXAlignment.Left, 4)
local rebL = label(gui, UDim2.fromScale(0.685, 0.86), UDim2.fromScale(0.3, 0.055), "Rebirth: 0", rgb(255, 90, 120), Enum.TextXAlignment.Right)
local monkL = label(gui, UDim2.fromScale(0.585, 0.915), UDim2.fromScale(0.4, 0.06), "Monkeys: 0/40", rgb(255, 205, 60), Enum.TextXAlignment.Right)
@@NEW
-- ===== bottom status pill: 💵 money · 🍌 bananas · 🐒 monkeys (bottom-center, between the phone thumbstick and jump button) =====
local statusBar = Instance.new("Frame"); statusBar.Name = "StatusBar"; statusBar.AnchorPoint = Vector2.new(0.5, 1)
statusBar.Position = UDim2.fromScale(0.5, 0.985); statusBar.Size = UDim2.fromScale(0.4, 0.085); statusBar.BackgroundColor3 = Color3.new(0, 0, 0)
statusBar.BackgroundTransparency = 0.45; corner(statusBar, 999); statusBar.Parent = gui
local moneyL = label(statusBar, UDim2.fromScale(0.05, 0.1), UDim2.fromScale(0.37, 0.8), "$0", rgb(120, 255, 110), Enum.TextXAlignment.Left, 4)
local bf = Instance.new("Frame"); bf.BackgroundTransparency = 1; bf.Position = UDim2.fromScale(0.43, 0.05); bf.Size = UDim2.fromScale(0.3, 0.9); bf.Parent = statusBar
local bIcon = viewport(bf, Assets.Banana, UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), 0); square(bIcon)
local bananaL = label(bf, UDim2.fromScale(0.3, 0.05), UDim2.fromScale(0.7, 0.9), "0", rgb(255, 235, 80), Enum.TextXAlignment.Left, 4)
local monkL = label(statusBar, UDim2.fromScale(0.74, 0.15), UDim2.fromScale(0.22, 0.7), "🐒 0/40", rgb(255, 205, 60), Enum.TextXAlignment.Right)
@@END
@@OLD
hintBg.Size = UDim2.fromScale(0.55, 0.06); hintBg.BackgroundColor3 = Color3.new(0, 0, 0); hintBg.BackgroundTransparency = 0.45
corner(hintBg, 10); hintBg.Parent = gui
local hintL = label(hintBg, UDim2.fromScale(0.02, 0.1), UDim2.fromScale(0.96, 0.8), "", rgb(255, 230, 80))
@@NEW
hintBg.Size = UDim2.fromScale(0.62, 0.06); hintBg.BackgroundColor3 = Color3.new(0, 0, 0); hintBg.BackgroundTransparency = 0.45
corner(hintBg, 10); hintBg.Parent = gui -- ONE info bar: hint (left) + weather chip (right); placed under Roblox's top bar by the top-row loop
local hintL = label(hintBg, UDim2.fromScale(0.015, 0.1), UDim2.fromScale(0.58, 0.8), "", rgb(255, 230, 80))
@@END
@@OLD
-- ===== side buttons =====
local function sideButton(xScale, anchorX, y, title, color, model, icon)
	local b = Instance.new("ImageButton"); b.BackgroundColor3 = color; b.AnchorPoint = Vector2.new(anchorX, 0)
	b.Position = UDim2.fromScale(xScale, y); b.Size = UDim2.fromScale(1, 0.12); b.AutoButtonColor = false
	square(b); corner(b, 14); b.Parent = gui
@@NEW
-- ===== side buttons: left column = Shop / Index / Rebirth, right column = 🎁 Rewards / 🎒 Bag / 👑 Owner =====
-- A UIListLayout closes gaps (hidden buttons). Columns start lower on PC (Roblox's player list is top-right) than on
-- touch screens (keeps them above the thumbstick zone). Buttons = 0.105 of the screen height, 0.015 apart.
local function sideColumn(name, x, anchorX)
	local f = Instance.new("Frame"); f.Name = name; f.BackgroundTransparency = 1; f.AnchorPoint = Vector2.new(anchorX, 0)
	f.Position = UDim2.fromScale(x, UIS.TouchEnabled and 0.22 or 0.3); f.Size = UDim2.fromScale(0.15, 0.5); f.Parent = gui
	local l = Instance.new("UIListLayout"); l.SortOrder = Enum.SortOrder.LayoutOrder; l.Padding = UDim.new(0.03, 0)
	l.HorizontalAlignment = anchorX == 0 and Enum.HorizontalAlignment.Left or Enum.HorizontalAlignment.Right; l.Parent = f
	return f
end
local leftCol, rightCol = sideColumn("LeftColumn", 0.012, 0), sideColumn("RightColumn", 0.988, 1)
local function sideButton(col, order, title, color, model, icon)
	local b = Instance.new("ImageButton"); b.Name = title .. "Button"; b.BackgroundColor3 = color; b.LayoutOrder = order
	b.Size = UDim2.fromScale(1, 0.21); b.AutoButtonColor = false -- 0.21 of the column = 0.105 of the screen
	square(b); corner(b, 14); b.Parent = col
@@END
@@OLD
sideButton(0.012, 0, 0.36, "Index", rgb(255, 150, 30), Assets.Tiers.T1).Activated:Connect(function() toggle(indexF) end)
sideButton(0.012, 0, 0.5, "Rebirth", rgb(60, 190, 255), Assets.Tiers.T12).Activated:Connect(function() toggle(rebF) end)
local sprintB, sprintT = sideButton(0.988, 1, 0.36, "Sprint", rgb(120, 120, 135), nil, "👟")
sideButton(0.988, 1, 0.5, "Settings", rgb(130, 135, 160), nil, "⚙️").Activated:Connect(function() toggle(setF) end)
@@NEW
sideButton(leftCol, 2, "Index", rgb(255, 150, 30), Assets.Tiers.T1).Activated:Connect(function() toggle(indexF) end)
local rebirthB = sideButton(leftCol, 3, "Rebirth", rgb(60, 190, 255), Assets.Tiers.T12)
rebirthB.Activated:Connect(function() toggle(rebF) end)
local rebL = label(rebirthB, UDim2.fromScale(-0.1, -0.12), UDim2.fromScale(0.62, 0.3), "x1", rgb(120, 255, 110), Enum.TextXAlignment.Left, 3) -- money multiplier tag

-- 🏃 Sprint: a round button. Touch screens: just LEFT of Roblox's jump button (above it is the Owner button's spot); PC: bottom-right corner.
local sprintB = Instance.new("ImageButton"); sprintB.Name = "SprintButton"; sprintB.AnchorPoint = Vector2.new(0.5, 0.5)
sprintB.BackgroundColor3 = rgb(120, 120, 135); sprintB.AutoButtonColor = false; sprintB.Parent = gui
do local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(1, 0); c.Parent = sprintB end
stroke(sprintB, 3).ApplyStrokeMode = Enum.ApplyStrokeMode.Border
label(sprintB, UDim2.fromScale(0.18, 0.08), UDim2.fromScale(0.64, 0.56), "👟", Color3.new(1, 1, 1))
local sprintT = label(sprintB, UDim2.fromScale(0.08, 0.6), UDim2.fromScale(0.84, 0.3), "Sprint", Color3.new(1, 1, 1), nil, 2)
task.spawn(function() -- keep it placed: the TouchGui appears late and moves when the phone rotates
	local GS = game:GetService("GuiService")
	while true do
		local tg = plr.PlayerGui:FindFirstChild("TouchGui")
		local jb = tg and tg.Enabled and tg:FindFirstChild("JumpButton", true)
		if UIS.TouchEnabled and jb and jb.AbsoluteSize.X > 0 then
			local js = jb.AbsoluteSize.X
			local c = jb.AbsolutePosition + jb.AbsoluteSize / 2 + Vector2.new(0, tg.IgnoreGuiInset and 0 or GS:GetGuiInset().Y)
			local s = math.floor(js * 0.8)
			sprintB.Size = UDim2.fromOffset(s, s); sprintB.Position = UDim2.fromOffset(c.X - js / 2 - s / 2 - 12, c.Y)
		else
			local s = math.floor(gui.AbsoluteSize.Y * 0.09)
			sprintB.Size = UDim2.fromOffset(s, s); sprintB.Position = UDim2.new(1, -s / 2 - 18, 1, -s / 2 - 18)
		end
		task.wait(1)
	end
end)

-- ⚙️ Settings + 👥 boost pill sit in Roblox's top bar row (GuiService.TopbarInset = the free space right of Roblox's buttons).
-- Under the top bar: the info bar, then the boost timers, then the event banner (only while shown).
local topRow = Instance.new("Frame"); topRow.Name = "TopRow"; topRow.BackgroundTransparency = 1; topRow.Parent = gui
do
	local l = Instance.new("UIListLayout"); l.FillDirection = Enum.FillDirection.Horizontal; l.Padding = UDim.new(0, 8)
	l.VerticalAlignment = Enum.VerticalAlignment.Center; l.SortOrder = Enum.SortOrder.LayoutOrder; l.Parent = topRow
	local setB = Instance.new("TextButton"); setB.Name = "SettingsButton"; setB.Size = UDim2.fromScale(1, 1); setB.BackgroundColor3 = rgb(130, 135, 160)
	setB.Text = "⚙️"; setB.Font = FONT; setB.TextScaled = true; setB.AutoButtonColor = false; setB.LayoutOrder = 1
	square(setB); corner(setB, 10); stroke(setB, 3).ApplyStrokeMode = Enum.ApplyStrokeMode.Border; setB.Parent = topRow
	setB.Activated:Connect(function() toggle(setF) end)
	local GS = game:GetService("GuiService")
	task.spawn(function()
		while true do
			local ins = GS.TopbarInset
			local h = ins.Height > 0 and ins.Height or 44
			topRow.Position = UDim2.fromOffset((ins.Width > 0 and ins.Min.X or 110) + 8, ins.Min.Y + 4); topRow.Size = UDim2.fromOffset(300, h - 8)
			local y = ins.Min.Y + h + 4
			hintBg.Position = UDim2.new(0.5, 0, 0, y); y += hintBg.AbsoluteSize.Y + 4
			for _, name in {"BoostChips", "EventBanner"} do
				local o = gui:FindFirstChild(name)
				if o then o.Position = UDim2.new(0.5, 0, 0, y); if o.Visible then y += o.AbsoluteSize.Y + 4 end end
			end
			task.wait(0.5)
		end
	end)
end
@@END
@@OLD
	sprintT.Text = sprinting and "Sprint ON" or "Sprint"
@@NEW
	sprintT.Text = sprinting and "ON" or "Sprint"
@@END
@@OLD
	rebL.Text = "Rebirth: " .. reb .. "  (x" .. C.fmt(C.moneyMult(reb)) .. " Money)"
	monkL.Text = "Monkeys: " .. total .. "/" .. C.SLOTS
@@NEW
	rebL.Text = "x" .. C.fmt(C.moneyMult(reb))
	monkL.Text = "🐒 " .. total .. "/" .. C.SLOTS
@@END
@@OLD
local wBar = Instance.new("Frame"); wBar.AnchorPoint = Vector2.new(0.5, 0); wBar.Position = UDim2.fromScale(0.5, 0.09)
wBar.Size = UDim2.fromScale(0.42, 0.05); wBar.BackgroundColor3 = Color3.new(0, 0, 0); wBar.BackgroundTransparency = 0.5
corner(wBar, 10); wBar.Parent = gui
@@NEW
local wBar = Instance.new("Frame"); wBar.AnchorPoint = Vector2.new(1, 0.5); wBar.Position = UDim2.fromScale(0.99, 0.5)
wBar.Size = UDim2.fromScale(0.38, 0.84); wBar.BackgroundColor3 = Color3.new(0, 0, 0); wBar.BackgroundTransparency = 0.5
corner(wBar, 10); wBar.Parent = hintBg -- weather chip inside the info bar
@@END
@@OLD
			wL.Text = W.icon .. " " .. W.title .. "  •  " .. W.desc .. "  •  " .. clock((workspace:GetAttribute("WeatherEnds") or now) - now)
@@NEW
			wL.Text = W.icon .. " " .. W.title .. "  " .. clock((workspace:GetAttribute("WeatherEnds") or now) - now)
@@END
@@OLD
			wL.Text = "☀️ Clear skies  •  next weather in " .. clock((workspace:GetAttribute("NextWeather") or now) - now)
@@NEW
			wL.Text = "☀️ Next weather " .. clock((workspace:GetAttribute("NextWeather") or now) - now)
@@END
@@OLD
		local glows = {}
		for _, b in gui:GetChildren() do
@@NEW
		local glows = {}
		for _, b in gui:GetDescendants() do -- (the buttons live in the side columns)
@@END
@@OLD
local function rebirthReminder()
	local btn
	for _, b in gui:GetChildren() do
@@NEW
local function rebirthReminder()
	local btn
	for _, b in gui:GetDescendants() do -- (the buttons live in the side columns)
@@END
@@OLD
	local sb = sideButton(0.012, 0, 0.22, "Shop", rgb(235, 60, 60), nil, "🛒")
@@NEW
	local sb = sideButton(leftCol, 1, "Shop", rgb(235, 60, 60), nil, "🛒")
@@END
@@OLD
	local tile, tileT = sideButton(0.988, 1, 0.22, "Rewards", rgb(255, 175, 30), nil, "🎁")
@@NEW
	local tile, tileT = sideButton(rightCol, 1, "Rewards", rgb(255, 175, 30), nil, "🎁")
@@END
@@OLD
	local ob = sideButton(0.988, 1, 0.64, owner and "Owner" or "Friend",
@@NEW
	local ob = sideButton(rightCol, 3, owner and "Owner" or "Friend",
@@END
@@OLD
	local row = Instance.new("Frame"); row.Name = "Boosts"; row.BackgroundTransparency = 1
	row.Position = UDim2.fromScale(0.012, 0.64); row.Size = UDim2.fromScale(0.3, 0.23); row.Parent = gui
@@NEW
	-- 👥 the pill in the top row shows the total boost; tapping it opens this "Boosts" panel with the 4 tiles
	local boostF, boostBody = panel("Boosts", rgb(90, 200, 120))
	boostF.Size = UDim2.fromScale(0.42, 0.5); boostF:FindFirstChildOfClass("UIAspectRatioConstraint").AspectRatio = 1.5
	label(boostBody, UDim2.fromScale(0.03, 0), UDim2.fromScale(0.94, 0.22), "👥 +" .. math.floor(C.FRIEND_BOOST * 100 + 0.5) .. "% money per friend in your server\n⭐ +"
		.. math.floor(C.PREMIUM_BOOST * 100 + 0.5) .. "% money with Roblox Premium", Color3.new(1, 1, 1), nil, 2).ZIndex = 6
	local row = Instance.new("Frame"); row.Name = "BoostGrid"; row.BackgroundTransparency = 1
	row.Position = UDim2.fromScale(0.03, 0.28); row.Size = UDim2.fromScale(0.94, 0.7); row.Parent = boostBody
	local pill = Instance.new("TextButton"); pill.Name = "BoostPill"; pill.Size = UDim2.fromScale(0, 1); pill.AutomaticSize = Enum.AutomaticSize.X
	pill.BackgroundColor3 = rgb(40, 42, 54); pill.Font = FONT; pill.TextScaled = false; pill.TextSize = 22; pill.TextColor3 = Color3.new(1, 1, 1)
	pill.Text = "👥 +0%"; pill.AutoButtonColor = false; pill.LayoutOrder = 2; corner(pill, 999)
	stroke(pill, 3).ApplyStrokeMode = Enum.ApplyStrokeMode.Border; pill.Parent = topRow
	do local pp = Instance.new("UIPadding"); pp.PaddingLeft = UDim.new(0, 12); pp.PaddingRight = UDim.new(0, 12); pp.Parent = pill end
	pill.Activated:Connect(function() toggle(boostF) end)
@@END
@@OLD
	local ul = Instance.new("UIGridLayout"); ul.FillDirectionMaxCells = 2; ul.CellPadding = UDim2.fromOffset(22, 6)
@@NEW
	local ul = Instance.new("UIGridLayout"); ul.FillDirectionMaxCells = 2; ul.CellPadding = UDim2.fromOffset(40, 10)
	ul.HorizontalAlignment = Enum.HorizontalAlignment.Center
@@END
@@OLD
	local tip = label(gui, UDim2.new(), UDim2.fromScale(0.26, 0.04), "", Color3.new(1, 1, 1), Enum.TextXAlignment.Left, 2)
	tip.Visible = false; tip.ZIndex = 15
	local function tile(image, tipText)
@@NEW
	local function tile(image, tipText) -- (tipText: the explanations are written in the Boosts panel now)
@@END
@@OLD
		b.MouseEnter:Connect(function()
			tip.Text = tipText; tip.Position = UDim2.new(row.Position.X.Scale, ul.CellSize.X.Offset * 2 + 40, row.Position.Y.Scale + 0.02, 0); tip.Visible = true
		end)
		b.MouseLeave:Connect(function() tip.Visible = false end)
		return b, icon, l
@@NEW
		return b, icon, l
@@END
@@OLD
		pIcon.ImageColor3 = prem and Color3.new(1, 1, 1) or rgb(140, 140, 140)
@@NEW
		pIcon.ImageColor3 = prem and Color3.new(1, 1, 1) or rgb(140, 140, 140)
		local total = pct + (prem and math.floor(C.PREMIUM_BOOST * 100 + 0.5) or 0)
		pill.Text = "👥 +" .. total .. "%"; pill.TextColor3 = total > 0 and rgb(120, 255, 110) or Color3.new(1, 1, 1)
@@END
@@OLD
	local row = gui:WaitForChild("Boosts")
@@NEW
	local row = gui:FindFirstChild("BoostGrid", true) -- inside the Boosts panel (made by boostTiles before this runs)
@@END
```

- [ ] **Step 3: Apply + checks + screenshot (PC) + backup. Step 4: Changelog + Code Map (new frames).**

---

### Task 4: 🛒 Buy Max pad

**Files:** Modify `GameServer.lua` (`maxBuy` after `prodOf`, `sync` pad signs, `padAction` buy count); place edit: `Plots.*.Pads.BuyMax` + `BuyMaxBase`.

**Interfaces:** Produces `maxBuy(d) -> 0..1000`; pad `PadType = "BuyMax"`.

- [ ] **Step 1: Check (Server, Play)** — expect FAIL "no BuyMax pad":

```lua
local SS, plr = game.ServerStorage, game.Players:GetPlayers()[1]
local C = require(game.ReplicatedStorage.Shared.Config)
local HS = game:GetService("HttpService")
while not (plr:GetAttribute("Counts") and plr.Character) do task.wait(0.2) end
task.wait(3)
SS.DevGive:Invoke(plr, 0)
local plot; for _, p in workspace.Plots:GetChildren() do if p:GetAttribute("OwnerId") == plr.UserId then plot = p end end
local pad = plot.Pads:FindFirstChild("BuyMax"); assert(pad and pad:GetAttribute("PadType") == "BuyMax", "no BuyMax pad")
local NT = #C.TIERS
local function list(t) local a = table.create(NT, 0); for k, v in t do a[k] = v end; return a end
local function step() plr.Character:PivotTo(pad.CFrame + Vector3.new(0, 3, 0)); task.wait(0.5); plr.Character:PivotTo(plot.SpawnPoint.CFrame + Vector3.new(0, 3, 0)); task.wait(0.3) end
-- exact affordable amount
SS.DevSet:Invoke(plr, "buyTier", 3); SS.DevSet:Invoke(plr, "boughtAtTier", 0); SS.DevSet:Invoke(plr, "rebirths", 0)
SS.DevSet:Invoke(plr, "counts", list({})); SS.DevSet:Invoke(plr, "shiny", list({})); SS.DevSet:Invoke(plr, "galaxy", list({}))
local money = C.buyCost(3, 0, 7, 0) + 1 -- exactly 7 affordable
SS.DevSet:Invoke(plr, "money", money)
step()
local c = HS:JSONDecode(plr:GetAttribute("Counts")); local s = HS:JSONDecode(plr:GetAttribute("Shiny"))
assert(c[3] + s[3] + c[4] * 3 == 7 or c[3] + s[3] + c[4] * 3 + s[4] * 3 == 7, "bought 7 (merges count 3 per tier-4)")
assert(plr:GetAttribute("Money") == 1, "money left " .. tostring(plr:GetAttribute("Money")))
-- broke: nothing bought
SS.DevSet:Invoke(plr, "money", 0); step()
assert(plr:GetAttribute("Money") == 0, "broke buy changed money")
-- huge money: capped at 1000
SS.DevSet:Invoke(plr, "counts", list({})); SS.DevSet:Invoke(plr, "boughtAtTier", 0); SS.DevSet:Invoke(plr, "money", 1e30); step()
assert(plr:GetAttribute("BoughtAtTier") == 1000, "cap: bought " .. tostring(plr:GetAttribute("BoughtAtTier")))
assert(pad.Gui.Title.Text == "Buy Max", "sign")
return "PASS"
```

(Auto-merge with 7 bought at tier 3 never merges the plot because 7 < 40; the assert reads `c[3]` plus shinies. If the Merge pad isn't stepped on, `c[3] + s[3] == 7`.)

- [ ] **Step 2: Build the pads** (Edit; for every plot clone `Buy100` + `Buy100Base`, rename `BuyMax` / `BuyMaxBase`, place at plot-relative x = 7.3 (same y/z as Buy 100), color `rgb(255, 120, 40)`, `PadType = "BuyMax"`, sign "Buy Max"). Screenshot one plot from above: no overlap with Merge / Buy 100.

- [ ] **Step 3: Patch** `ui_t4.patch` (target GameServer):

```
@@OLD
local function notify(plr, kind, text) Notify:FireClient(plr, kind, text) end
@@NEW
local function maxBuy(d) -- 🛒 Buy Max: the most monkeys of your buy tier you can afford, capped at 1,000 per step (keeps one step cheap)
	local lo, hi = 0, 1000
	while lo < hi do
		local mid = (lo + hi + 1) // 2
		if C.buyCost(d.buyTier, d.boughtAtTier, mid, d.rebirths) <= d.money then lo = mid else hi = mid - 1 end
	end
	return lo
end
local function notify(plr, kind, text) Notify:FireClient(plr, kind, text) end
@@END
@@OLD
	if d.buyTier >= C.MAX_BUY_TIER then
		pads.UpgradeTier.Gui.Title.Text = "Buying " .. C.TIERS[d.buyTier].name .. "s"
@@NEW
	local bm = pads:FindFirstChild("BuyMax")
	if bm then
		local n = maxBuy(d)
		bm.Gui.Title.Text = "Buy Max"
		bm.Gui.Sub.Text = n > 0 and ("x" .. C.fmt(n) .. "  $" .. C.fmt(C.buyCost(d.buyTier, d.boughtAtTier, n, d.rebirths))) or ("$" .. C.fmt(C.buyCost(d.buyTier, d.boughtAtTier, 1, d.rebirths)))
	end
	if d.buyTier >= C.MAX_BUY_TIER then
		pads.UpgradeTier.Gui.Title.Text = "Buying " .. C.TIERS[d.buyTier].name .. "s"
@@END
@@OLD
	local buyN = ({Buy1 = 1, Buy5 = 5, Buy25 = 25, Buy100 = 100})[kind]
@@NEW
	local buyN = kind == "BuyMax" and math.max(maxBuy(d), 1) or ({Buy1 = 1, Buy5 = 5, Buy25 = 25, Buy100 = 100})[kind] -- nothing affordable: "Need $X!" for 1
@@END
```

- [ ] **Step 4: Apply + check + backup. Step 5: Changelog + Code Map.**

---

### Task 5: PC + phone verification, screenshots, docs, review

- [ ] **Layout check** (Client, Play, after PLAY), reused on PC and phone:

```lua
local plr = game.Players.LocalPlayer
local hud = plr.PlayerGui.HUD
local UIS = game:GetService("UserInputService")
local vs = hud.AbsoluteSize
local function inPanel(o) local a = o.Parent; while a and a ~= hud do if a:IsA("Frame") and a:FindFirstChild("Open") then return true end; a = a.Parent end; return false end
local function shown(o) local a = o; while a and a ~= hud do if a:IsA("GuiObject") and not a.Visible then return false end; a = a.Parent end; return true end
local items = {}
for _, d in hud:GetDescendants() do if d:IsA("GuiButton") and shown(d) and not inPanel(d) and d.AbsoluteSize.X > 4 then table.insert(items, d) end end
table.insert(items, hud.StatusBar); table.insert(items, hud.TopRow:FindFirstChild("BoostPill"))
local problems = {}
local function box(o) return o.AbsolutePosition, o.AbsolutePosition + o.AbsoluteSize end
local tg = plr.PlayerGui:FindFirstChild("TouchGui"); local jb = tg and tg:FindFirstChild("JumpButton", true)
for i, a in items do
	local a0, a1 = box(a)
	if a0.X < -1 or a0.Y < -1 or a1.X > vs.X + 1 or a1.Y > vs.Y + 1 then table.insert(problems, a.Name .. " off screen") end
	for j = i + 1, #items do
		local b = items[j]
		if not (a:IsDescendantOf(b) or b:IsDescendantOf(a)) then
			local b0, b1 = box(b)
			if a0.X < b1.X and b0.X < a1.X and a0.Y < b1.Y and b0.Y < a1.Y then table.insert(problems, a.Name .. " overlaps " .. b.Name) end
		end
	end
	if UIS.TouchEnabled and a:IsA("GuiButton") and a0.X < vs.X * 0.4 and a1.Y > vs.Y * 0.6 then table.insert(problems, a.Name .. " in the thumbstick zone") end
	if jb and jb.AbsoluteSize.X > 0 then
		local off = Vector2.new(0, tg.IgnoreGuiInset and 0 or game:GetService("GuiService"):GetGuiInset().Y)
		local j0, j1 = jb.AbsolutePosition + off, jb.AbsolutePosition + jb.AbsoluteSize + off
		if a0.X < j1.X and j0.X < a1.X and a0.Y < j1.Y and j0.Y < a1.Y then table.insert(problems, a.Name .. " over the jump button") end
	end
end
assert(#problems == 0, table.concat(problems, "; "))
return ("LAYOUT PASS (%d items, %dx%d, touch %s)"):format(#items, vs.X, vs.Y, tostring(UIS.TouchEnabled))
```

- [ ] PC: run it + screenshot. Phone: the Studio device emulator can't be switched by script, so ask the user to pick a phone (e.g. iPhone 14, landscape) in Studio's Device dropdown, then run the same check + screenshot; then ask them to switch back.
- [ ] Full-flow click test: PLAY → 🎁 → each tab → claim nothing broken; Settings → Codes; boost pill → Invite tile; Sprint; Buy Max on the plot. Console clean.
- [ ] Backups = Studio (checksums), vault docs (Changelog, Code Map: frames/buttons/`sideButton` signature/rewards hub/Buy Max; UI Style note: new layout rules; START HERE), final fresh review (opus) of the whole diff, publish reminder.
