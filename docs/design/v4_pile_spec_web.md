## summary_ko
적군 결전(성벽 스테이지)에서 다리 끝 적군의 앞줄 13열이 뒤에서 몰려온 병사들로 1층→2층→…최대 7층까지 쌓이고, 높이 쌓인 열을 쏠수록 장갑(층당 +15%)이 붙어 단단해집니다. 스테이지가 오를수록 적군 수(기대 분대의 2.4배→3.4배, 52스테이지 약 3,600명)와 최대 층수(4스테이지 2층 → 52스테이지 7층)가 함께 커집니다. 번개 일제사격은 탑을 약 2층 무너뜨리고, 돌격하며 다시 솟은 꼭대기는 맞부딪히는 순간 '와르르!' 무너집니다. 좀비 스테이지의 '대량 러시'(11스테이지부터)는 '좀비 탑'으로 바뀌어 모래주머니 벽 뒤에 좀비가 3~5층으로 쌓이고, 꼭대기를 못 쏘면 벽을 넘어오며, 32m 앞에서 벽이 터집니다. 밸런스는 기대 파워 모델(E·Zf·creep·O)에 맞춰 기대 플레이어 기준 중립으로 맞췄습니다. 1:1 근접전과 '숫자가 곧 병력' 규칙은 그대로이고, PILE_TMAX=1·ARMY_RATIO_N=0·ZPILE_ON=0으로 두면 v3와 똑같이 돌아갑니다.

## rules
FINAL RULES — Pile-Up Front (적 전열 탑). Base: D1 (spectacle). Grafts: D2 kill switch, 75 m wake, stable feed and neutral NETK; D3 n=2 flat, visual refill into the dent; judges' zpile timing fix.

A. SCOPE
A1. Army pile: every army stage where pileT(n) ≥ 2, i.e. n = 4, 6, 8, 12, … The n = 2 clash tutorial stays flat. State lives on g.army.pile; it is null when T ≤ 1, and then every code path is v3.
A2. Army mass: R0 = pretty(armyRatio(n)·C(n)·armySoft(n)).
- armyRatio = min(ARMY_RATIO_MAX 3.4, 2.4 + ARMY_RATIO_N 0.025·max(0, n − 4)).
- armySoft = 0.4 for n ≤ 2, 0.7 for n ≤ 4, else 1.
A3. Zombie pile '좀비 탑': replaces the horde segment's burst when K.ZPILE_ON && n ≥ ZPILE_FROM (11). Applies in both themes; castle draws red soldiers. Otherwise the classic horde is byte-for-byte v3.
A4. Not applied to red squads, waves, nests, boss summons or the elite.
A5. Kill switch: K {PILE_TMAX: 1, ARMY_RATIO_N: 0, ZPILE_ON: 0} gives gameplay identical to v3, including the Math.random stream.

B. ARMY PILE STATE (makeArmy)
B1. Columns: nc = ARMY_COLS = 13.
- colX(c, 13) = −2.65 + 5.3·(c + 0.5)/13, i.e. −2.45 … +2.45, 0.41 m apart.
- pileCol(x, 13) = clamp(floor((x + 2.65)/5.3·13), 0, 12).
B2. h[c] ∈ [1, capEff], float tiers.
- Tier 1 is the existing front rank.
- floor(h) is the number of bodies standing in the column; frac(h) is the progress of the next climber.
B3. Tier cap: T = pileT(n) = n ≤ 2 ? 1 : min(PILE_TMAX 7, 1 + floor(PILE_TK 0.85·√(n − 2))).
- T = 2 for n 4–7, 3 for 8–14, 4 for 15–24, 5 for 25–36, 6 for 37–51, 7 for n ≥ 52.
- capEff = count ≥ 26 ? min(T, floor(count/13)) : 1.
B4. Column bias: b[c] = (1.25 − 0.5·|c − 6|/6)·(0.85 + 0.3·hash01(13n + c)). Centre ×1.25, edges ×0.75 gives the pyramid shape.
B5. tierHP = PILE_TIER_T 4·E(1)·Zf·creep/13, multiplied by O at startArena exactly like unitHP.
B6. count, max, unitHP, acc and armyFloor keep their v3 meaning. The pile never changes count: it only sets the armour on each hit and the visuals. Tiers are armour layers; one pile body stands for many units.

C. PRESS AND FEED (updateArmyPile, every frame after updateObjs)
C1. Press:
- 1 in phases run and boss, once ar.z − g.dist ≤ PILE_SEE (75 m). That is ≈ 6.4 s before the arena; rifle bullets reach the army ≈ 2.3 s after the wake. Press stays latched (P.woke).
- PILE_SURGE (3) in clash 'advance'.
- 0 in 'volley', 'melee', win and lose.
C2. Feed: h[c] += press·b[c]·(capEff + PILE_OVER 0.5 − h[c])/PILE_TAU 10·dt, then h[c] = min(h[c], capEff).
- This is an exponential approach toward cap + 0.5, so the cap is reachable.
- Strip does not depend on armour, so the system is linear and stable (no bistability).
- Under a constant strip of s tiers/s, a column settles at clamp(cap + 0.5 − s·τ/b, 1, cap).
- If h[c] > capEff (the count fell), the column is stripped down to capEff with tumblers.
C3. Wake feedback:
- First time ever (save.seen.pile): banner('적이 쌓여요!', '높이 쌓일수록 단단해져요 · 장군을 빨리 쓰러뜨리세요', 2.2, 1).
- Every other time: callout('적군이 몰려온다!', 1.2).
C4. Tier-up: top = max floor(h). When press > 0 and top > P.peak:
- P.peak = top.
- floatText at (colX(cTop), PILE_DY·(top − 1) + 1.4, ar.z): top ≥ T ? `최대 ${T}층!` : `${top}층!`, colour '#ff6d7c', size 1.0 + 0.1·top, stick = false.
- sfx('stomp') and shake ≥ 3.
C5. P.climb = press > 0 && any h[c] < capEff − 0.02. This drives the ▲ marker.
C6. Outside clash, ar.flash also decays by dt here. This fixes the v3 bug where the flash rectangle stayed on through the boss phase.

D. HITS (hitArmy; hitTest is unchanged)
D1. Column and weapon: c = pileCol(b.x); pw = (WEAPONS[b.kind] || {}).pile || PILE_DEF [1, 1, 0].
D2. raw = dmg·(b.splash ? 1.6 : 1), the v3 crowd bonus.
D3. Armour: A = 1 + pw[0]·PILE_ARMOR 0.15·(h[c] − 1), using the height before the strip.
D4. Kill accounting: ar.acc += raw/A; ar.dmg += raw. The existing floor, '방패벽' and k/kill code is untouched.
D5. Strip: h[c] −= pw[1]·dmg/tierHP (minimum 1).
- If pw[2] > 0 (rocket), c−1 and c+1 are also stripped by pw[2]·dmg/tierHP.
- Strip still happens when the pre-charge shield floor blocks kills.
D6. Weapon table [aw armour factor, sw strip, sn neighbour strip]:
- rifle [1, 1, 0]
- minigun [1, 1, 0]
- shotgun [1, 1.3, 0]
- rocket [1, 1.5, 0.5]
- laser [0.7, 1, 0]
- flame [0.8, 1.2, 0]
- Note: SPLASH_B never reaches hitArmy, and laser pierce ends at the army (kind 5 ≥ 3), so these numbers are the only weapon edges.
D7. Stats: P.raw += raw; P.eff += raw/A. Ā = raw/eff is the harmonic, kill-weighted armour used for calibration.
D8. 'Hard' feedback:
- A ≥ 1.3: 25% chance of one grey spark at the column top.
- A ≥ 1.45: floatText '단단!' ('#c9d3dc', size 0.7), at most once per 1.5 s.

E. A TIER SHOT OFF (any cause)
E1. Trigger: floor(h[c]) dropped and ≥ 0.12 s have passed since that column's last drop. Then up to 3 tumblers leave from the top:
- vx ±1.5, vy 2.5–4, vz dir·(1–2) (+1 = flung away from the squad), spin ±6 rad/s.
- gravity 14, life 1.2; on landing a 3-particle RED burst.
E2. Cap PILE_FX_CAP 24 per pile. Over the cap, or with reduceMotion, play a 2-particle burst only. sfx('pop') is rate-limited by SFX_GAP.
E3. The fractional climber progress is kept, so the notch refills smoothly and does not strobe.

F. VOLLEY (startCharge)
F1. Dv = vs·squadDPS(), unchanged.
F2. Per-column strip = PILE_VOLLEY_STRIP 2·sw·Dv/(13·tierHP); h0[c] = h[c]; hT[c] = max(1, h[c] − strip).
F3. Av = mean over c of [1 + aw·0.15·((h0 + hT)/2 − 1)].
F4. v = max(0, min(count − armyFloor, floor(Dv/(unitHP·Av)))). With Av = 1 this is exactly v3.
F5. During VOLLEY_T the columns descend linearly from h0 to hT, throwing tumblers.
F6. If ≥ 3 columns lose ≥ 1 whole tier: floatText '탑 붕괴!' ('#5cc8ff', size 1.2).
F7. Beams pick column c with weight h[c]² and end on the tower top: x1 = colX(c) ± 0.15, y1 = PILE_DY·(h − 1) + 0.6, z1 = ar.z + PILE_LEAN·(h − 1).
F8. Calibration accounting: P.raw += Dv; P.eff += Dv/Av.
F9. The expected volley strip is ≈ 0.5·sw·vs·r/(Zf·creep·O) ≈ 1.9 tiers.

G. ADVANCE: press = 3, so the crest regrows ≈ +1.2 tiers. Towers lean forward at −0.8·PILE_LEAN per tier. Bullets follow D.

H. MELEE CONTACT (at the existing trigger)
H1. Crest crash: for k = top … 2, every column with floor(h) ≥ k throws a forward tumbler (vz −7…−4, top bodies first, cap 24).
H2. Then h.fill(1); shake = 14 + top; floatText '와르르!' when top ≥ 2.
H3. Melee resolution is unchanged (1:1, CLASH_T, ARMY_REMNANT). The crash is visual only.

I. NORMALISATION (makeArmy, T ≥ 2)
I1. unitHP = E1·ARMY_FIRE_T·Zf·creep·pileNet(n)/(need·pileAexp(n)), then ×O at the arena.
I2. need = R0 − 0.7·C·soft, unchanged.
I3. pileAexp = 1 + 0.15·max(0, PILE_EXP 0.5·(T − 1) − PILE_EXP0 0.55).
I4. pileNet = 1 + PILE_NETK·ramp(n, 20). It ships at PILE_NETK = 0, i.e. neutral.
I5. For T = 1, unitHP = base/need with the v3 operation order.

