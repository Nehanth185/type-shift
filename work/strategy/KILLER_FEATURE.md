# Killer feature: Machine Memory (2026-12-01)

Labels: **[F]** fetched source (URL, read 2026-12-01) · **[R]** measured or stated in this repo (file) · **[E]** estimate · **[G]** guess.
Note: `AGENTS.md` and `DEVIN_BRIEFING.md` are not in this repo or its history, so this is based on `v0/os/*.md`, `v0/README.md` and the code.
No real tech has used any of this. Every "need" score below is a guess until a tech answers the question in section 3.

## 1. Ten candidates
1. **Machine Memory**: when you walk up to a machine, you see what went wrong there last time and what fixed it. You close a job with one spoken sentence, and that sentence (if you say yes) becomes the team's record.
2. **Shift Relay**: the outgoing tech's open loops are pinned to machines and show up when the next tech walks up to that machine.
3. **Voice Rounds**: Gauge + Checklist as hands-free rounds, with a trend for each machine ("2 psi lower than last week").
4. **Voice Work Orders**: open and close CMMS work orders by voice.
5. **Machine Ear Trend**: walk-by sound history for each machine, labelled with the confirmed causes.
6. **Expert Capture**: a senior tech talks through a fix, and it becomes a reviewed Navigator branch.
7. **My Work Proof**: a private log, owned by the worker, of what they did and when (lockout done, reading taken), shown only if they choose.
8. **New-Hire Mode**: Ready cards and Navigator seeded from the team's patterns, with more prompts.
9. **Lockout Steps**: the energy-isolation points for each machine, one at a time, each confirmed by voice.
10. **Call an Expert**: live video to a remote expert (the common baseline).

## 2. Scores (1-5, all [G], my own judgment)
| # | Candidate | Need every shift | Hard to copy | Glasses > phone | Cost | 2-week build | Total |
|---|---|---|---|---|---|---|---|
| 1 | **Machine Memory** | 4 | 3 | 4 | 5 | 4 | **20** |
| 3 | Voice Rounds | 4 | 2 | 4 | 5 | 4 | 19 |
| 9 | Lockout Steps | 4 | 2 | 4 | 5 | 4 | 19 |
| 7 | My Work Proof | 3 | 3 | 3 | 5 | 5 | 19 |
| 5 | Machine Ear Trend | 2 | 4 | 4 | 5 | 4 | 19 |
| 2 | Shift Relay | 4 | 2 | 3 | 5 | 4 | 18 |
| 8 | New-Hire Mode | 2 | 3 | 4 | 5 | 3 | 17 |
| 4 | Voice Work Orders | 4 | 1 | 3 | 5 | 3 | 16 |
| 6 | Expert Capture | 2 | 3 | 4 | 4 | 3 | 16 |
| 10 | Call an Expert | 2 | 1 | 4 | 2 | 2 | 11 |

Why some scores are low: Machine Ear gets need 2 because in real -6 dB plant noise only 26% of faulty walk-by sequences raised an alert [R: `v0/os/MACHINE_EAR.md`]. Checklists and on-the-job documentation are already sold by TeamViewer Frontline [F: teamviewer.com/en-us/products/frontline]. Call an Expert needs video streaming (about $820 a month if run all day, per the brief).

**Honest verdict:** nothing clears "hard to copy" clearly. Mentra already sells "The job becomes the record… combining photos, narration, and context into structured documentation" [F: mentraglass.com]. Capturing work is not a moat. Machine Memory is the closest option. The capture part is copyable. Its moat only comes from what builds up inside one plant after months of use, and today there are no plants. So the moat has to be earned. It cannot be built in 2 weeks.

## 3. The pick: Machine Memory
It combines what we already have: the Navigator's team fixes ("Last time here", with causes boosted) [R: `NAVIGATOR.md`], Notes open loops, Gauge readings, Machine Ear labels and Handoff. The new parts are a 3-line **walk-up brief** and a **one-sentence close-out**.

**30-second shift story [G].** Ana is called to pump P-12 for low pressure. She looks at the tag, and the glasses show: `P-12 · last fix 9 days ago` / `Suction strainer clogged (Raj)` / `Your open loop: seal weep`. Navigator starts with the strainer check. It's clogged. She cleans it with gloves on and says "done, strainer clogged again". The card shows `Save for team? yes / no`, and she says yes. At shift end, Handoff already lists P-12, so she types nothing. The next day Raj walks past P-12 and sees `Strainer clogged 2x in 10 days`, so he raises it with the lead. On a day she forgets the glasses, she walks up without that history and writes her log by hand.

