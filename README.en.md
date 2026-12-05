[Français](README.md) · [**English**](README.en.md) · [The jury page, one screen](JURY.en.md)

# Vigie

**An agent that keeps working when you are not there.** It receives an objective, picks its tools, writes
files, re-reads what it produced, learns from its mistakes and resumes its work after a crash, including
when the process was killed mid-run.

[Watch the presentation](https://youtu.be/YlB1xpPlTnA) · **▶ [Crash and resume, 20 s](docs/video/vigie-crash-resume.mp4)** · [30-second demo](#in-thirty-seconds) · [The numbers](#the-measured-numbers) · [The limits](#limits-we-accept)

**No Git?** [The v1.1 archive](https://github.com/hollow313/ASUS-Agent-Computer-Challenge---High-End/releases/tag/v1.1): the repository as of 5 December, its SHA-256 and both videos.

**Twenty minutes to spare?** [`JURY.en.md`](JURY.en.md), every claim points to a file or a
command. This README is the long version.

**The move nobody else in this field shows**: the process is killed mid-run, restarted, and it picks up at
the next step without replaying anything. [`docs/runs/crash-resume/`](docs/runs/crash-resume/README.md)
holds both logs and the command; the 20-second video is
[`docs/video/vigie-crash-resume.mp4`](docs/video/vigie-crash-resume.mp4).

![build](https://github.com/hollow313/ASUS-Agent-Computer-Challenge---High-End/actions/workflows/docker-build.yml/badge.svg)
![python](https://img.shields.io/badge/python-3.10%2B-3b7ddd)
![dependencies](https://img.shields.io/badge/dependencies-none-2ea043)
![tests](https://img.shields.io/badge/tests-92%20passing-2ea043)
![licence](https://img.shields.io/badge/licence-MIT-6e7681)

*Since the entry was submitted on the contest site, the project has gained features it did not have then:
free-form instructions in one sentence, image reading, and triggers from a folder or an HTTP call. Every
addition is dated in the repository, with its measurement where there is one.*

**ASUS Agent Computer Challenge, High-End category, 32 GB card.** Vigie is the distributable version of the
agent that has been running on my machine for months; this repository publishes its core, without my data
and without my keys. Everything measured here was measured on a 3 GB card, for lack of the target one: the
code does not change nature when it moves to 32 GB, it changes model, and the sizing is computed, not
assumed.

## Contents

- [In thirty seconds](#in-thirty-seconds)
- [What the agent does](#what-the-agent-does)
- [What the card unlocks](#what-the-card-unlocks)
- [The measured numbers](#the-measured-numbers)
- [Nine scenarios, nine deliverables](#nine-scenarios-nine-deliverables)
- [A real case, on the internet](#a-real-case-on-the-internet)
- [Architecture and loop](#architecture-and-loop)
- [Robustness: fallback, resume, review](#robustness-fallback-resume-review-approvals)
- [Security and data](#security-and-data)
- [Who the card is for](#who-the-card-is-for)
- [What it has actually done](#what-it-has-actually-done-dated)
- [Limits we accept](#limits-we-accept)
- [Build, test, extend](#build-test-extend)

## In thirty seconds

One command, one output, one page: that is all there is to remember.

```bash
git clone https://github.com/hollow313/ASUS-Agent-Computer-Challenge---High-End
cd ASUS-Agent-Computer-Challenge---High-End
make jury-check     # 92 tests, nine scenarios, cassettes, doctor, 32 GB sizing
```

Then, if you want to watch the agent work, with no key and no network:

```bash
python3 -m agentdemo run --scenario cyber-brief   # one full, deterministic run
python3 -m agentdemo serve --port 8080            # the same thing with the interface
python3 -m agentdemo ask "sort the files in this folder and write a comparison" \
  --live --model qwen2.5-coder:7b --base-url http://127.0.0.1:11434/v1   # free instruction
```

The shortest path, to see the loop in a few steps:

```bash
python3 -m agentdemo run --scenario pico            # replay, no network
python3 -m agentdemo run --scenario pico --live --model your-model \
  --base-url http://127.0.0.1:11434/v1
```

What this scenario gives depending on the model is published unfiltered, logs included
([`docs/runs/live-pico-cpu/`](docs/runs/live-pico-cpu/README.md)): `llama3.2:3b` finishes **without a
graphics card** in four steps and three minutes, two attempts out of two, an 8B on a card finishes in
three, and two `qwen2.5` models of 1.5 and 3 billion stop cleanly as `blocked` because they do not emit
reliable tool calls. The
path is short; the model still has to know how to call a tool.

![Free instruction in the interface](docs/screenshot-ask.png)

*The first thing you see when the interface opens: you write what you want, the agent picks its tools.
A run that writes no file ends as `blocked`, never `done`.*

### ▶ The presentation on video

[![Watch the presentation on YouTube, 3 min 36](https://i.ytimg.com/vi/YlB1xpPlTnA/maxresdefault.jpg)](https://youtu.be/YlB1xpPlTnA)

*Click the image to play the video on YouTube (3 min 36).*

The presentation, [youtu.be/YlB1xpPlTnA](https://youtu.be/YlB1xpPlTnA), shows the nine scenarios, vision,
procedural memory, delegation, routing with fallback, crash resume, the second-model review, manual
approval and the card sizing. The short demo, 1 min 03, is online too:
[youtu.be/rUKwZeVePNs](https://youtu.be/rUKwZeVePNs). The file also lives in the
repository: [`docs/video/vigie-presentation.mp4`](docs/video/vigie-presentation.mp4).

No dependency, no key, no network access: replay mode plays recorded decisions, but the tools really
run. Files are written, the CSV is computed, the chart is generated.

```bash
docker run --rm -p 8080:8080 holloow313/asus-agent-computer-challenge-high-end:latest
```

For live mode, the agent embeds no model: it speaks the OpenAI-compatible API, so Ollama, LM Studio,
vLLM or a remote API are interchangeable. Nothing gets installed inside the image.

![Vigie after a watch run, with its trace and its deliverable](docs/screenshot-run.png)

```bash
ollama pull qwen2.5-coder:7b
python3 -m agentdemo run --scenario cyber-brief --live \
  --base-url http://localhost:11434/v1 --model qwen2.5-coder:7b
```

With Docker and nothing installed, `docker compose --profile ollama up -d` then
`docker compose exec ollama ollama pull qwen2.5-coder:7b`. The **test** button on the routing page
queries `/models` and tells you at once whether the path is right.

## What the agent does

Three sentences, no brochure vocabulary. A chat assistant answers; this agent **acts**: it picks a tool
from a catalogue, runs it in a sandbox, observes the result, then decides what comes next. It does not
stop on a promise, it stops on a file written and re-read. And when a step breaks, it records the
lesson as a procedure it will read again on the next run.

What it requires: Python 3.10, nothing else. No account, no network, no GPU for the demonstration. What
it produces: dated deliverables, a timestamped step journal and an event journal, verifiable line by
line.

## What the card unlocks

The current machine has an **NVIDIA GeForce GTX 1060 3 GB** (Pascal, 3072 MiB, driver 550, CUDA 12.4). The largest model that fits is 7 billion parameters at 4 bits:
fast, free, and wrong one time in two. The model that handles ambiguous work does not fit, sub-agents
cannot run in parallel, and context stays too short to read a whole folder.

32 GB of VRAM is not comfort: it is the size that holds a 32B model at 4 bits, or a 14B at 8 bits with
margin. Computed by the repository, not wished for:

```
$ python3 -m agentdemo fit --vram 32 --context 32768

model                      size         quant   memory     margin
qwen2.5-coder-7b            7.6 B           Q8    11.7 GB   20.3 GB
qwen2.5-coder-14b          14.7 B           Q8    20.9 GB   11.1 GB
qwen2.5-coder-32b          23.6 B           Q6    26.9 GB    5.1 GB
qwen2.5-coder-32b          32.8 B           Q4    30.4 GB    1.6 GB
llama-3.3-70b              70.6 B           Q4    56.0 GB   does not fit
```

A 32B at Q4 leaves 1.6 GB for context and sub-agents: tight, and the right trade-off. A 70B does not
fit, even at Q4, and the repository says so instead of hinting otherwise.

## The measured numbers

Same 10 tasks, same prompt, temperature 0, deterministic exact-match grading. Not an opinion: a test
that passes or fails. Hardware: the GTX 1060 3 GB in my machine today.

| Target | Where | Success | p50 | p95 | Cost / 1 000 tasks |
| --- | --- | --- | --- | --- | --- |
| Qwen 2.5 Coder 7B, Q4 | local, GTX 1060 3 GB | 60 % | 0.75 s | 3.98 s | 0 € |
| Qwen3 VL 8B, Q4 | local, GTX 1060 3 GB | 90 % | 0.67 s | 4.63 s | 0 € |
| Gemini 3.8 Flash | cloud | 100 % | 4.17 s | 5.23 s | 0.07 € |

The same 1 000 tasks, at public prices as of 2026-11-21 and with the token usage actually measured (791
input and 50 output tokens for ten tasks):

| Model | Input / M tokens | Output / M tokens | 1 000 tasks |
| --- | --- | --- | --- |
| local, 8B Q4 | 0 € | 0 € | 0 € |
| Gemini 3.8 Flash | 0.69 € | 3.45 € | 0.07 € |
| Claude Opus 5.5 | 3.68 € | 18.40 € | 0.38 € |
| GPT-5.5 Pro | 27.60 € | 165.60 € | 3.01 € |

Three lines, one conclusion: local is free but wrong one time in two or six times slower on the slow
cases, cloud is right but sends your data out, and the middle model that would do both does not exist
in 3 GB.

Cost depends on the model, and it deserves a precise sentence. At the entry level, Gemini 3.8 Flash at
7 cents per thousand tasks, cloud is cheaper than the card's electricity: price is not the argument. On a
flagship, GPT-5.5 Pro at 3.01 euros per thousand tasks, forty-three times more, the bill becomes real:
12 euros a month at 4 000 runs, against 0.28 euro with Gemini. It stays far below the price of a 32 GB
card, so the conclusion holds, but it is no longer "free".

What this sells is therefore not price: it is sovereignty, the data does not leave; availability, no
quota and no outage; and a latency that does not depend on a neighbour.

Measured 2026-11-21 13:37 UTC, ten tasks, one pass. Raw report and JSON:
[`docs/mesures/mesures-20261121.md`](docs/mesures/mesures-20261121.md). Method, prices and files:
[`bench/README.md`](bench/README.md) and [`docs/comparatif-local-cloud.md`](docs/comparatif-local-cloud.md).

## Nine scenarios, nine deliverables

Each scenario is a folder: the contract (`scenario.json`), a decision cassette, fixtures. The same code
replays or runs live.

| Scenario | What it does | Deliverable |
| --- | --- | --- |
| `cyber-brief` | merges three feeds, ranks, writes | dated `briefing.md` |
| `dataset-report` | profiles a CSV, computes, draws | `synthese.md` and `graphique.svg` |
| `inbox-triage` | reads an IMAP mailbox, sorts, reports | `rapport-tri.md` |
| `local-audit` | inspects logs, ports, permissions | `RAPPORT-AUDIT.md` |
| `delegation` | three sub-agents, three areas, aggregation | `comparatif.md` |
| `self-repair` | repairs, then documents the watch | `veille.md` |
| `capture-audit` | a screenshot read by the local model, measured by a tool, every finding cites a pixel region |
| `cyber-brief-live` | reads three public sources over the network, no fixture | dated `briefing.md` |
| `revue-contradictoire` | first draft rejected by a reviewer, then fixed | `synthese.md` |

Detail, cassettes and criteria: [`docs/SCENARIOS.md`](docs/SCENARIOS.md).
### Vision, multimodal

An image enters the run like any other file of the sandbox, and the scenario declares it:

```json
"vision": {"image": "capture.png", "max_bytes": 1500000}
```

Three things happen next. The image is sent **once**, in the first message, in the shape LM Studio and
Ollama already accept (two parts, text then image): sending it at every step would multiply input tokens
by the number of steps. The `image_probe` tool reads the file header and returns what the model cannot
count reliably (1440 x 900, weight, 1.5 MB cap) with no image processing dependency at all. The
deliverable must cite a pixel region for every finding.

The same computation can be redone at home, instead of taking this repository's word for it:

```bash
python3 scripts/vision_check.py --base-url http://127.0.0.1:1234/v1 --model qwen/qwen3-vl-8b
```

This is the one scenario where "does the model actually see?" can be checked: ten captures, ten questions
whose answer is in the image, exact-match grading. **100 % on the GTX 1060 3 GB**, p50 0.94 s, 0 €. On text
tasks the same model scores 90 %, and the 7B 60 %.

The honest part: on a real audit report the model cited four defects and two of its regions were
approximate. It reads, it does not measure. That is exactly why the tool and the review exist, and the
trace is in [`docs/runs/capture-audit-vl/`](docs/runs/capture-audit-vl/README.md).


### A real case, on the internet

The shipped `cyber-brief` scenario reads local feeds, so the demonstration works without a network.
Nothing stops the agent from going online when the scenario allows it: three domains in the allowlist,
one run on the local 8B, three real feeds read, `briefing.md` written with the day's headlines and the
sources.

In `deny` mode, the same objective returns `accès réseau refusé : scénario en mode deny`, and the agent
says so instead of inventing content. The allowlist is checked on every tool call, host by host.

```bash
python3 -m agentdemo run --scenario cyber-brief --live \
  --base-url http://MACHINE-IP:1234/v1 --model qwen3-vl-8b
```

Versioned live runs are in [`docs/runs/`](docs/runs), with their full journal and their failures.
Detail: [`docs/PRODUCTION.md`](docs/PRODUCTION.md).

## Architecture and loop

```mermaid
flowchart LR
    O[Scenario objective] --> P{Planner}
    P -- replay --> C[Recorded cassette<br/>deterministic, offline]
    P -- live --> T[Routing target<br/>local or cloud]
    T -. silent target .-> FB[Fallback<br/>next target]
    C --> A[Tool executed<br/>inside the sandbox]
    FB --> A
    A --> V{Observation<br/>and check}
    V -- error --> P
    V -- repeated identical calls --> STOP[Stop<br/>budget preserved]
    V -- deliverable written --> L{Declared deliverable<br/>present and re-read}
    L -- no --> N[Targeted nudge<br/>then stop]
    L -- yes --> RV{Review<br/>second model}
    RV -- rejects, reasons --> P
    RV -- accepts --> D[Deliverable, journal<br/>and resumable state]
```

Two planners behind the same interface: `ReplayPlanner` plays a recorded trace, offline, and
`OpenAICompatPlanner` queries an OpenAI-compatible endpoint. The check, the sandbox and the journal are
identical in both cases: what changes is where decisions come from, not the machine. An interrupted run
resumes from `state.json`, and the review may reject twice before stopping.

Detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Robustness: fallback, resume, review, approvals

Four mechanisms that separate an agent from a demo.

**Fallback between backends.** A routing target can declare backup targets. If the first one does not
answer, the agent switches once, logs `from`, `to` and the reason, and carries on. A model that answers
badly is not an outage: only a transport error triggers the switch.

**Resume after a crash.** After every step, the agent writes `state.json` atomically. A process killed
mid-run resumes at the next step, with its history, counters and artifacts. `--resume`,
`POST /api/runs/<id>/resume`, and a button in the interface.

**Review by a second model.** Before concluding, a reviewer reads the declared deliverables and returns
a justified verdict. A rejection sends the reasons back to the writer, who fixes it. Two reviews at
most, then stop: the budget is not spent arguing with a reviewer.

**Visible approvals, per scenario.** Off by default, because a scheduled task runs when nobody can
answer. A checkbox in the scenario editor asks for your consent before every write or command: the
request appears on the run page with the tool and its arguments, and no answer within two minutes means
refusal. A scheduled task that requires it records that fact in its journal and carries on, instead of
waiting two minutes for nothing. Configured sensitive values are masked in thoughts, observations and the
summary.

## Security and data

The repository holds no key, no address, no personal data: a clone-and-`grep` audit ran over the whole
history. Secrets live in the data volume, mode `600`, and are never sent back by the interface.

Every run works in its own sandbox: `..` paths are refused, output is confined to the run folder, and
the `run` tool is exposed only when isolation is available or the scenario explicitly allows it. The
network is denied by default, with an allowlist checked on each call. Detail:
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Who the card is for

Three plausible buyers, what they buy, a plausible price, and the arithmetic that compares local with an
API: [`docs/OFFRE.md`](docs/OFFRE.md). No real customer is promised there; it is a sizing argument, and the
repository supplies the technical proof that makes it credible.

## What it has actually done, dated

The morning watch runs for real, against three public sources, and every execution is versioned under
`docs/runs/<date>-veille/`: the written briefing, the step journal, the resume state, the model used. The
full table, failures and missing days included, is in
[`docs/production/journal.md`](docs/production/journal.md) and can be recomputed with
`python3 docs/production/serie.py`.

And the duration proof does not come from this repository: it comes from the production instance behind
it. **50 briefings from 17 September to 25 November 2026, one per weekday, no day missed**, including the
11 November public holiday. The full series, run by run, is published in
[`docs/SERIE-PRODUCTION.md`](docs/SERIE-PRODUCTION.md), its figures in
[`docs/production/serie-2026.json`](docs/production/serie-2026.json), and its table is recomputed with
`python3 docs/production/serie_production.py --archive <folder>`.

On 25 November, four runs compared backends on the same scenario. The two models that fit entirely in
3 GB (1.5B and 3B) stopped `blocked`, unable to chain steps. The two cloud models, run with the same code
and the same files, finish and write the briefing in 8 and 13 steps. The control is published with its
journals and the full explanation in [`docs/RUNS-LIVE-GTX1060.md`](docs/RUNS-LIVE-GTX1060.md): the loop
works, the model that fits the card is too small. The cloud is a control, not the way it runs.

The scenario contract requires the three sources to be read before the model's first turn, and that
constraint shows up in the journal: an 8B on the GTX 1060 3 GB does not think of calling the network on its own, and
saying so is better than letting it write an empty briefing and call it a success.

A scheduler starts that run every morning at 7:15 (`docs/production/veille_cron.sh`): if the local model
does not answer, an `absent` row is added instead of a fake success, and nothing is pushed.

```bash
python3 docs/production/veille.py --once    # one run now, versioned
python3 docs/production/veille.py --loop    # the same every 24 hours
python3 docs/production/serie.py            # runs, delivery rate, p50/p95, gaps
```

| Date | Status | Duration | Steps | Deliverable |
| --- | --- | --- | --- | --- |
| 2026-11-25 | done | 3 min 29 | 5 | briefing.md, 8 entries |
| 2026-11-25 | done | 0 min 56 | 5 | briefing.md, 3 entries |
| 2026-11-25 | done | 0 min 44 | 5 | briefing.md, 3 entries |

The three rows come from three real runs on the same day: the first by hand, the next two started by the
scheduler and by the script itself. The gap between eight and three entries is model variance, published
as is.

What the series proves and what it does not: it proves a local agent keeps a daily appointment, that it
says "source unreachable" instead of inventing, and that every row is a run anyone can open. It does not
prove the quality of the analysis: that is an 8B model on the GTX 1060 3 GB.

## Limits we accept

- Replay mode does not prove a model's quality: it proves the agent's mechanics.
- Measurements cover ten short, verifiable tasks. They show parity on this set, not on a 200-page file.
- A local 7B still gets things wrong, and an 8B on the GTX 1060 3 GB is slow on hard cases: that is why the card
  exists, not a hidden detail.
- Without isolation available on the machine, the `run` tool is not exposed at all.
- The local cost figure counts neither electricity nor hardware amortisation.
- `cyber-brief-live` declares three imposed steps (reading the sources) before the model speaks: that is
  a scenario constraint, journaled, not a model capability.
- `ask` is not a chatbot: it writes a deliverable or stops as `blocked`, and it refuses anything over
  600 characters, because a longer instruction is an attachment and calls for a scenario.
- `inbox-triage` needs a configured IMAP account; without it, the run stops cleanly and says so.
- On the GTX 1060 3 GB, a step that re-reads a long file can exceed the 120-second per-call timeout:
  `--timeout 300` exists for that, and without it the run stops on a delay, not on an agent error.
- Vision reads still images up to 1.5 MB, without resizing: no video, no scanned PDF, and no image
  processing dependency is installed to do it.
- The 8, 16 and 32 GB tiers in [`docs/MATERIEL.md`](docs/MATERIEL.md) are computed, not measured. Only
  the GTX 1060 3 GB produced the published latencies.

## Build, test, extend

```bash
python3 -m unittest discover -s tests     # 92 tests
python3 -m agentdemo validate             # cassettes against real tools
python3 -m agentdemo doctor               # installation checks
python3 -m agentdemo fit --vram 32        # memory sizing
```

The interface covers everything the command line can do: create, edit, duplicate and hide a scenario,
set its network, input folder and feeds, add and test an MCP server, install a catalogue tool, choose
the model and force a target. Detail: [`docs/EXPLOITATION.md`](docs/EXPLOITATION.md) and
[`docs/ROUTAGE.md`](docs/ROUTAGE.md).

Two ways to wake it up without typing a command: a watched folder
(`python3 -m agentdemo watch ./inbox --scenario inbox-triage`) that starts a run as soon as a file lands,
with a lock so a second event waits instead of overwriting state, and an HTTP call
(`POST /api/hooks/<name>`) that triggers a scenario declared in the settings.

To add a scenario: a folder with `scenario.json`, a cassette, fixtures. The loader refuses an invalid
slug, a duplicate or a missing cassette, and live mode is how you produce the trace.

Contributions welcome, especially reports of what breaks: a scenario that fails live is worth more than
a star.

## Licence

MIT. Use it, modify it, sell what you build with it, no permission needed. The full text is in
[`LICENSE`](https://github.com/hollow313/ASUS-Agent-Computer-Challenge---High-End/blob/main/LICENSE).
