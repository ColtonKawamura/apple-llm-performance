# Apple LLM Performance Tracker specification

What the data file and the page must do, and what they are not for.
Drafted from claims the repo already makes (AGENTS.md, README.md,
CONTRIBUTING.md, the CI workflows, the tracker scripts, commit messages);
each requirement names its source and the check that guards it.

**Status: draft, to be confirmed by the maintainer.**

## Purpose

Answer, per open-weight model: which Apple silicon it runs on, through
which engine, at which quantization, at what fidelity cost, and how many
concurrent contexts fit in the memory left over. The whole page renders
from a single JSON file, `data/data.json`, and the page is a shortlist
filter over published numbers, not a benchmark. [README.md]

## Requirements

| # | Requirement | Source | Checked by |
|---|---|---|---|
| R1 | The whole page's input is one file, `data/data.json`: every model, engine, use case and issue tracker owns exactly one entry in it, and the build reads no other data file. | `AGENTS.md:7`; `README.md:26`; `tracker/registry.py` (docstring) | `tracker/validate.py` in CI `validate.yml` — UNVERIFIED (not run locally) |
| R2 | The schema is machine-checked before anything ships: `validate.py` enforces the rule set of AGENTS.md §9 (unique lowercase-alphanumeric IDs, known modalities, engine cells only for matching modalities, statuses in `works`/`degraded`/`blocked`/`none`, every cell has a label and a note, every cited issue key exists, ladders ordered with `bpw` 0.5-20 on `quant` rungs, exact `KV` keys, non-empty `SOURCES`, the `news` rollup shape) and CI fails on errors; warnings flag thin records and do not block. | `AGENTS.md:22-32` and §9 (608-641) | `tracker/validate.py` in CI — UNVERIFIED |
| R3 | The build is offline and dependency-free: `tracker/build.py` renders `docs/index.html` from the committed data with the Python standard library only; no install step, no network access. | `README.md:79-89`; `tracker/build.py` (docstring) | the build step of CI `validate.yml` — UNVERIFIED. Note: the `build.py` docstring still names `tracker/engines.py` and `tracker/quants.py`; those files are not in the repo. The current input is `data/data.json` via `tracker/registry.py` (see ARCHITECTURE.md). |
| R4 | The generated site is never committed: `docs/` is gitignored, CI builds it and deploys from the artifact, and `validate.yml` fails the run if `docs/index.html` is tracked. | `.gitignore`; `README.md:91-94`; `AGENTS.md:509-510`; `validate.yml` ("Generated output is not committed") | `validate.yml` — UNVERIFIED |
| R5 | A push to `main` deploys: `deploy.yml` builds the page and publishes it to GitHub Pages. | `.github/workflows/deploy.yml`; `README.md:11-13` | CI on push — UNVERIFIED |
| R6 | Tracked issue states are re-polled twice daily (`cron: '17 5,17 * * *'`); `refresh.yml` commits `tracker/watch-state.txt` only when the poll changed something, and refuses to overwrite good data with a truncated poll (fewer than 50 lines returned). | `.github/workflows/refresh.yml`; `README.md:96-104` | the workflow's own guard (runs on a schedule) — UNVERIFIED |
| R7 | No ranking across benchmarks: each use-case chip ranks on a single published scale; a bar is drawn only when two figures share a scale, and a row that cannot share a scale is marked with a dagger; a model that publishes nothing for a category is left out, not padded. | `README.md:187-190`; `AGENTS.md` §2 ("Do not convert between benchmarks"), §5 | the renderer plus `tracker/validate.py` rank rules — UNVERIFIED |
| R8 | Quant ladders are measured from Hugging Face, never hand-written or estimated: `tracker/measure.py --model <id>` rewrites the model's `LADDER` key and touches nothing else in the file. | `AGENTS.md` §3 step 5 and §5; `README.md:106-113` | `tracker/measure.py` (hits the network) — UNVERIFIED |
| R9 | The News section is a daily rollup: newest first, one per day (a second entry for the same date replaces the first), `top` always non-empty, rows are `[title, summary, url]` with a non-empty summary, and at most a week of history is kept. | `AGENTS.md:148-172`; `tracker/collect_news.py` (docstring); `tracker/validate.py` news rules | `tracker/validate.py` — UNVERIFIED |
| R10 | Model, engine and use-case IDs are lowercase alphanumeric, unique, and never change once published — they are the URL fragments people share. | `AGENTS.md:121-126, 507` | `tracker/validate.py` — UNVERIFIED |
| R11 | Every number is cited: a score needs a link in `SOURCES`; a size without a real build is an estimate (~1.5 GB per billion parameters) and is marked `~` and `*` on the page; an invented figure is worse than none, and unverified things say so. | `README.md:39-41, 162-203`; `AGENTS.md` §8 | by construction; `SOURCES` non-empty is enforced by `tracker/validate.py` — UNVERIFIED |
| R12 | `data/data.json` is computer-agnostic: plain JSON with no Python, no packages and no build step, so any editor on any OS can read and write it. | `AGENTS.md:19-20` | by construction |
| R13 | Only Apple-silicon-relevant issues are cited: the backend, operating-system and hardware fields of an upstream issue are read before it is cited, because tracker volume says nothing about Apple silicon. | `AGENTS.md:456-474` | by construction (a standing manual rule; not machine-checked) |
| R14 | The model list and the use-case rankings come from Artificial Analysis: `tracker/fetch_aa.py` is the source of truth for the categories it owns, and models AA has not listed, or listed with a null figure, are left out rather than guessed. | `README.md:20-25`; `tracker/fetch_aa.py` (docstring); commit 9ad24db | `tracker/fetch_aa.py` (hits the network) — UNVERIFIED. Disagreement flagged, not resolved: `fetch_aa.py` states it owns nine categories (aaindex, agentic, coding, terminal, science, knowledge, hallucination, gdpval, industry), while `data/data.json` on `main` holds five `useCases` entries (intelligence, cost, speed, latency, context) matching the README's five chips. |
| R15 | The per-token KV figure counts only layers whose cache grows with context (grouped-query and latent-attention layers in; sliding-window and linear/Mamba/KDA layers out); the derivation is stored in the entry and rendered on the page so the arithmetic can be checked. | `AGENTS.md:402-424` (§4); `README.md:181-186` | `tracker/validate.py` (KV rules) — UNVERIFIED |
| R16 | A tracked issue that changes state is applied in the same pass: the prose is updated in every place the claim appears (the engine cell's `status`/`label`/`note`, the model `NOTE`, any category `AXIS`, the worked examples), and issue lists are amended, never replaced. | `AGENTS.md:258-299` | by construction (a standing manual rule; not machine-checked) |
| R17 | Every use-case category keeps at most its top 10 models: `RANK` holds at most 10 rows per category (the dataset's rule, `registry.MAX_RANK`), the category writers cap at that number, and the page's category view shows only those rows. The full model list (no category chosen) still shows every model. | Colton's request, 2026-12-02 | `tracker/validate.py` (RANK length is an error); `tracker/fetch_aa.py` and `tracker/add_model.py` cap on write; `registry.py` slices what the page receives |

## Not goals

- Benchmarking on Apple silicon by the maintainer: "Nothing here has been
  benchmarked on this hardware by us" — the page is a shortlist filter, and
  real-hardware measurements are the most wanted kind of contribution.
  [README.md:197-206]
- A build system, a runtime service or an install step: standard library
  only, no dependencies. [README.md:79-81]
- One file per record: that phase is retired; the conflict surface is
  entries in one file, not files. [AGENTS.md:38-44]
- Ranking a model on a benchmark that does not measure the category's job,
  or mixing scales (an Elo is not comparable with a percentage).
  [AGENTS.md:352-366, §5]

## Done means

*Proposed here; not stated in any source. Confirm or replace.*

A change is done when:

1. `python3 tracker/validate.py` prints "0 errors" (warnings allowed).
2. `python3 tracker/build.py` succeeds and `python3 tools/check_output.py`
   passes.
3. CI is green: `validate.yml` (the gate plus the browser smoke) and
   `deploy.yml` has published the page.
4. The diff touches only the record(s) intended: no whole-file reformat of
   `data/data.json`, no change under `docs/`.

## Not yet specified

- The exact set of use-case categories: the README and `data/data.json`
  state five chips; `tracker/fetch_aa.py` and AGENTS.md state nine
  AA-sourced categories. Which set is live on `main` is unresolved (R14).
- A Python version requirement: CI uses 3.12, and `tracker/nightly.py`
  states it runs on the macOS system Python (3.9); no single requirement is
  stated.
- Any performance target (page load, dataset size, poll latency).
- A size ceiling for `data/data.json` (it is stated to be 250 KB+, not
  capped).
