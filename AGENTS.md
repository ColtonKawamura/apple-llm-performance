# AGENTS.md

Instructions for AI agents maintaining this repository.

Read this before touching anything.

At the start of a session, read `AGENTS.md`, `SPEC.md` and
`ARCHITECTURE.md`, and consult `DECISIONS.md` when you need why a rule or a
figure has its value. Report which of them is missing; do not recreate one
from guesswork. Progress is not kept in this repo; it lives on the
maintainer's private task board.

## Where things are

| You need | Read |
|---|---|
| What the page does, how it is built and deployed | `README.md` |
| What the data must contain, with sources and checks | `SPEC.md` (a draft until the maintainer confirms it) |
| Which file owns what, how a change flows, what commits to `main` automatically | `ARCHITECTURE.md` |
| Why a rule or figure has its value, with sources | `DECISIONS.md` |
| The maintenance contract: record shapes, discovery sources, pitfalls | this file, sections 1-9 |
| The facts themselves | `data/data.json` — one entry per record |

---

**The one rule that matters most:** the whole page's input is a single file —
`data/data.json`. One file, every record. A model, an engine, a use case and an
issue tracker each own exactly one entry in it. If your change touches one
model, it should touch one entry in `data/data.json` and nothing else. If you
find yourself adding a new file under `data/` or editing two records in one
change, you have taken a wrong turn.

**Why one file:** it is the whole dataset, and it has to be. The page is
updated by agents on many different computers, and the workflow is: pull the
file, edit the entry you own, validate, push. One file means any machine needs
to fetch exactly one artefact, there is no question of which files belong
together, and `git` is the merge layer for everything that is not the same
record. It is also computer-agnostic: it is plain JSON with no Python, no
packages and no build step, so any editor on any OS can read and write it.

**Before you open a PR:**

```sh
python3 tracker/validate.py     # must print "0 errors"
python3 tracker/build.py        # must succeed
python3 tools/check_output.py   # checks the rendered page
```

That is exactly what CI runs, plus an import smoke test and a browser smoke
test. Warnings from `validate.py` do not block anything — they flag a record
that is merely thin.

---

## 1. Why the structure is what it is

The data went through three shapes. First a 1,900-line monolith. Then one file
per record, which fixed merge conflicts between *different* records — but left
the page's input scattered across 60 files, so an agent updating the page from
a second machine had to pull the whole repo and know which files went together.
Now the records are gathered back into one file, but each record still owns
exactly one entry in it, and the file is the only data the build reads:

```
data/
  data.json             THE data. Every record: models, engines, use cases,
                        issue trackers, the news rollups, prKeys, and a _meta
                        header. JSON, no Python, no dependencies.

tracker/
  registry.py           loads data.json and assembles it. The only file that knows
                        the schema.
  validate.py           enforces the schema. CI runs this.
  render_status.py      the HTML template and the page's prose. No per-model data.
  bands.py              fidelity thresholds and per-model quant caveats
  build.py              renders docs/index.html
  measure.py            re-measures one model's quant ladder from Hugging Face
  probe.py              re-polls tracked issue states from GitHub
  collect_news.py       gathers the daily community rollup into the `news` section
  fetch_aa.py           fetches Artificial Analysis' benchmarks and is the source
                        of truth for the nine AA-sourced use-case categories
  watch-state.txt       last polled state of every tracked issue
  watch.sh              local twice-daily watch loop

tools/
  check_output.py       sanity-checks the rendered page

.github/workflows/
  validate.yml          the gate: validate, import-smoke, build, check output
  deploy.yml            builds and publishes Pages on push to main
  refresh.yml           re-polls issue states twice daily and commits changes
```

The conflict-surface table is now about *entries*, not files:

