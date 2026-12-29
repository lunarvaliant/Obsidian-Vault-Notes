# 🌌 Galaxy Monkeys Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Players fuse 3 Shinies of the same monkey at a Galaxy Machine in the plaza into 1 Galaxy monkey (×15 bananas), with its own look, Index page, pet look and roaming ring; tier 22 is renamed Nebula Monkey.

**Architecture:** Galaxies are a third monkey list next to normal and shiny (`d.galaxy` / `d.galaxyDisc` counts per tier, no save migration). Server code that handled 2 lists now handles 3 (`snap`/`restore` helpers, `C.variantMult`). A slot is `{tier, variant}` with variant `"galaxy" | "shiny" | false`. Galaxy models carry `Shiny = true` (so every existing shiny move works) plus `Galaxy = true` (look). A new `Fuse` RemoteFunction (server checks distance to the machine) and `FuseFx` RemoteEvent (everyone plays the animation). The machine is a lean part model `workspace.Map.GalaxyMachine` west of the fountain; the client opens its panel when you step on its pad (same as the Rebirth Shop).

**Tech Stack:** Roblox Luau (GameServer Script, Config ModuleScript, Client LocalScript), Roblox Studio MCP (`execute_luau`, `start_stop_play`, `screen_capture`, `user_mouse_input`, `get_console_output`), Python patch tool, Obsidian vault docs.

**Spec:** [[Game Design/Spec - Galaxy & Tiers 45-64]] (this plan = Part A. Part B, tiers 45-64, gets its own plan after this ships: it is mostly Blender model work + EconomySim.)

## Global Constraints

- Never read, type or handle the Roblox API key (env var `ROBLOX_API_KEY` only). No real-money changes in this plan.
- Studio tests never touch the real save: Studio uses `u<id>_studio`; call `ServerStorage.DevGive:Invoke(plr, 0)` (noSave) at the start of every play session.
- Document every change in the vault right away (dated Changelog line), then remind the user to **publish**.
- `Client.lua` is > 200K characters: write it only with `ScriptEditorService:UpdateSourceAsync` (the applier below does this for every script).
- Luau: max 200 locals per function. Client main chunk has ~164 top-level locals: new client systems go inside `task.spawn(function() ... end)`, not as new top-level locals.
- Lean builds (mobile): machine ≤ 40 parts, fuse animation client-side only.
- Exact values (spec): `C.GALAXY_MULT = 15`, `C.FUSE_COUNT = 3`, `C.INDEX_REWARDS.galaxy = {3, 6, 10, 15, 20}`, tier 22 name `"Nebula Monkey"`, fusing only next to the machine (server: < 20 studs from `FusePad`), galaxies lost on rebirth, `galaxyDisc` kept.
- Copy (spec): nameplate `"🌌 Galaxy <name>"` + `"GALAXY • Tier N"`; server shout `"🌌 <DisplayName> fused a Galaxy <name>!"`; empty machine `"Get 3 Shinies of the same monkey ✨"`.
- The user watches Studio during tests: say up front that the 3 golden monkeys + galaxy in the fuse animation are client-only effects, and that test teleports are test-only.
- Play tests that click or screenshot the HUD must get past the title screen first: if the Studio save's tutorial isn't done, `DevSet(plr, "tutorial", true)` before PLAY; click PLAY (`user_mouse_input` left click at the screen center x, y ≈ 520); wait until `PlayerGui.HUD.Enabled == true`. Server-side and attribute checks don't need this.

## Review Focus

1. **A save from before this update loads** (no `galaxy` keys): must load with 44 zeros, no errors. Test: Task 2 check, first assert (the Studio save predates the update).
2. **Fusing on a full plot (40/40)**: always allowed (3 slots → 1). Test: Task 4 check (37 + 3 = 40, then fuse).
3. **Bad / exploit Fuse calls** (far from the machine, tier 2.5, "x", 0, 999, NaN, fewer than 3 shinies): refused, nothing changes. Test: Task 4 check.
4. **Rebirth while the pet is a Galaxy**: galaxies wiped, discovery kept, pet stays the chosen Galaxy. Test: Task 4 check (last part).
5. **Plot models follow a fuse** (3 shiny models disappear, 1 galaxy model appears, no stale shiny models). Test: Task 4 check.

---

## How to apply a patch (every task)

Patches use the vault's format (blocks of `@@OLD` / `@@NEW` / `@@END`; each OLD must match exactly once). Steps:

1. Copy the task's patch block into `<scratchpad>\<name>.patch` with the **Write** tool (keeps tabs; Bash heredocs break on apostrophes).
2. Dry run against the backup: `python C:\Users\nayib\RobloxTools\apply_patch.py "C:\Users\nayib\Desktop\VAULT\AI ROBLOX\Code Backup\<Script>.lua" "<scratchpad>\<name>.patch"` → expect `dry ok`.
3. Studio must be in **Edit** mode (`start_stop_play(false)` first). Serve the scratchpad: `python -m http.server 8765 --bind 127.0.0.1` (run in background, working dir = scratchpad).
4. Apply in Studio with `execute_luau` (Edit), replacing `TARGET` and `PATCH`:

```lua
local HS, SES = game:GetService("HttpService"), game:GetService("ScriptEditorService")
local s = TARGET -- game.ServerScriptService.GameServer | game.ReplicatedStorage.Shared.Config | game.StarterPlayer.StarterPlayerScripts.Client
local patch = (HS:GetAsync("http://127.0.0.1:8765/PATCH", true):gsub("\r", ""))
local src = (s.Source:gsub("\r", ""))
local doc = SES:FindScriptDocument(s)
if doc then assert((doc:GetText():gsub("\r", "")) == src, "the open tab has unsaved edits: ask the user") end
local n = 0
for blk in patch:gmatch("@@OLD\n(.-)@@END") do
	local old, new = blk:match("^(.-)\n@@NEW\n(.-)\n$")
	assert(old and new, "bad block #" .. n + 1)
	local a, b = src:find(old, 1, true); assert(a, "OLD not found: " .. old:sub(1, 70))
	assert(not src:find(old, b + 1, true), "OLD not unique: " .. old:sub(1, 70))
	src = src:sub(1, a - 1) .. new .. src:sub(b + 1); n += 1
end
SES:UpdateSourceAsync(s, function() return src end)
return "applied " .. n .. " blocks -> " .. #src .. " chars"
```

5. Write the backup: same `apply_patch.py` command + ` write`.
6. When the task is done, stop the http server (PowerShell: `Get-NetTCPConnection -LocalPort 8765 | % { Stop-Process -Id $_.OwningProcess -Force }`; the background task then reports a failed exit, which is expected).

"Commit" in this project = a dated line in [[Game Design/Monkey Tycoon - Changelog]] (the vault is not a git repo).

---

### Task 1: Config: Galaxy numbers, `variantMult`, Index milestones, rename tier 22

**Files:**
- Modify: `ReplicatedStorage.Shared.Config` / `Code Backup/Config.lua` (tier 22 row ~line 38, shiny block ~240-251)
- Test: Edit-mode check below

**Interfaces:**
- Produces: `C.GALAXY_MULT: number (15)`, `C.FUSE_COUNT: number (3)`, `C.GALAXY_TINT: Color3`, `C.GALAXY_GLOW: Color3`, `C.variantMult(v: "galaxy"|"shiny"|any) -> number`, `C.INDEX_REWARDS.galaxy: {number}`, `C.indexBonus(disc, shinyDisc, galaxyDisc?) -> (mult, normalFound, shinyFound, pct, galaxyFound)` (old 2-arg calls keep working).

- [ ] **Step 1: Write the check** (run with `execute_luau`, Edit):

```lua
local clone = game.ReplicatedStorage.Shared.Config:Clone(); clone.Name = "ConfigTest"; clone.Parent = game.ReplicatedStorage.Shared
local ok, C = pcall(require, clone); clone:Destroy()
assert(ok, C)
assert(C.TIERS[22].name == "Nebula Monkey", "tier 22 name: " .. C.TIERS[22].name)
assert(C.GALAXY_MULT == 15 and C.FUSE_COUNT == 3, "galaxy constants")
assert(C.variantMult("galaxy") == 15 and C.variantMult("shiny") == 3 and C.variantMult(false) == 1 and C.variantMult("normal") == 1, "variantMult")
local none, six = table.create(44, false), table.create(44, false)
for i = 1, 6 do six[i] = true end
local mult, _, _, pct, g = C.indexBonus(none, none, six)
assert(g == 6 and pct == 10 and math.abs(mult - 1.1) < 1e-9, "galaxy milestones: pct " .. tostring(pct))
assert(C.indexBonus(none, none) == 1, "2-arg call still works")
return "PASS"
```

- [ ] **Step 2: Run it, expect FAIL** with `tier 22 name: Galaxy Monkey`.

- [ ] **Step 3: Patch** `cfg_galaxy.patch` (target Config):

```
@@OLD
	{name = "Galaxy Monkey",    fur = Color3.fromRGB(60, 30, 120),
@@NEW
	{name = "Nebula Monkey",    fur = Color3.fromRGB(60, 30, 120),
@@END
@@OLD
C.SHINY_MULT = 3
@@NEW
C.SHINY_MULT = 3
-- 🌌 Galaxy monkeys: never from luck. At the Galaxy Machine (plaza) FUSE_COUNT Shinies of one monkey -> 1 Galaxy of it.
-- Kept in their own counts (data.galaxy), merge only with Galaxies, lost on rebirth (discovery kept), like shinies.
C.GALAXY_MULT = 15
C.FUSE_COUNT = 3
C.GALAXY_TINT = Color3.fromRGB(40, 22, 110) -- fur is lerped toward this
C.GALAXY_GLOW = Color3.fromRGB(175, 120, 255) -- nameplate, ring, sparkles, light
function C.variantMult(v) return v == "galaxy" and C.GALAXY_MULT or v == "shiny" and C.SHINY_MULT or 1 end -- v: "galaxy" | "shiny" | anything else = normal
@@END
@@OLD
C.INDEX_REWARDS = {normal = {10, 20, 30, 40, 44}, shiny = {5, 10, 15, 20, 25}, pct = 5}
function C.indexBonus(disc, shinyDisc)
	local n, s, pct = 0, 0, 0
	for _, v in disc or {} do if v then n += 1 end end
	for _, v in shinyDisc or {} do if v then s += 1 end end
	for _, m in C.INDEX_REWARDS.normal do if n >= m then pct += C.INDEX_REWARDS.pct end end
	for _, m in C.INDEX_REWARDS.shiny do if s >= m then pct += C.INDEX_REWARDS.pct end end
	return 1 + pct / 100, n, s, pct
end
@@NEW
C.INDEX_REWARDS = {normal = {10, 20, 30, 40, 44}, shiny = {5, 10, 15, 20, 25}, galaxy = {3, 6, 10, 15, 20}, pct = 5}
function C.indexBonus(disc, shinyDisc, galaxyDisc) -- returns mult, normal found, shinies found, pct, galaxies found
	local n, s, g, pct = 0, 0, 0, 0
	for _, v in disc or {} do if v then n += 1 end end
	for _, v in shinyDisc or {} do if v then s += 1 end end
	for _, v in galaxyDisc or {} do if v then g += 1 end end
	for _, m in C.INDEX_REWARDS.normal do if n >= m then pct += C.INDEX_REWARDS.pct end end
	for _, m in C.INDEX_REWARDS.shiny do if s >= m then pct += C.INDEX_REWARDS.pct end end
	for _, m in C.INDEX_REWARDS.galaxy do if g >= m then pct += C.INDEX_REWARDS.pct end end
	return 1 + pct / 100, n, s, pct, g
end
@@END
```

