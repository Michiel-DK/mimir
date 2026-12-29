# mimir

**Verdicts on new tech, relative to your own repos, each with a reopen threshold.**

Paper bots and trending feeds tell you what is new. Mimir tells you what, if anything, it changes in
*your* lanes, and when to look again. The output nobody else ships is the row that says
`PARKED — reopen when the laptop tier is memory-bound at 4k prompts`.

Named after the counsellor Odin consults before deciding. Status: **v0**, as of 9 Nov 2026 (the last change here).

**This is a public rework of a private project.** The author ran a private radar daily from June
to November 2026, weekly since. This repo is that radar re-cut so that anyone with a `radar.yaml` can reproduce the
judgement. The author's real profile, verdicts and pickup notes stay in a private repo; what ships
here is a fictional profile (`radar.example.yaml`), one real week of feed, and one fresh agent's
unedited run of the skill on that week (`examples/2026-10-19/`). `VERDICTS.md` and `pickup/` at the
root are empty on purpose (a one-line header and a `.gitkeep`): they are where *your* triage writes.

## How it works

**The public repo is the tool, not the tracker.** It ships the fetchers, the skills and one example
week (`examples/2026-10-19/`). You run the fetchers on your own schedule; the author's tracking runs
in a private instance. The Actions below have no `schedule:` trigger here (`workflow_dispatch` only),
so nothing updates this repo on its own. The snapshots under `data/` end on 2026-11-06, the date of
this change. This public cut was last synced on 9 Nov 2026; the instance it is cut from has moved on.

```
radar.yaml  ─┐
             ├─▶  weekly feed (papers + launch posts + trending arrivals)
fetchers    ─┘                 │
                               ▼
                  skills/radar-triage  (your agent runs it)
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
            VERDICTS.md                pickup/<lane>.md
   (dated sections, newest first)   (one note per lane an agent can act on)
                                             │
                                             ▼
                                   scripts/handoff.py
                                 (one issue or docs PR per lane, on that lane's repo)
```

1. **Profile.** `radar.yaml` holds your *lanes*: one per question you are actually working or have
   parked, with what exists, the lists a candidate can land on, the words you use, what would reopen
   the lane, and what is explicitly not now. Draft it with `skills/radar-profile`, then review and
   commit it. Three things the triage cannot infer, so write them: a number behind every bar
   (licence, size, cost), a `watch:` prefix on any track with no lane, and a `pricing changes`
   page in `sources.pages` if you want a Prices line (without one the line is dropped).
   `radar.example.yaml` shows the first two, and the third as a commented-out example. Verdicts come from this file and the fetched evidence only, never from a live read of
   your repos.
2. **Fetch.** Two GitHub Actions (manual-dispatch here; add a `schedule:` in your own fork or run the scripts from cron): daily trending (per language slice, with retries and a coverage
   sidecar so a silently missing slice is loud) and weekly papers (Hugging Face blog + arXiv through
   OpenAlex, queries from your `tracks`). Demand signals from Hacker News are optional.
   **In CI there is no profile** (`radar.yaml` is git-ignored), so the Actions fetch with built-in
   default queries; that is why this repo's own `PAPERS.md` has generic track names. To fetch with
   your tracks, either run the fetchers where your profile lives, or commit a queries-only profile
   (e.g. `radar.tracks.yaml`: `tracks:` and `sources:`, no lanes) and set the repository variable
   `RADAR_YAML` to its path. The arrivals list is weak until `data/daily` holds ~30 snapshots; the
   file says so in its header.
3. **Triage.** Your agent (Claude Code or anything that reads a `SKILL.md`) runs
   `skills/radar-triage` on the new section. The rules live in the skill, not in prose: every row
   cites a saved artefact, abstract-only reads are labelled, licence files are read at every tree
   depth before any verdict stronger than PARKED, every verdict carries a reopen threshold, and
   nothing is cloned or run unless you say so.
4. **Pick up.** Each lane that moved gets a block in `pickup/<lane>.md`. Triage opens no work by
   itself.
