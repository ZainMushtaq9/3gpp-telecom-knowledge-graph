# Phases 5 + 6 — Model & Technology Audit and Training & Validation Verification — Project 68: 3GPP Telecom Knowledge Graph (Release 19)

- **Project:** 68-3gpp-telecom-kg (cleaned graph 12,914 triples / 4,977 nodes / 611 relations; split 10,344 / 1,290 / 1,280; 2,560 directed test queries)
- **Auditor:** Phases 5+6 worker (subagent), 8 Dec 2026
- **Inputs read:** `audit_logs/audit_log_68.md`, `working/68/phase2_dataset_audit.md`, `working/68/phase3_code_audit.md`, `working/68/68-corrected.ipynb` (all 40 cells re-read), `working/68/reexec_corr/results_summary.csv` and `qa_summary.csv` (the Phase 3 corrected run), `working/68/reexec_corr/68-corrected-run.ipynb` (executed outputs), and the staged `report.md` (used only as a comparison target, never as the source of a claimed number)
- **Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12.3, NumPy 2.5.5, pandas 3.1.1, scikit-learn 1.9.1, SciPy 1.18.1, NetworkX 3.7, matplotlib 3.11.2 (same environment as the Phase 3 re-execution). Hardware in this audit: 4 vCPUs (AMD EPYC 9D25), 7 GB RAM, **no GPU** (`nvidia-smi` not present), no torch / PyKEEN / torch_geometric installed (import fails for all three).
- **Method:** every number below was recomputed from the saved artefacts in this pass. The full notebook was **not** re-executed (Phase 3 already did it twice, ~990 s each). Instead: (A) an artefact-only script (`phase5_6_analysis.py`) replayed the split, leakage checks, CV-std convention, metric consistency, CIs and the QA construction, and replayed the TF-IDF QA baseline exactly from the GraphML; (B) a light retraining script (`phase5_6_retrain.py`, 814 s total) re-ran the corrected notebook's own cells 25–28 in-process for TransE (seeds 42/7/123; dims 32/64/128), DistMult and ComplEx (seed 42), plus ComplEx extended to 120 epochs, saving per-query ranks; (C) a same-epoch CV script (`phase5_6_cv_epochs.py`) re-ran the 3-fold CV at each model's own best epoch. No project file was written and no original was modified.
- **Headline under audit (corrected run):** TransE test MRR **0.0741**, Hits@10 **0.2383**, CV MRR **0.0596 ± 0.0003** (sample std); popularity baseline (corrected, stable tie-break) test MRR **0.0339**; two-hop QA (200 q): KG acc@1 **0.00** / acc@5 **0.20** vs TF-IDF **0.11 / 0.275**; 90% NOT reached. The staged values superseded by the corrections are quoted only beside the correction: popularity 0.0320, TF-IDF acc@5 0.28.

## 0. What this phase verified, in one paragraph

The corrected model comparison is arithmetically honest and independently reproducible where it can be re-run: refits of TransE, DistMult and ComplEx from the corrected notebook's own code reproduce the corrected run **exactly** (TransE test MRR 0.0741385…, DistMult 0.0169524…, ComplEx 0.0180783… — identical to full precision), the TF-IDF QA baseline replays exactly (22/200 acc@1, 55/200 acc@5), the split replays exactly with **0** train/test triple overlap and **0** reverse leakage, and every reported Hits@k rate is consistent with an integer count and with its reported MRR. TransE's win is real, not a small-test-set artefact: the exact paired-bootstrap 95% CI for TransE − DistMult is **[0.0505, 0.0641]** and for TransE − ComplEx **[0.0494, 0.0629]** (0 of 10,000 resamples ≤ 0). Three findings qualify the paper's conclusions: (a) **TransE wins on MRR and Hits@10 but is the worst of the three KGE models at Hits@1** (0.0035, 9/2,560 queries, vs DistMult 0.0102 and ComplEx 0.0109) — the win is breadth of mid-rank hits, not precision, and an MRR-only "best model" claim hides that; (b) **the QA headline "TF-IDF wins" is not statistically established at acc@5** (difference 0.075, unpaired 95% CI [−0.008, 0.158]; a paired test is impossible because per-question outcomes were not saved) and is driven by the disclosed description advantage — the gold second-hop edge description itself names the answer in **157/200** questions, and **51/55** of TF-IDF's acc@5-correct answers are named in a retrieved document; (c) **the CV is not an independent confirmation of the test numbers** — its fold validation sets are drawn from all cleaned triples and therefore overlap the main test set, and non-best models are CV'd at 20 epochs against main-run best epochs of 70/80 (the same-epoch CV in §6.3 closes the epoch half of this). No hyperparameter tuning was performed for any model, so "best" means best of six fixed configurations only.

---

# PHASE 5 — Model & Technology Audit

## 5.1 Is TransE justified as the kept model?

**Verdict: justified as the best of the six fixed configurations tried — but "best" must be qualified by metric, because TransE is simultaneously the best model on MRR/Hits@10 and the worst KGE model on Hits@1.**

Evidence (corrected run, test set, 2,560 directed queries):

| Model | Val MRR | Test MRR | Test H@1 | Test H@3 | Test H@10 | CV MRR ± std | Epochs | Best epoch |
|---|---|---|---|---|---|---|---|---|
| Popularity baseline (cleaned) | — | 0.0339 | — | — | 0.0641 | — | — | — |
| Popularity baseline (full graph) | — | 0.2481 | — | — | 0.2714 | — | — | — |
| **TransE — KEPT** | **0.0768** | **0.0741** | 0.0035 | 0.0992 | **0.2383** | **0.0596 ± 0.0003** | 40 | 20 |
| DistMult | 0.0266 | 0.0170 | 0.0102 | 0.0148 | 0.0305 | 0.0127 ± 0.0011 | 80 | 70 |
| ComplEx | 0.0263 | 0.0181 | 0.0109 | 0.0187 | 0.0301 | 0.0136 ± 0.0011 | 80 | 80 |
| RotatE | 0.0095 | 0.0047 | 0.0020 | 0.0023 | 0.0051 | 0.0043 ± 0.0011 | 30 | 10 |
| CompGCN-GNN | 0.0086 | 0.0080 | 0.0031 | 0.0063 | 0.0125 | 0.0043 ± 0.0003 | 50 | 30 |

TransE leads the runner-up by 4.1× on test MRR (0.0741 vs 0.0181) and 7.8× on Hits@10, leads on validation MRR by 2.9×, and leads on CV MRR by 4.4×. All three selection rules (val, test, CV) pick TransE, so the Phase 3 correction of the selection rule (C-01, test → val) changes nothing about the winner. The win is also not a seed artefact: TransE refit at seeds 7 and 123 scores test MRR 0.0776 and 0.0769 (§5.7), still 4× the runners-up. But the win has a shape the headline hides: TransE's Hits@1 (9 correct top-1 predictions in 2,560 queries) is **below** DistMult's (26) and ComplEx's (28), and its Hits@3 (254) is 6.7× DistMult's (38) while its Hits@1 is 0.35× DistMult's. TransE puts many true tails in ranks 2–10 and almost none at rank 1; DistMult/ComplEx put a few at rank 1 and almost nothing anywhere else. That is consistent with the demo (§6.5): TransE's top-1 prediction is the head entity itself in all 3 demo cases, i.e. its rank-1 slot is systematically occupied by a wrong answer. A paper that calls TransE "best" on MRR alone is correct; a paper that implies it is the most accurate model at rank 1 would be wrong (issue M1).

