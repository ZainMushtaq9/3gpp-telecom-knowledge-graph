# Phase 12 Verification Log — Project 68 (3GPP Telecom KG, Release 19)

- **Date:** 8 December 2026
- **Worker:** Phase 12 subagent (session `14f62a24-9be3-4704-b512-29af09e4bf6a`)
- **Plan executed:** Phase 11 reviewer simulation (`phase11_reviewer_simulation.md`), §4.3 MUST-FIX M1–M12, §4.4 SHOULD-FIX S1–S9, §4.7 reframed title/scope, §6 contribution sentence
- **Target venue:** IEEE Access (fallback Semantic Web Journal; stretch IEEE Network only after S1, S2, S3 — not attempted)
- **Submission status:** NOTHING SUBMITTED anywhere. Corrected report states "NOT SUBMITTED".

## 1. Final notebook — format and execution verification

**Source notebook:** `working/68/final/68-final.ipynb`
**Executed run:** `working/68/final_run/68-final-run.ipynb`
**Run log:** `working/68/phase12_reexec_final_log.txt` (status, runtime, counts, errors)
**Run stdout:** `working/68/phase12_reexec_final_stdout.txt` (per-cell start lines + kernel warning)

- Format (verified programmatically with nbformat + tokenize + ast, on BOTH the source and the executed run): **49 code cells, 0 markdown cells, 0 comments, 0 docstrings.**
- Execution: **SUCCESS. Runtime 4,382.0 s (73.0 min). Execution counts 1–49 sequential. Errors: [].** Kernel python3 (`~/workspace/venv_nb/bin/python`).
- Inline-image count in the executed notebook: **0** (same as the corrected run, which also has 0 — the notebook saves figures to files with `savefig` and does not display them inline; the 11 figures exist as files, see §4).
- Cell 49 prints "PHASE 12 FINAL NOTEBOOK COMPLETE". Total elapsed inside the notebook: 4,363.0 s (the 19 s difference to the run log is kernel startup/teardown).
- Base cells 1–40 reproduce the corrected run: `results_summary.csv` and `qa_summary.csv` in `final_run/` are **byte-identical** to `reexec_corr/` (verified with `diff`).
- **Runtime-restart incident:** the FIRST final-run attempt (started 12:57 UTC, session `proc_fac279984565`) was killed by a runtime restart after ~53 min, during the S1 cell (cell 47). It had completed through cell 44 (qa_per_question.csv written 13:18 UTC); no `phase12_arms_summary.json` and no fig07–fig11 existed. Its stdout was lost (Python buffering; exec log empty). Recovery: re-ran from scratch (no stitching — a full clean run is required and was obtained). Before the re-run, `run_final.py` was hardened: per-cell timeout 3600 s → 7200 s, and an `on_cell_execute` checkpoint callback that writes the notebook after each cell. NOTE on the stdout log: nbclient's `on_cell_execute` fires when a cell STARTS, so the "CELL N DONE <t> s" lines in `phase12_reexec_final_stdout.txt` are cell-START times, not completion times; the run log's total runtime (4,382.0 s) is the authoritative duration.

## 2. Headline-number reproduction check (final run vs corrected run vs staged)

| Number | Final run (68-final-run) | Corrected run | Staged (original) |
|---|---|---|---|
| TransE val MRR | 0.0768 | 0.0768 | — |
| TransE test MRR | 0.0741 | 0.0741 | 0.0741 |
| TransE test H@10 | 0.2383 | 0.2383 | 0.2383 |
| TransE test H@1 | 0.0035 | 0.0035 | 0.0035 |
| TransE CV MRR | 0.0596 ± 0.0003 | 0.0596 ± 0.0003 | — |
| DistMult test MRR | 0.0170 | 0.0170 | 0.0170 |
| ComplEx test MRR | 0.0181 | 0.0181 | 0.0181 |
| Popularity (cleaned) MRR / H@10 | 0.0339 / 0.0641 | 0.0339 / 0.0641 | 0.2481 (full graph, inflated) |
| Popularity (cleaned) H@1 / H@3 | 0.0164 / 0.0352 | — (not computed before) | — |
| TF-IDF QA acc@1 / acc@5 | 0.11 / 0.275 | 0.11 / 0.275 | 0.11 / 0.275 |
| KG QA acc@1 / acc@5 | 0.00 / 0.20 | 0.00 / 0.20 | 0.00 / 0.20 |