| Task | Where you touch |
|---|---|
| Add a model | one entry in `data.json` `models`, and one line in one `useCases` `RANK` per category it belongs to |
| Correct a model's figure or prose | that model's entry only |
| Add or update a tracked issue | the matching `issues` entry only |
| Refresh the daily news rollup | the `news` section only, via `tracker/collect_news.py` (or one hand-written entry) |
| Add an engine | one entry in `data.json` `engines`, plus one cell in each model entry it can load |
| Change the UI | `tracker/render_status.py` only |
| Change the schema | `tracker/registry.py` **and** `tracker/validate.py`, in a commit of their own |

Two agents adding two different models touch two different entries. They can
still conflict in the same *file* — see section 7, which is now the important
part of concurrent work.

### The record shapes

Every record keeps the original attribute names, so a record reads the same
whether you met it as a Python file or as a JSON entry.

**`models`** — one entry per model:

```json
{
  "ID": "qwen38",
  "MODALITY": "text",
  "NAME": "Qwen3.8-27B",
  "ARCH": "Dense 27.8B · hybrid GDN (48 linear + 16 full-attn)",
  "LICENSE": "Apache-2.0",
  "CONTEXT": "262k (to 1M)",
  "HF": "Qwen/Qwen3.8-27B",
  "PARAMS_B": 27.8,
  "NOTE": "…",
  "SOURCES": [["Model card (all scores)", "https://huggingface.co/Qwen/Qwen3.8-27B"]],
  "SCORES": {"agentic": [["Terminal-Bench 2.1", "73.0"]], "coding": [["SWE-bench Pro", "61.7"]]},
  "BEST_ENGINE": "llamacpp",
  "QUANT_SOURCES": {"gguf": ["unsloth/Qwen3.8-27B-GGUF"], "mlx": ["mlx-community/Qwen3.8-27B-4bit"]},
  "LADDER": {"gguf": [{"label": "…", "repo": "…", "gb": 17.56, "kind": "quant", "bpw": 5.05}]},
  "KV": {"bytes_per_token": 65536, "max_context": 262144, "derivation": "…"},
  "ENGINES": {
    "llamacpp": {"status": "works", "label": "Runs", "note": "…", "issues": ["ggml-org/llama.cpp#27335"]}
  }
}
```

Notes: `ID` is lowercase alphanumeric and never changes once published — it is
the URL fragment. `SOURCES` and score rows are `[label, value]` pairs (JSON has
no tuples; the registry converts them back). `LADDER` and `QUANT_SOURCES` are
measured by `tracker/measure.py`, never hand-written. `KV` is
`null` for media models. `ENGINES` holds one cell per engine of matching
modality; `status` is `works` / `degraded` / `blocked` / `none`.

**`engines`** — one entry per engine: `ID`, `NAME`, `MODALITIES`, `FORMAT`,
`INTERFACE`, `API`, `LICENSE`, `REPO` (or `null`), `SITE`, `PROSE_ALIASES`,
`DISPLAY_ORDER`, `WHAT`, `API_DETAIL`, `RELEASE_FEED` (`null` if unpolled),
`CROSS_ISSUES`, `QUANT_FAMILY`.

**`useCases`** — one entry per "What for?" category: `ID`, `LABEL`,
`MODALITY`, `FIDELITY_GATE`, `AXIS`, `RANK` (each row `[model_id, metric,
value]`), `DISPLAY_ORDER`.

**`issues`** — one entry per upstream repository: `repo`
(`owner/name`), and `issues` keyed by issue number as a string (JSON object
keys are strings; the registry coerces them to ints):

```json
{"repo": "jundot/omlx",
 "issues": {"2137": {"severity": "medium", "headline": "…", "why": "…"}}}
```

**`prKeys`** — issue keys that are pull requests, so links go to `/pull/`.

**`news`** — the daily community rollup the page's News section renders.
A list of rollups, newest first; the renderer shows only the first one, and
`tracker/collect_news.py` keeps at most a week of history so a dated second
copy never reads as stale. Each rollup is one day:

```json
{"date": "2026-09-24",
 "top": [["story title", "one-paragraph summary", "https://…"], "…"],
 "newModels": [["model name", "what it is, what it costs", "https://…"], "…"]}
```