Apply (dry run → Studio applier with `TARGET = game.ReplicatedStorage.Shared.Config`, `PATCH = cfg_galaxy.patch` → backup write).

- [ ] **Step 4: Run the check, expect `PASS`.** Also `grep -rn "Galaxy Monkey"` over `Code Backup/` must find nothing else.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Config: Galaxy constants (x15, fuse 3), C.variantMult, Galaxy Index milestones 3/6/10/15/20 (+5% each), tier 22 renamed Nebula Monkey.` Tier Roster row 22 → Nebula Monkey.

---

### Task 2: Server: galaxy data, slots, merging, production, looks, sync, rebirth

**Files:**
- Modify: `ServerScriptService.GameServer` / `Code Backup/GameServer.lua` (newData ~28, load ~73, slots/fit/slotOrder/prodOf ~108-131, sync ~181-200, looks/nameplate/render ~226-262, discover ~294-308, throw ~339, pads ~359-395, moneyPer ~465, rebirth ~494, banana rain ~684, freeMonkey ~874, RShop best ~930)
- Test: Server + Client checks below (Play mode)

**Interfaces:**
- Consumes: Task 1 (`C.variantMult`, `C.GALAXY_TINT`, `C.GALAXY_GLOW`, `C.indexBonus` 3rd arg).
- Produces: save fields `d.galaxy: {number}` (NT counts), `d.galaxyDisc: {boolean}`; server locals `snap(d) -> {counts, shiny, galaxy}`, `restore(d, snapshot)`, `variantOf(model) -> "galaxy"|"shiny"|false`, `slotOrder(d) -> {{tier, variant}}`; player attributes `Galaxy` (JSON counts), `GalaxyDisc` (JSON bools), `PetGalaxy` (bool; `PetShiny` is also true for a galaxy pet); model attributes `Shiny = true` + `Galaxy = true` on galaxy monkeys. `DevSet(plr, "galaxy", list)` works (generic).

- [ ] **Step 1: Write the checks.** Server part (`execute_luau`, Server, during Play):

```lua
local HS = game:GetService("HttpService")
local C = require(game.ReplicatedStorage.Shared.Config)
local SS = game.ServerStorage
local plr = game.Players:GetPlayers()[1]
while not plr:GetAttribute("Counts") do task.wait(0.2) end
SS.DevGive:Invoke(plr, 0) -- noSave
local NT = #C.TIERS
-- Review Focus 1: the Studio save predates galaxies and must load with an empty galaxy list
local g0 = HS:JSONDecode(plr:GetAttribute("Galaxy") or "null")
assert(type(g0) == "table" and #g0 == NT, "Galaxy attribute missing after load")
local function list(t) local a = table.create(NT, 0); for k, v in t do a[k] = v end; return a end
local plot; for _, p in workspace.Plots:GetChildren() do if p:GetAttribute("OwnerId") == plr.UserId then plot = p end end
SS.DevSet:Invoke(plr, "speed", 90) -- the tank never caps Income
-- production: 1 Galaxy T5 = 15 x 1 normal T5 (both in slot 1)
SS.DevSet:Invoke(plr, "shiny", list({})); SS.DevSet:Invoke(plr, "galaxy", list({})); SS.DevSet:Invoke(plr, "counts", list({[5] = 1})); task.wait(1.3)
local normal = plr:GetAttribute("Income")
SS.DevSet:Invoke(plr, "counts", list({})); SS.DevSet:Invoke(plr, "galaxy", list({[5] = 1})); task.wait(1.3)
local ratio = plr:GetAttribute("Income") / normal
assert(math.abs(ratio - C.GALAXY_MULT) < 0.01, ("income ratio %.3f"):format(ratio))
-- models: 2 galaxies + 1 shiny + 1 normal; galaxies take the inner slots
SS.DevSet:Invoke(plr, "counts", list({[5] = 1})); SS.DevSet:Invoke(plr, "shiny", list({[5] = 1})); SS.DevSet:Invoke(plr, "galaxy", list({[5] = 2})); task.wait(0.5)
local g, s, n = 0, 0, 0
for _, m in plot.Monkeys:GetChildren() do
	if m:GetAttribute("Galaxy") then g += 1; assert(m:GetAttribute("Shiny") == true and m.Fur:FindFirstChildOfClass("PointLight"), "galaxy model attrs/look")
	elseif m:GetAttribute("Shiny") then s += 1 else n += 1 end
end
assert(g == 2 and s == 1 and n == 1, ("models g%d s%d n%d"):format(g, s, n))
assert(plot.Monkeys.M1:GetAttribute("Galaxy") and plot.Monkeys.M2:GetAttribute("Galaxy"), "galaxies in inner slots")
assert(HS:JSONDecode(plr:GetAttribute("GalaxyDisc"))[5] == true, "galaxy discovered")
assert(plr:GetAttribute("PetGalaxy") == true and plr:GetAttribute("PetShiny") == true, "best-monkey pet = the galaxy")
-- Merge pad: 3 Galaxy T5 -> 1 Galaxy T6
SS.DevSet:Invoke(plr, "buyTier", 5)
SS.DevSet:Invoke(plr, "shiny", list({})); SS.DevSet:Invoke(plr, "counts", list({[5] = 1})); SS.DevSet:Invoke(plr, "galaxy", list({[5] = 3}))
plr.Character:PivotTo(plot.Pads.Merge.CFrame + Vector3.new(0, 3, 0)); task.wait(0.6)
plr.Character:PivotTo(plot.SpawnPoint.CFrame + Vector3.new(0, 3, 0)); task.wait(0.3)
local gal = HS:JSONDecode(plr:GetAttribute("Galaxy"))
assert(gal[5] == 0 and gal[6] == 1, ("merge pad: T5 %d, T6 %d"):format(gal[5], gal[6]))
SS.DevGive:Invoke(plr, 1e60) -- money for the rebirth check (Client part)
return "SERVER PASS"
```

Client part (`execute_luau`, Client, right after):

```lua
local HS, plr = game:GetService("HttpService"), game.Players.LocalPlayer
local ok, msg = game.ReplicatedStorage.Remotes.Rebirth:InvokeServer()
assert(ok, msg)
task.wait(0.3)
local gal, disc = HS:JSONDecode(plr:GetAttribute("Galaxy")), HS:JSONDecode(plr:GetAttribute("GalaxyDisc"))
local sum = 0; for _, c in gal do sum += c end
assert(sum == 0 and disc[5] and disc[6], "rebirth: galaxies wiped, discovery kept")
return "CLIENT PASS"
```

- [ ] **Step 2: Run** (`start_stop_play(true)`, Server check) → **expect FAIL** `Galaxy attribute missing after load`. `start_stop_play(false)`.

- [ ] **Step 3: Patch** `srv_galaxy.patch` (target GameServer):

```
@@OLD
		shiny = table.create(NT, 0), shinyDisc = table.create(NT, false), codes = {}, streak = {day = 0, n = 0},
@@NEW
		shiny = table.create(NT, 0), shinyDisc = table.create(NT, false), galaxy = table.create(NT, 0), galaxyDisc = table.create(NT, false),
		codes = {}, streak = {day = 0, n = 0},
@@END
@@OLD
				d.shiny[t] = d.shiny[t] or 0; d.shinyDisc[t] = d.shinyDisc[t] or false
@@NEW
				d.shiny[t] = d.shiny[t] or 0; d.shinyDisc[t] = d.shinyDisc[t] or false
				d.galaxy[t] = d.galaxy[t] or 0; d.galaxyDisc[t] = d.galaxyDisc[t] or false -- 🌌 (old saves get the newData lists)
@@END
@@OLD
local function slots(d) return total(d.counts) + total(d.shiny) end
-- plot full: auto-merge normal monkeys (lowest first), then shinies if still needed.
-- Returns false if it STILL doesn't fit (e.g. 39 max-tier monkeys + leftovers that can't make a set of 3): callers must undo / refuse.
local function fit(d)
	if slots(d) <= C.SLOTS then return true end
	C.merge(d.counts, C.SLOTS - total(d.shiny))
	if slots(d) > C.SLOTS then C.merge(d.shiny, C.SLOTS - total(d.counts)) end
	return slots(d) <= C.SLOTS
end
local function slotOrder(d) -- {tier, shiny} per slot: best monkeys get the inner slots (shinies first within a tier)
	local want = {}
	for t = NT, 1, -1 do
		for _ = 1, d.shiny[t] do table.insert(want, {t, true}) end
		for _ = 1, d.counts[t] do table.insert(want, {t, false}) end
	end
	return want
end
local function prodOf(d) -- banana value thrown per throw cycle, incl. Golden Slots (before passes/boosts/weather)
	local p = 0
	for i, w in slotOrder(d) do p += C.value(w[1]) * (w[2] and C.SHINY_MULT or 1) * C.slotMult(d.rshop.slots[i] or 0) end
	return p
