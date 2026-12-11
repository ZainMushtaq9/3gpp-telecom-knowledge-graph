# Phase 3 — Notebook Code Audit — Project 68: 3GPP Telecom Knowledge Graph (Release 19)

- **Date:** 8 Dec 2026 (audit run 8 Dec 2026 ~16:10–17:00 PKT)
- **Auditor:** Phase 2+3 worker (parent coordinator 0eb536b7)
- **Notebook audited:** `~/workspace/kaggle-original/68-3gpp-telecom-kg/68-3gpp-telecom-kg-original.ipynb`
  (40 code cells, 0 markdown, 0 comments, 0 docstrings — verified programmatically
  with `tokenize` + `ast`; 1,293 source lines; the single build notebook)
- **Method:** every code cell read in full (cell dump in
  `working/68/68-3gpp-telecom-kg-original_cells.txt`); clean-kernel re-execution
  of the original notebook via **nbclient** with `~/workspace/venv_nb/bin/python`
  (nbclient 0.11.0, Python 3.12.3, scikit-learn 1.9.1, NumPy 2.5.5, pandas 3.1.1,
  NetworkX 3.7, matplotlib 3.11.2) in an isolated scratch dir
  (`working/68/reexec/`; `data/` is a symlink to the on-disk data dir — **no data
  copy**, project folder never written to). Independent recomputation of the
  popularity-baseline tie sensitivity and of the multi-relation-pair description
  mismatch. Corrected notebook built with `working/68/build_corrected.py` and
  re-executed the same way (`working/68/reexec_corr/`).
- **Headline verdict: NEEDS CORRECTION — one Major methodological defect, fixed in
  the corrected notebook.** The headline numbers are genuine computations: the
  clean-kernel re-execution reproduces `results_summary.csv` **byte-identically**,
  `qa_summary.csv` **byte-identically**, and **all 6 staged figures
  md5-identically** (§1). But the "best model" is selected on **test MRR**
  (cell 31), so every downstream analysis (CV best-model choice, overfit verdict,
  QA, per-relation breakdown, demo) uses a test-selected model (C-01). The
  selection is not close — TransE leads the runner-up 0.0741 to 0.0181, and it is
  also best by validation MRR — so no number changes when the selection is fixed,
  but the procedure violates the no-test-tuning rule and must be corrected. Two
  further Major defects: the popularity baseline's rank depends on an unspecified
  quicksort tie-break (C-02), and the TF-IDF corpus / audit sample fetch edge
  descriptions by key 0, which on multi-relation pairs can be a *different
  relation's* description (C-03). The corrected notebook fixes all of these (§4);
  its only numeric deltas are the popularity baseline (0.0320 → 0.0339) and the
  TF-IDF accuracy@5 (0.28 → 0.275, one question). The headline conclusions are
  unchanged: TransE is best, 0.90 is not reached, TF-IDF wins the QA comparison.

## 1. Clean-kernel re-execution of the ORIGINAL notebook (40 cells)

- **Command:** `~/workspace/venv_nb/bin/python run_reexec.py` — nbclient
  `NotebookClient`, kernel `python3` (venv_nb), `timeout=3600`, cwd
  `working/68/reexec/` (notebook copy only; `data/` is a symlink to the on-disk
  data dir). Log: `working/68/phase3_reexec_log.txt`.
- **Result — SUCCESS, 8 Dec 2026. Runtime 998.3 s. Exit code 0. Errors: 0.
  Execution counts: 1–40 sequential, all 40 cells.** Sources byte-identical to
  the stored notebook. Stdout compared cell-by-cell against the stored outputs:
  **27 of 40 cells byte-identical; the other 13 differ only in run paths
  (cell 0), elapsed-time values (cells 0, 26–30, 39), and the inline PNGs
  (cells 4, 5, 7, 9, 31, 36 — see below). 0 numeric differences in any cell.**
  The stored inline PNGs are md5-identical to the staged on-disk figures, and
  the re-executed on-disk figures are md5-identical to the staged figures (§2);
  the re-executed notebook simply carries no inline PNG outputs, because under
  nbclient the kernel honoured cell 0's `matplotlib.use("Agg")`, so `plt.show()`
  emitted nothing, whereas the original nbconvert run evidently had the inline
  backend active. Display-only environment difference; the deliverable figures
  are identical.