J. ZOMBIE PILE '좀비 탑'
J1. Generation (special('horde')):
- Keep the single draw heavy = r() < 0.5 ? 0 : 2, so the RNG stream is unchanged.
- Tw = zWallT(n) = min(ZPILE_TMAX 5, max(2, 1 + floor(0.85·√(n − 2)))): 3 for n 11–14, 4 for 15–24, 5 for ≥ 25.
- Np0 = clamp(round(30 + 1.0·n), 36, 75).
- unitHP = E(s)·ZPILE_T 1.4·Zf·creep/(Np0·(1 + 0.15·ZPILE_EXP 0.5·(Tw − 1))).
- Sandbag wall {z: z0 + 46, h: 0.32·Tw + 0.1, rows: Tw}.
- zpile obj at z = wallZ + 0.9, hw = ROAD, hittable. 9 columns (ZCOLS), lane = floor(c/3).
- tiers = 1 everywhere; queue = Np0 − 9; count = max = Np0.
- Column weights w[c] = (0.85 + 0.3·hash01(97n + c))·(lane == heavy ? ZPILE_HEAVY 1.5 : 1).
- No 'horde' event. Keep gatePair(z0 + 64, {horde: true, side}). Set seg.type = 'zpile'.
J2. Press, when wallZ − g.dist ≤ ZPILE_SEE (80 m):
- D = clamp((g.count/EN)^0.3, 0.8, 1.3); queue = round(queue·D); count = max = Σfloor(tiers) + queue.
- rho[c] = queue·w[c]/(Σw·ZPILE_DRAIN 4.5), so the whole queue climbs in 4.5 s.
J3. Climb (sdt = halt ? 0 : dt): while queue > 0 and tiers[c] < Tw + 1, tiers[c] += rho[c]·sdt.
- Each new integer: queue−−. If another column emptied the queue this frame, stop at f0 + 0.999.
- When queue = 0, tiers are floored, so there are no phantom climbers.
J4. Spill: a column holds Tw standing bodies. When floor(tiers[c]) ≥ Tw + 1, the top body goes over the wall:
- spawnZombie('swarm', colX(c, 9) ± 0.15, wallZ − 0.7, 2·unitHP, {hopT: 0.35, hop0: wall.h}). Swarm hp 0.5 makes its hp exactly unitHP.
- On success: tiers −1, count −1, spilled +1, floatText '넘어온다!' at most once per second.
- If ALIVE_CAP blocks the spawn, the body waits on the crest (tiers is capped at Tw + 1).
J5. Hits (hitZPile, from hitObj):
- c = pileCol(b.x, 9). If tiers[c] < 1 and queue > 0, the rank behind steps up (tiers +1, queue −1). If the column is still empty, use the nearest standing column.
- A = 1 + aw·0.15·(floor(tiers[c]) − 1); acc[c] += dmg/A.
- While acc[c] ≥ unitHP and tiers[c] ≥ 1: the top body dies (tiers −1, count −1, killed +1, G.kills +1, tumbler), then step-up if the column emptied.
- Rocket (sn > 0) also hits c ± 1 with 0.3·dmg, a total ×1.6 matching the crowd bonus.
- aimAt: a zpile in range gives vx = 0. Shots go straight, so your lane is your target.
J6. Break, when wallZ − g.dist ≤ ZPILE_BREAK (32 m):
- The wall bursts with the existing FX, shake 8 and sfx('boom').
- If count > 0: g.hordes.push({t: 0, acc: 0, left: count, per: count/(ZPILE_FLOOD_T/0.25) = count/10, heavy, z: wallZ, hp: 2·unitHP}). The flood lasts 2.5 s and ends with the squad ≈ 9 m from the wall, the same profile as v3's 46 m / 4 s burst. callout('좀비 떼!').
- The obj dies; g.stats.zpile = {N, Tw, killed, spilled, flooded}.
J7. Cleared early (count reaches 0): hittable = false; floatText themed('좀비 탑 붕괴!') in gold plus a burst. The wall still bursts at 32 m, with no flood.
J8. Invariants: count == Σfloor(tiers) + queue at all times, and killed + spilled + flooded == max.
J9. Spilled zombies hop over the wall: zb.hy = hop0·(1 − k) + 0.6·sin(πk) over 0.35 s. They are drawn at y = hy. Contact is ordinary swarm (pct 0.005, min 1).

K. KOREAN STRINGS (castle text goes through themed() where it is HUD text)
- '적이 쌓여요!' / '높이 쌓일수록 단단해져요 · 장군을 빨리 쓰러뜨리세요'
- '적군이 몰려온다!'
- '{k}층!', '최대 {T}층!', '단단!', '탑 붕괴!', '와르르!'
- Label pill '{top}층' (+' ▲' while climbing)
- HUD chip '적 전열 {top}층 ▲'
- Clash bar '적군 · 돌격 · {top}층'
- Menu '결전: 적군 {N} · 최대 {T}층 · 거인 장군'
- Start hint '작전 n · 결전! 적군 N명 · 최대 T층'
- Fail tip '적 전열이 {top}층까지 쌓였어요. 장군을 빨리 쓰러뜨리면 탑이 낮을 때 돌격해요 · 로켓·레이저는 탑에 강해요.'
- SEGNAME.zpile '좀비 탑'; SEGHINT.zpile '좀비가 벽을 타고 쌓여요 · 꼭대기를 쏴서 넘어오지 못하게'
- '넘어온다!', '좀비 탑 붕괴!', '좀비 떼!'

## knobs
[
 {
  "name": "ARMY_RATIO_N",
  "value": "0.025",
  "meaning": "Army size ratio growth per stage above n=4. armyRatio = min(ARMY_RATIO_MAX, 2.4 + 0.025·max(0, n−4)). Set 0 for the kill switch."
 },
 {
  "name": "ARMY_RATIO_MAX",
  "value": "3.4",
  "meaning": "Cap of the army/expected-squad ratio, reached at n=44. n=52: R0 3,600 vs 2,600 in v3."
 },
 {
  "name": "PILE_TMAX",
  "value": "7",
  "meaning": "Tier cap. Set 1 to disable the army pile (kill switch)."
 },
 {
  "name": "PILE_TK",
  "value": "0.85",
  "meaning": "T(n) = n≤2 ? 1 : min(TMAX, 1+floor(0.85·√(n−2))): 2 at n=4, 3 at 8, 4 at 15, 5 at 25, 6 at 37, 7 at 52."
 },
 {
  "name": "PILE_ARMOR",
  "value": "0.15",
  "meaning": "Kill-cost armour per tier above 1 on the struck column: A = 1 + aw·0.15·(h−1). Max 1.9 at 7층. Also used by the zombie pile."
 },
 {
  "name": "PILE_EXP",
  "value": "0.5",
  "meaning": "Normalisation slope. Aexp = 1 + 0.15·max(0, PILE_EXP·(T−1) − PILE_EXP0). Fitted to the model; recalibrate from the bot's harmonic Ā."
 },
 {
  "name": "PILE_EXP0",
  "value": "0.55",
  "meaning": "Normalisation offset (expected tiers of armour not paid because of notches and the volley)."
 },
 {
  "name": "PILE_NETK",
  "value": "0",
  "meaning": "Net late-game hardening: unitHP ×(1 + NETK·ramp(n,20)). Ship at 0 (neutral). Later A/B in +0.05 steps."
 },
 {
  "name": "PILE_TAU",
  "value": "10",
  "meaning": "Feed time constant (s): dh/dt = press·b·(cap + OVER − h)/TAU."
 },
 {
  "name": "PILE_OVER",
  "value": "0.5",
  "meaning": "Feed target overshoot above capEff, so the cap is reachable in finite time."
 },
 {
  "name": "PILE_SEE",
  "value": "75",
  "meaning": "Wake distance (m) from the army front: ≈6.4 s of visible climb before the arena."
 },
 {
  "name": "PILE_SURGE",
  "value": "3",
  "meaning": "Feed multiplier during clash 'advance' (the crest regrows ≈1.2 tiers)."
 },
 {
  "name": "PILE_TIER_T",
  "value": "4",
  "meaning": "E1-seconds needed to strip one tier off all 13 columns. tierHP = 4·E1·Zf·creep/13, ×O at the arena."
 },
 {
  "name": "PILE_VOLLEY_STRIP",
  "value": "2",
  "meaning": "Volley strip multiplier. Strip/column = 2·sw·Dv/(13·tierHP), ≈1.9 tiers for the expected squad."
 },
 {
  "name": "PILE_DY",
  "value": "0.42",
  "meaning": "Tier height (m). Also the zombie-pile tier height."
 },
 {
  "name": "PILE_LEAN",
  "value": "0.10",
  "meaning": "Tower lean back per tier (m). The surge uses −0.8·LEAN (leans forward)."
 },
 {
  "name": "PILE_FX_CAP",
  "value": "24",
  "meaning": "Max live tumblers per pile (army and zombie each)."
 },
 {
  "name": "PILE_RUNNERS",
  "value": "8",
  "meaning": "Max runner sprites crossing the carpet toward the lowest column (non-QLOW, no reduceMotion)."
 },
 {
  "name": "ZPILE_ON",
  "value": "1",
  "meaning": "Zombie pile replaces the horde burst for n ≥ ZPILE_FROM. Set 0 for the classic v3 horde (also the fallback if its acceptance fails)."
 },
 {
  "name": "ZPILE_FROM",
  "value": "11",
  "meaning": "First stage with the zombie pile."
 },
 {
  "name": "ZPILE_TMAX",
  "value": "5",
  "meaning": "Zombie tower cap: Tw = min(5, max(2, 1+floor(0.85·√(n−2)))) → 3 / 4 / 5 at n 11 / 15 / 25."
 },
 {
  "name": "ZPILE_N0 / ZPILE_NK",
  "value": "30 / 1.0",
  "meaning": "Zombie pile bodies Np0 = clamp(round(30 + n), NMIN, NMAX): 41 at n=11, 60 at 30, 75 at ≥45."
 },
 {
  "name": "ZPILE_NMIN / ZPILE_NMAX",
  "value": "36 / 75",
  "meaning": "Body-count clamp (75 = ALIVE_CAP). Lower NMAX to 60 if horde contact rises above +25%."
 },
 {
  "name": "ZPILE_T",
  "value": "1.4",
  "meaning": "Total zombie-pile HP in E(s)-seconds before armour normalisation. Raw 1.0–1.22 E vs v3 horde 1.04–1.21 E."
 },
 {
  "name": "ZPILE_EXP",
  "value": "0.5",
  "meaning": "Share of max zombie armour assumed in unitHP_z (Aexp_z = 1 + 0.15·0.5·(Tw−1))."
 },
 {
  "name": "ZPILE_DRAIN",
  "value": "4.5",
  "meaning": "Seconds for the whole queue to climb after the press starts (sets rho per column)."
 },
 {
  "name": "ZPILE_HEAVY",
  "value": "1.5",
  "meaning": "Climb weight of the heavy lane's 3 columns (the heavy lane is also the good horde-gate side)."
 },
 {
  "name": "ZPILE_SEE",
  "value": "80",
  "meaning": "Press distance (m) from the wall; the intro banner fires at 86 m."
 },
 {
  "name": "ZPILE_BREAK",
  "value": "32",
  "meaning": "Wall bursts at this distance (m); fixes D1's 14 m spike. Rifle gets ≈2.4 s on the pile."
 },
 {
  "name": "ZPILE_FLOOD_T",
  "value": "2.5",
  "meaning": "Flood duration (s): per-tick spawn = count/(FLOOD_T/0.25) = count/10. Ends with the squad ≈9 m from the wall, like v3."
 },
 {
  "name": "WEAPONS[id].pile",
  "value": "rifle [1,1,0], minigun [1,1,0], shotgun [1,1.3,0], rocket [1,1.5,0.5], laser [0.7,1,0], flame [0.8,1.2,0]; PILE_DEF [1,1,0]",
  "meaning": "[aw armour factor, sw strip factor, sn neighbour strip (rocket c±1)]. The zombie pile uses aw, plus sn>0 means 0.3·dmg to c±1."
 },
 {
  "name": "SPR cache clear threshold (code constant)",
  "value": "600 (was 400)",
  "meaning": "New red poses 'T'/'C' add keys. Applied at both SPR.clear sites."
 },
 {
  "name": "Kill switch",
  "value": "{PILE_TMAX:1, ARMY_RATIO_N:0, ZPILE_ON:0}",
  "meaning": "Gameplay identical to v3 (same Math.random stream). Used by regress.mjs and as the A/B baseline."
 }
]

