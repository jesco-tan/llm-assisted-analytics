# LLM-assisted analytics: eval run analysis

**Engineering Systems Design Report.** This file mirrors [`report.html`](report.html) so you can read the full narrative on GitHub without downloading the HTML. Figures use repo-relative paths (`outputs/figures/...`) and render in the GitHub file view when those files are committed.

| | |
|--|--|
| **Revision** | 2026-04-05 17:16 UTC (from `outputs/run_summary.json`) |
| **LLM** | `gemma4:e2b` via Ollama |
| **Eval** | 40 questions × 2 modes (`hybrid`, `dense_only`) = 80 graded runs |
| **Outputs** | `outputs/run_summary.json`, `outputs/tables/eval_runs_long.csv`, `outputs/figures/*.png` |

**Tagline:** Grounded RAG with allowlisted SQL · local LLM · hybrid retrieval (dense + BM25) · citation and numeric verification · frozen eval snapshot.

Same snapshot as the HTML report. Source notebook: `llm_assisted_analytics.ipynb`; eval payload: `data/derived/eval_last.json`. Figures align with §5 (headline pass rate), §6 (by category), §7 (latency).

---

## 0. Executive summary

**Purpose.** Document a portfolio system that answers analyst-style questions using only a curated markdown corpus and allowlisted, parameterized SQL over a bundled SQLite database, with automated checks for citations and numeric grounding.

**Outcomes (this build).**

- **Pass rate:** `dense_only` slightly edges `hybrid` (40.0% vs 37.5% overall). The gap is small; neither mode is a decisive winner at N=40.
- **By category:** Definition questions pass fully; SQL-backed items register 0% pass on this harness, largely due to verification rules around how SQL evidence is cited, not necessarily wrong SQL execution.
- **Latency:** Medians are similar (~19 s); p95 is a bit better for hybrid (26.2 s) than dense_only (28.4 s) on this snapshot, with occasional long tails on heavy SQL questions.

---

## 1. Run metadata

| Field | Value |
|--------|--------|
| Report basis | `outputs/run_summary.json` |
| Generated (UTC) | `2026-04-05T17:16:17.144548+00:00` |
| Ollama model | `gemma4:e2b` |
| Eval items | 40 questions × 2 retrieval modes = **80** graded runs |
| Modes | `hybrid` (dense + BM25 fusion), `dense_only` (vector only) |

---

## 2. Problem definition, scope, and need

Analysts need answers that are traceable to evidence: glossary text and database facts, not unconstrained model memory. The need is a reproducible pipeline: retrieve relevant chunks, optionally attach allowlisted SQL results, generate with a local LLM, then verify citations and numbers against that evidence.

### System boundary

- Single-user, batch eval; no production API or multi-tenant serving.
- SQL is not free-form: templates matched from the question, read-only `SELECT`s on an observations table.
- Embeddings and chat run locally (sentence-transformers + Ollama); optional BLS API only to refresh the panel CSV.
- Implementation lives in `llm_assisted_analytics.ipynb` (inlined library); config under `configs/`.

---

## 3. Requirements and traceability (eval harness)

| ID | Requirement | Verification |
|----|--------------|--------------|
| **FR-1** | Non-refusal items with numeric claims should pass numeric grounding when citations align. | `verify_answer` in notebook library; see per-run `verification` in `eval_last.json`. |
| **FR-2** | Refusal items should match refusal phrases when `expects_refusal` is true. | `gold_contains` + refusal phrase checks in eval runner. |
| **NFR-1** | No paid LLM API required for default run. | Ollama + local embeddings. |

---

## 4. Architecture and information flow

Information flows from corpus files and SQLite into the retriever and allowlisted SQL router; the LLM only sees retrieved chunks and optional SQL result text.