end
@@NEW
local function slots(d) return total(d.counts) + total(d.shiny) + total(d.galaxy) end
-- a save has 3 monkey lists: normal (counts), ✨ shiny, 🌌 galaxy. snap/restore = undo a change that didn't fit.
local function snap(d) return {table.clone(d.counts), table.clone(d.shiny), table.clone(d.galaxy)} end
local function restore(d, s) d.counts, d.shiny, d.galaxy = s[1], s[2], s[3] end
-- plot full: auto-merge normal monkeys (lowest first), then shinies, then galaxies if still needed.
-- Returns false if it STILL doesn't fit (e.g. 39 max-tier monkeys + leftovers that can't make a set of 3): callers must undo / refuse.
local function fit(d)
	if slots(d) <= C.SLOTS then return true end
	for _, k in {"counts", "shiny", "galaxy"} do
		if slots(d) > C.SLOTS then C.merge(d[k], C.SLOTS - (slots(d) - total(d[k]))) end
	end
	return slots(d) <= C.SLOTS
end
local function slotOrder(d) -- {tier, variant} per slot, variant = "galaxy" | "shiny" | false: best monkeys get the inner slots (galaxy, shiny, normal within a tier)
	local want = {}
	for t = NT, 1, -1 do
		for _ = 1, d.galaxy[t] do table.insert(want, {t, "galaxy"}) end
		for _ = 1, d.shiny[t] do table.insert(want, {t, "shiny"}) end
		for _ = 1, d.counts[t] do table.insert(want, {t, false}) end
	end
	return want
end
local function prodOf(d) -- banana value thrown per throw cycle, incl. Golden Slots (before passes/boosts/weather)
	local p = 0
	for i, w in slotOrder(d) do p += C.value(w[1]) * C.variantMult(w[2]) * C.slotMult(d.rshop.slots[i] or 0) end
	return p
end
@@END
@@OLD
	plr:SetAttribute("ShinyDisc", HttpService:JSONEncode(d.shinyDisc))
@@NEW
	plr:SetAttribute("ShinyDisc", HttpService:JSONEncode(d.shinyDisc))
	plr:SetAttribute("Galaxy", HttpService:JSONEncode(d.galaxy))
	plr:SetAttribute("GalaxyDisc", HttpService:JSONEncode(d.galaxyDisc))
@@END
@@OLD
	-- 🐒 pet: the monkey picked in the Index (any discovered one, or any shiny ever found), else your best monkey
	local pet = d.pet
	if type(pet) == "table" and (pet.s and d.shinyDisc[pet.t] or (not pet.s and d.discovered[pet.t])) then
		plr:SetAttribute("PetTier", pet.t); plr:SetAttribute("PetShiny", pet.s == true); plr:SetAttribute("PetChosen", true)
	else
		plr:SetAttribute("PetChosen", false)
		for t = NT, 1, -1 do
			if d.counts[t] + d.shiny[t] > 0 then plr:SetAttribute("PetTier", t); plr:SetAttribute("PetShiny", d.shiny[t] > 0); break end
		end
	end
@@NEW
	-- 🐒 pet: the monkey picked in the Index (any discovered one, any shiny / galaxy ever found), else your best monkey.
	-- PetShiny is true for galaxies too (they move like shinies); PetGalaxy switches to the galaxy look.
	local pet = d.pet
	if type(pet) == "table" and (pet.g and d.galaxyDisc[pet.t] or pet.s and d.shinyDisc[pet.t] or (not pet.s and not pet.g and d.discovered[pet.t])) then
		plr:SetAttribute("PetTier", pet.t); plr:SetAttribute("PetShiny", pet.s == true or pet.g == true); plr:SetAttribute("PetGalaxy", pet.g == true)
		plr:SetAttribute("PetChosen", true)
	else
		plr:SetAttribute("PetChosen", false)
		for t = NT, 1, -1 do
			if d.counts[t] + d.shiny[t] + d.galaxy[t] > 0 then
				plr:SetAttribute("PetTier", t); plr:SetAttribute("PetShiny", d.shiny[t] + d.galaxy[t] > 0); plr:SetAttribute("PetGalaxy", d.galaxy[t] > 0); break
			end
		end
	end
@@END
@@OLD
local function nameplate(m, t, shiny)
	local bb = Instance.new("BillboardGui"); bb.Size = UDim2.new(6, 0, 1.7, 0); bb.StudsOffset = Vector3.new(0, m.Fur.Size.Y / 2 + 1.2, 0)
	bb.MaxDistance = 70; bb.LightInfluence = 0; bb.Parent = m.Fur
	local title = shiny and ("✨" .. C.TIERS[t].name .. "✨") or C.TIERS[t].name
	for i, info in {{title, shiny and GOLD or C.TIER_COLORS[t], 0, 0.6}, {(shiny and "SHINY • " or "") .. "Tier " .. t, Color3.new(1, 1, 1), 0.58, 0.42}} do
@@NEW
local function galaxyLook(m) -- 🌌 deep-space tint + twinkling stars + purple glow
	for _, p in m:GetDescendants() do
		if p:IsA("BasePart") and (p.Name == "Fur" or p.Name == "ArmL" or p.Name == "ArmR" or p.Name == "Tail") then p.Color = p.Color:Lerp(C.GALAXY_TINT, 0.7) end
	end
	local e = Instance.new("ParticleEmitter"); e.Texture = "rbxasset://textures/particles/sparkles_main.dds"
	e.Color = ColorSequence.new(Color3.new(1, 1, 1), C.GALAXY_GLOW); e.LightEmission = 1; e.Size = NumberSequence.new(0.35, 0); e.Rate = 10
	e.Lifetime = NumberRange.new(0.6, 1.2); e.Speed = NumberRange.new(0.5, 1.5); e.SpreadAngle = Vector2.new(180, 180); e.Parent = m.Fur
	local l = Instance.new("PointLight"); l.Color = C.GALAXY_GLOW; l.Brightness = 1.5; l.Range = 8; l.Parent = m.Fur
end
local function variantOf(m) return m:GetAttribute("Galaxy") and "galaxy" or m:GetAttribute("Shiny") and "shiny" or false end
local function nameplate(m, t, v) -- v = "galaxy" | "shiny" | false
	local bb = Instance.new("BillboardGui"); bb.Size = UDim2.new(6, 0, 1.7, 0); bb.StudsOffset = Vector3.new(0, m.Fur.Size.Y / 2 + 1.2, 0)
	bb.MaxDistance = 70; bb.LightInfluence = 0; bb.Parent = m.Fur
	local name = C.TIERS[t].name
	local title = v == "galaxy" and ("🌌 Galaxy " .. name) or v and ("✨" .. name .. "✨") or name
	local color = v == "galaxy" and C.GALAXY_GLOW or v and GOLD or C.TIER_COLORS[t]
	for i, info in {{title, color, 0, 0.6}, {(v == "galaxy" and "GALAXY • " or v and "SHINY • " or "") .. "Tier " .. t, Color3.new(1, 1, 1), 0.58, 0.42}} do
@@END
@@OLD
		local t, sh = want[i] and want[i][1], want[i] and want[i][2]
		if cur and (cur:GetAttribute("Tier") ~= t or (cur:GetAttribute("Shiny") or false) ~= sh) then cur:Destroy(); cur = nil end
		if t and not cur then
			local slot = plot.Slots["Slot" .. i]
			local m = Assets.Tiers["T" .. t]:Clone(); m.Name = "M" .. i
			if sh then m:SetAttribute("Shiny", true); shinyLook(m) end
@@NEW
		local t, v = want[i] and want[i][1], want[i] and want[i][2]
		if cur and (cur:GetAttribute("Tier") ~= t or variantOf(cur) ~= v) then cur:Destroy(); cur = nil end
		if t and not cur then
			local slot = plot.Slots["Slot" .. i]
			local m = Assets.Tiers["T" .. t]:Clone(); m.Name = "M" .. i
			if v then m:SetAttribute("Shiny", true) end -- galaxies are shinies too (every shiny move), with their own look
			if v == "galaxy" then m:SetAttribute("Galaxy", true); galaxyLook(m) elseif v then shinyLook(m) end
@@END
@@OLD
			nameplate(m, t, sh)
@@NEW
			nameplate(m, t, v)
@@END
@@OLD
		if d.shiny[t] > 0 and not d.shinyDisc[t] then
			d.shinyDisc[t] = true
			notify(plr, "new", "✨ NEW SHINY: " .. C.TIERS[t].name .. "!")
		end
@@NEW
		if d.shiny[t] > 0 and not d.shinyDisc[t] then
			d.shinyDisc[t] = true
			notify(plr, "new", "✨ NEW SHINY: " .. C.TIERS[t].name .. "!")
		end
		if d.galaxy[t] > 0 and not d.galaxyDisc[t] then
			d.galaxyDisc[t] = true
			notify(plr, "new", "🌌 NEW GALAXY: " .. C.TIERS[t].name .. "!")
		end
@@END
@@OLD
 * (m:GetAttribute("Shiny") and C.SHINY_MULT or 1) * 
@@NEW
 * C.variantMult(variantOf(m)) * 
@@END
@@OLD
		local undo = {d.money, table.clone(d.counts), table.clone(d.shiny), d.boughtAtTier}
@@NEW
		local undo = {d.money, snap(d), d.boughtAtTier}
@@END
@@OLD
				d.money, d.counts, d.shiny, d.boughtAtTier = undo[1], undo[2], undo[3], undo[4]
@@NEW
				d.money, d.boughtAtTier = undo[1], undo[3]; restore(d, undo[2])
@@END
@@OLD
		local p1, p2 = C.promote(d.counts, d.buyTier), C.promote(d.shiny, d.buyTier)
		if p1 or p2 then
@@NEW
		local p1, p2, p3 = C.promote(d.counts, d.buyTier), C.promote(d.shiny, d.buyTier), C.promote(d.galaxy, d.buyTier)
		if p1 or p2 or p3 then
@@END
@@OLD
		C.promote(d.counts, d.buyTier); C.promote(d.shiny, d.buyTier)
		C.merge(d.counts); C.merge(d.shiny)
@@NEW
		for _, k in {"counts", "shiny", "galaxy"} do C.promote(d[k], d.buyTier); C.merge(d[k]) end
@@END
@@OLD
		* C.indexBonus(d.discovered, d.shinyDisc) * (C.eventHas("Money") and 2 or 1)
@@NEW
		* C.indexBonus(d.discovered, d.shinyDisc, d.galaxyDisc) * (C.eventHas("Money") and 2 or 1)
@@END
@@OLD
	fresh.starter, fresh.rshop, fresh.obbyDay, fresh.obbyWins, fresh.pet = d.starter, d.rshop, d.obbyDay, d.obbyWins, d.pet