## stage_table
ARMY STAGES
Shown before O. Zf = ZTAB[n%10]. "exp" is a numeric model of the v3 expected bot: r 1.7, O 1.35, giant 4 s, pre-fire 5.5 E1-s (60% in the run on centre columns, 40% leaking past the giant onto edge columns), τ = 10.
- Arena = height at arena arrival (tallest column / edge column).
- Charge = mean / top whole tier when the volley fires.
- Weak = extra fire a weak squad needs vs v3 (r 0.6, 14 s giant); strong (r 2.4) needs ≈3% less at every T ≥ 3.

n | C | R0 v3→new | T | Amax | Aexp | unitHP/E1 v3→new | tierHP/E1 | full wall E1-s | hold/col E1/s (b=1, h=1) | exp arena | exp charge | exp Av | exp Ā/Aexp | crest top | weak extra fire
- n=2 | 54 | 50→50 | 1 | flat (tutorial) | 1 | 0.234→0.234 | – | – | – | – | – | – | – | – | 0%
- n=4 | 83 | 140→140 | 2 | 1.15 | 1.000 | 0.0882→0.0882 | 0.317 | 4.1 | 0.048 | 1.7/1.6 | 1.46 / 2층 | 1.035 | 1.022 | 1 | +7%
- n=6 | 113 | 270→280 | 2 | 1.15 | 1.000 | 0.0419→0.0398 | 0.289 | 3.8 | 0.043 | 1.7/1.5 | 1.46 / 1 | 1.035 | 1.023 | 1 | +7%
- n=8 | 144 | 350→360 | 3 | 1.30 | 1.067 | 0.0290→0.0261 | 0.262 | 6.8 | 0.065 | 2.1/2.0 | 2.00 / 2층 | 1.075 | 1.001 | 1 | +11%
- n=12 | 209 | 499→540 | 3 | 1.30 | 1.067 | 0.0231→0.0194 | 0.295 | 7.7 | 0.074 | 2.2/2.1 | 2.01 / 2층 | 1.076 | 1.001 | 1 | +11%
- n=16 | 277 | 660→750 | 4 | 1.45 | 1.143 | 0.0171→0.0126 | 0.289 | 11.3 | 0.101 | 2.7/2.5 | 2.69 / 3층 | 1.137 | 0.988 | 2 | +14%
- n=22 | 387 | 930→1100 | 4 | 1.45 | 1.143 | 0.0124→0.0086 | 0.295 | 11.5 | 0.103 | 2.7/2.4 | 2.67 / 3층 | 1.135 | 0.986 | 2 | +14%
- n=26 | 465 | 1100→1400 | 5 | 1.60 | 1.218 | 0.0103→0.0061 | 0.289 | 15.0 | 0.130 | 3.2/2.7 | 3.37 / 4층 | 1.220 | 0.992 | 3 | +16%
- n=30 (boss; formula reference for 28/32) | 547 | 1300→1700 | 5 | 1.60 | 1.218 | 0.0097→0.0056 | 0.323 | 16.8 | 0.145 | – | – | – | – | – | –
- n=32 | 589 | 1400→1800 | 5 | 1.60 | 1.218 | 0.0083→0.0048 | 0.295 | 15.4 | 0.133 | 3.1/2.9 | 3.36 / 3층 | 1.217 | 0.990 | 3 | +16%
- n=38 | 722 | 1700→2300 | 6 | 1.75 | 1.292 | 0.0061→0.0031 | 0.262 | 17.0 | 0.144 | 3.7/3.3 | 4.03 / 4층 | 1.313 | 0.999 | 4 | +18%
- n=44 | 864 | 1999→2999 | 6 | 1.75 | 1.292 | 0.0063→0.0028 | 0.317 | 20.6 | 0.174 | 3.5/3.0 | 3.93 / 4층 | 1.297 | 0.989 | 3 | +17%
- n=48 | 963 | 2300→3300 | 6 | 1.75 | 1.292 | 0.0044→0.0021 | 0.262 | 17.0 | 0.144 | 3.7/3.0 | 4.08 / 4층 | 1.320 | 1.006 | 4 | +18%
- n=50 (boss; formula reference for 48/52) | 1014 | 2400→3400 | 6 | 1.75 | 1.292 | 0.0053→0.0026 | 0.323 | 21.0 | 0.178 | – | – | – | – | – | –
- n=52 | 1066 | 2600→3600 | 7 | 1.90 | 1.367 | 0.0044→0.0021 | 0.296 | 23.1 | 0.192 | 3.9/3.4 | 4.60 / 5층 | 1.399 | 1.000 | 4 | +18%
- n=66 | 1457 | 3500→4999 | 7 | 1.90 | 1.367 | 0.0033→0.0015 | 0.294 | 22.9 | 0.191 | – | – | – | – | – | –

T by army stage: 4,6 = 2층 | 8,12,14 = 3층 | 16,18,22,24 = 4층 | 26,28,32,34,36 = 5층 | 38,42,44,46,48 = 6층 | 52+ = 7층.
- The expected player usually sees top = T−1 at the charge.
- A long giant fight (weak squad) reaches 최대 T층.
- A full 7층 column needs ≈20 s of untouched feed.
- Volley strip ≈ 1.9 tiers at r 1.7 / O 1.35.

ZOMBIE PILE (horde segment, n ≥ 11; Np0 before DDA; no-fire spill/stand assumes the heavy lane = 0)
n | Tw | wall | Np0 (v3 horde N) | unitHP_z/E (v3 swarm hp) | raw HP E·Zf (v3) | climb t/s heavy/other | fill to crest heavy/other | no-fire spill / stand→flood
- n=11 | 3 | 1.06 m | 41 (60) | 0.0297 (0.0173) | 1.22 (1.04) | 1.04/0.57 | 1.9/3.5 s | 14 / 27
- n=13 | 3 | 1.06 m | 43 (60) | 0.0283 (0.0184) | 1.22 (1.10) | 1.17/0.66 | 1.7/3.0 s | 16 / 27
- n=16 | 4 | 1.38 m | 46 (60) | 0.0248 (0.0198) | 1.14 (1.19) | 1.30/0.67 | 2.3/4.5 s | 10 / 36
- n=21 | 4 | 1.38 m | 51 (55) | 0.0224 (0.0219) | 1.14 (1.20) | 1.41/0.84 | 2.1/3.6 s | 15 / 36
- n=25 | 5 | 1.70 m | 55 (52) | 0.0196 (0.0233) | 1.08 (1.21) | 1.63/0.82 | 2.4/4.9 s | 11 / 44
- n=30 | 5 | 1.70 m | 60 (49) | 0.0179 (0.0247) | 1.08 (1.21) | 1.76/0.99 | 2.3/4.1 s | 15 / 45
- n=41 | 5 | 1.70 m | 71 (44) | 0.0152 (0.0270) | 1.08 (1.19) | 2.07/1.23 | 1.9/3.3 s | 26 / 45
- n=50 | 5 | 1.70 m | 75 (42) | 0.0144 (0.0283) | 1.08 (1.19) | 2.23/1.27 | 1.8/3.1 s | 30 / 45

Zombie pile timeline (all n):
- Intro banner at 86 m; press at 80 m; queue climbs in 4.5 s.
- Spills start ≈ 2–3 s after the press, around the rifle's 54 m range.
- Wall bursts at 32 m; flood of 2.5 s.
- Rifle has ≈ 2.4 s on the pile, laser 3.1 s, rocket 2.9 s, minigun 1.6 s. Shotgun and flame face spills and flood, the same exposure they have to v3's 46 m burst.
- n < 11, or ZPILE_ON = 0: the classic sandbag burst horde, unchanged.

## balance
CURRENCY: seconds of expected fire.
- E(n,s) = 2·EN·EM·EW; E1 = E(1).
- Arena overshoot O = clamp((squadDPS/E1)^0.7, 1, 2.5) multiplies unitHP and tierHP.

1) ARMY MASS IS NEUTRAL BY CONSTRUCTION
- need = R0 − 0.7·C·soft is unchanged, so the expected squad still meets ≈0.7·C·soft soldiers in the melee whatever armyRatio is.
- Only side effect: the 60% pre-charge floor binds earlier. The maximum pre-kill share of need drops from 0.6·2.4/1.7 = 0.85 to 0.6·3.4/2.7 = 0.76 at the ratio cap.
- So only strong squads (pre-fire > ≈6.4·O E1-s) see '방패벽' sooner; they still win.
- The count label grows: n=52 R0 2,600 → 3,600.

2) ARMOUR NORMALISATION
- A kill at column c costs unitHP·A_c.
- Total kills = Σraw/(Ā·unitHP), where Ā = Σraw/Σ(raw/A) (harmonic, kill-weighted, includes the volley's Av).
- With unitHP = base·Net/(need·Aexp), the expected outcome is v3's exactly when Ā = Aexp.
- Aexp = 1 + 0.15·max(0, 0.5·(T−1) − 0.55). It was fitted to a column-level timeline model of the v3 expected bot:
  - Wake 75 m, so 6.44 s of run press, of which 4.1 s in range.
  - 0.67 s walk-in, 4 s giant.
  - Pre-fire 5.5 E1-s: 60% in the run on the centre lane, 40% leaking past the giant onto the edge columns.
  - Volley 3·r with r = 1.7, O = 1.35; then a 1.2 s advance.
- Modelled expected Ā/Aexp = 1.00 ± 0.015 for T = 3…7 (T = 2: +2.2%, i.e. stages 4/6 are 2% harder, accepted).
- PILE_NETK = 0 ships neutral (judge graft). Every +0.05 later adds ≈ +5% army HP at n ≥ 40.

3) WHO GAINS AND WHO LOSES (model, extra fire needed vs v3)
- Strong (r 2.4, 2.5 s giant): −1% to −4%.
- Expected: ±1.5%.
- Edge (r 0.85, 8 s giant): +5% to +10%.
- Weak (r 0.6, 14 s giant): +7% (n=4), +11% (8–14), +14% (16–24), +16% (26–36), +18% (38–52).
- These weak squads already lose in v3. Pity (+12% DPS per fail) restores the edge band within 1–2 retries, and the fail tip names the cause (tall tower) and the cure (fast giant kill, rocket/laser).
- Fallbacks if army first-try drops too far: PILE_ARMOR 0.12 (spread −20%), then PILE_TAU 12 (shorter piles).

4) FRONT TOUGHNESS (strip pool, independent of count)
- tierHP = 4·E1·Zf·creep·O/13 per column-tier.
- Full wall = 13·(T−1)·tierHP = 4.1 (n=4) … 23 (n=52) E1-s·O.
- Hold-flat DPS per column = b·(T−0.5)/τ·tierHP = 0.05·E1·O (T=2) … 0.19·E1·O (T=7).
- So an expected squad's leaked fire (≈0.3–0.5 E1/s over 2–4 columns) holds a partial notch next to the giant while the rest of the wall towers. A column under constant strip settles at a height proportional to the fire, which makes it readable as an HP gauge.
- Linear feed + armour-independent strip means a unique stable equilibrium and no flicker loops.
- Weapon edges on the volley at T ≥ 5:
  - Laser (aw 0.7): ≈ +7% kills.
  - Rocket (1.5 + 0.5 neighbours): ≈ +5%.
  - Flame (0.8, 1.2): ≈ +6%.
  - Shotgun (1.3): ≈ +2%.
  - All within the 10-point acceptance band.