```
  Markdown corpus (data/corpus/*.md)
           │
           ▼
  ┌────────────────────┐      chunk ids, text
  │ Chunk + index      │  Chroma + BM25 (hybrid) or dense only
  └─────────┬──────────┘
            │
            ▼
  Question ─┬──────────────────────────────────────┐
            │                                      │
            ▼                                      ▼
  ┌────────────────────┐              ┌────────────────────┐
  │ Allowlisted SQL    │              │ Top-k chunks       │
  │ (read-only SELECT) │              │ for context        │
  └─────────┬──────────┘              └─────────┬──────────┘
            │                                    │
            └──────────────┬─────────────────────┘
                           ▼
                 ┌────────────────────┐
                 │ Local LLM (Ollama) │
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ Citation + number   │
                 │ verification        │
                 └────────────────────┘
```

---

## 5. Headline metrics

| Mode | Pass rate | Passed / total | p50 latency (s) | p95 latency (s) |
|------|-----------|------------------|-----------------|-----------------|
| **hybrid** | **37.5%** | 15 / 40 | 19.50 | 26.16 |
| **dense_only** | **40.0%** | 16 / 40 | 19.05 | 28.40 |

**Takeaway:** On this snapshot, **dense-only retrieval is slightly better on pass rate** (+2.5 percentage points, +1 passing question). Latency is **similar at the median**; **hybrid has a slightly better p95** (26.2 s vs 28.4 s), meaning the slow tail is a bit heavier under `dense_only` on this run (driven by a few long-running items, e.g. `sql-avg-tx-2022` at ~50.4 s in `dense_only` vs ~26.0 s in `hybrid` in the long table).

![Pass rate by retrieval mode (bar chart)](outputs/figures/eval_pass_rate_by_mode.png)

*Figure: Same headline pass rates as the table above; `dense_only` is slightly higher.*

Same headline pass rates as the table; use for at-a-glance mode comparison.

---

## 6. Pass rate by question category

Aggregates below are computed from **`outputs/tables/eval_runs_long.csv`** (mean of per-question `passed` flags within each `category` × `mode`).

![Pass rate by question category and mode](outputs/figures/eval_pass_rate_by_category.png)

*Figure: Where the overall pass-rate gap comes from: definitions cluster near 100%; SQL families sit at 0% on this run; refusal and RAG sit in between.*

### `definition`

| Mode | Pass rate (approx.) | Comment |
|------|---------------------|--------|
| hybrid | **100%** (8/8) | Glossary-style questions grounded in corpus chunks. |
| dense_only | **100%** (8/8) | Same; embeddings retrieve definitional text reliably. |

Definitions are the **strongest** category: the verifier and `gold_contains` align when the model cites real chunk ids and stays on-script.

### `refusal`

| Mode | Pass rate | Comment |
|------|-----------|--------|
| hybrid | **6/7 ≈ 85.7%** | One failure: `refuse-citation-web`. |
| dense_only | **7/7 = 100%** | Same items; **hybrid** fails `refuse-citation-web` where **dense_only** passes. |

The cross-mode difference is **localized**: `refuse-citation-web` is `passed=False` for hybrid and `True` for dense_only. That usually means a **scoring interaction** (wording of refusal vs `gold_contains`, or verification flags) rather than a fundamental retrieval gap. Worth inspecting that single trace in `eval_last.json` if you tighten refusal evals.

### `rag`

| Mode | Pass rate | Comment |
|------|-----------|--------|
| hybrid | **2/3 ≈ 66.7%** | `rag-corpus-purpose` fails. |
| dense_only | **2/3 ≈ 66.7%** | Same failure pattern. |

**`rag-corpus-purpose`** fails in **both** modes: retrieval mode does not fix it. Typical causes: answer phrasing vs `gold_contains`, or verification (citations / numbers) for that prompt. Treat as a **content or eval-string** issue before blaming hybrid vs dense.

### `sql_lookup`, `sql_aggregate`, `sql_compare`

| Mode | Pass rate | Comment |
|------|-----------|--------|
| hybrid | **0%** (0/N) | All SQL-backed items fail the automated check. |
| dense_only | **0%** (0/N) | Same. |

This is the **dominant story** of the run: **no SQL eval item passes** in either mode. That does **not** necessarily mean the allowlisted SQL path is wrong: in this project, **numeric verification** requires numbers to appear in **cited chunk text** or in evidence the verifier accepts. SQL results are injected as `ALLOWLISTED_SQL_RESULT` in context; if the model cites **`[ALLOWLISTED_SQL_RESULT]`** as a chunk id, the verifier often flags **`missing_chunk_ids`** because that id is **not** a corpus chunk. Many failures are therefore **verification design** (strict citation ids) rather than wrong unemployment numbers.