- `top` is the three most important Apple-silicon model stories of the day;
  it is always non-empty.
- `newModels` is the list of new language models for Apple silicon that
  shipped in the last day, each with a summary and a link; it may be an
  empty list on a quiet day, and the page then says so.
- Every row is `[title, summary, url]`. The summary is the point: a reader
  should learn what happened without opening the link. A bare title is not a
  summary, and `validate.py` refuses an empty one.

The rollup is curated, not derived — it is the one section an agent writes
with judgement, using the discovery sources in section 2. Refresh it with
`tracker/collect_news.py` (fetches the feeds, ranks the raw signal, and takes
the finished rollup from a JSON file) or hand one entry into the section. One
rollup per day; a second entry for the same date replaces the first.

**`_meta`** — `schema_version` and a note. Bump the version only in a commit
of its own together with the `registry.py`/`validate.py` change, and say in the
commit what moved.

### Editing the file from any machine

The file is large (250 KB+), so work on it the way you would any big JSON:

```sh
# read one record without opening the whole file
python3 - <<'EOF'
import json
d = json.load(open('data/data.json'))
print(json.dumps([m for m in d['models'] if m['ID'] == 'qwen38'], indent=2))
EOF

# or, if jq is installed
jq '.models[] | select(.ID == "qwen38")' data/data.json
```

Edit with any editor. Keep the file's existing formatting (2-space indent,
inserted entries appended at the end of their array) so a diff shows exactly
the record that moved. `validate.py` refuses a malformed file before it can
reach the build.

---

## 2. Finding new models

There are two different jobs here, and they want different sources. **Discovery**
is "what shipped that we don't have yet". **Confirmation** is "can anything on
this page actually load it". Discovery sources are noisy and must never be
trusted on their own; confirmation sources are authoritative.

### Discovery: sources that announce new models

Every URL below was checked live on 2026-08-27. All are pollable without a key
unless noted. Recheck rather than assume — feeds move.

**Poll these first. They are structured, and they are where a new model shows up
before anyone writes about it.**

| Source | Query | What it is good for |
|---|---|---|
| Hugging Face trending | `https://huggingface.co/api/models?sort=trendingScore&direction=-1&limit=50` | The single highest-signal feed. A brand-new flagship trends within hours, at three-digit download counts. |
| Hugging Face, newest by format | `.../api/models?filter=mlx&sort=createdAt&direction=-1&limit=50` (also `filter=gguf`) | New *quants*, which is the thing that decides whether a model is usable here. |
| mlx-community uploads | `.../api/models?author=mlx-community&sort=createdAt&direction=-1&limit=50` | Apple-silicon-specific. If it appears here, someone has already converted it. |
| Ollama, newest | `https://ollama.com/search?o=newest` | A curated catalogue with a short list — parse `/library/<name>` hrefs. Very low noise. |
| llama.cpp arch list | `https://api.github.com/repos/ggml-org/llama.cpp/commits?path=src/llama-arch.cpp` | An architecture gaining support, from the authoritative file. Also names the arch string. |
| mlx-lm model classes | `https://api.github.com/repos/ml-explore/mlx-lm/commits?path=mlx_lm/models` | Same, for MLX. Note mlx-lm's *releases* lag badly (v0.31.3 is from April), so commits are the signal, not tags. |
| llama.cpp model PRs | `https://api.github.com/search/issues?q=repo:ggml-org/llama.cpp+label:model+is:pr+is:merged&sort=created&order=desc` | Support landing, with the discussion attached. Filter on `label:model` — a bare "add support" text search is mostly CUDA and CI PRs. |

**Where the labs announce.** Use these for a model too new to have quants, and
for the licence and the benchmark table, which the HF card often abbreviates.

- Qwen — https://qwen.ai/blog and https://qwenlm.github.io/blog/
- DeepSeek — https://api-docs.deepseek.com/news/news
- Z.ai / Zhipu (GLM) — https://z.ai/blog/<model-slug>; the HF org
  https://huggingface.co/zai-org is the more reliable poll
