# Spec: UI overhaul + Buy Max pad (design agreed 2026-10-07)

Part 2 of [[Game Design/Fix Everything Update]]. Status: **design approved in chat (layout v2 mockup, tidied same-style buttons, + Buy Max pad); spec waiting for the user's review.**

## Why
The HUD is crowded and in the way, worst on phones: 14 buttons, 4 stacked info bars, and money/monkey labels in the bottom corners where the phone joystick and jump button go. The Monkey Bag (next update) needs a button too.

## Decisions (user, 2026-10-07)
| Question | Answer |
|---|---|
| Left side | Shop, Index, Rebirth |
| Right side | 🎁 Rewards, then 🎒 Bag (appears when the Bag update unlocks it), then Owner/Friend (admins/friends only) |
| Rewards | ONE button merging Playtime + Daily + Quests (tabs) |
| Codes | Inside Settings |
| Button look | Same chunky colored tiles (icon + label), tidied: same size, a bit smaller on phones, even spacing, red number badges |
| Extra | A **Buy Max** pad on every plot |

## Layout (all positions scale with the screen; same layout PC + phone)
- **Left column** (vertical list, upper-middle so it stays above the phone joystick zone): 🛒 Shop, 📖 Index, 🔁 Rebirth. The Rebirth tile gets a small "x2" tag (current money multiplier) and keeps its "!" reminder badge.
- **Right column** (vertical list, same height): 🎁 Rewards (red number = total claimable), 🎒 Bag (hidden until unlocked), 👑 Owner / 🤝 Friend (only for them). A `UIListLayout` so missing buttons close the gap.
- **Top-left, in the Roblox top bar row** (right of Roblox's own buttons, using `GuiService.TopbarInset`): ⚙️ Settings icon + **"+X%" boost pill** (friends + Premium total).
- **Top-center:** ONE info bar = the hint text + a small weather chip with its countdown (merges today's hint bar and weather bar). Under it, only while active: boost timer chips, then the server event banner.
- **Top-right:** left free (Roblox player list on PC).
- **Bottom-center:** ONE status pill: 💵 money · 🍌 bananas · 🐒 N/40 (replaces the 3 corner labels).
- **🏃 Sprint:** a round button. Touch devices: just above Roblox's jump button (same math as the PlayerModule: small screen (min side ≤ 500) jump = 70 px at (W-95, H-90); big = 120 px at (W-170, H-210)). PC: bottom-right corner. Shift still works.
- Popups / notifications (center), tutorial, title screen: unchanged.

## Panels
- **🎁 Rewards:** the existing Playtime, Daily and Quests panels share a tab strip **Playtime | Daily | Quests** (switching tabs swaps which panel is shown; each tab shows its own red dot). The Rewards button opens the first tab with something to claim, else Playtime. Content/logic of the three panels unchanged.
- **⚙️ Settings:** today's toggles + a **🎟️ Codes** button that opens the existing Codes panel.
- **Boost pill → "Boosts" panel:** explains the friend boost and Premium boost (current numbers), with the **📨 Invite** and **⭐ Favorite** buttons (same actions as today's tiles). Replaces the 2×2 tiles under the left buttons.

## 🛒 Buy Max pad
- New pad on every plot in the buy row, in the gap between Merge and Buy 100 (plot-relative ≈ (6.8, -12)), same look as the other buy pads; sign "Buy Max" / "x N  $price".
- Server `padAction("BuyMax")`: buys the most monkeys of your buy tier you can afford, **capped at 1,000 per step** (keeps the shiny rolls + merge loops cheap); uses the same path as Buy 1/5/25/100 (shiny chance, plot-full undo, quests, analytics). Nothing affordable → "Need $X!" for 1.

## Tests
- Automated layout check (client): no two HUD buttons overlap; nothing in the phone thumbstick zone (bottom-left 40% × 40%) or the jump button rect; all buttons inside the screen. Run at PC size and at phone size (Studio device emulator: Claude tries to switch it; if it can't, the user switches it once).
- Rewards: badge count = playtime ready + daily ready + quests claimable; tabs switch panels; opens on the claimable tab.
- Settings → Codes opens the codes panel and a code still redeems; boost pill opens the panel, Invite/Favorite still prompt.
- Buy Max: buys exactly the affordable amount (cap 1,000), refuses when broke, works at a full plot (auto-merge / refusal like other pads).
- Screenshots PC + phone for the user. No console errors. Vault docs + publish reminder.

## Out of scope
- The 🎒 Bag itself (next update; this only reserves its slot), cosmetics, new art for buttons (existing icons are reused; Rewards uses the 🎁 icon).