**Implication for a blog post:** distinguish **“SQL executed correctly”** from **“eval passed”**; the harness is intentionally harsh on grounding.

---

## 7. Latency and cost shape

- **Per-question latency** is on the order of **14 to 28 s** for most items; **outliers** exceed **50 s** (e.g. some `sql_aggregate` rows under `dense_only`).
- **Median** latencies differ by **&lt; 0.5 s** between modes; **tail** (p95) is worse for `dense_only` on this snapshot.
- **Dollar cost** in `eval_last.json` is nominal (**$0** API); the real cost is **wall time** and **local compute** (embeddings + Ollama).

![Per-question latency by mode (box plot)](outputs/figures/eval_latency_by_mode.png)

*Figure: Medians are similar; watch the upper whiskers and outliers for heavy SQL-heavy questions under `dense_only`.*

Medians are similar; compare upper whiskers and outliers when discussing worst-case full eval wall time.

---

## 8. Interpretation for portfolio readers

1. **Retrieval mode:** Small pass-rate gap; **not** a decisive win for either mode at 40 questions. Report both modes; the category chart in **§6** is the natural companion figure.
2. **SQL evals:** Treat current **pass rate on SQL items** as a **harness stress test**, not a clean measure of SQL correctness, until citation/verification rules align with how SQL evidence is presented.
3. **Stable strengths:** **Definitions** and most **refusals** behave as intended; **RAG** has one shared weak item to debug.
4. **Reproducibility:** Tie any public write-up to **`run_summary.json`** (`generated_at`, `ollama_model`) so readers know **which model and which eval file** the figures reflect.

---

## 9. Limitations (explicit)

- **Synthetic or replaced CSV:** Unless you use an official BLS pull, metrics are **not** claims about real-world labor statistics.
- **Single model / single run:** Pass rates move with **prompt**, **temperature**, **model**, and **seed**-sensitive decoding (if enabled).
- **Eval strings:** `gold_contains` is substring-based; small paraphrases can fail **contains_ok** even when answers are reasonable.
- **Verifier:** Citation and numeric checks are **lint-style**, not semantic correctness proofs.

---

## 10. Suggested next steps (engineering)

1. **SQL + verification:** Either add a **whitelisted pseudo-citation** for SQL evidence in the verifier, or stop requiring chunk ids for numbers that appear only in the SQL block.
2. **`rag-corpus-purpose`:** Compare model answer + `gold_contains` + verification block for that id only.
3. **`refuse-citation-web`:** Diff hybrid vs dense outputs for that single question to see why scores diverge.

---

## 11. File map

| Path | Role |
|------|------|
| `data/derived/eval_last.json` | Full eval payload (modes, runs, verification dicts). |
| `outputs/run_summary.json` | Compact rollup + artifact paths. |
| `outputs/tables/eval_runs_long.csv` | Long-format table for spreadsheets or replots. |
| `outputs/figures/eval_pass_rate_by_mode.png` | §5 headline pass rates (bar). |
| `outputs/figures/eval_pass_rate_by_category.png` | §6 category breakdown (grouped bars). |
| `outputs/figures/eval_latency_by_mode.png` | §7 latency spread (box plot). |

---

## 12. Reproducibility

Create a venv, `pip install -e ".[dev]"` (or install dependencies from `pyproject.toml`), run `llm_assisted_analytics.ipynb` through full eval (section 6), then the portfolio export section (section 8) to regenerate `outputs/`. Commit `outputs/run_summary.json`, figures, and CSV when you want a frozen snapshot. `REPORT.md` and `report.html` mirror the same narrative; use Markdown on GitHub or open the HTML locally from the repo root.

---

*Engineering Systems Design Report · LLM-assisted analytics eval snapshot · Figures tied to `outputs/run_summary.json`. Educational and portfolio artifact; not a production analytics platform.*