- **S3 refit reproduces the headline exactly** (val 0.0768, test 0.0741, H@1 0.0035, H@10 0.2383). No deviation to investigate.
- Proximity/shuffled controls reproduced in-notebook (S3): proximity 0.0721, shuffled mean 0.0754 (0.0764/0.0736/0.0762), true−proximity +0.0021 [0.0008, 0.0035].
- Head-self reproduced: 1,254/1,280 tail queries (98.0%), 1,253/1,280 head queries (97.9%).

## 3. MUST-FIX disposition — 12/12 DONE

| # | Item (Phase 11 §4.3) | Disposition |
|---|---|---|
| M1 | Corrected headline numbers (popularity 0.0339, TF-IDF acc@5 0.275, 344/137/19 description mentions) | DONE — report §4.1 table + §4.4; popularity H@1/H@3 added from final run (0.0164/0.0352). |
| M2 | Proximity/shuffled controls beside every headline | DONE — abstract, §4.1, §5, §7, §4.7.1 (S3 in-notebook re-run). |
| M3 | Head-self 98% + H@1 inversion | DONE — §4.1, §4.6, §7, §4.7.1/§4.7.5. |
| M4 | Validation-MRR selection + qualified "best" + winner's curse 0.0000 | DONE — §3.2, §4.1, §6. |
| M5 | "Unlearnable by construction" rewrite (unseen-relation TransE 0.0919) | DONE — §3.1, §4.3, §6; S5 designed arm now measures it (0.0595). |
| M6 | Full reference list from Phase 4 §8 only + "first verified" with its three qualifications | DONE — report References: 22 items, all from the approved set (dataset @dataset record with HF URL, five model papers, Dettmers + Toutanova (no arXiv ID/DOI, as required), Kadlec/Ali/Rossi, KG-RAG, SPECTRA, SEM-RAG, TelcoAgent, TeleQnA, TSpec-LLM, SPEC5G, HotpotQA, MetaQA, EmbedKGQA). No citation from memory; no DOI invented for Toutanova & Chen 2015; no Kaggle URL; no paper cited for the dataset. "First" qualified as "as far as search can establish (audit-verified, not peer-reviewed; the Kaggle Code-tab check is pending)" in abstract, §1, §7; novelty scope vs KG-RAG/SPECTRA stated in §1. |
| M7 | QA wording: p-values, first-hop 47/200, description advantage, coverage 76.8% | DONE — §4.4, §4.7.4; McNemar p = 4.8e-07 / 0.0400 recomputed in-notebook from saved per-question outcomes. |
| M8 | Scoped 90% gate ("with these six models as configured") | DONE — abstract, §4.1, §4.3, §5, §6, §7; S1/S2 outcomes added (§4.7) so the scope is no longer "unmeasured". |
| M9 | CV wording (sample std, overlap, second split 0.0646, same-epoch CV) | DONE — §3.3, §4.2, §6. |
| M10 | Rewrite remaining overreaching sentences O-1–O-8, O-13, O-16, O-18 (Phase 9+10 §21 wordings) | DONE — O-1 id-level provenance only (§1, §2.6); O-2 Rel-13 401 softened ("could not be downloaded in this work; the 401 was not re-verified live", §2.3); O-3 mirror "appears to be…; file-level identity was not byte-verified" (§2.3); O-4 "105 downloads" deleted (§2.4); O-5 entities.json precision (§2.6); O-7 "100% ready" replaced (§2.7); O-13 loss label "tail plus head directions summed" (§4.1); O-16 rare>mid candidate-tail explanation dropped, r = 0.008 (§4.5); O-18 inflation scoped to popularity baseline, embedding models unmeasured (§5); 1,402 s runtime replaced by re-execution times 998.3/989.6 s + final 4,382.0 s (§6); random baseline exact 0.00183 (§4.1); GNN LR 0.05 attributed to the build log (§3.2); TF-IDF arm labelled a replacement, not the planned RAG comparison (§3.4). |
| M11 | CIs everywhere (group CIs, per-relation CIs, paired CIs) | DONE — §4.1, §4.5 (10,000-resample query-level CIs, audit-computed), §4.7.1 (paired bootstrap). Fig09 error bars use 200 resamples from the final notebook (wider); the difference is labelled in the Figure 9 caption. |
| M12 | Numbered figure captions stating n, set, run; 300 dpi | DONE — all 11 figures carry numbered captions with n/set/dpi; all 11 PNGs verified 300 dpi via PIL (see §4). |