5. **Hand off.** `python3 scripts/handoff.py --date <triage date>` carries each new block to the
   lane's own repo: one issue per lane by default (a reading note, with the lane's question and a
   link back to the verdict section), or a docs file on a dated branch as a PR. `--dry-run` prints
   every note first. Commit and push `VERDICTS.md` and `pickup/` before the real send: each note
   links to the section on `main` (or to `handoff.verdicts_url` if your verdicts live in another repo),
   and the script refuses to send while they are uncommitted. `--pickup-dir` points it at a pickup
   folder outside this checkout, e.g. a private radar repo. A ledger under `data/handoff/` makes re-runs open nothing twice, and the
   leak gate runs on every body before it leaves the machine. The agent working in that repo
   finds the note where it works, not here.

## Quickstart

Set up. The virtual environment sits next to the clone, not in it, so the leak gate does not scan the
installed packages:

```
git clone https://github.com/Michiel-DK/mimir && cd mimir
python3 -m venv ../mimir-venv && source ../mimir-venv/bin/activate
pip install -r requirements.txt
cp radar.example.yaml radar.yaml
python3 -m unittest discover -s tests
```

The tests need no network. `radar.yaml` is now the fictional example profile, enough for a first try;
for real verdicts edit it, or draft it with the `radar-profile` skill (below) against your repos.
In every new terminal, and in a cron job, go to the clone and run `source ../mimir-venv/bin/activate` first.

See the hand-off on the shipped run, no agent needed and nothing sent:

```
python3 scripts/handoff.py --date 2026-10-19 --dry-run --pickup-dir examples/2026-10-19/pickup
```

**Invoke the skill.** A skill here is a `SKILL.md` your agent follows, not a shell command. For Claude
Code, copy both skills to where it looks for them (`.claude/` is git-ignored), then start it in the clone:

```
mkdir -p .claude/skills && cp -R skills/* .claude/skills/
claude
```

and type this in the session, to triage the shipped week of real feed (no cron needed):

```
/radar-triage examples/2026-10-19 against radar.yaml
```

`/radar-profile <paths to your repos>` drafts the profile the same way. With any other agent, skip the
copy and ask: "read `skills/radar-triage/SKILL.md` and follow it on `examples/2026-10-19` against `radar.yaml`".

Your own feed, from the second week on. Run the first line daily, on your own schedule, and the other
two weekly, in this order (`OPENALEX_API_KEY` is optional; `fetch_feeds.py` reads `sources.feeds`,
`pages` and `problems_digest`, and does nothing while your profile has none):

```
python3 scripts/fetch_trending.py && python3 scripts/compute_trends.py
python3 scripts/fetch_papers.py
python3 scripts/fetch_feeds.py
```

The rest **needs your own input**: replace every `<...>` before you run a line. The first writes
`data/arrivals/<date>.md`; then invoke `radar-triage` on the newest `PAPERS.md` section plus that file.
The second is the fetching and licence walk the skill does for the evidence it cites, with one example
of each kind of item. The third finds something only after your own triage of that date; without
`--dry-run` it opens one issue per moved lane, on that lane's repo, so it needs your real lanes and `gh`
with write access to them.

```
python3 scripts/arrivals.py --since <day after your last triage, YYYY-MM-DD>
python3 scripts/evidence.py --date <date> 2610.18813 hf:<org/model> <owner/repo> https://huggingface.co/blog/<post>
python3 scripts/handoff.py --date <date> --dry-run
```

Two things the scripts guarantee that the prose cannot: `arrivals.py` computes **arrivals**
(first appearance in the full history), not "newcomers" (first seen today), and `evidence.py`
reads **every** LICENSE/COPYING file at every tree depth and flags a mixed or missing licence.
Both traps cost real triage weeks before they became functions (see TRAPS.md).

## What the triage will and will not claim

