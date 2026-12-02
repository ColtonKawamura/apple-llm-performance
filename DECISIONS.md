# Decision log

Seeded 2026-11-29 from repo history; draft until the maintainer confirms.
Sources: AGENTS.md, README.md, CONTRIBUTING.md, the CI workflows, the
tracker script docstrings, and git commit messages (with hashes). "reason
not recorded" means the repo states the choice but not why.

## Data shape

1. **The whole dataset is one file, `data/data.json`, with one entry per
   record.**
   - Why: "it is the whole dataset, and it has to be. The page is updated
     by agents on many different computers... One file means any machine
     needs to fetch exactly one artefact, there is no question of which
     files belong together, and `git` is the merge layer... It is also
     computer-agnostic: it is plain JSON with no Python, no packages and no
     build step."
   - Source: `AGENTS.md:14-20`. The data went through three shapes before
     this: a 1,900-line monolith, then one file per record, then the
     records gathered back into one file (`AGENTS.md:38-44`).
2. **A schema change happens in `registry.py` and `validate.py` together,
   in a commit of its own, with the `_meta.schema_version` bump in that
   commit saying what moved.**
   - Why: "a schema change happens here and in tracker/validate.py rather
     than scattered through the renderer."
   - Source: `tracker/registry.py` (docstring); `AGENTS.md:85, 174-176`.

## Build and deploy

3. **The site is built and deployed from `main` by CI; the generated
   `docs/` is never committed.**
   - Why: "a merged PR is a deployment and nobody has to resolve conflicts
     in a 780 KB generated HTML file"; "Do not commit `docs/`... committing
     it would conflict on every parallel PR."
   - Source: `README.md:91-94`; `AGENTS.md:509-510`; `.gitignore`;
     `.github/workflows/deploy.yml`.
4. **The build is offline and standard-library-only, with no install step.**
   - Why: "No install step, no network access - the build is reproducible
     offline from what is committed."
   - Source: `tracker/build.py` (docstring); `README.md:79-81`.
5. **The gate before any push is validate, build, check output; CI adds an
   import smoke test and a browser smoke test. Warnings do not block.**
   - Why: "That is exactly what CI runs, plus an import smoke test and a
     browser smoke test. Warnings from `validate.py` do not block anything
     — they flag a record that is merely thin."
   - Source: `AGENTS.md:22-32`; `.github/workflows/validate.yml`.
6. **Issue states are re-polled twice a day, committed only when changed,
   and never overwritten with a truncated poll.**
   - Why: "Commits only when something actually changed, so the history
     stays meaningful rather than filling up with identical snapshots"; the
     fewer-than-50-lines guard exists "to never overwrite good data with a
     truncated poll."
   - Source: `.github/workflows/refresh.yml` (comment and guard);
     `README.md:96-104`.
7. **The refresh commits run as `github-actions[bot]`, not as a human
   identity.**
   - Why: reason not recorded (the workflow sets that identity explicitly).
   - Source: `.github/workflows/refresh.yml` (`git config user.name
     "github-actions[bot]"`).

## The nightly job

8. **The nightly job is split so the mechanical steps run as a script and
   only the judgement goes to a (small) model.**
   - Why: "On a 27B local model that was 70-90 turns and up to six hours,
     nearly all of it spent re-reading a context that grew with every tool
     call... Almost every step is mechanical, so this script does them and
     leaves the agent a short, bounded work list with one command per
     action."
   - Source: `tracker/nightly.py` (module docstring); subcommands added by
     commits 9a32eff ("nightly.py: add template and track-issue"), c2d638a
     (news-brief pre-filter), 3f82fb2 (`entry --fields` key prefixes).
