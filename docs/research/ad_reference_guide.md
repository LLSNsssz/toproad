# 탑로드 광고 레퍼런스 가이드: "CHARGE FORWARD" 스크린샷 분석 (2026-10-21)

> **근거 수준을 먼저 밝힙니다.** 웹 페이지 본문은 하나도 열지 못했습니다. WebFetch는 DNS 오류로 실패했고, curl은 프록시에서 403을 받았고, YouTube·Google 이미지·스토어는 접근이 막혀 있었습니다. 그래서 아래 인용은 모두 **WebSearch 결과의 요약과 스니펫**이며 원문과 대조하지 못했습니다.
> 예외가 하나 있습니다. Count Masters 팬 클론 저장소 2개는 C# 코드를 직접 읽었습니다(`UnityToBrain/CountMaster`, `onur-kantar/Count-Master-Clone-Game`, 사본 위치 `/tmp/claude-0/-home-user/7deb1e0a-e4e7-5576-9109-27011cb2837a/scratchpad/research/crowd-genre/repos/`).
> 한국 커뮤니티 반응은 검색 예산이 바닥나서 **출처를 하나도 얻지 못했습니다.** 이미지를 모아 학습한 것도 아닙니다. 텍스트 묘사만 분석했습니다.
> **[추론]** 표시는 출처 없이 제가 추론한 내용입니다.

---

## 0. 요약