- **Headline numbers reproduced exactly (local run):**

| Metric | Stored output | Re-executed | Delta |
|---|---|---|---|
| TransE test MRR / H@1 / H@3 / H@10 | 0.0741 / 0.0035 / 0.0992 / 0.2383 | identical | 0 |
| TransE val MRR / H@1 / H@3 / H@10 | 0.0768 / 0.0043 / 0.1109 / 0.2333 | identical | 0 |
| TransE CV MRR mean ± std (folds 0.0598, 0.0593, 0.0598) | 0.0596 ± 0.0003, H@10 0.1898 | identical | 0 |
| DistMult test MRR / ComplEx test MRR | 0.0170 / 0.0181 | identical | 0 |
| RotatE test MRR / CompGCN-GNN test MRR | 0.0047 / 0.0080 | identical | 0 |
| Popularity baseline test MRR / H@10 (cleaned) | 0.0320 / 0.0648 | identical | 0 |
| Popularity baseline test MRR / H@10 (full graph) | 0.2492 / 0.2706 | identical | 0 |
| All other models' val/test/CV numbers (DistMult, ComplEx, RotatE, GNN) | as stored | identical | 0 |
| Training-loss trajectories, all models, all epochs | as stored (to 4 dp) | identical | 0 |
| Overfit verdict: train-subsample MRR 0.3323, H@10 0.8859; gap 0.2582; val−test gap 0.0027 | as stored | identical | 0 |
| QA: KG acc@1 0.00 (0/200), acc@5 0.20 (40/200); TF-IDF acc@1 0.11 (22/200), acc@5 0.28 (56/200) | identical | 0 | 0 |
| Per-relation groups: frequent 0.0803 (n=832), mid 0.0592 (n=318), rare 0.0712 (n=130) | identical | 0 | 0 |
| Demo: 0 of 3 correct, all three top-1 predictions are the head entity | identical | 0 | 0 |
| Split counts: train 10,344 / val 1,290 / test 1,280; CV fold sizes (8,626, 4,288), (8,606, 4,308), (8,596, 4,318) | identical | 0 | 0 |
| Questions built 200/200; first 5 match the report verbatim | identical | 0 | 0 |

- **Determinism:** every RNG is seeded (`default_rng(42)` split/QA, `default_rng(7)`
  CV, `default_rng(123)` train subsample, `default_rng(99)` demo, `1000+ep` /
  `2000+ep` GNN epochs, `random.seed(42)` audit samples). The re-execution
  reproduces every printed number to 4 dp, including full loss trajectories —
  the notebook is deterministic in practice on this environment.

## 2. Staged deliverables vs the re-run

| Check | Result |
|---|---|
| `results_summary.csv` (6 rows) | **Byte-identical** to the re-executed output |
| `qa_summary.csv` (2 rows) | **Byte-identical** to the re-executed output |
| `cleaned_triples.npz` / `entities_list.json` / `relations_list.json` | **md5-identical** to the re-executed outputs (and to the Phase 2 independent recomputation) |
| Figures fig01–fig06 | **All 6 md5-identical** to the re-executed figures (fig01 `ac0b5371…`, fig02 `b57ba001…`, fig03 `bc31b8b5…`, fig04 `65ffb11b…`, fig05 `cf5c41e1…`, fig06 `abaf94b4…`) |
| Stored inline PNGs (cells 4, 5, 7, 9, 31, 36) | md5-identical to the staged on-disk figures — the stored notebook's inline images are genuine renders of the same figures |
| Original-file integrity | md5s recorded BEFORE any run in `working/68/pre_run_md5.txt` (54 files) and verified AFTER every run: **all 54 files OK, byte-identical** (`post_run_md5.txt`, diff empty) |

