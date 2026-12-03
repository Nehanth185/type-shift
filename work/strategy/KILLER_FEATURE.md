# Killer feature, from scratch: Hiss (2026-12-02)

Labels: **[F]** fetched source (read 2026-12-01/02) · **[R]** this repo · **[E]** estimate · **[G]** guess.
Rebuilt from zero, any hardware allowed. No real tech has used any of this. "Not found" means not found in ~15 web searches; it does not prove the thing doesn't exist.

**What a tech's time goes to** [F: GPAllied via Equipment World, 2012, one consultant study]: wrench time 29%, getting parts 23%, waiting 17%, **travel 17%**, looking for info 7%, admin 7%.

## 1. Ten candidates (one line each) and whether they already exist
| # | Idea | Already exists? |
|---|---|---|
| 1 | **Hiss**: a worn ultrasonic ear logs air leaks and electrical arcing as you walk; you find the source by turning your head | **Not found as a product.** Close: handheld detectors with headsets [F control.com], a helmet detector that still uses a hand probe [F patent CN222618128U], a phone acoustic imager [F FOTRIC], detectors mounted on vehicles in research [F AirleakSlam, U. Antwerp] |
| 2 | Operator pre-triage: a QR at the machine guides the operator through safe checks before the tech arrives | Yes [F flosync.io Machine Mary, Firmicore] |
| 3 | Right First Trip: what parts and tools to bring before you walk | Yes, in field service [F Bruviti, delegAIte] |
| 4 | "Why is it stopped": traces the PLC logic to the false input | Yes [F PLCs.ai, PLC Company, Metis] |
| 5 | What changed: photo compared with the last known good state | Yes [F HelmX, Eyna SmartCompare] |
| 6 | Machine dashcam: rolling buffer saved when a fault happens | Yes [F Flexible Vision Time Machine; Fluke portable sensors] |
| 7 | Motion amplification on a phone | Yes [F KCF Motion Insights] |
| 8 | Acoustic imaging on a phone | Yes [F FOTRIC TD2eGeek] |
| 9 | Fix Receipt: privately tells the tech whether their fix held (same call again or not) | Exists for managers [F condition-monitoring articles]; **private version for the tech not found** |
| 10 | Narrated job documentation | Yes [F mentraglass.com] |

## 2. Scores (1-5, all [G])
| # | Idea | Need every shift | Hard to copy | Needs a worn device (not a phone) | Cost | 2-week build | Total |
|---|---|---|---|---|---|---|---|
| 1 | **Hiss** | 3 | 3 | **5** | 5 | 3 | **19** |
| 9 | Fix Receipt | 3 | 3 | 1 | 5 | 4 | 16 |
| 2 | Operator pre-triage | 4 | 2 | 1 | 5 | 4 | 16 |
| 3 | Right First Trip | 4 | 2 | 1 | 5 | 4 | 16 |
| 10 | Narrated documentation | 4 | 1 | 3 | 4 | 4 | 16 |
| 5 | What changed | 3 | 2 | 2 | 5 | 3 | 15 |
| 6 | Machine dashcam | 2 | 2 | 3 | 4 | 3 | 14 |
| 4 | PLC tracer | 4 | 1 | 1 | 4 | 3 | 13 |
| 7 | Motion amplification | 2 | 1 | 1 | 5 | 2 | 11 |
| 8 | Acoustic imaging | 2 | 1 | 1 | 5 | 1 | 10 |

**Honest verdict:** most of the useful ideas already ship. Hiss is the only one I couldn't find as a product, and the only one a phone physically can't do. Its weak spot is "need every shift" (3, a guess). If the email test in section 3 fails, the fallback is #9 Fix Receipt, which I also didn't find.

## 3. The pick: Hiss
**What it is.** A clip with a 40 kHz ultrasonic receiver on the glasses arm or hard hat. It turns the walking techs already do (17% of the day [F]) into a survey for leaks and arcing, with no extra effort. Plant noise doesn't block it: ultrasonic detectors ignore audible sound, and leaks peak at 30-40 kHz [F Ludeca/Uptime 2009; control.com]. That fixes the measured weak point of our Machine Ear: in real plant noise at -6 dB, only 26% of faulty walk-bys raised an alert [R `MACHINE_EAR.md`]. Leaks waste 20-30% of compressor output and cause pressure drops that make air-powered equipment misbehave [F energy.gov tip sheet #3; Compressed Air Challenge fact sheet #7].

