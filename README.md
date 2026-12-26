# Project 68 — Link Prediction and Two-Hop Question Answering on the 3GPP Release 19 Telecom Knowledge Graph: A First Benchmark and a Measured Negative Result

**Delivery folder:** `~/workspace/master-research-audit/Project_68_3GPP_Telecom_KG/Alg/`
**Audit:** Master Research Audit, Project 68 (Scope B — Journal builds 66–73). Phases 1–12 + 22 complete; this folder is the Phases 13/14/15 delivery (final structure, quality control, packaging).
**Author:** Muhammad Zain Mushtaq
**Dataset:** Hugging Face `GSMA/telecom-kg-rel19` — the 3GPP Release 19 telecom knowledge graph published by GSMA Open Telco, developed by the Khalifa University Research Institute for Digital Future (KU-DF), extracted from Release 19 specifications by a language-model pipeline. As published: 21,540 nodes / 31,718 edges. Cleaned (this work): **12,914 triples / 4,977 nodes / 611 relations**. Split (leakage-free, grouped by undirected pair, seed 42): **train 10,344 / validation 1,290 / test 1,280 triples**; each test triple scored in both directions, so 2,560 queries. Every headline dataset count reproduces exactly from disk (Phase 2).

## Headline results

**Final notebook (delivered run, 8 Dec 2026 — verified, primary):**

- **TransE (dim 64, fixed configuration, selected by validation MRR), test MRR 0.0741 (bootstrap 95% CI [0.0685, 0.0799], n = 2,560 queries), Hits@10 0.2383, Hits@1 0.0035** — validation MRR 0.0768. The 0.90 test target was **not** reached by any of the six models as configured.
- **Three-fold cross-validation MRR 0.0596 ± 0.0003** (sample std) — but the CV folds overlap the main test set, so the CV is a procedure check, not an independent confirmation; a second split scores TransE at 0.0646 (Δ −0.0095).
- **Popularity baseline (cleaned): MRR 0.0339**, Hits@10 0.0641, Hits@1 0.0164, Hits@3 0.0352. The full-graph popularity baseline (0.2481) is a marker-node artefact only and is never quoted as a baseline.
- **The relation labels contribute ~0.002 MRR points:** a relation-free entity-proximity ranking scores 0.0721 and a shuffled relation scores 0.0754 against TransE's 0.0741 (true − proximity +0.0021 [0.0008, 0.0035]). The top-1 prediction is the query entity itself in 98% of test queries (head-self 1,254/1,280 tail, 1,253/1,280 head). The headline is Condition-driven (Condition 0.0888 vs non-Condition 0.0628). This is a benchmark of entity proximity on an extraction graph, **not** a telecom QA system, **not** a deployment, **not** evidence of relation learning.
- **Two-hop QA (200 questions): KG method 0.00/0.20 against TF-IDF 0.11/0.275** (acc@1 / acc@5; McNemar p ≈ 4.8×10⁻⁷ at acc@1, p = 0.04 at acc@5). The first hop recovers the middle entity in only 47/200 questions, while the retrieval corpus's descriptions name the answer in 157/200 (case-insensitive audit count) — the TF-IDF win is description-driven.
- **S1 tuned PyKEEN arm (executed in the final notebook):** torch 2.15.0+cpu + PyKEEN 1.11.1, 9 configurations × 100 epochs. Best by validation MRR: TransE dim 64, lr 0.01, softplus loss — validation 0.0784, **test MRR 0.0766**, Hits@10 0.2594 (+0.0025 over the notebook TransE); same-epoch 3-fold CV [0.0649, 0.0657, 0.0666], mean 0.0657 ± 0.0009. PyKEEN default margin-loss TransE scores only 0.0357 — the loss function, not the framework, decides the number.
- **S2 text-augmented arm (executed):** text-only TF-IDF MRR 0.1342, Hits@10 0.3531; **blended (z-scored TransE + text) MRR 0.1544**, Hits@10 0.4230, Hits@1 0.0. Still far below 0.90. 1,015/4,977 cleaned entities (20.4%) have empty descriptions.
- **S3 relation ablation (executed):** refit reproduces 0.0741 exactly; proximity 0.0721; shuffled mean 0.0754; per-degree MRR table (degree 0: 0.0109, n = 594; 1–2: 0.1186; 3–5: 0.1428; 6–10: 0.0746; 11–50: 0.0547; 51+: 0.0314).
- **S4 repeated splits (executed):** four splits [0.0741, 0.0646, 0.0793, 0.0730], **mean 0.0727**, sample std 0.0061, range 0.0147; the proximity gap replicates (+0.0006, +0.0010).
- **S5 held-out arms (executed):** held-out relations (apply/contain/enable/include/involve) test MRR 0.0595, Hits@10 0.2292 (n = 120); held-out entities (150) test MRR 0.0048, Hits@10 0.0036 (n = 418, 32.7% of the test set). TransE generalises to unseen relations via proximity but not to unseen entities.
- **S6 QA rerun (executed):** `qa_per_question.csv` (200 rows); KG 0.00/0.20, TF-IDF 0.11/0.275 reproduced; first hop 47/200; conditional acc@5 0.6596/0.0588.
- **S7 calibration (executed):** mean top-1 probability 0.0011, mean true probability 0.0005; median rank 425, mean rank 1,093.8; Hits profile 9/245/356/161/87/849/853; all queries in the lowest probability decile.