5) VOLLEY
- strip = 0.5·sw·vs·r/(Zf·creep·O) ≈ 1.9 tiers.
- v = Dv/(unitHP·Av) replaces Dv/unitHP. With Av = 1 (no pile) it is v3.
- Expected Av = 1.035 (T2) … 1.40 (T7), matching Aexp, so v3 volley shares are preserved for the expected squad.

6) ZOMBIE PILE
- Total raw HP Np0·unitHP_z = 1.4·Zf/Aexp_z = 1.22 (Tw3) / 1.14 (Tw4) / 1.08 (Tw5) E-s, vs v3 horde N·0.5·hpw = 1.04–1.21 E-s.
- Killing every body on the pile costs ≈ 1.4 E-s. Spills and flood are unarmoured, so mixed play is ≈ v3.
- DDA (count/EN)^0.3 is applied at the press exactly as v3 does at the burst. Gates, nu and the stage economy are untouched.
- The body count grows 41 → 75 (v3 60 → 42), so contact per escaped body (0.5% of squad, min 1) is the risk. Acceptance: horde-segment contact loss within ±25% of v3 per stage band.
- Knob order if it fails: ZPILE_NK 0.6 / ZPILE_NMAX 60, then ZPILE_T, then ZPILE_BREAK 36.
- The break at 32 m with a 2.5 s flood reproduces v3's 46 m / 4 s closing profile. D1's 14 m / 1.5 s spike, and its 8 m short-weapon fallback, are removed.

7) EXPECTED CAMPAIGN EFFECT (targets, verified by the harness)
- Expected bot reaches ≥ st50 in 60 runs (v3 53).
- Army first-try ≥ 80% (v3 19/22 ≈ 86%).
- Boss first-try within ±3 points.
- center policy ≥ st17 (v3 19); nododge ≥ st43 (v3 46).
- With the kill switch: bit-identical to v3.

## rendering
ARMY: drawArmy back to front (p4 drawArmy; one entity in the z-sorted list)

1. Carpet impostor (existing quad + ≤28 helmet stripes), with a surge scroll.
- Stripe z = z0 + step·r − off, where off = (t·sv) % step.
- sv = 1.5 m/s at press 1, 6 m/s at press 2, 0 otherwise or with reduceMotion.
- Stripes with z < z0 are skipped. The whole rear visibly flows toward the front at zero sprite cost.

2. Runners ("그 뒤에서 몰려와서").
- Shown only while press > 0, not QLOW, not reduceMotion, and when there are carpet rows.
- Count: nR = min(PILE_RUNNERS 8, ceil(count/150)).
- drawRedman walking sprites at y = 0.45 (half-sunk in the helmet layer).
- x = colX(lowest column) + ((i%3) − 1)·0.45. So the rear visibly pours into the dent you are shooting (visual refill graft).
- z runs from the carpet back z1 to its front z0 with f = (t·sp + 0.37i) % 1; sp = 0.4, or 1.2 in the surge.

