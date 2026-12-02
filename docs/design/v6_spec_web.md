## summary_ko
v6는 보내주신 이미지를 그대로 따라갑니다. 카메라를 24 m 뒤, 13.5 m 위의 높고 가파른 시점으로 바꾸고(하늘 없음), 사막·좀비 스킨은 모두 없앱니다. 배경은 바다 위 석조 성벽길이고, 적은 빨간 병사와 몽둥이 거한, 보스는 사람 장군으로 바뀝니다. 공격은 병사마다 쏘던 연속 사격 대신 1초에 한 번 쏘는 '일제 사격'입니다. 소총 기준 최대 14발이 한 다발로 모이며, 화면에 보이는 발사 수는 초당 15~29발에서 4~14발로 줄어듭니다. 이동 속도도 9에서 8 m/s로 낮추고 카메라까지 바뀌어, 화면에서 느끼는 속도는 v5의 약 46%가 됩니다. 적은 차선을 막는 '대열'과 도로 전체를 막는 '돌격대'로 묶여 나오고, 작전 하나에 아군 기대치의 약 2.4~6배가 등장합니다. 돌격대 앞에서는 분대가 멈춰 서서 막아야 합니다. 적과 닿으면 1:1로 줄어들며 한 번에 최대 25%까지 잃습니다. 여기에 창병 투창, 궁수 화살비, 포탑 포격, 거한의 몽둥이, 보스 기술이 병력을 더 깎습니다. 병력은 기대치의 45%에서 출발해 왼쪽 성벽의 +1 타일 열과 작은 게이트로 꾸준히 늘고, 보스 앞에서 약 1.0배가 됩니다. ×2 계열은 모두 없앱니다. 모든 수치는 지금처럼 기대 병력 C(n)과 기대 화력 E(n,s)에 묶여 무한 진행을 유지합니다. V5 프리셋을 켜면 v5와 똑같이 동작하므로 봇 회귀 검증도 그대로 됩니다. 구현은 (a) 카메라·배경 → (b) 리스킨 → (c) 사격 → (d) 적·병력 감소 → (e) 성장·경제 → (f) UI 순서로 진행하며, 단계마다 빌드가 실행되는 상태를 유지합니다.