@@NEW
	fresh.starter, fresh.rshop, fresh.obbyDay, fresh.obbyWins, fresh.pet = d.starter, d.rshop, d.obbyDay, d.obbyWins, d.pet
	fresh.galaxyDisc = d.galaxyDisc -- 🌌 galaxies are lost on rebirth, their discovery stays
@@END
@@OLD
					for tier = 1, NT do if d.counts[tier] + d.shiny[tier] > 0 then best = tier end end
@@NEW
					for tier = 1, NT do if d.counts[tier] + d.shiny[tier] + d.galaxy[tier] > 0 then best = tier end end
@@END
@@OLD
	local undo = table.clone(d.counts)
	d.counts[t] += 1
	if not fit(d) then -- no room even after merging: give what the monkey costs instead
		d.counts = undo
@@NEW
	local undo = snap(d)
	d.counts[t] += 1
	if not fit(d) then -- no room even after merging: give what the monkey costs instead
		restore(d, undo)
@@END
@@OLD
					local gain = C.value(w[1]) * (w[2] and C.SHINY_MULT or 1) * (L.mult - C.slotMult(lv)) / L.cost
@@NEW
					local gain = C.value(w[1]) * C.variantMult(w[2]) * (L.mult - C.slotMult(lv)) / L.cost
@@END
```

(The throw block's OLD/NEW have a leading and trailing space on purpose: they replace the middle of the long `local value = ...` line.)

Apply (dry run → Studio `TARGET = game.ServerScriptService.GameServer`, `PATCH = srv_galaxy.patch` → backup write).

- [ ] **Step 4: Run both checks** (`start_stop_play(true)` → Server check → Client check) → **expect `SERVER PASS`, `CLIENT PASS`**. `get_console_output`: no errors. `start_stop_play(false)`.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Server: 🌌 galaxy lists (d.galaxy/galaxyDisc), slots/fit/merge/promote/production/rebirth/pet/nameplate/look handle 3 lists (snap/restore undo helpers).`

---

### Task 3: The Galaxy Machine (plaza, west of the fountain)

**Files:**
- Create (Studio, Edit): `workspace.Map.GalaxyMachine` (parts only; lives in the place, not in Code Backup)
- Test: Edit check + screenshot

**Interfaces:**
- Produces: `workspace.Map.GalaxyMachine` with children `Base`, `BaseRim`, `Stand`, `FusePad` (pad the player steps on; server distance check uses `FusePad.Position`), `Portal` (cylinder, axis X; the client spins it), `Core` (invisible center of the portal: emitters, light, sign billboard; animation center), `RingSeg` ×20.

- [ ] **Step 1: Write the check** (Edit):

```lua
local m = workspace.Map:FindFirstChild("GalaxyMachine"); assert(m, "no machine")
for _, n in {"Base", "FusePad", "Core", "Portal", "Stand"} do assert(m:FindFirstChild(n), "missing " .. n) end
local parts = 0
for _, d in m:GetDescendants() do if d:IsA("BasePart") then parts += 1; assert(d.Anchored, d.Name .. " not anchored") end end
assert(parts <= 40, "too many parts: " .. parts)
assert(m.FusePad:GetAttribute("PadType") == nil, "FusePad must not be a plot pad")
assert((m.FusePad.Position - Vector3.new(-39.5, 1.8, 0)).Magnitude < 1, "pad position " .. tostring(m.FusePad.Position))
return "PASS (" .. parts .. " parts)"
```

- [ ] **Step 2: Run, expect FAIL** `no machine`.
- [ ] **Step 3: Build** (Edit). Ground there is y = 0.4 (Hub); spawn is mirrored at x = +36.

```lua
local old = workspace.Map:FindFirstChild("GalaxyMachine"); if old then old:Destroy() end
local M = Instance.new("Model"); M.Name = "GalaxyMachine"; M.ModelStreamingMode = Enum.ModelStreamingMode.Persistent
local GLOW, DEEP, DARK = Color3.fromRGB(175, 120, 255), Color3.fromRGB(70, 40, 140), Color3.fromRGB(45, 30, 80)
local X, G, R = -44, 0.4, 6.5 -- base center x, ground y, ring radius
local CY = G + 1.2 + 1.5 + 0.7 + R -- ring center height (base, stand, half a segment, radius)
local function part(name, size, cf, color, mat, shape)
	local p = Instance.new("Part"); p.Name = name; p.Size = size; p.CFrame = cf; p.Color = color
	p.Material = mat or Enum.Material.SmoothPlastic; p.Anchored = true
	p.TopSurface = Enum.SurfaceType.Smooth; p.BottomSurface = Enum.SurfaceType.Smooth
	if shape then p.Shape = shape end
	p.Parent = M; return p
end
local up = CFrame.Angles(0, 0, math.rad(90)) -- cylinder axis X -> Y
part("Base", Vector3.new(1.2, 18, 18), CFrame.new(X, G + 0.6, 0) * up, DARK, nil, Enum.PartType.Cylinder)
part("BaseRim", Vector3.new(0.6, 19, 19), CFrame.new(X, G + 0.3, 0) * up, GLOW, Enum.Material.Neon, Enum.PartType.Cylinder).CanCollide = false
part("Stand", Vector3.new(3, 1.5, 4), CFrame.new(X - 3, G + 1.2 + 0.75, 0), DEEP)
for i = 0, 19 do -- the ring stands upright, facing the fountain (+X)
	local a = i / 20 * math.pi * 2
	local pos = Vector3.new(X - 3, CY + R * math.sin(a), R * math.cos(a))
	local tangent = Vector3.new(0, math.cos(a), -math.sin(a))
	part("RingSeg", Vector3.new(1.4, 2.2, 1.4), CFrame.fromMatrix(pos, Vector3.xAxis, tangent), i % 2 == 0 and GLOW or DEEP,
		i % 2 == 0 and Enum.Material.Neon or Enum.Material.SmoothPlastic)
end
local portal = part("Portal", Vector3.new(0.3, 12.4, 12.4), CFrame.new(X - 3, CY, 0), Color3.fromRGB(120, 60, 255), Enum.Material.ForceField, Enum.PartType.Cylinder)
portal.CanCollide = false; portal.CastShadow = false
local core = part("Core", Vector3.one, CFrame.new(X - 2.4, CY, 0), GLOW)
core.Transparency = 1; core.CanCollide = false; core.CanQuery = false; core.CanTouch = false
local e = Instance.new("ParticleEmitter"); e.Texture = "rbxasset://textures/particles/sparkles_main.dds"; e.LightEmission = 1
e.Color = ColorSequence.new(Color3.new(1, 1, 1), GLOW); e.Size = NumberSequence.new(0.6, 0); e.Rate = 20
e.Lifetime = NumberRange.new(1, 2); e.Speed = NumberRange.new(2, 4); e.SpreadAngle = Vector2.new(180, 180); e.Parent = core
local l = Instance.new("PointLight"); l.Color = GLOW; l.Brightness = 2; l.Range = 18; l.Parent = core
local bb = Instance.new("BillboardGui"); bb.Size = UDim2.new(16, 0, 3.4, 0); bb.StudsOffset = Vector3.new(0, R + 3.2, 0); bb.MaxDistance = 150
bb.LightInfluence = 0; bb.Parent = core
for _, info in {{"🌌 GALAXY MACHINE", GLOW, 0, 0.6}, {"3 ✨ Shinies → 1 🌌 Galaxy", Color3.new(1, 1, 1), 0.6, 0.4}} do
	local t = Instance.new("TextLabel"); t.BackgroundTransparency = 1; t.Font = Enum.Font.FredokaOne; t.TextScaled = true
	t.Text, t.TextColor3 = info[1], info[2]; t.Position = UDim2.fromScale(0, info[3]); t.Size = UDim2.fromScale(1, info[4])
	local s = Instance.new("UIStroke"); s.Thickness = 3; s.Parent = t; t.Parent = bb
end
local pad = workspace.Plots.Plot1.Pads.Merge:Clone() -- same look as the plot pads (billboard + studs)
pad.Name = "FusePad"; pad:SetAttribute("PadType", nil); pad.Color = Color3.fromRGB(120, 70, 220)
pad.CFrame = CFrame.new(X + 4.5, G + 1.2 + pad.Size.Y / 2, 0)
pad.Gui.Title.Text = "Fuse!"; pad.Gui.Sub.Text = "3 ✨ = 1 🌌"; pad.Parent = M
M.PrimaryPart = M.Base
M.Parent = workspace.Map
return "built"
```