All 20 overreaching sentences (Phase 9+10 §21 O-1…O-20) corrected in the report; RE-GCN/TLogic names deleted (no verified reference — never invented); the 16-reference list rebuilt as a 22-reference list (16 required + TeleQnA, TSpec-LLM, SPEC5G, HotpotQA, MetaQA, EmbedKGQA); licence CC BY-NC 4.0 disclosure kept; "NOT SUBMITTED" stated; target venue IEEE Access.

## 4. Figure verification

All 11 PNGs in `working/68/final/figures/` (copied from `final_run/figures/`), verified with PIL:

| Figure | Size (px) | DPI | Kind |
|---|---|---|---|
| fig01_entity_types.png | 3000×1500 | 299.9994 | regenerated, 300 dpi |
| fig02_relations.png | 3000×1500 | 299.9994 | regenerated, 300 dpi |
| fig03_degree_distribution.png | 3000×1500 | 299.9994 | regenerated, 300 dpi |
| fig04_hub_edges.png | 2100×1500 | 299.9994 | regenerated, 300 dpi |
| fig05_model_comparison.png | 3000×1500 | 299.9994 | regenerated, 300 dpi (now includes popularity baseline; title carries n = 2,560) |
| fig06_qa_comparison.png | 2400×1500 | 299.9994 | regenerated, 300 dpi (title carries n = 200) |
| fig07_rank_distribution.png | 3000×1500 | 299.9994 | NEW kind: rank distribution |
| fig08_proximity_controls.png | 2400×1500 | 299.9994 | NEW kind: proximity comparison |
| fig09_per_relation.png | 3000×1800 | 299.9994 | NEW kind: per-relation MRR with bootstrap CIs |
| fig10_qa_first_hop.png | 2400×1500 | 299.9994 | NEW kind: QA first hop |
| fig11_second_split.png | 2400×1500 | 299.9994 | NEW kind: second/repeated split |

Cell 48 of the final notebook prints the same inventory (sizes + dpi). All 11 figures are referenced once each in `REPORT-corrected.md` with numbered captions.

## 5. SHOULD-FIX disposition

| # | Item | Disposition |
|---|---|---|
| S1 | Tuned PyKEEN arm (TransE, ComplEx, ConvE; small grid; same-epoch CV) | **DONE — RAN.** See §6 below. Best: TransE dim 64, lr 0.01, softplus loss — val 0.0784, test MRR 0.0766, H@10 0.2594; CV [0.0649, 0.0657, 0.0666], mean 0.0657, sample std 0.0009. All 9 configs ran, 0 errors. |
| S2 | Text-augmented arm | **DONE — RAN.** Text-only TF-IDF MRR 0.1342, H@10 0.3531; blended (per-query z-scored TransE + text) MRR 0.1544, H@10 0.4230, H@1 0.0; TransE alone 0.0741. 1,015/4,977 cleaned entities (20.4%) have empty descriptions. |
| S3 | Relation ablation (proximity/shuffled controls as designed experiment) | **DONE — RAN in-notebook (cell 41).** Refit reproduces 0.0741; proximity 0.0721; shuffled mean 0.0754; paired bootstrap true−proximity +0.0021 [0.0008, 0.0035]; head-self 98.0%/97.9%; per-degree MRR table computed (see §7). |
| S4 | Repeated splits | **DONE — RAN (cell 42).** Seed 7 test 0.0793 (val 0.0757, best epoch 70, proximity 0.0787); seed 2026 test 0.0730 (val 0.0751, best epoch 50, proximity 0.0720); four splits [0.0741, 0.0646, 0.0793, 0.0730], mean 0.0727, sample std 0.0061, range 0.0147. Audit seed 123 value (0.0646) labelled audit-computed, not rerun. |
| S5 | Held-out-relation and held-out-entity arms | **DONE — RAN (cell 43).** Held-out relations actually used: apply, contain, enable, include, involve (first 5 by relation index with train count ≥100, excluding Condition) — NOT provide/require as the plan draft listed; the executed list is what is reported. Held-out-relation test MRR 0.0595, H@10 0.2292 (n = 120). Held-out-entity test MRR 0.0048, H@10 0.0036 (n = 418, 32.7% of test set). |
| S6 | QA per-question outcomes saved (paired test possible) | **DONE — RAN (cell 44).** `qa_per_question.csv`, 200 rows, 14 columns; rerun reproduces KG 0.00/0.20 and TF-IDF 0.11/0.275; McNemar exact p = 4.768e-07 (acc@1) and 0.039986 (acc@5) computed in-notebook. |
| S7 | Calibration arm | **DONE — RAN (cell 45).** Mean top-1 prob 0.0011, mean true-entity prob 0.0005; median rank 425, mean rank 1,093.8; Hits profile 9/245/356/161/87/849/853. Decile reliability table has a single populated bin (all 2,560 queries in the 0.0–0.1 decile). |
| S8 | Kaggle Code-tab live check for the "first" claim | **PARTIAL — NOT EXECUTED live.** Web search 8 Dec 2026 found no Kaggle notebook on this dataset (only HF mirrors `otellm/telecom-kg-rel19`, `KU-DFI/telecom-knowledge-graph-rel19`, `lmcmahi/telecom-kg-rel19` and the `Riteesh2k6/Telecom-RAG-Resources` catalog, which lists the dataset for RAG indexing with no modelling). The Kaggle Code-tab itself was NOT read — no live browser is available to this subagent. The "first" claim stays qualified as "as far as search can establish (Code-tab check pending)" in the report. Residual for Phase 22. |
| S9 | Rel-13 401 live re-verification + per-degree MRR table | **PARTIAL.** Per-degree MRR table DONE (cell 41, see §7). The 401 half NOT re-verified live: the HF page `otellm/3gpp_knowledgeGraph` fetched 8 Dec 2026 shows gated access ("You need to agree to share your Hugging Face information to access this dataset") and confirms 12,800 nodes / 9,970 edges; no download was attempted (needs auth). The report §2.3 carries the live-page observation. Residual for Phase 22. |