- **Evidence scope on every verdict:** `(abstract)`, `(body read)`, `(post read; benchmarks are the vendor's)`, `(README + licence files, not run)`.
- **Licence at every depth.** `other` means unknown until the files are read. One LICENSE in a
  sub-directory can change the verdict. The gate caught a repo whose LICENSE was a notice saying the
  code derived from proprietary source while the README badge said MIT.
- **Arrivals, not newcomers.** New in this week's window is not new; new in the full history is.
- **Kill clause per source.** Two consecutive triages with zero promotions from a source and the
  source gets a strike. Feeds that never move anything should be dropped, not tolerated.
- Read `TRAPS.md` before trusting any number.

## Does the judgement transfer?

Tested before this repo was created: two fresh agents with no session context, given only
`radar.yaml`, the triage skill, and one week's feed each, reproduced the author's hand triage on the
author's six repos at **5 of 5** and **5 of 6** promotes, with 0 and 2 false promotes. Both agents
reported the same profile gaps, which became the checklist in `skills/radar-profile`. Pass marks
were written down before the runs.

## Honest notes

- GitHub trending has no API; the fetcher parses the HTML page. Keep the request rate as shipped.
- arXiv is read through OpenAlex because arXiv's own API throttles CI runners.
- There is no hosted service, dashboard, memory graph or autonomous digest, and none is planned.
- Cost is roughly one agent session per week. Fetching is free.
- The hand-off is deterministic and runs after the session: it posts what the agent wrote, it does
  not judge. It needs `gh` with write access to the lanes' repos; `.github/workflows/handoff.yml`
  is a manual trigger for the same step, dry-run by default.
- Leak gate: `scripts/leak_gate.py` blocks a publish on secret shapes and on your own banned terms.
  Run it on anything that leaves the repo. It also runs in CI (`.github/workflows/leak-gate.yml`) on
  every push and pull request over all tracked files, using the secret shapes plus
  `leakgate.example.txt`; your real `leakgate.txt` is git-ignored and stays on your machine.

## Layout

```
radar.yaml              your profile (git-ignored by choice; radar.example.yaml is the shape)
VERDICTS.md             empty here (header only): your triage prepends its sections
pickup/                 empty here: one note per lane, written by your triage
PAPERS.md               the candidate list fetch_papers.py and fetch_feeds.py write (default queries here)
data/                   what the fetchers wrote up to 2026-11-06: daily/, rolling/, arrivals/, problems/, seen files
scripts/fetch_trending.py   GitHub trending → data/daily/<date>.jsonl (+ .meta.json coverage)
scripts/compute_trends.py   daily diff: newcomers / climbers / persisters, rolling top-N
scripts/fetch_papers.py     HF blog + arXiv (OpenAlex) by track → PAPERS.md section
scripts/fetch_feeds.py      any RSS/Atom feed, a watched page's diff, the HN problems digest → extra `###` sections in the same PAPERS.md block
scripts/fetch_problems.py   demand signals (best effort) → data/problems/
scripts/arrivals.py         true arrivals over a window → data/arrivals/<date>.md  (triage input 2)
scripts/evidence.py         arXiv / HF model / HF blog / GitHub + licence-at-every-depth → evidence/<date>/
scripts/handoff.py          pickup blocks → one issue / docs PR per lane on the lane's repo; ledger in data/handoff/
scripts/leak_gate.py        blocks secrets and your banned terms (leakgate.txt) before a push
scripts/radar_config.py     the loader every fetcher reads radar.yaml through
skills/radar-triage/    the triage procedure and its non-optional rules
skills/radar-profile/   how to draft radar.yaml from a repo tree
examples/2026-10-19/    one real week (papers section + arrivals) to try the skill on
examples/profiles/      two more fictional profiles, with what a fresh agent produced on each
tests/                  smoke tests, no network; .github/workflows/ci.yml runs them
.github/workflows/      ci, leak-gate (push and pull request); daily, weekly, handoff (manual dispatch only)
docs/inbox/             one working note: where this repo sits in the author's plan of 6 Nov 2026
TEMPLATE.md             the output shape and verdict vocabulary
TRAPS.md                how the data lies
```