- [ ] **Step 4: Run the check → `PASS (26 parts)`.** Screenshot: `screen_capture` camera `[-16, 14, 18]` looking at `[-44, 6, 0]`; also from above `[-44, 60, 1]` → `[-44, 0, 0]` (must not overlap the fountain rim at x = -16 or the leaderboards at z ≈ +26). If the ring reads too small or too big next to the fountain statue, change `R` (5.5-8) and rebuild. Send the screenshot to the user.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Map.GalaxyMachine built west of the fountain (x≈-44): base + neon ring portal + FusePad (26 parts).` Code Map: add `Map.GalaxyMachine` (FusePad, Core, Portal).

---

### Task 4: Server remotes: Fuse, FuseFx, Pet variant, Owner Panel spawn variant

**Files:**
- Modify: `GameServer` / `Code Backup/GameServer.lua` (Pet remote ~960-970, before the Obby chest ~972, `ACTIONS.spawn` ~1259, `handleAdmin` ~1274, `Admin.OnServerInvoke` ~1313)
- Test: Server setup + Client check (Play)

**Interfaces:**
- Consumes: Task 2 (`snap`, `restore`, `fit`, `discover`, `renderMonkeys`, `sync`, `d.galaxy`, `d.galaxyDisc`), Task 3 (`Map.GalaxyMachine.FusePad`).
- Produces: `Remotes.Fuse: RemoteFunction (tier: number) -> (ok: boolean, msg: string)`; `Remotes.FuseFx: RemoteEvent` fired to all clients with `(player: Player, tier: number)`; `Remotes.Pet (tier|nil, variant: nil|"shiny"|"galaxy")` (old `true` still means shiny); `Remotes.Admin("spawn", target, tier, count, variant: nil|"shiny"|"galaxy")`; save `d.pet = {t, s, g}`.

- [ ] **Step 1: Write the checks.** Server setup (Server, during Play):

```lua
local SS, plr = game.ServerStorage, game.Players:GetPlayers()[1]
while not plr:GetAttribute("Counts") do task.wait(0.2) end
local NT = #require(game.ReplicatedStorage.Shared.Config).TIERS
local function list(t) local a = table.create(NT, 0); for k, v in t do a[k] = v end; return a end
SS.DevGive:Invoke(plr, 0) -- noSave
SS.DevSet:Invoke(plr, "buyTier", 7)
SS.DevSet:Invoke(plr, "galaxy", list({})); SS.DevSet:Invoke(plr, "shiny", list({[7] = 3})); SS.DevSet:Invoke(plr, "counts", list({[44] = 37})) -- 40/40
return "setup ok"
```

Client check:

```lua
local RS, HS = game.ReplicatedStorage, game:GetService("HttpService")
local plr = game.Players.LocalPlayer
local Fuse = RS.Remotes:WaitForChild("Fuse", 5); assert(Fuse, "no Fuse remote")
local pad = workspace.Map.GalaxyMachine.FusePad
-- Review Focus 3: far away / bad input
local ok, msg = Fuse:InvokeServer(7); assert(not ok and msg:find("Walk"), "far: " .. tostring(msg))
plr.Character:PivotTo(pad.CFrame + Vector3.new(0, 4, 0)); task.wait(0.5)
for _, bad in {2.5, "x", 0, 999, 0 / 0} do assert(not Fuse:InvokeServer(bad), "bad input accepted: " .. tostring(bad)) end
-- Review Focus 2: fuse on a full plot
local fxSeen = false
local con = RS.Remotes.FuseFx.OnClientEvent:Connect(function(who, t) fxSeen = who == plr and t == 7 end)
ok, msg = Fuse:InvokeServer(7); assert(ok, "fuse: " .. tostring(msg))
task.wait(0.6); con:Disconnect()
assert(fxSeen, "FuseFx not received")
local sh, gal = HS:JSONDecode(plr:GetAttribute("Shiny")), HS:JSONDecode(plr:GetAttribute("Galaxy"))
assert(sh[7] == 0 and gal[7] == 1, "counts after fuse")
assert(not Fuse:InvokeServer(7), "fused without 3 shinies")
-- Review Focus 5: plot models follow the fuse
local plot; for _, p in workspace.Plots:GetChildren() do if p:GetAttribute("OwnerId") == plr.UserId then plot = p end end
local g, s = 0, 0
for _, m in plot.Monkeys:GetChildren() do if m:GetAttribute("Galaxy") then g += 1 elseif m:GetAttribute("Shiny") then s += 1 end end
assert(g == 1 and s == 0, ("models after fuse g%d s%d"):format(g, s))
-- pets
assert(not RS.Remotes.Pet:InvokeServer(8, "galaxy"), "galaxy pet without discovery")
ok, msg = RS.Remotes.Pet:InvokeServer(7, "galaxy"); assert(ok, msg)
task.wait(0.2); assert(plr:GetAttribute("PetGalaxy") == true and plr:GetAttribute("PetTier") == 7, "pet attrs")
-- admin spawn with a variant; an overfull spawn changes nothing
ok, msg = RS.Remotes.Admin:InvokeServer("spawn", plr, 3, 1, "galaxy"); assert(ok, msg)
assert(not RS.Remotes.Admin:InvokeServer("spawn", plr, 44, 5, "galaxy"), "overfull spawn accepted")
gal = HS:JSONDecode(plr:GetAttribute("Galaxy")); assert(gal[3] == 1 and gal[44] == 0, "spawn result")
return "CLIENT PASS (now run the rebirth part)"
```

Rebirth part (Review Focus 4): Server `game.ServerStorage.DevGive:Invoke(game.Players:GetPlayers()[1], 1e60)`, then Client:

```lua
local plr = game.Players.LocalPlayer
local ok, msg = game.ReplicatedStorage.Remotes.Rebirth:InvokeServer(); assert(ok, msg)
task.wait(0.3)
assert(plr:GetAttribute("PetChosen") == true and plr:GetAttribute("PetGalaxy") == true and plr:GetAttribute("PetTier") == 7, "galaxy pet survives rebirth")
return "REBIRTH PASS"
```

- [ ] **Step 2: Run** (Play → setup → Client check) → **expect FAIL** `no Fuse remote`. Stop Play.
- [ ] **Step 3: Patch** `srv_fuse.patch` (target GameServer):

```
@@OLD
-- 🐒 pick your pet in the Index: (tier, shiny) or nil = back to "best monkey"
remote("Pet", function(plr, t, shiny)
	local d = data[plr]; if not d then return false, "Loading..." end
	if t == nil then d.pet = nil; sync(plr); return true, "🐒 Your pet is your best monkey again" end
	if type(t) ~= "number" or not C.TIERS[t] then return false, "Unknown monkey" end
	shiny = shiny == true
	if not (shiny and d.shinyDisc[t] or (not shiny and d.discovered[t])) then return false, shiny and "Find a shiny of this monkey first! ✨" or "Discover this monkey first!" end
	d.pet = {t = t, s = shiny}
	sync(plr)
	return true, "🐾 " .. (shiny and "✨Shiny " or "") .. C.TIERS[t].name .. " is now your pet!"
end)
@@NEW
-- 🐒 pick your pet in the Index: (tier, variant "shiny" | "galaxy" | nil) or nil = back to "best monkey"
remote("Pet", function(plr, t, v)
	local d = data[plr]; if not d then return false, "Loading..." end
	if t == nil then d.pet = nil; sync(plr); return true, "🐒 Your pet is your best monkey again" end
	if type(t) ~= "number" or not C.TIERS[t] then return false, "Unknown monkey" end
	if v == true then v = "shiny" end -- older clients sent a bool
	if v ~= "shiny" and v ~= "galaxy" then v = nil end
	local disc = v == "galaxy" and d.galaxyDisc or v == "shiny" and d.shinyDisc or d.discovered
	if not disc[t] then
		return false, v == "galaxy" and "Fuse a Galaxy of this monkey first! 🌌" or v and "Find a shiny of this monkey first! ✨" or "Discover this monkey first!"
	end
	d.pet = {t = t, s = v == "shiny", g = v == "galaxy"}
	sync(plr)
	return true, "🐾 " .. (v == "galaxy" and "🌌Galaxy " or v and "✨Shiny " or "") .. C.TIERS[t].name .. " is now your pet!"
end)