## 3. Issue table (cell-by-cell)

Severity: **Critical** = the central claim is wrong; **Major** = wrong numbers or
a broken central claim; **Minor** = real defect with small or bounded effect;
**Info** = observation / limitation, no code change needed.

| # | Cell(s) | Original code (essence) | Problem | Correction | Test result |
|---|---|---|---|---|---|
| C-01 | 31 | `best = max(RESULTS, key=lambda r: r["test_mrr"])`, then CV (cell 32), overfit (34), QA (35–36), group breakdown (38) and demo (39) all use `best` | **MAJOR — best-model selection uses the test set.** Model selection is tuning, and the test set must never be used for it (audit integrity rules §19). Every downstream analysis is conditioned on a test-selected model. **Effect is bounded to zero in this instance:** TransE is also best by validation MRR (0.0768 vs DistMult 0.0266, ComplEx 0.0263), leads test MRR by 4× over the runner-up, and every number is unchanged when selection is fixed — but the procedure is wrong and the report's "best model by test MRR" phrasing inherits it. | **Fixed in corrected notebook:** `best = max(RESULTS, key=lambda r: r["val_mrr"])`, print changed to "BEST MODEL BY VAL MRR" + "model selection uses validation MRR only". | Corrected run: same winner (TransE), same test MRR 0.0741, same CV/QA/group/demo numbers (except C-02/C-03 deltas). |
| C-02 | 24 | `pop_eval_clean` / `pop_eval_full`: `np.argsort(-row)` with default (quicksort) kind; frequency rows contain massive ties (integer counts, many zeros) | **MAJOR — the popularity baseline depends on an unspecified tie-break.** With many tied candidates, quicksort's arbitrary order decides the true tail's rank. Independent recomputation: quicksort (as coded) MRR **0.0320**, H@10 0.0648; stable sort MRR **0.0339**, H@10 0.0641; full-graph baseline 0.2492 → 0.2481, H@10 0.2706 → 0.2714. The staged 0.0320 is deterministic given the code but is not a property of the baseline alone — it is a property of the baseline *plus* quicksort's tie order. The KGE `evaluate()` is unaffected (continuous scores, ties measure-zero). | **Fixed:** `kind="stable"` in both evaluators + a print stating the tie-break (lowest entity index first). | Corrected run: cleaned baseline **0.0339 / 0.0641**, full-graph **0.2481 / 0.2714** — exactly the independently recomputed stable values. |
| C-03 | 19, 36 | Cell 19: `d = G.get_edge_data(u, v); d = d[sorted(d.keys())[0]]` then reads that edge's description. Cell 36: `G.edges.get((h, t, 0), {})` for the TF-IDF corpus document | **MAJOR — description fetched from the wrong edge on multi-relation pairs.** A MultiDiGraph pair can carry several relations (806 directed pairs carry >1 relation; 1,742 cleaned triples, 13.5%, sit on such pairs). Key 0 is whichever relation was stored first, not necessarily the triple's relation — so the "description" can belong to a different relation's edge. Affects the 500-edge description-mention sample (cell 19) and every TF-IDF corpus document built from a multi-relation pair (cell 36). | **Fixed:** new helper `edge_desc_for(u, v, r)` returns the description of the edge whose `keywords` match the triple's relation (falling back to key 0 if none matches); used in both cell-19 lookups and the cell-36 corpus build. | Corrected run: 500-sample both-mention 342 → **344**, exactly-one 139 → **137**, neither 19 unchanged; one sampled description text changes (cell 19, item 30); TF-IDF acc@5 0.28 → **0.275** (56 → 55 correct), acc@1 unchanged 0.11. |
| C-04 | 25 (train_model + train_gnn) | `print(name, "epoch", ep+1, "train loss per triple", round(tot / len(tr), 4), ...)` where `tot` sums `ce_diag` losses from **both** directions (tail + head) | **Minor — mislabelled loss.** The printed value is the sum of the two directional per-triple losses, not a single per-triple loss. Values are consistent across models/epochs, so comparisons hold, but the report's "TransE's training loss per triple barely moves, from 10.33 to 10.20" quotes a doubled quantity. The loss values themselves are correct as printed. | **Fixed:** label now reads "train loss per triple, tail plus head directions summed". Values unchanged. | Corrected run prints the same loss values with the corrected label. |
| C-05 | 0 | `DATA_DIR` fallback `"/kaggle/input/3gpp-rel19-telecom-kg"` | **Minor — portability note.** The notebook runs as stored only where a `data/gsma-rel19` dir (or the Kaggle input path) exists next to it. The audit ran it via a `data/` symlink; on any other machine the relative `data/` candidate must exist. | Not changed (setup difference only). | Scratch runs resolved `data/` via symlink. |
| C-06 | 30 | GNN learning rate 0.05 justified by "a prototype at 0.005 its training loss did not move in 20 epochs" | **Minor — unverifiable prototype claim.** The prototype run is not in the notebook, so the LR justification rests on the author's word. The choice itself is vindicated in-notebook (loss falls 12.51 → 1.53, val MRR peaks 0.0086 at epoch 30). No numeric effect. | Not changed; flagged for Phase 12 wording (attribute to the build log, or drop the prototype sentence). | — |
| C-07 | 32–33 | CV: 3-fold over undirected pairs (seed 7), best model 40 epochs/fold, others 20 epochs/fold, **fixed epochs, no early stopping inside folds**; fold validation sets are drawn from *all* cleaned triples, so they overlap the main test set | **Info — CV design is honest but uneven, and not independent of the test set.** Fixed-epoch CV with no early stopping is a clean design (no tuning inside folds), and the reduced-epoch CV for non-best models is disclosed in report §3.3 — but DistMult/ComplEx are CV'd at 20 epochs against main-run best epochs of 70/80, so their CV numbers understate them relative to TransE's 40-epoch CV. Fold validation sets overlapping the main test set is standard K-fold practice, not leakage, but the CV must not be described as an independent confirmation of the test numbers. | Not changed. | CV numbers reproduce exactly; report §4.2's "consistent with fewer training triples" reading is correct. |
| C-08 | 23, 32 | Split/CV group by undirected pair; `TRUE_TAIL`/`TRUE_HEAD` built from **all** cleaned triples (including test) for filtered evaluation | **Info — no leakage; filtering is standard.** Pair grouping eliminates the reverse-triple leak (Phase 2: all 1,280 test triples have their reverse in the full graph; leakage check 0/0). Filtered MRR/Hits@k correctly exclude other known true tails/heads; including test triples in the filter sets is the standard filtered protocol. | Not changed. | Split replay exact (Phase 2, §6). |
| C-09 | 25–30 | Model implementations hand-written in NumPy (TransE, DistMult, ComplEx, RotatE, CompGCN-style GNN with exact manual backprop) | **Info — implementations verified by reading + reproduction.** Score functions checked against the standard definitions in both directions (tail and head): TransE `-(||h+r−t||²)`, DistMult `(h⊙r)·t`, ComplEx `Re(<h,r,conj(t)>)` with correct head-direction coefficients, RotatE `−||h∘r−t||²` with unit-modulus relation renormalisation after every step, GNN mult-composition with DistMult decoder. In-batch negatives via `ce_diag` diagonal positives are correct. Gradients were not re-derived symbolically; the exact reproduction of every loss trajectory and every metric is the empirical check that the implementations are self-consistent. | Not changed. | All loss trajectories and metrics reproduce to 4 dp. |
| C-10 | 36 | QA: KG method filters first hop against `TRUE_TAIL[(h,r1)]`; second hop traverses **training** triples only; TF-IDF corpus is training-triple descriptions only | **Info — no test leakage in QA.** The first hop is the task definition (a test triple); the second hop and the retrieval corpus use training data only. The TF-IDF baseline's information advantage (descriptions name the answer) is disclosed in the report (§4.4) and is a property of the extraction, not a leak. | Not changed (except C-03's description lookup). | QA numbers reproduce exactly; corrected TF-IDF acc@5 0.275. |
| C-11 | 31, 39 | Demo (cell 39) scores top-1 **without filtering**; report §4.1 quotes a random-baseline test MRR of "about 0.0017" | **Info — both are as stated.** The demo's unfiltered top-1 is disclosed in the report (§4.6). The random baseline: expected MRR for uniform ranking over 4,977 candidates is H₄₉₇₇/4,977 ≈ 0.00183 (filtering nudges it slightly); "about 0.0017" is a fair approximation, ~7% low. The TransE head-self mechanism (§4.6: score(h,r,h) = −||R[r]||²) is algebraically correct and is offered as an interpretation, not a measured fact. | Not changed. | Demo 0/3 reproduces exactly. |
| C-12 | 4, 5, 7, 9, 31, 36 | `plt.show()` after each `savefig` | **Info — inline PNGs absent in the nbclient re-run.** The stored notebook carries inline PNGs (md5-identical to the staged figures); the re-executed notebook carries none, because nbclient honoured `matplotlib.use("Agg")`. The on-disk figures — the deliverables — are md5-identical either way. No code defect. | Not changed. | All 6 figures md5-identical (§2). |