## visual
FINAL VISUAL SPEC (the lead's visual spec, re-checked against P(); corrections are marked FIX)

1. CAMERA (verified)
- P() unchanged: x' = W/2 + (x-camX)*F/dz ; y' = HOR + (CAM_H-y)*F/dz ; dz = z-camZ. camX = 0.2*g.x. ENV_Z = -CAM_BACK (static scenery) stays.
- p1 constants: CAM_BACK 24 (was 7); const REF_AR = 300/168; const ROAD_FRAC = 0.47; `let FAR` (was const 100); new globals REF_H, REF_OFF, SQUAD_Y, VIEW_D, envCanvas, fogGrad. ROAD 3 and LANES unchanged.
- resize():
  W = max(240, min(bw, round(bh*0.5))); H = max(320, bh)
  REF_H = W*REF_AR; REF_OFF = H>=REF_H ? (H-REF_H)/2 : 0.25*(H-REF_H)
  F = W*ROAD_FRAC*CAM_BACK/ROAD; SQUAD_Y = REF_OFF + 0.718*REF_H; HOR = REF_OFF - 0.4675*REF_H
  CAM_H = (SQUAD_Y-HOR)*CAM_BACK/F; VIEW_D = CAM_H*F/max(60,-HOR) - CAM_BACK; FAR = min(130, ceil(VIEW_D+CAM_BACK)+3)
  hCap.style.top = round(min(REF_OFF+0.917*REF_H, 0.93*H-20) - 22) px; then bakeEnv().
- Re-derived checks:
  - Road at the squad = 2*ROAD*F/CAM_BACK = 0.94W.
  - Ground squash at the squad = CAM_H/CAM_BACK = 0.563 (reference 0.555).
  - CAM_H = 13.51 m on every aspect.
  - HOR < 0 while H/W < 3.4, so there is no sky.
  - Because W <= 0.5H, H >= REF_H always holds, so normal screens never crop.
- 390x844: REF_H 696.4, REF_OFF 73.8, F 1466.4, SQUAD_Y 573.8 (0.68H), HOR -251.8, VIEW_D 54.7 m ahead, FAR 82; the bottom edge is 5.9 m behind.
  Ground y(Δ) = -251.8 + 19811/(24+Δ); px/m = 1466.4/(24+Δ). The ground at the squad moves 34.4 px per metre, so 275 px/s at SPEED 8 (v5: 597 px/s).
  Δ → y / px/m:
  | Δ | y | px/m |
  |---|---|---|
  | -5.9 | 844 | 81.5 |
  | 0 | 574 | 61.1 |
  | 1.6 (contact) | 522 | 57.3 |
  | 8 | 367 | 45.8 |
  | 11 | 314 | 41.9 |
  | 18 (HALT_D) | 220 | 34.9 |
  | 20 | 199 | 33.3 |
  | 30 | 115 | 27.2 |
  | 40 | 58 | 22.9 |
  | 54.7 | 0 | 18.6 |
- Metres visible ahead by frame:
  | Frame | Ahead |
  |---|---|
  | 360x800 | 58.4 m |
  | 375x812 or 430x932 | 54.7 m |
  | desktop (W = 0.5H) | 45.8 m |
  | 360x936 | 94.8 m (FAR 122) |
- Gameplay never reads VIEW_D or FAR; they are for drawing only, which keeps the bot deterministic.

2. SCENE (one theme everywhere: themeOf(n) = 'castle')
- envCanvas is (W+80) x H CSS px at DPR, baked in resize() with camZ = ENV_Z, camX = 0 and a +40 px x offset. It covers Δ -8 .. FAR-CAM_BACK.
- Per frame in drawGround:
  ctx.save(); ctx.transform(1,0,-camX/CAM_H,1,camX*HOR/CAM_H,0); ctx.drawImage(envCanvas,-40,0,W+80,H); ctx.restore();
  - The transform is relative, so the shake still applies.
  - It is exact for ground points. The maximum shift is 33 px at the bottom; the 40 px margin covers it.
- Bake layers, back to front:
  1. Sea gradient 0..H: 0 #468ff7, .45 #3a7bf4, .8 #346be9, 1 #2f62dc.
  2. Walkway x∈[-3,3]: running-bond slabs 1x1 m, rows offset 0.5 m.
     - Base #d4bba6; a hash picks #d9c2ae / #cfb39c / #dcc7b4, and #c9ae98 one time in nine.
     - 1 px joints #bfa38c at α .8, only while px/m > 14.
     - Curbs 0.12 m #c6ab94 with a 1 px shadow #a8927e.
  3. Left broad wall (it carries the +1 column):
     - Inner face x = -3.0, y 0..0.30, #b39a84, with mortar #a38a74 every 0.6 m.
     - Top x∈[-4.3,-3.0] at y 0.30, #dcc5b0.
     - Merlons x∈[-4.6,-4.3], y 0.30..0.90, 0.7 m long with 0.5 m gaps (front #e3cdbc, top #efe0d2, side #a8927e).
     - Outer face #c4aa92 with foot #98897f.
  4. Right thin wall: x∈[3.0,3.6], top y 0.45 #dcc5b0, inner face #b39a84; merlons to 0.95 m in the same 0.7/0.5 rhythm.
  5. Foam on both outer faces: 2 px rgba(207,230,255,.7) plus 1 px #7ebcd5.
- FIX: no baked bastion pillar and no banners. A static pillar on the right would be drawn on top of entities behind it (right-parapet units, the tower). The reference pillar is now the moving cannon-tower entity (see 6).
- Live, on the scenery camera: about 30 sea glints rgba(255,255,255,.55) plus #4e9dfb patches, as one Path2D, drifting toward the camera at 0.8 m/s (10 under QLOW).
- On the moving camera:
  - Distance plaques: stone #d7c2ae with text #5a4a3a, on the right wall top every 50 m.
  - Split lane tints: blue rgba(47,134,255,.18), red rgba(224,40,46,.14), gold rgba(255,194,26,.20); icons '+1', '⚔', '★'.
  - Finish line, plus all gameplay objects.
- fogGrad from 0.88H rgba(244,238,230,0) to H rgba(244,238,230,.8), filled last.
- The vignette is removed; failVig stays for a loss. #app background #3a7bf4.
- fade(dz) = clamp((FAR-dz)/3, 0, 1).
- drawEntities skips anything whose ground point is above y < -40, except bosses, the cannon tower and vault towers.
- Deleted:
  - drawSky, drawSkyCastle, the mesas, sky towers, sunGlow, skyGrad(C) and hazeGrad(C)
  - the desert ground, drawPropsDesert and its 4 helpers
  - drawGroundCastle and drawParapets (moved into bakeEnv)
  - drawPropsCastle's towers and banners

3. OUR SQUAD (soldiers 0.35 m tall)
- MAN_H 0.35: sprite h = MAN_H*u (the figure top is at 1.03h). This replaces every 0.66*u. ARMY_SCALE = 1; sf = 1.
- FORM_V6[i] = (cos a*r, sin a*r) with r = 0.098*sqrt(i) and a = 2.39996*i. The 150 slots fill a radius of 1.20 m.
  - R(count) = 0.098*sqrt(min(count,150)) + 0.12.
  - Drawing always uses FORM_V6 with k = 1.
  - On 390x844 the full disc is 161 px wide (0.41W, as in the reference) and spans y 531-622.
- Base, drawn before the soldiers:
  - Side ellipse +3 px #1a120e; top #2a1d18 (groundEllipse, radius R).
  - About 22 studs on the front rim, r 0.06 m, #5d3621 with highlight #8a5a32. Bake them as one sprite per 0.05 m R bucket.
  - Hurt flash rgba(226,58,76,.45) while G.hurtT > 0.
  - No per-soldier shadows.
- Blue sprite (a bell seen from above; offsets from the foot point):
  - Legs: 2 rects #1d2648, 0.13h x 0.16h, at x ±(0.04..0.17)h.
  - Bell from (±.30h, -.14h) to (±.20h, -.62h), #1583e9; right half #0b5fd0; rim #053ebe .04h.
  - Arm bumps #1270d8, r .07h at -.45h. Orange gear dot #f08a2c, r .06h at (+.16h, -.48h).
  - Face #f3b48a, .12h x .08h at -.70h.
  - Helmet #1f8cf0, .24h x .21h at -.80h; brim #0b4fc8, .27h x .07h at -.72h; highlight #7fd0ff, .08h x .05h at (-.07h, -.86h).
  - Danger: helmet #e23a4c, brim #a3141c.
  - Weapon silhouette only when h >= 14 px: rifle barrel #2a2a30 from (+.2h,-.5h) to (+.26h,-.85h); minigun #555b63 (thicker); shotgun #7a4e2a; rocket tube #4f6b34 over the shoulder; laser #d8e4ea with a #3ae0ff tip; flame tank #c8402e on the back.
  - Muzzle flash only on slots that fired within 0.05 s: r .12h at (x+.2h, y-.6h), MUZ colour.
- Hurt feedback, from lose() (visual only):
  - Up to 8 blue tumblers per call (throttled to one call per 0.1 s) leave the disc edge toward the source x, spin and fall over 0.6 s. They live in G.blueFx and are stepped quietly (no burst).
  - The base flashes; the count label shakes ±3 px with digits #ff6d6d for 0.3 s (G.hurtT = 0.3).
  - The existing '-N' float stays, at size 1.1.
- FIX: all new visual randomness uses vr(), a dedicated mulberry PRNG, never Math.random. Otherwise the V5 regress identity breaks.
- Sprite cache:
  - h buckets: 1 px below 16 px, 2 px above.
  - SPR cap 1000, evicting the oldest 300 by Map order (no clear()).
  - Weapon variant only for h >= 14; danger variant only for h >= 10; keys end '@'+DPR.

4. RED SOLDIERS (one template, all red)
- Palette:
  - Body #c12423, shade #8f1a17, rim #721912, arms #a81f1e.
  - Helmet #d8262c, brim #8f1a17, highlight #ff8a6a.
  - Lit front #e26d4c, face #f1c7a0, legs #4a0e14.
- Poses: '' (march), 'C' (brace, arms up), 'T' (top of a pile).
- Spear only on individual run enemies with h >= 12 px: shaft #6b4a2a from (+.24h,-.1h) to (+.24h,-1.25h), tip #d8dde3. No spears in crowds.
- drawZombie becomes drawRedUnit; h = MAN_H*ZV[type]*u.
  ZV: walker 1, swarm .9, runner 1, shield 1.05, armored 1.1, bloater 1.15, javelin 1.05, brute 3.0 (≈1.05 m), elite 5.7 (≈2.0 m).
- Variants:
  - swarm '경보병': tunic #e8483a, no helmet, hair #3a2a28, headband #8f1a17.
  - runner '돌격병': tunic #ff6a3a, lean .08h, 2 streaks rgba(255,255,255,.5).
  - shield '방패병': planks #8a6b4a/#6b4f33, boss #9aa3ad, existing cracks.
  - armored '철갑병': cuirass #8a9099, helmet #6a7078.
  - bloater '폭탄병': bomb #1c1c22, r .22h, overhead; fuse flicker #ffd04a/#ff6a2b; keep the orange dashed 1.8 m ring within 10 m.
  - javelin '창병': raised javelin #6b4a2a, tip #d8dde3, a throw pose for 0.2 s after each throw.
  - brute '거한': drawChampion with the giant palette, h 1.05 m, a club and an HP bar. FIX: the image's club brute, not a plated soldier.
  - elite '적 기사단장': drawChampion, h 2.0 m, crown and name pill.

5. CHAMPIONS (bosses)
- drawChampion(e, p, t, hM) replaces drawBoss; all poses are kept.
  - Boss height = (G.army ? 3.3 : 3.8) * bs.scale m.
  - The army giant at 8 m: feet y 367, head top about 216.
  - Other bosses at 12 m: feet y 299, head about 144.
  - Store bs.headY.
- Geometry, with w = .62h:
  - Boots #81512c, cuffs #a8703a, at ±.2w, .18h tall. Pants #4a3a3a up to .30h.
  - Skirt #cd2c29 up to .42h, hem #5a2420.
  - Belt #3a2420 at .38-.44h; buckle .22w x .07h, fill #8a3a30, stroke #e8e8f0 2 px.
  - Torso .9w at the belt to 1.25w at the shoulders (.78h), #d4483a, shade #b8352b. V collar #892420 down to .6h.
  - Sleeves #c43a2e; forearms #cb7f5f; bracers #c9a07a; fists r .16w at (±.72w, .38h).
  - Head r .24w at .86h, skin #e0a07a; hair #3a2a28; band #5a1a1a; slit eyes #ff3030 over an rgba(255,40,40,.35) halo.
  - Club in the screen-left fist, angled down-left, .5h long: #955f2b, grain #6b3a1a, light #c08040, fat end r .12w. Overhead in 'raise'.
- Archetypes:
  - giant '거인 장군': the reference brute; no cape.
  - butcher → '도끼 장군': tunic #8a1e24, fur #6b5a4a, horned helmet #8a9099 with horns #f0e6d0, double axe (blade #c9ced6, haft #6b4a2a).
  - queen → '화염 술사': robe #6a1e5a, trim #ffd23a, hood, fire jars #ff8a1a that swell in 'sacs'.
  - jugg → '철갑 장군': plate #8a9099/#5a5f66, plume #e0282e, hand cannon #3a3d42.
  - Tier 'war': gold crown and cape #c8282e. The shield bubble and stars are kept.
- Re-skins:
  - acid → '불기름 투척': zone edge #ffb02e, pool #ff8a1a.
  - boulder → '포격': cannonball #3a3a40, highlight #6a6a72, fuse #ffd04a.
  - summon → '증원 호출'.
  - GOO → ['#d8262c','#ff6b57','#7a1a1a','#e8d8c0']; ACID → ['#ff8a1a','#ffd04a','#8a3a10'] (names kept).

6. CROWDS AND OBJECTS
- One renderer, drawCrowdRows(x0, x1, vcols, zFront, count, sprRows, moving, press, t), shared by the army and blocks:
  - Pitch about 0.2 m; ranks 0.5 m; rows = ceil(count/vcols); no depth compression; a rank is culled when it projects above y -20.
  - Ranks below sprRows are sprites; deeper ranks are row-strip impostors.
  - Strips: per vcols ∈ {8, 16, 26}, 4 baked strips (2 half-pitch offsets x 2 phases) at h_ref 18 px on a #471918 tint, one drawImage per rank, scaled.
  - Ranks whose sprites would be under 3 px become a flat band #a3201c.
  - Strips flow forward while the crowd presses or charges.
- Army: 26 vcols (1367 men → 53 rows → back at Δ 37.5, as in the reference); sprRows 6 (3 under QLOW).
  - Pile: PILE_DY 0.30, PILE_LEAN 0.05, 2 sprites per column per tier at colX±.11 (1 under QLOW).
  - Volley targets at y = PILE_DY*(h-1)+.25.
- Blocks:
  - vcols: lane 8 (hw .95), wide 16 (hw 1.9), full 26 (hw 2.6), mini clamp(round(2hw/.22), 3, 8).
  - Front sprite rows: lane 3, wide 4, full 5 (QLOW 1/2/2), handed out nearest-first from ENEMY_SPR 180 (110 under QLOW); after that, strips only.
  - A stand block's last 2 ranks carry bows #6b4a2a (its archers) from ARCH_FROM.
  - Grind: the front rank leans in, with red and blue dust.
  - Rout: sprites flip, slide back at 4 m/s, fade over 0.8 s, label '패주!'.
- +1 tiles: 1.0 x 0.9 x 0.32 m on the left wall top at x -3.65, y 0.30.
  - Top #2f86ff, front #0a63e0, side #0848b0, outline #0b2f7a.
  - Text '+k' in Black Han Sans, 0.5 px/m, white with a #0b2f7a stroke; baked per (k, 2 px bucket of px/m).
  - Pickup: pop to 1.2x with a #bfe6ff flash over 0.15 s, and a flyer hops into the disc. A miss turns grey #8a96a8.
  - A dashed blue guide on lane 0 while a column is within 30 m.
- Vault: a stone tower 1.9 x 1.0 x 5.0 m (FIX: 5 m, not 7, so it hides less of lane 2) with a crenellated crown.
  - Stone colours: front #c2a388, lit edge #c7ac93, side #b39a84, dark edge #9c8670, joints #b0957c, crown #d0b79e.
  - HP as white digits with a black outline at 0.9 m; reward banner at 1.6-2.6 m (men #ffc21a with dark text, buff #2d63f0 with white text); lit rim rgba(255,241,166,.6).
  - The upper 60% draws at α .4 when a live enemy projects inside it from behind.
  - Crate: a 1.6 x 1.3 m plinth with emblem #ffc21a on #1c1a16.
  - Hits throw chips ['#c2a388','#9c8670','#2b2b33'].
- Cannon tower (the reference pillar, an entity): 2 x 2 x 7 m stone tower on a sea rock outside the right wall, x 3.4..5.4.
  - Black cannon #3a3d42 in a crenel at 6.2 m, with recoil.
  - HP bar and '포탑' label; cracks at 66% and 33%; collapse burst.
  - When the squad halts at 18 m it is at Δ 32: 183 px tall, running off the top, at screen x 284-337, like the reference.
- Other objects:
  - Barracks: walls #bfb39c / #a39782 / joints #9a8e78; roof #b8282c/#7a1a1a; door #2a2420 with an orange glow; banner #c8282e; '적 병영'.
  - Sandbags → timber barricade: planks #8a6b4a/#6b4f33, iron #9aa3ad. The zpile wall is drawn PILE_DY*hid+0.15 m tall.
  - Barrels → kegs: #9a6a3a, hoops #3a3a40, band #e0282e with '!'.
  - Drums → supply crates #a8763e/#7a5228; men crate banner #2d63f0; weapon crate #1c1a16 with a gold emblem.
  - Gates: stone posts #c2a388/#a8927e, cap #d7c2ae, 0.25 x 2.4 m. Good panel rgba(30,120,255,.5) with bar #2f86ff; bad rgba(230,50,50,.5) with bar #e0282e.
  - Saw: stone posts. Pylons unchanged.
- Missiles:
  - Javelins: 0.9 m shafts on a parabola with a 2.5 m apex.
  - Volleys: 10 (5 under QLOW) arrows #3a2a1a with fletching #e0282e, arcing from the bow rank during the last 0.7 s before tHit.
  - Cannonballs reuse the boulder arc.

7. BEAMS
- Bullets, visual only:
  - Each one is a streak from (x, yb(z-tail), z-tail) to (x, yb(z), z), where yb(z) = .24 + (b.ty-.24)*min(1, (z-z0)/max(1, b.tz-z0)).
  - b.ty and b.tz come from the aim target: individual .6*MAN_H*ZV; brute .6; boss 1.6; block .25; army .25+tier; tower 2.5; vault/crate 1.2; gate 1.0; barracks .8; drum .5.
  - rifle: tail 5 m, glow rgba(110,205,255,.45) w max(2,.07s), core #f2fbff max(1,.025s).
  - minigun: tail 3.5 m, glow rgba(140,220,255,.35).
  - laser: tail min(16, z-z0), glow rgba(60,215,255,.55) .10s, white core .035s.
  - shotgun: 1 m #ffb347. Rocket and flame unchanged.
  - Star >= 2: white core.
  - One Path2D per (kind, star>=2) for glows and one for cores.
- Volley beams (drawBeams):
  - Quadratics from a front-half FORM_V6 slot at y .34 to the target, with the control point lifted .08*length.
  - Drawn 'lighter' in three strokes: rgba(70,190,255,.30a) 6 px, rgba(160,228,255,.55a) 2.6 px, rgba(255,255,255,.95a) 1.2 px.
  - life .22 s, a = min(1, life/.12).
  - Spawn step .012 s under DEF_MODE (.035 under V5, so Math.random use is identical).

8. LABELS
- bigNum: stroke #111114, lineWidth max(4, .2fs); fill #fff; drop rgba(0,0,0,.35) at .06fs. A zero count tints #ff6d6d.
- Ours: fs clamp(.118W, 34, 52); x = squad x - .015W; y = SQUAD_Y - .2475*REF_H (401 px). No bubble and no pointer.
- Army: fs clamp(.11W, 30, 48); y = min(frontY - .158*REF_H, bs.headY - .07*REF_H) (167 px).
  - HP bar .036*REF_H below the label: .23W x 8 px, border #140808, track #340e0b, fill #ed442b→#d9241c.
  - Tier pill 18 px below the bar.
- Blocks: bigNum fs clamp(.9*px/m, 18, 46) at the world point (o.x, 1.4, o.z+.5), with a 4 px bar .16W wide.
  - Kept at least 1.2fs above our label.
  - Mini blocks show the count only when it is >= 5, with no bar.
- Bottom caption: centred at REF_OFF + .917*REF_H (712 px); size clamp(26px, 8vw, 34px).
  - A white 2.5 px ring #134fa1 (8 text-shadows), then 0 4px 0 #0b2f6e and 0 6px 8px rgba(19,79,161,.45).
  - .cap.red: ring #b3141c, drop #6e0b10.

## loop_rules
KILL SWITCHES
- K.DEF_MODE 1 and K.FIRE_MODE 'salvo' turn on v6.
- The exported preset V5 = {DEF_MODE:0, FIRE_MODE:'stream', SPEED:9, ARMY_GAP:5, START_BASE:6, START_F0:.12, START_FL:.008, START_CAP:.35, NU_TARGET:1.1, NU_MIN:.5, NU_MAX:1.8, GATE_GOOD:[.22,.34], GATE_WEAK:[.08,.14], GATE_NEG:[.10,.18], VAULT_MEN:.35, VAULT_MEN_ADD:5, HORDE_GOOD:.30, HORDE_WEAK:.12, WALL_V0:.25, WALL_CAP:.12, CHARGE_A:.12} restores v5 gameplay exactly.
- Every v6 gameplay branch reads one of these switches. Visual-only randomness uses vr().

1. FIRE: SALVOS (user point 1)
- Hz = SALVO_HZ[w] * min(1.25, rateMul()^0.25).
- g.vol += Hz*dt. When g.vol >= 1 and the beam queue is empty:
  - g.vol = min(g.vol-1, 1).
  - nb = clamp(round(sqrt(count)) + star-1, 2, SALVO_MAX[w]).
  - pel = shotgun ? 3 : W.pellets.
  - per = squadDPS()/(Hz*nb*pel). Time-averaged DPS is exactly v5's, so E, BTK, Tb, ARMY_FIRE_T and the bot's U stay valid.
- Slots: the front-half slots (z >= 0) of the gameplay formation, sorted by x and taken at stride (j+.5)*len/nb. They leave over 0.08 s.
- One 'volley' sound per salvo.
- Each beam aims with aimAt from its own slot x at speed W.vspd. If its target is the salvo's main target (aimAt from g.x, stored in g.vMain), vx += 0.3*((tx-x)/(dz/spd) - vx). This makes the converging sheaf.
- Flame stays a stream: min(count*0.8*rateMul(), 9) puffs/s. Pierce stays round(pierce/FIRE_CAP), i.e. laser 8 and flame 5.
- OVERKILL carry also continues after a block is emptied.
- Entering recover, exposed, stagger or stun sets g.vol = max(g.vol, 1), so every boss weak-point window gets a salvo.
- Visible rifle beams per second: 4 at count 20, 10 at 100, 14 at 196 or more, all in one pulse per second. v5 streamed 16-28.8 shots/s.

2. PACE
- SPEED = K.SPEED 8, set in newRun before genStage.
- Individuals walk at their ZT speed x 0.8. Lane blocks march at 1.2 m/s.
- With the camera, the ground moves 275 px/s on screen (v5: 597).

3. BLOCKS (user point 2): one object type, 'block', with a scalar accumulator like redsquad and the army
- Fields: shape lane|wide|full|mini, kind wave|stand|nest|flood|trickle|summon|cast, seg, x, hw, z (front), count, max, unitHP, acc, v, steer, free, state hold|march|charge|grind|rout, dda, s.
- Activation at dz <= 60:
  - D = clamp((squadDPS(true)/M.E(o.s))^0.7, 0.6, 1.35). The `true` excludes pity and the dodge buff, so pity really helps.
  - count = max = round(count*D). unitHP stays per nominal body.
- Per-body HP:
  - Infantry: M.u(s) = E(s)*LANE_T*Zf*creep/(LR(n)*EN(s)), about 4-5 soldier-seconds.
  - Stand bodies: M.us(s) = E(s)*STAND_T*creep/(SR(n)*EN(s)). There is no Zf here, which removes the 0-12% λ swing between stages.
- Movement:
  - March blocks move only in phase 'run' with no halt. They steer toward g.x at 0.8 m/s when dz < 20, clamped so |x| <= ROAD-hw-.05.
  - free blocks (summon, cast) also move during halts and the boss phase.
  - A stand holds still until its halt.
- A hit adds dmg * (splash ? 1.6 : 1) * W.crowd to the accumulator.
  - Kills = floor(acc/unitHP).
  - A hit bigger than what is left empties the block and returns the leftover to the bullet.
  - Every body adds g.kills++ and g.killPts += 0.08.
- CONTACT = GRIND (user point 5)
  - Trigger: front - g.dist <= rz + .3 and |o.x - g.x| < hw + .8rx, in phase run or boss.
  - Rate GRIND_PS = max(40, 1.5 * count at contact). Cap = ceil(0.25 * g.count at contact).
  - Each frame, k = min(floor(acc), o.count, g.count, cap - lost). o.count -= k, and lose(k, stand ? 'stand' : 'clash', raw, o.seg).
  - The front stays pinned at g.dist + rz + .3, and x follows g.x.
  - The block ends at count 0 ('돌파!') or when the cap is reached: it routs ('패주!'), retreats and vanishes with no kills.
- There is no breach: stepping aside is free. The price is the lane you give up (tiles), and the steering makes a dodge a deliberate move.

4. STAND (돌격대): the reference frame during the run
- A full-width block (hw 2.6) of N = pretty(max(30, SR(n)*EN(s)*soft)), with SR = 1.5 + .4*ramp(n,20) and soft .75 at n=1, .9 at n=2.
- Count: 1 per stage when n < 5; from n >= 5, boss stages get 2 and army stages 1.
- Halt: when front - dist <= HALT_D 18 (phase run, no other halt), g.halt = block. Callout '방어선 사수!'. The block walks at STAND_V 2.6 and march blocks freeze. The halt train spawns.
- Leak model:
  - T_exp = (54-18)/SPEED + (18-1.6)/2.6 = 10.8 s, and STAND_T = .8*T_exp/(1-.05) = 9.1 s.
  - Expected kill share f = .95*r/D(r), where r is the squad's DPS ratio to E(s).
  - λ: 5% at r=1, 10% at .85, 15% at .7, 23% at .5 (where the crash cap binds), 0 at r >= 1.19.
- The halt lasts about 6.6 s and ends when the block dies or routs. Failsafe: after 12 s the block walks at 2x.
- In front of the block, following its z until it dies:
  - one club brute from n >= 3 (2 from n >= 20), 1.2 m ahead;
  - min(6, 1+floor(n/8)) javelin men from n >= 4, 1.0 m ahead.
- Bow rank (n >= 3), during the halt only:
  - First volley 1.0 s after the halt starts, then every max(1.9, 2.8-.02(n-1)) s.
  - Each volley is laneStrip(g.lane, dist-2.5, dist+3.5, warnT(volley), L, 'volley'), with L = Lof(.12)*(.4+.6*count/max). Shooting the block weakens the volleys.
  - From n >= 15 a second strip goes on another lane; fairCheck always keeps one lane free.
- Cannon tower (from n >= 6 at the stage's last stand; from n >= 25 at the first stand too):
  - x 4.4, hw .9, z = front+14, hp M.hp(s, 1.5).
  - During that stand's halt: first shot at 1.6 s, then every max(3.2, 4.5-.03(n-1)) s.
  - Each shot is a boulder-path circle, r 1.1, at laneOf(g.x + g.vx*.4), with 0.6 s flight + warnT(boulder) and L = Lof(.18), src 'cannon'.
  - aimAt gives it priority within |dx| < hw+1.2. From the right lane about 45% of beams reach it and clear the block, whose x <= 2.6.
  - Killing it: '포탑 파괴!' and 5*gcNow coins.
- Telegraphs are cast ONLY while the squad is halted (stand, elite, boss). This keeps zone z exact without relative zones, and fairCheck and safestLane are unchanged.
- The choice during a halt: left for the tile train, right to shoot the tower, while dodging red strips.

5. LANE BLOCKS (대열), in 'wave' segments
- N = pretty(max(8, LR*EN(s)*slot*D)), with LR = .35 + .10*ramp(n,20). slot: first .5, deck .85-1.1, final 1.2.
- n < 5: one block in a random lane. n >= 5: two blocks in different lanes, 10 m apart.
- From n >= 8, 30% of pairs become one wide block (2 lanes, hw 1.9, x ±1, N x 1.6).
- Specials:
  - n >= 12: one javelin man per block, 1 m ahead.
  - n >= 5: a club brute with probability min(.9, .3+.03n), 1.2 m ahead of the first block.
  - n >= 6: a bomber with probability .5, in another lane.
- A +1 tile column runs alongside.

6. OTHER SOURCES BECOME BLOCKS
- Barracks: every 1.5 s, a mini block of max(3, round(.08*EN*D)) bodies (x .5 in the tutorial) in lane 1 at v 1.6 with steering; per-body .8*M.u.
- Horde (n < 11): one full-width flood of pretty(.6*EN*D) at v 2.2.
- zpile: climbing is unchanged. Spills are individuals. The end flood is one full block of what is left, with per-body 2*unitHP.
- Saw trickle: every 1.5 s, a mini block of min(8, 3+floor(n/10)).
- Elite cast: a free mini block of clamp(round(.04*EN), 4, 12).
- Boss summon: 2 free lane blocks of pretty(max(6, .12*C*D)) each (queen x1.3) at v 1.6, plus a brute from n >= 15. summonBusy counts these.

7. INDIVIDUALS (DEF_MODE)
- Contact: walker, swarm, runner and javelin cost 1; shield and armored cost 2 (src 'contact'). A bomber explodes for max(2, ceil(.04*count)) (src 'bomb').
- Club brute:
  - It does not die on contact. It plants at g.dist + rz + .25.
  - Every 0.9 s it swings for max(3, ceil(.03*count))*armorMul (src 'brute') until it is killed.
  - Every beam aims at a planted brute. hp M.hp(s, .8).
- HP: javelin 4*M.u, bomber 3*M.u, others ZT.hp*M.u.
- Javelin men:
  - Active while 6 <= dz <= 24: first throw after 0.8 s, then every 3 s.
  - A visible javelin flies for 0.6 s and always lands: lose(max(1, round(.004*count)), 'javelin').
  - There is no telegraph. Only killing them stops it, and they stand in front, so beams reach them first.

8. BOSSES AND ARMY
- Skills, their L values and the CHARGE FORWARD volley plus 1:1 melee are unchanged.
- The giant holds at ARMY_HOLD 8 and the army front at 8+3 = 11 m (DEF_MODE).
- The shock band is slowed so it reaches the squad in at least 1.1 s.

9. GROWTH (user point 3)
- startMen = round(min(.62C, max(18+2L, C*(.45+.004L)))).
- nu = clamp((C - ec0 + Lexp - fixed)/scal, .4, 1.6).
  - Lexp = Σ LX[type]*EN(s_p)*w_p, with w = the block count for waves and 1 otherwise.
  - scal = TILE_CAPT*TILE_BASE*C + gates .85*.13*EN + vaults .75*(.12C+3) + drums .6*.06*EN + horde .85*.14*EN + wall .7*.08*EN + saw .5*8*.012C.
  - fixed = jackpot .75*V + charge .6*.2*EN.
- Tiles:
  - Budget B = .5*C*nu; k = the first of [1,2,3,5,10,20,50,100] with B/k <= 120; nT = round(B/k).
  - Splits take .4*nT, always in lane 0. Each stand gets a halt train of 8, spawned at g.dist+6+1.2i so it arrives 2-5 s into the halt.
  - The rest becomes columns alongside the wave segments (event at z0-30, at least 4 tiles).
  - Emission every 1.2/(SPEED+3) s gives a contiguous column 1.2 m apart on the left wall-walk.
  - Pickup is unchanged (g.lane 0). Tiles are never capped.
- Gates:
  - Only three: open, mid (after deck index 1) and final.
  - Good [.10,.16]*EN*nu; weak [.04,.07]*EN*nu; negative -[.12,.20]*EN with no nu.
  - ÷2 only from n >= 8, on 15% of bad rolls.
  - '+' panels raise to round(1.3v)+1 in steps of max(1, round(v/8)). Red panels raise at most to 0.
  - No x2 anywhere: the n 4-6 x2 gate becomes '+' at 1.5x good, and vault 'x2' becomes 'men'.
  - Charge capMul 1.3/1.4/1.5; cap round(.2*EN).
- Other gains: vault .12C+3 (x nu); jackpot jackpotAbove(.3C); drums .06*EN; horde gate .14/.06; wall V0 .15, cap .08; CHARGE_A .08; elite .12*EN; duplicate 5th star .08*EN.
- addMen caps every non-tile, non-jackpot gain at .2*C.

10. ECONOMY
- g.kills counts every body (the 처치 HUD).
- killPts = individuals + .08 * block bodies. finish() uses min(killPts, 400).
- refExtend is unchanged: killPts ≈ .4C+10 matches its 40+3n, and kills are under 10% of income.

11. STATS
- lossBy, with the new srcs stand, clash, volley, cannon, javelin, brute and bomb.
- gainBy, maxGain, maxLoss, segLoss[seg type], plus genStage's weights lw[type].
- standLeak [{N, D, killed, crashed, routed, lost, T}].
- salvos, beams, killPts, bodies, and onScreen {march, stand}.

## knobs
[
 {
  "name": "DEF_MODE / FIRE_MODE / V5",
  "value": "1 / 'salvo' / preset object",
  "meaning": "v6 gameplay switches; Object.assign(K, V5) restores v5 rules exactly (regress 14/14)"
 },
 {
  "name": "CAM_BACK (const)",
  "value": "24 (v5 7)",
  "meaning": "camera distance behind the squad; with ROAD_FRAC .47 gives F≈3.76W, CAM_H 13.51 m"
 },
 {
  "name": "ROAD_FRAC / REF_AR / frame",
  "value": "0.47 / 300/168 / W ≤ round(0.5·H)",
  "meaning": "road = 0.94W at the squad; reference frame fitted to width; desktop frames phone-shaped"
 },
 {
  "name": "FAR",
  "value": "dynamic = min(130, ceil(VIEW_D+CAM_BACK)+3); 82 on 390×844",
  "meaning": "draw distance only (never gameplay)"
 },
 {
  "name": "MAN_H / FORM_C",
  "value": "0.35 / 0.098",
  "meaning": "soldier height (m); sunflower pitch → 150 slots in r 1.20 m; R = FORM_C√m + 0.12"
 },
 {
  "name": "ARMY_HOLD / ARMY_GAP",
  "value": "8 / 3 (V5: HOLD_GAP 12, GAP 5)",
  "meaning": "giant at 8 m, army front at 11 m on army stages (DEF_MODE)"
 },
 {
  "name": "PILE_DY / PILE_LEAN",
  "value": "0.30 / 0.05",
  "meaning": "visual tier height/lean for 0.35 m soldiers (zpile cover uses v5 literals)"
 },
 {
  "name": "ARMY_VCOLS / ARMY_VGAP",
  "value": "26 / 0.5",
  "meaning": "visual crowd grid (cols, rank depth m)"
 },
 {
  "name": "ENEMY_SPR / ENEMY_SPR_LOW / SPR_CAP",
  "value": "180 / 110 / 1000",
  "meaning": "per-frame block-sprite budget (nearest first); sprite cache cap with oldest-300 eviction"
 },
 {
  "name": "SPEED / ZSPD",
  "value": "8 / 0.8",
  "meaning": "squad speed (m/s, was const 9); individual walk-speed multiplier (DEF_MODE)"
 },
 {
  "name": "SALVO_HZ",
  "value": "{rifle 1.0, minigun 1.6, shotgun 0.8, rocket 0.6, laser 0.8}",
  "meaning": "salvos per second; flame stays a stream"
 },
 {
  "name": "SALVO_MAX",
  "value": "{rifle 14, minigun 9, shotgun 6, rocket 4, laser 8}",
  "meaning": "beam cap per salvo"
 },
 {
  "name": "SALVO_A / SALVO_MIN / SALVO_SPREAD",
  "value": "1.0 / 2 / 0.08 s",
  "meaning": "nb = clamp(round(A·√count)+star−1, MIN, MAX); ripple over SPREAD"
 },
 {
  "name": "SALVO_RATE_EXP / SALVO_RATE_CAP",
  "value": "0.25 / 1.25",
  "meaning": "rate upgrades speed the cadence by at most ×1.25; the rest stays in DPS"
 },
 {
  "name": "SHEAF_BEND / SHOTGUN_VIS / FLAME_PS",
  "value": "0.3 / 3 / 9",
  "meaning": "beam bend toward the salvo target; shotgun pellets per beam; flame puffs/s"
 },
 {
  "name": "WEAPONS.vspd",
  "value": "rifle 75, minigun 80, shotgun 44, rocket 28, laser 140, flame 22",
  "meaning": "bullet speed in salvo mode (v5 spd under 'stream')"
 },
 {
  "name": "WEAPONS.crowd",
  "value": "rifle 1, minigun 1, shotgun 1.1, rocket 1, laser 1, flame 1.25",
  "meaning": "damage multiplier vs block bodies; offsets short-range windows; fitted by the weapon sweep"
 },
 {
  "name": "BLOCK_ACT / BLOCK_V / BLOCK_STEER",
  "value": "60 m / 1.2 m/s / 0.8 m/s (dz<20)",
  "meaning": "activation (D applied); march speed; steering toward the squad"
 },
 {
  "name": "LANE_R0 / LANE_RK / LANE_T",
  "value": "0.35 / 0.10 / 1.8 s",
  "meaning": "lane block size LR(n)·EN; per-body HP = LANE_T s of expected fire per LR·EN bodies (with Zf)"
 },
 {
  "name": "WIDE_FROM / WIDE_P / WIDE_X",
  "value": "8 / 0.3 / 1.6",
  "meaning": "wide 2-lane block chance and size factor"
 },
 {
  "name": "STAND_R0 / STAND_RK / STAND_MIN / STAND_SOFT",
  "value": "1.5 / 0.4 / 30 / [0.75, 0.9]",
  "meaning": "stand size SR(n)·EN (1.5→1.9); tutorial softening n=1,2"
 },
 {
  "name": "STAND_U / LEAK_EXP / STAND_RANGE",
  "value": "0.8 / 0.05 / 54",
  "meaning": "STAND_T = U·T_exp/(1−LEAK) = 9.1 s; expected stand leak 5%"
 },
 {
  "name": "HALT_D / STAND_V / STAND_MAX_T",
  "value": "18 m / 2.6 m/s / 12 s",
  "meaning": "halt distance, stand walk speed (halt ≈6.6 s), failsafe"
 },
 {
  "name": "D_EXP / D_MIN / D_MAX",
  "value": "0.7 / 0.6 / 1.35",
  "meaning": "crowd size DDA from squadDPS(true)/E(s), fixed at activation"
 },
 {
  "name": "GRIND_MIN / GRIND_K / CRASH_CAP",
  "value": "40 / 1.5 / 0.25",
  "meaning": "1:1 grind rate; max share of the squad one block can kill before it routs"
 },
 {
  "name": "NEST_R / HORDE_R / HORDE_V / SUMMON_R / CAST_R",
  "value": "0.08 / 0.6 / 2.2 / 0.12 / 0.04",
  "meaning": "barracks pulse (·EN), horde flood (·EN), flood speed, boss summon block (·C), elite cast (·EN)"
 },
 {
  "name": "BRUTE_TAU / BRUTE_SWING / BRUTE_PCT / BRUTE_MIN",
  "value": "0.8 / 0.9 s / 0.03 / 3",
  "meaning": "club brute HP (s of E); swing period and kills while planted"
 },
 {
  "name": "JAV_FROM / JAV_CD / JAV_FIRST / JAV_T / JAV_PCT / JAV_RANGE",
  "value": "4 / 3.0 / 0.8 / 0.6 / 0.004 / [6, 24]",
  "meaning": "javelin men: cadence, flight, kills per hit, dz window; ZT.javelin.hp 4 (×M.u)"
 },
 {
  "name": "ARCH_FROM / ARCH_L / ARCH_CD0 / ARCH_CD_SLOPE / ARCH_CD_MIN / ARCH_FIRST / ARCH_TWO",
  "value": "3 / 0.12 / 2.8 / 0.02 / 1.9 / 1.0 / 15",
  "meaning": "stand bow-rank volleys (halt only); L scales 0.4+0.6·count/max"
 },
 {
  "name": "SKILLS.volley",
  "value": "{name '화살비', base 1.3, slope 0.008, floor 0.85, L 0.12, lane true}",
  "meaning": "warn time for archer strips"
 },
 {
  "name": "TOWER_FROM / TOWER_TWO / TOWER_TAU / TOWER_X / TOWER_HW / TOWER_BACK",
  "value": "6 / 25 / 1.5 / 4.4 / 0.9 / 14",
  "meaning": "cannon tower (the reference pillar): stages, HP, position behind the stand front"
 },
 {
  "name": "TOWER_CD0 / TOWER_CD_SLOPE / TOWER_CD_MIN / TOWER_L / TOWER_FIRST / COIN_TOWER",
  "value": "4.5 / 0.03 / 3.2 / 0.18 / 1.6 / 5",
  "meaning": "cannon cadence and damage share; coins on destroy (×gcNow)"
 },
 {
  "name": "SHOCK_MIN",
  "value": "1.1 s",
  "meaning": "min travel time of the shock band on army stages (DEF_MODE)"
 },
 {
  "name": "START_BASE / START_STEP / START_F0 / START_FL / START_CAP",
  "value": "18 / 2 / 0.45 / 0.004 / 0.62",
  "meaning": "start ≈0.45·C (18 at n=1, 82 at n=10, 429 at n=40)"
 },
 {
  "name": "NU_TARGET / NU_MIN / NU_MAX",
  "value": "1.0 / 0.4 / 1.6",
  "meaning": "reward scale so the expected squad reaches 1.0·C at the boss after expected losses"
 },
 {
  "name": "GATE_GOOD / GATE_WEAK / GATE_NEG",
  "value": "[0.10,0.16] / [0.04,0.07] / [0.12,0.20]",
  "meaning": "gate values ×EN (good/weak ×nu); 3 gates per stage"
 },
 {
  "name": "GATE_RAISE / DIV_FROM / DIV_P / X2_ON",
  "value": "1.3 / 8 / 0.15 / 0",
  "meaning": "panel raise cap; ÷2 from n≥8 on 15% of bad rolls; no ×2 sources"
 },
 {
  "name": "VAULT_MEN / VAULT_MEN_ADD / JACKPOT_C / DRUM_V",
  "value": "0.12 / 3 / 0.3 / 0.06",
  "meaning": "vault men ·C+ADD (×nu); jackpot ≥0.3·C; drum men ·EN"
 },
 {
  "name": "HORDE_GOOD / HORDE_WEAK / WALL_V0 / WALL_CAP / CHARGE_A",
  "value": "0.14 / 0.06 / 0.15 / 0.08 / 0.08",
  "meaning": "smaller special-segment rewards (·EN)"
 },
 {
  "name": "CHARGE_CAP / CHARGE_MUL",
  "value": "0.2 / [1.3, 1.4, 1.5]",
  "meaning": "charge gate cap ·EN; capMul for n<15/<25/≥25"
 },
 {
  "name": "ELITE_V / STAR5_V / GAIN_CAP",
  "value": "0.12 / 0.08 / 0.2",
  "meaning": "elite and duplicate-5★ men (·EN); any non-tile, non-jackpot gain ≤0.2·C"
 },
 {
  "name": "TILE_BASE / TILE_MAXN / TILE_KS",
  "value": "0.5 / 120 / [1,2,3,5,10,20,50,100]",
  "meaning": "tile budget 0.5·C·nu; tile value k keeps ≤120 tiles"
 },
 {
  "name": "TILE_TRAIN / TILE_GAP / TILE_CAPT / SPLIT_TILE / TILE_X",
  "value": "8 / 1.2 m / 0.65 / 0.4 / −3.65",
  "meaning": "halt train size; column spacing; expected capture for nu; split share; wall-walk x (y 0.30)"
 },
 {
  "name": "LX",
  "value": "{wave .035 (per block), stand .11, split .03, horde .04, zpile .05, wall .03, barrel .03, charge .02, saw .04, elite .04}",
  "meaning": "expected loss per segment ×EN(s); fitted by calib.mjs"
 },
 {
  "name": "KILL_W",
  "value": "0.08",
  "meaning": "coin kill points per block body (individuals 1)"
 },
 {
  "name": "unchanged",
  "value": "TOK_VZ −3, TOK_AHEAD 45, GATE_STEP 0.06, FIRE_RATE 0.8, FIRE_CAP 0.4, OVERKILL 1, ALIVE_CAP 75, ARMY_RATIO/MARGIN/FIRE_T, HOLD_GAP 12",
  "meaning": "kept; FIRE_CAP still sets pierce; ARMY_MARGIN retune is a campaign item"
 }
]

## tables
The numbers come from the model with D = 1, using refLM and refEM from the v5 build, SPEED 8, HALT_D 18 and STAND_V 2.6. v5 figures are the expected bot's campaign (camp_expected_0).

A. FIRE (rifle, 1 star, 1 Hz)
| count | v5 shots/s | v6 beams/salvo | v6 visible beams/s | damage/beam (soldier-s) | bodies/beam at n=10 (lane, 4.7) |
|---|---|---|---|---|---|
| 12 | 9.6 | 3 | 3 | 4.0 | 0.9 |
| 20 | 16.0 | 4 | 4 | 5.0 | 1.1 |
| 40 | 20.0 | 6 | 6 | 6.7 | 1.4 |
| 100 | 24.8 | 10 | 10 | 10 | 2.1 |
| 250 | 28.8 | 14 | 14 | 17.9 | 3.8 |
| 470 | 28.8 | 14 | 14 | 33.6 | 7.2 |

Other weapons at count 100 (v6 vs v5):
| Weapon | v6 | v5 |
|---|---|---|
| minigun | 9 x 1.6 = 14.4/s | 34.7/s |
| shotgun | 6 beams x 3 pellets x 0.8 = 14.4 pellets/s | 20 |
| rocket | 4 x 0.6 = 2.4/s | 6 |
| laser | 8 x 0.8 = 6.4/s | 6.4 |
| flame | 9 puffs/s | 14.4 |

Rate upgrades speed up the cadence by at most x1.25, reached at upgrade level 23.

B. ENEMY VOLUME PER STAGE (boss stages; army stages have 1 stand plus the finale army of 2.4-3.4 x C)
| n | C | S0 | lane block first / mid / final | stand A / B | body HP lane / stand (soldier-s) | bodies (≈) | x C | v5 kills |
|---|---|---|---|---|---|---|---|---|
| 1 | 40 | 18 | 8 / 11 / 17 | 35 (one, soft .75) | 5.1 / 6.1 | 95 | 2.4 | 75 |
| 3 | 68 | 31 | 8 / 19 / 30 | 89 (one) | 5.0 / 5.9 | 200 | 2.9 | 193 |
| 5 | 98 | 44 | 10 / 28x2 / 43x2 | 119 / 154 | 4.9 / 5.8 | 510 | 5.2 | 192 |
| 10 | 176 | 82 | 20 / 53x2 / 81x2 | 226 / 289 | 4.7 / 5.5 | 960 | 5.5 | 216 |
| 20 | 349 | 174 | 44 / 114x2 / 172x2 | 484 / 610 | 4.4 / 5.2 | 2200 | 6.3 | 283 |
| 40 | 769 | 429 | 111 / 274x2 / 402x2 | 1159 / 1416 | 4.1 / 4.9 | 5300 | 6.9 | 317 |

- Bodies include barracks pulses (about 0.08·EN per 1.5 s per split) and boss summons (2 x 0.12·C per cast).
- Stand B depth: 3 rows at n=1, 12 rows (6 m) at n=10, 55 rows (27.5 m) at n=40. The n=40 block runs off the top like the reference army.
- Bodies killed per stand salvo: 0.8 (n=1), 2.1 (n=10), 3.8 (n=20), 9 (n=40), so each pulse knocks a visible chunk off the count.

C. EXPECTED SQUAD (target net path EN(s); the real path is a sawtooth that dips at stands)
| n | s=0 | .2 | .4 | .6 | .8 | boss | peak/S0 | v5 bot start→boss |
|---|---|---|---|---|---|---|---|---|
| 1 | 18 | 23 | 28 | 34 | 39 | 40 | 2.2 | 6→69 |
| 3 | 31 | 40 | 49 | 57 | 66 | 68 | 2.2 | 8→54 |
| 5 | 44 | 57 | 69 | 82 | 95 | 98 | 2.2 | 12→116 |
| 10 | 82 | 104 | 126 | 148 | 170 | 176 | 2.1 | 27→296 |
| 20 | 174 | 215 | 256 | 297 | 339 | 349 | 2.0 | 75→421 |
| 40 | 429 | 509 | 589 | 669 | 749 | 769 | 1.8 | 258→1647 |

- Gross gain / loss per stage: n=1 +30/-8; n=10 +150/-65; n=20 +300/-125; n=40 +620/-280.
- Gain sources at n=10, nu ≈ 1.2: tiles ≈ 69 (about 46%), 3 gates ≈ 54, vault ≈ 22, drums ≈ 6.
- Largest single gain ≤ 0.2·C; the largest in v5 was 0.6·C.
- nu check: n=1 → 1.00, n=10 → 1.2, n=40 → 0.94, so it is no longer stuck at its floor.

D. RUN-PHASE ATTRITION (expected bot, fraction of C; targets that calib.mjs fits through LX)
| source | n=1 | 3 | 5 | 10 | 20 | 40 |
|---|---|---|---|---|---|---|
| stand grind leak | .04 | .05 | .10 | .13 | .13 | .13 |
| volleys (bow rank) | 0 | .02 | .03 | .03 | .04 | .04 |
| cannon tower | 0 | 0 | 0 | .03 | .03 | .04 |
| javelins | 0 | 0 | .01 | .03 | .03 | .03 |
| club brute | 0 | .01 | .02 | .02 | .03 | .03 |
| lane, barracks and summon crashes | .05 | .06 | .06 | .07 | .08 | .09 |
| traps and gates | .02 | .03 | .03 | .03 | .04 | .04 |
| total | .11 | .17 | .25 | .34 | .38 | .40 |

- In absolute terms at n=10: about 60. v5 lost 1-9 at n=10.
- Accepted bands: n ≤ 3 .08-.22; n 4-10 .18-.38; n ≥ 15 .28-.45.
- Target loss mix:
  - grind (stand + lane + barracks + summon): 50-65%
  - ranged (javelin + volley + cannon): 20-35%
  - brute: 5-12%
  - traps and gates: ≤ 15%

E. STAND LEAK vs DPS RATIO r (n=10, SR 1.65; CRASH_CAP 0.25)
| r | D | kill share f | λ | loss/stand (·EN) | cap 0.25·count binds? |
|---|---|---|---|---|---|
| 0.5 | .62 | .77 | 23% | 0.235 | yes, about 0.125 |
| 0.7 | .78 | .85 | 15% | 0.19 | yes, about 0.175 |
| 0.85 | .89 | .90 | 10% | 0.15 | no |
| 1.0 | 1.0 | .95 | 5% | 0.08 | no |
| 1.2 | 1.14 | 1.0 | 0% | 0 (bigger crowd, more kills) | no |

F. TIME PER STAGE (model)
| n | run | halts | boss/finale | total | v5 bot |
|---|---|---|---|---|---|
| 1 | 34 s | 1 x 6.6 | ≈8 | ≈49 s | 38 |
| 10 | 47 | 2 x 6.6 | ≈10 | ≈70 | 66 |
| 40 | 71 | 2 x 6.6 | ≈12 | ≈96 | 85 |

Stage time goes up 10-15%. The levers are SPEED (8 vs 8.5), STAND_V and stands per stage.

G. CAMERA LANDMARKS (390x844)
- Squad disc: y 531-622, 161 px wide.
- Our label: 401.
- Contact line: 522.
- Giant at 8 m: feet 367, head about 216.
- Army front at 11 m: 314; army label 167.
- Stand halt front at 18 m: 220.
- Cannon tower base at 32 m: 102, top off-screen.
- Top edge: 54.7 m.
- Caption centre: 712.

## implementation_steps
[
 {
  "where": "(a1) p1.html · world constants (lines 318-321: `const SPEED = 9; const FAR = 100; const CAM_BACK = 7;`)",
  "change": "- CAM_BACK = 24.\n- `const FAR = 100` → `let FAR = 82`.\n- `const SPEED = 9` → `let SPEED = 9`. Group d sets it from K.SPEED.\n- Add `const REF_AR = 300 / 168, ROAD_FRAC = 0.47;` and `let REF_H = 0, REF_OFF = 0, SQUAD_Y = 0, VIEW_D = 0, envCanvas = null, fogGrad = null;`.\n- ROAD, LANES and MAXDRAW stay."
 },
 {
  "where": "(a2) p1.html · camera globals (lines 525-527) + resize() (line 536)",
  "change": "- Globals become `let seaGrad, failVig, stripes;`. Drop skyGrad, hazeGrad, vignette, sunGlow, mesas, skyGradC, hazeGradC and towers.\n- resize():\n  - W = Math.max(240, Math.min(bw, Math.round(bh * 0.5))). Keep the H, DPR and canvas sizing.\n  - Then set REF_H, REF_OFF, F = W*ROAD_FRAC*CAM_BACK/ROAD, SQUAD_Y, HOR, CAM_H, VIEW_D and FAR = Math.min(130, Math.ceil(VIEW_D + CAM_BACK) + 3), as in the visual spec.\n  - seaGrad = createLinearGradient(0, 0, 0, H) with stops 0 #468ff7, .45 #3a7bf4, .8 #346be9, 1 #2f62dc.\n  - fogGrad: linear from 0.88H to H.\n  - Keep failVig and stripes. Delete the sky, haze, sun, vignette, mesa and tower code.\n  - $('hCap').style.top = Math.round(Math.min(REF_OFF + 0.917*REF_H, H*0.93 - 20) - 22) + 'px'.\n  - Last line: bakeEnv(). It is a hoisted function declaration in p4, first called from start() after every const exists.\n- CSS line 36: #app background #3a7bf4."
 },
 {
  "where": "(a3) p4.js · new bakeEnv() after drawGround; drawGround() (line 88); delete drawSky (64), drawSkyCastle (934), drawGroundCastle (954), drawParapets (1005)",
  "change": "- bakeEnv():\n  - Create or resize envCanvas to ((W+80)*DPR) x (H*DPR). Swap ctx to its context with setTransform(DPR,0,0,DPR,40*DPR,0).\n  - Save camZ and camX, set camZ = ENV_Z and camX = 0.\n  - Draw the 5 layers from the visual spec, far to near, with quad/P/hash. Cover z from ENV_Z+0.6 to ENV_Z+FAR; merlons are 0.7 m on, 0.5 m off.\n  - Restore ctx, camZ and camX.\n- drawGround():\n  - Blit with ctx.save(); ctx.transform(1,0,-camX/CAM_H,1,camX*HOR/CAM_H,0); drawImage(envCanvas,-40,0,W+80,H); restore().\n  - Then sea glints on the scenery camera: one Path2D, 30 strokes (10 under QLOW) at hashed x outside ±4.7, z drifting -0.8 m/s modulo FAR.\n  - Then on the moving camera: split lane tints with the new colours and icons ['+1','⚔','★'], and the finish line. The haze fill at the end is removed.\n- castleOn() returns true for now (b removes the branches)."
 },
 {
  "where": "(a4) p4.js · fade (line 62), drawProps (163) and castle/desert prop helpers (179-230, 1025-1064), drawEntities (791), render (900)",
  "change": "- fade = dz => clamp((FAR - dz) / 3, 0, 1).\n- drawProps keeps only the moving distance markers: P(ROAD + 0.3, 0.45, z) on the right wall top; drawSign is restyled in b11.\n- Delete drawPropsDesert, drawHedgehog, drawSandbags, drawDrums, drawRock, drawPropsCastle, drawTower and drawBanner.\n- drawEntities: inView reads the dynamic FAR. Also skip any entry whose P(x,0,z).y < -40, except bosses, towers, vault and crate.\n- render:\n  - Replace drawSky() with `ctx.fillStyle = seaGrad; ctx.fillRect(-40,-40,W+80,H+80)`.\n  - Remove the vignette fillRect.\n  - After ctx.restore(), fill fogGrad over 0..H. Then draw the lose overlay (failVig) as today."
 },
 {
  "where": "(a5) p3.js · startArena() line 11",
  "change": "`if (zb.z - camZ < FAR) burst(...)` → `if (zb.z - g.dist < 93) burst(...)`. 93 is v5's FAR-CAM_BACK. The burst draws on Math.random, so it must not depend on the screen.\n\nGATE a: smoke-load at 390x844, 360x800, 1280x800; regress.mjs (no preset needed yet) must be 14/14."
 },
 {
  "where": "(b1) p1.html · K (lines 275-317) + after K",
  "change": "- Add `DEF_MODE: 1, MAN_H: 0.35, FORM_C: 0.098, ARMY_VCOLS: 26, ARMY_VGAP: 0.5, ARMY_HOLD: 8, SHOCK_MIN: 1.1, SPR_CAP: 1000, ENEMY_SPR: 180, ENEMY_SPR_LOW: 110`.\n- Change ARMY_GAP 5→3 (line 299), PILE_DY 0.64→0.30 and PILE_LEAN 0.10→0.05 (line 306).\n- After K: `const V5 = { DEF_MODE: 0, FIRE_MODE: 'stream', SPEED: 9, ARMY_GAP: 5 };`. Groups c and e add their keys.\n- `const vr = mulberry(0x5eed), vrand = (a, b) => a + vr() * (b - a);` is the only randomness new visual code may use."
 },
 {
  "where": "(b2) p1.html · FORM / DRAW_ORDER / squadDims (lines 611-626)",
  "change": "- Keep the old loop as FORM_V5.\n- Add FORM_V6 with r = K.FORM_C*sqrt(i), a = 2.39996*i, z = sin(a)*r and no 0.8 squash.\n- `const FORM = FORM_V6` (drawing); DRAW_ORDER is built from FORM_V6.\n- `const formG = () => K.DEF_MODE ? FORM_V6 : FORM_V5` (gameplay).\n- squadDims(count): when !K.DEF_MODE, return the exact v5 object plus R. Otherwise m = min(count, MAXDRAW), R = K.FORM_C*sqrt(max(1, m)) + 0.12, and return {m, kx: 1, kz: 1, rx: max(0.75, R+0.05), rz: max(0.6, R), sf: 1, R}."
 },
 {
  "where": "(b3) p1.html · ZT (350), ARCH (361), SKILLS (375), themeOf (465)",
  "change": "- Add `const ZV = { walker: 1, swarm: 0.9, runner: 1, shield: 1.05, armored: 1.1, bloater: 1.15, javelin: 1.05, brute: 3.0, elite: 5.7 }`.\n- ARCH renames: butcher '도끼 장군' acc 'axe'; queen '화염 술사' acc 'jars'; jugg '철갑 장군' acc 'cannon'; giant keeps '거인 장군' acc 'club' and loses its cape.\n- Give each entry palette keys {tunic, shade, skin, hair}, read by drawChampion. Skills are unchanged.\n- SKILLS names: acid '불기름 투척', boulder '포격', summon '증원 호출'.\n- themeOf = () => 'castle'."
 },
 {
  "where": "(b4) p2.js · SEGNAME/SEGHINT (14-25), themed (512), palettes GOO/ACID (458-464), computePts (1002), shoot (692), sawHit; p3 LOSS_TIP (574), castSkill callouts; p5 showResult tip",
  "change": "- themed() always replaces 좀비 둥지→적 병영, 좀비 탑→성벽 공성, 좀비 떼→적병 떼, 좀비가→적병이, 좀비→적병, 돌연변이 대장→적 기사단장.\n- Edit the literals directly too:\n  - SEGHINT.split '왼쪽 +1 / 가운데 적 병영 / 오른쪽 보물 탑'\n  - callouts '불길 내려찍기!', '불기름 투척!', '포격!', '증원 호출!'\n  - win tip '적이 조금 더 단단해져요'\n  - elite banner sub '적 기사단장'\n- GOO = ['#d8262c','#ff6b57','#7a1a1a','#e8d8c0']; ACID = ['#ff8a1a','#ffd04a','#8a3a10'] (names kept).\n- computePts, shoot and sawHit read formG() instead of FORM. Drawing keeps FORM_V6."
 },
 {
  "where": "(b5) p2.js · makeArmy (line 428); p3.js · updateBoss (383, 385, 401-402, 424), castSkill shock (124); p2 updateZones (1372)",
  "change": "- makeArmy: z = L.len + (K.DEF_MODE ? K.ARMY_HOLD : K.HOLD_GAP) + K.ARMY_GAP.\n- p3: `const holdGap = () => G.army && K.DEF_MODE ? K.ARMY_HOLD : K.HOLD_GAP;`. Replace the 5 K.HOLD_GAP reads in updateBoss. summon and startShield stay: they only run on boss stages.\n- Shock: under DEF_MODE, T = max(K.SHOCK_MIN, (z0 - g.dist)/9), tHit = tMove + T, and the band gets v = (z0 - g.dist)/T.\n- updateZones: `zn.bz -= (zn.v || 9) * dt`."
 },
 {
  "where": "(b6) p2.js · lose() (501), stepTumblers (812), newRun (439)",
  "change": "- lose(n, src, raw, seg, sx): after n > 0, call hurtFx(n, sx):\n  - G.hurtT = 0.3.\n  - If G.t - G.hurtFxT > 0.1, push min(8, n) tumblers into G.blueFx from the disc edge toward sx (default: front), using vr only.\n- Record g.stats.segLoss[seg || SRC_SEG[src] || 'other'] += n and g.stats.maxLoss.\n- SRC_SEG = {gate: 'gate', saw: 'saw', boss: 'boss', enrage: 'boss', elite: 'elite'}.\n- stepTumblers(fx, dt, quiet): quiet skips the final burst.\n- newRun adds blueFx: [], hurtT: 0, hurtFxT: -9.\n- update() decrements hurtT and steps blueFx quietly."
 },
 {
  "where": "(b7) p2.js · special() zpile branch (wallH/hid lines)",
  "change": "- hid = Math.max(0, Math.floor((0.32*Tw + 0.1 + 0.05 - 0.72)/0.64) + 1). These are v5 literals, so the cover tiers do not change.\n- wall.h = K.DEF_MODE ? K.PILE_DY*hid + 0.15 : 0.32*Tw + 0.1. It is visual.\n- rows only drive drawing."
 },
 {
  "where": "(b8) p4.js · drawSquad (329), drawSoldier (352), drawSoldierRaw (377), drawFlyers (852), SPR cache",
  "change": "- drawSquad:\n  - First the base: groundEllipse(g.x, g.dist, d.R) side and top, the studs sprite and the hurt flash.\n  - Soldiers at FORM_V6[i] with k = 1. Height h = bucket(K.MAN_H*p.s*k) (1 px buckets below 16, 2 px above).\n  - The muzzle flag is now `t - g.muzzle[i] < 0.05`, set only for fired slots (c5).\n- drawSoldierRaw draws the bell sprite from the visual spec, with no shadow.\n- drawFlyers uses FORM_V6.\n- SPR insert helper: `if (SPR.size > K.SPR_CAP) { let i = 0; for (const k of SPR.keys()) { SPR.delete(k); if (++i >= 300) break; } }`. Use it in every sprite baker.\n- Draw G.blueFx with the blue sprite after drawFlyers."
 },
 {
  "where": "(b9) p4.js · redSprite (1066), drawRedRaw (1084), drawPileMan (1115), drawRedman (1135), drawZombie (401), drawRedZombie (1149), drawZomBody (1127)",
  "change": "- Red palette and silhouette as in the visual spec; poses ''/'C'/'T'; variants keyed in the sprite key.\n- drawRedman h = bucket(K.MAN_H*u).\n- drawZombie(zb, p, t) becomes drawRedUnit: h = K.MAN_H*ZV[zb.type]*u.\n  - brute and elite call drawChampion(zb, p, t, ZV*MAN_H).\n  - Other types draw the red sprite with their accessories.\n  - The bloater ring, plank cracks, HP bars at y - 1.25h, the elite pill '적 기사단장' and the flash all stay.\n- Delete the desert body path, drawZomBody and SHIRTS use."
 },
 {
  "where": "(b10) p4.js · drawBoss (497) → drawChampion; drawZones (242) acid colours and boulder",
  "change": "- drawChampion(e, p, t, hM): boss h = (G.army ? 3.3 : 3.8)*e.scale*u. Individuals pass hM.\n  - Geometry and archetype accessories as in the visual spec; poses kept.\n  - Set bs.headY = top of head. Keep bs.mark, shield and rage overlays.\n  - bossDie's burst colours become [A.tunic, '#ffd34d'].\n- drawZones: acid edge #ffb02e and fill #ff8a1a. The flying rock becomes a cannonball #3a3a40 with highlight #6a6a72 and a #ffd04a spark."
 },
 {
  "where": "(b11) p4.js · drawVault (630), drawNest→drawBarracks (660/1171), drawDrum (677), drawBarrel (691), drawWallBags (701), drawSaw (713), drawGate (759), drawSign (231)",
  "change": "- Vault: 5 m stone tower; crate: plinth.\n- Barracks becomes the only nest drawer.\n- Supply crates, powder kegs, timber barricade and stone posts.\n- Gate panels: good rgba(30,120,255,.5) with top bar #2f86ff; bad rgba(230,50,50,.5) with #e0282e; posts 0.25 x 2.4 m stone.\n- Plaques: stone #d7c2ae, text #5a4a3a, '적군 Nm' / 'BOSS Nm'.\n- Vault/crate hits add chip bursts (via vrand) in hitObj's flash path.\n- All colours as in the visual spec."
 },
 {
  "where": "(b12) p2.js · updateSpawners stream token push (line ~1048); p4.js · drawToken (742)",
  "change": "- Token x and y: lane 0 → x = -ROAD - 0.65, y = 0.30; lane 2 → x = ROAD - 0.45, y = 0; lane 1 → LANES[1], y = 0. Visual only.\n- drawToken: P(tk.x, tk.y || 0, tk.z). Draw the baked blue tile sprite, cached per (k, 2 px bucket of px/m).\n- Pickup pop and flash; grey on miss; dashed lane-0 guide while a lane-0 token is within 30 m."
 },
 {
  "where": "(b13) p4.js · ARMY_SCALE/drawArmy (1201), pileH (1279), drawPile (1281), drawTumblers (1311), drawZPile (1337), drawRedSquad (1375)",
  "change": "- ARMY_SCALE = 1.\n- Add drawCrowdRows(x0, x1, vcols, zFront, count, sprRows, moving, press, t) with baked row strips keyed `strip${vcols}${off}${ph}@DPR`.\n- drawArmy calls it with (-ROAD+.2, ROAD-.2, 26, ar.z, ar.count, 6 (3 under QLOW) minus pile tiers, ...), with the pile drawn between ranks.\n- drawPile: 2 sprites per column per tier at colX ± 0.11 (1 under QLOW); y uses PILE_DY.\n- pileH and drawTumblers: sc = K.MAN_H.\n- drawZPile: hr = K.MAN_H*pz.s.\n- drawRedSquad (V5 only) stays on FORM_V6 with MAN_H. Labels are styled in f."
 },
 {
  "where": "(b14) p3.js · updateClash volley beams (330-345)",
  "change": "- Keep the existing Math.random slot pick.\n- Source: FORM_V6 slot with y 0.34. Target ty = K.PILE_DY*(h-1) + 0.25. life 0.22.\n- Step `K.DEF_MODE ? 0.012 : 0.035`.\n\nGATE b: regress with the V5 preset must be 14/14. Take shots next to img3_x4 (road 0.94W at the squad, disc 0.41W)."
 },
 {
  "where": "(c1) p1.html · K line 313, WEAPONS (336-343), V5",
  "change": "- Add `FIRE_MODE: 'salvo', SALVO_HZ: {rifle: 1.0, minigun: 1.6, shotgun: 0.8, rocket: 0.6, laser: 0.8}, SALVO_MAX: {rifle: 14, minigun: 9, shotgun: 6, rocket: 4, laser: 8}, SALVO_A: 1, SALVO_MIN: 2, SALVO_SPREAD: 0.08, SALVO_RATE_EXP: 0.25, SALVO_RATE_CAP: 1.25, SHEAF_BEND: 0.3, SHOTGUN_VIS: 3, FLAME_PS: 9`.\n- WEAPONS: add vspd (75/80/44/28/140/22), crowd (1/1/1.1/1/1/1.25) and tail (5/3.5/1/0.8/16/0).\n- V5 already holds FIRE_MODE 'stream'."
 },
 {
  "where": "(c2) p2.js · newRun (439)",
  "change": "Add vol: 0, vq: [], vMain: null and stats.salvos = 0, stats.beams = 0."
 },
 {
  "where": "(c3) p2.js · fireWeapon (658)",
  "change": "- If K.FIRE_MODE !== 'salvo' or !K.SALVO_HZ[id]: keep the v5 body. Under salvo, flame's ev = min(count*K.FIRE_RATE*rateMul(), K.FLAME_PS).\n- Else:\n  - hz = K.SALVO_HZ[id]*min(K.SALVO_RATE_CAP, rateMul()**K.SALVO_RATE_EXP); g.vol += hz*dt.\n  - If g.vol >= 1 and the queue is empty:\n    - g.vol = min(g.vol - 1, 1).\n    - nb = clamp(round(K.SALVO_A*sqrt(count)) + star - 1, K.SALVO_MIN, K.SALVO_MAX[id]); pel = shotgun ? K.SHOTGUN_VIS : W.pellets; per = squadDPS()/(hz*nb*pel).\n    - Slots: indices i < d.m with formG()[i].z >= 0 (all if too few), sorted by x, picked at floor((j+.5)*len/nb).\n    - g.vMain = {o: aimT, tx: aimTX} after aimAt(g.x, g.dist+.3, W, W.vspd).\n    - Push {t: g.t + K.SALVO_SPREAD*j/nb, slot, per, pel}; sfx('volley'); stats.salvos++.\n  - Drain due queue entries into shoot()."
 },
 {
  "where": "(c4) p2.js · aimAt (667)",
  "change": "- New signature aimAt(x, z, W, spd = W.spd). Every W.spd inside becomes spd.\n- Set module vars aimT (the chosen zombie, obj or boss, or null) and aimTX (the x aimed at that target's z).\n- Stream mode passes W.spd, so the results are identical to v5."
 },
 {
  "where": "(c5) p2.js · shoot (692)",
  "change": "- shoot(W, per, slot, pel). When slot is undefined, keep the v5 random slot pick.\n- f = formG()[slot]; spd = salvo ? W.vspd : W.spd.\n- vx = W.aim > 0 ? aimAt(x, z, W, spd) : 0.\n- If salvo, aimT exists and aimT === g.vMain.o: vx += K.SHEAF_BEND*((g.vMain.tx - x)/(max(1, aimT.z - z)/spd) - vx).\n- Bullets get spd, ty and tz (target heights from the visual spec) and z0. g.muzzle[slot] = g.t.\n- The per-shot sfx runs only in stream mode. stats.beams++."
 },
 {
  "where": "(c6) p2.js · hitZPile qn (line 852); p3.js · setState (40)",
  "change": "- qn = K.FIRE_MODE === 'salvo' ? Math.min(12, Math.ceil(dmg/o.unitHP) + 1) : Math.ceil(1/K.FIRE_CAP).\n- setState: `if (K.FIRE_MODE === 'salvo' && (s === 'recover' || s === 'exposed' || s === 'stagger' || s === 'stun')) G.vol = Math.max(G.vol, 1);`."
 },
 {
  "where": "(c7) p4.js · drawBullets (822), drawBeams (1391); p5.js · SFX_GAP/sfx (30-67)",
  "change": "- drawBullets: rising streaks batched into per-kind glow and core Path2Ds, as in the visual spec.\n- drawBeams: bowed quadratics in 'lighter'.\n- sfx 'volley': noise(0.12, 0.09, 2600) + blip(1100, 0.06, 'square', 0.03, 0.5); gap 0.12.\n\nGATE c:\n- regress (V5) 14/14.\n- measure.mjs: rifle beams/s ≤ 14.\n- Boss U within ±0.1 of v5, bossT within ±20%."
 },
 {
  "where": "(d1) p1.html · K + V5 + world constants",
  "change": "- Add SPEED: 8, ZSPD: 0.8 and every block, stand and attrition knob from the knobs list:\n  - BLOCK_*, LANE_*, WIDE_*, STAND_*, HALT_D, STAND_V, STAND_MAX_T\n  - D_*, GRIND_*, CRASH_CAP\n  - NEST_R, HORDE_R, HORDE_V, SUMMON_R, CAST_R\n  - BRUTE_*, JAV_*, ARCH_*, TOWER_*, COIN_TOWER, KILL_W\n  - LX {...}\n- V5 already has SPEED 9.\n- SKILLS.volley = {name: '화살비', intro: 3, base: 1.3, slope: 0.008, floor: 0.85, L: 0.12, lane: true}."
 },
 {
  "where": "(d2) p1.html · ZT (350), makeModel (513)",
  "change": "- ZT.javelin = {hp: 4, r: 0.32, spd: [1.2, 1.4], steer: 0, pct: 0, min: 1, h: 0.95, one: 1}.\n- `one` values: walker 1, swarm 1, runner 1, shield 2, armored 2.\n- makeModel:\n  - M.LR = .35 + .10*ramp(n,20) (via K); M.SR = K.STAND_R0 + K.STAND_RK*ramp(n,20).\n  - M.Texp = (K.STAND_RANGE - K.HALT_D)/K.SPEED + (K.HALT_D - 1.6)/K.STAND_V; M.STAND_T = K.STAND_U*M.Texp/(1 - K.LEAK_EXP).\n  - M.u = s => max(1, M.E(s)*K.LANE_T*Zf(n)*creep(n)/(M.LR*M.EN(s))).\n  - M.us = s => max(1, M.E(s)*M.STAND_T*creep(n)/(M.SR*M.EN(s)))."
 },
 {
  "where": "(d3) p2.js · SEGDEF/SEGNAME/SEGHINT (3-25), genStage deck (54-90) and layout (92-108)",
  "change": "- SEGDEF.stand = {intro: 1, w: 0}; SEGNAME.stand '방어선 사수'; SEGHINT.stand '멈춰 서서 막아요 · 닿으면 1:1로 줄어요 · 왼쪽 +1 / 오른쪽 포탑'.\n- Under DEF_MODE:\n  - unlocked excludes redsquad and stand.\n  - nStand = n < 5 ? 1 : kind === 'army' ? 1 : 2, pushed as forced entries. The total stays max(deck.length, Kd + bonus), stands included.\n  - ok() also rejects a stand at i = 0 when o.length > 2, and a stand next to stand, elite or horde.\n  - Layout: replace `i % 2 === 1` with `i === 1` (one mid gate).\n  - Stand len = 30 + min(30, 0.5*ceil(SR*EN(s)/26)), with its front at z0 + 26.\n  - Push segs entries for 'wave' and 'stand' too. Consumers already filter by type."
 },
 {
  "where": "(d4) p2.js · genStage builders (zt 182, wave 268, split 301, special 335, build loop 403)",
  "change": "- zt(): under DEF_MODE, spd *= K.ZSPD and hpBase defaults to M.u(s).\n- New block(shape, kind, x, z, R, unitHP, opt): pushes {type: 'block', ...fields, hw by shape (lane .95, wide 1.9, full 2.6, mini min(.95, .12*sqrt(R) + .3)), hittable: true, dead: false, flash: 0, fx: [], dda: true, seg}.\n- march(z0, s, slot) replaces wave() under DEF_MODE, per the lane-block rules: pairs, wide, brute, bomber, javelins (followers with zb.follow and zb.lead) and drum as v5.\n- stand(p):\n  - The block at z0+26 with N = pretty(max(K.STAND_MIN, M.SR*EN*soft)), unitHP M.us(s), stand: true, state 'hold', train: K.TILE_TRAIN, volley flag n >= ARCH_FROM.\n  - Brute and javelins with follow.\n  - Tower (n >= TOWER_FROM and (last stand or n >= TOWER_TWO)): {type: 'tower', x: K.TOWER_X, z: front + K.TOWER_BACK, hw: K.TOWER_HW, h: 7, hp/max: M.hp(s, K.TOWER_TAU), stand: blk, cd: K.TOWER_FIRST, hittable: true, ranged: true}.\n- special(), DEF_MODE:\n  - wall: march(z0+20, s, .5) with two lane blocks.\n  - charge: march(z0+6, s, .4).\n  - barrel: march(z0+8, s, 1.2) + bomber; barrels' hp and w use M.u.\n  - saw: the trickle event carries hp = M.u(s).\n  - redsquad: not generated.\n- Record lw[type] += EN(s_p)*w_p for calibration and return it in the stage object."
 },
 {
  "where": "(d5) p2.js · newRun (439)",
  "change": "- First line: `SPEED = K.SPEED;`, before genStage, because split's `every` reads SPEED.\n- Add missiles: [], killPts: 0, lw: L.lw.\n- Add stats.gainBy {}, maxGain 0, maxLoss 0, segLoss {}, standLeak [], bodies 0, onScreen {march: [0,0], stand: [0,0]}."
 },
 {
  "where": "(d6) p2.js · new block core near hitObj (911); hitObj; updateBullets (743); destroyObj (924)",
  "change": "- updateBlock(o, dt): activation and D; movement rules; contact → grind (cap, rout); stand halt start (standStart: g.halt = o, callout, first-time banner, halt train tokens at g.dist+6+1.2i lane 0, o.haltT); failsafe; rout fade.\n- blockDown(o, how): kills, burst, floatText '격파!' or '돌파!'. If g.halt === o, run standEnd: push standLeak, cancel pending 'volley' zones, set g.halt = null.\n- hitObj: case 'block':\n  - Return 0 when routed.\n  - mul = (b.splash ? 1.6 : 1)*(WEAPONS[b.kind]?.crowd || 1).\n  - If dmg*mul >= remaining: kill all and return the leftover/mul.\n  - Else accumulate, kill floor(acc/unitHP); g.kills += k, g.killPts += k*K.KILL_W; pileTumble (capped). Return 0.\n- hitObj returns 0 for the other types.\n- updateBullets kind 2: `const ov = hitObj(...); if (ov > 0 && !b.splash && !b.pierce && K.OVERKILL > 0) { b.dmg *= K.OVERKILL*ov/dmg; (b.hit ||= []).push(h.obj); continue; }`.\n- destroyObj 'tower': burst, '포탑 파괴!', runCoins += round(K.COIN_TOWER*gcNow())."
 },
 {
  "where": "(d7) p2.js · updateObjs (1112)",
  "change": "- case 'block': updateBlock.\n- Inside it, for a halted stand with o.volley:\n  - o.volT counts down; first at K.ARCH_FIRST, period max(K.ARCH_CD_MIN, K.ARCH_CD0 - K.ARCH_CD_SLOPE*(n-1)).\n  - Cast laneStrip(g.lane, g.dist-2.5, g.dist+3.5, warnT(SKILLS.volley), Lof(K.ARCH_L)*(.4+.6*o.count/o.max), 'volley', {arrows: {x0: o.x, z0: o.z+1.5}, seg: 'stand'}).\n  - From n >= K.ARCH_TWO, add a second strip on another lane.\n  - fairCheck, then commitZones; on failure retry in 0.3 s; firstTele() the first time.\n- case 'tower': while G.halt === o.stand, cd -= dt. When it reaches 0, cast the boulder-path circle (r 1.1, src 'cannon', seg 'stand', rock {x0: o.x, z0: o.z}) through fairCheck. o.dead when z < g.dist - 2.\n- Every lose() from zones passes zn.seg."
 },
 {
  "where": "(d8) p2.js · spawnZombie (601), updateZombies (1215), new updateMissiles",
  "change": "- spawnZombie: under DEF_MODE, spd *= ZSPD.\n- updateZombies under DEF_MODE:\n  - Followers copy their block's z - lead (and keep x) until the block dies or routs.\n  - Javelin throws push g.missiles {kind: 'jav', x0, z0, t0, t1: g.t + K.JAV_T, seg}.\n  - Contact:\n    - brute → plant (no death): z pinned, swing timer → lose(max(K.BRUTE_MIN, ceil(K.BRUTE_PCT*count))*armorMul, 'brute', true, zb.seg, zb.x).\n    - bloater → v5 rule, src 'bomb'.\n    - others → lose(ZT.one, 'contact', false, zb.seg, zb.x).\n  - Bodies still count g.kills, and killPts += 1 in kill().\n- updateMissiles: at t1, lose(max(1, round(K.JAV_PCT*g.count)), 'javelin', false, m.seg, m.x0) and a blue burst via vrand. Cap 24.\n- stats.onScreen: every 0.5 s, sample the live bodies (block counts + individuals) with -2 < dz < 60, under 'stand' while halted by a stand, else 'march'."
 },
 {
  "where": "(d9) p2.js · aimAt (667) priorities, DEF_MODE only",
  "change": "- Order:\n  1. A planted brute: aim at it for every slot.\n  2. Ranged targets with 0.5 < dz < W.range: javelin individuals within |dx| < 1.3, and towers within |dx| < hw + 1.2. Take the nearest.\n  3. The v5 loop.\n- In step 3, for 'block': if x is inside [o.x - o.hw + .3, o.x + o.hw - .3], vx = 0 and aimTX = x. Otherwise aim at the nearest edge point. Rout blocks are skipped."
 },
 {
  "where": "(d10) p2.js · emitNest (1096), runEvent 'horde' (~1025), trickles (~1072), endZPile (870), updateElite cast (1280)",
  "change": "All under DEF_MODE:\n- emitNest pushes a mini block (lane 1, kind 'nest', v 1.6, steer, per-body .8*M.u(o.s)) instead of spawnZombie.\n- horde pushes a full flood block at ev.wallZ (v K.HORDE_V) instead of g.hordes.\n- trickle pushes a mini block every 1.5 s at g.dist+40 in a random lane.\n- endZPile pushes a full flood block of o.count at per-body 2*o.unitHP.\n- The elite cast pushes a free 'cast' mini block at zb.z - 1.\n- stats.bodies += R on every block creation."
 },
 {
  "where": "(d11) p3.js · summon (147), summonBusy (47), startArena (7), update (484); p2 updateZones preview",
  "change": "- summon under DEF_MODE: two free 'summon' lane blocks of pretty(max(6, K.SUMMON_R*C*D)) (queen x1.3) at sz - 1.5 in 2 random lanes, v 1.6, per-body M.u(1), plus a brute from n >= 15. bs.summonN = the summed counts.\n- summonBusy sums the live summon-block counts.\n- startArena: g.missiles.length = 0, g.vq.length = 0. objs are already killed.\n- update(): g.dist uses the let SPEED. Call updateMissiles after updateZombies.\n- updateZones, after the saw loop: for live non-rout blocks with dz < rz + 6 and lateral overlap, g.preview = max(g.preview, min(o.count, ceil(K.CRASH_CAP*g.count)))."
 },
 {
  "where": "(d12) p4.js · drawObj (612), drawEntities (791), render (900)",
  "change": "- drawObj 'block' → drawBlock(o, p, t): drawCrowdRows with the block's vcols and o.sprRows; grind and rout looks; sets o.lbl.\n- Before sorting, drawEntities assigns sprRows nearest-first from ENEMY_SPR (ENEMY_SPR_LOW under QLOW).\n- drawObj 'tower' → drawCannonTower.\n- New drawMissiles(): javelins plus arrows for zones with `arrows`, after drawZones(1).\n- drawCrowdLabels() after drawArmyLabel."
 },
 {
  "where": "(d13) p3.js · LOSS_TIP (574); p2 first-time hints; p5 sfx + __toproad (401)",
  "change": "- LOSS_TIP:\n  - stand '돌격대와 부딪혀 N명 잃었어요. 멈춰 있는 동안 계속 쏘고, 화력을 올리세요.'\n  - clash '적 대열과 부딪혀 N명. 쏘거나 옆 차선으로 피하세요.'\n  - volley '화살비에 N명. 빨간 차선 밖으로!'\n  - cannon '포격에 N명. 오른쪽 포탑을 먼저 부수세요.'\n  - javelin '투창에 N명. 맨 앞 창병을 먼저 쏘세요.'\n  - brute '거한에게 N명. 붙으면 집중 사격!'\n  - bomb '폭탄병에 N명.'\n- Hints (one each): 'stand' banner, 'tiles' '왼쪽 성벽 +1 타일을 모으세요', 'tower' '오른쪽 포탑을 쏘면 포격이 멈춰요', 'brute', 'javelin'.\n- sfx: 'crash' noise(0.4, 0.14, 420), 'arrow' noise(0.2, 0.05, 3000), 'javelin' blip(700, 0.08, 'triangle', 0.03, 0.6).\n- __toproad: add `get SPEED() { return SPEED; }`, V5, `setPreset(o) { Object.assign(K, o); }`, makeModel already present.\n\nGATE d:\n- smoke; regress (V5) 14/14.\n- standprobe λ per weapon.\n- perf budgets."
 },
 {
  "where": "(e1) p1.html · K (lines 278, 285-288) + V5",
  "change": "- Set START_BASE 18, START_F0 .45, START_FL .004, START_CAP .62; NU_TARGET 1.0, NU_MIN .4, NU_MAX 1.6.\n- GATE_GOOD [.10,.16], GATE_WEAK [.04,.07], GATE_NEG [.12,.20]; VAULT_MEN .12, VAULT_MEN_ADD 3; HORDE_GOOD .14, HORDE_WEAK .06; WALL_V0 .15, WALL_CAP .08; CHARGE_A .08.\n- Add GATE_RAISE 1.3, DIV_FROM 8, DIV_P .15, X2_ON 0, JACKPOT_C .3, DRUM_V .06, CHARGE_CAP .2, CHARGE_MUL [1.3,1.4,1.5], ELITE_V .12, STAR5_V .08, GAIN_CAP .2.\n- Add TILE_BASE .5, TILE_MAXN 120, TILE_KS, TILE_TRAIN 8, TILE_GAP 1.2, TILE_CAPT .65, SPLIT_TILE .4.\n- Copy every changed key's v5 value into V5 (the list in loop_rules). startMen's formula is unchanged."
 },
 {
  "where": "(e2) p2.js · genStage rewards (110-150), gatePair (203), panel (194), charge (370), drumAt (226), jackpot (127); setWeapon (572); eliteDown (1293)",
  "change": "Under DEF_MODE:\n- No x2 gate: the n 4-6 pick sets best.big = true, and gatePair uses 1.5x GATE_GOOD for it. Vault 'x2' → 'men'.\n- gatePair: good '+' nu*EN*ru(GOOD). Other: roll < .45 or open → weak; else if n < DIV_FROM or roll < 1 - DIV_P → -pretty(EN*ru(NEG)); else ÷2.\n- panel '+': v > 0 → max = round(GATE_RAISE*v)+1, step = max(1, round(v/8)); v < 0 → max = 0, step = max(1, round(-v/8)).\n- Charge: capMul from CHARGE_MUL, cap round(CHARGE_CAP*EN).\n- jackpotV = jackpotAbove(JACKPOT_C*C).\n- Drum men pretty(nu*DRUM_V*EN).\n- Duplicate 5th star: STAR5_V; elite reward: ELITE_V.\n- The red-gate hint becomes '빨간 게이트도 쏘면 0까지 올라가요'."
 },
 {
  "where": "(e3) p2.js · genStage nu (152-180) and split() stream (301-312)",
  "change": "Under DEF_MODE:\n- scal and fixed as in loop_rules: no stream term, plus tiles TILE_CAPT*TILE_BASE*C.\n- Lexp = Σ K.LX[type]*EN(s)*w.\n- nu = clamp((NU_TARGET*C - ec0 + Lexp - fixed)/max(1, scal), NU_MIN, NU_MAX).\n- Then the tile budget: k, nT, halt trains (nStand*TILE_TRAIN), split share (SPLIT_TILE*nT/nSplit) and the remainder per wave segment (min 4).\n- split(): mirror = false (stream lane 0). Push the stream event with {n: share, every: K.TILE_GAP/(SPEED + |K.TOK_VZ|), lane: 0} at z0 - 32.\n- Waves get a 'stream' event at z0 - 30 with their share.\n- Store g.tileK = k in the stage object (used by halt trains)."
 },
 {
  "where": "(e4) p2.js · runEvent 'stream' (1022), updateSpawners (1041)",
  "change": "- Streams carry `left` (DEF_MODE); emission decrements it and the stream ends at 0. v5 keeps `end`. sdt still pauses streams during halts.\n- Token pickup adds stats.gainBy.tile += tk.k.\n- Tokens: x/y as in b12; lane 0 only under DEF_MODE."
 },
 {
  "where": "(e5) p2.js · addMen (481), reward (593), passGate (983)",
  "change": "- addMen(v, x, z, label, src = 'other'): when K.DEF_MODE and src is neither 'jackpot' nor 'tile', v = min(v, round(K.GAIN_CAP*g.M.C)).\n- Record stats.gainBy[src] and stats.maxGain.\n- Callers pass src: gate, vault, jackpot, drum, weapon, elite, charge, horde, wall."
 },
 {
  "where": "(e6) p3.js · finish (583); p2 kill (616)",
  "change": "- kill(): g.killPts += 1.\n- finish(): `const kills = Math.min(K.DEF_MODE ? g.killPts : g.kills, 400)`. The rest is unchanged; refExtend is unchanged.\n\nGATE e:\n- calib.mjs fits LX (up to 3 passes).\n- campaign against the targets."
 },
 {
  "where": "(f1) p1.html · CSS (.topbar .chip .kills .bossbar .weap .assist .hint .banner .callout .cap .lanes .iconbtn) + HUD markup (174-190)",
  "change": "- Replace .topbar with:\n  - Avatar: 50x50 at left 12 / top 10, r 12, border 2.5 px #fff, gradient #a8dcef→#5aa6d6, inline SVG portrait.\n  - .pills column at left 70 / top 12, gap 5.\n  - Pill: h 22, r 11, padding 0 10px 0 22px, rgba(16,24,48,.62), 15 px display font, tabular numbers, 26 px icon at -6 px.\n  - Pill 1: .c + #hCoins. Pill 2: flag + #hStage, with a 3 px #hFill bar (track rgba(255,255,255,.2), fill #ffc21a).\n  - #hKills becomes a hidden span.\n- .bossbar: left 70 / right 56 / top 64, padding 4px 8px 6px, r 10, rgba(16,24,48,.62); name 13 px; track 8 px; fill #ff6b5a→#e0282e.\n- .lanes: top 96, chips 26 px, rgba(10,20,40,.55), 12 px. .callout top 128; .banner top 18%; .hint top 24%.\n- .cap: no fixed top (JS sets it); blue-ring text-shadow; .cap span 15 px with a 1.5 px ring; .cap.red ring #b3141c, drop #6e0b10.\n- .weap, .assist and .iconbtn (38 px) use the navy pill style.\n- Keep every id."
 },
 {
  "where": "(f2) p4.js · bigNum (1188), drawBubble (882), drawArmyLabel (1330), new drawCrowdLabels",
  "change": "- bigNum: white digits with a #111114 outline and drop; under only tints a zero count.\n- drawBubble: no bubble or pointer.\n  - Position (P(g.x,0,g.dist).x - .015W, SQUAD_Y - .2475*REF_H); fs clamp(.118W, 34, 52)*punch.\n  - Hurt shake and red digits while hurtT > 0.\n  - Combo and '-N?' pills keep their offsets.\n- drawArmyLabel: y = min(frontY - .158*REF_H, (boss alive ? bs.headY : 1e9) - .07*REF_H). HP bar and tier pill per the visual spec.\n- drawCrowdLabels: block labels from o.lbl, clamped ≥ 1.2fs above our label."
 },
 {
  "where": "(f3) p5.js · caption (85), startPlay (183), showLanes/hideLanes (203-218), updateHud (268)",
  "change": "- caption(): drop the long-text font override and add $('hHint').classList.add('gone').\n- showLanes: add a 2.5 s auto-hide timer; hideLanes clears it.\n- updateHud: writes the same ids into the pills.\n- startPlay hint for n=1: '좌우로 드래그 · 왼쪽 +1 타일을 모으세요'."
 }
]

## bot_changes
bot.js, injected unchanged into both pages by regress. Every new branch is gated on T.K.DEF_MODE, so v5 states take the exact v5 decisions.

1. SPEED
   - `const SPD = T.SPEED || 9;` replaces the literal 9 in the saw `tc` and the vault `tl`.
   - The v5 file has no T.SPEED, so it falls back to 9.

2. Policies
   - opt.greedy: always go to lane 0 except to dodge.
   - opt.sloppy:
     - React 0.6 s.
     - Target plus a uniform ±0.6 m jitter, re-rolled every 0.7 s.
     - With probability 0.3, ignore a tile column (chosen per column).
   - expected, nododge and center are kept as they are.

3. Stand halt (g.halt && g.halt.type === 'block'), before the dodge layer:
   ```
   tw  = live tower with tw.stand === g.halt
   tile = live lane-0 token with 0 < z - dist < 8
   kt  = tw ? tw.hp / (0.45 * T.squadDPS()) : Infinity
   target = greedy ? L[0]
          : (tile && kt > 3) ? L[0]
          : kt < 5 ? 2.05
          : 0
   ```

4. Planted brute (DEF_MODE): if any zombie has `plant`, target = its x.

5. March blocks (DEF_MODE); this replaces the redsquad busy block (kept for DEF_MODE 0):
   ```
   bl = live blocks, not stand, not routed, -1 < dz < 30
   dps = 0.8 * T.squadDPS() * (T.WEAPONS[g.weapon.id].crowd || 1)
   threat(o): rem = o.count*o.unitHP - o.acc
              tR  = (o.z - g.dist - g.dims.rz) / (SPD + o.v)
              true when rem > dps * max(0, tR - 0.4)
   busy(l):   some threatening o with |L[l] - o.x| < o.hw + 0.8*rx + 0.1
              and o.z - g.dist < rz + 8
   ```
   - If the wanted lane is busy, move to the free lane nearest to it, preferring lane 0 when a tile column is within 20 m.
   - Otherwise the existing fallback aims at the nearest hittable object, so killable blocks get lined up.

6. Tiles (DEF_MODE): if no gate, split or zpile target is set and a lane-0 token lies within 25 m ahead, target = L[0]. The busy check (5) and the dodge layer still override it.

7. Telegraphs: the safestLane dodge layer is unchanged. Zones are only cast while halted, and their tHit is exact.

8. run() adds:
   - gainBy, maxGain, maxLoss, segLoss, lw, standLeak
   - salvos, beams, beamsPerSec = beams / run seconds
   - killPts, bodies
   - onScreen means for march and stand (as ratios to count)
   - runT (phase 'run' seconds), halts [{type, T}]
   - peakOverS0 = peak / startMen

9. New scripts in v5run/:
   - regress.mjs: B applies `Object.assign(T.K, T.V5)` when argv[5] === 'V5'.
   - calib.mjs: expected bot, stages 2-40 x seeds 0-1.
     - LX[type] = median(segLoss[type] / lw[type]).
     - Writes lx.json; repeats up to 3 passes until the median atBoss/C is in [0.95, 1.05].
   - standprobe.mjs: stages 3, 6, 10, 20, 40 x forced weapon (T.g.weapon.id set after startPlay).
     - Reports λ = crashed / N, D and halt T per stand.
     - Fits WEAPONS.crowd so each weapon's median λ at r ≈ 1 sits in 3-8%.
   - perf.mjs: CDP Emulation.setCPUThrottlingRate(4); frame-time p95 and the sprite counters at n = 10, 40, 80 (stand and army arena).
   - shots6.mjs: stand mid-halt, split with the +1 column, army giant fight at Δ 8 / 11, boss summon. Saves 390x844 PNGs next to img3_x4.
   - campaign.mjs: accepts the greedy and sloppy policies.

## test_plan
After each group (a-f):
- The page loads with no pageerror at 390x844, 360x800, 430x932 and 1280x800 (W = 400).
- The bot plays stages 1, 2 and 6 to the end.
- `node regress.mjs S v5.html v6.html V5` → identical 14/14. Any diff means an ungated branch or Math.random used in new visual code.

1. Camera and look (a, b, f), using shots6.mjs at 390x844, checked by pixel probes plus side-by-side review with img3_x4:
   - Walkway edges at the squad span 0.94W ± 0.02.
   - The disc is 0.41W ± 0.03 wide, with its centre at 0.68H.
   - Our label at y 0.475H ± 0.01; army label within 0.19-0.25H; caption centre 0.844H.
   - No sky pixels; the walkway and walls stay static under the squad's lateral moves (shear blit, ≤ 1 px error on the ground).

2. Fire (c), with measure.mjs extended with beams and salvos:
   - Rifle visible beams/s ≤ 14 at every count; salvo Hz 1.0-1.25.
   - Bullets in flight ≤ 30.
   - Boss U within ±0.1 and bossT within ±20% of the v5 bot at stages 5, 10, 20, 40.
   - Every recover window receives a salvo (counter).

3. Stands and attrition (d), with standprobe.mjs:
   - Stand λ median 3-8% per weapon at r ≈ 1, and P(λ > 25%) < 5%.
   - No grind kills more than ceil(0.25 * count at contact).
   - Halt T ≤ 8 s.
   - Volley and cannon zones are only cast while g.halt is set.
   - From the right lane, the tower dies within the halt in ≥ 70% of stands at n ≥ 6 (rifle).
   - A planted brute dies within 2 swings for the expected bot.

4. Growth and balance (e): calib.mjs, then campaign.mjs with 60 runs x seeds 0, 1, 2 for expected, nododge, center, greedy and sloppy.

   Expected policy:
   - Reaches stage ≥ 45; first-try 85-92%; army and boss first-try ≥ 80% each; no stage over 3 tries.
   - atBoss/C: median 0.95-1.05, p10 ≥ 0.80, p90 ≤ 1.20. peak/C ≤ 1.25; peak/S0 median 2.0-2.4.
   - maxGain ≤ 0.2·C (jackpot excepted); max single non-÷2 loss ≤ 0.25·count.
   - Run loss/C: 0.08-0.22 (n ≤ 3), 0.18-0.38 (n 4-10), 0.28-0.45 (n ≥ 15).
   - Loss mix: grind 50-65%, ranged 20-35%, brute 5-12%, traps and gates ≤ 15%.
   - Bodies per stage: ≥ 2.3C (n ≤ 2), ≥ 2.8C (n 3-4), ≥ 4.5C (n 5-9), ≥ 5C (n ≥ 10).
   - On-screen bodies within 60 m: mean ≥ 0.8·count while marching, ≥ 1.5·count during stands.
   - Run time (boss excluded): 40-75 s.
   - killPts per stage within ±30% of 40 + 3·min(n, 40); coins per stage within ±15% of v5.

   Other policies:
   - nododge: first-try ≤ 65% from n ≥ 10, with a ranged-loss share ≥ 2x the expected bot's.
   - sloppy: first-try 60-80% for n ≤ 20; p90 loss/C ≤ 0.6.
   - center: atBoss/C median ≤ 0.75 and stalls before about stage 15, which shows the tile column is the main growth source.
   - greedy: report only (more tiles, more losses).

   Tuning order if out of band:
   1. LX (automatic).
   2. CT-equivalents: LANE_T, then STAND_U / LEAK_EXP.
   3. CRASH_CAP, then D_EXP.
   4. ARMY_MARGIN (0.30 → 0.35 if army first-try < 80%).
   5. SALVO_HZ A/B: 1.0 vs 1.3.

5. Performance (d, f), with perf.mjs and 4x CPU throttle:
   - Frame p95 ≤ 20 ms at n = 40 during a stand and the army arena; QLOW holds ≤ 16 ms.
   - Enemy sprites ≤ 180 (110 under QLOW); row strips ≤ 85; squad ≤ 150; SPR size ≤ 1000 with no per-frame rebake (cache misses ≤ 5 per frame after 2 s).
   - envCanvas rebakes only on resize (≤ 25 ms).

6. Endless: n = 80 and n = 120 load and play with no NaN.
   - Counts are formatted (e.g. 2,412 or 1.2만).
   - Stand depth culls at the top edge.
   - nu stays within [0.4, 1.6].

## open_risks
[
 "Stage length: SPEED 8 plus two stand halts (about 6.6 s each) adds 10-15% to stage time (n=10 ≈ 70 s, n=40 ≈ 96 s). If it reads as a drag, tune SPEED 8.5, STAND_V 3.0, or 1 stand below n=10. Do not drop salvos.",
 "A 1 Hz rifle pulse may feel unresponsive after the 'too fast' complaint flips. Keep SALVO_HZ as an A/B knob (1.0 vs 1.3). The boss-window salvo reset slightly raises weak-point damage, so K.U may need a re-fit.",
 "Grind harshness: weak or sloppy players lose up to 25% of the squad per block (the CRASH_CAP). Watch the p90 loss/C of the sloppy policy. Levers: CRASH_CAP 0.2, D_MIN 0.5, STAND_U.",