3. Back ranks, rows sprRows−1 … 1.
- sprRows = PL ? max(QLOW ? 1 : 2, (QLOW ? 3 : 7) − (top−1)) : (QLOW ? 3 : 7). Tall piles hide the ranks behind them, so the budget moves from hidden ranks to visible tiers.
- Row x stagger is swapped: even rows +0.5, odd rows +0. Row 0 now sits on colX (fixes v3's 0.2 m left shift).

4. drawPile.
- Sprite height: hp = round(0.66·P(0,0,ar.z).s), whole-pixel quantisation, one height for the whole front.
- Climbers: for each column with frac > 0.15 and h < capEff, a pose-'C' body at y = PILE_DY·(floor + frac − 1), z = ar.z + lean·floor + 0.5·(1 − frac). It rises up the back, its head popping over the top. Purely derived from h; QLOW only draws columns 4–8.
- Tiers: k from top down to 2 when lean ≥ 0, or 2 up to top in the surge. For each column with floor(h) ≥ k: P(colX(c) + (k even ? 0.2·sign(6−c) : 0), PILE_DY·(k−1), ar.z + lean·(k−1)).
  - Pose 'T' (spear, no shadow) on the column's top body; pose 'C' (crouched, arms bracing, no spear/shield/shadow) below it.
  - Plated 'B' variant for k ≥ 3, so taller visibly means armoured.
  - Phase ((7c + k + floor(3t)) % 3) − 1 makes the pile breathe. During the surge the phase is 0 to limit SPR keys while ar.z moves.

5. Row 0 (tier 1), drawn after the pile so heads overlap the lower legs.

6. Tumblers (≤24).
- redSprite(hp, 0, false, 'C') stamped with save → translate → rotate(rot) → drawImage → restore, alpha = life·2.
- QLOW or hp < 5: an unrotated 2-rect body.

7. Flash rectangle up to y = 1.0 + PILE_DY·(top−1).

8. Label, stashed in ar.lbl and drawn in drawArmyLabel() after drawFx (overlay pass, so the giant never hides it).
- bigNum(count) at P(0, max(2.1, 0.66 + PILE_DY·(top−1) + 0.9), ar.z + 0.4·depth).
- pill(`${top}층` + (climbing ? ' ▲' : '')) under it: size clamp(fs·0.42, 11, 20), background 'rgba(122,26,26,.92)', text '#ffd34d'.
- render() clears g.army.lbl before drawEntities, so an off-screen army leaves no stale label.

BUDGET (non-QLOW): rows 13·R + pile ≤ 13·(top−1) + climbers ≤ 13 + runners ≤ 8 + tumblers ≤ 24.
- top 1 → 91 + 0 + 13 + 8 + 24 = 136; top 7 → 26 + 78 + 13 + 8 + 24 = 149.
- Always ≤ 151, under the ~200 cap.
- QLOW: rows ≥ 13 + pile 2-rect bodies + 5 climbers + 24 unrotated tumblers.

SPRITE CACHE
- redSprite(h, ph, big, pose='') key = 'red' + pose + (big ? 'B' : '') + ph + (QLOW ? 'n' : '') + h + '@' + DPR. The v3 key is unchanged for pose ''.
- One pile height per frame gives ≤ 3 poses × 2 plates × 3 phases = 18 keys (4 in the surge).
- SPR.clear threshold rises from 400 to 600 at both sites.

FAR LOD: below 5 px, drawPileMan uses the 2-rect path. During the 75 m approach the pile reads as a stepped red ridge with a grey helmet line growing taller, and the '2층!' floaters (min 16 px) mark each step.

BEAMS: drawBeams uses y = lerp(0.9, b.y1 ?? 0.9, k) + sin(πk)·1.4, so the bolts strike the tower tops. Old beams without y1 are unchanged.

HUD
- Boss phase, when neither enraged nor enrWarn: #hEnr shows '적 전열 {top}층' + ' ▲' while climbing (hazard colour).
- Clash bar: '적군 · 돌격 · {top}층'.
- Menu card: '최대 T층'.
- Start hint: '· 최대 T층'.

ZOMBIE PILE (drawObj → drawZPile; the sandbag wall at wallZ is drawn after it because it is nearer)
- Queue: ≤18 bodies (9 in QLOW) in two ground rows at z + 0.6 and + 1.2. Their heads peek over the wall.
- Climbers: while queue > 0, at y = PILE_DY·(floor + frac − 1), z + 0.4·(1 − frac).
- Standing bodies: k = 1 … top, bottom first, because tiers lean 0.12 m per tier toward the wall, i.e. nearer the camera. Even tiers shift 0.15 m toward the centre.
- Desert body: drawZomBody, the swarm rect look (SHIRTS shirt, green head, red eye line) with two raised green arms (World War Z reach). Rects only, no cache.
- Castle body: drawPileMan(hr, ph, k ≥ 3, top ? 'T' : 'C').
- Spill warning: a blinking red ▼ over full columns whose next climber is more than halfway up.
- Tumblers: green-headed rect bodies in desert, red sprites in castle.
- Label: bigNum(count) with a green ('#5fa83a') under-stroke (red in castle) above the crest, plus a '{top}층' pill.
- Sandbag wall: drawWallBags loops o.rows (Tw) rows instead of 3.
- Spilled zombies hop: drawEntities passes y = e.o.hy || 0 for zombies.
- Budget: 45 + 9 + 18 + 24 = 96 ops.

reduceMotion: no tumbler spin or flight (bursts only), no runners, no carpet scroll. QLOW also drops runners and draws bodies as 2-rects.

## implementation_steps
[
 {
  "where": "Workflow setup (scratchpad)",
  "change": "cp -r scratchpad/v3 scratchpad/v4; edit only v4/p1–p5; rebuild with: cat v4/p1.html v4/p2.js v4/p3.js v4/p4.js v4/p5.js > /home/user/toproad/index.html.\nKeep scratchpad/v3.html (identical to the v3 index.html) as the A/B baseline.\nPart line = index line − offset: p1 0, p2 591, p3 1847, p4 2373, p5 3609."
 },
 {
  "where": "p1 L301 (index L301) K object, after `RED_SQUAD: [0.25, 0.55], RED_SQUAD_SPD: 1.2,`",
  "change": "Insert:\n  ARMY_RATIO_N: 0.025, ARMY_RATIO_MAX: 3.4,\n  PILE_TMAX: 7, PILE_TK: 0.85, PILE_ARMOR: 0.15, PILE_EXP: 0.5, PILE_EXP0: 0.55, PILE_NETK: 0,\n  PILE_TAU: 10, PILE_OVER: 0.5, PILE_SEE: 75, PILE_SURGE: 3, PILE_TIER_T: 4, PILE_VOLLEY_STRIP: 2,\n  PILE_DY: 0.42, PILE_LEAN: 0.10, PILE_FX_CAP: 24, PILE_RUNNERS: 8,\n  ZPILE_ON: 1, ZPILE_FROM: 11, ZPILE_TMAX: 5, ZPILE_N0: 30, ZPILE_NK: 1.0, ZPILE_NMIN: 36, ZPILE_NMAX: 75,\n  ZPILE_T: 1.4, ZPILE_EXP: 0.5, ZPILE_DRAIN: 4.5, ZPILE_HEAVY: 1.5, ZPILE_SEE: 80, ZPILE_BREAK: 32, ZPILE_FLOOD_T: 2.5,"
 },
 {
  "where": "p1 L311 (index L311) after `const LANES = [-2, 0, 2];`; and p4 L1143 (index L3516)",
  "change": "Add `const ARMY_COLS = 13, ZCOLS = 9;` in p1.\nDELETE `const ARMY_COLS = 13;` at p4 L1143, otherwise it is a duplicate const SyntaxError."
 },
 {
  "where": "p1 L326-331 (index L326-331) WEAPONS entries + after WORDER L332",
  "change": "Append to each entry:\n- rifle: `pile: [1, 1, 0]`\n- minigun: `pile: [1, 1, 0]`\n- shotgun: `pile: [1, 1.3, 0]`\n- rocket: `pile: [1, 1.5, 0.5]`\n- laser: `pile: [0.7, 1, 0]`\n- flame: `pile: [0.8, 1.2, 0]`\nAfter WORDER add: `const PILE_DEF = [1, 1, 0];`"
 },
 {
  "where": "p1 after L450 (index L450, `const themeOf = …`)",
  "change": "Add:\nconst armySoft = n => n <= 2 ? 0.4 : n <= 4 ? 0.7 : 1;\nconst armyRatio = n => Math.min(K.ARMY_RATIO_MAX, K.ARMY_RATIO + K.ARMY_RATIO_N * Math.max(0, n - 4));\nconst pileT = n => n <= 2 ? 1 : Math.max(1, Math.min(K.PILE_TMAX, 1 + Math.floor(K.PILE_TK * Math.sqrt(n - 2))));\nconst pileAexp = n => 1 + K.PILE_ARMOR * Math.max(0, K.PILE_EXP * (pileT(n) - 1) - K.PILE_EXP0);\nconst pileNet = n => 1 + K.PILE_NETK * ramp(n, 20);\nconst zWallT = n => Math.min(K.ZPILE_TMAX, Math.max(2, 1 + Math.floor(K.PILE_TK * Math.sqrt(Math.max(0, n - 2)))));\nconst hash01 = k => { const s = Math.sin(k * 12.9898) * 43758.5453; return s - Math.floor(s); };\nconst colX = (c, nc) => -ROAD + 0.35 + (2 * ROAD - 0.7) * (c + 0.5) / nc;\nconst pileCol = (x, nc) => clamp(Math.floor((x + ROAD - 0.35) / (2 * ROAD - 0.7) * nc), 0, nc - 1);\nconst colBias = (c, nc, seed) => (1.25 - 0.5 * Math.abs(c - (nc - 1) / 2) / ((nc - 1) / 2)) * (0.85 + 0.3 * hash01(seed + c));\nROAD (L306) and ramp (L235) are already declared above."
 },
 {
  "where": "p2 L14-24 (index L605-615) SEGNAME / SEGHINT",
  "change": "SEGNAME: add `zpile: '좀비 탑'`.\nSEGHINT: add `zpile: '좀비가 벽을 타고 쌓여요 · 꼭대기를 쏴서 넘어오지 못하게'`.\nThe 'intro' event (runEvent L1481) then shows '신규 기믹 · 좀비 탑' once (themed for castle)."
 },
 {
  "where": "p2 L332-337 (index L923-928) genStage special(), `if (p.type === 'horde') {`",
  "change": "Keep `const heavy = r() < 0.5 ? 0 : 2;` and the N line exactly (same RNG draws). Then:\nif (K.ZPILE_ON && n >= K.ZPILE_FROM) {\n  const Tw = zWallT(n), wallZ = z0 + 46;\n  const Np = clamp(Math.round(K.ZPILE_N0 + K.ZPILE_NK * n), K.ZPILE_NMIN, K.ZPILE_NMAX);\n  const unitHP = E * K.ZPILE_T * Zf(n) * creep(n) / (Np * (1 + K.PILE_ARMOR * K.ZPILE_EXP * (Tw - 1)));\n  const wall = { type: 'sandbag', x: 0, z: wallZ, hw: ROAD, h: 0.32 * Tw + 0.1, rows: Tw, hittable: false, dead: false, flash: 0 };\n  objs.push(wall);\n  objs.push({ type: 'zpile', x: 0, z: wallZ + 0.9, hw: ROAD, hittable: true, dead: false, flash: 0, wall, wallZ, Tw, heavy, EN, unitHP,\n    tiers: new Float32Array(ZCOLS).fill(1), acc: new Float32Array(ZCOLS), rho: new Float32Array(ZCOLS),\n    w: Float32Array.from({ length: ZCOLS }, (_, c) => (0.85 + 0.3 * hash01(97 * n + c)) * (Math.floor(c / 3) === heavy ? K.ZPILE_HEAVY : 1)),\n    queue: Np - ZCOLS, count: Np, max: Np, press: false, cleared: false, killed: 0, spilled: 0, flooded: 0, spillT: -9, fx: [] });\n  seg.type = 'zpile';\n} else {\n  /* the existing sandbag push and 'horde' event, unchanged */\n}\nKeep `gatePair(z0 + 64, { horde: true, side: heavy === 2 ? 1 : -1 });` after both branches. E is the special() local M.E(s)."
 },
 {
  "where": "p2 L395-396 (index L986-987) genStage army config",
  "change": "const soft = armySoft(n);\nconst army = kind === 'army' ? { R0: pretty(armyRatio(n) * M.C * soft), soft, T: pileT(n) } : null;\nThe operation order equals v3 when ARMY_RATIO_N = 0."
 },
 {
  "where": "p2 L406-410 (index L997-1001) makeArmy",
  "change": "function makeArmy(n, L) {\n  const M = L.M, R0 = L.boss.army.R0, T = pileT(n);\n  const need = Math.max(1, R0 - (1 - K.ARMY_MARGIN) * M.C * L.boss.army.soft);\n  const base = M.E(1) * K.ARMY_FIRE_T * Zf(n) * creep(n);\n  const ar = { count: R0, max: R0, z: L.len + K.HOLD_GAP + K.ARMY_GAP, unitHP: base / need, acc: 0, flash: 0, shown: R0, pile: null };\n  if (T > 1) {\n    ar.unitHP = base * pileNet(n) / (need * pileAexp(n));\n    ar.pile = { nc: ARMY_COLS, T, h: new Float32Array(ARMY_COLS).fill(1), h0: new Float32Array(ARMY_COLS), hT: new Float32Array(ARMY_COLS),\n      b: Float32Array.from({ length: ARMY_COLS }, (_, c) => colBias(c, ARMY_COLS, 13 * n)),\n      tierHP: K.PILE_TIER_T * M.E(1) * Zf(n) * creep(n) / ARMY_COLS,\n      press: 0, woke: false, top: 1, peak: 1, climb: false, fx: [], dropT: new Float32Array(ARMY_COLS).fill(-9), raw: 0, eff: 0, hardT: -9 };\n  }\n  return ar;\n}\nWith T = 1, unitHP = base/need is bit-identical to v3."
 },
 {
  "where": "p2 L648-654 (index L1239-1245) aimAt objs loop",
  "change": "Right after `if (dz < 0.5 || dz > W.range || dz >= best) continue;` insert:\n  if (o.type === 'zpile') { best = dz; vx = 0; continue; }\nShots at the zombie pile go straight, so the squad's lane is its target."
 },
 {
  "where": "p2 after L762 (index L1353, end of armyFloor): new helpers",
  "change": "const capEff = ar => ar.count >= 2 * ar.pile.nc ? Math.min(ar.pile.T, Math.floor(ar.count / ar.pile.nc)) : 1;\nfunction pileTumble(fx, x, y, z, vz, cols) {\n  if (reduceMotion || fx.length >= K.PILE_FX_CAP) { burst(x, y + 0.4, z, 2, cols, 2.5); return; }\n  fx.push({ x, y, z, vx: rand(-1.5, 1.5), vy: rand(2.5, 4), vz, rot: 0, vr: rand(-6, 6), life: 1.2, cols });\n}\nfunction stepTumblers(fx, dt) {\n  for (let i = fx.length - 1; i >= 0; i--) {\n    const f = fx[i];\n    f.vy -= 14 * dt; f.x += f.vx * dt; f.y += f.vy * dt; f.z += f.vz * dt; f.rot += f.vr * dt; f.life -= dt;\n    if (f.y <= 0 || f.life <= 0) { burst(f.x, 0.3, f.z, 3, f.cols, 2.5); fx.splice(i, 1); }\n  }\n}\nfunction pileStrip(ar, c, d, dir) {\n  const P = ar.pile, h0 = P.h[c], h1 = Math.max(1, h0 - d);\n  P.h[c] = h1;\n  const lost = Math.floor(h0) - Math.floor(h1);\n  if (lost > 0 && G.t - P.dropT[c] > 0.12) {\n    P.dropT[c] = G.t;\n    for (let k = 0; k < Math.min(lost, 3); k++) { const tier = Math.floor(h0) - 1 - k; pileTumble(P.fx, colX(c, P.nc), K.PILE_DY * tier, ar.z + K.PILE_LEAN * tier, dir * rand(1, 2), RED); }\n    sfx('pop');\n  }\n}\nfunction pickCol(P) {\n  let s = 0;\n  for (let c = 0; c < P.nc; c++) s += P.h[c] * P.h[c];\n  let x = Math.random() * s;\n  for (let c = 0; c < P.nc; c++) if ((x -= P.h[c] * P.h[c]) <= 0) return c;\n  return P.nc - 1;\n}\nAlso add hitZPile(o, dmg, b) as specified in rules J5:\n- inner hitCol(c, raw) does: step-up; nearest standing column; A = 1 + pw[0]*K.PILE_ARMOR*(Math.floor(o.tiers[c]) - 1); o.acc[c] += raw / A; kill loop with pileTumble(o.fx, colX(c, ZCOLS), K.PILE_DY * Math.floor(o.tiers[c]), o.z, rand(1, 2), castleOn() ? RED : GOO).\n- Call hitCol(pileCol(b.x, ZCOLS), dmg); if pw[2], also hitCol(c ± 1, 0.3 * dmg).\n- Set o.flash = 0.06.\n- On count <= 0: o.cleared = true; o.hittable = false; burst(0, 1, o.z, 30, castleOn() ? RED : GOO, 5); floatText(0, 2.2, o.z, themed('좀비 탑 붕괴!'), '#ffc21a', 1.1, false); sfx('crate').\nRED (L1346) and GOO are in scope. castleOn (p4 L905) and themed (p2) resolve at call time."
 },
 {
  "where": "p2 L763-777 (index L1354-1368) hitArmy: replace its first two lines",
  "change": "const raw = dmg * (b.splash ? 1.6 : 1), P = ar.pile;\nlet eff = raw;\nif (P) {\n  const c = pileCol(b.x, P.nc), pw = (WEAPONS[b.kind] || {}).pile || PILE_DEF;\n  const A = 1 + pw[0] * K.PILE_ARMOR * (P.h[c] - 1);\n  eff = raw / A; P.raw += raw; P.eff += eff;\n  pileStrip(ar, c, pw[1] * dmg / P.tierHP, 1);\n  if (pw[2]) { if (c > 0) pileStrip(ar, c - 1, pw[2] * dmg / P.tierHP, 1); if (c < P.nc - 1) pileStrip(ar, c + 1, pw[2] * dmg / P.tierHP, 1); }\n  if (A >= 1.3) {\n    if (Math.random() < 0.25) burst(b.x, 0.6 + K.PILE_DY * (P.h[c] - 1), ar.z, 1, ['#e8edf2', '#9aa0a8'], 2, 0.07);\n    if (A >= 1.45 && G.t - P.hardT > 1.5) { P.hardT = G.t; floatText(colX(c, P.nc), 1.3 + K.PILE_DY * (P.h[c] - 1), ar.z, '단단!', '#c9d3dc', 0.7, false); }\n  }\n}\nar.acc += eff;\nar.dmg = (ar.dmg || 0) + raw;\nThe rest (floor, 방패벽 and kills) is unchanged. In the kill burst use y = 0.8 + (P ? K.PILE_DY * (P.top - 1) : 0)."
 },
 {
  "where": "p2 L779 (index L1370) hitObj, first line after `if (o.dead) return;`",
  "change": "if (o.type === 'zpile') { hitZPile(o, dmg, b); return; }"
 },
 {
  "where": "p2 L1003 (index L1594) updateObjs: new case before `case 'redsquad': {`",
  "change": "case 'zpile': {\n  const dz = o.wallZ - g.dist, sdt = g.halt ? 0 : dt;\n  stepTumblers(o.fx, dt);\n  if (!o.press && dz <= K.ZPILE_SEE) {\n    o.press = true;\n    const D = clamp(Math.pow(g.count / Math.max(1, o.EN), K.DDA_EXP), K.DDA_MIN, K.DDA_MAX);\n    o.queue = Math.round(o.queue * D);\n    let s = 0; for (let c = 0; c < ZCOLS; c++) s += Math.floor(o.tiers[c]);\n    o.count = o.max = s + o.queue;\n    let W = 0; for (let c = 0; c < ZCOLS; c++) W += o.w[c];\n    for (let c = 0; c < ZCOLS; c++) o.rho[c] = o.queue * o.w[c] / (W * K.ZPILE_DRAIN);\n  }\n  if (o.press && !o.cleared) {\n    for (let c = 0; c < ZCOLS; c++) {\n      if (o.queue > 0 && o.tiers[c] < o.Tw + 1) {\n        const f0 = Math.floor(o.tiers[c]);\n        o.tiers[c] += o.rho[c] * sdt;\n        if (Math.floor(o.tiers[c]) > f0) { if (o.queue > 0) o.queue--; else o.tiers[c] = f0 + 0.999; }\n      }\n      if (o.tiers[c] >= o.Tw + 1) {\n        const zb = spawnZombie('swarm', colX(c, ZCOLS) + rand(-0.15, 0.15), o.wallZ - 0.7, 2 * o.unitHP, { hopT: 0.35, hop0: o.wall.h });\n        if (zb) { o.tiers[c] -= 1; o.count--; o.spilled++; if (g.t - o.spillT > 1) { o.spillT = g.t; floatText(colX(c, ZCOLS), o.wall.h + 1.2, o.wallZ, '넘어온다!', '#ff6d7c', 0.8, false); } }\n        else o.tiers[c] = o.Tw + 1;\n      }\n    }\n    if (o.queue <= 0) for (let c = 0; c < ZCOLS; c++) o.tiers[c] = Math.floor(o.tiers[c]);\n    if (o.count <= 0) { o.cleared = true; o.hittable = false; }\n  }\n  if (dz <= K.ZPILE_BREAK) {\n    o.wall.dead = true;\n    burst(0, 0.6, o.wallZ, 40, ['#c9b07a', '#bba16b', '#8a7a52'], 7, 0.18);\n    g.shake = Math.max(g.shake, 8); sfx('boom');\n    if (o.count > 0) { g.hordes.push({ t: 0, acc: 0, left: o.count, per: o.count / (K.ZPILE_FLOOD_T / 0.25), heavy: o.heavy, z: o.wallZ, hp: 2 * o.unitHP }); o.flooded = o.count; callout('좀비 떼!', 1.0); }\n    o.dead = true;\n    g.stats.zpile = { N: o.max, Tw: o.Tw, killed: o.killed, spilled: o.spilled, flooded: o.flooded };\n  }\n  break;\n}"
 },
 {
  "where": "p2 L1051 (index L1642) updateZombies, after `zb.flash = Math.max(0, zb.flash - dt);`",
  "change": "if (zb.hopT > 0) { zb.hopT -= dt; const k = 1 - Math.max(0, zb.hopT) / 0.35; zb.hy = zb.hop0 * (1 - k) + 0.6 * Math.sin(Math.PI * k); } else if (zb.hy) zb.hy = 0;\nThis is a no-op for every v3 zombie."
 },
 {
  "where": "p3 L23 (index L1870) startArena",
  "change": "After `if (g.army) g.army.unitHP *= O;` add:\nif (g.army && g.army.pile) g.army.pile.tierHP *= O;"
 },
 {
  "where": "p3 L264-279 (index L2111-2126) startCharge",
  "change": "Keep the phase, zombie clear, vs and `g.clash = { st: 'volley' };` lines. Then:\nconst P = ar.pile, Dv = vs * squadDPS();\nlet Av = 1, drops = 0, hs = 0;\nif (P) {\n  const pw = WEAPONS[g.weapon.id].pile, strip = K.PILE_VOLLEY_STRIP * pw[1] * Dv / (P.nc * P.tierHP);\n  let As = 0;\n  for (let c = 0; c < P.nc; c++) {\n    P.h0[c] = P.h[c]; P.hT[c] = Math.max(1, P.h[c] - strip);\n    As += 1 + pw[0] * K.PILE_ARMOR * ((P.h0[c] + P.hT[c]) / 2 - 1);\n    hs += P.h[c];\n    if (Math.floor(P.h0[c]) - Math.floor(P.hT[c]) >= 1) drops++;\n  }\n  Av = As / P.nc;\n}\nconst v = Math.max(0, Math.min(ar.count - armyFloor(ar), Math.floor(Dv / (ar.unitHP * Av))));\nKeep the g.clash object and the g.stats.charge object unchanged. Then:\nif (P) {\n  g.stats.charge.pile = { T: P.T, h0: +(hs / P.nc).toFixed(2), top: P.top, Av: +Av.toFixed(3), Apre: +(P.eff ? P.raw / P.eff : 1).toFixed(3), aexp: +pileAexp(g.stage).toFixed(3) };\n  P.raw += Dv; P.eff += Dv / Av;\n  g.stats.charge.pile.A = +(P.raw / P.eff).toFixed(3);\n  if (drops >= 3) floatText(0, 1.8 + K.PILE_DY * (P.top - 1), ar.z, '탑 붕괴!', '#5cc8ff', 1.2, false);\n}\nKeep the ar.dmg, caption, shake, sfx and vibrate lines."
 },
 {
  "where": "p3 L298-307 (index L2145-2154) updateClash volley beam loop",
  "change": "Inside `for (; c.beamT <= 0; c.beamT += 0.035)`, keep `const d = g.dims, f = FORM[(Math.random() * d.m) | 0];` first. Then:\nlet tx, tz, ty = 0.5;\nif (ar.pile) {\n  const P = ar.pile, cc = pickCol(P);\n  tx = colX(cc, P.nc) + rand(-0.15, 0.15);\n  ty = K.PILE_DY * (P.h[cc] - 1) + 0.6;\n  tz = ar.z + K.PILE_LEAN * (P.h[cc] - 1);\n} else { tx = rand(-ROAD + 0.2, ROAD - 0.2); tz = ar.z + rand(0, 2.5); }\nPush the beam with `y1: ar.pile ? ty : undefined` and the same seed: Math.random() * 1000. Burst at (tx, ty, tz).\nWithout a pile the Math.random call order is exactly v3's."
 },
 {
  "where": "p3 after armyDown (index L2137 / p3 L290): new pileCrash; and p3 L316 (index L2163) melee trigger",
  "change": "function pileCrash(ar) {\n  const g = G, P = ar.pile;\n  let top = 1, sum = 0;\n  for (let c = 0; c < P.nc; c++) { sum += P.h[c]; top = Math.max(top, Math.floor(P.h[c])); }\n  for (let k = top; k >= 2; k--) for (let c = 0; c < P.nc; c++) if (Math.floor(P.h[c]) >= k) pileTumble(P.fx, colX(c, P.nc), K.PILE_DY * (k - 1), ar.z, rand(-7, -4), RED);\n  P.h.fill(1); P.top = 1;\n  g.shake = Math.max(g.shake, 14 + top);\n  if (top >= 2) floatText(0, 1.6 + K.PILE_DY * (top - 1), ar.z - 1, '와르르!', '#ff6d7c', 1.3, false);\n  const pc = g.stats.charge && g.stats.charge.pile;\n  if (pc) { pc.crest = +(sum / P.nc).toFixed(2); pc.crestTop = top; pc.A = +(P.raw / P.eff).toFixed(3); }\n}\nAt the end of the existing melee-trigger block (after `g.shake = 14;`), append `if (ar.pile) pileCrash(ar);`."
 },
 {
  "where": "p3 before L406 (index L2253, '// ---------- main update'): new updateArmyPile; and p3 L442 (index L2289)",
  "change": "function updateArmyPile(dt) {\n  const g = G, ar = g.army;\n  if (g.phase !== 'clash') ar.flash = Math.max(0, ar.flash - dt);\n  const P = ar.pile;\n  if (!P) return;\n  const st = g.clash ? g.clash.st : null;\n  let press = 0;\n  if (g.phase === 'run' || g.phase === 'boss') press = P.woke || ar.z - g.dist <= K.PILE_SEE ? 1 : 0;\n  else if (g.phase === 'clash' && st === 'advance') press = K.PILE_SURGE;\n  if (press && !P.woke) {\n    P.woke = true;\n    if (!save.seen.pile) { save.seen.pile = 1; persist(); banner('적이 쌓여요!', '높이 쌓일수록 단단해져요 · 장군을 빨리 쓰러뜨리세요', 2.2, 1); }\n    else callout('적군이 몰려온다!', 1.2);\n  }\n  P.press = press;\n  const cap = capEff(ar);\n  let top = 1, cTop = 6, climb = false;\n  for (let c = 0; c < P.nc; c++) {\n    if (g.phase === 'clash' && st === 'volley') {\n      const want = P.h0[c] + (P.hT[c] - P.h0[c]) * clamp(g.clash.t / K.VOLLEY_T, 0, 1);\n      if (P.h[c] > want) pileStrip(ar, c, P.h[c] - want, 1);\n    } else if (press) P.h[c] = Math.min(cap, P.h[c] + press * P.b[c] * (cap + K.PILE_OVER - P.h[c]) / K.PILE_TAU * dt);\n    if (P.h[c] > cap) pileStrip(ar, c, P.h[c] - cap, 1);\n    if (press && P.h[c] < cap - 0.02) climb = true;\n    if (Math.floor(P.h[c]) > top) { top = Math.floor(P.h[c]); cTop = c; }\n  }\n  P.top = top; P.climb = climb;\n  if (press && top > P.peak) {\n    P.peak = top;\n    floatText(colX(cTop, P.nc), K.PILE_DY * (top - 1) + 1.4, ar.z, top >= P.T ? `최대 ${P.T}층!` : `${top}층!`, '#ff6d7c', 1.0 + 0.1 * top, false);\n    sfx('stomp'); g.shake = Math.max(g.shake, 3);\n  }\n  stepTumblers(P.fx, dt);\n}\nIn update(), right after `updateObjs(dt);` (p3 L442) add:\nif (g.army && g.army.count > 0) updateArmyPile(dt);"
 },
 {
  "where": "p4 L344 and p4 L1042 (index L2717, L3415)",
  "change": "`if (SPR.size > 400) SPR.clear();` becomes `if (SPR.size > 600) SPR.clear();` at both sites."
 },
 {
  "where": "p4 L1038-1090 (index L3411-3463) redSprite / drawRedRaw / new drawPileMan / drawZomBody",
  "change": "redSprite(h, ph, big, pose = ''): key = 'red' + pose + (big ? 'B' : '') + ph + (QLOW ? 'n' : '') + h + '@' + DPR; call drawRedRaw(ox, oy, h, ph, big, !QLOW, pose).\n\ndrawRedRaw(x, y, h, st, big, shadow, pose = ''):\n- shadow only if (shadow && !pose).\n- const C = pose === 'C'.\n- l1 = l2 = C ? h * 0.22 : (existing).\n- After the two leg rects: `if (C) y += h * 0.12;`.\n- Skip the spear and the round shield when C.\n- When C, after the sleeves draw raised arms: ctx.fillStyle = '#a3141c'; ctx.fillRect(x - w*0.62, y - h*1.16, w*0.16, h*0.44); ctx.fillRect(x + w*0.46, y - h*1.16, w*0.16, h*0.44); then skin hands '#f1c7a0' as circles of r w*0.1 at (x ± w*0.54, y - h*1.16).\n- Pose 'T' = the v3 look without a shadow.\n\nAdd:\nfunction drawPileMan(x, y, h, ph, plated, pose) {\n  if (h < 2) return;\n  if (h < 5 || QLOW) { const w = h * 0.46; ctx.fillStyle = plated ? '#b0262c' : '#e0282e'; ctx.fillRect(x - w*0.5, y - h*0.8, w, h*0.8); ctx.fillStyle = '#9aa0a8'; ctx.fillRect(x - w*0.36, y - h*1.08, w*0.72, h*0.3); return; }\n  const s = redSprite(h, ph, plated, pose);\n  ctx.drawImage(s.c, x - s.ox, y - s.oy, s.w, s.h);\n}\nfunction drawZomBody(x, y, h, shirt) {\n  const w = h * 0.46;\n  ctx.fillStyle = SHIRTS[shirt]; ctx.fillRect(x - w*0.45, y - h*0.8, w*0.9, h*0.8);\n  ctx.fillStyle = '#8fbf5a'; ctx.fillRect(x - w*0.6, y - h*1.22, w*0.18, h*0.5); ctx.fillRect(x + w*0.42, y - h*1.22, w*0.18, h*0.5);\n  circle(x, y - h*0.9, w*0.38); ctx.fill();\n  ctx.fillStyle = '#ff3b30'; ctx.fillRect(x - w*0.2, y - h*0.95, w*0.4, Math.max(1, h*0.05));\n}"
 },
 {
  "where": "p4 L1144-1196 (index L3517-3569) drawArmy rework + new drawPile",
  "change": "Implement the rendering order 1-8:\n- PL = ar.pile, top = PL ? PL.top : 1.\n- sprRows = Math.min(rows, PL ? Math.max(QLOW ? 1 : 2, (QLOW ? 3 : 7) - (top - 1)) : (QLOW ? 3 : 7)).\n- Carpet stripe loop: step = (z1 - z0) / nr; sv = PL && PL.press && !reduceMotion ? (PL.press > 1 ? 6 : 1.5) : 0; off = sv ? (t * sv) % step : 0; z = z0 + step * r - off; skip z < z0.\n- Runners inside the carpet block (spec in rendering).\n- Turn the row loop into a local row(r). Its fx uses (i + (r & 1 ? 0 : 0.5) + (cols - inRow) / 2) / cols.\n- Draw order: rows r = sprRows-1 .. 1, then `if (PL) drawPile(ar, PL, t)`, then row(0), then `if (PL && PL.fx.length) drawTumblers(PL.fx, pileH(ar), false)`.\n- Flash rect top = 1.0 + K.PILE_DY * (top - 1).\n- Replace the final bigNum with: ar.lbl = { x: q.x, y: q.y, fs: clamp(q.s * 0.75, 16, 54), top, climb: !!(PL && PL.climb) }, where q = P(0, PL ? Math.max(2.1, 0.66 + K.PILE_DY * (top - 1) + 0.9) : 2.1, ar.z + depth * 0.4) and zf < FAR - 4.\n\nAdd `const pileH = ar => { const p = P(0, 0, ar.z); return p ? Math.round(0.66 * p.s) : 0; };`\n\ndrawPile(ar, PL, t):\n- hp = pileH(ar); lean = PL.press > 1 ? -0.8 * K.PILE_LEAN : K.PILE_LEAN; cap = capEff(ar); tick = Math.floor(t * 3); ctx.globalAlpha = fade(P(0, 0, ar.z).dz).\n- Climbers per the rendering spec.\n- Tiers: for kk in 0..top-2, k = lean >= 0 ? top - kk : 2 + kk; for each column c with Math.floor(PL.h[c]) >= k: drawPileMan at P(colX(c, 13) + (k % 2 === 0 ? 0.2 * Math.sign(6 - c) : 0), K.PILE_DY * (k - 1), ar.z + lean * (k - 1)), with ph = PL.press > 1 ? 0 : ((7 * c + k + tick) % 3) - 1, plated = k >= 3, pose = k === Math.floor(PL.h[c]) ? 'T' : 'C'.\n- End with ctx.globalAlpha = 1."
 },
 {
  "where": "p4 after L1211 (index L3584, end of drawRedSquad): drawTumblers, drawZPile, drawArmyLabel; p4 L594-606 (index L2967-2979) drawObj; p4 L682-692 (index L3055-3065) drawWallBags; p4 L790 (index L3163) drawEntities; p4 L886/L891 (index L3259/L3264) render; p4 L1223 (index L3596) drawBeams",
  "change": "drawTumblers(fx, hp, zom):\n- For each f: q = P(f.x, f.y, f.z); alpha = clamp(f.life * 2, 0, 1).\n- If zom || QLOW || hp < 5: draw the 2-rect body (zom: shirt '#7a5c8f' + green head '#8fbf5a'; red otherwise) and continue.\n- Otherwise: s = redSprite(hp, 0, false, 'C'); ctx.save(); ctx.translate(q.x, q.y - hp * 0.5); ctx.rotate(f.rot); ctx.drawImage(s.c, -s.ox, -s.oy + hp * 0.5, s.w, s.h); ctx.restore().\n- Reset alpha to 1 at the end.\n\ndrawZPile(o, p, t): per the rendering spec.\n- hz = Math.round(0.72 * P(0,0,o.z).s), hr = Math.round(0.66 * …).\n- Bodies: castle → drawPileMan(..., hr, ph, k >= 3, isTop ? 'T' : 'C'); desert → drawZomBody(..., hz, i % SHIRTS.length).\n- Draw order: queue, climbers, tiers 1..top (z = o.z - 0.12*(k-1)), spill ticks, drawTumblers(o.fx, castle ? hr : hz, !castle).\n- Label when count > 0: bigNum(fmt(o.count)) at P(0, Math.max(o.wall.h, K.PILE_DY * (top - 1) + 0.72) + 1.0, o.z) with under-stroke castle ? '#e0282e' : '#5fa83a', plus pill(`${top}층`) when top >= 2.\n\ndrawArmyLabel():\nconst ar = G.army, L = ar && ar.lbl; if (!L || ar.count <= 0) return;\nbigNum(fmt(ar.count), L.x, L.y, L.fs, '#e0282e');\nif (L.top >= 2) pill(`${L.top}층${L.climb ? ' ▲' : ''}`, L.x, L.y + L.fs * 0.95, clamp(L.fs * 0.42, 11, 20), 'rgba(122,26,26,.92)', '#ffd34d');\n\nOther edits:\n- drawObj: add `else if (o.type === 'zpile') drawZPile(o, p, t);`.\n- drawWallBags: `for (let r = 0; r < (o.rows || 3); r++)`.\n- drawEntities: `const p = P(e.o.x, e.k === 1 ? (e.o.hy || 0) : 0, e.z);`.\n- render(): before drawEntities(g.t) add `if (g.army) g.army.lbl = null;`; after drawFx() add `drawArmyLabel();`.\n- drawBeams: y argument becomes `lerp(0.9, b.y1 ?? 0.9, k) + Math.sin(Math.PI * k) * 1.4`."
 },
 {
  "where": "p5 L131-132 (index L3740-3741) renderMenu; p5 L198 (index L3807) start hint",
  "change": "renderMenu:\nconst armyN = stageKind(n) === 'army' ? (G && G.stage === n && G.army ? G.army.max : pretty(armyRatio(n) * makeModel(n).C * armySoft(n))) : 0;\nconst pT = armyN ? pileT(n) : 1;\nThe brief's army part becomes `결전: 적군 ${fmt(armyN)}${pT > 1 ? ` · 최대 ${pT}층` : ''} · ${ARCH.giant.name}`. This also fixes v3 ignoring soft.\n\nStart hint:\nshowHint(null, `작전 ${n} · 결전! 적군 ${fmt(G.army.max)}명${G.army.pile ? ` · 최대 ${G.army.pile.T}층` : ''}`, '거인 장군을 쓰러뜨리면 전군 돌격');"
 },
 {
  "where": "p5 L247-249 (index L3856-3858) showResult clash-fail tip; p5 L285-296 (index L3894-3905) updateHud; p5 L397-404 (index L4006-4013) __toproad",
  "change": "Fail tip:\nconst pc = g.stats.charge && g.stats.charge.pile;\ntip = (pc && pc.Av >= 1.3 ? `적 전열이 ${pc.top}층까지 쌓였어요. 장군을 빨리 쓰러뜨리면 탑이 낮을 때 돌격해요 · 로켓·레이저는 탑에 강해요.` : /* the v3 sentence */) + the v3 pity suffix.\n\nupdateHud, clash branch:\nsetText('hBossName', '적군 · 돌격' + (ar.pile && ar.pile.top >= 2 ? ` · ${ar.pile.top}층` : ''));\n\nupdateHud, boss branch: before `else enr.hidden = true;` insert:\nelse if (ar && ar.pile && ar.pile.top >= 2) { enr.hidden = false; setText('hEnr', `적 전열 ${ar.pile.top}층${ar.pile.climb ? ' ▲' : ''}`); }\n\n__toproad: add armyRatio, armySoft, pileT, pileAexp, pileNet, zWallT, colX, pileCol, capEff, hitArmy, updateArmyPile, startCharge, plus a getter `get sprN() { return SPRN; }`. SPRN is a module counter reset at the top of render() and incremented in drawRedman, drawPileMan and drawTumblers (debug only)."
 }
]

## bot_changes
Everything lives in scratchpad/v3run (copy it to v4run and keep v3run as the baseline).

1) bot.js step(), zombie-pile lane choice (expected and nododge policies; center still forces 0)
Insert just before the existing `if (target === null) { let nz = null; ...nearest zombie... }` fallback:

  if (target === null) {
    const zp = g.objs.find(o => o.type === 'zpile' && !o.dead && !o.cleared && o.press);
    if (zp) {
      const dz = zp.wallZ - g.dist;
      if (dz > T.K.ZPILE_BREAK && dz < 58) {
        let bl = zp.heavy, bv = -1;
        for (let l = 0; l < 3; l++) {
          let s = l === zp.heavy ? 0.5 : 0;
          for (let c = 3 * l; c < 3 * l + 3; c++) s += Math.floor(zp.tiers[c]);
          if (s > bv) { bv = s; bl = l; }
        }
        target = L[bl];
      }
    }
  }