**Issue counts:** Critical 0; Major 3 (C-01, C-02, C-03); Minor 3 (C-04, C-05, C-06);
Info 6 (C-07–C-12). Total 12 issues. No hard-coded result literals found anywhere
in the notebook (all numbers are computed in-notebook). No manually inserted
outputs found (all stored outputs are genuine execution transcripts; the 13
differing cells differ only in paths, elapsed times, and inline PNG presence).

## 4. Corrected notebook

- **File:** `~/workspace/master-research-audit/working/68/68-corrected.ipynb`
  (40 code cells, 0 markdown, 0 comments, 0 docstrings — verified programmatically
  with `tokenize` + `ast`; no stored outputs yet — it is the clean pre-execution
  source). Clean pre-execution source preserved as
  `reexec_corr/68-corrected-run.ipynb` by the runner. Builder:
  `working/68/build_corrected.py`. All cell ids unique; the source diff against
  the original touches **only cells 19, 24, 25, 31, 36** (verified by exact
  cell-by-cell diff).
- **Fixes applied (5 cells changed, nothing else):**
  1. **Cell 19 (C-03):** new `edge_desc_for(u, v, r)` helper (relation-matched
     description lookup) + both lookups use it.
  2. **Cell 24 (C-02):** `kind="stable"` in both popularity evaluators + tie-break
     print.
  3. **Cell 25 (C-04):** loss label corrected in both `train_model` and
     `train_gnn` prints.
  4. **Cell 31 (C-01):** best model by validation MRR + selection print.
  5. **Cell 36 (C-03):** TF-IDF corpus uses `edge_desc_for`.