- Moonshot (Kimi) — https://moonshotai.github.io/
- MiniMax — https://www.minimax.io/news
- Google / Gemma — https://blog.google/technology/google-deepmind/
- Mistral — https://mistral.ai/news
- NVIDIA (Nemotron) — https://developer.nvidia.com/blog/category/generative-ai/
- Allen AI (OLMo, Molmo) — https://allenai.org/blog

**Community and aggregators.** Human signal: fastest to notice a model is
*interesting*, and the only place that reports whether it actually works. Never
take a figure from here — follow it to the primary source.

- **r/LocalLLaMA** is the highest-value one, and posts flaired *New Model* are
  the feed. `https://www.reddit.com/r/LocalLLaMA/new/.rss` works but rate-limits
  hard (HTTP 429 on a second request); back off, and do not build a tight poll
  on it.
- **Artificial Analysis** — https://artificialanalysis.ai/models — independent
  re-runs, so a cross-check on a lab's own claimed numbers.
- **LMArena** — https://lmarena.ai/leaderboard — Elo, which is not comparable
  with any benchmark on this page. Useful for noticing a model, useless for
  ranking one here.
- **Simon Willison** — https://simonwillison.net/tags/llm-release/ — annotated,
  and reliably flags when a release is less than it claims.
- **Hugging Face daily papers** — `https://huggingface.co/api/daily_papers` —
  early warning for an architecture, weeks before weights.

### When a tracked status changes, update the page in the same pass

`refresh.yml` polls every tracked issue twice a day and commits
`tracker/watch-state.txt`. The page turns that into an open/closed pill
automatically — but **the pill is not the update**. The prose around it still
asserts whatever was true when it was written, and a status of `blocked` or
`degraded` still reflects the old world.

So when you see a state change, act on it. Do not report it and wait to be
asked. A change that has been detected and not applied is worse than not polling
at all, because the page now carries a defect the maintainer knows is stale.

Work it through in this order:

1. **Read how it closed, not just that it closed.** `state_reason: completed` is
   a fix; `not_planned` is a won't-fix and changes nothing about the defect. Use
   the timeline API to find the PR or commit that closed it —
   `/issues/<n>/timeline` — and cite that in the `why`.
2. **Check the fix shipped, not just landed.** Merged to master is not in a
   release. If a packaged build still fails, the status is `degraded` with a
   "Master only" style label, not `works`.
3. **Do not upgrade a status on the strength of a closed issue alone.** If the
   defect was a performance figure, closing the issue does not produce a new
   figure. Say the old number is historical and the new one is unmeasured; do not
   invent one, and do not quietly leave the old one looking current.
4. **Follow every place the claim appears.** The engine cell's `status` and
   `label`, its `note`, the model-level `NOTE` if it repeats the point, any
   use-case `AXIS` that explained an exclusion, and the worked examples in
   `render_status.py`.
5. **Amend issue lists, never replace them.** A cell citing seven issues that
   you rewrite down to two silently drops five. `validate.py` warns about issues
   left cited nowhere — that warning is usually this mistake.
6. **A closed issue is often still worth citing.** It dates the fix, which is
   what a reader needs in order to know which build to get.

Then validate, build, commit and deploy.

Watch for one trap: a cross-reference in a timeline names an issue number
without its repository. `ml-explore/mlx-lm#1662` cross-references a
`#2042` that lives in `Blaizzy/mlx-vlm`, which is not an engine on this page.
Always resolve `source.issue.repository.full_name` before believing a
cross-reference is relevant.

### Confirmation: can anything here load it?

Discovery tells you a model exists. These say whether it belongs on the page,
and they overrule any announcement:

- llama.cpp: `src/llama-arch.cpp` — grep for the architecture name
- mlx-lm: the `mlx_lm/models/` directory listing — a missing `<model_type>.py`
  means mlx-lm cannot load it, whatever the quant's card claims
