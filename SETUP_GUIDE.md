# Setup Guide

**For the agent:** you have been pointed at this template to create a real research project. Work through the steps below in order. Do not skip the verification step: an environment that imports cleanly can still fail on the first real workload.

Ask the user for the three things this guide cannot infer: the **project name** (directory and package name), a **one-sentence description of the topic**, and **which packages the project needs** (with any versions they care about). Then proceed without further questions unless something below fails.

---

## 1. Copy the template and initialize the repo

```bash
NEW=/path/to/<project_name>          # ask the user where
cp -r /path/to/research-workflow "$NEW"   # this template
cd "$NEW"
rm -rf .git                          # drop the template's history
git init                             # the user decides when to commit
```

Then fill in the placeholders:

- `[PROJECT TOPIC]` in `CLAUDE.md` and `README.md`: the one-sentence description.
- `[RESEARCHER]` in `CLAUDE.md`, `docs/STATE.md` and `.claude/skills/close/SKILL.md`: the user's name.
- `[PROJECT NAME]` and the summary in `README.md`.
- `name` and `description` in `pyproject.toml`.

Leave everything else alone. The reference examples under `docs/campaigns/`, `docs/decisions/nodes/`, `setup/` and the `c001_probe_layer_sweep` experiment folders are there to show the conventions; delete them once the project has real ones of its own.

---

## 2. Plan the environment before installing

### 2a. Inspect the machine

```bash
uv --version
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader   # skip if the project needs no GPU
nvidia-smi | head -3        # the driver's highest supported CUDA runtime
```

Note the GPU count, model and memory, and the driver's CUDA version. A package's CUDA build must not be newer than what the driver supports.

### 2b. Settle the dependency list

Open `pyproject.toml` with the user's package list beside it.

- Remove dependencies the project does not need, and add the ones it does.
- Keep what the template's own tooling uses: `pyyaml` (setup resolver and decision tracker), `pytest`, and `watchdog` (the decision-graph viewer). The example experiment's tests also need `numpy` and `scipy`, until the example is deleted.
- Set `requires-python` to the version the user wants.

### 2c. Find the fragile packages first

Most packages install without thought. The ones that break are those shipped as prebuilt binaries tied to an exact combination of Python version, CUDA version and the version of another package. For each such package the user needs:

1. Find a prebuilt wheel that matches the whole combination. If none exists, change a version until one does.
2. Pin it explicitly in `pyproject.toml` (an exact version, or a wheel URL under `[tool.uv.sources]`), so that a later `uv sync` cannot replace or remove it.
3. Never let it fall back to building from source without telling the user: such builds are slow and often fail, because `uv` builds in an isolated environment.

Any pin already in `[tool.uv.sources]` was written for one specific combination. Check it against the versions chosen here, and update or remove it.

---

## 3. Install

```bash
uv venv --python <version>
uv sync
```

Add anything missed later with `uv add <package>`, never with `pip`. Record the resolved versions of the main packages in the project `README.md`, so the next person does not have to re-derive them.

---

## 4. Verify with a real workload

Import checks are not sufficient: a mismatched binary can import fine and fail on first use. Run the smallest real task that exercises the project's core stack end to end.

- **Imports:** import every main dependency in one command and print its version.
- **GPU projects:** confirm the framework sees the cards, then run one small real computation on a GPU (for a model project, a forward pass through a small model) and check the output is finite. Prefer a small model already on disk; ask the user where local models live before downloading one.
- **Optional accelerated paths** (custom attention kernels, compiled extensions): exercise each one explicitly. These are the parts that fail silently.

If the workload fails with an undefined symbol or a kernel error, a binary does not match the rest of the environment. Go back to step 2c and fix the versions; do not work around it by switching the feature off, unless the hardware cannot support it.

---

## 5. Check the tooling works

```bash
bash scripts/decision-tracker/build.sh    # regenerates docs/decisions/index.md
uv run pytest -q                          # the example tests should pass
```

The decision-graph viewer is optional and only needed when the user wants to look at the graph:

```bash
bash scripts/decision-tracker/watch.sh    # tmux session, serves graph.html
```

Day to day, both you and the user read `docs/decisions/index.md` — the HTML is a convenience, not part of the loop.

---

## 6. Report back

Tell the user, briefly:

- the resolved versions of the main packages, and that the verification workload passed,
- the GPU inventory (count, model, memory), if any,
- every change made to `pyproject.toml`, and why.

Then read `CLAUDE.md` before doing any research work. It describes how this project runs: the discussion-first workflow, the campaign loop, the layout, the setup files and the compute conventions.

---

## What is in the template

```
MANUAL.md                       # how the project runs, for the researcher
CLAUDE.md                       # the same workflow as rules for agents
SETUP_GUIDE.md                  # this file; delete after setup
pyproject.toml                  # dependencies; edit in step 2
.gitignore                      # code + docs + small tables tracked; artifacts not
.claude/skills/                 # campaign, close
notes/                          # the researcher's own notes; touch only when asked
papers/                         # reference papers; read only when asked
data/                           # data shared by all experiments (git-ignored)
docs/STATE.md                   # live state, read first
docs/ideas/                     # free-form ideas
docs/campaigns/                 # YYYY-MM-DD-C0XX_slug/: README.md + worklogs/
docs/decisions/                 # decision graph: nodes/, index.md, README.md
setup/<kind>/<id>.yaml          # shared datasets, models, metrics
src/experiments/<campaign>/<name>/      # experiment code, README.md, tests/
src/utils/                      # shared helpers, incl. config.py (setup resolver)
src/decision-tracker/           # graph build script
scripts/experiments/<campaign>/<name>/  # script.sh + config.yaml
scripts/decision-tracker/       # build.sh, watch.sh
assets/experiments/<campaign>/<name>/   # outputs (heavy artifacts git-ignored)
```