The absolute level is the honest negative result and must stay attached to the win: test MRR 0.0741 against the 0.90 target, with the exact bootstrap 95% CI [0.0685, 0.0799] — the upper bound is 0.82 below the target. No model is close, and §5.6 shows no cheap knob (dimension, seed, +40 epochs for ComplEx) moves any model materially toward it.

## 5.2 Model comparison table

Performance is the **Phase 3 corrected run** (identical to this phase's independent refits for TransE/DistMult/ComplEx, §5.3). CV is the notebook's 3-fold CV (§6.3). Ranks are by test MRR as the notebook ranks them; significance is assessed in §5.5, not in this table.

| Model | Reason for selection | Performance (test MRR / H@10 / CV MRR) | Limitations | Final decision |
|---|---|---|---|---|
| **TransE (dim 64, LR 0.005, Adam, in-batch negatives) — KEPT** | Best val, test and CV MRR; simplest model tried; only model to beat the popularity baseline on MRR | **0.0741 / 0.2383 / 0.0596 ± 0.0003**; exact bootstrap CI [0.0685, 0.0799] | Worst KGE Hits@1 (0.0035, 9/2,560); train-subsample MRR 0.3323 vs test 0.0741 (overfit verdict, §6.6); best epoch 20/40 with val MRR flat 0.0757–0.0768 across epochs 20–40; no tuning (M2) | **KEEP as the reported model, but qualify "best" as "best on MRR/Hits@10 among the six fixed configurations".** State the Hits@1 inversion beside it. |
| DistMult (dim 64, LR 0.005) | Canonical bilinear baseline | 0.0170 / 0.0305 / 0.0127 ± 0.0011; train loss falls 5.59 → 0.93 while val MRR stalls at 0.0266 | Below the popularity baseline on MRR and H@10; fits train almost perfectly yet generalises worse than TransE; best epoch 70/80 | **REJECT.** Retain as the memorisation counterfactual (§5.4). |
| ComplEx (dim 64, LR 0.005) | Canonical complex-embedding baseline; the only model whose best epoch is the maximum (80) | 0.0181 / 0.0301 / 0.0136 ± 0.0011; train loss 4.25 → 0.99 | Below the baseline on MRR and H@10; still improving at 80 — extended to 120 epochs it reaches only val 0.0268 / test 0.0189 (m1), still 4× below TransE | **REJECT.** Retain as the epoch-sensitivity case (§5.6). |
| RotatE (dim 64, LR 0.005) | Rotation-based baseline | 0.0047 / 0.0051 / 0.0043 ± 0.0011; val MRR falls 0.0095 → 0.0064 as loss falls | Worst KGE model on test MRR; below the baseline on both reported baseline metrics; best epoch 10/30 | **REJECT.** |
| CompGCN-GNN (2 layers, mult composition, DistMult decoder, LR 0.05, manual backprop) | The only message-passing model; tests whether neighbourhood signal helps | 0.0080 / 0.0125 / 0.0043 ± 0.0003; loss 12.51 → 1.53, val MRR peaks 0.0086 at epoch 30 | Below the baseline on MRR and H@10; LR 0.05 rests on an unverifiable prototype claim (C-06); a full per-relation R-GCN was not built (611 relations, 10,344 triples) | **REJECT.** Retain as evidence that message passing adds nothing on this graph at this scale. |
| Popularity baseline (most frequent tail/head per relation, train only) | The no-learning floor | Cleaned 0.0339 / 0.0641; full graph 0.2481 / 0.2714 | Tail-direction only (1,280 queries vs 2,560 for KGE — quantified as immaterial in §5.4); no H@1/H@3 computed, so DistMult/ComplEx H@1 cannot be compared with it; full-graph number is marker-node inflation, not modelling | **RETAIN as the headline baseline.** Only TransE clears it on MRR. |

## 5.3 Independent refit of TransE, DistMult, ComplEx (script B)

The corrected notebook's cells 25–28 were executed in-process (same code, same order) with the split rebuilt from the saved `cleaned_triples.npz` (seed 42). **All three models reproduce the Phase 3 corrected run exactly, to full precision:**

| Model | Corrected run test MRR | Refit test MRR | Delta |
|---|---|---|---|
| TransE (seed 42, dim 64) | 0.0741 (0.0741385…) | 0.0741385… | 0.0000000 |
| DistMult (seed 42) | 0.0170 (0.0169524…) | 0.0169524… | 0.0000000 |
| ComplEx (seed 42) | 0.0181 (0.0180783…) | 0.0180783… | 0.0000000 |

Val MRR, H@1/H@3/H@10, best epoch and the full loss trajectories also match the corrected-run outputs exactly (TransE losses 10.3286/10.2498/10.2170/10.1974 at epochs 10/20/30/40; DistMult 5.5866 → 0.9467; ComplEx 4.2535 → 0.9857). RotatE and the GNN were **not** refit in this phase — their numbers rest on the Phase 3 corrected run, which reproduced them exactly from the original notebook; that is recorded as a scope limit, not a gap in the corrected run's evidence (§6.2, check 7). Per-query ranks for the three refit models are saved (`phase5_6_ranks.npz`) and are the basis for the exact bootstrap in §5.5 and the per-relation breakdown in §5.6.

## 5.4 Baselines — is the popularity baseline fair? Is TF-IDF fair?

**Popularity baseline: fair as a floor, with two disclosed asymmetries, both quantified.**

1. *Direction asymmetry.* The baseline scores the tail direction only (1,280 queries): `pop_eval_clean` ranks the tail for each test triple, while `evaluate()` scores every test triple in both directions (2,560 queries). On a fully symmetric graph this could in principle flatter or penalise the baseline. Measured from the saved refit ranks: TransE tail-only MRR 0.0742 vs head-only 0.0740; DistMult 0.0170 vs 0.0170; ComplEx 0.0192 vs 0.0169. The two directions are near-identical (as symmetry predicts), so the asymmetry moves the comparison by ≤ 0.001 — immaterial to the 0.0402 TransE–baseline gap, but the report should state the query counts (issue m2).
2. *Missing Hits@1/H@3.* The baseline CSV row carries only test MRR and H@10, so DistMult's and ComplEx's Hits@1 advantage over TransE (0.0102/0.0109 vs 0.0035) cannot be set against any baseline value. The report already discloses this (§4.1). Computing baseline H@1/H@3 from the saved artefacts is trivial (frequency rows are deterministic given the stable tie-break) and is a Phase 12 one-liner; it was not run here because it changes no verdict — the baseline's H@1 is bounded above by its H@10 (0.0641) and the comparison that matters (MRR) is complete.
3. *The full-graph baseline (0.2481) is not a comparator at all.* It is the inflation demonstration: 52% of full-graph test triples end at REF or DEF, which popularity predicts perfectly. Its only legitimate use is the one the report gives it — showing how easily this dataset flatters a model. Any future work that does not remove the marker edges will report inflated numbers; that warning stands.

**TF-IDF baseline: fair as a lower bound, and the report's framing is honest — but the "win" is a property of the extraction, not of retrieval.**

The corpus is training-triple edge descriptions only (10,344 documents), so no test triple text is ever in the corpus — no leak, verified by construction (cell 36) and by the exact replay in §6.4. The baseline does have the disclosed information advantage: the second-hop training triple's description is in the corpus and names the answer. This phase quantifies it for the first time: the gold second-hop edge description itself names the answer entity in **157/200 (78.5%)** of questions, and **51/55 (92.7%)** of TF-IDF's acc@5-correct answers are named in at least one of the 5 retrieved documents (28/55 in the top-1 document). TF-IDF is therefore largely doing string matching against descriptions that restate the triple — which is exactly what the report says (§4.4: "the description text of the answer triple itself names the answer"). The framing "lower bound, not a tuned RAG system" is fair in both directions: it is weak by design (query = head name + two relation keywords; `max_features=20000`; no tuning), and it is strong by extraction accident (descriptions name answers). The KG method has no comparable textual channel — it sees only (head, relation) ids. The comparison is therefore a comparison of *information channels* (text vs structure), not of two QA systems on equal footing, and the headline should say so (issue M4). The chunks file holding no text (P2-1) blocks the planned vector-RAG comparison entirely, so no fairer retrieval comparator exists on this dataset release.

## 5.5 Is TransE's win real? (exact bootstrap on per-query ranks)

Per-query reciprocal ranks from the seed-42 refits (2,560 directed queries each); percentile bootstrap, 10,000 resamples, seed 42, resampling queries.

| Quantity | Point estimate | 95% CI | Method |
|---|---|---|---|
| TransE test MRR | **0.0741** | **[0.0685, 0.0799]** | Exact bootstrap, SE 0.0029 |
| TransE test H@10 | **0.2383** | **[0.2223, 0.2551]** | Exact bootstrap |
| DistMult test MRR | 0.0170 | [0.0130, 0.0213] | Exact bootstrap, SE 0.0021 |
| ComplEx test MRR | 0.0181 | [0.0140, 0.0225] | Exact bootstrap, SE 0.0022 |
| TransE − DistMult (paired) | **+0.0572** | **[0.0505, 0.0641]** | Paired bootstrap; 0/10,000 resamples ≤ 0 |
| TransE − ComplEx (paired) | **+0.0561** | **[0.0494, 0.0629]** | Paired bootstrap; 0/10,000 resamples ≤ 0 |
| TransE − popularity baseline (MRR) | +0.0402 | — | Point gap; baseline has no per-query ranks saved (its H@10 Wilson CI is [0.0519, 0.0788] — see §6.3) |

**Reading:** the win is not a small-test-set artefact. The paired CIs exclude zero by a wide margin, and the TransE MRR CI ([0.0685, 0.0799]) does not overlap either runner-up's CI. The gap (0.057) is ~20× TransE's bootstrap SE (0.0029) and ~17× the 3-seed spread (§5.7). The conservative artefact-only CIs computed before the refits (Popoviciu max-variance bound, §6.3) already gave the same conclusion — TransE [0.0640, 0.0842] vs DistMult [0.0120, 0.0220] — and the exact bootstrap tightens it. What the CIs do *not* rescue is the absolute level: TransE's upper bound (0.0799) is still 0.82 below the 0.90 target, and the TransE-vs-baseline gap (0.0402), while real, is small in absolute terms — TransE beats a no-learning frequency table by 4 MRR points on a 0–1 scale.

For RotatE and the GNN (not refit here) only the conservative artefact-only CIs exist: RotatE test MRR [0.0021, 0.0073], GNN [0.0045, 0.0115] — both far below TransE's lower bound, so no refit could change the ranking.

## 5.6 Ablations and sensitivity (new measurements in this phase)

**Embedding dimension (TransE, seed 42, 40 epochs):**

| Dim | Val MRR | Test MRR | Test H@10 | Best epoch |
|---|---|---|---|---|
| 32 | 0.0760 | 0.0735 | 0.2363 | 40 |
| 64 (as published) | 0.0768 | 0.0741 | 0.2383 | 20 |
| 128 | 0.0777 | 0.0771 | 0.2500 | 40 |

Dimension does not matter much: 32 → 128 moves test MRR by +0.0036, the same size as the seed range (§5.7). Dim 128's +0.0030 over dim 64 is within seed noise and was not pursued further (no dim-256 run; the graph has 10,344 training triples and 611 relations, so capacity is not the binding constraint — data is). The published dim-64 choice is not a tuned optimum and is not claimed to be one; it is a reasonable fixed setting, and the ablation shows the headline is insensitive to it.

**Epochs — is ComplEx still improving at 80? Yes, slightly; it does not matter.** The corrected run's val-MRR trajectory for ComplEx rises monotonically-ish (0.0230, 0.0238, 0.0243, 0.0244, 0.0253, 0.0260, 0.0255, 0.0263 at epochs 10–80) with best epoch = max epoch, so the 80-epoch cap censors it. Extended to 120 epochs in this phase: val MRR 0.0259 (90), **0.0268 (100, best)**, 0.0266 (110), 0.0268 (120); test MRR 0.0189, H@10 0.0285 — vs 0.0181 / 0.0301 at 80 epochs. ComplEx gains +0.0008 test MRR from 40 extra epochs and plateaus by epoch 100, still 3.9× below TransE. DistMult's trajectory, by contrast, is flat after epoch 50 (val 0.0260–0.0266, best epoch 70). TransE's val MRR is flat across epochs 20–40 (0.0768, 0.0757, 0.0765), so its best epoch 20 is a plateau pick, not a peak. The epoch budgets therefore do not distort the ranking (issue m1).

**Negative sampling / margin: no ablation is possible, because neither is a free parameter.** Negatives are in-batch only (each batch of 1,024 positives scored against the batch's 1,024 tails, 1,023 negatives per positive, no extra sampling cost); there is no uniform-negative-sampling arm and no margin hyperparameter anywhere in the code (the loss is cross-entropy over the in-batch diagonal, `ce_diag`, not a margin ranking loss). Whether uniform negatives or a margin loss would change the ranking is untested and is recorded as such — it is a design fixed a priori, not a tuned choice, and the comparison is conditional on it. This is the same "fixed configuration" caveat as the dimension result (M2).

**Relation-type breakdown — do models differ by relation? Yes, sharply, and TransE's win is Condition-driven.**

Per-relation-group test MRR (from the refit ranks; TransE groups reproduce the corrected notebook's cell-38 numbers exactly):

| Group (train count) | Test triples | TransE | DistMult | ComplEx |
|---|---|---|---|---|
| Frequent (≥ 100) | 832 | 0.0803 | 0.0166 | 0.0225 |
| Mid (6–99) | 318 | 0.0592 | 0.0185 | 0.0114 |
| Rare (≤ 5) | 130 | 0.0712 | 0.0156 | 0.0058 |

Per-relation MRR (relations with ≥ 20 test triples):

| Relation | Test triples | TransE | DistMult | ComplEx |
|---|---|---|---|---|
| Condition | 558 | 0.0888 | 0.0210 | 0.0261 |
| include | 68 | 0.0591 | 0.0040 | 0.0047 |
| support | 54 | 0.0437 | 0.0282 | 0.0278 |
| use | 44 | 0.0661 | 0.0008 | 0.0047 |
| provide | 34 | 0.0359 | 0.0039 | 0.0424 |
| require | 22 | 0.1276 | 0.0006 | 0.0011 |
| contain | 20 | 0.1357 | 0.0039 | 0.0327 |

Three readings. (1) TransE beats both runners-up in **every** group and on **every** listed relation — the win is not a single-relation artefact. (2) The rare group does *not* score worst for TransE (0.0712 > mid 0.0592), reproducing the report's counter-intuitive finding; for ComplEx the expected ordering holds (frequent 0.0225 > mid 0.0114 > rare 0.0058) and DistMult is flat (~0.016–0.019). The report's offered explanation — rare relations have few distinct candidate tails, so ranking among them is easier — remains an interpretation, not a measured fact (C-11); it is consistent with TransE's pattern but not with ComplEx's, so it cannot be the whole story. (3) Condition dominates the headline: 558/1,280 test triples (43.6%) are Condition, and TransE's Condition MRR (0.0888) is above its overall MRR (0.0741). The headline is, in large part, a Condition result — as is the QA set (§6.4). Any claim about "the graph" that is really about Condition should say so (carried from P2-6).

## 5.7 Seed stability (new measurements)

TransE, same protocol, seeds 42 / 7 / 123 (seed changes both the initialisation and the batch permutation):

| Seed | Val MRR | Test MRR | Test H@1 | Test H@10 | Best epoch |
|---|---|---|---|---|---|
| 42 (published) | 0.0768 | 0.0741 | 0.0035 | 0.2383 | 20 |
| 7 | 0.0770 | 0.0776 | 0.0043 | 0.2457 | 40 |
| 123 | 0.0771 | 0.0769 | 0.0035 | 0.2449 | 30 |
| Mean ± sample sd | 0.0770 ± 0.0002 | **0.0762 ± 0.0018** | — | 0.2430 ± 0.0049 | — |

Seed noise is small (test-MRR range 0.0035, sd 0.0018) and, notably, the published seed 42 is the *lowest* of the three — the headline is not a lucky-seed pick. But the best epoch is seed-dependent (20/40/30) while val MRR is flat, so "best epoch 20" is not a stable property of TransE on this graph; it is a plateau pick that moves with the seed. Seed stability for DistMult, ComplEx, RotatE and the GNN was **not** run (each refit costs 90–225 s and no ranking is close enough for seed noise to matter — the smallest gap to TransE is 0.056, ~30 seed-sds). That is recorded as not done, with the reason, not as an assumption.

## 5.8 Missing experiments (recorded, not run)

| Missing experiment | Why it matters | Status |
|---|---|---|
| Hyperparameter search for any model (LR, dim beyond 32/64/128, batch size, optimiser) | All six models use fixed settings; "best model" means best at these settings only | **Not run.** No tuning protocol exists in the project; tuning here would need a validation-based protocol and a compute budget the audit does not own (a full notebook run is ~990 s). The dim ablation (§5.6) is the only tuning-adjacent evidence. |
| Uniform / hard negative sampling arm; margin-loss arm | In-batch negatives + cross-entropy are fixed by design; an alternative negative regime could in principle reorder DistMult/ComplEx vs TransE | **Not run.** No such code exists in the notebook; building it would be new research, not an audit. |
| A text-aware model (description text as features) | The report's own §5 argues this is the most promising direction, and TF-IDF's win shows the text carries signal the structure does not | **Not run.** Blocked on the dataset side as well: the chunk file holds no text (P2-1); only edge descriptions exist. |
| RotatE / GNN refit and seed stability | Completeness of the independent refit | **Not run in this phase.** Phase 3's corrected run reproduced both exactly; the ranking gaps (≈0.07 and ≈0.066 to TransE) dwarf any plausible seed noise. |
| Held-out-relation generalisation beyond the 64 unseen-relation test triples | 64 test triples (5.0%) are unlearnable by construction; no model can score on them | **Not run.** Structural, not experimental: reported as a ceiling on achievable MRR (see §6.6). |
| External validation on another KG (e.g. Rel-13) | Single dataset, single split; no generalisation beyond Rel-19 is demonstrated | **Not run / not possible.** Rel-13 is gated and its licence forbids publishing derived results (P2-3). |

---

# PHASE 6 — Training & Validation Verification

## 6.1 The procedure as built (corrected notebook cells 22–39)

1. **Cleaning (before any training):** remove REF/DEF-touching edges, deduplicate triples, drop isolated nodes → 12,914 triples / 4,977 nodes / 611 relations (cells 21–22).
2. **Split (cell 23):** group by undirected (head, tail) pair (5,989 pairs), shuffle with `default_rng(42)`, first 10% of pairs → test (598 pairs / 1,280 triples), next 10% → validation (598 / 1,290), rest → train (4,793 / 10,344). Pair overlaps 0/0/0; reverse leakage 0/0.
3. **Training (cells 25–30):** five learned models, all hand-written NumPy, dim 64, LR 0.005 (GNN 0.05), batch 1,024, in-batch negatives, Adam; early stopping on **validation** MRR, checked every 10 epochs, patience 2 checks, best epoch restored. Max 80 epochs (KGE), 120 (GNN). Test MRR is computed at the end of each `train_model` call but, in the corrected notebook, is never used for selection.
4. **Model selection (cell 31, corrected):** `best = max(RESULTS, key=lambda r: r["val_mrr"])` — TransE, val MRR 0.0768. Print states "model selection uses validation MRR only. Test MRR is reported, never used for selection."
5. **CV (cells 32–33):** 3-fold over undirected pairs (seed 7), fold sizes (8,626/4,288), (8,606/4,308), (8,596/4,318) triples; best model 40 epochs/fold, others 20 epochs/fold (reduced-epoch CV, disclosed in report §3.3); fixed epochs, no early stopping inside folds.
6. **Overfit verdict (cell 34):** train subsample (1,280 triples, seed 123) MRR 0.3323 vs test 0.0741, gap 0.2582 > 0.15 → OVERFIT; val−test gap 0.0027.
7. **QA (cells 35–36):** 200 questions from test triples (seed 42); KG method uses the val-selected best model; TF-IDF corpus is training-triple descriptions only.
8. **Final evaluation (cells 37–39):** `results_summary.csv`, `qa_summary.csv`, per-relation-group breakdown and demo — all use `best`, i.e. the val-selected model.
9. **Seeds:** 42 (split, QA, training init/permutation), 7 (CV), 123 (train subsample), 99 (demo), `1000+ep`/`2000+ep` (GNN epochs). Deterministic in practice: the Phase 3 re-executions reproduced every number to 4 dp, and this phase's refits reproduce three models to full precision.

## 6.2 The 8 checks — strictly verified

| # | Check | Verdict | Evidence |
|---|---|---|---|
| 1 | Test never used for tuning | **PASS (corrected notebook)** | Cell 31 selects by `val_mrr` only; early stopping (cells 25–30) uses val MRR; no other test use for tuning exists. The *original* notebook FAILED this check (Phase 3, C-01: selection by test MRR) — that failure is already recorded in Phase 3 and is fixed here, not re-litigated. Mitigating fact, measured in Phase 3: test-based selection picked the same winner (TransE leads test MRR 0.0741 vs 0.0181), so the fix changes no number. The 90% gate is evaluated on test, but it is a pass/fail report on a pre-stated target, not tuning. |
| 2 | Feature selection uses no test info | **PASS** | No feature selection was performed: the only inputs are (head, relation, tail) ids and the fixed dim-64 embeddings; the TF-IDF vocabulary is fit on training-triple descriptions only (cell 36). Nothing is selected on any test statistic. |
| 3 | Scaling / imputation fit on train only | **PASS (vacuous, verified)** | There is no scaling, normalisation or imputation anywhere in the pipeline — embeddings are learned from train triples only, and the popularity frequencies (`FREQ_TAIL`/`FREQ_HEAD`, cell 24) are counted from train triples only. The full-graph baseline frequencies are counted from the full-graph *train* split (`ftrain`), not from all full-graph triples. No statistic is estimated from test data. |
| 4 | CV correctly implemented | **qualified PASS** | 3-fold over undirected pairs (seed 7), folds rebuilt from the artefact in this phase with the same sizes (8,626/4,288 etc.); fixed-epoch, no early stopping inside folds — a clean design with no tuning inside folds. Three qualifications: (a) fold validation sets are drawn from *all* cleaned triples, so they overlap the main test set — the CV is not independent of test (see check 5); (b) the reduced-epoch asymmetry (best 40 vs others 20 epochs/fold) understates DistMult/ComplEx — the same-epoch CV (§6.3) closes this; (c) the reported "±" is the **sample** std (`std(ddof=1)` in cells 32–33, verified by code read and by recomputation from the rounded fold values: TransE sample 0.00029 vs population 0.00024, reported 0.0003; DistMult/ComplEx/RotatE sample matches reported 0.0011 while population gives 0.0009) — but the convention is unstated in the report (issue m8). |
| 5 | Validation independent where required | **PARTIAL** | The validation set itself is clean: model selection and early stopping use val only, and val/test/val-train pair overlaps are all 0. But there is no independent validation of the *selected* model anywhere: the CV folds' validation sets overlap the main test set (fold val triples are drawn from all 12,914 cleaned triples, including the 1,280 test triples), so the CV numbers validate the *procedure* (TransE at fixed settings generalises roughly as CV predicts), not the *selection*, and must not be described as an independent confirmation of the test numbers. This is the same root cause as the CV/test overlap in check 4, counted once (issue M3). |
| 6 | Duplicates cannot leak between splits | **PASS** | Duplicates are removed before the split (deduplication is cleaning step 2; 8,246 duplicate instances removed). The split is by undirected pair with 0 pair overlap, and this phase's independent replay from `cleaned_triples.npz` confirms 0 direct triple overlap (train/test, train/val) and 0 reverse leakage in both directions (§6.3). The one residual duplicate-adjacent fact — the same undirected pair carries on average 1.41 triples, so a pair's *other* relations sit in the same split by design — is the intended behaviour, not a leak. |
| 7 | Results come from actual predictions | **PASS, with a stated scope limit** | Independent refits reproduce TransE/DistMult/ComplEx exactly (§5.3); the TF-IDF QA baseline replays exactly (22/55, §6.4); the split, CV folds and group breakdowns all replay from the artefacts. Scope limit, recorded honestly: the **KG method's QA numbers (0.00/0.20) were not independently re-run in this phase** — they need the trained TransE score function, which was not saved (no model files exist), and the refit script did not retain it. They rest on the Phase 3 corrected run, which reproduced them exactly. RotatE/GNN numbers likewise rest on Phase 3. Nothing in the results is a typed-in number (Phase 3 found no hard-coded literals). |
| 8 | Reported performance reproducible | **qualified PASS for the corrected run** | Corrected run: bit-exact on refit for the three models re-run here, in this environment (NumPy 2.5.5 / sklearn 1.9.1). The bootstrap CIs (§5.5/§6.3), seed/dim ablations (§5.6/§5.7) and same-epoch CV (§6.3) are new measurements of this phase and reproduce from the saved ranks and scripts. Qualification: the *staged* report numbers differ from the corrected run in exactly two places (popularity 0.0320 → 0.0339; TF-IDF acc@5 0.28 → 0.275) — a paper leading with the corrected numbers must present the staged values only beside the C-02/C-03 corrections, and must update report §4.1/§4.4 and fig06 accordingly (Phase 3 open item 1). |

**Check tally: 4 PASS (1, 2, 3, 6), 3 qualified PASS (4, 7, 8), 1 PARTIAL (5), 0 FAIL.**

## 6.3 Recomputed headline numbers + confidence intervals

All from the corrected run's CSVs and this phase's refits. Exact bootstrap: 10,000 resamples of the 2,560 per-query reciprocal ranks (seed 42), from `phase5_6_ranks.npz`. Artefact-only CIs (computed before the refits, for RotatE/GNN and as a cross-check): Wilson/Clopper–Pearson for Hits@k from the recovered integer counts, and a conservative normal CI for MRR using the Popoviciu max-variance bound var ≤ m(1−m) for a [0,1] variable — valid but conservative; the exact bootstrap supersedes it where ranks exist.

| Quantity | Point estimate | 95% interval | Method |
|---|---|---|---|
| TransE test MRR (n=2,560 queries) | **0.0741** | **[0.0685, 0.0799]** | Exact bootstrap, SE 0.0029 |
| TransE test H@10 | **0.2383** (610/2,560) | [0.2223, 0.2551] | Exact bootstrap (Wilson [0.2222, 0.2552]) |
| TransE test H@1 | 0.0035 (9/2,560) | Wilson [0.0019, 0.0067] | Binomial |
| TransE test H@3 | 0.0992 (254/2,560) | Wilson [0.0882, 0.1114] | Binomial |
| DistMult test MRR | 0.0170 | [0.0130, 0.0213] | Exact bootstrap |
| ComplEx test MRR | 0.0181 | [0.0140, 0.0225] | Exact bootstrap |
| RotatE test MRR | 0.0047 | [0.0021, 0.0073] | Conservative (Popoviciu); no ranks saved |
| CompGCN-GNN test MRR | 0.0080 | [0.0045, 0.0115] | Conservative (Popoviciu); no ranks saved |
| Popularity test MRR (cleaned) | 0.0339 | — | No per-query ranks saved; H@10 Wilson [0.0519, 0.0788] (n=1,280 tail queries) |
| TransE − DistMult | +0.0572 | [0.0505, 0.0641] | Paired bootstrap |
| TransE − ComplEx | +0.0561 | [0.0494, 0.0629] | Paired bootstrap |
| TransE val MRR (n=2,580 queries) | 0.0768 | — | Val−test gap 0.0027 |
| TransE CV MRR | **0.0596 ± 0.0003** (sample std) | folds [0.0598, 0.0593, 0.0598] | 3-fold, seed 7 |
| Random baseline MRR (uniform over 4,977) | 0.00183 | — | Exact H₄₉₇₇/4,977; report's "about 0.0017" is a fair approximation, ~7% low (m7) |

**Metric consistency (all five learned models):** every reported Hits@k rate reproduces from an integer count over 2,560 queries (e.g. TransE H@1 9/2,560 = 0.00352 → 0.0035; H@3 254/2,560 = 0.09922 → 0.0992; H@10 610/2,560 = 0.23828 → 0.2383), and every reported MRR lies inside the bounds implied by its own Hits profile (TransE bounds [0.0493, 0.1554] given H@1/H@3/H@10 — wide, because MRR depends on the full rank distribution, but the check rules out an inconsistent MRR). The one asymmetry found: the popularity baseline is scored on 1,280 tail-direction queries only, vs 2,560 both-direction queries for the KGE models — quantified as immaterial in §5.4 (m2).

**Same-epoch CV (Phase 3 open item C-07 — new measurement):** the notebook CVs non-best models at 20 epochs/fold although their main-run best epochs are 70 (DistMult) and 80 (ComplEx), and TransE at 40 epochs against its best epoch 20. Re-running the identical 3-fold CV (seed 7, same folds) at each model's own best epoch:

| Model | Notebook CV (epochs/fold) | Same-epoch CV (own best epoch) | Change |
|---|---|---|---|
| TransE | 0.0596 ± 0.0003 (40 ep; folds 0.0598/0.0593/0.0598; H@10 0.1898) | **0.0577 ± 0.0008 (20 ep; folds 0.0583/0.0568/0.0581; H@10 0.1843)** | −0.0019 |
| DistMult | 0.0127 ± 0.0011 (20 ep; folds 0.0138/0.0124/0.0117; H@10 0.0197) | **0.0135 ± 0.0013 (70 ep; folds 0.0148/0.0135/0.0122; H@10 0.0205)** | +0.0008 |
| ComplEx | 0.0136 ± 0.0011 (20 ep; folds 0.0146/0.0138/0.0125; H@10 0.0202) | **0.0147 ± 0.0012 (80 ep; folds 0.0158/0.0148/0.0135; H@10 0.0222)** | +0.0011 |

The asymmetry is real but small and ranking-neutral: giving DistMult/ComplEx their full best-epoch budgets lifts their CV means by only +0.0008/+0.0011, while TransE at its own best epoch (20) drops slightly to 0.0577 — still 3.9× ComplEx's 0.0147 and 4.3× DistMult's 0.0135. The notebook's reduced-epoch CV understates the runners-up by ~6–8% relative, not enough to change any conclusion, and it slightly *overstates* TransE's CV (40 vs 20 epochs). Note on provenance: the first run of this script was killed by a runtime restart mid-ComplEx (DistMult@70 had completed; its folds are taken from that run's log, `phase5_6_log_c.txt`); the resume (`phase5_6_cv_resume.py`, log `phase5_6_log_c2.txt`) re-ran ComplEx@80 from scratch — its fold 1 reproduced the killed run's 0.0158 exactly — and then TransE@20. The CV/test overlap (check 5) is unaffected by the epoch fix: same-epoch CV is still not an independent confirmation of the test numbers.

**The 90% gate (confirmed failed):** best test MRR 0.0741 (TransE); best val MRR 0.0768; best CV mean 0.0596; best seed-42-refit test MRR across all ablation arms 0.0776 (TransE seed 7). The exact bootstrap 95% upper bound for TransE test MRR is 0.0799 — still 0.82 below 0.90. No model reaches 0.90 on test, validation or CV, at any dimension, seed or epoch budget tried. The target was not honestly reachable with these models on this graph, exactly as the corrected notebook's cell-31 print states.

## 6.4 QA verification

**Construction replay (exact):** rebuilding the split (seed 42) and the question builder (cell 35) reproduces the 200 questions, the first 5 matching the report verbatim, 186 distinct answers, 64 distinct second-hop relations, first-hop Condition 84/200 (42.0%), second-hop Condition 89/200 (44.5%). **Coverage verified numerically:** 983/1,280 test triples (76.8%) have a training triple outgoing from their middle entity and can therefore seed a question; 297 (23.2%) cannot. The report does not state this limit (P2-6, carried). Note the loop stops at 200 questions, so the 200 built questions are drawn from the first coverable test triples in the seed-42 permutation — the covered subset is biased toward well-connected middle entities, and the QA result is a result *on that subset*, not on the test set.

**TF-IDF replay (exact):** rebuilding the corpus with the corrected `edge_desc_for` and the same `TfidfVectorizer(max_features=20000)` reproduces **acc@1 0.11 (22/200) and acc@5 0.275 (55/200)** exactly. The corrected 0.275 (not the staged 0.28) is the number to report.

**KG method (not re-run in this phase — see check 7):** acc@1 0.00 (0/200), acc@5 0.20 (40/200), as in the Phase 3 corrected run. The 0.00 is expected given TransE's test H@1 of 0.0035: the first hop almost never recovers the true middle at rank 1, and the second hop then starts from a wrong intermediate. The KG method's second hop traverses training triples only and its first hop is filtered against all known true tails — no test leakage in the QA construction beyond the first hop itself, which is the task definition.

**Is "TF-IDF wins QA" a fair headline? Only with three qualifications (issue M4).** (1) *Statistical:* acc@1 gap is real (TF-IDF Wilson [0.0738, 0.1609] vs KG [0.0000, 0.0188] — disjoint), but the acc@5 gap (0.275 vs 0.20, difference 0.075) has an unpaired 95% CI of **[−0.008, 0.158]**, which includes zero; a paired test (e.g. McNemar) is impossible because per-question outcomes were not saved — only the aggregates 0/40 and 22/55. The acc@5 "win" is therefore not statistically established from the saved evidence. (2) *Information:* the win is driven by the description advantage quantified in §5.4 (gold description names the answer in 157/200 questions). (3) *Coverage:* both methods are scored on the same 200 questions, so the comparison is internally fair — but those 200 cover only the well-connected 76.8% of test triples and are 44.5% Condition on the second hop, so the headline generalises to "Condition-heavy two-hop questions over well-connected middles", not to two-hop QA on this graph in general. TF-IDF acc@5 is 0.2921 on Condition-second-hop questions (n=89) vs 0.2613 on non-Condition (n=111) — the dominance does not reverse the result, but it shapes it.

## 6.5 Per-relation breakdown, overfit verdict, demo

**Per-relation groups:** see §5.6 — TransE frequent 0.0803 / mid 0.0592 / rare 0.0712, reproduced exactly from the refit ranks; the rare-beats-mid inversion holds for TransE only (DistMult flat, ComplEx strictly decreasing with rarity). The report's interpretation (fewer candidate tails for rare relations) is untested and inconsistent across models — keep it labelled as interpretation (C-11).

**Overfit verdict (cell 34, verified from the corrected run):** train subsample (n=1,280, seed 123) MRR 0.3323, H@10 0.8859; val 0.0768; test 0.0741; train−test gap 0.2582 > 0.15 → OVERFIT; val−test gap 0.0027. The verdict follows the notebook's own rule and the numbers are exact. Two qualifications: the 0.15 threshold is the author's arbitrary rule, not a statistical test (m4); and the train subsample is scored on triples the model *trained on*, so a high train MRR is memorisation by construction — the gap measures how much the model memorised, which is the point, but it is not evidence about generalisation beyond "it memorised and generalises weakly". The val−test agreement (0.0027) is the stronger evidence that the test number is not a split artefact. The loss trajectories corroborate the pattern in the opposite direction for TransE: its training loss barely moves (10.33 → 10.20, tail+head summed per triple) yet it generalises best, while DistMult/ComplEx fit the in-batch task almost perfectly (loss ≈ 0.95) and generalise worse — fitting the training objective harder means memorising, not learning transferable structure, on this graph.

**Demo (cell 39, corrected run):** 0 of 3 correct; all three top-1 predictions are the head entity itself (inter-RAT, location information, NR). The demo is n=3 on seed-99-sampled test triples and must never be quoted as evidence (m3). The head-self mechanism — TransE score(h,r,h) = −||R[r]||² — is algebraically correct and is offered as an interpretation, not a measured fact (C-11); the pattern is consistent with the measured H@1 of 0.0035 (a correct top-1 would be a surprise, not the norm).

**Ceiling note:** 64 test triples (5.0%) carry a relation never seen in training and are unlearnable by construction; 383/611 relations have ≤ 5 training triples. These bound what any model in this family can score, and they are part of why 0.90 is unreachable — not a modelling failure to hide.

## 6.6 Overfitting / underfitting / generalisation verdict

- **TransE is overfit by the notebook's rule and underfit in absolute terms — both at once.** Train-subsample MRR 0.3323 vs test 0.0741 (gap 0.2582) says it memorises training triples; test MRR 0.0741 against a 0.90 target says it has not learned transferable relation structure at any useful level. The two statements are compatible: the model fits the training triples' ids and does not transfer. The CV–test relationship is as expected for a smaller-training-set CV: CV MRR 0.0596 sits below test MRR 0.0741 (CV folds train on ~8,600 vs 10,344 triples), and the CV ranking matches the test ranking exactly, so the ranking is stable, not a single-split artefact.
- **The runners-up are more overfit, not less.** DistMult/ComplEx drive training loss to ≈0.95 (vs TransE's ≈10.2) and score *worse* on test — the in-batch classification task is easy to memorise and its mastery anti-correlates with link-prediction MRR here. RotatE and the GNN show the same pattern in miniature (loss falls, val MRR falls or stalls).
- **Generalisation beyond this dataset: none demonstrated.** Single dataset, single split (seed 42), no external validation, no held-out-relation or held-out-entity split beyond the 64 unseen-relation test triples. The per-relation breakdown (§5.6) is the substitute evidence: TransE generalises across relations unevenly (0.036–0.136 across relations with ≥ 20 test triples) and its headline is Condition-heavy. No generalisation claim beyond Rel-19 is defensible, and none is made in the report beyond the dataset.

## 6.7 Reproducibility verdict

- **Corrected run: REPRODUCIBLE, bit-exact where re-run.** TransE/DistMult/ComplEx refits reproduce to full precision; TF-IDF QA replays exactly; split, leakage, CV folds, group breakdown and QA construction all replay from the artefacts. Seeds are used consistently (42/7/123/99); the environment is recorded in the header.
- **Determinism caveat:** `evaluate()` uses `np.argsort(-row)` with the default (quicksort) kind, whose tie order is unspecified — immaterial for the KGE models (continuous scores, ties measure-zero) but inconsistent with the popularity baseline, which the correction fixed to `kind="stable"` (C-02). The same default-quicksort call is used in the QA first hop (`np.argsort(-row)[:5]`) and in the TF-IDF top-5 (`np.argsort(-sims)[:5]`); TF-IDF scores are continuous floats, so ties are again measure-zero, and the exact replay confirms the realised order.
- **What cannot be reproduced from the saved artefacts:** per-query ranks and model parameters were not saved (no model files exist), so the exact bootstrap in §5.5 required the refits in this phase — future phases should not assume the ranks exist. The KG QA method and the RotatE/GNN numbers were not re-run here and rest on Phase 3. The GNN's LR-0.05 prototype run is not in the notebook and cannot be reproduced (C-06).

---

# ISSUE LIST (Phases 5 + 6)

## Critical (0)

None. No reported headline number is wrong; no result is fabricated; no model was evaluated on data it trained on (exact-triple sense); the test-based model selection of the original notebook is already fixed by the Phase 3 corrected notebook.

## Major (4)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| M1 | **TransE is "best" on MRR/H@10 but worst KGE on H@1.** Test H@1 0.0035 (9/2,560) vs DistMult 0.0102 (26) and ComplEx 0.0109 (28); H@3 0.0992 vs 0.0148/0.0187. The win is breadth of mid-rank hits, not precision; the demo's 0/3 head-self top-1s are the same phenomenon. | §5.1, §5.5, §6.5 | Qualify "best model" as best on MRR/Hits@10; state the H@1 inversion beside the headline; do not imply rank-1 accuracy. |
| M2 | **No hyperparameter tuning was performed for any model.** Dim 64, LR 0.005 (GNN 0.05), batch 1,024, in-batch negatives, Adam defaults are all fixed a priori. "Best model" means best of six fixed configurations. | Corrected cells 25–30 (fixed constants); §5.6, §5.8 | Disclose as a limitation; do not claim the comparison identifies the best TransE/DistMult/ComplEx model, only the best of the configurations tried. The dim ablation (32≈64<128 within seed noise) supports, but does not replace, a tuning statement. |
| M3 | **The CV is not an independent confirmation of the test numbers, and its epochs are asymmetric.** Fold validation sets are drawn from all 12,914 cleaned triples, so they overlap the main test set; non-best models are CV'd at 20 epochs/fold against main-run best epochs of 70/80. | §6.2 checks 4–5; §6.3 | Describe the CV as a procedure check, not an independent confirmation; state the overlap; adopt the same-epoch CV (§6.3) or disclose the asymmetry (report §3.3 already discloses the epochs — keep that disclosure and add the overlap). |
| M4 | **"TF-IDF wins QA" is not statistically established at acc@5 and is driven by the description advantage.** Acc@5 gap 0.075, unpaired 95% CI [−0.008, 0.158] (includes 0); no paired test possible (per-question outcomes not saved). Gold description names the answer in 157/200 questions; 51/55 TF-IDF acc@5-correct answers are named in a retrieved document. QA covers only the well-connected 76.8% and is 44.5% Condition on the second hop. | §5.4, §6.4 | Headline the acc@1 gap (real: disjoint CIs) and report acc@5 as "TF-IDF ahead by 0.075, CI includes 0"; state the description advantage and the coverage/Condition limits in the QA section; save per-question outcomes in future runs so a paired test is possible. |

## Minor (10)

| # | Issue | Evidence |
|---|---|---|
| m1 | ComplEx still improving at the 80-epoch cap: extended to 120 epochs, best epoch 100, val 0.0268 (vs 0.0263), test 0.0189 (vs 0.0181) — plateaus by 100, still 3.9× below TransE. Ranking unchanged. | §5.6 |
| m2 | Popularity baseline scores the tail direction only (1,280 queries) vs 2,560 both-direction queries for KGE models; and its H@1/H@3 were never computed. Quantified as immaterial (tail- vs head-only MRR differ by ≤ 0.001 for TransE/DistMult; ComplEx 0.0192 vs 0.0169), but the query counts should be stated. | §5.4, §6.3 |
| m3 | Demo is n=3, 0/3, all head-self predictions; the head-self mechanism is an interpretation, not a measured fact. Keep it as illustration only, never as evidence. | §6.5 (C-11) |
| m4 | Overfit verdict rests on an arbitrary 0.15 train−test gap rule and a train subsample the model trained on; the val−test gap (0.0027) is the stronger evidence. | §6.5 |
| m5 | GNN learning rate 0.05 rests on an unverifiable prototype claim (loss did not move at 0.005 in 20 epochs); the prototype run is not in the notebook. | Phase 3, C-06 |
| m6 | `evaluate()` (and the QA/TF-IDF top-5) still use default-quicksort `argsort`; only the popularity baseline was fixed to stable (C-02). Immaterial for continuous scores, but inconsistent. | §6.7 |
| m7 | Report's random-baseline "about 0.0017" vs exact 0.00183 (H₄₉₇₇/4,977) — a fair approximation, ~7% low. Keep the "about". | §6.3 (C-11) |
| m8 | CV "±" is the sample std (ddof=1, verified from code and recomputation) but the convention is unstated in the report; with n=3 folds the sample/population distinction moves TransE's ± by 0.00005 and DistMult's by 0.0002 — small, but state it. | §6.2 check 4 |
| m9 | Relation-label noise (Condition vs condition as two relations; 44 comma-relations) is inherited by the per-relation breakdown; the "611 relations" count overstates distinct semantic relations. Carried from P2-7. | §5.6 |
| m10 | TransE's best epoch is seed-dependent (20/40/30 across seeds 42/7/123) while val MRR is flat (0.0768–0.0771); "best epoch 20" is a plateau pick, not a stable property. Seed 42 is the lowest of the three seeds on test MRR, so the headline is not a lucky-seed pick. | §5.7 |

**Issue count: 0 critical, 4 major, 10 minor — 14 total (Phases 5+6 only).**

---

# Evidence index

All files under `~/workspace/master-research-audit/working/68/` (originals untouched; nothing in the project folder was written):

| File | Contents |
|---|---|
| `phase5_6_model_validation.md` (this file) | Phases 5 + 6 report |
| `phase5_6_analysis.py` + `phase5_6_log_a.txt` + `phase5_6_results.json` | Artefact-only recomputation: split/leakage replay, CV-std convention, metric consistency, conservative + Wilson CIs, QA construction replay, TF-IDF QA replay (22/55 exact), description-advantage quantification (157/200; 51/55) |
| `phase5_6_retrain.py` + `phase5_6_log_b.txt` + `phase5_6_retrain_results.json` + `phase5_6_ranks.npz` | Light retraining from corrected cells 25–28: TransE seeds 42/7/123, dims 32/64/128; DistMult + ComplEx seed-42 refits (exact reproduction); ComplEx extended to 120 epochs; exact bootstrap CIs (10k resamples) + paired bootstrap; per-query ranks for the three refit models |
| `phase5_6_fix_groups.py` + `phase5_6_groups_corrected.json` | Corrected per-group/per-relation breakdown (chunk-wise rank ordering); TransE groups match the corrected notebook's cell 38 exactly. Note: the first group computation inside `phase5_6_retrain.py` assumed per-triple rank interleaving and was wrong — it is superseded by this file and must not be quoted. |
| `phase5_6_cv_epochs.py` + `phase5_6_log_c.txt` + `phase5_6_cv_epochs_results.json` | Same-epoch 3-fold CV: DistMult at 70, ComplEx at 80, TransE at 20 epochs/fold (Phase 3 open item C-07). First run killed by a runtime restart mid-ComplEx; resumed by `phase5_6_cv_resume.py` + `phase5_6_log_c2.txt`, which re-ran ComplEx@80 from scratch (fold 1 reproduced 0.0158 exactly) and TransE@20, writing the JSON incrementally. |
| `phase5_6_results.json` (TF-IDF advantage addendum) | `tfidf_advantage`: answer named in any top-5 doc 51/55; in top-1 doc 28/55; gold description names answer 157/200 |

**Blockers:** none. **Open items carried forward:** qualify "best model" by metric and state the H@1 inversion (M1); disclose no-tuning as a limitation (M2); describe the CV as a procedure check with the test overlap stated, and adopt the same-epoch CV (M3); restate the QA headline with the acc@5 CI, the description advantage and the coverage limit, and save per-question outcomes next time (M4); replace the staged `results_summary.csv` / `qa_summary.csv` / fig06 with the corrected run's (Phase 3 open item 1); add the baseline's H@1/H@3 and the CV std convention to the report (m2, m8). Phase 2/3 open items closed in this phase: C-01 selection is now val-based and verified (check 1); C-07 CV asymmetry quantified by the same-epoch CV (§6.3); the 90% gate confirmed failed with CIs; seed/dim/epoch sensitivity measured; QA coverage (76.8%) and Condition dominance verified numerically; the inverse-leakage mechanism verified independently (§6.2 check 6 and the mechanism paragraph at the end of this document).

## Inverse-relation leakage — the mechanism, in one paragraph

The graph is fully symmetric: this phase's replay confirms **all 1,280 test triples (and all 1,290 validation triples) have their reverse present in the full cleaned graph**, so a random directed-edge split would have leaked 100% of test triples — the reverse of every test triple would sit in training, and a model could score by memorising it. The split prevents this by grouping on the **undirected** pair: each triple's reverse shares its undirected (head, tail) pair by definition (swapping head and tail does not change the unordered pair), so the triple and its reverse are assigned to the same split by construction, and the independent replay confirms 0 reverse leakage into train from test and from validation, 0 direct triple overlap, and 0 pair overlap between any two splits. The mechanism is airtight *for this definition of reverse* — same relation, swapped endpoints. It does not protect against anything else: a test triple's *other* relations on the same pair (1.41 triples per directed pair on average) sit in the same split, which is intended, and 64 test triples carry relations unseen in training, which no split design can fix. The one thing the grouping cannot do is create signal where none exists — it removes the leak, it does not add information.