-- 🌌 Galaxy Machine (plaza, west of the fountain): FUSE_COUNT Shinies of one monkey -> 1 Galaxy of it. Only next to the machine.
local FuseFx = Instance.new("RemoteEvent"); FuseFx.Name = "FuseFx"; FuseFx.Parent = RS.Remotes -- (player, tier): everyone plays the animation
remote("Fuse", function(plr, t)
	local d = data[plr]; if not d then return false, "Loading..." end
	if type(t) ~= "number" or not C.TIERS[t] then return false, "Unknown monkey" end
	local machine = workspace.Map:FindFirstChild("GalaxyMachine")
	local pad = machine and machine:FindFirstChild("FusePad")
	local hrp = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
	if not (pad and hrp and (hrp.Position - pad.Position).Magnitude < 20) then return false, "Walk to the Galaxy Machine first! 🌌" end
	if d.shiny[t] < C.FUSE_COUNT then return false, "Need " .. C.FUSE_COUNT .. " Shiny " .. C.TIERS[t].name .. "s to fuse! ✨" end
	d.shiny[t] -= C.FUSE_COUNT; d.galaxy[t] += 1 -- 3 slots -> 1: always fits
	discover(plr); renderMonkeys(plr, true); sync(plr)
	pcall(Analytics.LogCustomEvent, Analytics, plr, "GalaxyFused", t)
	FuseFx:FireAllClients(plr, t)
	for _, o in Players:GetPlayers() do if o ~= plr then notify(o, "info", "🌌 " .. plr.DisplayName .. " fused a Galaxy " .. C.TIERS[t].name .. "!") end end
	return true, "🌌 GALAXY " .. C.TIERS[t].name .. "! (x" .. C.GALAXY_MULT .. " bananas)"
end)
@@END
@@OLD
function ACTIONS.spawn(admin, target, tier, count)
	tier = num(tier, 1, #C.TIERS); count = num(count, 1, 40)
	if not (tier and count) then return false, "Invalid monkey or amount" end
	if not plotOf[target] then return false, target.Name .. " has no plot" end
	local d = data[target]
	local undo = table.clone(d.counts)
	d.counts[tier] += math.floor(count)
	if not fit(d) then
		d.counts = undo
		return false, target.Name .. "'s plot is full (" .. C.SLOTS .. "/" .. C.SLOTS .. ") and those monkeys can't merge. Spawn fewer."
	end
	discover(target); renderMonkeys(target, true); sync(target)
	return true, "Spawned " .. math.floor(count) .. "× " .. C.TIERS[tier].name .. " for " .. target.Name
end
@@NEW
function ACTIONS.spawn(admin, target, tier, count, variant) -- variant: nil | "shiny" | "galaxy"
	tier = num(tier, 1, #C.TIERS); count = num(count, 1, 40)
	if not (tier and count) then return false, "Invalid monkey or amount" end
	tier = math.floor(tier)
	if not plotOf[target] then return false, target.Name .. " has no plot" end
	local d = data[target]
	local list = variant == "galaxy" and d.galaxy or variant == "shiny" and d.shiny or d.counts
	local undo = snap(d)
	list[tier] += math.floor(count)
	if not fit(d) then
		restore(d, undo)
		return false, target.Name .. "'s plot is full (" .. C.SLOTS .. "/" .. C.SLOTS .. ") and those monkeys can't merge. Spawn fewer."
	end
	discover(target); renderMonkeys(target, true); sync(target)
	local kind = variant == "galaxy" and "🌌 Galaxy " or variant == "shiny" and "✨ Shiny " or ""
	return true, "Spawned " .. math.floor(count) .. "× " .. kind .. C.TIERS[tier].name .. " for " .. target.Name
end
@@END
@@OLD
local function handleAdmin(admin, action, a, b, c)
@@NEW
local function handleAdmin(admin, action, a, b, c, e)
@@END
@@OLD
		result = {fn(admin, target, b, c)}
@@NEW
		result = {fn(admin, target, b, c, e)}
@@END
@@OLD
RS.Remotes.Admin.OnServerInvoke = function(admin, action, a, b, c)
@@NEW
RS.Remotes.Admin.OnServerInvoke = function(admin, action, a, b, c, e)
@@END
@@OLD
	local ok, msg = handleAdmin(admin, action, a, b, c)
@@NEW
	local ok, msg = handleAdmin(admin, action, a, b, c, e)
@@END
```

Apply (dry run → Studio GameServer → backup write).

- [ ] **Step 4: Run** setup → Client check → rebirth part → **expect `CLIENT PASS`, `REBIRTH PASS`**; console clean. Stop Play.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Server: Remotes.Fuse (3 Shinies -> 1 Galaxy, < 20 studs from FusePad), FuseFx event + server shout, Pet remote takes a variant, Owner/Friend Panel spawn takes a variant (shiny/galaxy).` Code Map: remotes `Fuse`, `FuseFx`, Admin spawn 5th arg, `d.pet.g`.

---

### Task 5: Client: Galaxy Machine panel, portal spin, fuse animation

**Files:**
- Modify: `StarterPlayer.StarterPlayerScripts.Client` / `Code Backup/Client.lua` (insert after `task.spawn(rshopSystem)` ~2849)
- Test: Server setup + Client check + screenshot (Play)

**Interfaces:**
- Consumes: Task 3 (`GalaxyMachine.FusePad`, `.Core`, `.Portal`), Task 4 (`Remotes.Fuse`, `Remotes.FuseFx`), client helpers `panel`, `label`, `viewport`, `bigButton`, `juice`, `toggle`, `corner`, `stroke`, `pop`, `sfx`, `burst`, `fx` (workspace.FX folder), `rgb`.
- Produces: a HUD panel titled `"🌌 Galaxy Machine"` (cards with a `"FUSE 🌌"` TextButton per tier with ≥ 3 shinies); no new top-level locals.

- [ ] **Step 1: Write the checks.** Server setup: same as Task 4 setup but `list({[9] = 3})` for shiny and `list({[44] = 10})` for counts. Client check:

```lua
local plr = game.Players.LocalPlayer
local hud = plr.PlayerGui.HUD
local title; for _, d in hud:GetDescendants() do if d:IsA("TextLabel") and d.Text == "🌌 Galaxy Machine" then title = d end end
assert(title, "no machine panel")
local panelF = title.Parent.Parent
plr.Character:PivotTo(workspace.Map.GalaxyMachine.FusePad.CFrame + Vector3.new(0, 3, 0)); task.wait(0.6)
assert(panelF.Visible, "panel did not open on the pad")
local fuseBtn; for _, d in panelF:GetDescendants() do if d:IsA("TextButton") and d.Text == "FUSE 🌌" then fuseBtn = d end end
assert(fuseBtn, "no FUSE card for 3 Shiny T9")
local function ghosts() local n = 0; for _, c in workspace.FX:GetChildren() do if c.Name == "FuseGhost" then n += 1 end end; return n end
assert(game.ReplicatedStorage.Remotes.Fuse:InvokeServer(9))
task.wait(0.4)
assert(ghosts() == 3, "fuse animation ghosts: " .. ghosts())
task.wait(3.2)
assert(ghosts() == 0, "ghosts not cleaned up")
plr.Character:PivotTo(plr.Character:GetPivot() + Vector3.new(60, 0, 0)); task.wait(0.4)
assert(not panelF.Visible, "panel should close when walking away")
return "PASS"
```

- [ ] **Step 2: Run** (Play → setup → check) → **expect FAIL** `no machine panel`. Stop Play.
- [ ] **Step 3: Patch** `cl_machine.patch` (target Client):

```
@@OLD
task.spawn(rshopSystem)
@@NEW
task.spawn(rshopSystem)

-- ===== 🌌 Galaxy Machine (plaza, west of the fountain): step on its pad → fuse 3 Shinies of a monkey into 1 Galaxy =====
task.spawn(function()
	local machine = workspace:WaitForChild("Map"):WaitForChild("GalaxyMachine")
	local pad, core, portal = machine:WaitForChild("FusePad"), machine:WaitForChild("Core"), machine:WaitForChild("Portal")
	local f, body = panel("🌌 Galaxy Machine", rgb(110, 60, 210))
	label(body, UDim2.fromScale(0, 0), UDim2.fromScale(1, 0.12), "3 ✨ Shinies of the same monkey → 1 🌌 Galaxy (x" .. C.GALAXY_MULT .. " bananas)!", rgb(220, 200, 255), nil, 2).ZIndex = 6
	local list = Instance.new("ScrollingFrame"); list.Position = UDim2.fromScale(0, 0.15); list.Size = UDim2.fromScale(1, 0.85)
	list.BackgroundTransparency = 1; list.ScrollBarThickness = 8; list.AutomaticCanvasSize = Enum.AutomaticSize.Y; list.CanvasSize = UDim2.new()
	list.ZIndex = 5; list.Parent = body
	local gl = Instance.new("UIGridLayout"); gl.CellSize = UDim2.fromScale(0.235, 0.62); gl.CellPadding = UDim2.fromScale(0.015, 0.03)
	gl.SortOrder = Enum.SortOrder.LayoutOrder; gl.Parent = list
	local empty = label(body, UDim2.fromScale(0.1, 0.45), UDim2.fromScale(0.8, 0.14), "Get 3 Shinies of the same monkey ✨", rgb(255, 225, 120), nil, 3)
	empty.ZIndex = 6
	local busy = false
	local function rebuild()
		for _, c in list:GetChildren() do if c:IsA("GuiObject") then c:Destroy() end end
		local sh = HttpService:JSONDecode(plr:GetAttribute("Shiny") or "[]")
		local any = false
		for t = #C.TIERS, 1, -1 do
			local n = sh[t] or 0
			if n >= C.FUSE_COUNT then
				any = true
				local card = Instance.new("Frame"); card.BackgroundColor3 = rgb(58, 50, 90); card.LayoutOrder = -t; card.ZIndex = 5
				corner(card, 12); stroke(card, 3); card.Parent = list
				local vf = viewport(card, Assets.Tiers["T" .. t], UDim2.fromScale(0.05, 0.02), UDim2.fromScale(0.9, 0.5), 25)
				vf.ZIndex = 6; vf.ImageColor3 = rgb(255, 215, 90)
				label(card, UDim2.fromScale(0.04, 0.52), UDim2.fromScale(0.92, 0.16), "✨" .. C.TIERS[t].name .. " ×" .. n, rgb(255, 215, 90), nil, 2).ZIndex = 7
				local b = bigButton(card, UDim2.fromScale(0.08, 0.72), UDim2.fromScale(0.84, 0.24), "FUSE 🌌", rgb(130, 70, 230)); juice(b)
				b.Activated:Connect(function()
					if busy then return end
					busy = true
					local ok, msg = Remotes:WaitForChild("Fuse"):InvokeServer(t)
					pop(ok and "new" or "error", msg); sfx(ok and "bling" or "error", 0.6)
					busy = false
				end)
			end
		end
		empty.Visible = not any
	end
	plr:GetAttributeChangedSignal("Shiny"):Connect(function() if f.Visible then rebuild() end end)
	local onIt = false
	RunService.Heartbeat:Connect(function()
		local hrp = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
		if not hrp then return end
		local p = pad.CFrame:PointToObjectSpace(hrp.Position)
		local now = math.abs(p.X) < pad.Size.X / 2 + 1 and math.abs(p.Z) < pad.Size.Z / 2 + 1 and p.Y > -1 and p.Y < 6
		if now and not onIt then rebuild(); if not f.Visible then toggle(f) end end
		if f.Visible and (hrp.Position - pad.Position).Magnitude > 30 then f.Visible = false end -- walked away
		onIt = now
	end)
	local base = portal.CFrame -- the portal spins (client-side)
	RunService.RenderStepped:Connect(function() portal.CFrame = base * CFrame.Angles(os.clock() * 1.5, 0, 0) end)
	-- someone fused: 3 golden monkeys spiral into the portal, a Galaxy pops out (everyone nearby sees it; client-only clones)
	local function ghost(t, color, k)
		local m = Assets.Tiers["T" .. t]:Clone(); m.Name = "FuseGhost"
		for _, d in m:GetDescendants() do
			if d:IsA("BasePart") then
				d.Anchored = true; d.CanCollide = false; d.CanQuery = false; d.CanTouch = false; d.CastShadow = false
				if d.Name == "Fur" or d.Name == "ArmL" or d.Name == "ArmR" or d.Name == "Tail" then d.Color = d.Color:Lerp(color, k) end
			elseif d:IsA("Light") then d:Destroy() end
		end
		m:ScaleTo(m:GetScale() * 2.4 / m:GetExtentsSize().Y)
		m.Parent = fx
		return m
	end
	Remotes:WaitForChild("FuseFx").OnClientEvent:Connect(function(who, t)
		local center = core.Position
		if (center - workspace.CurrentCamera.CFrame.Position).Magnitude > 250 then return end -- too far away to see
		local trio = {}
		for i = 1, 3 do trio[i] = ghost(t, rgb(255, 205, 60), 0.55) end
		local t0 = os.clock()
		while os.clock() - t0 < 1.6 do -- spiral in the ring's plane, shrinking into the center
			local a = (os.clock() - t0) / 1.6
			for i, m in trio do
				local ang = a * 9 + i * 2.094
				local r = 7 * (1 - a)
				m:PivotTo(CFrame.new(center + Vector3.new(2 * (1 - a), math.sin(ang) * r, math.cos(ang) * r)) * CFrame.Angles(0, math.pi / 2, ang))
			end
			RunService.RenderStepped:Wait()
		end
		for _, m in trio do m:Destroy() end
		burst(center, C.GALAXY_GLOW, true)
		if who == plr then sfx("bling", 0.8) end
		local g = ghost(t, C.GALAXY_TINT, 0.7)
		local t1 = os.clock()
		while os.clock() - t1 < 1.4 do -- the Galaxy jumps out toward the fountain, spinning
			local a = (os.clock() - t1) / 1.4
			g:PivotTo(CFrame.new(center + Vector3.new(7 * a, 3 * math.sin(a * math.pi) - 4 * a, 0)) * CFrame.Angles(0, a * 8, 0))
			RunService.RenderStepped:Wait()
		end
		burst(g:GetPivot().Position, C.GALAXY_GLOW, false); g:Destroy()
	end)
end)
@@END
```

Apply (dry run → Studio `TARGET = game.StarterPlayer.StarterPlayerScripts.Client` → backup write).

- [ ] **Step 4: Run** (Play → setup → check) → **expect `PASS`**. Then a visual pass: setup again with 3 Shiny T30, tell the user "the golden monkeys in this animation are client-only effects", stand next to the pad, `Fuse:InvokeServer(30)` and `screen_capture` at ~0.8 s and ~2 s (camera `[-24, 12, 14]` → `[-46, 9, 0]`). If the spiral clips through the ring or the galaxy lands inside the base, adjust the two offsets (`2 * (1 - a)`, `7 * a`) and re-run. Send the best frame to the user. Console clean. Stop Play.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Client: Galaxy Machine panel (step on FusePad), spinning portal, fuse animation (client-only ghosts + bursts) for everyone nearby.` Code Map: client section "🌌 Galaxy Machine".

---

### Task 6: Client: Index pages, pet + ring looks, HUD count, Owner Panel variant, What's New

**Files:**
- Modify: `Client` / `Code Backup/Client.lua` (Index ~164-223, `refresh` ~321, roam `roamInit` ~668 + `ringStyle` ~624, pets ~2953-2994, Owner Panel spawn ~3394, `NEWS` ~3449)
- Test: Server setup + Client checks + 2 UI clicks (Play)

**Interfaces:**
- Consumes: Task 1 (`C.variantMult`, `C.GALAXY_*`, `C.indexBonus` 5th return, `C.INDEX_REWARDS.galaxy`), Task 2 (attrs `Galaxy`, `GalaxyDisc`, `PetGalaxy`, model attr `Galaxy`), Task 4 (`Pet` variant, Admin spawn variant).
- Produces: Index panel named `IndexPanel` with `Body.IdxStrip.IdxToggle` (for UI tests); `indexMode` cycles `"normal" → "shiny" → "galaxy"`.

- [ ] **Step 1: Write the checks.** Server setup (Play): `DevGive(plr, 0)`, `DevSet` counts `list({[10] = 2})`, shiny `list({})`, galaxy `list({[12] = 1, [6] = 1})`, then `Remotes.Pet` can't be called from the server, so the Client check sets it. Client check A:

```lua
local plr = game.Players.LocalPlayer
local hud = plr.PlayerGui.HUD
local C = require(game.ReplicatedStorage.Shared.Config)
local idx = hud:FindFirstChild("IndexPanel"); assert(idx, "IndexPanel not named")
local tog = idx.Body.IdxStrip.IdxToggle
assert(tog.Text == "✨ Shiny Index", "toggle text " .. tog.Text)
-- HUD monkey count includes galaxies (2 normal + 2 galaxy)
local found = false
for _, d in hud:GetDescendants() do if d:IsA("TextLabel") and d.Text == "Monkeys: 4/" .. C.SLOTS then found = true end end
assert(found, "HUD count should be 4")
-- roaming ring of a galaxy is purple
local purple = 0
for _, r in workspace.FX:GetChildren() do
	if r.Name == "RoamRing" then for _, s in r:GetDescendants() do if s:IsA("UIStroke") and s.Color == C.GALAXY_GLOW then purple += 1 end end end
end
assert(purple >= 2, "galaxy rings: " .. purple)
-- galaxy pet look
assert(game.ReplicatedStorage.Remotes.Pet:InvokeServer(12, "galaxy"))
task.wait(0.5)
local pet = workspace.Pets:FindFirstChild("Pet_" .. plr.Name); assert(pet, "no pet")
assert(pet.Fur.GoldTrail.Color.Keypoints[1].Value == C.GALAXY_GLOW, "galaxy trail color")
-- owner panel variant button
local vb = false
for _, d in hud:GetDescendants() do if d:IsA("TextButton") and d.Text == "🐒 Normal" then vb = true end end
assert(vb, "owner panel variant button")
idx.Visible = true -- open the Index for the click test
return "A PASS"
```

Then click the toggle twice: `user_mouse_input` with `instance_path = "LocalPlayer.PlayerGui.HUD.IndexPanel.Body.IdxStrip.IdxToggle"` (left click, twice, ~0.3 s apart). Client check B:

```lua
local idx = game.Players.LocalPlayer.PlayerGui.HUD.IndexPanel
assert(idx.Body.IdxStrip.IdxToggle.Text == "🐒 Normal Index", "on the Galaxy page the button offers Normal")
local n = 0
for _, d in idx:GetDescendants() do if d:IsA("TextLabel") and d.Text:sub(1, 4) == "🌌" and d.Text ~= "🌌" then n += 1 end end
assert(n >= 2, "Galaxy page should show 2 found galaxies, got " .. n)
return "B PASS"
```

- [ ] **Step 2: Run** (Play → setup → check A) → **expect FAIL** `IndexPanel not named`. Stop Play.
- [ ] **Step 3: Patch** `cl_galaxy_ui.patch` (target Client):

```
@@OLD
local indexF, indexBody = panel("Index", rgb(255, 150, 30))
local indexShiny = false
local idxStrip = Instance.new("Frame"); idxStrip.Size = UDim2.fromScale(1, 0.1); idxStrip.BackgroundColor3 = rgb(30, 32, 44); idxStrip.ZIndex = 5
@@NEW
local indexF, indexBody = panel("Index", rgb(255, 150, 30))
indexF.Name, indexBody.Name = "IndexPanel", "Body" -- (names = stable paths for UI tests)
local indexMode = "normal" -- which Index page: "normal" | "shiny" | "galaxy" (the button cycles)
local IDX = { -- per page: discovery attribute, name emoji, card tint, next page, button text + color, "not found" message
	normal = {disc = "Discovered", emoji = "", tint = Color3.new(1, 1, 1), nxt = "shiny", btn = "🐒 Normal Index", color = rgb(90, 180, 90), need = "Discover this monkey first!"},
	shiny = {disc = "ShinyDisc", emoji = "✨", tint = rgb(255, 215, 90), nxt = "galaxy", btn = "✨ Shiny Index", color = rgb(255, 190, 40), need = "Find a shiny of this monkey first! ✨"},
	galaxy = {disc = "GalaxyDisc", emoji = "🌌", tint = rgb(190, 150, 255), nxt = "normal", btn = "🌌 Galaxy Index", color = rgb(130, 70, 230), need = "Fuse a Galaxy of this monkey first! 🌌"},
}
local idxStrip = Instance.new("Frame"); idxStrip.Size = UDim2.fromScale(1, 0.1); idxStrip.BackgroundColor3 = rgb(30, 32, 44); idxStrip.ZIndex = 5
idxStrip.Name = "IdxStrip"
@@END
@@OLD
idxToggle.TextColor3 = Color3.new(1, 1, 1); idxToggle.AutoButtonColor = false; idxToggle.ZIndex = 6; corner(idxToggle, 8)
@@NEW
idxToggle.TextColor3 = Color3.new(1, 1, 1); idxToggle.AutoButtonColor = false; idxToggle.ZIndex = 6; corner(idxToggle, 8); idxToggle.Name = "IdxToggle"
@@END
@@OLD
local function pickPet(t)
	local set = HttpService:JSONDecode(plr:GetAttribute(indexShiny and "ShinyDisc" or "Discovered") or "[]")
	if set[t] ~= true then pop("error", indexShiny and "Find a shiny of this monkey first! ✨" or "Discover this monkey first!"); sfx("error", 0.5); return end
	local same = plr:GetAttribute("PetChosen") and plr:GetAttribute("PetTier") == t and (plr:GetAttribute("PetShiny") == true) == indexShiny
	local ok, msg = Remotes:WaitForChild("Pet"):InvokeServer(if same then nil else t, indexShiny)
@@NEW
local function pickPet(t)
	local P = IDX[indexMode]
	local set = HttpService:JSONDecode(plr:GetAttribute(P.disc) or "[]")
	if set[t] ~= true then pop("error", P.need); sfx("error", 0.5); return end
	local petMode = plr:GetAttribute("PetGalaxy") and "galaxy" or plr:GetAttribute("PetShiny") and "shiny" or "normal"
	local same = plr:GetAttribute("PetChosen") and plr:GetAttribute("PetTier") == t and petMode == indexMode
	local ok, msg = Remotes:WaitForChild("Pet"):InvokeServer(if same then nil else t, indexMode ~= "normal" and indexMode or nil)
@@END
@@OLD
local function refreshIndex()
	local disc = HttpService:JSONDecode(plr:GetAttribute("Discovered") or "[]")
	local sdisc = HttpService:JSONDecode(plr:GetAttribute("ShinyDisc") or "[]")
	local set = indexShiny and sdisc or disc
	for t, card in cards do
		local known = set[t] == true
		card.vf.ImageColor3 = known and (indexShiny and rgb(255, 215, 90) or Color3.new(1, 1, 1)) or Color3.new(0, 0, 0)
		card.name.Text = known and ((indexShiny and "✨" or "") .. C.TIERS[t].name) or "???"
		card.val.Text = "🍌 x" .. C.fmt(C.value(t) * (indexShiny and C.SHINY_MULT or 1))
		card.tag.Visible = plr:GetAttribute("PetChosen") == true and plr:GetAttribute("PetTier") == t and (plr:GetAttribute("PetShiny") == true) == indexShiny
@@NEW
local function refreshIndex()
	local P = IDX[indexMode]
	local disc = HttpService:JSONDecode(plr:GetAttribute("Discovered") or "[]")
	local sdisc = HttpService:JSONDecode(plr:GetAttribute("ShinyDisc") or "[]")
	local gdisc = HttpService:JSONDecode(plr:GetAttribute("GalaxyDisc") or "[]")
	local set = ({normal = disc, shiny = sdisc, galaxy = gdisc})[indexMode]
	local petMode = plr:GetAttribute("PetGalaxy") and "galaxy" or plr:GetAttribute("PetShiny") and "shiny" or "normal"
	for t, card in cards do
		local known = set[t] == true
		card.vf.ImageColor3 = known and P.tint or Color3.new(0, 0, 0)
		card.name.Text = known and (P.emoji .. C.TIERS[t].name) or "???"
		card.val.Text = "🍌 x" .. C.fmt(C.value(t) * C.variantMult(indexMode))
		card.tag.Visible = plr:GetAttribute("PetChosen") == true and plr:GetAttribute("PetTier") == t and petMode == indexMode
@@END
@@OLD
	local _, found, shinies, pct = C.indexBonus(disc, sdisc)
	local nextN, nextS
	for _, m in C.INDEX_REWARDS.normal do if found < m then nextN = m; break end end
	for _, m in C.INDEX_REWARDS.shiny do if shinies < m then nextS = m; break end end
	idxL.Text = "📖 " .. found .. "/" .. #C.TIERS .. (nextN and (" (next at " .. nextN .. ")") or "") .. "   ✨ " .. shinies .. " shiny"
		.. (nextS and (" (next at " .. nextS .. ")") or "") .. "   💰 Index bonus: +" .. pct .. "% money"
	idxToggle.Text = indexShiny and "🐒 Normal Index" or "✨ Shiny Index"
end
idxToggle.Activated:Connect(function() indexShiny = not indexShiny; refreshIndex() end)
plr.AttributeChanged:Connect(function(a) if a == "PetTier" or a == "PetShiny" or a == "PetChosen" then refreshIndex() end end)
@@NEW
	local _, found, shinies, pct, galaxies = C.indexBonus(disc, sdisc, gdisc)
	local function nextAt(list, n) for _, m in list do if n < m then return " (next " .. m .. ")" end end return "" end
	idxL.Text = "📖 " .. found .. "/" .. #C.TIERS .. nextAt(C.INDEX_REWARDS.normal, found) .. "   ✨ " .. shinies .. nextAt(C.INDEX_REWARDS.shiny, shinies)
		.. "   🌌 " .. galaxies .. nextAt(C.INDEX_REWARDS.galaxy, galaxies) .. "   💰 +" .. pct .. "% money"
	local nx = IDX[P.nxt]
	idxToggle.Text = nx.btn; idxToggle.BackgroundColor3 = nx.color
end
idxToggle.Activated:Connect(function() indexMode = IDX[indexMode].nxt; refreshIndex() end)
plr.AttributeChanged:Connect(function(a) if a == "PetTier" or a == "PetShiny" or a == "PetGalaxy" or a == "PetChosen" then refreshIndex() end end)
@@END
@@OLD
	for t, c in HttpService:JSONDecode(plr:GetAttribute("Shiny") or "[]") do
		total += c; if (c >= C.MERGE_COUNT or (c > 0 and t < A("BuyTier"))) and t < #C.TIERS then canMerge = true end
	end
@@NEW
	for _, key in {"Shiny", "Galaxy"} do
		for t, c in HttpService:JSONDecode(plr:GetAttribute(key) or "[]") do
			total += c; if (c >= C.MERGE_COUNT or (c > 0 and t < A("BuyTier"))) and t < #C.TIERS then canMerge = true end
		end
	end
@@END
@@OLD
		local s = circle(sg, rim and px * 1.75 or px / 2 + 2, r.shiny and rgb(255, 215, 60) or C.TIER_COLORS[r.tier], px, 0.8) -- faint glow inside
@@NEW
		local s = circle(sg, rim and px * 1.75 or px / 2 + 2, r.galaxy and C.GALAXY_GLOW or r.shiny and rgb(255, 215, 60) or C.TIER_COLORS[r.tier], px, 0.8) -- faint glow inside
@@END
@@OLD
shiny = m:GetAttribute("Shiny") == true, tier = tier, castPos = Vector2.new(1e9, 0)}
@@NEW
shiny = m:GetAttribute("Shiny") == true, galaxy = m:GetAttribute("Galaxy") == true, tier = tier, castPos = Vector2.new(1e9, 0)}
@@END
@@OLD
		local shiny = p:GetAttribute("PetShiny") == true