- **What was deliberately NOT changed:** the cleaning decisions; the split
  (seed 42, undirected-pair grouping, 10,344/1,290/1,280); all model
  implementations, hyperparameters, seeds and epoch budgets; the CV design
  (3-fold, seed 7, 40/20 epochs); the QA construction (seed 42, 200 questions);
  the metric definitions (filtered MRR/Hits@k); the figure code and filenames.
- **Corrected re-execution:** `~/workspace/venv_nb/bin/python run_corrected.py`
  (nbclient, same scratch setup, fresh `reexec_corr/` dir). **Runtime 989.6 s.
  0 errors, 40 cells, execution counts 1–40 sequential.** Log:
  `working/68/phase3_reexec_corrected_log.txt`.
- **Corrected-run results (diff vs the staged deliverables):**

| Check | Result |
|---|---|
| All 5 learned models (val/test/CV, all metrics) | **Identical to staged** (TransE test MRR 0.0741, H@10 0.2383; CV 0.0596 ± 0.0003) |
| Popularity baseline, cleaned (C-02) | **0.0339 / 0.0641** (was 0.0320 / 0.0648) |
| Popularity baseline, full graph (C-02) | **0.2481 / 0.2714** (was 0.2492 / 0.2706) |
| Best model (C-01) | TransE, selected by val MRR 0.0768 — same winner, same numbers |
| QA, KG method | **Unchanged:** acc@1 0.00 (0/200), acc@5 0.20 (40/200) |
| QA, TF-IDF (C-03) | acc@1 **unchanged 0.11** (22/200); acc@5 **0.275** (55/200, was 0.28 / 56) |
| 500-edge description sample (C-03) | both 342 → **344**; exactly-one 139 → **137**; neither 19 unchanged |
| Figures | fig01–fig05 **md5-identical** to staged; fig06 **differs** (TF-IDF acc@5 bar 0.28 → 0.275) |
| Cells identical to the original re-execution | 28 of 40 (the 12 differing cells differ only in the fixes above, paths, and elapsed times) |