- vLLM Metal: `docs/supported_models.md`
- mflux, MLX-Audio, MLX-Video, DiffusionKit: the model tables in their READMEs
- Ollama: `https://ollama.com/library/<name>` 404s if absent

To go the other way — you have a name and want its quants — search by format:

```sh
curl -s "https://huggingface.co/api/models?search=<name>&filter=mlx&sort=downloads&direction=-1&limit=10"
curl -s "https://huggingface.co/api/models?search=<name>&filter=gguf&sort=downloads&direction=-1&limit=10"
```

`mlx-community/` and `ggml-org/` are first-party-ish. `unsloth/`, `bartowski/`
and `lmstudio-community/` are the serious third-party packagers. Those repo names
go straight into `QUANT_SOURCES`.

Match on `config.json`'s `model_type`, not from the model card prose. As of
2026-08-27 `deepseek_v4`, `glm5_next`, `qwen4exp` and `minimax_m3` all have **no**
mlx-lm model class, while `mlx-community` publishes quants for several of them.

**Upstream feature requests** are the fourth state: not supported, but wanted.
Those are worth a row with a `blocked` cell and the issue cited.

A model earns a place if open weights have shipped **and** at least one engine on
this page can plausibly load it. A model with weights and no runtime still earns a
place if the gap is interesting — say so in the note and cite the tracking issue.

### Classifying it

**Modality** decides which engines it can pair with and which categories it can
appear in. One of `text`, `image`, `video`, `audio`.

**`PARAMS_B`** is total parameters in billions, not active. Beware: published
counts sometimes exclude part of the checkpoint. Qwen3.8-Flash-Next is stated as
125B but ships 180B on disk because of a 51B n-gram embedding table. Use what has
to be resident, because that is what bits-per-weight is divided by.

**Architecture** comes from `config.json`'s `model_type`, not from the model card
prose. This is how you avoid the trap in section 5.

### Getting benchmark scores

Prefer, in order: the model card's own table → the lab's blog or technical report
→ an aggregator such as Artificial Analysis → a reputable secondary writeup. Every
score needs a link in `SOURCES`.

Record the benchmark **name exactly**, including its version. `Terminal-Bench
2.0` and `Terminal-Bench 2.1` are different tests and the page refuses to rank
across them. If a card reports a range or several harnesses, take the one the
card leads with and say which in the note.

**Do not convert between benchmarks.** If a model reports SWE-bench Pro and the
category is ordered on SWE-bench Verified, record Pro. The page handles the
mismatch: it draws a bar only when two figures share a scale, and marks a row
with a dagger when they do not.

**If no benchmark exists, say so.** Image, video and audio models mostly have no
comparable published numbers. Leave `SCORES` empty and let the category's `AXIS`
explain that its ordering is editorial. An invented number is worse than none.

---

## 3. Adding a model, step by step

1. **Add a new entry to `models` in `data/data.json`.** The `ID` is lowercase
   alphanumeric and never changes once published — it is the URL fragment
   (`#qwen38`) and people share those links. Copy the closest existing entry as
   your template (append the new entry at the end of the array, keep 2-space
   indentation).
2. **Fill the identity fields.** `NAME`, `ARCH`, `LICENSE`, `CONTEXT`, `HF`,
   `PARAMS_B`, `MODALITY`, `NOTE`, `SOURCES`. For a non-text model use
   `CONTEXT_LABEL` to relabel that spec — `Output`, `Coverage`, `Behaviour` — as
   "Context" is meaningless for a diffusion model.
3. **Write one `ENGINES` cell per engine that could load it.** Only engines whose
   modality matches; the validator enforces this. Each cell needs a `status`
   (`works` / `degraded` / `blocked` / `none`), a short `label` for the tab, a
   `note` explaining the status, and `issues` citing anything relevant.
4. **Set `BEST_ENGINE`** to the engine the card should open on. It must have a
   cell and must not be `none`.
