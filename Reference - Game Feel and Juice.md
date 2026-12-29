# Reference: Game Feel and Juice (research 2026-11-04)

User asked for this research and wants it **used in Snack Raiders** (and any future game). "Juice" = extra animation, sound and
feedback on every action, without changing the rules. Rule of thumb from every source: **big effects for big moments only**,
otherwise it becomes noise.

## The techniques (with starting numbers and the Roblox way)

| # | Technique | What it is / why it feels good | Starting numbers | Roblox recipe |
|---|---|---|---|---|
| 1 | **Hitstop** (freeze frames) | Freeze the action for a split second when something important happens; the brain registers "that mattered". Sakurai (Smash): both sides freeze the same time, bigger hit = longer freeze, the one hit shakes during the freeze (side to side on ground, up/down in air), cap ~20-30 frames. | ~0.05 s small, ~0.15 s big. Longer feels laggy. | Can't pause physics: fake it on the client. `track:AdjustSpeed(0)` → wait → `AdjustSpeed(1)`; shake the object while frozen. |
| 2 | **Squash and stretch** | Flatten on land/press, stretch when fast, spring back. Oldest Disney rule; makes things soft and alive. Heavier = more squash. | squash ~1.2 wide x 0.8 tall, spring back in ~0.15 s | `Model:ScaleTo()` or tween part sizes; for UI tween a `UIScale`. |
| 3 | **Anticipation / follow-through** | Small wind-up before a big action, overshoot + settle after (a cape still swinging). | Keep wind-up **tiny on anything the player controls** (feels slow otherwise); use it freely on UI, rewards, NPCs. | Tween sequences: dip → pop → settle. |
| 4 | **Overshoot easing ("pop")** | Grow to slightly too big, settle back. Linear looks robotic. Biggest single win for UI. | overshoot ~10%; pop 0.1-0.2 s; button press = shrink to ~0.95 for 0.1 s; exits faster than entrances; all UI motion < ~0.3 s | `TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out)` on a UIScale. `Elastic` = extra wobbly; snap to the exact end value after (Elastic can stop slightly off). |
| 5 | **Screen shake done well** (Squirrel Eiserloh, GDC 2016) | Hits add **trauma** 0..1, trauma fades; actual shake = **trauma squared**, so small bumps barely show and big ones hit; use smooth noise, not random jumps. | small, rare; never on every action (motion sickness) | `math.noise` per axis with different seeds → `Humanoid.CameraOffset` or camera CFrame in RenderStepped. |
| 6 | **Things fly to where they count** | Collected icons arc from the world into the HUD counter; seeing the reward land feels better than a number changing. | curved (Bezier) path; cap ~10 icons; bump counter when the FIRST lands; aim at the counter's position *at landing time* | ImageLabels tweened along a quadratic Bezier (RenderStepped), counter bounces with a UIScale pop. |
| 7 | **Number pop-ups + count-up** | "+$50" floats up and fades; totals tick up instead of jumping. | rise ~2 studs, fade ~0.6 s, pop-in with Back | BillboardGui + TextLabel tweens; counter tweens a NumberValue. |
| 8 | **Sound with variety** | Layer sounds (bright chime + soft whoosh); change pitch a little each time; pitch climbs on streaks (combo feel). | pitch 0.9-1.1 random | `sound.PlaybackSpeed = 0.9 + math.random()*0.2`; streak: +0.05 per pickup within 2 s. |
| 9 | **Small extras** | White flash on the hit object (~0.05 s); FOV punch (camera widens + snaps back); particles that burst out then slow and fall; leftover crumbs/smoke so actions leave a trace. | flash 0.05 s; FOV +4 for 0.1 s | Highlight FillTransparency flash; tween `Camera.FieldOfView`; ParticleEmitter:Emit(n) with Drag + Acceleration. |

## Snack Raiders mapping (proposed 2026-11-04)

| Moment | Juice |
|---|---|
| Grabbing a snack in a raid | hitstop 0.05 s, snack squashes, pop sound with varied pitch, crumbs burst |
| Carrying it | snack wobbles/bobs with steps (follow-through) |
| Dropping it in the pen | squash on landing (bounce already exists), small dust ring |
| Money coming in | "+$" pop-ups, coins fly to the cash counter, counter ticks up + bounces |
| Buttons (shop, signs, kitchen) | shrink on press, Back-ease pop on open |
| Kitchen finishing a snack | snack bounces out of the pot, rising chime |
| Wheel / pen upgrade (already celebrated) | add hitstop + a small trauma shake when it lands |

Plan: prototype 3-4 of these on the grab-a-snack moment first so the user can feel it in Play, then roll out.

## Sources
- Sakurai on hitstop: https://sourcegaming.info/2015/11/11/thoughts-on-hitstop-sakurais-famitsu-column-vol-490-1/ , https://www.ssbwiki.com/Hitlag , https://www.gonintendo.com/contents/13581-sakurai-s-latest-game-dev-video-features-8-hit-stop-techniques
- 12 principles in games: https://gamedeveloper.com/production/the-12-principles-of-animation-in-video-games , https://anim.works/?p=23056
- Vlambeer "Art of Screenshake": https://gamedeveloper.com/design/vlambeer-co-founder-shares-advice-on-building-better-action-games
- Juicing cameras (trauma): https://gdcvault.com/play/1023146/Math-for-Game-Programmers-Juicing , https://bevy.org/examples/camera/2d-screen-shake/
- UI pop easing: https://bugnet.io/blog/how-to-fix-ui-button-pop-easing-feels-stiff
- Juice basics: https://itch.io/blog/1059831/making-a-game-feel-juicy-with-simple-effects , https://gdcvault.com/play/1016487/contactUs
- Coins to counter: https://sstyles93.github.io/blogs/mmgs_bezier
- Too much juice: https://www.wayline.io/blog/juice-overload-sensory-feedback-hurts-gameplay