@@NEW
		local shiny = p:GetAttribute("PetShiny") == true -- galaxies too (they move like shinies)
		local galaxy = p:GetAttribute("PetGalaxy") == true
		local tint = galaxy and C.GALAXY_TINT or GOLDC
@@END
@@OLD
				if d:IsA("BasePart") and (d.Name == "Fur" or d.Name == "ArmL" or d.Name == "ArmR" or d.Name == "Tail") then d.Color = d.Color:Lerp(GOLDC, 0.55) end
@@NEW
				if d:IsA("BasePart") and (d.Name == "Fur" or d.Name == "ArmL" or d.Name == "ArmR" or d.Name == "Tail") then d.Color = d.Color:Lerp(tint, galaxy and 0.7 or 0.55) end
@@END
@@OLD
			e.Color = ColorSequence.new(rgb(255, 240, 150)); e.Rate = 5;
@@NEW
			e.Color = ColorSequence.new(galaxy and C.GALAXY_GLOW or rgb(255, 240, 150)); e.Rate = 5;
@@END
@@OLD
			tr.Color = ColorSequence.new(rgb(255, 235, 120), rgb(255, 170, 40));
@@NEW
			tr.Color = galaxy and ColorSequence.new(C.GALAXY_GLOW, rgb(60, 30, 150)) or ColorSequence.new(rgb(255, 235, 120), rgb(255, 170, 40));
