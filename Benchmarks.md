# Benchmarks

Compare model performance across four benchmark data sources: [Artificial Analysis](https://artificialanalysis.ai), [Epoch AI](https://epoch.ai), [Arena](https://arena.ai), and [LLM Stats](https://llm-stats.com) — over 1,000 model entries combined. The Benchmarks tab offers browse and compare modes with head-to-head tables, scatter plots, and radar charts. The CLI provides filtering, sorting, and JSON output.

![Benchmarks tab](https://raw.githubusercontent.com/reyamira/models/main/public/assets/benchmark-screenshot.png)

## TUI

### Data sources

The tab is multi-source: a one-line source bar above the content shows all four sources, with the active one highlighted, a loading/failure indicator per source, and a "fetched ..." freshness stamp for the active source.

| Key | Action |
|-----|--------|
| `{` / `}` | Switch to the previous / next data source |
| `r` | Refresh the active source |

| Source | Coverage | Focus |
|--------|----------|-------|
| [Artificial Analysis](https://artificialanalysis.ai) | ~540 models | Intelligence/Coding/Math indexes, academic and agentic benchmarks, speed, latency, pricing |
| [Epoch AI](https://epoch.ai) | ~310 models | Frontier benchmarks (ARC-AGI, FrontierMath, Epoch Capabilities Index), agentic and academic evals |
| [Arena](https://arena.ai) | ~95 models | Crowdsourced Elo ratings across six leaderboards (Text, Vision, Code, Agent, Search, Document) |
| [LLM Stats](https://llm-stats.com) | ~120 models | Per-category TrueSkill ratings (Agents, Code, Math, Reasoning, Finance, Legal, and more) |

Sources load in parallel and progressively — the tab is usable as soon as the first source lands. Switching sources is state-preserving: your search query, filters, grouping, and sort intent carry over, and compare selections follow the same model across sources where it exists. Refresh (`r`) is also non-disruptive: the current data keeps rendering until fresh data arrives, and a failed refresh keeps what you have.

Every view is driven by metric definitions shipped in each source's data file, so each source brings its own columns, detail sections, sort options, and radar presets.

### Layout

The Benchmarks tab has two modes:

- **Browse mode** -- creators sidebar on the left, model list in the center, detail panel on the right
- **Compare mode** -- selected models on the left, comparison view on the right (H2H table, scatter plot, or radar chart)

In compare mode, the left panel can toggle between the compact model list and the creators sidebar with `t`.

### Filters and grouping

The number row controls grouping and filters (there are no quick-sort number keys):

| Key | Action |
|-----|--------|
| `1` | Toggle region grouping in the creators sidebar (US / China / Europe / ...) |
| `2` | Toggle type grouping in the creators sidebar (Startup / Giant / Research) |
| `3` | Cycle reasoning filter (All / Reasoning / Non-reasoning) |
| `4` | Cycle open-weights filter (All / Open / Closed) |

The reasoning filter is hidden automatically when the active source carries no reasoning information for any model.

### Sorting

| Key | Action |
|-----|--------|
| `s` | Open the sort picker popup |
| `S` | Toggle sort direction (ascending/descending) |

The sort picker lists Release Date, Name, and every metric the active source provides. Select with `Enter` or dismiss with `Esc`; re-selecting the already-active option toggles direction. Models missing the sorted metric move to the end of the list. The default sort is release date, descending.

### Columns

Press `C` (browse mode) to choose which metric columns appear in the model list. Toggle columns with `Space`, save with `Enter`, or cancel with `Esc`. The selection is saved per source to `config.toml` under `[benchmarks.columns]` and restored on the next launch. The active sort column is always shown, even when not selected.

### Creators sidebar

The sidebar lists each source's model creators with counts. Select a creator to filter the model list to their models only; group the list by region (`1`) or company type (`2`).

### Detail panel

In browse mode, the detail panel shows the selected model's identity (creator, release date, reasoning status, open weights, context window, region, company type, tool support, max output) followed by one section per metric group of the active source — for example Indexes, Academic, Agentic, Performance, and Pricing on Artificial Analysis, or the six Elo leaderboards on Arena.

Section headers carry the group's scale and direction (e.g. "$ per 1M tokens · lower is better"). Arena Elo cells include a ±confidence interval and the number of head-to-head votes behind the rating. Missing values display as an em-dash.

Press `a` to cycle a comparison column next to each score:

| Mode | Shows |
|------|-------|
| Field avg | The average of that metric across all models in the source |
| Peer avg | The average among models released within ±6 months of the selected model |
| Rank | The model's rank for that metric (e.g. `#3/214`) |
| Off | No comparison column |

### Glossary

Press `i` to open a glossary popup describing every benchmark in the active source — what it measures, its scale and direction, and when it was last updated. Scroll with Up/Down; close with `i` or `Esc`.

### Compare mode

![Benchmarks compare mode](https://vhs.charm.sh/vhs-6UcSPwr8RJAoRdzIuukH4t.gif)

Select up to 8 models for comparison:

| Key | Action |
|-----|--------|
| `Space` | Toggle model selection (max 8) |
| `v` | Cycle comparison view (H2H table, Scatter plot, Radar chart) |
| `c` | Clear all selections |
| `d` | Show the full detail overlay for the highlighted model |
| `t` | Toggle the left panel between model list and creators sidebar |
| `Left` / `Right` | Switch focus between list and compare panel |

#### Head-to-head table

A side-by-side comparison table showing all of the active source's metrics for the selected models, grouped into sections, with the best value per row highlighted and a wins tally. Scroll with arrow keys when the compare panel is focused.

#### Scatter plot

A two-axis scatter plot comparing selected models against the full field. Cycle the axes through the active source's metrics:

| Key | Action |
|-----|--------|
| `x` | Cycle X axis metric |
| `y` | Cycle Y axis metric |

#### Radar chart

A multi-axis radar chart overlaying selected models. Press `a` to cycle through the active source's metric groups (groups with at least three higher-is-better metrics qualify as radar presets).

Each selected model gets a unique color from the comparison palette for consistent identification across all three views and the legend.

### Search

Press `/` to search benchmark entries by name, slug, or creator. The query is kept when you switch sources.

### Actions

| Key | Action |
|-----|--------|
| `o` | Open the selected model's page on the active source's website |

Artificial Analysis and LLM Stats have per-model pages; Epoch AI opens the model's page when one exists (falling back to the model index); Arena opens the text leaderboard.

## CLI

![CLI benchmarks list](https://vhs.charm.sh/vhs-4vfM9TXoUsJtZsWk9pF2t0.gif)

The benchmarks CLI can be invoked as `models benchmarks <command>` or as a standalone `benchmarks <command>` via a symlink (see [[Installation#setting-up-command-aliases]]). It queries the Artificial Analysis source.

### Interactive benchmark picker

```bash
models benchmarks list
models benchmarks list --sort speed --limit 10
models benchmarks list --creator openai --reasoning
models benchmarks list --open --sort price-input --asc
```

Opens an inline terminal picker with model table and detail preview. Inside the picker:

- `/` starts a live text filter over name, slug, and creator
- `s` cycles sort metrics
- `S` reverses the current sort
- `Enter` prints the selected model's benchmark details

### Show benchmark details

```bash
models benchmarks show gpt-4o
models benchmarks show "Claude Sonnet 4"
```

Prints a formatted benchmark breakdown. If the query matches multiple variants in an interactive terminal, the picker reopens with just the matching candidates.

### Filtering flags

| Flag | Description |
|------|-------------|
| `--search <text>` | Filter by model name, display name, slug, or creator |
| `--creator <name>` | Filter by creator slug or display name |
| `--open` / `--closed` | Show only open-weight or closed-weight models |
| `--reasoning` / `--non-reasoning` | Show only reasoning or explicitly non-reasoning models |
| `--sort <metric>` | Sort column (e.g. `intelligence`, `coding`, `math`, `gpqa`, `speed`, `price-input`, `name`, `release-date`) |
| `--asc` / `--desc` | Force sort direction |
| `--limit <n>` | Limit results |

### JSON output

```bash
models benchmarks list --creator anthropic --json
models benchmarks show gpt-4o --json
```

## Data freshness

All four sources are fetched fresh from a jsDelivr CDN on every launch -- there is no local cache for benchmark data. Upstream, a GitHub Actions pipeline refreshes the Artificial Analysis and LLM Stats data roughly every 30 minutes, and the Arena and Epoch AI data twice daily. See [[Data Sources]] for the full pipeline.
