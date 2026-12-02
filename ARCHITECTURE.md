# Apple LLM Performance Tracker architecture

Where the code is and what each part owns. Why a choice was made is in
[DECISIONS.md](DECISIONS.md). The data lives in one file; everything else
is plumbing around it.

## Files

| Path | Owns |
|---|---|
| `data/data.json` | THE data: `models`, `engines`, `useCases`, `issues`, `prKeys`, `news`, and a `_meta` header (`schema_version` and a note). One entry per record. Plain JSON, no Python. |
| `tracker/registry.py` | Loads `data.json` and assembles it in the shape the renderer expects. The only file that knows the schema; loading is deliberately permissive so `validate.py` can report every problem at once. |
| `tracker/validate.py` | Enforces the schema (the rule set of AGENTS.md §9). CI runs this; errors block, warnings do not. |
| `tracker/render_status.py` | The HTML template and the page's prose. No per-model data; everything cluster-dependent is computed in the browser from the payload embedded per row and card. |
| `tracker/bands.py` | Fidelity thresholds and per-model quant caveats. |
| `tracker/build.py` | Renders `docs/index.html` (and the content-hashed social card) from `data/data.json`. Standard library only, no network. Its module docstring still names `tracker/engines.py` and `tracker/quants.py`; those files are not in the repo — leftovers from before the data was gathered into one file. The current input is `data.json` via `registry.py`. |
| `tracker/measure.py` | Re-measures one model's quant ladder from the Hugging Face API and writes only that model's `LADDER` key. |
| `tracker/fetch_aa.py` | Fetches Artificial Analysis' benchmarks (REST API, free tier, key in `AA_API_KEY`) and is the source of truth for the AA-sourced use-case categories it owns; categories it does not own are never touched. |
| `tracker/collect_news.py` | Gathers the daily community rollup (feeds, ranked signal) and writes one entry into the `news` section; the summary and the top-three pick are written by an agent or a person, not by the script. |
| `tracker/probe.py` | Re-polls the tracked issue states from the GitHub API; writes `watch-state.txt` to stdout and exits non-zero rather than emitting a truncated file. |
| `tracker/watch-state.txt` | Last polled state of every tracked issue. Updated by the refresh flow, not hand-edited. |
| `tracker/watch.sh` | The local twice-daily watch loop (the same loop `refresh.yml` runs in Actions). |
| `tracker/nightly.py` | The nightly driver: the mechanical steps (`refresh` = pull, measure --all, fetch_aa, gate, commit "chore: nightly refresh \<date\>", push) plus one-command agent actions (`brief`, `news-brief`, `entry`, `patch`, `ship`, `template`, `add-model`, `track-issue`, `decide`, `ack`, `publish-news`). Every mutating command takes `.cache/nightly/lock`, so two jobs can never be inside git at the same time. Standard library only; macOS system Python (3.9). |
| `tracker/add_model.py` | End-to-end model add/update: merge the entry, append the named category ranks, measure the ladder, run the full validate/build/check gate, then commit and push (`--direct` pushes to `main`). Calls `validate.py` and refuses to bypass it. |
| `tracker/make_redirect.py` | Emits forwarding stubs for the two older dreamingwell.com addresses (GitHub Pages cannot issue a 301). |
| `tools/check_output.py` | Sanity-checks the rendered page; CI runs this. |
| `tools/smoke.js` | Browser smoke test of the built page (Playwright, `npm run smoke`) — the only code CI cannot reach any other way. |
| `package.json` | Tooling only: the `smoke` script and the `playwright` devDependency. The site itself has no build step and no runtime dependencies. |
| `assets/` | Social card source and output. |
| `.github/workflows/validate.yml` | The gate on every push and PR: `compileall` plus an import smoke test, `validate.py`, `build.py`, `check_output.py`, the built page attached as an artifact (14-day retention), and a check that `docs/index.html` is not tracked; a separate job runs the Playwright smoke. |
| `.github/workflows/deploy.yml` | On push to `main`: build the page and publish it to GitHub Pages. The build needs no network. |
| `.github/workflows/refresh.yml` | Twice daily (`cron: '17 5,17 * * *'`): poll the GitHub API with `probe.py`, replace `tracker/watch-state.txt` (refusing a truncated poll of fewer than 50 lines), and commit "chore: refresh tracked issue states" as `github-actions[bot]` only when something moved, then push — which triggers the deploy. |
| `docs/` | GENERATED, gitignored — the built site. Never commit it. |
| `.cache/` | Gitignored local state of `nightly.py`: the lock, `ledger.json` (decisions on candidates, prose checks done), `watch-acked.txt`, and one directory per night of refresh logs and `refresh.json`. |
| `AGENTS.md` | The maintenance contract: record shapes, discovery and confirmation sources, how to add a model, the KV derivation, pitfalls, working alongside other agents, house style, the validation reference. |
| `README.md` | What the page is, the engines covered, how to build it, how the numbers are derived, and its limits. |
| `CONTRIBUTING.md` | The human contribution guide; points agents at AGENTS.md. |

