<p align="center">
  <img src="app/static/img/hand-astronaut.webp" alt="A spacesuit glove reaching out, from NASA's Man and Machine photograph" width="520">
</p>

<h1 align="center">Crew Readiness</h1>

<p align="center"><b>Compare every crew member only with themselves, and leave the decision to a person.</b></p>

<p align="center">
  <a href="https://crew-readiness-mu.vercel.app"><b>Live demo</b></a> ·
  <a href="docs/PRODUCT_OVERVIEW.md">Product overview</a> ·
  <a href="docs/ML_RESULTS.md">Results and limits</a> ·
  <a href="docs/REFERENCES.md">References</a>
</p>

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-1f2937">
  <img alt="Offline: no network at runtime" src="https://img.shields.io/badge/runtime-fully%20offline-1f2937">
  <img alt="Privacy: nine aggregate numbers" src="https://img.shields.io/badge/stores-9%20aggregate%20numbers-1f2937">
  <img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-1f2937">
</p>

**Team Quantum Stack, NASA Space Apps Challenge 2026.** Challenge: *Create Health Monitoring Software for Astronauts on Space Missions.*

On a long mission the ground can be minutes away, and someone on board still has to decide who does a critical task. Crew Readiness is a
**prototype of on-board decision support** for that moment. It watches how a person works through a short typed checklist (timing only, never
what they type), compares today with **that person's own earlier sessions**, and shows a human a plain-language reason when something looks
different. It is **a behavioural signal beside crew health monitoring, not in place of it.**

> **What it is not.** It does not detect fatigue, illness or fitness for duty, it diagnoses nothing, and it clears or grounds no one. It has not
> been used by or tested with astronauts or in space, and it is not approved or endorsed by NASA. It has been tested on simulated crews, on public
> NASA bed-rest data (to check the method, not the product) and with a two-volunteer pilot.

---

## Why "against their own baseline"

People differ. 220 ms between keystrokes is ordinary for one person and a big change for another, so one threshold for everyone fits nobody.