- The policy stands in the tallest lane (the most spill pressure); ties go to the heavy lane, which is also the good horde-gate side.
- The saw and gate checks keep priority. The horde gate sits 18 m past the wall, so the gate logic takes over only after the 32 m break.
- No army-pile policy is added. The expected bot keeps v3 behaviour: it follows the giant's lane and targets 0 in the clash. The pile is normalised to exactly that behaviour, and its fire naturally notches the edge columns.

2) bot.js run(), telemetry
- Before the loop: const hs = g.segs.find(s => s.type === 'horde' || s.type === 'zpile'); let hLoss = 0, hCount = 0.
- In the loop, around T.update(dt):
    const c0 = g.stats.lossBy.contact || 0;
    T.update(dt);
    if (hs && g.dist >= hs.z0 && g.dist <= hs.z1 + 10) {
      if (!hCount) hCount = g.count;
      hLoss += (g.stats.lossBy.contact || 0) - c0;
    }
- Return these extra fields:
  - hordeType: hs ? hs.type : null
  - hordeLoss: hLoss
  - hordeLossPct: hCount ? +(hLoss / hCount).toFixed(4) : 0
  - zp: g.stats.zpile || null
- ch (g.stats.charge) now carries ch.pile = {T, h0, top, Av, Apre, A, aexp, crest, crestTop}.