**Qualifications (read before quoting any headline):** the ranking is robust but the absolute level is not — the second split costs −0.0095 MRR (~3 bootstrap SEs) and the four-split spread is 0.0147. DistMult (0.0170) and ComplEx (0.0181) are near-random (median rank 2,448/2,295; ~75% of queries beyond rank 1,000). On Hits@1 the model selection inverts: ComplEx 0.0109 > TransE 0.0035. The 90% gate is a six-fixed-configurations claim only (best upper bound 0.0799; the structural cap is ~0.95, not below 0.90) — no tuning, no ConvE/TuckER, no text-augmented model beyond the S2 blend was tried in the original notebook. Model selection used the held-out test set in the original notebook (procedurally wrong; outcome-neutral on MRR — winner's curse 0.0000, TransE argmax in 10,000/10,000 bootstrap resamples, val/CV selection picks the same winner — but disclosed, and the test set is therefore spent on selection and cannot be re-used as a clean hold-out: CANNOT-FIX). The graph is 611 relations, 420 of them with five or fewer training triples, and a single relation (Condition) carrying 43.7% of the cleaned triples. The train graph is 653 components, largest 52.9%; 68.75% of test triples touch a train-degree-≤2 entity. Three of the dataset's own claims do not hold as stated: the 896,453 "text chunks" contain no text at all, the 6,044-entry entity mapping holds no entity information, and the licence in the README disagrees with the metadata tag (see below). The planned cross-release comparison against the Rel-13 graph could not be built because that graph is gated and its licence forbids publishing derived results.

## The four Phase 12 reconciliations (one paragraph each — these are the numbers as executed)

1. **Description counts, case-insensitive audit vs case-sensitive notebook.** The audit counts are case-insensitive: descriptions name the answer in 157/200 questions and the description advantage is 46/55. The final notebook counts case-sensitively: 150/200 and 44/55. Both are correct for their own convention; the paper states the convention beside each number.
2. **fig09 error bars, 200 vs 10,000 resamples.** The fig09 (per-relation) error bars use 200 bootstrap resamples; the §4.5 table's intervals use 10,000. Different resample counts for figure vs table, same method; the paper states both.
3. **Split mean 0.0727.** The four-split mean in the executed S4 arm is 0.0727 (sample std 0.0061) — this is the executed value; any earlier draft value is superseded.
4. **S5 held-out relation list.** The executed held-out relations are **apply / contain / enable / include / involve** — not the plan draft's provide/require. The paper and the arms summary use the executed list.

## Licence — READ BEFORE SUBMISSION

The dataset licence is **CC BY-NC 4.0 as resolved (governing)** — the README body, written by the dataset authors, states CC BY-NC 4.0 with attribution required and no commercial use. The Hugging Face **metadata tag states CC BY 4.0, which disagrees**. This work treats CC BY-NC 4.0 as governing because it is the more restrictive, author-stated licence; all use here is research and non-commercial, with attribution. The discrepancy is disclosed in the paper (§2.2, §8) so that a reader does not rely on the metadata alone. **The paper is NOT SUBMITTED** (stated in both paper outputs). Target venue: *IEEE Access* — verified: published Alam et al. 2022 LM-guided KGE link prediction (DOI 10.1109/ACCESS.2022.3191666), Nayyeri et al. 2021 weighted-triples link prediction (DOI 10.1109/ACCESS.2021.3105183), Sadeghi et al. relational-pattern link-prediction benchmarking, and Tree-KGQA. Fallback: *Semantic Web Journal* — verified (Bonte et al. KG-comparison benchmarking; Portisch & Paulheim RDF2vec evaluation; Nguyen et al. ConvKB link prediction). Stretch: *IEEE Network* — verified (TeleQnA, Maatouk et al. 2025) — only after S1, S2, S3 exist (all three now exist). No impact factors are stated (not verified). Framed as a benchmark paper reporting a measured negative result, NOT a telecom QA system, NOT a deployment, NOT evidence of relation learning.

## Review outcome (Phase 11)

Three simulated reviewers, consolidated verdict **MAJOR REVISION** — R1 Methods/Statistics: MAJOR REVISION; R2 Domain/Telecom-KG: REJECT as a telecom QA / relation-learning paper, MAJOR REVISION as a benchmark paper; R3 Reproducibility/Clarity & Journal Editor: MAJOR REVISION. Unanimous: not acceptable as submitted. Revision plan: MUST-FIX 12, SHOULD-FIX 9, NICE-TO-HAVE 6, CANNOT-FIX 6 (33 total). Phase 12 implemented MUST-FIX 12/12 and executed SHOULD-FIX 7/9 (S1–S7); S8 and S9 are PARTIAL (see Residuals). A text-only revision without S1 would have turned R1's and R2's verdicts to Reject; S1 ran, so the consolidated MAJOR REVISION condition is met.

## What is in this folder

| File | What it is |
|---|---|
| `68-final.ipynb` | **The EXECUTED final notebook** (2,475,273 B): 49 code cells, 0 markdown, 0 comments, 0 docstrings; exec 1–49 sequential, 0 errors, 0 inline images; delivered run 4,382.0 s (Phase 12). Byte-identical (md5 `43b68f7d32cd7fe47d6edece12d09b72`) to `working/68/final_run/68-final-run.ipynb`. |
| `Project_Final_Report.docx` | Final research paper, DOCX (900,855 B): 14,383 words (content model), 14 sections, 12 tables, 11 figures, 22 references. |
| `Project_Final_Report.pdf` | Same paper, PDF (1,237,316 B, 38 pages, A4, WeasyPrint 70.0). DOCX and PDF were built from one content model, so they cannot drift; Phase 22 cross-check PASS, 0 numeric mismatches over 287 key numbers; this phase's 65-number spot-check also 0 deltas (see `Verification_Checklist.md` §2). |
| `REPORT-corrected.md` | The Phase 12 corrected report (71,727 B, 391 lines) — the paper's source text. Byte-identical to `working/68/final/REPORT-corrected.md`; 0 placeholders; 22 references. |
| `results_summary.csv` | Consolidated results table (1,648 B, 6 data rows + header: 6 models) with a **provenance column on every row** (`phase12_final_run_2026-12-08: 68-final-run.ipynb (49 cells, SUCCESS, 4382.0 s); base cells 1-40 reproduce the corrected run (68-corrected-run.ipynb) byte-identically`). The provenance column is part of the deliverable — do not strip it. |
| `qa_summary.csv` | QA results table (518 B, 2 data rows + header: KG method vs TF-IDF) with the same **provenance column** on every row. |
| `qa_per_question.csv` | Per-question QA outcomes (18,536 B, **200 data rows** + header, S6 arm: kg_correct_1/5, tfidf_correct_1/5, first-hop rank, description-advantage flags). Note: `wc -l` reports 214 physical lines because some quoted fields contain embedded newlines; the logical row count is 200 (verified with a CSV parser). |
| `phase12_arms_summary.json` | Phase 12 validation-arm summary (4,755 B): headline + S1–S7 numbers in machine-readable form (S1 PyKEEN 9 configs, S2, S3 per-degree table, S4 splits, S5 held-out arms, S6 first-hop, S7 calibration). |
| `graphs/` | The 11 figures (fig01–fig11, PNG, 300 dpi), byte-identical to the Phase 12 verified figures. The folder is named `graphs/` per the 66 delivery precedent; the working folder calls them `figures/`. |
| `phase2_dataset_audit.md` | Phase 2 — dataset authenticity & quality audit (every headline count reproduces exactly from disk; licence resolved CC BY-NC 4.0; verdict PASS WITH QUALIFICATIONS; 4 Major / 1 Minor / 6 Info findings). |
| `phase3_code_audit.md` | Phase 3 — notebook code audit (original re-executed 998.3 s, 40/40, 0 errors, all staged deliverables byte/md5-identical; corrected notebook built + re-executed 989.6 s, 40/40, 0 errors — only the popularity baseline 0.0339 and TF-IDF acc@5 0.275 change; 3 Major / 3 Minor / 6 Info). |
| `phase4_novelty.md` | Phase 4 — research gap & novelty (29 sources; novelty E Strong / C, F, G, H Moderate / rest Weak or None; closest prior work KG-RAG (Yuan et al.) — TransE-style link prediction on its own telecom KG, no MRR reported; 21 banned claims; 10 open items, Kaggle Code-tab check highest priority). |
| `phase5_6_model_validation.md` | Phases 5+6 — model & technology audit + training/validation verification (KEEP TransE with qualifications; 8-check tally 4 PASS / 3 qualified PASS / 1 PARTIAL / 0 FAIL; check 5 CV/test overlap PARTIAL; leakage 0/0 verified independently; 90% gate confirmed failed, upper bound 0.0799; 0 Critical / 4 Major / 10 Minor). |
| `phase7_8_graphs_consistency.md` | Phases 7+8 — graph audit + report/notebook consistency audit (fig01–fig05 verify exactly; fig06 FAILS — plots staged TF-IDF acc@5 0.28, corrected 0.275, 1-pixel bar difference; corrected fig06 staged; 799 numeric tokens traced in 33 groups, 18 mismatched tokens, 7 distinct corrected values; no reference list at all — 16 required references listed; 1 Critical / 6 Major / 12 Minor, 19 total). |
| `phase9_10_domain_robustness.md` | Phases 9+10 — domain review + statistical robustness (benchmark is an honest measurement of entity proximity on an extraction graph; headline numbers statistically solid but split-sensitive and calibration-free at rank 1; proximity 0.0721 / shuffled 0.0754; head-self 98%; second split 0.0646; winner's curse 0.0000; 0 Critical / 9 Major / 10 Minor / 4 Info, 23 total; 20 verbatim overreaching sentences catalogued). |
| `phase11_reviewer_simulation.md` | Phase 11 — three simulated reviewers (R1 MAJOR REVISION; R2 REJECT as a telecom QA / relation-learning paper, MAJOR REVISION as a benchmark paper; R3 MAJOR REVISION) + consolidated MAJOR REVISION decision and 33 items (MUST-FIX 12 / SHOULD-FIX 9 / NICE-TO-HAVE 6 / CANNOT-FIX 6). |
| `phase12_verification_log.md` | Phase 12 — verification log for the final notebook, figures and corrected report (MUST-FIX 12/12 DONE; SHOULD-FIX 7/9 — S8/S9 PARTIAL; the four reconciliations; originals 54/54 md5 OK). |
| `phase22_crosscheck.md` | Phase 22 — DOCX↔PDF cross-check record (287 key numbers, 0 numeric mismatches; banned-claim sweep clean; 655-token source-fidelity sweep resolved; two string-count deltas proven pdftotext line-break artefacts). |
| `Verification_Checklist.md` | Phase 14 — full quality-control record (per-deliverable PASS/FAIL with measured values). |
| `README.md` | This file — delivery index. |
| `SHA256SUMS.txt` | SHA-256 checksums for every file in this folder except itself. Verify with `sha256sum -c SHA256SUMS.txt` from inside this folder. |

**Deliverable filenames:** this folder ships `Project_Final_Report.docx` / `.pdf` — the same names as Projects 58–60 and 62–66. The names were **kept as built** (they match the delivery pattern and the Phase 22 build outputs); no rename was made.

**Figures folder name:** the figures live in `graphs/` (the 58–66 delivery-pattern name), not `figures/` — the PNGs are byte-identical to `working/68/final/figures/`.

**Not shipped:** the `data` symlink in `working/68/final_run/` (points outside the delivery tree to `~/workspace/kaggle-original/68-3gpp-telecom-kg/data` — never shipped, the dataset is not part of the delivery); the unexecuted source notebook `68-final.ipynb` from `working/68/final/` (134,353 B, md5 `380a767fe57fe6e1c151128c342da34c`) — the executed copy is the deliverable; the working artefacts `build_paper68.py`, `crosscheck68.py`, `Project_Final_Report.html` and the Phase 12 execution logs (`phase12_reexec_final_log.txt`, `phase12_reexec_final_stdout.txt`) — all remain in `working/68/final/`, unedited. Nothing was excluded for carrying a wrong number (see `Verification_Checklist.md` §3 — the sweep found none in the shipped paper outputs).

## Residuals (disclosed in the paper's Section 8, not hidden)

- **S8 Kaggle Code-tab live check NOT done** — no live browser for this subagent; web search 8 Dec 2026 found no Kaggle notebook on this dataset. "First" stays qualified as "as far as search can establish (Code-tab check pending)".
- **S9 Rel-13 401 live re-verification NOT done** — needs HF auth; live page confirms gating + 12,800 nodes / 9,970 edges. Per-degree table done (S3).
- **Inline-image count 0** in the executed notebook — figures are files, as in the corrected run (the 66 precedent shipped 19 inline PNGs; 68 has none by design).
- **The four Phase 12 reconciliations** (above): description counts case-insensitive audit 157/200, 46/55 vs case-sensitive notebook 150/200, 44/55; fig09 error bars 200 vs 10,000 resamples; split mean 0.0727; S5 held-out relation list apply/contain/enable/include/involve.
- **Test set spent on selection in the original notebook — CANNOT-FIX, disclosed.** The original project selected by test MRR with no validation split; the winner's-curse bound on MRR is 0.0000 and val/CV selection pick the same winner, but the procedure cannot be retroactively un-spent.
- **No torch/PyKEEN in the ORIGINAL notebook environment** — S1 used a separately installed CPU torch + PyKEEN (torch 2.15.0+cpu, PyKEEN 1.11.1); stated in the paper.

## How to reproduce

1. Original data and notebooks are under `~/workspace/kaggle-original/68-3gpp-telecom-kg/` (never modified; pre/post-run md5 of 54 files identical — see `phase12_verification_log.md` and `Verification_Checklist.md` §5).
2. Open `68-final.ipynb` and run all cells in a clean kernel (`~/workspace/venv_nb/bin/python`: Python 3.12, NumPy, pandas, scikit-learn; S1 cell 47 additionally needs torch 2.15.0+cpu + PyKEEN 1.11.1 — ~73 min on the audit machine, delivered run 4,382.0 s). The notebook reads the original data read-only and writes only into its own run directory.
3. The paper is generated from `working/68/final/build_paper68.py` (python-docx + WeasyPrint 70.0) from `REPORT-corrected.md` + the executed final notebook; the DOCX/PDF in this folder are the Phase 22 outputs, not re-rendered here.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)

**Free tools:** [CreatorToolbox](https://zainmushtaq9.github.io/creator-toolbox/) — 65 free online tools for creators, no sign-up