5. **List `QUANT_SOURCES`**, then measure them:
   ```sh
   python3 tracker/measure.py --model <id>
   ```
   That writes `LADDER` into the model's entry and touches nothing else in the
   file. Never hand-write a ladder.
6. **Fill `KV`.** For text models, count only layers whose cache grows with
   context — see section 4. For everything else, all three fields are `null`/`""`.
7. **Add it to the categories it has numbers for**, one line in each
   `useCases` entry's `RANK` list. Leave it out of categories where it
   publishes nothing; the page dims those rows rather than guessing.
8. **Validate and build.**

---

## 4. Deriving the KV figure

`bytes_per_token` is the fp16 KV cost of one token. Count **only layers whose
cache grows with context**:

- **Grouped-query attention:** `layers × kv_heads × head_dim × 2 × 2`
  (the `× 2`s are K-and-V, then fp16 bytes).
- **Latent attention** (MLA and the DSA variants): `layers × (kv_lora_rank +
  qk_rope_head_dim) × 2`. One compressed vector per layer, not separate K and V —
  which is why these models are so much cheaper per token.
- **Sliding-window layers** are bounded by the window, so they do not scale with
  context. Exclude them.
- **Linear / Mamba / KDA / Gated-DeltaNet layers** hold a fixed recurrent state.
  Exclude them.

Read `layer_types` or `full_attention_interval` in `config.json` to find how many
layers are actually full attention. Qwen3.8-27B has 64 layers but only 16 are
full attention, so its figure is `16 × 4 × 256 × 2 × 2 = 65,536` bytes — exactly
64 KiB/token. Getting this wrong by counting all 64 layers would overstate it
fourfold.

Put the reasoning in `derivation`. It is rendered on the page, and it is how the
next agent checks your arithmetic.

---

## 5. Pitfalls — every one of these has already happened here

**A published quant does not mean anything can load it.** `mlx-community` ships
`DeepSeek-V4-Flash-4bit` whose card says `pip install mlx-lm`, but mlx-lm has no
`deepseek_v4` model class. Always check the engine's architecture table or model
directory, and check `config.json`'s `model_type` — not the card prose.

**A quant's name is not its bits per weight.** GLM-5.2's `UD-IQ1_S` is really
2.33 bpw, because the non-expert tensors are carried at higher precision. This is
why ladders are measured, never estimated.

**Bits per weight is meaningless for media checkpoints.** They bundle a
transformer with text encoders and a VAE. Dividing repo bytes by the
transformer's parameter count gave LTX-2 a figure of *65 bits per weight*. Media
rungs use `kind="native"`, carry no `bpw`, and get no fidelity band.

**Do not rank across benchmarks.** See section 2. The page's central argument is
that you cannot, and a bar comparing a GDPval Elo of 1554 to a percentage would
undermine everything else on it.

**Do not rank a model on a benchmark that does not measure the job.** Nemotron
3.5 Lightning was once ranked for *agentic* work on MMLU Pro, a general-knowledge
test. That handed a model with no published agentic score a 94% agentic bar.

**Framework overhead is modality-dependent.** ~10 GB for an LLM server holding a
paged KV pool; ~1.5 GB for an image or audio runtime. A flat 10 GB made a 310 MB
TTS model report "10 GB resident".

**Only list issues that apply on Apple silicon.** Upstream trackers are dominated
by CUDA, ROCm and Vulkan reports. Including them makes the lists useless.

This is the rule this repo has broken worst. Every one of the four llama.cpp
issues once cited against DeepSeek V4 Flash was a CUDA report from a Windows or
Linux box with an RTX card, and together they were the stated reason to prefer a
different engine on a Mac. A reader on Reddit spotted it before we did.

So check, mechanically, every time. llama.cpp's issue template has `### GGML
backends`, `### Operating systems` and `### Hardware` fields — read all three
from the issue body before citing it:

```sh
gh api repos/ggml-org/llama.cpp/issues/<n> --jq .body | head -20
```