**30-second story [G].** Ana walks her normal route and never presses anything. A tone in her ear and `Hiss near Line 3 header · turn ▸` on the display. She turns her head, the bars rise, and she finds a cracked push-to-connect fitting. She says "tag it" and keeps walking. At 2 pm she's called for "cylinder slow on Line 3". The first card says `2 hiss spots on L3 air since Mon`, so she starts there instead of pulling the valve. Her weekend leak survey never happens: the list built itself over the week.

**Why a competitor can't copy it in 6 months.** An ultrasonic instrument maker *could* build the hardware in 6 months [G]. What's harder to copy:
- **Data:** a baseline for each spot, built from every walk-by. Normal valve exhausts hiss on every machine cycle. Learning "this spot always vents" is what stops false alarms, and that takes weeks of passes in each plant.
- **Network effect:** every tech who wears it adds passes to the shared baselines, so false alarms drop as more of the crew wears it [G, unmeasured].
- **Trust:** a narrowband 40 kHz signal doesn't carry intelligible speech [G, physics argument; to verify]. So it is a sensor that can be on all shift and can't record conversations. That is a promise an always-on audio mic or camera can't make.

**Why it needs a worn device, not a phone.** Phone mics typically sample at 48 kHz, which captures nothing above 24 kHz, so they can't hear 40 kHz [G]. Ultrasound is directional [F Reliabilityweb], and on the head you aim it by looking. Handheld detectors need a gun in one hand and a headset [F control.com].

**Cost per worker per month [E].** Detection runs on the clip or phone (a 40 kHz envelope sampled about 10 times a second), and results are stored as text: about $0 for cloud. Cloud AI runs only when the worker asks: about $0.6-4 [G, token price not fetched]. **Total about $1-5.** Hardware is a one-time ~$5-10 per clip [G: piezo receiver + op-amp; a bare piezo gave only ~0.1 V at 4 in from an air jet with no amplifier, F Arduino forum 2014]. Battery: no camera and no audio stream, so far below the camera's ~2 h on 400 mAh [R `parts-v0.md`, estimate].

**Riskiest assumption [G].** A cheap head-worn receiver, passing at walking speed 1-5 m away, can tell a real leak from normal exhaust in a real plant. The demo can't test this, because it runs on synthetic data. Second risk: leaks matter to *techs*, not just to the energy bill. Research says plants show "limited commitment" to leak hunting [F AirleakSlam].
**Email question for a real tech:** "When did your plant last look for compressed air leaks, who did it, and what happened to the list afterwards?"

## 4. 2-week build plan (simulator, OS apps only)
New app `hiss` in its own file. It gets its own manifest and its own endpoint `POST /os/hiss/pass {asset, envelope[], heading[]}`, the same way Machine Ear added `/os/ear/pass` [R]. No change to `/os/input`, the `Manifest` class, `PERMS` or existing apps. No audio is ever stored, only envelope numbers. The simulator page `simulator/os-sim.html` is not in this repo [R `api.py`]: I need that file, or the demo runs as a script.

| Day | Work | Done when |
|---|---|---|
| 1-2 | Synthetic generator: steady leak, cyclic exhaust, 60/120 Hz-modulated arcing [G], background, walking-pass fade in and out | tests; every file labelled SYNTHETIC |
| 3-4 | Baseline per spot + walk-by states copied from the Machine Ear pattern (LEARNING → LISTENING → SUSPECT → ALERT); config written down before scoring | synthetic AUC + false-alarm rate reported once |
| 5 | `hiss` app + endpoint; HUD cards ≤3 lines, ≤40 chars | `hud.violations()` = 0 |
| 6-7 | Finder: heading + strength → `▮▮▮▯ turn left`; "tag it" → leak list with asset + note in the worker's private memory | tests |
| 8 | Leak list per line ("2 spots on L3 since Mon"); worker deletes any item; no employer route | route-walker test |
| 9 | Hardware sketch (40 kHz piezo → op-amp → envelope → ESP32 ADC), **not built**; battery estimate | doc, labelled estimate |
| 10-11 | Scripted demo walk: 8 spots, 2 leaks, 1 normal exhaust; screenshots | `os` + `server` suites green |
| 12 | If a ~$3 40 kHz receiver is on hand: one air-duster test at 1/3/5 m. Otherwise reported as untested | raw numbers logged |
| 13-14 | Buffer; email question sent to every tech we can reach (start on day 1) | replies logged as-is |

What the demo proves: the pipeline and the interaction work on synthetic data. It does not prove that real leaks can be told apart in a real plant, or that techs care. The day-12 test and the emails are the first real evidence.
