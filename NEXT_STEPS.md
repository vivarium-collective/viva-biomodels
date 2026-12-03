# Next steps for biomodels

This workspace IS the model. You build it incrementally through phases.
Most work happens in the **dashboard** — five tabs, each with the
buttons you need. Skills (Claude Code) are the alternative for
code-writing tasks.

```
bash scripts/serve.sh   # opens browser at http://localhost:<port>
```

## 0 — One-time setup

- [ ] Create the venv: `uv venv .venv`
- [ ] Activate it: `source .venv/bin/activate`
- [ ] Install workspace deps: `uv pip install -e ".[dev]"`
- [ ] Lint: `python3 scripts/lint-workspace.py` should print `workspace lint: OK`
- [ ] Commit + (eventually) push: `git init && git add -A && git commit -m "feat: workspace bootstrap"`

## The 5 dashboard tabs

| Tab | What it's for | Key buttons |
|---|---|---|
| **Workspace inputs** | External resources you bring in | + Import · + Dataset · + Reference (PDF) · + Expert doc · **Install** (per import) |
| **Simulation Setup** | What to track + how to run | + Add observable · + Add simulation |
| **Visualizations** | How to render trajectories | + Add visualization (Plotly chart configs) |
| **Registry** | Live `build_core()` introspection | Refresh registry — shows discoverable processes + types |
| **Build Model** | Iterative phases of model development | + Add phase · Start phase · Evaluate gate (per phase) |

A persistent **Branch timeline** below the tabs shows every stage branch
the dashboard has produced. Each row has Copy gh / Copy git merge / Show diff
buttons to land the change.

## 1 — Workspace inputs (any time)

Inputs aren't a sequential stage — load them whenever they're useful.