NASA's public bed-rest study data says the same thing. In the WinSCAT test battery (24 people, 118 sessions before bed rest), **65 to 87 percent of the
variation in response times was between people**, not within one person. A single shared threshold needed a change **1.7 to 2.8 times bigger** than a
personal baseline to notice the same thing. We report one more result plainly: at the same alert budget, the own-baseline rule and a shared rule raised
a similar share of false alerts (5.1 % versus 4.2 %, intervals overlap), so the NASA data supports the framing, not an accuracy advantage.
Source and method: [docs/NASA_DATA.md](docs/NASA_DATA.md), data DOI [10.83263/sbne-th55](https://doi.org/10.83263/sbne-th55).

## What it does

| For the crew member | For the reviewer | For a mission with no quick answer from the ground |
|---|---|---|
| **My check-in**: one path, a short typed checklist and an optional 10-trial or 3-minute reaction check, then your status in plain words | **Mission view**: the suggestion first (nominal, check in, review), then reasons. It never assigns, clears or grounds anyone | **Equipment change**: if gloves or a new device slow someone for good, a human accepts the new normal; the software never does it alone |
| **Responsiveness** against your own earlier checks ("usual 277 ms, today 328 ms") | **Escalation ladder** with a printable one-page brief and a blank record to fill in by hand | **Missed check-in watchdog**: after an agreed gap it suggests looking in on someone in person, and says nothing is necessarily wrong |
| **Private notes** (sleep, how you feel) kept only in your browser; a test proves that code cannot send anything | **Store-and-forward summary** for the ground, and an alert-burden calculator for planners | **Self-test and backup**: a status page checks the software itself, with backup and restore using a checksum |

The first five check-ins only learn a person's normal, so there is no score until the baseline exists (**CALIBRATING**). After that a session lands in
**GREEN** (below 1.0), **YELLOW** (below 2.0) or **RED**, each with the reasons and the evidence table behind it, plus a confidence level that depends on how
much data exists. A session scored 1.5 or more stays out of the person's baseline until a human accepts it, so a lasting change is not quietly learned as
normal.

## The evidence, with its limits

| Source | What we measured | What it does not show |
|---|---|---|
| **NASA bed-rest data** (24 people, public) | 65 to 87 % of response-time variation is between people | Not our typing task; no accuracy advantage over a shared rule at the same alert budget; not validation of the product |
| **Simulated crews** (300 people per row) | False alerts on normal sessions 13.0 % to 4.7 %. Detection of a lasting 20 % slowdown 0.88 to 0.07 with the first version, repaired to 0.40 by keeping flagged sessions out of the baseline. Repeated alerts after an equipment change 27 % to 11 % | We wrote both the simulator and the model, so it is partly circular. Detection of a small (10 %) slowdown also drops, 0.42 to 0.35, and the Evidence page shows that cost |
| **Two-volunteer pilot** (one laptop) | 0 of 8 normal sessions flagged; 5 of 6 deliberate changes flagged (one labelled change showed no timing change and counts as a miss) | Two people, changes much bigger than the simulated ones; not validation |

We also tried a "personal rarity" alert rule. It calibrated well but detected less, so we did **not** ship it, and the write-up says so
([docs/ML_RESULTS.md](docs/ML_RESULTS.md)). Every number on the Evidence page is read from a result file, never typed by hand, and
`app/results_data.json` is regenerated with `python -m ml.export_results`.

## Privacy by construction

The browser reduces each session to **nine aggregate numbers**: inter-key interval median and spread, pause count and total, checklist response
median, task duration, correction count and retry count (plus keystroke count). The server rejects anything else.

- **Never stored or sent:** typed text, which keys were pressed, raw keystroke timelines.
- Before you submit, the app shows the **exact JSON** that leaves the browser.
- Capture runs only inside the task, with a visible "Monitoring active" indicator.
- **No network at runtime.** Fonts and charts are vendored, and a button lists every file a page loaded; a test enforces it.
- Accessibility is audited with axe-core on every page at phone and desktop width.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py                                       # http://127.0.0.1:5050
python -m pytest -q                                 # about 250 tests
```

The first run creates `instance/crew_readiness.sqlite3` with four fictional crew members. Reset with `flask --app run reset-demo`.

| Page | Path |
|---|---|
| Landing | `/` |
| My check-in | `/me`, `/monitor`, `/attention` |
| Reviewer | `/mission`, `/dashboard`, `/brief` |
| Evidence | `/evidence`, `/replay` |
| Privacy and limits, self-test | `/about`, `/status` |

**Hosted demo caveat.** Serverless functions only write to `/tmp`, so a session submitted on the hosted site may not persist between requests. Use
`python run.py` locally for the live-capture demo (decision D-8 in [docs/PLAN.md](docs/PLAN.md)).

## How it works

```
Browser (capture.js) ──9 aggregate numbers──▶ Flask API (strict allowlist)
                                                  │
                              SQLite (aggregates only) ◀── store.py
                                                  │
                    baseline.py (median and MAD of the person's own past sessions)
                                                  │
               scoring.py (robust z → weighted score → band + reasons)
                                                  │
                        Mission view · Dashboard · Brief  (a human decides)
```

Python 3.10+, Flask, SQLite, NumPy, vanilla JS, Chart.js. Per feature: `z = (today − personal median) / robust spread`, only the slower or more-pausing
direction counts, capped at 4. Pause count uses a per-person negative-binomial model. Weights: typing 40 %, pauses 30 %, checklist response 30 %.
These are prototype choices, not validated or NASA-approved limits. Code tour: [docs/TEAM_GUIDE.md](docs/TEAM_GUIDE.md); data contract:
[docs/DATA_CONTRACT.md](docs/DATA_CONTRACT.md); design rules (one grid, one typeface, colour only for status): [docs/DESIGN.md](docs/DESIGN.md). Add `?grid` to any URL to see the grid.

## Honest limits

- **No validation on real crews.** Nothing here is clinical or operational validation.
- Timing is affected by keyboard, language, practice, task difficulty, time of day, sleep and much more. An unusual session means unusual **behaviour**, not a cause.
- Real conditions (tablets, gloves, shared devices, microgravity) are untested.
- The hosted build is not durable storage (see above).

## Built with AI, openly

AI coding assistants were used as tools. The team lead set the direction (own baseline, a human decides, privacy first) and made every product and claim
decision. Claude (Anthropic, via Claude Code) wrote much of the code, tests and documentation; a second Claude Code session run by a teammate wrote the pilot
tooling and the NASA data analysis. No AI-generated image is in the product, and the running app calls no AI service. Full account: [docs/AI_USE.md](docs/AI_USE.md).

## Credits

- **Team Quantum Stack:** Alex Shabani, Davud Ali, Hacibala Neymatov.
- **Images:** Michelangelo, *The Creation of Adam* (public domain); spacesuit glove from NASA's 2012 *Man and Machine* photograph (credit NASA, no endorsement implied); the mark is drawn by the team in code. Sources and licences: [docs/ASSETS.md](docs/ASSETS.md).
- **Data and references:** [docs/REFERENCES.md](docs/REFERENCES.md). The stacked-sessions chart form was inspired by Harold D. Craft Jr.'s 1970 pulsar plot (idea only).
- **Type:** Instrument Sans, Instrument Serif and JetBrains Mono (SIL OFL 1.1). Chart.js (MIT).
- **Licence:** [MIT](LICENSE). Not affiliated with or endorsed by NASA.

Where to start as a contributor: [docs/NEXT_STEPS.md](docs/NEXT_STEPS.md) and [docs/TEAM_GUIDE.md](docs/TEAM_GUIDE.md).