Of 25 open DeepSeek V4 Flash issues on llama.cpp, exactly one was on Metal. The
volume of an upstream tracker tells you nothing about Apple silicon, and a long
issue list is not evidence — it is usually a filtering failure.

**Verify an issue is what you think it is.** `jundot/omlx#2137` was cited here as
a custom-kernel warning. It is actually a closed GLM-5.2 prefill regression. Read
the issue.

**Engine names in prose are auto-linked — don't hand-link them.** Every engine
carries a `SITE` and a `PROSE_ALIASES` list, and the renderer links the first
mention of each engine in each block of prose to that site. Writing your own
`[mlx-lm](https://…)` is not wrong (a hand-written link always wins) but it is
redundant, and it will go stale when the engine moves. Just write the name.

Two consequences worth knowing. An alias is matched only as a whole token, so
`ds4-server` and `mlx-lm.server` are deliberately left alone — they are binaries,
not the project. And bare **`vLLM` is not an alias for vLLM Metal**: in these
notes it means upstream vLLM, and aliasing it would link six correct references
to the wrong project. If you add an engine whose short name is ambiguous like
that, leave it out of `PROSE_ALIASES` and write the full name in the prose.

**Prose goes stale against a ladder that re-measures itself.** `LADDER` is
regenerated from Hugging Face; the notes beside it are hand-written and stay
frozen. Two contradictions sat on the page for months: `gemma4` claimed no 4-bit
MLX quant of the 31B existed while its own ladder listed two, and `v4pro` claimed
nobody had published a PRO conversion while listing a 4-bit at 837 GB. Both were
true when written.

So whenever you touch a model, read its notes against its ladder and its issue
states, not just against the thing you came to change. This is not lintable — a
regex cannot tell "no `deepseek_v4` model class" from "no 4-bit quant", and one
that tries produces a dozen false positives for every real hit. It is a habit,
and it is the reason the maintenance procedure above says to follow a claim
through every place it appears.

**Never change a model's `ID`.** It is the deep-link fragment.

**Do not commit `docs/`.** It is generated and gitignored. CI builds and deploys
it; committing it would conflict on every parallel PR.

**Do not hand-edit `LADDER`.** Run `tracker/measure.py`.

**Do not reformat `data/data.json`.** If your diff shows a hundred lines moving
that you did not touch, you re-indented the file or sorted keys. Revert the
noise and keep only the record you meant to change; a whole-file reformat turns a
one-record diff into a conflict for everyone else, and it hides the change
itself from review.

**Escaping traps in `render_status.py`.** The HTML lives in a `str.format`
template, so every literal `{` or `}` in CSS or JS must be doubled. And never
write `\"` inside it — the escape is consumed twice, once by the Python string
and once by the template, and it silently emits broken JS. Use single-quoted JS
strings instead. A CSS `content: "\2212"` was parsed by Python as an *octal*
escape and shipped a control character to the page; the build now refuses to emit
any C0/C1 character.

---

## 6. How the UI is laid out

One page, two views, routed by the URL fragment.

**List view** (no fragment): header, the CPU/memory/units picker, then "Models at
a glance" — one row per model, filtered to the selected category's modality. Each
row shows a bar behind the name scaled against the category leader, a status
pill, the engine that wins for the current cluster, the chosen build's size, and
the memory left over.

**Detail view** (`#<model-id>`): the picker, a Back control, then one model card,
then the reference panels. A second Back control sits below the card and scrolls
to the picker.

**A model card** is a head — name, verdict, architecture/licence/output, the
best-fit line, the note, sources, and collapsed benchmark scores — above a
vertical rail of engine tabs. Each engine pane shows that engine's interface,
format, API and licence; the build chosen for the current cluster; what it costs
resident and what is left; a fidelity warning when the build is below full
precision; a table of concurrent contexts (text models only); the engine-specific
note; and the tracked issues.

**Blocked engines show only the reason and the issues** — no build, no size, no
fidelity band, no context table. Quoting memory arithmetic for something that
cannot load is noise.