3) campaign.mjs
- Add an optional env TAG so outputs are written as camp_${TAG}_${policy}_${seed}.json. Default name unchanged.
- Kill-switch runs pass the K JSON argument: '{"PILE_TMAX":1,"ARMY_RATIO_N":0,"ZPILE_ON":0}'.
- The v3 baseline is run with TOPROAD_FILE=file://<S>/v3.html.
- Add `pile: 1` to the save.seen preset so the first-time banner does not differ between runs. It is DOM-only either way.

4) summ.py (accept TAG)
- Per army stage, print T, h0, top, Av, Apre, A, aexp, A/aexp, crest/crestTop beside the v3 fields.
- Summary lines:
  - mean(A/aexp) over first tries for T ≥ 3, also split by T.
  - A least-squares fit of (A − 1)/0.15 against (T − 1), printing the suggested PILE_EXP = slope and PILE_EXP0 = −intercept.
  - Per weapon: army first-try win rate.
  - For horde/zpile stages: median hordeLossPct by band (11–20, 21–35, 36+), plus zp killed/spilled/flooded means.

5) New regress.mjs (kill-switch identity)
Usage: node regress.mjs <S> <fileA> <fileB> '<K json for B>'
- For each file: load the page, inject bot.js, then for n in [1,2,3,4,5,6,8,11,12,14,16,22,32,44]:
  - Set Math.random = mulberry32(1000 + n); this is safe because render does not run during page.evaluate.
  - setSeedOffset(0); setLevels({dmg: round(ln(refEM(n))/ln(1.08)), rate: 0, men: refLM(n), coin: 0, armor: 0}).
  - save.stage = n; save.fails = {}; save.seen = {tele: 1, split: 1, nest: 1, shock: 1, pylon: 1, pile: 1}.
  - Run __bot.run({}).