- **Reading the corrected numbers:** the corrections move two numbers and leave
  everything else untouched. The popularity baseline is slightly *stronger*
  (0.0339 vs 0.0320) but still far below TransE (0.0741), so the "only TransE
  beats the baseline on MRR" conclusion stands. The TF-IDF baseline is slightly
  *weaker* on acc@5 (0.275 vs 0.28) but still wins the QA comparison on both
  metrics (0.11 vs 0.00, 0.275 vs 0.20). The 90% target is still not reached by
  any model. No conclusion in the report changes; the corrected notebook is
  simply the honest version of the same benchmark.

## 5. Open items for later phases

1. Phase 12/22: adopt the corrected notebook as the final notebook (40 cells, 0
   markdown, 0 comments); replace the staged `results_summary.csv` with the
   corrected run's CSV (only the popularity-baseline row changes) and
   `qa_summary.csv` (only the TF-IDF acc@5 changes, 0.28 → 0.275); replace
   fig06 with the corrected run's fig06; update report §3.1/§4.1 (best model
   selected by validation MRR; baseline tie-break stated), §4.4 (TF-IDF acc@5
   0.275, 55/200) and §2.6 (description-mention counts 344/137/19).
2. Phase 6: note the CV's reduced-epoch asymmetry (C-07) and the CV/test overlap
   in the validation discussion; consider a same-epoch CV for DistMult/ComplEx
   as a sensitivity check.
3. Phase 8: verify every report number against the *corrected* run (§4 table);
   the §4.1 "about 0.0017" random baseline is a fair approximation (true value
   ≈ 0.00183) — keep the "about".
4. Phase 5: the GNN prototype claim (C-06) and the head-self / rare-group
   interpretations (C-11) remain interpretations, not measured facts — keep
   them labelled as such.

---
*Phase 3 code audit complete. Original notebook and all 54 original files verified
byte-identical after every run (54/54 md5 OK). The headline numbers TransE test
MRR 0.0741 / Hits@10 0.2383, CV 0.0596 ± 0.0003, QA 0.00/0.20 vs 0.11/0.28
reproduce exactly; the corrected notebook fixes test-set model selection, the
popularity tie-break, and the edge-description lookup, changing only the
popularity baseline (0.0339) and TF-IDF acc@5 (0.275). Corrected notebook
executed cleanly (40 cells, 989.6 s, 0 errors); fig01–fig05 are md5-identical
to the staged set.*