**Why a competitor can't copy it in 6 months.** The code could be copied in less than 6 months [G]. Three things are harder to copy:
- **Data:** each record is structured: machine, symptom, checks done, confirmed cause and minutes, tied to a manual page. Each record changes the next diagnosis on that machine, because the Navigator boosts causes that were confirmed before [R]. A competitor starts a plant with no history. Generic narrated documentation does not rerank checks.
- **Network effect inside the crew:** every tech who closes a job makes the brief better for everyone on the same machines [G: value grows with crew size; unmeasured].
- **Trust:** a record reaches the team only after the worker says yes. Personal notes stay private, and the worker can delete their own records. No route gives an employer a view [R: `OS_DESIGN.md`; author-only `DELETE /os/nav/fixes/{id}`]. Competitors that sell to employers as "the record" would have to change their pitch to match this [G].

Limit: the moat is per plant. It does nothing against a competitor in a plant we haven't entered.

**Why glasses, not a phone.** The two moments that matter are walking up (hands full, gloves on) and finishing the fix (hands dirty). With glasses, both take no extra step: you look and the brief appears; you speak and the record is drafted. A phone app can show the same data, but only if the tech stops, takes off gloves and unlocks it, and that step is why logs get skipped [G]. For the read-only part, a phone is close to as good. I scored this 4, not 5.

**Cost per worker per month [E].**
| Part | Where it runs | $/worker/month |
|---|---|---|
| Brief: lookup in SQLite, no LLM | server | ~0 |
| Asset ID: one QR frame per machine, no video | glasses → phone | 0 |
| Speech to text for the close-out | phone (offline Whisper already used in tests [R]) | 0 |
| Matching the close-out to a known cause: text match against the tree, no LLM | server | ~0 |
| Ask (cloud LLM, only when the worker asks): ~20 asks/shift × 21 shifts × ~3k tokens ≈ 1.3M tokens | cloud | ~$0.6-4 [G: assumes $0.5-3 per M tokens; price not fetched] |
| Hosting: a ~$5-10 server shared by a crew of 10+ | cloud | ~$0.5-1 [G] |
| **Total** | | **~$1-5, under the $15 target** [E] |

Battery: the glasses only show 3 lines, run push-to-talk and take one camera frame per machine. Streaming the camera was estimated at ~2 h on 400 mAh [R: `parts-v0.md`, estimate], so we never stream.

**Riskiest assumption [G].** Techs often work on machines where knowing "what was done here last time" would change what they check first, and they don't already get that from the CMMS or by asking someone.
**Email question for a real tech:** "Think of the last machine you were called to that someone else had worked on in the past month. What did you want to know about what they did, and how did you find out?"
(If most answers are "I just asked him" or "it was in the work order," the need score drops to 2 and Voice Rounds becomes the pick.)

## 4. 2-week build plan (simulator, OS apps only)
One new app, `machine_memory`, in its own file. It registers its own `Manifest` with the existing permissions (`docs.read`, `memory.read`, `memory.write`), the way `nav_app.py` and `ear_app.py` do. No changes to `/os/input`, the `Manifest` class, `PERMS` or the manifests of existing apps. I'm assuming "don't change the app manifest" means existing manifests and the format, not "no new app". If it means no new app at all, the brief can live inside Navigator instead. Trigger: the tech says "what happened here" (routed by manifest examples) or taps the app. In the demo script, a walk-up sends a tap when the asset changes. Note: `simulator/os-sim.html` is not in this repo [R: `api.py` path]. I need it or the tap-only script.

| Day | Work | Done when |
|---|---|---|
| 1-2 | Brief card from existing data: latest `nav_fixes` for the asset, my open loop at the asset, last reading vs the manual range, Ear state | tests pass; `hud.violations()` = 0 (≤3 lines, ≤40 chars) |
| 3-4 | Close-out: "done, found X" → match against the model's tree causes → `Save for team? yes/no` card; saved only on yes (`nav_app.save_fix`); always saved to private memory | tests: no means nothing is shared; yes writes 1 record |
| 5 | Repeat pattern: "Strainer clogged 2x in 10 days" line; check that the Navigator boosts the saved cause on the next run | test |
| 6 | Machine Ear: an ALERT shows on the brief; a close-out labels it | test, synthetic audio only |
| 7 | Handoff: check that close-outs show up (it reads today's memory), with no Handoff edits | test |
| 8 | Privacy: list and delete my team records, "forget that", no employer route; re-run the route walker | test |
| 9-10 | Seeded demo: 2 techs, 3 shifts, P-12 repeat fault; synthetic eval: checks to cause with vs without memory (reuse `nav_selftest`) | numbers labelled SYNTHETIC |
| 11-12 | Browser check script, screenshots, all suites green (`os`, `server`) | CI-equivalent run |
| 13-14 | Buffer; send the email question to every tech we can reach (start on day 1) | replies logged as-is |

What the demo proves: the plumbing works and a repeat fault takes fewer checks *on synthetic data*. It does not prove that techs need it. Only the email replies can do that.