NICE-TO-HAVE (§4.5) and CANNOT-FIX (§4.6, X1–X6) items are disclosed in the report's Limitations (§6), never claimed away.

## 6. S1 install attempt — exact outcome

- Pre-check: `torch` and `PyKEEN` were ABSENT from `~/workspace/venv_nb/bin/python` at task start. Disk 49 GB free.
- ONE genuine CPU-only install attempt, run detached (session `proc_1809d7653c99`, completed, exit 0):
  - `pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu` → exit 0, torch **2.15.0+cpu**
  - `pip install --no-cache-dir pykeen` → exit 0, PyKEEN **1.11.1**
  - Disk after install: 48 GB free (never near the 10 GB abort threshold).
  - Logs: `working/68/s1_install_log/` (`pip_torch.log`, `pip_pykeen.log`, `versions.txt`).
- Scratch tests (before embedding the arm):
  - Test 1 (`s1_scratch_test.py`): PyKEEN `pipeline` works; 5-epoch TransE wall 13.7 s; BUT default `TriplesFactory.from_labeled_triples` with entity/relation mapping **DROPS triples with unseen entities/relations** (542/1,290 val and 564/1,280 test triples filtered out) — unacceptable for a fair comparison.
  - Test 2 (`s1_scratch_test2.py`): building factories from `mapped_triples` tensors with the full mapping keeps all triples (10,344/1,290/1,280, asserted). `pipeline` requires a testing factory (testing=None raises ValueError). TransE 10 epochs with early stopper: wall 46.6 s; my own filtered eval val MRR 0.0045 / test MRR 0.0056 — low because PyKEEN default uses 1 negative per positive vs the notebook's 1,023 in-batch negatives. ConvE 5 epochs trained fine (~4.6 s/epoch) but MY `filtered_eval` with chunk 512 **crashed with OOM (tried to allocate 27 GB)** in ConvE's `score_t` — fix adopted: evaluate in chunks of 32. ConvE warns it should be trained with inverse triples (`create_inverse_triples=True`).
- Final-notebook S1 arm (cell 47): full-mapping factories, my own filtered eval on all 1,280 test triples (notebook protocol), chunk 32, 9 configs × 100 epochs with early stopper (frequency 10, patience 2, val MRR). All 9 configs ran, 0 errors, 0 dropped test triples. Full grid in report §4.7.7. Headline S1 numbers: best TransE softplus val 0.0784 / test 0.0766 / H@10 0.2594; CV mean 0.0657 ± 0.0009 (sample std). PyKEEN default margin-loss TransE scores only 0.0357 — the loss function, not the framework, decides the number. ConvE 0.0043 confirms the inverse-triples mapping is aligned (not ~0.000x).

## 7. Per-degree MRR table (S3, cell 41 — open item from the plan, now computed)

Target-entity train degree, TransE refit, n = 2,560 queries: degree 0: n = 594, MRR 0.0109; 1–2: n = 564, MRR 0.1186; 3–5: n = 392, MRR 0.1428; 6–10: n = 436, MRR 0.0746; 11–50: n = 426, MRR 0.0547; 51+: n = 148, MRR 0.0314. Not monotone: mid-degree (3–5) best, unseen near-random, most-connected worst among seen entities.

