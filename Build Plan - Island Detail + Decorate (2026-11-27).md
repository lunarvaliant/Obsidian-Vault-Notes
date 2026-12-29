# Island Detail + Decorate Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user's way: inline, superpowers:executing-plans, no subagents.)

**Goal:** expansions pay Decorate tokens, every island level adds lots of greenery and a landmark, and Decorate tree / bush styles apply to everything the expansions add.

**Architecture:** one Config helper owns the token balance (rebirth tokens + island tokens - spent) and replaces the 6 copies of the old formula. The server's `ISL.grow` builds the new pieces from a fixed per-level list (light palms, bushes, flowers, rocks, landmarks) into the existing `Growth.L<n>` folders, so the rise animation, streaming and resets keep working. The client's `setTrees` / `setBushes` also style the island's Growth pieces.

**Tech Stack:** Studio MCP (studio `996ba0e7-1688-4f72-9a34-fa2979b3049b`): `ReplicatedStorage.Shared.Config`, `ServerScriptService.GameServer` (`ISL`, `Decor` / `Expand` remotes, sync), `StarterPlayer.StarterPlayerScripts.Client` (decor block, Expand panel). Ledger `RobloxTools/mm/island2/progress.md`.

**Spec:** [[Game Design/Design - Island Detail + Decorate (2026-11-27)]]

## Global Constraints
- Tokens: reaching level L gives L x 15 (level 10 total 810); existing players get tokens for levels they already have.
- Island prices, slots, monkey caps, expand cutscenes unchanged; level 1 unchanged.
- Outside the fence: ~4 trees, 6 bushes, 8 flowers, 2 rocks per level (by L10 ~40 / 60 / 80 / 20); always on land; never on the bridge, pier or water. Inside the fence: only low flower beds along each level's new fence lines.
- Landmarks: L2 tiki torches + flower beds, L3 beach umbrellas + chairs, L4 fruit stand, L5 pier + rowing boat, L6 beach hut, L7 rock pools + crabs, L8 lighthouse, L9 tree house, L10 banana statue + fountain; blocky, main-map style.
- Light trees (2-3 parts each), at most ~500 extra parts on a level-10 island.
- GameServer helpers on the `ISL` table; Client code inside existing function blocks (200-register limit). Backups first, `loadstring` before writes, noSave tests, PC + 640x480, save never publish, vault docs after every change. No middle dot in UI text.

## Review Focus
1. A player with old saved rebirth tokens + island levels: balance = both, never negative, never double-counted after a buy. -> Task 1 check.
2. Reset Progress and island level going DOWN (Owner panel): extra pieces removed, tokens recomputed. -> Task 2 check.
3. A style picked BEFORE expanding: the new level's trees / bushes come in already styled. -> Task 3 check.
4. Another player's island streaming in: their Growth pieces styled with THEIR Decorate choice. -> Task 3 check.
5. Monkeys roaming: new flower beds inside the fence don't block the roam area or the slot tiles. -> Task 2 check.

---

### Task 1: Tokens per expansion + Rebirth Shop removed
**Interfaces:** Config `C.islandTokens(lv: number) -> number` = 15 x (sum of L for L = 2..lv) (lv 1 -> 0, lv 10 -> 810); `C.tokensOf(d) -> number` = max(0, tokensEarned(d.rebirths) + islandTokens(d.island.lv) - d.rshop.spent). Player attribute `Tokens` keeps its meaning (= C.tokensOf).
- [ ] Check first (RED): Config has no `islandTokens`; a level-6 noSave player with 0 rebirths has `Tokens` 0.
- [ ] Config helpers; GameServer lines using `C.tokensEarned(d.rebirths) - ... spent` (econ balance ~521, sync ~699, Rebirth Shop ~2923, Decor ~3297) use `C.tokensOf(d)`; Client ~6974 uses the `Tokens` attribute. Decor "not enough" message: "Need N tokens (you have M). Expand your island to earn more!"
- [ ] Remove the Rebirth Shop: GameServer `remote("RShop", ...)` block, Client `rshopSystem` (and its call), `ServerStorage.OldMap.RebirthShop` (copy in the backup). Keep every effect of already-bought items (d.rshop.slots -> C.slotMult, Pass_ from C.RSHOP items, head / tank / luck / feet / nap). Texts: "Rebirth Tokens" -> "tokens" in Decorate and Expand.
- [ ] Expand panel: a line "+<(lv + 1) x 15> tokens for Decorate"; after a successful Expand, a pop "+N Decorate tokens!" and the Decorate pad pulses once (existing pad glow / bounce helpers).
- [ ] Check (GREEN): `Remotes.RShop` no longer exists; a player with Golden Slots bought keeps the same income (prodOf before = after); level 6, 0 rebirths -> Tokens 300; buy a 10-token decor -> 290; DevIsland level 10 -> 800; level 1 -> 0 (clamped, nothing taken back); Expand panel line fits at 640x480.