9. **The nightly commits land on `main` directly as the maintainer, as
   "chore: nightly refresh \<date\>" and "chore: news rollup \<date\>".**
   - Why: reason not recorded beyond the commit subjects and the script's
     stated flow (refresh = "pull, measure --all, fetch_aa, gate, commit
     ..., push").
   - Source: `tracker/nightly.py` (docstring); commits 2808a0c, 185ce2e
     (both touched `data/data.json` alone).
10. **Two jobs can never be inside git at once: every mutating nightly
    command takes `.cache/nightly/lock`.**
    - Why: reason not recorded beyond "so two jobs can never be inside git
      at the same time."
    - Source: `tracker/nightly.py` (docstring).

## Sourcing and figures

11. **The model list and the use-case rankings come from Artificial
    Analysis.**
    - Why: "The model list is Artificial Analysis' open-weights leaderboard,
      so the 'What for?' chips rank on its published Intelligence Index,
      cost per task, time per task, latency and context window."
    - Source: `README.md:20-25`; commits 9ad24db ("Switch to AA
      open-weights leaderboard data"), fc7f4c8 ("refactor: rewrite
      fetch_aa.py to use AA REST API (free tier) (#15)"), b97c448 ("Fix the
      page after the AA switch").
12. **Quant ladders are measured from Hugging Face, never estimated or
    hand-written.**
    - Why: "This is why ladders are measured, never estimated." (A quant's
      name is not its bits per weight: GLM-5.2's `UD-IQ1_S` is really
      2.33 bpw.)
    - Source: `AGENTS.md:435-437, 512`; `README.md:170-173`.
13. **No ranking across benchmarks: one test per category, one scale, so
    every bar is directly comparable; a bar that could not share a scale is
    marked with a dagger.**
    - Why: "The page's central argument is that you cannot, and a bar
      comparing a GDPval Elo of 1554 to a percentage would undermine
      everything else on it."
    - Source: `AGENTS.md:444-446`; `README.md:187-190`; `tracker/fetch_aa.py`
      (docstring: "the page's own rule against ranking across suites").
14. **Every figure is cited or marked an estimate; invented numbers are
    forbidden and unverified things say so.**
    - Why: "Don't invent a benchmark score, a file size or an issue number.
      If it can't be linked, leave it out and say it's unverified."
    - Source: `README.md:39-41`; `AGENTS.md:597-605` (§8: "Where something
      is unverified, say so.").
15. **Only Apple-silicon-relevant issues are cited; the backend,
    operating-system and hardware fields are read before citing an upstream
    issue.**
    - Why: "This is the rule this repo has broken worst. Every one of the
      four llama.cpp issues once cited against DeepSeek V4 Flash was a CUDA
      report from a Windows or Linux box with an RTX card... The volume of
      an upstream tracker tells you nothing about Apple silicon, and a long
      issue list is not evidence — it is usually a filtering failure."
    - Source: `AGENTS.md:456-474`.
16. **The News rollup is curated, one per day, newest first, with at most a
    week of history kept.**
    - Why: "the renderer shows only the first one, and
      `tracker/collect_news.py` keeps at most a week of history so a dated
      second copy never reads as stale"; "The rollup is curated, not
      derived — it is the one section an agent writes with judgement."
    - Source: `AGENTS.md:148-172`.
17. **Model IDs never change once published.**
    - Why: "It is the deep-link fragment" — people share the `#id` links.
    - Source: `AGENTS.md:121-122, 507`.

## Lineage

18. **This repo is a fork of dreamingwell/apple-llm-performance, kept in
    sync with upstream and slowly diverging; the canonical home is the
    Pages site, and the two older addresses serve forwarding stubs.**
    - Why: "It is no longer published from the original author's GitHub
      Pages: the canonical home is the Pages site above." The stubs exist
      because "Two older addresses on dreamingwell.com still receive traffic
      and always will" and "GitHub Pages cannot issue a 301."
    - Source: `README.md:8-13`; `tracker/make_redirect.py` (docstring).

19. **Every use-case category keeps at most its top 10 models.**
    - Why: Colton's request (2026-12-02): the website and its refresh should
      keep at most the top 10 models per category. The AA imports had left
      Context Window with 169 ranked rows and Latency with 75, so a category
      view was a 180-row wall and every writer could grow it again. The cap
      makes each category a readable top-ten list and bounds the file.
    - Rejected: keeping every row and slicing only in the renderer. The data
      would still grow without bound, every consumer would need its own
      slice, and a cron writer would keep re-adding rows that never show.
    - Source: Colton's message, 2026-12-02; enforced by `registry.MAX_RANK`,
      `tracker/validate.py`, `tracker/fetch_aa.py`, `tracker/add_model.py`.