- Keep {st, win, t, end, kills, loss, armyLeft, ch: {men, army, volley, melee, fire}}.
- Require JSON equality between v3.html and the new build with the kill-switch K. Print the first differing stage.

6) probe.mjs: unchanged. It already accepts K JSON and a stage list. Add the ch.pile fields to its print line.

## test_plan
1) BUILD AND SMOKE
- Rebuild index.html from v4 parts.
- `TOPROAD_FILE=file:///home/user/toproad/index.html node v3run/smoke.mjs <S>`: no pageerror or console errors in either theme.
- Also check for a duplicate ARMY_COLS declaration, i.e. a SyntaxError at load.

2) KILL-SWITCH IDENTITY
- `node v4run/regress.mjs <S> file://<S>/v3.html file:///home/user/toproad/index.html '{"PILE_TMAX":1,"ARMY_RATIO_N":0,"ZPILE_ON":0}'`.
- All 14 stages must be JSON-identical.
- If not, look for a Math.random call or a changed operation order in the null-pile path: hitArmy, startCharge, the updateClash beam loop, the horde branch.

3) STATIC PROBES (page.evaluate on __toproad)
- For n = 2..66: genStage(n).boss.army has R0 == pretty(armyRatio(n)·C·armySoft(n)) and T == pileT(n).
- Assert T at 2/4/8/15/25/37/52 is 1/2/3/4/5/6/7, and T(14) = 3, T(24) = 4, T(36) = 5, T(51) = 6.
- newRun(n).army.unitHP equals the closed form within 1e-12 relative. pile.tierHP == 4·E1·Zf·creep/13.
- n = 2: army.pile === null.
- For seeds 0–2 and every stage that rolls a horde: n ≥ 11 has a zpile obj (Np0, Tw, unitHP per formula), seg.type 'zpile' and no 'horde' event. n < 11 has the v3 event.

4) MECHANICS UNIT CHECKS (hold = true; call update/hitArmy directly)
a. Armour per hit:
- Set P.h.fill(4) and dmg so that raw/A == unitHP: exactly 1 kill.
- A laser bullet gives A' = 1 + 0.7·(A − 1).
- A rocket strips c by 1.5·dmg/tierHP and c±1 by 0.5·dmg/tierHP.
- The kill burst / '단단!' appears at most every 1.5 s.
b. Feed:
- Boss phase, 30 s at dt = 1/60, no fire: every column reaches capEff.
- count unchanged; peak == T; exactly T−1 tier floaters fired.
c. Stability:
- Apply a constant strip of s tiers/s to one column at n = 44.
- h converges monotonically to clamp(cap + 0.5 − s·τ/b, 1, cap) within 0.05.
d. Volley:
- With a known h, v == floor(Dv/(unitHP·Av)) capped by the floor; hT ≥ 1.
- The columns reach hT within VOLLEY_T + 1 frame.
- stats.charge.pile has all fields.
e. Melee:
- h becomes 1; ≤ 24 tumblers; 1:1 melee totals identical to v3 for equal counts.
f. Edge cases:
- count = 20 gives capEff = 1 and the columns collapse with tumblers.
- O = 2.5 still clashes.
- Conservation: ar.count changes only on kills, the volley and the melee; never in updateArmyPile.
g. Zombie pile invariants (assert every frame):
- count == Σfloor(tiers) + queue.
- With no fire, the queue drains within ZPILE_DRAIN + 0.1 s of the press.
- Spills only when floor ≥ Tw + 1.
- After the break: killed + spilled + flooded == max; the flood spawns over ≤ 8 s respecting ALIVE_CAP.
- Cleared early: no flood and the wall still bursts.
h. Feedback text:
- The first wake shows the banner exactly once (save.seen.pile); later wakes show the callout.

5) CALIBRATION (expected bot, 60 runs × seeds 0, 1, 2)
- Compute mean(ch.pile.A / ch.pile.aexp) on first tries with T ≥ 3. Target 1.00 ± 0.03 overall and per T band.
- If outside, set PILE_EXP / PILE_EXP0 from summ.py's least-squares fit and rerun once.
- Report h0, top, Av, Apre, A and crest per stage.

6) CAMPAIGN A/B (60 runs; policies expected / nododge / center; seeds 0–2)
Run against v3.html, against the new build, and against the new build with the kill switch. Acceptance:
- Expected reaches ≥ st50; army first-try ≥ 80%; overall first-try 84–90%; boss first-try within ±3 points of v3; no stage needs > 3 tries.
- nododge ≥ st43; center ≥ st17.
- Per-weapon army first-try win rates within 10 points of each other.
- Median hordeLossPct per band (n 11–20, 21–35, 36+) within ±25% of v3.
- errors: none.
If the zombie pile fails its row: try ZPILE_NK 0.6 / ZPILE_NMAX 60, then ZPILE_T 1.3, then ZPILE_BREAK 36. If it still fails, ship ZPILE_ON = 0 (the army pile ships independently).
If army first-try is below 80%: PILE_ARMOR 0.12, then PILE_TAU 12.

7) PERFORMANCE (scratchpad perf.mjs / perf2.mjs; 390×844, DPR 2, 4× CDP CPU throttle)
New scenes:
- (a) n = 52 boss phase, g.count 2000, P.h.fill(7), 24 tumblers.
- (b) n = 52 clash advance, ar.z moving.
- (c) zombie pile n = 50: at press, and during the 75-body flood.
Pass:
- p95 frame ≤ 16.7 ms, or ≤ 1.1× the v3 'boss n30 1500 men' p95.
- __toproad.sprN ≤ 160 for the army; SPR.size ≤ 600 with no clear more than once per second in (b).
- QLOW engages no more often than in v3.

8) VISUAL (shots3.mjs)
- Army stages at n = 4, 16, 38, 52, with frames at: wake at 75 m (ridge, '2층!'), arena arrival, mid-giant (pyramid and notch, ▲ chip), volley (bolts on tops, '탑 붕괴!'), advance (forward crest, runners), melee ('와르르!').
- Zombie pile at n = 11, 25, 41 in both themes: 3/4/5 bag rows, crest, '넘어온다!' hop, flood.
- reduceMotion via page.emulateMedia({reducedMotion: 'reduce'}).
- Check that the count label and the 층 pill are never hidden by the giant, that the Korean text fits at 320 px, and that the castle text is themed ('적병 탑').

## open_risks
[
 "PILE_EXP / PILE_EXP0 are fitted to a column-level model of the v3 expected bot, not to the bot itself. If the bot's real harmonic Ā differs (e.g. it leaks more fire past the giant), army stages shift by up to ±8% in E1-seconds until the calibration pass refits them from ch.pile.A.",
 "Variance grows with T: weak squads (r ≈ 0.6, long giant fights) need +11–18% more fire at n ≥ 8; strong squads need ≈3% less. Pity and the fail tip mitigate this. Fallbacks: PILE_ARMOR 0.12 or PILE_TAU 12. PILE_NETK must stay 0 until a separate A/B.",
 "Weapon skew at T ≥ 5: laser ≈ +7%, flame ≈ +6%, rocket ≈ +5% volley efficiency. Human players who deliberately hold a notch (edge lane during the giant fight) gain a few percent more than the expected bot. That is the intended skill expression, but watch per-weapon army win rates.",
 "The zombie pile's body count grows to 75 at n ≥ 45 (v3 horde: 42). Contact per escaped body is max(1, 0.5% of squad), so horde contact losses may rise even though total HP is matched (1.0–1.22 vs 1.04–1.21 E). Shotgun and flame never reach the pile before the 32 m break. Gated by the ±25% acceptance with knob fallbacks; worst case ship ZPILE_ON = 0.",
 "Sprite-cache churn in the advance: ar.z moves 8 m/s, so the front sprite height changes almost every frame. Mitigated by whole-pixel pile heights, a single phase during the surge and the SPR cap of 600, but rows already churned in v3. Must be measured in perf scene (b).",
 "Screen clutter in the giant fight: giant, pile up to 7층, overlay count label, ▲ pill, boss bar, telegraphs and '단단!' floaters. The label is drawn in an overlay pass and the floaters are rate-limited, but this needs screenshot review at n = 38/52.",
 "#hEnr is reused for '적 전열 N층 ▲'; enrage texts take priority. Players may briefly read the chip as a warning, which is acceptable (it is one) but should be verified in playtest.",
 "The crest crash ('와르르!', shake) is cosmetic while the melee stays 1:1. A player might expect the falling crest to cost men; the existing clash numbers stay the single truth.",
 "The ARMY_RATIO growth makes the 60% pre-charge shield floor bind earlier for strong squads, so '방패벽' shows more often and stats.charge.pre is not directly comparable to v3 at n ≥ 20. Balance-neutral for expected squads.",
 "hash01 uses Math.sin; its last bits can differ across JS engines, so column bias patterns may differ by browser. Balance effect is negligible, but harness runs should use one engine (Chromium)."
]