### Task 2: More greenery + landmarks
**Interfaces:** `ISL.GREEN[L]` = list of {kind, x, z, ...} in plot-floor space (kinds `lpalm`, `bush`, `flower`, `rock`, `bed`, plus landmark kinds); `ISL.lpalm(f, x, z, yaw, scale)` builds Model "PalmTree" = 1 part "Trunk" + 2 crossed parts "Leaf" (so the client's tree styles work); bushes = Part "Bush", flowers = Part "Flower" (same names the plot uses).
- [ ] Check first (RED): count Growth parts / PalmTree / Bush / Flower at level 10 (today: 9 palms, 10 bushes, 0 flowers).
- [ ] Generate the positions once with a fixed seed (script in `RobloxTools/mm/island2/`), keeping only spots where `groundAt` finds land, at least 6 studs from the fence, the bridge, the pier and other pieces; paste the list into `ISL.GREEN`. Landmarks as hand-placed entries (blocky parts, <= 25 parts each).
- [ ] `ISL.grow` builds `ISL.GREEN[L]` into `Growth.L<n>` after `ISL.PIECES[L]` (same rise, same removal above the level). Replace today's heavy PalmTree clones in `ISL.PIECES` with `ISL.lpalm`.
- [ ] Inside the fence: flower beds (Part "Flower" strips, 0.4 tall, CanCollide false) along the level's new fence lines only.
- [ ] Check (GREEN): level 10 counts ~40 trees / 60 bushes / 80 flowers / 20 rocks; extra parts <= 500 vs today; none over water (groundAt for every piece); none within 6 studs of the bridge / pier / fence / pads; level 10 -> 1 and Reset Progress remove them all; roaming 2 min: no monkey stuck at a flower bed; pictures of all 10 levels (same camera as `islands-side-by-side.png`).

### Task 3: Decorate styles every expansion piece
**Interfaces:** client decor block: `setTrees(plot, key)` and `setBushes(plot, key)` also walk `Map.Islands.Island_<plot>.Growth` (PalmTree models; Bush / Flower parts); the island's `Growth.DescendantAdded` (debounced 0.5 s) re-applies the plot's styles (`cur[plot] = nil; apply(plot)`).
- [ ] Check first (RED): with cherry trees + candy bushes, count Growth palms still palm-leaved and Growth bushes still default.
- [ ] Extend `setTrees` / `setBushes`; hook the island Growth in `hookDecor` (also for islands that stream in).
- [ ] Check (GREEN): cherry + candy -> 0 unstyled Growth trees / bushes; pick a style at level 4, expand to 5 -> the new level's pieces styled; back to palm / bush -> all original; another plot (Plot4) styled with its owner's choice; console clean.

### Task 4: Full check, docs, save
- [ ] New player: tutorial, first expand (tokens pop, pad pulse), buy a decoration with expansion tokens; QA_AnimMs on a level-10 island vs before; PC + 640x480; console clean.
- [ ] Vault: Changelog, Code Map (`C.islandTokens`, `C.tokensOf`, `ISL.GREEN`, `ISL.lpalm`, decor Growth hook), START HERE; before / after picture of all 10 levels to the user; save the place.