- **Imports** — external `pbg-*` packages. Register via `+ Import`, then
  click **Install** to `pip install -e <path>` into the workspace venv.
  Once installed, `allocate_core()` auto-discovers their processes via
  [bigraph-schema's discovery convention][discovery]. They appear in the
  Registry tab.
- **Datasets** — experimental data the model validates against. Drag-drop a file.
- **References** — paper PDFs. Drop the file; pypdf extracts metadata; bibtex auto-generates.
- **Expert docs** — lab notes, curated reviews, working drafts. Drag-drop a PDF.

Each `+ Add` lands on a `stage/*` branch you can merge from the Branch timeline.

## 2 — Simulation Setup

- **Observables** — paths in the composite document you'll track
  (e.g. `chromosome.DnaA_count`).
- **Simulations** — run configs: name, t_start, t_end, initial_state,
  parameter_overrides, emitter_config, optionally scoped to specific phases
  and to specific Processes from the Registry.

## 3 — Visualizations

Configs for charts that render observable trajectories. Each visualization
can scope to specific phases and/or a specific simulation.

## 4 — Registry

Live snapshot of `build_core()` — every Process and Type currently
discoverable. After installing an import, click **Refresh registry** to
see new processes appear. Empty registry usually means the venv isn't
set up or the import isn't pip-installed.

## 5 — Build Model (the phases)

Each phase is a small unit of model development:

- An **objective** + a **Phase Gate** (acceptance criteria)
- A cited **source artifact** (expert doc / dataset / reference)
- New mechanisms wired into the composite (processes, wires, store paths)
- **Acceptance tests** that exercise the new mechanism
- A landed **PR** when the gate passes

Click `+ Add phase` to create one. Each phase has its own panel below
the tracker — clicking a pill scrolls to it. Action buttons:

- **Start phase** (planned → in_progress) — branches and scaffolds
- **Evaluate gate** (in_progress → complete or back to in_progress)

If you're using Claude Code, `/pbg-phase <n>` walks the phase iteratively:
opens the phase panel, drives the implementation, runs the gate.

### Running on compose-api (`compose-image.yml`)

`.github/workflows/compose-image.yml` builds `docker/compose.Dockerfile`: `viva_biomodels` and the runtime
dependencies in `pyproject.toml`, with compose-api's runner (`docker/runner.py`) as the entrypoint and no dashboard.
It runs only when dispatched (vivarium-workbench's **Commit and build**, proposed and not released yet, dispatches it on
the branch you are on; **Run workflow** on the workflow's Actions page does the same) or when a pull request changes
`docker/`. A dispatched run checks the image the way compose-api uses it
(`docker/check-compose-image.sh`), pushes `ghcr.io/<owner>/<repo>-compose:sha-<commit>`, and attests its build
provenance. Once compose-api has user versions (proposed, not in a release yet) and its environment for this
workspace declares this repository's user builds, that attestation is what lets compose-api accept the image as a
version that only you run, without waiting for an administrator.

- **The package must be public.** compose-api pulls images without signing in; a dispatched run fails its last step
  while the package is private. A package first pushed from a public repository's workflow takes the repository's
  visibility; otherwise make it public once, on the package's page (Package settings, Change visibility).
- **Every import a process module makes must be in `dependencies`.** The image installs only those (not the `dev`,
  `dashboard` or `cli` extras); `check-compose-image.sh` warns about a module the image cannot import.
- **With a committed `uv.lock`, the image installs exactly it.** After a change to `pyproject.toml` (installing a
  module from the Catalog is one), run `uv lock` and commit `uv.lock`; until then the build stops at its `uv sync`, as
  this workspace's CI does. Without a `uv.lock`, the build resolves `pyproject.toml` when it runs, so two builds of
  one commit can install different versions.
- **`vivarium-workbench` stays out of `dependencies`.** The image holds the package, not the dashboard (the
  `dashboard` extra has it); `check-compose-image.sh` stops a build whose image has it.
- **compose-api builds its core without `build_core()`.** Its runner uses process-bigraph's discovery of the installed
  packages (`allocate_core()`). A type a Catalog module registers only in its own `build_core`, which this workspace's
  `build_core()` chains, is missing there, and a composite that uses it fails on compose-api. The same goes for a
  Catalog module's processes when its distribution does not depend on `bigraph-schema`. `check-compose-image.sh`
  warns about each one; the fix is in that module.
- **Give processes their own names.** A class named like one of process-bigraph's (for example `Grow`) is replaced by
  process-bigraph's in `build_core()`, and a run would use that one.
- **Updating compose-api's runner:** copy `compose_api/environments/runner.py` at a newer compose-api release tag into
  `docker/runner.py` and update the tag and sha256 in `docker/runner.source`; the workflow checks the two agree.

## Two paths to the same workspace

- **Browser dashboard** is the primary UI. Pure-CLI workflows are supported
  via `python3 scripts/lint-workspace.py` + direct YAML edits, but the
  buttons handle branch-creation and PR setup for you.
- **Claude Code + [pbg-superpowers]** adds skills for the work that benefits
  from Claude: `/pbg-phase <n>` (drive a phase), `/pbg-expert <tool>` (wrap
  a new simulator), `/pbg-composer` (compose pbg-* wrappers). The dashboard
  and the skills share the same `workspace.yaml`.

## Config files to know

- `workspace.yaml` — canonical state (observables, simulations, visualizations, phases, imports, datasets, …)
- `references/{papers.bib, claims.yaml}` — bibliography + claim → paper mapping
- `.pbg/schemas/workspace.schema.json` — JSON schema (lint enforces it)
- `phases/phase-<n>.md` — per-phase spec (frontmatter + body)

## Focused dashboard panels

Open just one panel for a targeted interaction:

| URL | What |
|---|---|
| `http://localhost:<port>/?focus=workspace-inputs` | Just datasets / references / expert docs |
| `http://localhost:<port>/?focus=registry` | Just the module catalog + installed modules |
| `http://localhost:<port>/?focus=simulation-setup` | Just observables + simulations |
| `http://localhost:<port>/?focus=visualizations` | Just the viz lifecycle |
| `http://localhost:<port>/?focus=build-model` | Just phases/tasks |

Skills in Claude Code can `open <url>` to surface a focused interaction without dumping users into the full 5-tab UI.

## When stuck

1. `python3 scripts/lint-workspace.py` — most workspace-shape issues surface here.
2. Look at the **Next step** banner at the top of the dashboard — it points at the right tab.
3. File an issue at <https://github.com/vivarium-collective/pbg-superpowers/issues>.

[discovery]: https://github.com/vivarium-collective/pbg-superpowers/blob/main/docs/conventions/discovery.md
[pbg-superpowers]: https://github.com/vivarium-collective/pbg-superpowers

## Re-run follow-ups (from the 2026-10-28 findings)

After the corpus-side fixes in `docs/reviews/2026-11-18-findings-response.md`,
these need the next full corpus run (on the mini) to close out:

- [ ] Regenerate the all-engines corpus so `role` is emitted natively and the
      **tellurium concentration fix** takes effect; re-check cross-engine
      agreement with `role in (parameter, compartment)` excluded.
- [ ] Backfill the `role` column onto the **full-res 200-pt release** T.J.
      analyzes (same `scripts/backfill_variable_roles.py`), on the mini / R2.
- [ ] Verify the **copasi BIOMD0000000465 `auto_ten_seconds`** time grid
      (0–995 → 0–10) — looks model-specific.
- [ ] Make the live dashboard summary (`lazy_viewer._summary_stats`) role-aware
      once the two-tier `series/<bid>.parquet` carries `role`, so our own
      headline excludes constants too.