## 8. Reconciliations recorded (no numbers hidden)

1. **Description counts, case sensitivity.** The audit's counts (gold description names the answer 157/200; TF-IDF acc@5-correct named in a retrieved description 46/55) use **case-insensitive** substring matching. The final notebook's S6 cell uses **case-sensitive** matching and gets 150/200 and 44/55. The 7- and 2-question differences are answers whose name differs from the description only by case (verified by reading `phase9_10_refit_qa.py:263-264` and `phase9_10_followup.py:190-199`, which lowercase both sides). Both definitions are stated in the report (§4.4, §4.7.4); the audit's case-insensitive numbers are the ones carried in the abstract and §7.
2. **Per-relation CIs, resample count.** Report §4.5 table uses 10,000-resample query-level bootstrap CIs (audit-computed). Figure 9's error bars use 200 resamples from the final notebook (cell 48) — point estimates identical, intervals wider. Labelled in the Figure 9 caption.
3. **Split mean.** Four-split mean is 0.0727 as computed from the unrounded float MRRs (notebook + JSON); the mean of the 4-decimal rounded values would be 0.0728. The report uses 0.0727 (the executed value).
4. **S5 held-out relations.** The executed list is apply/contain/enable/include/involve (first 5 by relation index, train count ≥100, excluding Condition). The plan draft's "provide, require" were not in the first 5 by index. The report lists the executed list with train counts.
5. **S1 CV.** The PyKEEN best config's CV mean (0.0657) is above the notebook TransE CV (0.0596); both are reported, not averaged or merged.

## 9. Originals unchanged

`md5sum -c working/68/post_run_md5.txt` run from `~/workspace/kaggle-original/68-3gpp-telecom-kg/` on 8 Dec 2026 — result: **54/54 OK, 0 FAILED, exit code 0.** Every original file is unchanged, including the original notebook, report.md/docx/pdf, staged figures, results_summary.csv, qa_summary.csv, and the data directory (GraphML, chunks, entities.json, READMEs, HF cache metadata).

## 10. Deliverables (all under `~/workspace/master-research-audit/working/68/final/` unless stated)

- `68-final.ipynb` — final notebook source (49 code cells, 0 md / 0 comments / 0 docstrings).
- `../final_run/68-final-run.ipynb` — executed run (49/49, 0 errors, 4,382.0 s).
- `REPORT-corrected.md` — corrected report, 391 lines, zero placeholders, 22 references, all 11 figures referenced with numbered captions.
- `results_summary.csv`, `qa_summary.csv` — corrected-run CSVs + `provenance` column stating the run (`phase12_final_run_2026-12-08`, 49 cells, SUCCESS, 4,382.0 s; base cells reproduce the corrected run byte-identically).
- `qa_per_question.csv` — 200 rows, 14 columns (S6).
- `phase12_arms_summary.json` — all arm numbers (S1–S7, per-degree table, popularity H@1/H@3).
- `figures/` — fig01–fig11, all 300 dpi.
- `../phase12_reexec_final_log.txt`, `../phase12_reexec_final_stdout.txt` — run records.
- `../phase12_verification_log.md` — this file.
- `../build_final.py`, `../run_final.py`, `../patch_build_s1.py` — build/run scripts (run_final.py hardened: timeout 7200 s, per-cell checkpoint writes).
- `../s1_install_log/` — pip logs + versions; `../s1_scratch_test.py`, `../s1_scratch_test2.py` — scratch tests.

## 11. Residuals carried to Phase 22

1. **S8 Kaggle Code-tab live check** — not read (no live browser for this subagent). "First" claim stays qualified. Needs a live-browser check of the Kaggle Code tab for this dataset.
2. **S9 Rel-13 401 re-verification** — download error not re-verified (needs HF auth); live page confirms gating + 12,800 nodes / 9,970 edges. Needs an authenticated re-check or a disclosure that it stands on the 8 Dec 2026 page fetch.
3. **First final-run attempt killed by a runtime restart** — recovered by a full from-scratch re-run (SUCCESS, 4,382.0 s). No data lost: the re-run reproduces the corrected run byte-identically and all arms ran. The hardened `run_final.py` (timeout 7200 s, per-cell checkpoint writes) is kept for future re-runs.
4. **Inline-image count 0** in the executed notebook (figures are files, not inline displays) — matches the corrected run's pattern; if a future phase wants inline figures, the figure cells need `plt.show()` calls.
5. **Section 18 NOT VERIFIED** — Phases 13–15 / 22 not run; unchanged by this phase.
