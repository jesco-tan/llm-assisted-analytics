# LLM-assisted analytics

An analyst-style copilot that answers **only** from a **curated corpus** (markdown glossary) plus **allowlisted, read-only SQL** against a **bundled SQLite** database built from a small public-style CSV. Answers are checked for **citations** and **numeric grounding** against cited chunks or SQL output.

This repository is **standalone** portfolio work: no connection to other personal projects.

## What you get

- **Hybrid retrieval:** `sentence-transformers` embeddings + **Chroma** persistent index, fused with **BM25** (reciprocal rank fusion).
- **Sandbox SQL:** parameterized `SELECT` templates only, matched by **regex routing** from the question (not arbitrary SQL from the model).
- **Local LLM:** **Ollama** HTTP API (`configs/models.yaml`), default `gemma4:e2b` (change if needed).
- **Eval:** `eval/questions.yaml` (40 items) with pass rate, optional **hybrid vs dense-only** ablation, JSON report under `data/derived/eval_last.json`.
- **Notebook:** [`llm_assisted_analytics.ipynb`](llm_assisted_analytics.ipynb) holds **all** Python for the demo and eval in the **Inlined library** cells (no separate `src/` package). Copy the notebook plus `configs/`, `data/`, and `eval/` (same layout as this repo), install dependencies from `pyproject.toml`, set the working directory to that folder, and run. It includes an optional **BLS API** pull, synthetic fallback, and **`eval/questions_active.yaml`** when BLS writes new data. Edit the notebook cells directly to change behavior.

## Threat model (what this is not)

- **Not** a production analytics database connector. There is **no** arbitrary SQL execution and **no** network access to external DBs.
- **Not** a verified source of real economic statistics unless you **replace** the CSV with an official pull (see the notebook / [`data/raw/README.md`](data/raw/README.md)). The default committed file is **synthetic**.
- **Not** immune to **retrieval mistakes** or **LLM formatting errors**. The numeric verifier is a **lint-style** check (substring / citation alignment), not a formal proof.

## Setup (virtual environment required)

1. Install **Python 3.11+** and **Ollama** ([ollama.com](https://ollama.com/)).
2. Pull a chat model, for example: `ollama pull gemma4:e2b` (must match `configs/models.yaml` or set `OLLAMA_MODEL`).
3. From the repo root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install -e ".[dev]"
```

4. **Jupyter:** start Jupyter from this same venv and select the `.venv` kernel for [`llm_assisted_analytics.ipynb`](llm_assisted_analytics.ipynb).

### Environment variables

| Variable | Purpose |
|----------|---------|
| `LLM_ASSISTED_ANALYTICS_SKIP_LLM=1` | Skip Ollama calls; returns a deterministic placeholder string (for quick checks without loading the model). |
| `LLM_ASSISTED_ANALYTICS_RUN_LLM_SMOKE=1` | Reserved for optional live Ollama smoke tests. |
| `OLLAMA_HOST` | Optional; if set, overrides `ollama.base_url` in `configs/models.yaml`. |
| `OLLAMA_MODEL` | Optional; overrides `ollama.model`. |
| `BLS_API_KEY` | Optional; BLS Public Data API v2 registration key ([registration](https://data.bls.gov/registrationEngine/)). Used by the notebook BLS cells. Copy `.env.example` to `.env` (never commit `.env`). |

### BLS data (notebook)

1. Copy `.env.example` to `.env` and set `BLS_API_KEY`.
2. Open [`llm_assisted_analytics.ipynb`](llm_assisted_analytics.ipynb) with the `.venv` kernel and run top to bottom.
3. If the BLS request succeeds, it **overwrites** `data/raw/state_labor_monthly.csv` with LAUS-style panel data (see [`configs/bls_series.yaml`](configs/bls_series.yaml)). If the key is missing or the request fails, the **existing committed synthetic CSV** is left in place.
4. After a successful BLS write, the **regenerate eval** cell rebuilds **`eval/questions_active.yaml`** (gitignored) so SQL `gold_contains` strings match the new numbers. Eval then uses that file; otherwise it uses [`eval/questions.yaml`](eval/questions.yaml) (`write_questions_yaml_with_gold_from_csv` in the notebook library).

Full eval requires Ollama running, enough **system RAM** for your model, and **must not** set `SKIP_LLM` if you want real answers.

## Cost and latency

- **API cost:** **about \$0** (local embeddings + local Ollama). Electricity and time are the main costs.
- **Latency:** depends on GPU/CPU and model size. The eval section writes **p50/p95** seconds per question to `data/derived/eval_last.json`.

## Reproduce eval

With Ollama running and `SKIP_LLM` unset, run notebook section **6. Full eval** (runs **hybrid** and **dense_only** modes). There is no separate importable package; use the notebook only.

## Portfolio outputs (figures for GitHub / your site)

After section 6 produces `data/derived/eval_last.json`, add notebook section **8** (see [`outputs/README.md`](outputs/README.md)) to export PNGs and `outputs/run_summary.json` under **`outputs/`**. Commit those files when you want a frozen snapshot for readers or for posts on [jescotan.com](https://www.jescotan.com/).

**Narrative analysis of a saved run:** see **[`REPORT.md`](REPORT.md)** (mirrors [`report.html`](report.html); full report readable on GitHub. Refresh the export and update both when you want a new public snapshot.)

**HTML report (figures embedded):** open **[`report.html`](report.html)** in a browser from the repo root so `outputs/figures/*.png` loads correctly.

## Known failure modes (honest)

- **Thinking-style models** may emit long preambles; the client still verifies the **final** answer text, and citations inside brackets are stripped before numeric extraction so `METRICS_000` does not count as the number `000`.
- **Rounding:** if the model paraphrases a SQL float with different rounding, **numeric verification can fail** even when the answer is “right.” Mitigation: prompt discipline and consistent SQL result formatting in the allowlisted-SQL helpers in the notebook.
- **Retrieval misses rare tokens:** hybrid search helps, but is not guaranteed; check `data/index/` and chunking settings in `configs/models.yaml`.

## Chunking

- Markdown under `data/corpus/` is split by `max_chars` / `overlap_chars` in `configs/models.yaml`.
- Chunk ids look like `METRICS_000`, `SAMPLE_QUERIES_001`, and are cited as `[METRICS_000]` in model outputs.

## License

Specify your preferred license in a `LICENSE` file if you publish publicly. Demo data in `data/raw/` is synthetic for reproducibility.
