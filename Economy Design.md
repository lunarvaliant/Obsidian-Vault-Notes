# Economy Design (Monkey Tycoon)

Current formulas live in `Config` (see [[Game Design/Monkey Tycoon - Code Map]]). This note is the *reasoning* and the targets.

## Targets agreed with the user
- **First rebirth in ~15-20 min of real play** (user, 2026-10-05: 1.4 h was way too long, kids quit before the first rebirth). Rebirth #1 = **$15K** since 2026-10-12 (was $30K; set by hand, not calibrated; 47% of players who merged never reached the $30K one) + a free ✨ Shiny monkey (buy tier + 2). Golden Bananas (`C.GOLDEN`) add ~10-15% bananas, not in the calibration.
- Later runs ≈ **30% longer** each (0.3 h × 1.3^r), capped at **~6 h**.
- **Primal God (tier 44) in ≈ 75 h of perfect play ≈ 110-150 h real** = "about a week for a dedicated player". Casual kids take weeks.
- Nobody stuck on one tier too long: ≤ ~35 min early, ≤ ~90 min (perfect play) late.
- Every rebirth must still feel rewarding (net faster per tier).
- Game passes ≈ 1.5-2× faster each, not game-breaking.
- Offline earnings reward returning daily but playing stays better.

## Current calibration (2026-10-11, 64 tiers, engagement)
- Tool: `C:\Users\nayib\RobloxTools\econ_sim.py` (`Cfg`, `run`, `calibrate(C, target_h, n, keep)`, `journey`). Index bonus included in the sim (the table no longer needs a hand index multiplier).
- Rule of thumb: **one new monkey per rebirth**, runs ~3.25 h perfect (~5 h real) from #11, nothing longer than ~50 min without a new tier.
- Primal God ~54 h (#23), Banana Emperor (T64) ~122 h (#44), 3.25 h runs to #60, x3 tail after.
- Rejected: 3.5 h cap (T64 127 h, user wanted a little less); 3.0 h (T64 113 h).

## The model in one paragraph
Each tier's banana is worth ×4 the previous (`4^(t-1)`); a monkey's price is ×5 per tier, so each new tier takes a little longer than the last. Merging 3→1 gives ×4 value for ×3 monkeys. The tank (`5·2^L`/s) must keep up with production; speed levels cost ×2.1 each (≈ ×4.4 per monkey tier, same pace as monkey prices), so a player who upgrades is monkey-limited, not tank-limited. Rebirth doubles money but multiplies prices by ×1.6, net ≈ +25% speed per rebirth. Rebirth prices are a **table calibrated by simulation** so each run hits its target length.

## Results (EconomySim, perfect player, current config)
| Rebirth | Run time | Reaches |
|---|---|---|
| #1 ($30K) | 16 min | T5 |
| #2 ($580K) | 16 min | T7 |
| #3 ($37M) | 24 min | T10 |
| #5 ($5.3T) | 51 min | T16 |
| #6 | 67 min | T20 |
| #11 | 4.1 h | T33 |
| #16-20 | ~6 h each | ~1-2 tiers per run |
| #21 | — | **Primal God, 75 h total** |
Passes: x2 Bananas → 43 h total (1.7×), x2 Money → 39 h (1.9×), both → 23 h (3.2×).

**Rebirth price vs monkey income:** every rebirth costs ≈ **15 min of the income you have at the end of that run** (#2-#4 ≈ 8 min). So a rebirth always feels "one more push" away, never a different scale.

**After max (Primal God):** #22-#30 calibrated to **~4 h** runs (prices must keep rising: a 3 h target made #22 cheaper than #21). After the table, price ×3 per rebirth but money only ×2 and the plot is capped (40 × T44), so runs grow ×1.5 each: #35 ≈ 10 h, #40 ≈ 25 h, #45 ≈ 60 h. **Soft wall ≈ 35-40 rebirths**: rebirth counts stay in the dozens (no millions), the leaderboard still has an endgame race. Design idea (Pet Sim / Penguin Tycoon style): meaningful, countable rebirths; not idle-game rebirth spam.
Before this fix (2026-10-05) post-max runs got *faster* (5 h → 35 min) because the table only grew ×2 there.
Calibration used: `costs = Sim.calibrate(C, function(r) return math.min(0.3*1.3^r, 6) end, 30); costs[1] = 3e4`. (Calibrate can't do runs under ~20 min because it subtracts the 15-min save time; set #1 by hand with `Sim.run(C, 0, {goal = X, saveMins = 3})`.)
Previous version (until 2026-10-05): #1 = $38B, 1.4 h; 92 h total.
Cash packs: Small saves ~0-80 min, Large up to ~3 h late game (scale with income).

## History of what went wrong (don't repeat)
1. **First guesses were too easy**: testers maxed 12 tiers in a day → added tiers and steepened prices repeatedly (3.5 → 4.5 → 5 per tier).
2. **Rebirths got faster each time** (×2 money beat ×8 rebirth cost) → added price × `mult^rebirths` and a steeper/calibrated rebirth cost.
3. **×1.8 / ×12 was brutal** (10th rebirth ~55 h, gorillas unreachable) → simulated properly instead of hand-math.
4. **Tank was the hidden bottleneck** (rate ×1.6/level vs production ×4/tier): x2 Bananas did nothing, x2 Money was ~8×, Finish Processing exploitable → tank now ×2/level, Finish capped at 900 s of work.
5. **First rebirth too far away** (1.4 h perfect ≈ 2-3 h real) → #1 = $30K (~15-20 min real), early runs short, late game unchanged.
6. **Post-max rebirths sped up** (table grew ×2/rebirth after T44, income grew faster) → recalibrated #22-30 to ~4 h, ×3 tail = soft wall.
7. **Slow start** (165 purchases to unlock tier 2, 7-14 min per tier) → need `30 + 18b + 0.5b²` (T1 = 48).
Rule: **any economy change → re-run `Sim.calibrate` and write the new `C.REBIRTH_COSTS`, then `Sim.journey` to verify**. See [[Building Rules/Playbooks]].

## Things the sim does NOT model
Walking/collection inefficiency (real players ~1.5-2× slower), weather boosts (~1.3-1.5× production on average), offline earnings, friend/premium boosts, Auto Collect/Auto Cash QoL. Real data: Creator Dashboard → Analytics (onboarding funnel + "Monkeys"/"Rebirths" progression) once live.

## Offline earnings
50% of income (min(production, tank) × money multipliers) for up to 12 h; minimum reward = a "Buy 5" at the player's tier if away ≥ 1 h; capped message nudges players back. Retention reasoning: 12 h covers a night's sleep; 50% keeps active play 2× better.

## Playtime rewards (2026-10-05)
**2026-10-07: all free rewards cut -90%** (user: new players rebirthed too fast). Rewards sim (perfect play, minutes to the next rebirth; tutorial + all playtime + daily + 3 quests): | run | no rewards | before | now (-90%) | — 1st: 17.6 / 10.0 / 13.5 · 2nd: 18.8 / 10.0 / 14.9 · 4th: 38.5 / 17.1 / 28.3 · 7th: 134.6 / 85.3 / 119.2; with a day-7 streak 4th: 7.2 → 24.1. Lesson: early cash snowballs (any cash in the first minutes buys monkeys that earn more), and long x2 boosts were the biggest lever; the `buys` floor barely matters early. Playtime is now once per UTC day (minutes played today, saved), which also stopped rejoin-farming (it took the 4th run from 17 to 12 min). The text below is the old design.

Designed for session length: big hits at 20 min (free monkey) and 45 min (MEGA). Cash is sized below the paid Cash packs (Small = 5 min of income for 19 R$; free cash is 1 / 2.5 / 4 min, and the 4-min one needs 30 min of play), with a floor of 3/5/25 monkey purchases so brand-new players still get something useful. Free monkey = buy tier + 3 = 64× a bought monkey's bananas (lost on rebirth, so it speeds a run, not the whole game). Boosts are temporary and only during play, so the ~75 h pacing barely moves. The cycle restarts after all 8 are claimed, so rejoining to farm the early ones is worse than staying.

## Index bonus + shinies (2026-10-05)
Index milestones give permanent money (+5% each, max +50%). Unadjusted that made the game 16-26% faster (75 h down to 55-63 h), so each rebirth price (table entries 1-30) was multiplied by the normal-index bonus a player has at that rebirth (sim: discovered = best tier reached so far). Result: Primal God about **65 h perfect play** (~100-130 h real), still "about a week". Shiny bonuses (up to +25%) are luck/dedication rewards on top. Shinies: 1/200 per bought monkey, x3 bananas; they merge only among themselves so they stay near the buy tier (small production effect, big excitement). 🌌 **Galaxies** (2026-10-06): never from luck, fuse 3 Shinies of one monkey at the plaza machine → 1 Galaxy, x15 bananas (merging the same 3 shinies instead gives one next-tier shiny = x12), lost on rebirth like shinies. Galaxy Index milestones 3/6/10/15/20 (+5% each, max +25%) are, like shiny milestones, a dedication bonus on top: NOT in the rebirth calibration.
Daily/quest/code cash uses the same `max(income x secs, price of N monkeys)` rule as playtime rewards; all below the paid Cash Packs (Large = 60 min of income).

## Rebirth Shop (2026-10-05)
- Tokens: rebirth #n pays n → total r(r+1)/2 (r10 = 55, r20 = 210, r30 = 465). Unlock at 3 rebirths.
- Golden Slots +10/25/50/100% (cost 1/2/4/8 per level, 600 to max all 40). Sim with every token in slots (even spread): Primal God 72 h → 58 h; r18 run 6.1 h → 4.4 h. The first draft (+25/50/100/200%) gave 72 → 50 h: too strong.
- Free x2 Bananas 500 / x2 Money 750 tokens: only for players who save for a long time (pure saving: rebirth ~32 / ~39).
- Head Start / Tank Memory mainly remove the boring start of each run; not in the sim. Everything costs about 3,000 tokens in total, so late players always have something to buy.
- If live data shows rebirths getting too fast for shop users: raise `C.SLOT_LEVELS` costs before touching `C.REBIRTH_COSTS`.

- 2026-10-22: rebirth #1 cost 15K -> **10K** (live funnel: only 50% of mergers did a first rebirth; avg new-user session 11.6 min). Measured live via custom event `FirstRebirthMinutes`. #2+ unchanged, no recalibration needed (first run only).

## ➕ Extra plot slots study (2026-10-24; BUILT same day as the +10 Plot Slots pass, R$200 flat)
`RobloxTools/slots_study.py` (econ_sim perfect player, current economy, plot cap ENFORCED like the game, optional slots taken by never-merging Shiny/mutated monkeys).
- A fully merged plot never holds more than ~14 normal monkeys (≤2 per tier), so the 40 cap never limits normal progression: rebirth #1, Primal God (54 h, #23) and T64 (122 h, #44) are identical with 40 / 50 / 60 slots, even with 20 slots full of specials.
- It only bites (a) in the endgame after T64 (#44→#60 leaderboard race: T64s can't merge and pile up) and (b) for players who keep lots of Shiny/mutated monkeys on the plot.
- Hours to rebirth #60: no specials 169 → 166 (50 slots) → 164 (60); 20 specials 200 → 177 → 169; 30 specials 383 → 200 → 177. Specials counted as dead slots (conservative: really they earn too).
- Verdict: safe for the economy (no rebirth recalibration needed); value = collector room + endgame leaderboard speed. Building it needs 10 more slot tiles on every plot + per-player C.SLOTS (Golden Slots / rshop slot arrays sized 40).
