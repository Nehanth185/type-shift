# Bold new product, Truffle-style (2026-12-02)

Labels: **[F]** fetched source (read 2026-12-02) · **[G]** guess. "Not found" means not found in my searches (about 45 across three rounds); it does not prove the thing doesn't exist.

**Benchmark:** Truffle¹ (Deepshard), orders opened Nov 30. A $1,999 always-on desktop AI that runs up to 180B models locally and retrains a LoRA on your day every night ("dreaming") [F truffle.net; cloudmagazin.com; daily.dev].
**Honest finding:** even Truffle's parts exist elsewhere. Old-phone AI servers [F Phonon; Jenny], nightly on-device LoRA on phones [F Foundry; arXiv 2610.24816]. Its edge is one bold twist plus execution, not a premise nobody had.

## Ten bold product premises and who already ships them
| # | Premise | Already exists? |
|---|---|---|
| 1 | Home AI that's always on and learns your day | Truffle¹ [F] |
| 2 | Your old phone becomes your private AI server | Phonon, Jenny [F] |
| 3 | Pool the family's old phones into one AI computer | DistAI, PrivateLM, Mergen [F] |
| 4 | A phone that fine-tunes itself overnight | Foundry, arXiv 2610.24816 [F] |
| 5 | Desktop AI that watches you and takes over repeated work | Jib, Tine, Sidekick [F] |
| 6 | Home camera that remembers where you put your keys | RecallPod, iCamFind, VLMemory [F] |
| 7 | "What did she just say?" rewind for conversations | Meeting Rewind [F] |
| 8 | Earbuds that know who's talking and what you last discussed | Ambi (Mistlabs, Dec 1), KnightSense, Buddie [F] |
| 9 | A dock that answers calls and messages while your phone is away | AutoPhoneAgent, Lumi, Icebox [F] |
| 10 | Talk to your younger self | Retro, Pratibmb [F] |
| **11** | **Ultrasense: glasses that give you a sense humans don't have, hearing ultrasound** | **Wearable, always-on version not found.** Handheld detectors with headsets [F control.com] and a helmet with a hand probe [F patent CN222618128U] exist |

## The pick: Ultrasense, a new human sense on your face
**Premise:** Truffle sells "a computer that learns you". Ultrasense sells "**hear what no human can**". Air and gas leaks, electrical arcing and some failing parts are loudest at 30-40 kHz, above human hearing. Ultrasonic detectors ignore ordinary noise [F control.com; Ludeca/Uptime]. Today you get this sense only by holding a gun-shaped tool and pointing it. Ultrasense is worn, always on and hands-free. A hit shows on the display or plays a tone, and you find the source by turning your head (ultrasound is directional [F Reliabilityweb]).

**Why it's bold:** it isn't an assistant or a feature. It's a new sense, and it can't be done with a phone, which hears nothing above 24 kHz at 48 kHz sampling [G].

**Who it's useful for:**
- **Plant techs:** compressed-air leaks waste 20-30% of compressor output [F energy.gov tip sheet #3].
- **HVAC and gas workers, home inspectors, renters checking an apartment [G]:** same leak and arcing hunt in buildings.
- **Everyone:** the walks they already take become inspections, with no extra effort.

**Hard to copy:** an instrument maker could build the hardware [G]. The harder part is the walk-by baselines: knowing "this spot always vents", learned from many passes, is what stops false alarms. Trust also helps: a narrowband 40 kHz signal can't carry speech [G, to verify], so it's an always-on sensor that can't eavesdrop.

**Cost:** about $0 per month, since detection runs on the clip or phone. Hardware is about $5-10 per clip (40 kHz piezo + op-amp) [G].

**Riskiest assumption:** a cheap head-worn receiver at walking pace can tell a real leak from normal exhaust and other ultrasonic noise. **Test question** (email an HVAC or maintenance tech): "When did you last hunt for a leak or arcing you couldn't hear, and what did you use?"

## $0, 2-week demo
1. **Days 1-4:** synthetic ultrasonic "walks" (leak, normal exhaust, arcing, background), marked SYNTHETIC. Score rule written down before testing.
2. **Days 5-8:** an `ultrasense` OS app in the glasses simulator. Its own endpoint, `/os/input` unchanged. Two cards: a passive hit card, and a "turn left ▮▮▮▯" finder.
3. **Days 9-11:** demo walk script plus a 60-second video. Leak list kept in the wearer's private memory only.
4. **Days 12-14:** emails, write-up.

**Limits:** the demo shows the experience, not that it works on real ultrasound. That needs a ~$3 40 kHz receiver, so it is not $0. Same engine as `KILLER_FEATURE.md` (Hiss); this version is the consumer and pro product framing.

## Other senses checked (2026-12-02)
| Sense humans lack | Wearable already exists? | Gap left |
|---|---|---|
| Heat (thermal vision) | Yes: RealWear Navigator Z1 thermal, SATIR Thermal Vision 256, ThirdEye + FLIR [F] | None |
| Electric field (live wires) | Yes: SmartVolt clip, Proxxi wristband [F] | None |
| Magnetic north | Yes: North Sense, Cyborg Nest, 2017 [F] | None |
| Radio / Wi-Fi | Phone AR apps: NetLens, WiVi [F] | Small |
| Air flow / drafts | Phone camera app in beta (AirLab) [F] | Small |
| Polarized light (stress in glass/plastic) | Phone app with a hand-turned filter (PolarCam), industrial cameras [F] | Niche |
| Infrasound | Earbud body-sensing patent (US20190247010), therapy devices (Sensate) [F]; environmental wearable not found | Unclear use [G] |
| Smell / gas | **Research only:** pendant prototype for people with no sense of smell, U. Extremadura (Nov 2026) [F]. Researchers say sensor stability and spoilage stages are still unsolved [F] | **Big need, not buildable for $0** |
| **Ultrasound** | **Wearable always-on version not found** | **Best gap: buildable, demo-able** |

**Verdict:** ultrasound stays the pick. Smell is the biggest unmet need (safety for people who can't smell, spoiled food, gas), but it is a research problem with paid sensors, not a 2-week $0 demo. Putting several senses on one frame is an idea I did not check for prior art [G].

## "Second brain" on your head or in your brain (2026-12-02)
| Version | Who already does it | State |
|---|---|---|
| Glasses that remember your life and answer questions | Brilliant Labs Halo + Noa AI, launched Oct 27 2026; on-device processing, long-term memory [F businesswire] | Shipping |
| Pendant that remembers every conversation | Omi ($179, open source), Bee (Amazon, $49.99), Limitless (bought by Meta Dec 2025) [F layer3labs] | Shipping |
| Ask AI silently, answer in your ear | AlterEgo (MIT spin-out): reads nerve signals of silent speech, not brain data; bone-conduction reply; no launch date [F axios; alterego.io] | Prototype |
| Brain implant + AI | Neuralink patient Brad Smith uses the implant to move a cursor, plus Grok to draft replies [F MIT Tech Review] | Medical trial, ALS |
| Read thoughts without surgery | Meta Brain2Qwerty: 29% character error with a lab MEG scanner, 65% with EEG; not real time, tuned per person [F Nature Neuroscience; psypost] | Lab only |

**Verdict:** not a gap. Glasses and pendant versions already ship; "think it and get the answer" is AlterEgo's exact pitch; real thought-reading needs lab scanners or brain surgery. A 16-year-old can't build an implant (surgery, medical approval), and a $0 demo would be voice Q&A on glasses, which is what Halo, Meta and this repo's Ask app already do.