- 스크린샷의 출처 게임은 **확정하지 못했습니다.** 가장 유력한 후보는 Century Games의 **Kingshot**(중세 4X)이고, 그다음이 Evony / Top Games, 그다음이 Top Heroes입니다.
- 어느 게임이든 광고 구조는 같습니다. 문서로 확인된 패턴은 **약함을 보여주고 → 숫자를 키우고 → 역전으로 증명하는 것**입니다([AppGrowing](https://appgrowing.net/blog/en/how-to-compare-failure-to-power-hooks-across-slg-competitors/)). 그래서 출처를 몰라도 구현은 진행할 수 있습니다.
- 탑로드에 이미 있는 것: 게이트 러너, 숫자 사격, +1 스트림, 해바라기 대열, 카운트 팝.
- 없는 것: **숫자를 단 적 군대**, **군대끼리 1:1로 상쇄되는 충돌**, **거인 적 영웅**, **CHARGE FORWARD 볼리**, **성 둑길 배경**, **흰 외곽선 카운트**. 이 묶음이 P0입니다.

---

## 1. 정체: 스크린샷은 어느 게임인가

| 순위 | 후보 | 신뢰도 [추론] | 맞는 근거 (출처) | 안 맞는 근거 |
|---|---|---|---|---|
| 1 | **Kingshot** (Century Games, 중세 4X) | 중하 | 4X 성 게임인데 "advertised as a fantasy door-runner"라고 기록됨 ([fakeadgames](https://fakeadgames.com/archive/last-war-survival)) · 크리에이티브가 "barracks that generate endless soldiers, with dense clashes between two armies" ([AppGrowing](https://appgrowing.net/blog/en/kingshot)) · 2025년 6월 4일까지 약 1만 개, 하루 2,000개 이상의 AI 크리에이티브, "exaggerated size contrast, evoking visuals of giants" ([SocialPeta](https://socialpeta.com/en/blog/with-2000-ai-creatives-daily-century-games-kingshot-dominates-mobile-charts-in-the-us-japan-and-korea-in-june)) · 크고 작은 인물 대비와 "为帝国而战(제국을 위해 싸운다)" 설정 ([youxichaguan](https://youxichaguan.com/archives/163730)) · 한국 구글플레이 무료 Top 5 ([FoxData KR](https://foxdata.com/kr/blogs/kingshot-a-remastered-survival-strategy-game-poised-to-dominate-mobile-in-2025/)) · TikTok에서 "gate mechanics"가 성과를 냈다는 요약도 있으나 출처 귀속은 확인 못 함 ([Gamigion](https://www.gamigion.com/inside-kingshot-the-ua-funnel-every-game-needs/)) | 문서로 남은 Kingshot 광고 대부분은 말 탄 왕이 나오는 타워 디펜스입니다([PocketGamer](https://www.pocketgamer.com/kingshot/hands-on/), [namu](https://namu.moe/w/Kingshot)). 소재가 하루 수천 개라 특정 소재를 대조하기 어렵습니다. |
| 2 | **Evony / Top Games**(같은 회사의 *Kingdom of Gods* 포함) | 하~중 | Evony 상위 10개 광고의 50%가 "Gate Runner + Neutral Character + Failure Scenario" ([Segwise](https://segwise.ai/blog/evony-ad-strategy-analysis-2024)) · Kingdom of Gods는 숫자 게이트(数字门)를 쓰고, 중세 배경에서 야만족과 싸움 ([Baijing](https://www.baijing.cn/article/52752)) | 문서로 남은 Evony 광고는 배럴 슈터와 핀 퍼즐이 중심입니다([ASA](https://www.asa.org.uk/rulings/top-games-inc-a23-1213924-top-games-inc.html)). |
| 3 | **Top Heroes**(한국명 *탑 히어로즈: 영웅의 시대*) | 하 | "割草(무쌍)" 서브게임에 가감승제(加减乘除) 게이트와 지형을 결합 ([163.com](https://www.163.com/dy/article/IU983S3I0553OKLX.html)) | 광고가 동굴과 보스 시네마틱 위주라는 분석이 있음([AppGrowing](https://appgrowing.net/blog/en/top-heroes-creative-strategy-cinematic-adventure-meets-cozy-progression/)) |
| 제외 | Last War / Last Z | — | 게이트 러너의 원형 ([fakeadgames](https://fakeadgames.com/archive/last-war-survival)) | 현대 군인과 좀비 테마라 중세풍이 아님 |
| 제외 | Whiteout Survival | — | 문 고르는 분대 광고 ([fakeadgames](https://fakeadgames.com/)) | 설원 배경 |
| 제외 | Tiles Survive | — | — | Gold Miner·영토 점령형, 좀비 테마 ([SocialPeta](https://socialpeta.com/blog/Global-Mobile-Games-in-August-FunPlus-Bets-on-Casual-SLG-Rollic-Competes-for-the-Most-Profitable-New-Game)) |

- **텍스트상 가장 가까운 장면:** Snapchat의 [@jamaleo](https://www.snapchat.com/@jamaleo) 클립입니다. 설명은 "a massive red boss character advances down a bridge, while you command a line of blue soldiers"와 "a colossal pink giant charges down a path, while a small army of blue soldiers unleashes a powerful cyan energy beam attack"입니다. 게임 이름은 없고, 자동 생성된 설명일 수 있습니다.
- **"탑로드"라는 실제 게임은 검색되지 않았습니다.**
- **확정하는 방법:** Meta Ad Library나 AppGrowing / SocialPeta 크리에이티브 검색에서 "CHARGE FORWARD"를 찾으면 됩니다. 이 환경에서는 접근할 수 없습니다. 사용자에게 광고 마지막 화면(엔드카드)의 앱 아이콘이나 이름을 물어보는 편이 빠릅니다.

---

## 2. 광고 미니게임 포맷 카탈로그

표의 "탑로드" 칸: ✓ 있음 / △ 일부 있음 / ✗ 없음 (현재 `index.html` 기준)

| # | 포맷 | 하는 일 | 핵심 수식 | 승패가 갈리는 순간 | 훅 | 대표 게임 · 출처 | 탑로드 |
|---|---|---|---|---|---|---|---|
| 1 | 수학 게이트 러너 | 분대가 자동 전진하고, 좌우로 움직여 문을 고름 | `+N`/`×N`(파랑), `−N`/`÷N`(빨강) | 좀비나 보스에 도착했을 때의 병력 수 | 화면 속 플레이어가 틀린 문을 고름 → 보는 사람이 "내가 고친다" | Last War, Whiteout, Top War, Evony · [fakeadgames](https://fakeadgames.com/archive/last-war-survival), [Segwise](https://segwise.ai/blog/evony-ad-strategy-analysis-2024), [PopGeeks](https://popgeeks.com/real-war-the-game-that-lets-you-beat-the-fake-ad-player-once-and-for-all/) | ✓ |
| 2 | 배럴·레인 슈터 | 다가오는 숫자 배럴을 쏴서 깸. 일부 배럴은 병력이나 무기를 줌 | 배럴 HP 카운트다운. 보상은 `+병력` 또는 무기 | 닿기 직전에 깨느냐, 깔리느냐 | "one bullet away… flattened at the last inch" | Evony(ASA 판정), Last War의 Frontline Breakthrough · [Evony liveops](https://liveops.evony.com/evony-shooting-ads-review/), [ASA](https://www.asa.org.uk/rulings/top-games-inc-a23-1213924-top-games-inc.html), [buffbuff](https://buffbuff.com/blog/last-war-frontline-breakthrough-guide) | ✓ (금고, 드럼, 마이너스 장벽) |
| 3 | **군중 대 군중** | 군중을 이끌고 적 군중에 들이받음 | **1:1 상쇄**. 큰 쪽이 차이만큼 살아남음 | 적 무리를 만났을 때, 마지막 성의 King-stickman | 숫자 대결이 한눈에 읽힘 | Count Masters · [Play](https://play.google.com/store/apps/details?id=freeplay.crowdrun.com&hl=en_US), [CrazyGames](https://www.crazygames.com/game/count-masters-stickman-games) | ✗ |
| 4 | 대포 군중 발사 | 대포를 좌우로 옮기며 유닛을 쏨 | 게이트가 **통과한 유닛마다** `×N`. 게이지가 차면 거인 "챔피언"이 나감 | 적 기지를 함락하느냐, 적이 대포까지 오느냐 | 유닛이 물리적으로 대량 충돌하는 쾌감 | Mob Control · [Reverse Nerf](https://reversenerf.com/voodoos-breakthrough-with-mob-control-their-first-hybridcasual-success/), [mobcontrolonline](https://mobcontrolonline.com/), [Playducky](https://playducky.com/recentpress/deconstruction-of-mob-control) | ✗ |
| 5 | 병력 합성 | 같은 등급 둘을 합침 | 2개 → 1개, 등급 +1 | 전투력 비교 | 단순하고 보기 좋은 강화 | Top War · [fakeadgames](https://fakeadgames.com/archive), [MobileAction](https://www.mobileaction.co/blog/mobile-advertising/top-war-battle-game-advertising-strategy/) | ✗ |
| 6 | 핀 뽑기 | 핀을 순서대로 뽑음 | 순서 퍼즐 | 용암·물로 영웅이 죽거나 삼 | "Help her escape!" | Hero Wars, Evony, Playrix · [GameDeveloper](https://www.gamedeveloper.com/business/uk-regulator-bans-misleading-i-homescapes-i-i-gardenscapes-i-pin-puzzle-ads) | ✗ |
| 7 | 숫자 탑 흡수 | 내 숫자 이하인 적을 잡아 흡수 | `my ≥ enemy`이면 `my += enemy` | 더 큰 수를 치면 사망 | 일부러 틀리게 침 | Hero Wars, Hero Tower Wars · [Aftermath](https://aftermath.site/so-i-dont-totally-hate-those-hero-wars-ads/), [Play](https://play.google.com/store/apps/details?id=com.gamee.herotowerwar&hl=en_US&gl=US) | ✗ |
| 8 | 왕 구하기·임사 상황 | 위협을 풀어 왕을 살림 | — | 왕이 익사하고 "FAIL" | 첫 3초에 즉각적인 위협, 쉬운 성공 뒤 실패 | Royal Match → Kingdom Guard · [Sherwood](https://sherwood.news/business/mobile-game-ads-industry-fake-misleading/), [PocketGamer.biz](https://www.pocketgamer.biz/creative-trend-the-evolution-of-the-near-death-snake-experience-in-game-ads/), [Incymo](https://blog.incymo.ai/?p=1297) | ✗ |
| 9 | 웨이브·타워 디펜스 | 영웅 혼자 또는 타워 몇 개로 대규모 웨이브를 막음 | 처치 수 대 웨이브 크기 | 이길 수 없는 시나리오 | 영웅 무쌍 | Kingshot, Age of Origins · [Gamigion](https://www.gamigion.com/inside-kingshot-the-ua-funnel-every-game-needs/), [PocketGamer](https://www.pocketgamer.com/kingshot/hands-on/) | △ (좀비 웨이브) |
| 10 | 생존 관리 | 채집하고, 화로를 지키고, 생존자를 먹임 | 자원 → 건설 | 생존자가 얼어 죽음 | 고통과 연민 | Whiteout · [Segwise](https://segwise.ai/blog/whiteout-survival-ad-strategy), [Sett.ai](https://www.sett.ai/content/the-state-of-playables-q4-25/) | ✗ |
| 11 | 저격·도탄 퍼즐 | 튕겨 나가는 탄을 조준 | 반사각 | — | — | Stormshot · [Naavik](https://naavik.co/digest/why-minigames-mean-major-business/) | ✗ |
| 12 | 전투로 위장한 매치3 | — | — | — | — | Puzzles & Survival, Total Battle · [fakeadgames](https://fakeadgames.com/archive) | ✗ |
| 13 | 양자택일 | 둘 중 하나를 고름 | — | — | 도덕적 충격, 전술 선택 | Mafia City, Last War · [Insightrackr](https://blog.insightrackr.com/en/docs/LastWarIntelligence) | ✗ |
| 14 | 선 그려 막기 | 선을 그려 개를 10초 동안 보호 | — | 벌에 쏘임 | — | Save the Doge · [fakeadgames](https://fakeadgames.com/archive/save-the-doge) | ✗ |
| 15 | 채굴 샌드박스 | 차량으로 캐고 팔아서 업그레이드 | — | — | — | Gold and Goblins · [ASA](https://www.asa.org.uk/rulings/appquantum-publishing-ltd-a21-1128337-appquantum-publishing-ltd.html) | ✗ |

교차 검증용 자료: 패러디 게임 *Those Games*는 광고 미니게임을 5개 모드로 정리했습니다. 핀 뽑기, 사칙연산 러너, 물약 색 옮기기, 교통 정리, 악당 타워 배틀입니다([Wikipedia](https://en.wikipedia.org/wiki/Those_Games)).

**포맷과 상관없이 반복되는 훅**

- **틀린 선택 미끼.** 보는 사람이 "ready to fix the idiot" 상태가 됩니다([fakeadgames](https://fakeadgames.com/archive/last-war-survival), [Sherwood](https://sherwood.news/business/mobile-game-ads-industry-fake-misleading/)).
- **아슬아슬한 패배(near-miss).** "one bullet away" ([Evony liveops](https://liveops.evony.com/evony-shooting-ads-review/)).
- **쉬운 성공 뒤의 실패** ([Incymo](https://blog.incymo.ai/?p=1297)).
- **첫 3초 안의 위협.** 플레이어블 광고는 상호작용 없이 3초 안에 이탈하는 비율의 중앙값이 46.7%이고, 최상위는 28.6%입니다([Sett.ai](https://www.sett.ai/content/the-state-of-playables-q4-25/)). Dark War 광고는 첫 3초에 위협을 보여줍니다([AppGrowing](https://appgrowing.net/blog/en/dark-war-ad-creatives-how-zombie-rush-hooks-lead-to-base-building-payoffs/)).
- **실패 연출은 5~10초 안에.** "fail" 표지, 빨간 효과, 부저음을 씁니다([maf.ad](https://maf.ad/en/blog/fail-ads-mobile-games/)). 실패 화면도 규칙을 가르쳐야 합니다([Kwalee](https://www.kwalee.com/blog/all-you-need-know-about-fail-ads)).
- **"Only 1%" 캡션.** 한 표본에서 60%가 이런 캡션을 썼지만, 상위 광고의 57%는 텍스트를 최소로 둡니다([Segwise Q4-2025](https://mobile-game-creative-insights-report-q4-2025.segwise.ai/)).
- **크기 대비.** 거인 대 작은 병사 구도입니다([SocialPeta](https://socialpeta.com/en/blog/with-2000-ai-creatives-daily-century-games-kingshot-dominates-mobile-charts-in-the-us-japan-and-korea-in-june)).
- **결말 처리.** 상위 플레이어블의 40%는 일부러 중간에 끊습니다. 끝까지 가는 광고의 85.9%는 승리로 끝납니다([AppAgent](https://appagent.com/blog/the-state-of-playable-ads-in-2025-mid-year-strategic-review/)).
- **규모.** Last War의 수학 슈터 콘셉트가 UA 노출의 50% 이상이고, 플레이 첫 4~5분의 60% 이상을 차지합니다(iOS US 2024 기준, [Naavik](https://naavik.co/digest/how-last-war-is-winning-the-4x-game/)).

---

## 3. 군중 전투 메커닉

### 3.1 충돌: 1:1 상쇄
- **규칙:** "collision results in 1-for-1 elimination until one side is wiped out"([puzzlehabits](https://puzzlehabits.com/game/count-masters/)), "they cancel each other out one for one"([mobcontrolonline](https://mobcontrolonline.com/how-to-play-mob-control/)). 가이드들은 내 쪽이 클 때만 부딪히라고 조언합니다([Gamezebo](https://www.gamezebo.com/walkthroughs/count-masters-crowd-run-3d-strategy-guide-nail-the-math-with-these-hints-tips-and-cheats-2/)).
- **결과:** `winner = max(B, R)`, `survivors = |B − R|`.
- **클론 코드(직접 확인, `CountMaster/Assets/Scripts/PlayerManager.cs`):**
  ```csharp
  while (numberOfEnemyStickmans > 0 && numberOfStickmans > 0) {
      numberOfEnemyStickmans--; numberOfStickmans--;   // one per frame, both counters
      ...CounterTxt.text = ...; yield return null; }
  ```
  - 전투 중에는 `roadSpeed = 0.5f`로 느려집니다(평소 2).
  - 적 크기는 `Random.Range(20,120)`입니다.
  - 닿으면 양쪽 유닛을 하나씩 지우고 피 파티클을 냅니다.
- **[추론]** 프레임당 1씩 빼면 470 대 1367은 470프레임, 즉 60fps에서 약 7.8초가 걸립니다. 광고처럼 빠르게 보이려면 **전투 시간을 1.5~2.5초로 고정하고 그 안에서 묶음으로 빼야** 합니다.

### 3.2 접촉 전 소모 단계(볼리): 470이 1367을 이기는 방법
- **[추론]** 1:1 상쇄만 있으면 470 대 1367은 무조건 집니다. 그래서 스크린샷의 파란 번개 볼리는 **접촉 전에 R을 B 아래로 깎는 단계**로 읽어야 앞뒤가 맞습니다.
- 비슷한 근거가 있습니다. Mob Control 챔피언은 "break through enemy mobs"합니다([Nintendo](https://www.nintendo.com/us/store/products/mob-control-switch/)). Evony 광고 캡션은 "unleash devastating attacks"입니다([Mishcon/ASA](https://www.mishcon.com/news/asa-rules-mobile-game-ad-was-misleading-gameplay-depicted-did-not-reflect-the-core-game-playing-experience)).
- 필요한 처치 수는 `kills_needed = R0 − (1 − margin)·B`입니다.

### 3.3 게이트
- **배치:** 좌우 한 쌍입니다. 하나를 통과하면 둘 다 꺼집니다(클론 `GateManager.cs`/`PlayerManager.cs`).
- **클론의 수치:** 곱하기 문은 `Random.Range(1,3)`이라 ×1 또는 ×2입니다. 더하기 문은 10~100 사이 짝수입니다.
- **색:** 파랑은 `+`/`×`, 빨강은 `−`/`÷`입니다([mathsgames](https://mathsgames.uk/game/number-master/), [CrazyGames](https://www.crazygames.com/game/count-masters-stickman-games)).
- **암산:** 인원이 10명을 넘으면 ×2가 +10보다 낫습니다([Gamezebo](https://www.gamezebo.com/walkthroughs/count-masters-crowd-run-3d-strategy-guide-nail-the-math-with-these-hints-tips-and-cheats-2/)). 일반식은 `×k > +a ⇔ N > a/(k−1)`입니다.
- **배수가 잘 먹히는 이유:** "exponentially increasing the number of characters on-screen", "a gate can communicate +100, +300"([Supersonic](https://supersonic.com/learn/blog/breaking-down-hyper-casual-trends-in-2021)). Escalators의 CPI가 $0.50에서 $0.35로 내려갔다고 합니다(회사 자체 보고, [Supersonic](https://supersonic.com/learn/case-studies/escalators)).
- **Mob Control 방식:** 통과한 유닛마다 배수가 걸립니다. 그래서 ×2 다음 ×3은 ×6이 되어 ×4 하나보다 큽니다([mobcontrolonline tips](https://mobcontrolonline.com/mob-control-tips/)). 움직이는 게이트와 속도 부스트도 있습니다([Nintendo](https://www.nintendo.com/us/store/products/mob-control-switch/)).

### 3.4 대열
- **클론:** `x = D·√i·cos(i·R)`, `z = D·√i·sin(i·R)`, `D = 0.4`, `R = 0.75` 또는 1 rad입니다(황금각이 아님). 변할 때마다 `DOLocalMove(…, 0.5f).SetEase(Ease.OutBack)`로 살짝 튀며 자리를 잡습니다.
- 인원이 50명을 넘으면 좌우 이동 제한이 ±0.7로 좁아집니다(평소 ±1.1).
- **Udemy 강의 개요:** 황금각 페르마 나선을 쓰고, 이동 범위는 군중 반지름으로 제한하고, 카운트는 흰 말풍선에 TMP 라벨로 띄웁니다([Udemy](https://www.udemy.com/course/unity-mobile-game/)).
- **성능:** Mob Control 팬 리메이크는 ×7에서 프레임이 크게 떨어졌습니다([Roblox devforum](https://devforum.roblox.com/t/mob-control-game-feedback/1739104)). 실제로 그리는 유닛 수는 상한을 둬야 합니다.

### 3.5 함정
- 함정에서 최대한 멀리, 길 가장자리로 붙어야 병력을 덜 잃습니다([Gamezebo](https://www.gamezebo.com/walkthroughs/count-masters-crowd-run-3d-strategy-guide-nail-the-math-with-these-hints-tips-and-cheats-2/)).
- **[추론]** 손실은 대열 원판이 함정과 겹치는 비율에 비례합니다.

### 3.6 거인·보스
- Count Masters: "defeat the King-stickman … claim the castle"([Play](https://play.google.com/store/apps/details?id=freeplay.crowdrun.com&hl=en)).
- Join Clash 3D: "only one defender, but it will be a giant. So you'll need a big crowd"([games.lol](https://games.lol/join-clash-3d/)).
- Mob Control 챔피언은 길게 누르거나 게이지가 차면 나가는 거인이고, 적 기지용으로 아끼라고 합니다([Playducky](https://playducky.com/recentpress/deconstruction-of-mob-control), [mobcontrolonline](https://mobcontrolonline.com/)). 적 쪽에서는 깃발을 든 거대한 빨간 유닛이 탑에서 쏟아져 나옵니다([mobcontrolonline](https://mobcontrolonline.com/)).
- **보스 HP 규칙을 다룬 출처는 없습니다.**
- **[추론]** 거인의 HP를 "병사 N명분"으로 정하면 1:1 상쇄 규칙에 그대로 끼워 넣을 수 있습니다.

### 3.7 피니시
- **클론 `Tower.cs`:** 1, 2, 3 … `maxPlayerPerRow`(장면 값 5)까지 줄을 채우고 나머지는 줄여가며 쌓아 피라미드를 만듭니다. 줄마다 0.2초 트윈이 들어갑니다. 계단 하나마다 한 명씩 떨어져 남고, 마지막 계단에 빛이 들어옵니다.
- onur-kantar README: "The more teammates you have, the bigger tower you will get."
- Count Control Legends는 생존자 15명이면 5층으로 5계단, 21명이면 6층입니다([crossy-road.io](https://crossy-road.io/count-control-legends)).
- 보너스는 생존자 수에 비례하지만, 정확한 배수는 확인하지 못했습니다([seeles.ai](https://www.seeles.ai/games/casual/count-masters-stickman-games)).

### 3.8 템포
- 레벨 한 판은 15~45초 또는 15~60초입니다(출처가 특정 퍼블리셔로 확인되지 않음).
- 마케터빌리티 테스트 영상은 15~30초이고, 재미있는 부분까지 5초 넘게 걸리면 실패합니다([Supersonic](https://supersonic.com/learn/blog/why-your-hyper-casual-prototype-failed-the-marketability-test-and-how-to-improve-the-next-iteration)).

### 3.9 메타 업그레이드
- Count Masters: 시작 인원과 판당 보상을 올립니다([Gamezebo](https://www.gamezebo.com/walkthroughs/count-masters-crowd-run-3d-strategy-guide-nail-the-math-with-these-hints-tips-and-cheats-2/)).
- Mob Control: 발사 속도와 보상을 먼저 올립니다([Gamezebo](https://www.gamezebo.com/walkthroughs/mob-control-strategy-guide-take-control-with-these-hints-tips-and-cheats-2/)).

### 3.10 탑로드용 충돌 사양 [추론, 수치는 모두 제안값]
```js
// new K knobs
ARMY_RATIO: 2.6,      // red0 = pretty(ARMY_RATIO * expected count at stage end); screenshot 1367/470 ≈ 2.9
ARMY_MARGIN: 0.3,     // at expected power the player keeps ~30% of B after contact
ARMY_FIRE_T: 7,       // seconds of expected squad fire (approach + hero + volley) that should remove kills_needed
VOLLEY_SEC: 3,        // the CHARGE FORWARD beam deals VOLLEY_SEC seconds of squadDPS() in ~0.5 s
CLASH_T: 2.0,         // contact phase length regardless of size
// unit HP of a red soldier, so bullets convert damage → kills
unitHP = squadDPS_expected * ARMY_FIRE_T / (red0 - (1 - ARMY_MARGIN) * B_expected);
// contact tick (raw, no armorMul)
function clashTick(dt) {
  const c = G.clash; c.acc += (c.min0 / K.CLASH_T) * dt;
  let k = Math.floor(c.acc); if (!k) return; c.acc -= k;
  k = Math.min(k, G.count, c.red); G.count -= k; c.red -= k;   // puffs + shake at the contact line
}
```

---

## 4. 비주얼 스타일 가이드 (2D 캔버스 의사 3D)

출처 근거: 다리 질주, 실패 화면, 대군 스펙터클은 SLG 광고에서 각각 별도의 크리에이티브 아이디어로 다뤄집니다([AppGrowing](https://appgrowing.net/blog/en/story-first-vs-gameplay-first-mobile-game-ads-which-creative-should-ua-teams-test/)). 아래 구체 수치는 **전부 [추론]**입니다.

### 4.1 카메라와 구도
- 소실점(지평선)은 화면 위에서 22~28% 지점, 분대는 72~80% 지점에 둡니다. 현재 `resize()`가 `HOR = H*0.24`, `squadY = H*0.79`라서 **이미 맞습니다.**
- **적 군대와 거인은 구간 시작부터 지평선에 보이게** 합니다. 첫 3초 안에 위협이 읽혀야 합니다([AppGrowing Dark War](https://appgrowing.net/blog/en/dark-war-ad-creatives-how-zombie-rush-hooks-lead-to-base-building-payoffs/)). 현재 `FAR = 100`이고 `SPEED = 9`라서, 마지막 100m(약 11초) 동안 보입니다.
- 충돌하는 순간에는 줌인(`F × 1.15`를 0.4초), 짧은 정지, 흔들림(`g.shake`)을 넣습니다. 출처는 "pump it full of stimuli: overlays, VFX, zooms, bold text"입니다([Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/mobile-game-ad-creatives)).

### 4.2 환경: 성 둑길
- **바닥:** 회색 돌판(`#8d8a84`/`#a29f98`)을 2.5m마다 번갈아 깔고, 이음선을 어둡게 그립니다.
- **양옆:** 흉벽을 세웁니다. 높이 0.9, 총안(凸) 간격 1.2m. 현재 노란·검정 경계석(curb)과 고슴도치(hedgehog) 장애물이 있는 자리입니다.
- **왼쪽:** 바다 면입니다. 수평선 쪽 `#8fd3e8`에서 앞쪽 `#2f7fb5`로 그라데이션을 주고, 흰 물결 선을 스크롤합니다. 패럴랙스 비용이 거의 들지 않습니다.
- **오른쪽과 지평선:** 성벽, 탑, 구간 끝의 성문 실루엣입니다. 현재 사막의 `mesas`를 대체합니다.
- **`+1` 타일 기둥:** 왼쪽 벽 위를 따라 세로로 내려옵니다(스크린샷 그대로).
- **다른 스테이지:** 용암·눈·사막 스테이지를 다룬 출처는 없습니다. Last War가 게이트를 시즌별로 갈아입히듯([Zhihu](https://zhuanlan.zhihu.com/p/689801541)) 같은 통로에 테마만 바꿔 씌웁니다.

### 4.3 팔레트

| 대상 | 색 | 비고 |
|---|---|---|
| 아군 몸통 / 투구 하이라이트 / 외곽선 | `#2d6bff` / `#8fd0ff` / 남색 `#14234f` | 현재 `#2d63f0` 몸통, `#17357f` 머리 |
| 적군 몸통 / 외곽선 | `#e0282e` / 고동색 `#5a1016` | 아군은 파랑, 적은 빨강([Mob Control 위키](https://tfwiki.duckdns.org/index.php/Mob_Control)) |
| 거인·정예 | 금·노랑 계열, 또는 자기 색 + 빨간 망토 | Mob Control의 큰 유닛은 노랑(같은 위키) |
| 좋은 게이트 / 나쁜 게이트 | 반투명 파랑 + 흰 `+N/×N` / 빨강 + 흰 `−N/÷N` | 현재 구현과 같음 |
| 볼리 빔 | 흰 심 `#ffffff`, 시안 글로우 `#3ae0ff` → `#2d6bff` | 'lighter' 합성 |
| 캡션 | 흰색 또는 `#ffd23a` 채움 + 검정 굵은 외곽선 | — |

### 4.4 군중 그리기
- **아군:** 지금의 해바라기 대열을 유지합니다. 추가되는 인원은 대열 중앙에서 생겨나 바깥 고리를 밀어내게 해서 부푸는 게 보이게 합니다.
- **적군 [추론]:** 다리 폭을 꽉 채운 **직사각형 방진**으로 그립니다. 앞쪽 몇 줄만 실제 스프라이트(약 200개 상한)로 그리고, 뒤쪽은 어두운 빨강 띠에 머리 점을 찍은 "카펫" 대체물(impostor)로 처리해서 1367명이 거대해 보이게 합니다. 스프라이트 캐시 `SPR`은 그대로 재사용합니다.
- **거인:** 유닛 키의 3~5배로, 곤봉과 망토로 실루엣이 한눈에 읽혀야 합니다. 군대 앞에 서고 머리 위에 HP 바를 둡니다.

### 4.5 숫자
- 두꺼운 산세리프 숫자를 쓰고, 4~6px 어두운 외곽선을 먼저 그린 뒤 흰색으로 채웁니다.
- **아군과 적군 숫자를 같은 스타일로** 써야 "470 vs 1367" 대결로 읽힙니다.
- 변할 때는 1.25배로 튀었다가 150ms에 걸쳐 돌아옵니다. 큰 변화는 숫자를 굴립니다.
- 현재는 파란 알약 말풍선 + 흰 글자이고, 적 숫자는 없습니다.

### 4.6 이펙트
- **볼리:** 시안 탄 다발이나 굵은 빔 하나를 쏩니다. `ctx.globalCompositeOperation = 'lighter'`로 흰 심과 시안 글로우를 겹치고, 맞은 자리에 흰 섬광을 넣습니다. 맞은 적은 뒤로 날아가며 사라집니다. 근거는 "small army of blue soldiers unleashes a powerful cyan energy beam"([@jamaleo](https://www.snapchat.com/@jamaleo))입니다.
- **충돌선:** 파랑·빨강 연기 퍼프, 먼지, 약한 흔들림을 넣습니다.

### 4.7 캡션
- 한 번에 하나만, 위쪽 중앙에 띄웁니다. 대문자 굵은 글씨로 1~1.5초 유지하고, 1.4배에서 1배로 줄어들며 등장합니다.
- 장면 전환점에서만 씁니다. 예: `CHARGE FORWARD` / `돌격!`, 첫 게이트의 `ONLY 1% CAN PASS`, 거인 등장, 승리.
- 그 밖에는 텍스트를 최소로 둡니다([Segwise](https://mobile-game-creative-insights-report-q4-2025.segwise.ai/)). 가짜 터치 손 오버레이는 쓰지 않습니다([Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-games/mobile-game-ad-creatives)).

### 4.8 실패 화면
- 빨간 비네트, 채도 낮춘 화면, 빨간 `FAIL` 도장, 부저음을 씁니다([maf.ad](https://maf.ad/en/blog/fail-ads-mobile-games/)).
- **"−N 부족!"**처럼 실수와 차이를 짚어줘서 규칙을 가르칩니다([Kwalee](https://www.kwalee.com/blog/all-you-need-know-about-fail-ads)).

### 4.9 HUD
- 스크린샷처럼 왼쪽 위에 아바타와 골드만 둡니다. 그 밖에 상시 표시되는 요소는 최소로 줄입니다.

### 4.10 게이트 스킨
- 기본 빨강·파랑 판넬 외에 드럼, 나무 말뚝, 풍선, 항아리 문이 있습니다([Zhihu](https://zhuanlan.zhihu.com/p/689801541)).
- **[추론]** 중세 테마에서는 나무 틀에 깃발을 단 문이나 쇠창살문(portcullis)으로 바꿉니다.

---