Everything cluster-dependent is computed in the browser from the payload embedded
in each row and card, so changing the picker never reloads the page. The fragment
is the view state, which makes deep links, the browser Back button and the
on-page controls one mechanism.

---

## 7. Working alongside other agents

The data is one file now, so the discipline has moved from "different files" to
"one entry at a time, small diffs, rebase early".

- **Pull before you edit, rebase before you push.** Two agents on two machines
  both editing `data/data.json` will collide at the same byte range. `git pull
  --rebase` and push a clean, current branch; a rebase of two disjoint entries is
  a mechanical conflict where you keep both hunks. If the conflict is inside one
  record, the two changes disagreed about the same fact — read both versions and
  resolve it, do not take either side blindly.
- **One PR, one record.** A model addition and a UI change do not belong
  together; they touch different parts of the system for different reasons and a
  reviewer needs to judge them separately.
- **Append, don't reorder.** New entries go at the end of their array. Reordering
  existing entries or keys rewrites the file's diff for no reason. (Display order
  comes from `DISPLAY_ORDER`, not array position, so appending is always safe.)
- **Keep the formatting.** 2-space indent, entries as written, `null` not
  `None`, issue numbers as string keys. `validate.py` does not care, but a
  reformatted file makes every other agent's diff harder to review.
- **Do not regenerate what you did not change.** `tracker/measure.py --model
  <id>` touches one entry. Running it over everything rewrites 32 ladders and
  buries your change.
- **If two categories disagree about a model, that is fine.** A model can lead
  coding and be absent from terminal work. Do not "fix" it by adding it
  everywhere.
- **State uncertainty in the data.** `status: "degraded"` with a note saying what
  is unverified is a better contribution than a confident `works` you cannot
  support.

---

## 8. House style for the prose

The notes are the reason to read this page rather than a spec sheet.

- Say what breaks and what it costs, not that something is "problematic".
- Prefer the number to the adjective.
- Where a claim rests on someone else's measurement, say whose.
- Where something is unverified, say so.
- Write for someone deciding how to spend money on hardware.
- No marketing language, and no hedging that carries no information.

---

## 9. Validation reference

`tracker/validate.py` enforces, and CI fails on, all of the following — all of it
checked against `data/data.json`:

- `_meta.schema_version` is one this checkout understands
- model, engine and use-case `ID`s are lowercase alphanumeric and unique
- modalities are known, and a model only has cells for engines that share its modality
- statuses are `works` / `degraded` / `blocked` / `none`
- every cell has a label and a note
- every cited issue key exists in the `issues` section and is well-formed
- `BEST_ENGINE` exists in `ENGINES` and is not `none`
- `PARAMS_B` is present and non-zero
- `SOURCES` is non-empty and every entry is `[label, url]`
- ladders are ordered largest-first, `quant` rungs carry a believable `bpw`
  (0.5–20), `pruned` and `native` rungs carry none
- `KV` has exactly the three expected keys; only text models declare a per-token
  cost; a declared cost has a derivation and a max context
- `DISPLAY_ORDER` is present and unique for engines and use cases
- every engine has a `SITE` URL and a non-empty `PROSE_ALIASES`, and no two
  engines claim the same alias — an ambiguous name would link to the wrong engine
- use-case ranks cite known models of the matching modality, with no duplicates
- issue severities are `critical` / `high` / `medium` / `low`, issue numbers are
  positive, and every issue has a stated consequence
- `prKeys` only lists keys that exist
- the `news` rollups carry a `date` of `YYYY-MM-DD` (one per day, newest
  first), a non-empty `top` list, and `[title, summary, url]` rows with a
  non-empty summary and an http(s) url in `top` and `newModels`
- `tracker/watch-state.txt` still covers the tracked issues

Warnings, which do not fail the build: a very short note, a missing ladder for a
family an in-scope engine loads, an issue tracked but cited nowhere, a modality
with no models or no category, and an alias that is neither the engine's own name
nor used in any note (which means it will never link, and is usually a typo).