@@END
@@OLD
s.Color = i == 1 and rgb(255, 230, 90) or rgb(255, 255, 220); s.Anchored = true
@@NEW
s.Color = galaxy and (i == 1 and C.GALAXY_GLOW or rgb(235, 225, 255)) or (i == 1 and rgb(255, 230, 90) or rgb(255, 255, 220)); s.Anchored = true
@@END
@@OLD
			task.defer(function() if e.pos then burst(e.pos + Vector3.new(0, 1.5, 0), shiny and GOLDC or C.TIER_COLORS[tier], true) end end)
@@NEW
			task.defer(function() if e.pos then burst(e.pos + Vector3.new(0, 1.5, 0), galaxy and C.GALAXY_GLOW or shiny and GOLDC or C.TIER_COLORS[tier], true) end end)
@@END
@@OLD
		p.AttributeChanged:Connect(function(a) if a == "PetTier" or a == "PetShiny" then build(p) end end)
@@NEW
		p.AttributeChanged:Connect(function(a) if a == "PetTier" or a == "PetShiny" or a == "PetGalaxy" then build(p) end end)
@@END
@@OLD
	local r7 = line(); local amt = box(r7, "How many (1-40)", 0.4); amt.Text = "1"
	btn(r7, "✨ Spawn", rgb(70, 210, 80), 0.6).Activated:Connect(function()
		call("spawn", selected, selectedTier, tonumber(amt.Text) or 1)
	end)
@@NEW
	local r7 = line(); local amt = box(r7, "How many (1-40)", 0.3); amt.Text = "1"
	local VARS = {{nil, "🐒 Normal", rgb(90, 160, 90)}, {"shiny", "✨ Shiny", rgb(230, 170, 30)}, {"galaxy", "🌌 Galaxy", rgb(130, 70, 230)}}
	local vi = 1
	local vb = btn(r7, VARS[1][2], VARS[1][3], 0.3)
	vb.Activated:Connect(function() vi = vi % #VARS + 1; vb.Text = VARS[vi][2]; vb.BackgroundColor3 = VARS[vi][3] end)
	btn(r7, "✨ Spawn", rgb(70, 210, 80), 0.4).Activated:Connect(function()
		call("spawn", selected, selectedTier, tonumber(amt.Text) or 1, VARS[vi][1])
	end)
@@END
@@OLD
		{"🐒", "Roaming Monkeys 2.0",
@@NEW
		{"🌌", "Galaxy monkeys", "Fuse 3 Shinies of the same monkey at the Galaxy Machine (by the fountain) into a Galaxy: x15 bananas!"},
		{"🐒", "Roaming Monkeys 2.0",
@@END
```

Note: `idxL` and the `nextN`/`nextS` text get shorter ("(next N)") so 3 counters fit the strip. `indexShiny` must not appear anywhere after this patch (`grep -n indexShiny Client.lua` → nothing).

Apply (dry run → Studio Client → backup write).

- [ ] **Step 4: Run** (Play → setup → check A → 2 clicks → check B) → **expect `A PASS`, `B PASS`**. Screenshot the Galaxy Index page and a galaxy pet next to the player; send to the user. Console clean. Stop Play.
- [ ] **Step 5: Document:** Changelog `2026-10-06: Client: Index has 3 pages (Normal/Shiny/Galaxy) with Galaxy milestones, galaxy pet look (purple tint/trail/stars), purple roaming ring, HUD count includes galaxies, Owner/Friend Panel spawn variant button, What's New line.`

---

### Task 7: End-to-end playtest, backups, docs, hand-off

**Files:**
- Verify: all 3 scripts in Studio = `Code Backup/` files
- Modify (vault): Changelog, Code Map, Tier Roster, Economy Design, 00 START HERE, Playbooks, Spec status

- [ ] **Step 1: Fresh-session playtest as a player** (Play; DevGive(plr, 0)): title screen What's New shows the 🌌 line first; give 3 Shiny T8 with the Owner Panel spawn (click `🐒 Normal` → `✨ Shiny`, tier 8, amount 3, Spawn) → walk to the plaza → step on the pad → click FUSE → galaxy appears on the plot with its nameplate, pop "🌌 NEW GALAXY", Index Galaxy page shows it. Screenshot each moment. `get_console_output`: no errors or warnings from GameServer/Client.
- [ ] **Step 2: Backups = Studio.** For each script run (Edit) `return s.Source:gsub("\r", "")` length + a line diff against the backup (strip the 3-line `-- BACKUP` header). Expect 0 differing lines (Config may differ only by the known 3 blank lines).
- [ ] **Step 3: Vault docs.**
  - Code Map: save fields `galaxy`/`galaxyDisc`/`pet.g`; player attrs `Galaxy`, `GalaxyDisc`, `PetGalaxy`; model attr `Galaxy`; remotes `Fuse`, `FuseFx`; Admin spawn 5th arg; `Map.GalaxyMachine`; client Galaxy Machine section; Index `indexMode`.
  - Economy Design: Galaxy x15 via fusing 3 shinies; Galaxy Index milestones (+25% max) are a luck/dedication bonus on top, not in the rebirth calibration.
  - Tier Roster: 22 = Nebula Monkey.
  - Playbooks #1 test hooks: `DevSet(plr, "galaxy", list)`, `Remotes.Fuse:InvokeServer(t)` (stand on FusePad).
  - Spec: status "Part A built 2026-10-06".
  - 00 START HERE: status line + TODO publish list gets "**🌌 Galaxy monkeys** (machine, fuse, Index page, tier 22 → Nebula)"; next = Part B plan (tiers 45-64).
  - Studio Gotchas: anything learned during the build.
- [ ] **Step 4: Tell the user**: what was built, screenshots, that it's in Studio only → **publish** (and that live players' saves just gain empty galaxy lists).
