# New invention, any field: Bulge Check (2026-12-02)

Labels: **[F]** fetched source (read 2026-12-02) · **[E]** estimate · **[G]** guess.
Open brief: any field, any tech. "Not found" means not found in my web searches; it does not prove it doesn't exist. No real user has tried any of this.

## 1. Ten candidates, checked against what already exists
| # | Idea (one line) | Already exists? |
|---|---|---|
| 1 | **Bulge Check**: your phone checks itself for a swelling battery each night, by buzzing and feeling whether it rocks | **Software-only version not found.** Patents add new sensors inside the device [F Samsung US10790551; US20210226264; Dell US11466972]; a test robot for factories [F TDCommons 2024]; apps say they *can't* detect swelling [F rottenwifi.com 2026] |
| 2 | Hiss: a worn ultrasonic ear that logs air leaks as you walk | Not found as wearable (see the previous `KILLER_FEATURE.md`) |
| 3 | Fix Receipt: privately tells a repair tech whether their fix held | Private version not found |
| 4 | Weak car battery from the crank sound | Yes [F PulsCar] |
| 5 | Find the chirping smoke alarm | Yes [F ChirpFinder; Find That Bleeping Alarm] |
| 6 | "Did I lock the door?" log from a wearable camera | Yes [F MIT MemPal; EventHOI, arXiv] |
| 7 | Tire pressure from the tap sound | Yes, in trials [F Yokohama + METRIKA, 2025] |
| 8 | Appliance or machine health by sound | Yes [F Sensorry; LG Smart Diagnosis] |
| 9 | Frying-oil temperature from the sizzle | Research [F U. Waterloo 2025] |
| 10 | Bad charger or cable detector | Yes [F PortPulse; ChargeCheck] |
(Also checked: a stud finder that works by knocking with the phone [F DeepScanner, CU Boulder 2021] exists.)

## 2. Scores (1-5, all [G])
| # | Idea | Useful | New | Hard to copy | Cost | $0 demo in 2 weeks | Total |
|---|---|---|---|---|---|---|---|
| 1 | **Bulge Check** | 3 | 4 | 1 | 5 | **5** | **18** |
| 3 | Fix Receipt | 2 | 4 | 2 | 5 | 4 | 17 |
| 2 | Hiss | 3 | 4 | 3 | 3 | 3 | 16 |
| 7 | Tire tap | 3 | 2 | 2 | 5 | 3 | 15 |
| 8 | Appliance sound | 3 | 1 | 1 | 5 | 4 | 14 |
| 9 | Oil sizzle | 2 | 2 | 2 | 5 | 3 | 14 |
| 10 | Charger check | 3 | 1 | 1 | 5 | 4 | 14 |
| 4 | Crank sound | 3 | 1 | 1 | 5 | 3 | 13 |
| 5 | Chirp finder | 2 | 1 | 1 | 5 | 4 | 13 |
| 6 | Did-I-lock log | 4 | 1 | 2 | 3 | 2 | 12 |

Tie-breaker: Bulge Check is the only one we can test **for real** at $0 in 2 weeks. The others can only be shown with fake data.

## 3. The pick: Bulge Check
**What it is.** A swelling battery "makes the phone rock on a table", and repair shops tell people to check by pressing opposite corners [F ahsancomputers.ca; imend.ie]. Nobody does that every night [G]. Bulge Check automates it. When the phone is charging, still and lying flat at night, it buzzes its own vibration motor for about 0.3 s and reads the gyroscope. A flat phone barely moves. A phone with a bulge has a pivot point, so it should rock more [G, physics argument, untested]. It compares each night with the phone's own first-week baseline, so a camera bump or case that always rocks a little doesn't count. If rocking grows night after night, it says: "Your battery may be swelling. Stop charging overnight, get it checked."

**Why it matters.** A swollen battery is "the one phone fault we treat as urgent" [F imend.ie]. A punctured swollen battery can catch fire [F ahsancomputers.ca]. Oregon recorded 649 lithium-ion fire incidents in 2020-2025; 62 of them (9.6%) involved personal electronics like phones and laptops [F Oregon State Fire Marshal, 2026]. Phones charge overnight next to sleeping people [G]. The phone already has every part needed; nothing to buy.

**30-second story [G].** Maya's 4-year-old phone charges on her nightstand. For 3 weeks the nightly check says nothing. Over the next 5 nights, the rocking score climbs steadily. In the morning: `Battery may be swelling · don't charge overnight`. She looks closely and sees a hairline gap at the screen edge she hadn't noticed. She replaces the battery that week instead of finding a cracked screen, or worse, a month later.

**Can a competitor copy it?** Yes. **This is the honest weak point:** Apple, Google or Samsung could ship it in an OS update [G]. The value isn't a moat. It's being first to prove it works and to publish the evidence: test data across phones, cases and surfaces. That makes it a strong demo, a science fair or paper result, or a feature to sell or license to a phone maker, insurer or repair chain [G]. It is not a standalone company.

**Cost.** $0 per user per month: it runs entirely on the phone, with no cloud and no data leaving the phone. Battery cost: one 0.3 s buzz a night [E, negligible].

**Privacy.** It uses only motion sensor numbers. No camera, no mic, no location.

**Riskiest assumption [G].** A bulge small enough to be *early*, before the owner can see it, makes measurably more rocking than (a) the same phone flat, across (b) soft and hard surfaces, (c) cases, and (d) face-up versus face-down. If only an obvious bulge shows up, it adds little over looking.
**Question for a real person (email a phone repair shop):** "Of the swollen phone batteries you see, how many owners noticed before the screen or back lifted, and would a warning a few weeks earlier have changed anything for them?"

## 4. 2-week plan ($0, real test, no type-shift code touched)
Standalone web page run on the founder's own Android phone. Android Chrome has a vibration API (`navigator.vibrate`) and a motion sensor API (`DeviceMotionEvent`). iOS Safari has no vibration API [G, to verify on day 1], so the demo is Android-only. A bulge is faked with thin shims (paper or coins) under the middle of the phone's back.

| Day | Work | Done when |
|---|---|---|
| 1 | Page: buzz 300 ms, record the gyroscope; confirm the APIs work on the test phone | raw trace saved as CSV |
| 2 | Rocking score (gyro size during the buzz minus before it); write the threshold rule down **before** collecting data | rule committed |
| 3-5 | Experiment: shim 0 / 1 / 2 / 4 paper sheets × wood, glass, bedsheet × case on/off × face up/down, 10 trials each | every trial logged, none deleted |
| 6 | Measure shim thickness (ruler over 10 sheets, labelled as measured) | mm per sheet logged |
| 7-8 | Results: smallest bulge that's told apart from flat on each surface; report misses honestly | table + plot |
| 9-10 | Nightly mode in the demo: simulated 30 nights from real traces → trend alert | demo flow works |
| 11 | Second phone if one is available (family/friend), same protocol | logged, or "not done" |
| 12-14 | Write-up; email question to 3+ repair shops (send on day 1) | replies logged as-is |

What 2 weeks proves: whether shim bulges of a measured size can be detected on one or two phones. It does not prove that real battery swelling, which bends the phone differently from a shim, is detected. Testing on a real swollen phone (a repair shop may have one) is the first next step, done **only** by the shop, unpowered and without pressing on it.