## Data flow

```
        (maintainer's Mac, outside this repo)
nightly cron -> tracker/nightly.py (takes .cache/nightly/lock)
    refresh:      pull, measure --all, fetch_aa, gate,
                  commit "chore: nightly refresh <date>", push
    publish-news: check rollup, write it, gate,
                  commit "chore: news rollup <date>", push
        |
        v   (the gate = validate.py + build.py + check_output.py)
    data/data.json on main
        |
        +--> CI validate.yml  (gate + browser smoke; every push and PR)
        +--> CI deploy.yml    (build docs/index.html, publish Pages)
        +--> refresh.yml      (Actions, twice a day)
             probe.py -> tracker/watch-state.txt
             commit + push as github-actions[bot] when changed
             (re-triggers the deploy)
```

The page itself is static: `render_status.py` embeds the payload per row and
card, and the browser computes everything cluster-dependent from it, so
changing the picker never reloads the page.

## What writes to the repo automatically

- The nightly job (a cron on the maintainer's Mac; the crontab itself lives
  outside this repo) runs `tracker/nightly.py` and commits and pushes to
  `main` as Colton Kawamura: "chore: nightly refresh \<date\>" — mechanical,
  no LLM, data only (the 2026-11-24 one, commit 2808a0c, touched
  `data/data.json` alone) — and "chore: news rollup \<date\>" for the
  `news` section.
- `refresh.yml` (GitHub Actions) commits `tracker/watch-state.txt` as
  `github-actions[bot]` twice a day, only when the poll changed something.
- Nothing else commits. CI never writes to the repo; it builds and
  publishes the Pages site only.

## Rules the code keeps

- One entry per record: a change to one model touches one entry in
  `data/data.json` and nothing else (AGENTS.md:7).
- Append, don't reorder; keep the file's existing formatting (2-space
  indent, `null` not `None`, issue numbers as string keys); never reformat
  the file (AGENTS.md §7).
- IDs never change once published (AGENTS.md:507).
- Ladders are measured, never hand-written (AGENTS.md:512).
- The gate before any push: validate, build, check output — locally
  (AGENTS.md:22-32) and in CI (`validate.yml`).
- `docs/` is generated and gitignored; CI publishes it (AGENTS.md:509).
- Every use-case `RANK` holds at most its top 10 models (`registry.MAX_RANK`):
  the writers (`fetch_aa.py`, `add_model.py`) cap on write, `validate.py`
  errors on a longer list, and the page's category view renders only those
  rows; the full list (no category chosen) still shows every model.
- A schema change happens in `registry.py` and `validate.py` together, in a
  commit of its own, with the `_meta.schema_version` bump in the same commit
  (AGENTS.md:85, 174-176).

## Adding a feature

The conflict-surface table in AGENTS.md:77-85 says which file a task
touches:

| Task | Where |
|---|---|
| Add a model | one `models` entry plus one `RANK` line per category it belongs to (fast path: `tracker/add_model.py` or `nightly.py add-model`); the step-by-step is AGENTS.md §3 |
| Correct a figure or prose | that model's entry only |
| Add or update a tracked issue | the matching `issues` entry only (`nightly.py track-issue`) |
| Refresh the daily news rollup | the `news` section only (`tracker/collect_news.py` or `nightly.py publish-news`) |
| Add an engine | one `engines` entry, plus one cell in each model entry it can load |
| Change the UI | `tracker/render_status.py` only |
| Change the schema | `tracker/registry.py` and `tracker/validate.py`, in a commit of their own |

Afterward: run the gate (validate, build, check output), then commit and
push to `main` — `deploy.yml` publishes the page on the push.
