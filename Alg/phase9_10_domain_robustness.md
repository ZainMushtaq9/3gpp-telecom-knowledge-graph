# Phases 9+10 — Domain Review & Statistical Robustness — Project 68: 3GPP Telecom Knowledge Graph (Release 19)

- **Date:** 8 Dec 2026
- **Worker:** Phases 9+10 worker (parent coordinator 0eb536b7)
- **Scope:** Phase 9 domain-expert review (what link prediction and two-hop QA on this
  3GPP Release 19 graph actually measure, and what they do not measure for telecom
  engineering, deployment, or extraction validation) and Phase 10 robustness /
  sensitivity (error analysis, per-relation CIs, calibration analogue, test-selection
  quantification, the 90% gate, validation design, open items, verbatim overreaching
  sentences in report.md).
- **Sources read first:** `audit_logs/audit_log_68.md` (Phases 1–6);
  `working/68/phase2_dataset_audit.md`; `working/68/phase3_code_audit.md`;
  `working/68/phase4_novelty.md`; `working/68/phase5_6_model_validation.md`;
  `kaggle-original/68-3gpp-telecom-kg/report.md` (full text);
  `working/66/phase9_10_domain_robustness.md` (structure pattern).
- **Machine discipline:** all new numbers below come from the Phase 5+6 stored
  per-query ranks (`phase5_6_ranks.npz` — TransE/DistMult/ComplEx seed-42 refits,
  verified against the corrected run in §1 of the script) joined to the rebuilt
  split from `reexec_corr/cleaned_triples.npz`, plus two light TransE refits
  (seed 42 on the published split, and seed 42 on a second split with
  pair-shuffle seed 123) run from the corrected notebook's own cells 25–28
  in-process. The full notebook was NOT re-executed. No original file was
  modified; nothing was sent to Kaggle/GitHub. Analysis scripts:
  `~/workspace/master-research-audit/working/68/phase9_10_analysis.py` (log
  `phase9_10_log_a.txt`), `phase9_10_refit_qa.py` (log `phase9_10_log_b.txt`),
  `phase9_10_followup.py` (log `phase9_10_log_c.txt`),
  `phase9_10_split123.py` (log `phase9_10_log_d.txt`); results
  `phase9_10_results.json`. Bootstrap: 10,000 resamples, seed 42 (§16).
- **Headline verdict: the cleaned benchmark is an honest, well-audited
  measurement of entity proximity on an extraction graph — TransE scores test
  MRR 0.0741 (bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries) — but the
  relation labels carry almost no signal: a relation-free proximity ranking
  (score −||h−t||², r = 0) scores 0.0721, and a randomly shuffled relation
  embedding scores 0.0754, so the true relation adds 0.0021 MRR points
  (paired 95% CI 0.0008–0.0035) over proximity and nothing at all over a
  shuffled relation (paired CI −0.0030 to 0.0006); the model's top-1
  prediction is the query entity itself in 98% of test queries in both
  directions, which is why Hits@1 is 0.0035; the "unlearnable by
  construction" unseen-relation triples score 0.0919 for TransE, above its
  overall MRR, while DistMult/ComplEx score ~random on the same triples
  (0.0015/0.0009); the two-hop QA comparison is decided at the first hop
  (the true middle is in the top 5 in only 47/200 questions) and TF-IDF's
  win is now established by a paired test (McNemar exact p = 0.04 at acc@5)
  but is a description-matching artefact (the gold description names the
  answer in 157/200 questions); and the headline is split-sensitive (a
  second split scores 0.0646, Δ −0.0095) — so this is a first benchmark of
  link prediction on this exact dataset and a measured negative result, not
  a telecom QA system, not a deployment, not a validation of the extraction,
  and not evidence that any model learned what "Condition", "include" or
  "require" mean.**

## 0. Settled facts used as the starting point (Phases 2–6, not re-litigated here)

- Dataset Hugging Face `GSMA/telecom-kg-rel19` (KU-DF / GSMA Open Telco);
  published graph 21,540 nodes / 31,718 edge instances; cleaned 12,914 triples /
  4,977 nodes / 611 relations; split 10,344 / 1,290 / 1,280 (undirected-pair
  grouped, seed 42); 2,560 directed test queries. Licence CC BY-NC 4.0 governs
  (metadata CC BY 4.0 vs README body CC BY-NC 4.0 — Phase 2, resolved).
- **Phase 2 Majors:** (P2-1) the 896,453 "text chunks" contain no text at all;
  (P2-2) the 6,044-entry "entity mapping" holds no entity information;
  (P2-3) Rel-13 HTTP-401 gating NOT re-verified live; (P2-4) provenance is
  id-level only, no source text anywhere; (P2-6) QA covers only 76.8% of test
  triples and is Condition-dominated. Relation-label noise (P2-7):
  Condition/condition split, 44 comma-relations. 68.4% of nodes isolated
  before cleaning; the cleaned graph keeps 23.1% of published nodes.
- **Phase 3:** original notebook re-executes cleanly (998.3 s, 40/40, 0 errors);
  every headline number reproduces exactly. 3 Major defects (C-01 best model
  selected on test MRR; C-02 popularity baseline depends on quicksort
  tie-break; C-03 edge descriptions fetched by key 0, wrong relation on
  multi-relation pairs). Corrected notebook re-executed cleanly (989.6 s);
  only deltas: popularity 0.0320 → **0.0339**, TF-IDF acc@5 0.28 → **0.275**,
  description-mention counts 342/139/19 → **344/137/19**.
- **Phase 4:** novelty is dataset-specific + benchmark-methodological only;
  closest prior work KG-RAG (Yuan et al. 2025/2026, TransE-style link
  prediction as a construction step, no MRR reported), SPECTRA, TelcoAgent;
  21 banned claims; "first verified link-prediction and two-hop QA benchmark
  on this exact dataset" verified as far as search can establish, with the
  Kaggle Code-tab check still pending; "0.90 not honestly reachable" narrowed
  to the six models as configured.
- **Phase 5+6:** independent refits reproduce the corrected run exactly
  (TransE/DistMult/ComplEx to full precision). TransE test MRR 0.0741,
  exact bootstrap CI [0.0685, 0.0799]; paired bootstrap TransE−DistMult
  +0.0572 [0.0505, 0.0641], TransE−ComplEx +0.0561 [0.0494, 0.0629],
  0/10,000 resamples ≤ 0. Issues Phases 5+6: 0 critical, 4 major, 10 minor
  (M1 H@1 inversion; M2 no tuning; M3 CV not independent + epoch asymmetry;
  M4 TF-IDF acc@5 win not established by the unpaired CI + description
  advantage). 8-check tally 4 PASS / 3 qualified PASS / 1 PARTIAL (check 5,
  CV/test overlap). Seed sd 0.0018; dim 32/64/128 → 0.0735/0.0741/0.0771;
  ComplEx extended to 120 epochs plateaus at best epoch 100 (test 0.0189).
  Same-epoch CV: TransE@20 0.0577 ± 0.0008, DistMult@70 0.0135 ± 0.0013,
  ComplEx@80 0.0147 ± 0.0012.

---

# PART A — PHASE 9: DOMAIN REVIEW

## 1. Domain verdict (one sentence)

**On the 3GPP Release 19 telecom knowledge graph as published by GSMA
(`GSMA/telecom-kg-rel19`, 21,540 nodes / 31,718 edges, cleaned to 12,914
triples / 4,977 nodes / 611 relations), TransE scores test MRR 0.0741
(bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries) and Hits@10 0.2383 on a
leakage-free undirected-pair split — a real, reproducible measurement of
entity proximity on this extraction graph whose relation labels contribute
almost nothing (proximity-only 0.0721, shuffled-relation 0.0754), whose
rank-1 slot is occupied by the query entity itself in 98% of test queries,
whose headline is Condition-driven (Condition 0.0888 vs non-Condition
0.0628, non-overlapping CIs) and split-sensitive (second split 0.0646),
and whose two-hop QA arm is decided at a first hop the model almost never
wins (true middle in the top 5 in 47/200 questions) against a retrieval
baseline that wins by matching description text that names the answers —
and not a telecom question-answering system, not a deployment, not a
validation of the extraction pipeline, and not evidence that any model
learned telecom relation semantics, because no source text exists anywhere
in the download, no second graph and no temporal signal were available,
and the task as built cannot distinguish a model that learned relations
from one that learned which entities sit near each other.**

## 2. What the benchmark actually measures

### 2.1 Link prediction on this graph is a generic graph task on telecom-labelled nodes

- The task the numbers describe is: *given (head, relation, ?), rank the
  4,977 entities so the true tail comes first; given (?, relation, tail),
  rank so the true head comes first* — filtered MRR/Hits@k. Nothing in the
  task is telecom-specific except the strings: the entity names are 3GPP
  terms and the relation labels are English keywords. There is no protocol
  semantics in the task (no state machine, no procedure, no message flow),
  no network topology (no cells, nodes, interfaces as a system), no
  versioning, and no time. A model that scores well here has learned
  something about this graph's node co-occurrence — not about 3GPP.
- The relation vocabulary proves the point. The cleaned graph's relations
  are generic verbs and one catch-all: Condition (5,642 triples, 43.69%),
  include, use, support, provide, require, contain, apply, value, involve,
  trigger, send, manage, define, generate. There is no telecom-specific
  relation in the vocabulary — no "handovers to", "authenticated by",
  "scheduled on", "encapsulated in". The extraction pipeline reduced 3GPP
  prose to free-text keywords, and the benchmark inherits that reduction:
  the model is asked to distinguish "include" from "contain" from "use" on
  entities whose names are clause fragments. §2.4 measures how little that
  distinction matters (the relation embedding adds 0.0021 MRR).
- The graph's full symmetry is an extraction artefact, not a telecom
  property. All 22,536 directed pairs have their reverse present (share
  1.0); every triple is stored in both directions. In real 3GPP semantics
  "include", "require" and "trigger" are not symmetric relations — the
  extraction duplicated every edge. The "graph" is therefore really an
  undirected multigraph with duplicated directed edges, and link prediction
  on it is effectively: *given an entity and a keyword, which other entities
  belong with it?* The pair-grouped split is the correct response to this
  artefact (a random directed split would leak 100% of test triples,
  Phase 2 §6), but the artefact also means the task's difficulty is set by
  the extraction's duplication, not by telecom reasoning.
- The honest headline format is: "TransE test MRR 0.0741 (bootstrap 95% CI
  0.0685–0.0799, n = 2,560 queries), Hits@10 0.2383 (CI 0.2223–0.2551),
  Hits@1 0.0035 (9/2,560); CV MRR 0.0596 ± 0.0003 (sample std, 3 folds);
  popularity baseline 0.0339; second split (pair-shuffle seed 123) test MRR
  0.0646; relation-free proximity control 0.0721; shuffled-relation control
  0.0754."

### 2.2 What the numbers mean — as a link-prediction task

- TransE's 0.0741 is far above random (exact random MRR 0.00183) and far
  above the popularity baseline (0.0339), and the win over DistMult/ComplEx
  is real (paired CIs exclude zero by a wide margin, §16). But the absolute
  level is the story: the median true tail sits at rank 425 of 4,977, the
  mean rank is 1,093.8 (random would be 2,489), and one third of all queries
  (853/2,560, 33.3%) rank the truth beyond 1,000. Only 610/2,560 queries
  (23.8%) put the truth in the top 10, and only 9 put it first. A model
  that ranks the right answer 425th on a typical query has not learned the
  relation structure in any usable sense — it has learned a coarse
  neighbourhood signal.
- The runners-up are indistinguishable from random. DistMult's median rank
  is 2,448 and ComplEx's 2,295 (random: 2,489); 74.5% and 75.2% of their
  queries rank the truth beyond 1,000. Their MRRs (0.0170, 0.0181) sit just
  above random (0.0018) only because a small number of rank-1 hits (26 and
  28) contribute most of the reciprocal-rank mass. RotatE (0.0047) and the
  GNN (0.0080) are worse still. The field's standard models do not merely
  underperform TransE here — four of the five learned models are, for
  practical purposes, random rankers with a few lucky hits.
- The ordering of difficulty is stable across the three refit models only
  in the weak sense that TransE beats both runners-up on every relation
  group and every relation with ≥ 20 test triples except one — "provide"
  (n = 34), where ComplEx (0.0424) beats TransE (0.0359) — and at n = 10
  DistMult beats TransE on "define" (0.1033 vs 0.0528). That stability is
  real but thin: it is the stability of "TransE's proximity signal works a
  little, the others' does not work at all", not of a learned relation
  semantics. (Phase 5+6 §5.6 states the "every listed relation" claim
  without the "provide" exception; its own table contradicts it.)

### 2.3 The proximity finding — what TransE actually learned

This phase's central new measurement (measured in Part B of this phase): with the refit TransE
embeddings, scoring by entity proximity alone — score −||h−t||², relation
vector set to zero — gives test MRR **0.0721** (H@10 0.2391) against the
true relation's **0.0741** (H@10 0.2383). Replacing each relation embedding
with a randomly permuted relation embedding (3 permutations, seeds 7/8/9)
gives **0.0754** on average (0.0764 / 0.0736 / 0.0762). Paired bootstrap
(10,000 resamples): true-minus-proximity **+0.0021 [0.0008, 0.0035]**,
true-minus-shuffled **−0.0013 [−0.0030, 0.0006]**. The finding replicates
on a second split (pair-shuffle seed 123): true 0.0646, proximity 0.0636.

Reading, stated precisely:

- The relation label contributes **0.0021 MRR points (2.8% relative)** over
  pure entity proximity — statistically nonzero, practically nothing. And a
  shuffled relation is indistinguishable from the true one. The benchmark
  as an evaluation **cannot distinguish a model that learned relations from
  one that learned entity proximity**.
- This does not mean training ignored relations: the entity embeddings were
  shaped by relation-aware training (TransE pulls h+r toward t for training
  triples), so the proximity signal was learned *through* relation-labelled
  triples. What it means is that, at scoring time, the ranking is driven by
  how close the head and tail entities sit in the learned space — entities
  that co-occur in the same spec area cluster together — and the specific
  keyword attached to the query barely moves the ranking.
- In domain terms: the model learned *which 3GPP entities belong together*,
  not *how* they belong together. "PCF — Condition — AMF" and "PCF —
  obtain — AMF" would rank nearly identically. That is the limit of what
  this extraction graph can teach: the triples' relation labels are
  free-text keywords with case variants and comma-joined lists (P2-7), and
  the evaluation shows the models treat them as nearly interchangeable.
- The one place a relation vector does matter is the head-self artefact
  (§2.4): score(h,r,h) = −||R[r]||², so the relation's norm sets the
  self-score. That is the relation embedding's largest measurable effect in
  this benchmark — and it is an artefact, not semantics.

### 2.4 The rank-1 slot is occupied by the query entity itself

- Measured in this phase from the refit (Part B): on tail queries, the
  **unfiltered top-1 prediction is the head entity itself in 1,254/1,280
  queries (98.0%)**; on head queries, the unfiltered top-1 is the tail
  entity itself in **1,253/1,280 (97.9%)**. The median rank of the
  query's own other endpoint is 1 in both directions, and it sits in the
  top 10 in 99.9% of tail queries. Filtering does not remove it (1,254/1,280
  filtered top-1s are still the head), because (h,r,h) is not a known
  triple. This is the mechanism behind Hits@1 = 0.0035: the rank-1 slot is
  systematically occupied by a wrong answer, and the true tail can only win
  it in the 2% of queries where the self-entity does not.
- The demo (report §4.6, 0/3, all three top-1s the head) is therefore not
  an unlucky anecdote — it is representative of 98% of test queries. The
  report's mechanism (§4.6, offered as an interpretation) is confirmed as
  a measured fact, and its scope was understated: it is not a demo
  curiosity, it is the model's dominant behaviour.
- The H@1 inversion (M1) now has a mechanism, not just a description:
  TransE's rank-1 is the query entity (wrong 98% of the time), while
  DistMult/ComplEx put a few true tails at rank 1 (26/28) and almost
  nothing in ranks 2–10 (H@3 0.0148/0.0187 vs TransE's 0.0992). TransE wins
  on breadth of mid-rank hits; it is the worst model at the rank that
  matters for any deployed use. A paper that calls TransE "best" on MRR
  alone is correct; a paper that implies it is the most accurate model at
  rank 1 would be wrong — and on the frequent relations (H@1 0.0000,
  0/1,664 queries) and on Condition (H@1 0.0000, 0/1,116) TransE *never*
  ranks the truth first at all. All 9 of its rank-1 hits sit on
  non-Condition, mostly rare relations (7/9 in the rare ≤5 group, 5/9 on
  unseen-relation triples).

### 2.5 What the numbers do NOT mean

1. **No telecom QA system is demonstrated.** The QA arm is a graph-traversal
   exercise over keyword triples (§5), not a system that answers a telecom
   engineer's question, and its KG method scores 0.00 at acc@1. No natural
   language, no information need, no deployment, no user evaluation.
2. **No extraction validation is demonstrated.** The benchmark takes the
   extracted triples as ground truth and measures ranking against them. A
   triple that is wrong in the extraction (a malformed name, a wrong
   relation keyword) counts as a correct answer if the model ranks it
   first, and as a model error if it does not. The benchmark cannot tell a
   modelling failure from an extraction error — and §3 shows it cannot
   check any triple against source text at all.
3. **No claim about 3GPP Release 19 as a whole is supportable.** The
   cleaned graph keeps 4,977 of 21,540 published nodes (23.1%); the
   modelling statements are about the cleaned subgraph, and mostly about
   its Condition-dominated core (§6). Any sentence about "the 3GPP Rel-19
   graph" that is really about the cleaned 4,977-node subgraph must say so.
4. **No claim about other releases, other KGs, or other domains.** Single
   graph, single release, no Rel-13 comparison (gated + licence), no second
   KG, no temporal signal (§8). The TransE-vs-runners-up ordering is a fact
   about this graph, and it is the *inverse* of the FB15k-237 ordering
   (Phase 4) — which is itself evidence that the ordering does not travel.
5. **No claim that the model learned telecom relations.** §2.3: the relation
   embedding adds 0.0021 MRR over proximity, and a shuffled relation scores
   the same as the true one. The benchmark cannot support any sentence of
   the form "the model learned what Condition/include/require mean".
6. **No claim that 0.0741 is the graph's ceiling.** §17: the number is the
   best of six fixed, untuned configurations on one split; the second split
   already moves it by −0.0095.
7. **No per-entity generalisation claim.** 297/1,280 test triples (23.2%)
   have a head entity that never appears in any training triple (same count
   for tails, by the pair grouping); those entities' embeddings are random
   initialisations, and the model ranks them by proximity to random vectors.
   The headline averages over those triples without saying so.

## 3. The extraction audit's domain implications

### 3.1 No source text anywhere — what can and cannot be claimed about triple correctness

- The audit's three structural facts (Phase 2) are properties of the
  *dataset*, verified from disk, and they bound everything the paper can
  say about correctness. The 896,453 "text chunks" hold no text; the 6,044
  "entity mapping" entries hold no entity information; no 3GPP document
  text exists anywhere in the 303 MB download. Provenance is an id-level
  link only: a triple points at a chunk id, and 114 node chunk refs (25
  distinct ids) and 204 edge chunk refs point at ids absent from the chunks
  file; 172 nodes have no provenance at all (empty `source_id`).
- What this means for the benchmark: **no triple in this dataset can be
  verified against the 3GPP source wording, by the paper or by this audit.**
  The spot-check in Phase 2 §9 (7/10 sampled triples coherent against their
  own edge descriptions) checks triples against descriptions that are
  themselves extraction output — it is a consistency check, not a correctness
  check. The edge descriptions are chunk-level text, not entity-level text
  (the most common node description is the empty string; the next most
  common is "3GPP TR 21.905 [1]"), so even the description check is weak.
- The report states the provenance limit honestly in §2.6 ("provenance
  cannot be checked against source wording") but contradicts it in §1:
  "each triple carries provenance back to a source text chunk" (§21, O-1).
  A chunk id is not a source text chunk when the chunk file holds no text.
  The final paper must say "id-level provenance only" everywhere, and must
  not present the extraction audit as a validation of the triples — it is a
  measurement of the extraction's *noise* (malformed names, truncated names,
  bare clause numbers and note labels as entities), not of its *correctness*.
- Consequence for the benchmark's meaning: the ground truth is the
  extraction's output, noise included. The model is scored on reproducing
  the extraction — including its errors. The 500-edge description sample
  (corrected 344/137/19) and the 40-edge sampled audit measure how noisy the
  ground truth is; they do not measure how right it is. Any sentence that
  treats a high MRR as evidence that the extraction is good, or a low MRR
  as evidence that it is bad, confuses the two. The low MRR here is
  consistent with both "the models are weak" and "the ground truth is noisy
  in ways no model can learn" — and the audit cannot separate them, because
  there is no gold standard to separate them against.

### 3.2 The marker-node removal and the "inflation" framing

- Removing REF/DEF edges is the right modelling decision, and the report's
  reasoning is correct: REF (degree 9,624) and DEF (degree 6,966) are marker
  nodes, not telecom entities; 16,590/31,718 edges (52.3%) touch them, all
  carrying Reference or Definition; their edges record that an entity *has*
  a reference or a definition, not a semantic relation between two entities.
  Keeping them would make the benchmark a test of predicting REF/DEF, which
  the popularity baseline does perfectly.
- But the "inflation" framing (§5, §21 O-14) overreaches in two ways.
  First, the comparison is between **different test sets**, not the same
  model with and without a defect: the full-graph test set is 52% marker
  tails, the cleaned test set is 0% marker tails. The popularity baseline's
  0.2481 (corrected; staged 0.2492) on the full graph vs 0.0339 on the
  cleaned graph (a 7.3× drop) shows that the two tasks differ, not that one
  number is inflated and the other is true. The full-graph number is the
  correct answer to a trivial task; the cleaned number is the correct answer
  to the intended task. "Inflation" implies the full-graph number is wrong;
  it is not wrong, it is uninteresting.
- Second, the claim as written generalises beyond what was measured:
  "Any future work on this graph that does not remove those edges will
  report inflated numbers" (§5). What was demonstrated is the popularity
  baseline's inflation. **No embedding model was ever run on the full
  graph**, so the inflation for learned models is plausible but unmeasured
  (Phase 4 narrowing). A TransE trained on the full graph might score very
  differently — its relation embeddings for Reference/Definition would be
  trained, its entity embeddings would be shaped by 16,590 extra edges, and
  the head-self artefact would interact with the marker hubs. The final
  paper must say "demonstrated for the popularity baseline; embedding
  models were not run on the full graph, so the inflation for them is
  plausible but unmeasured".
- One further domain point: removing REF/DEF also removes the only edges
  that carry the *documentary* structure of the graph — which entity is
  defined where, which entity references what. The cleaned graph is purely
  the "semantic" keyword triples, and 68.4% of published nodes vanish with
  the marker edges and the isolated-node removal. The cleaned graph is a
  defensible modelling object, but it is not "the 3GPP graph" — it is the
  23.1% of it that survives a particular cleaning, and the paper must keep
  that framing explicit wherever "the graph" is discussed (P2-8).

## 4. The QA task as a telecom task

### 4.1 Do the questions resemble anything a telecom engineer would ask?

No. A question in this benchmark is not a question: it is a head-entity
name plus two relation keywords, e.g. "subscriptionId | include | Resource
URI | Condition | answer Table 6.1.3.2.2-1", "local policy | Condition |
MCData client | Condition | answer MCData user", "5G MBS Session control
role | initiate | MC Service server | Condition | answer Media". No
engineer asks "subscriptionId include Resource URI Condition" — there is
no interrogative, no information need, no natural language at all. The
task is a two-step graph traversal disguised as QA: recover the middle
entity of a test triple, then traverse one training triple from it.

- The question-text audit (this phase, §A6 of the script): 59/200 questions
  (29.5%) have the *same* relation on both hops (r1 = r2), and 50/200
  (25.0%) are Condition on both hops — a quarter of the benchmark is
  "X Condition Y Condition Z", which is not a two-hop question in any
  meaningful sense, it is two applications of the same catch-all keyword.
  17/200 answers (8.5%) are bare clause/table/note labels ("Table
  6.1.3.2.2-1" three times, "clause 6.1", "clause 5", "6.1.6.3)##\n(",
  "Table 6.1.6.2.5-1)##\n<|COMPLETE|"), 7/200 answers carry extraction
  fragment markers (`)##`, `relationship<`), 17/200 heads are clause/table
  labels, 11/200 heads carry fragment markers. The "answer" to a question
  is, in one question in twelve, a table number.
- The question set covers only the well-connected part of the test set
  (983/1,280 test triples, 76.8%, can seed a question at all — P2-6), and
  the 200 built questions are drawn from the first coverable test triples in
  the seed-42 permutation, so the covered subset is biased toward
  well-connected middle entities. The QA result is a result on that subset,
  not on the test set, and the report does not state the coverage limit.
- The comparison with the established multi-hop QA literature (Phase 4)
  makes the narrowness explicit: HotpotQA (113k crowdsourced
  natural-language questions over documents), MetaQA (400k+ templated
  questions over WikiMovies, 3-hop Hits@1 62.5% in 2018), EmbedKGQA (94.8%
  on 3-hop MetaQA). This benchmark's 200 keyword triples are a different,
  much narrower task — graph-path recovery, not question answering — and
  its numbers must never be compared with HotpotQA F1 or TeleQnA accuracy
  (Phase 4 banned claims).

### 4.2 Is TF-IDF winning a meaningful result, or an artefact?

It is a real win on the benchmark as built, and an artefact of the
extraction as a telecom result. Both halves are now measured:

- **The win is real, and this phase strengthens it.** Phase 5+6 could not
  establish the acc@5 win (unpaired 95% CI [−0.008, 0.158] includes zero;
  no paired test possible because per-question outcomes were not saved).
  This phase reconstructed the per-question outcomes (Part B: TransE refit
  + exact TF-IDF replay, aggregates verified: KG 0/40, TF-IDF 22/55) and
  ran the paired test: McNemar exact two-sided **p = 0.04 at acc@5**
  (discordant 31 TF-IDF-only vs 16 KG-only; both correct 24, neither 129)
  and **p ≈ 4.8×10⁻⁷ at acc@1** (22 vs 0). The acc@5 win is now
  statistically established — but marginally (p = 0.04; flipping 8
  discordant pairs would erase it), and it must be reported with the
  p-value, not as a bare "wins".
- **The win is a description-matching artefact, and this phase quantifies
  it precisely.** The gold second-hop edge description itself names the
  answer entity in **157/200 (78.5%)** of questions. Of TF-IDF's 55
  acc@5-correct answers, **46/55 (83.6%)** have the answer named in the
  description of a retrieved document (26/55 in the top-1 document's
  description). (Phase 5+6's 51/55 counted the full document string —
  head name + relation + description; the description-only count, computed
  here, is 46/55.) TF-IDF is largely doing string matching against
  descriptions that restate the triple — which is exactly what the report
  says (§4.4), and the report's framing ("lower bound, not a tuned RAG
  system") is fair. But the comparison is therefore a comparison of
  *information channels* (text vs structure), not of two QA systems on
  equal footing: the KG method sees only (head, relation) ids, TF-IDF sees
  prose that names the answer. The headline should say so.
- **The KG method's failure is a first-hop failure, and this phase
  decomposes it.** The true middle entity is in the KG method's top 5 in
  only **47/200 questions (23.5%)** — consistent with TransE's H@5 on the
  underlying link-prediction task. Conditional on the first hop succeeding,
  the KG method recovers the answer in 31/47 (66.0%); conditional on it
  failing, it recovers it in only 9/153 (5.9%). The second hop is not the
  problem — the second hop traverses training triples deterministically and
  works two thirds of the time when it starts from the right middle. The
  QA failure *is* the link-prediction failure (TransE H@1 0.0035, median
  rank 425): the first hop almost never recovers the middle, so the second
  hop starts from a wrong intermediate. EmbedKGQA (Phase 4, source 27)
  shows the KGE-for-QA idea itself is sound (94.8% on 3-hop MetaQA) — it
  is the *model quality on this graph* that fails.
- TF-IDF's win does not depend on Condition: acc@5 is 0.2921 on
  Condition-second-hop questions (n = 89) vs 0.2613 on non-Condition
  (n = 111); acc@1 0.1348 vs 0.0901. The dominance shapes the result
  (Condition is 44.5% of second hops) but does not reverse it.

## 5. Per-relation breakdown and the overfit verdict, in domain terms

### 5.1 The per-relation breakdown

Per-relation-group test MRR (TransE, corrected notebook cell 38,
reproduced exactly from the refit ranks in this phase):

| Group (train count) | Test triples | TransE | DistMult | ComplEx |
|---|---|---|---|---|
| Frequent (≥ 100) | 832 | 0.0803 [0.0733, 0.0872] | 0.0166 | 0.0225 |
| Mid (6–99) | 318 | 0.0592 [0.0497, 0.0691] | 0.0185 | 0.0114 |
| Rare (≤ 5, incl. unseen) | 130 | 0.0712 [0.0504, 0.0942] | 0.0156 | 0.0058 |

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

Three readings, two of them new in this phase:

1. **The headline is a Condition result.** Condition is 558/1,280 test
   triples (43.6%), and TransE's Condition MRR (0.0888, CI [0.0800,
   0.0978]) sits above its non-Condition MRR (0.0628, CI [0.0562,
   0.0701]) — the CIs do not overlap. Excluding Condition, the headline
   would be 0.0628, not 0.0741. "TransE scores 0.0741 on this graph" is,
   in large part, "TransE scores 0.0888 on Condition triples". Condition
   is also the least informative relation in the vocabulary (a catch-all
   keyword for "this triple holds under these conditions"), so the best
   headline number comes from the least meaningful relation. Any claim
   about "the graph" that is really about Condition should say so.
2. **The rare-beats-mid "counter-intuitive" finding is not established,
   and its offered explanation is contradicted.** The rare-minus-mid
   difference is +0.0120 with bootstrap 95% CI [−0.0113, 0.0373]
   (P(diff ≤ 0) = 0.169) — the gap is noise at n = 130 vs 318 triples.
   Worse for the report's interpretation ("rare relations have very few
   distinct candidate tails, so ranking among them is easier"): split the
   rare group, and the ordering reverses. Seen-rare relations (1–5 training
   triples, 66 test triples) score **0.0512** [0.0296, 0.0771] — *below*
   mid (0.0592), diff −0.0081 [−0.0315, 0.0199] — so the expected
   frequent > mid > rare ordering holds once the unseen triples are
   separated out. The entire rare>mid gap is the unseen-relation subset
   (§5.2). And the mechanism is wrong on its own terms: filtered ranking
   is over all 4,977 entities, not over the relation's candidate tails, so
   "fewer candidate tails" cannot make ranking easier directly; the
   measured correlation across the 15 relations with ≥ 5 test triples
   between log distinct training tails and TransE MRR is **r = 0.008** —
   no relationship at all. The interpretation must be dropped, not merely
   labelled as interpretation.
3. **TransE beats both runners-up on every group and every listed
   relation with one exception — "provide" (n = 34), where ComplEx (0.0424)
   beats TransE (0.0359) — but the runners-up are near-random everywhere.**
   The win's breadth is real; its substance is thin. The most informative
   per-relation numbers are the ones that show the models failing
   uniformly: among relations with ≥ 20 test triples DistMult never exceeds
   0.0282 (support) and ComplEx never exceeds 0.0424 (provide). At n = 10,
   DistMult reaches 0.1033 on "define", beating TransE's 0.0528 — small-n
   noise, but it shows the runners-up are not uniformly below TransE once n
   gets small. There is no relation on which any model works well: among
   relations with ≥ 10 test triples the maximum TransE MRR is 0.1571
   ("trigger", n = 12), and no relation with ≥ 20 test triples exceeds
   0.136. (Relations with fewer test triples reach higher values on tiny
   n — e.g. "improve" 0.75 on n = 2 — which is small-n noise, not signal.)

### 5.2 The "unlearnable by construction" triples are TransE's best subset

- 64 test triples (5.0%) carry a relation never seen in training (31
  distinct relations: "influence" ×4, "send receive exchange",
  "activate,require", "not configured", "no power control", "located_at",
  "run,search", "applies under", "provide to", "reflect", "deallocate",
  "type of" ×2 each). The report states twice (§3.1, §6) that they are
  "unlearnable by construction". **For TransE this is false.** TransE
  scores **0.0919** on them (95% CI [0.0577, 0.1311]), *above* its overall
  0.0741, with H@1 0.0391 (5/128 queries) and H@10 0.2344 (30/128) — eleven
  times the rank-1 rate of the overall test set. DistMult (0.0015) and
  ComplEx (0.0009) score ~random on the same triples, exactly as
  "unlearnable" predicts — so the claim holds for the bilinear/complex
  models and fails for TransE, which is the kept model.
- The mechanism is the proximity finding (§2.3): on unseen relations the
  relation embedding is an untrained random vector, so TransE's score is
  essentially −||h + r_random − t||² — a proximity ranking with noise —
  and proximity alone scores 0.0734 on these triples. The residual
  true-minus-proximity (+0.0185, CI [0.0010, 0.0391]) is not
  distinguishable from a shuffled relation (+0.0158, CI [−0.0028,
  0.0377]). So the unseen triples are "learnable" only in the sense that
  entity proximity carries signal about them — which is the same sense in
  which the whole benchmark is learnable. The report's "unlearnable by
  construction" must be replaced with: "64 test triples carry relations
  never seen in training; no structural model can learn their relation
  semantics, and DistMult/ComplEx score ~random on them (0.0015/0.0009);
  TransE scores 0.0919 on them via entity proximity, which shows the
  benchmark's signal is proximity, not relation learning."
- Consequence for the 90% gate arithmetic (§17): the unseen triples do not
  cap MRR below 0.90. Even treating them as random, the ceiling would be
  0.9501; with their measured 0.0919 it is 0.9546. The gate fails for other
  reasons.

### 5.3 The overfit verdict, in domain terms

- The notebook's verdict (cell 34): train-subsample MRR 0.3323 (H@10
  0.8859) vs test 0.0741, gap 0.2582 > 0.15 → OVERFIT; val−test gap 0.0027.
  The numbers are exact and the verdict follows the notebook's own rule.
  In domain terms the verdict means: the model memorised which entities
  co-occur in the 10,344 training triples (train H@10 0.8859 — it can
  nearly reproduce the training graph) and transfers almost none of that
  to held-out triples. It memorised the *graph*, not the *semantics* —
  which is consistent with §2.3: what there is to memorise is entity
  co-occurrence, and what there is to transfer (relation semantics) the
  model never learned.
- Two qualifications (carried from Phase 5+6, m4): the 0.15 threshold is
  the author's arbitrary rule, not a statistical test; and the train
  subsample is scored on triples the model trained on, so a high train MRR
  is memorisation by construction. The val−test gap (0.0027) is the
  stronger evidence that the test number is not a split artefact — though
  §13 shows the split itself moves the number by −0.0095, which dwarfs
  the val−test gap.
- TransE is overfit by the notebook's rule and underfit in absolute terms
  — both at once (Phase 5+6 §6.6). The runners-up are more overfit, not
  less: DistMult/ComplEx drive training loss to ≈0.95 (vs TransE's ≈10.2,
  tail+head summed) and score *worse* on test. Fitting the in-batch
  training objective harder means memorising, not learning transferable
  structure, on this graph.

## 6. The demo predictions

- Report §4.6: 3 test triples (seed 99), TransE top-1 unfiltered, 0/3
  correct, all three top-1s the head entity (inter-RAT, location
  information, NR). The demo is n = 3 and must never be quoted as evidence
  (m3) — but this phase measured the phenomenon it illustrates on the full
  test set (§2.4): the head is the top-1 in 98.0% of tail queries and the
  tail is the top-1 in 97.9% of head queries. The demo is representative,
  and the final paper should replace the demo's anecdotal framing with the
  measured rates: "TransE's top-1 prediction is the query entity itself in
  98% of test queries; a correct top-1 would be a surprise, not the norm
  (test H@1 0.0035)".
- In domain terms the demo's predictions are nonsense answers: asked
  "inter-RAT involve ?", the model answers "inter-RAT". A telecom engineer
  shown this demo would conclude the model does not understand the question
  — correctly. The demo's honest role is as a visible failure mode, and it
  should be labelled as such, with the full-test head-self rates beside it.

## 7. Scope, and external validity

- **One graph, one release, one split.** The modelled population is: the
  cleaned 4,977-node subgraph of one extraction of 3GPP Release 19
  specifications, as published in February 2026. No second KG, no Rel-13
  comparison (gated + licence forbids publishing derived results — P2-3,
  with the 401 itself still not re-verified live), no temporal signal (all
  nodes/edges Rel-19, created_at spans a single 23.3-hour extraction
  window), no held-out-relation split beyond the accidental 64 unseen
  triples, no held-out-entity split. The model has never seen a spec
  outside the 364 TS documents in the chunk index, a release other than
  Rel-19, or a triple whose relation was not in the extraction's keyword
  vocabulary.
- **The cleaned train graph is fragmented.** The training triples form 653
  weakly connected components over the 4,477 nodes with training edges;
  the largest holds 2,368 nodes (52.9%). Nearly half the training graph
  sits outside the largest component, in hundreds of small components —
  the graph is a collection of spec-area clusters, not one connected
  telecom system. And 68.75% of test triples (880/1,280) have a head or a
  tail with train degree ≤ 2; 21.7% (278/1,280) have both endpoints at
  degree ≤ 2. The benchmark is, for the most part, ranking among entities
  the model has barely seen — which is why proximity, not relation
  learning, is what transfers.
- **No external validity is demonstrated, and none is claimed in the
  report beyond the dataset** — which is to the report's credit. The final
  paper must keep it that way: no sentence may generalise from Rel-19 to
  "3GPP knowledge graphs", "telecom KGs", or "link prediction on telecom
  graphs".

## 8. Which metric should lead, and why

**Test MRR and Hits@1 must lead together; neither may lead alone.**

1. MRR says TransE (best of the six fixed configurations); Hits@1 says
   TransE is the *worst* KGE model (0.0035 vs DistMult 0.0102, ComplEx
   0.0109) and that its rank-1 is the query entity 98% of the time.
   Reporting MRR alone presents a mid-rank breadth result as a modelling
   win; reporting H@1 alone hides the fact that TransE is the only model
   whose top-10 contains the truth a quarter of the time. Both must appear
   in every headline sentence, with the head-self rate beside H@1.
2. Hits@10 must lead beside MRR, because the H@1/H@3/H@10 profile *is*
   the calibration statement for this benchmark (§15): H@10 0.2383 is the
   only Hits number above 0.10, and it is the honest statement of what the
   model can do ("the truth is in the top 10 a quarter of the time").
3. The popularity baseline (0.0339) must lead beside TransE, because it is
   the no-learning floor: TransE beats a frequency table by 0.0402 MRR
   points, and four of the five learned models lose to it. Any headline
   without the baseline invites the reader to mistake 0.0741 for a strong
   number.
4. The honest headline format is: "TransE test MRR 0.0741 (bootstrap 95%
   CI 0.0685–0.0799, n = 2,560) and Hits@10 0.2383, Hits@1 0.0035 (9/2,560;
   the top-1 prediction is the query entity itself in 98% of test queries);
   CV MRR 0.0596 ± 0.0003; popularity baseline 0.0339; second split test MRR
   0.0646; relation-free proximity control 0.0721; two-hop QA KG 0.00/0.20
   vs TF-IDF 0.11/0.275 (McNemar p = 0.04 at acc@5)."

## 9. Reporting-standards check (KGE benchmarking standards)

Link-prediction benchmarking has an established evaluation standard
(filtered MRR/Hits@k per Bordes et al. 2013; leakage-controlled splits
since Toutanova & Chen 2015 / Dettmers et al. 2018; configuration-aware
comparison per Rossi et al. 2021 / Ali et al. 2021). Judged against it:

| Item (KGE benchmarking standard) | Verdict | Evidence |
|---|---|---|
| Filtered MRR/Hits@k, both directions | Met | Code-verified (Phase 3, C-08/C-09); every Hits rate reproduces from an integer count (Phase 5+6 §6.3) |
| Leakage-controlled split | Met, and stricter than standard | Undirected-pair grouping; 0 direct overlap, 0 pair overlap, 0 reverse leakage (Phase 2 §6, Phase 5+6 check 6); necessary because the graph is 100% symmetric |
| No test use for tuning | Met in the corrected notebook | Cell 31 selects by val MRR (Phase 3, C-01 fixed; Phase 5+6 check 1 PASS) — but the report still says "best model by test MRR" (§21, O-9) |
| Baselines reported | Met in form, qualified in substance | Popularity baseline reported and beaten only by TransE — but its H@1/H@3 were never computed (m2), and it is scored on 1,280 tail queries vs 2,560 for KGE models |
| Uncertainty (CIs, repeated seeds) | Absent from the project | No CIs in the project; audit adds them (Phase 5+6 §5.5, §14 here); single fixed split; seed sensitivity measured only by the audit (3 seeds) |
| Hyperparameter tuning / configuration disclosure | Not met | All settings fixed a priori, no search (M2); hyperparameters are stated, not searched |
| Independent validation (CV) | Partial | 3-fold CV exists — but folds overlap the main test set (M3) and non-best models are CV'd at reduced epochs (same-epoch CV closes this, §13) |
| Per-relation / subgroup reporting | Partial | Group breakdown exists (cell 38) — but the rare-group interpretation is contradicted (§5.1) and no CIs were reported (added here) |
| Calibration / rank distribution | Absent from the project | No rank-distribution analysis in the project; audit adds it (§15): the Hits profile is the calibration statement |
| Code / data availability | Partial | Notebook + CSVs + figures present; no model files (no saved parameters or ranks — the audit had to refit to get them); data via HF (public, CC BY-NC 4.0) |
| Limitations disclosed | Partial | Report §6 discloses the 0.90 miss, the Rel-13 block, the empty chunks, the empty mapping, the 64 unseen triples and the CV epoch asymmetry honestly — but §§1/3/4/5/7 contain the 20 overreaching sentences catalogued in §19, and the proximity finding, the head-self rate and the split sensitivity are undisclosed (they are new in this phase) |
| Intended use, target population | Stated honestly in scope | The report claims only two things (a benchmark on this graph, a QA benchmark on the same graph) and disclaims first-model-overall — the overreach is in individual sentences, not in the paper's stated scope |

**Net assessment:** as a *reproducible benchmarking report* the work is above
the field's median (exact counts, a leakage-free split that is stricter
than the standard, a disclosed licence discrepancy, an honest demo intent,
no SOTA or first-model-overall claim); as a *telecom model* it scores near
zero on the validity half — which is fine, because it is not one, provided
the final paper says so in the same breath as its numbers. The standards
failure in the current report.md is not the absence of a deployment
evaluation; it is that individual sentences borrow more than the evidence
supports ("unlearnable by construction", "best model by test MRR",
"not honestly reachable on this dataset", "will report inflated numbers")
while the headline itself rests on a single split and a proximity signal
the paper never measured.

## 10. Honest scope sentence (for the final paper)

> On the 3GPP Release 19 telecom knowledge graph published by GSMA
> (`GSMA/telecom-kg-rel19`; 21,540 nodes / 31,718 edges as published,
> cleaned to 12,914 triples / 4,977 nodes / 611 relations), TransE (dim 64,
> fixed configuration, selected by validation MRR) scores test MRR 0.0741
> (bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries) and Hits@10 0.2383,
> Hits@1 0.0035, with cross-validation MRR 0.0596 ± 0.0003 and a second
> split scoring 0.0646, beating the popularity baseline (0.0339) and the
> runners-up DistMult (0.0170) and ComplEx (0.0181) on MRR — but a
> relation-free entity-proximity ranking scores 0.0721 and a shuffled
> relation scores 0.0754, so the relation labels contribute ~0.002 MRR
> points; the top-1 prediction is the query entity itself in 98% of test
> queries; the headline is Condition-driven (Condition 0.0888 vs
> non-Condition 0.0628); and on 200 two-hop questions the KG method scores
> 0.00/0.20 against TF-IDF's 0.11/0.275 because the first hop recovers the
> middle entity in only 47/200 questions while the retrieval corpus's
> descriptions name the answer in 157/200 — so this is a first
> link-prediction and two-hop QA benchmark on this exact dataset and a
> measured negative result, not a telecom QA system, not a deployment, and
> not evidence that any model learned telecom relation semantics.

---

# PART B — PHASE 10: ROBUSTNESS / SENSITIVITY

## 11. Error-analysis summary (detail in §12)

- **Errors are rank errors, not classification errors — and they are
  deep.** TransE's median true-tail rank is 425; a third of queries rank
  the truth beyond 1,000. DistMult/ComplEx are near-random (median ranks
  2,448/2,295 vs random 2,489). The error is not "the model confuses two
  similar entities" — it is "the model has almost no ranking signal for
  most queries".
- **Errors are dominated by the rank-1 self-prediction.** The model's most
  confident prediction is the query entity itself (98% of queries, both
  directions). The 9 rank-1 hits are the exception, and they sit on rare /
  unseen relations, not on the frequent relations where the MRR is highest
  (frequent H@1 = 0.0000).
- **Errors concentrate on sparse entities and on the long tail of
  relations.** 68.75% of test triples touch an entity with train degree
  ≤ 2; 383/611 relations have ≤ 5 training triples; 297/1,280 test triples
  have an endpoint entity never seen in training. The model fails where
  there is nothing to learn from — and, per §12, the one place it
  "succeeds" unexpectedly (unseen relations) is proximity, not learning.
- **The QA error is a first-hop error.** The true middle is in the top 5
  in 23.5% of questions; conditional on that, the second hop succeeds 66%
  of the time. The QA arm fails because link prediction fails, not because
  two-hop traversal fails.
- **No error is a labelling error on the available evidence — and none can
  be checked.** There is no gold standard beyond the extraction itself
  (§3.1). What the project never did: no sampled manual review of the
  model's ranking errors against 3GPP text (impossible — no text exists),
  no analysis of whether errors track spec area or entity type, no
  per-entity-type breakdown (entity types exist in the data: Concept,
  Terminology, Technology, UNKNOWN — never used in the evaluation).

## 12. Error analysis (recomputed in this phase from the stored ranks)

All counts below are recomputed from `phase5_6_ranks.npz` (verified: overall
MRR/H@1/H@3/H@10 reproduce the corrected run exactly; group MRRs reproduce
the corrected notebook's cell 38 exactly) and from the two refits.

### 12.1 Rank distribution — the Hits profile

| Rank band | TransE (n = 2,560) | DistMult | ComplEx |
|---|---|---|---|
| 1 | 9 (0.35%) | 26 (1.02%) | 28 (1.09%) |
| 2–3 | 245 (9.57%) | 12 (0.47%) | 20 (0.78%) |
| 4–10 | 356 (13.91%) | 40 (1.56%) | 29 (1.13%) |
| 11–50 | 161 (6.29%) | 70 (2.73%) | 65 (2.54%) |
| 51–100 | 87 (3.40%) | 48 (1.88%) | 43 (1.68%) |
| 101–1,000 | 849 (33.16%) | 458 (17.89%) | 451 (17.62%) |
| > 1,000 | 853 (33.32%) | 1,906 (74.45%) | 1,924 (75.16%) |
| Mean rank / median rank | 1,093.8 / 425 | 2,344.4 / 2,448 | 2,224.3 / 2,295 |

Reading: TransE's distribution is bimodal in the informative sense — 23.8%
of queries land in the top 10 (the signal), 66.5% land beyond rank 100 (the
noise), and the mass between ranks 11–100 is thin (9.7%). The model either
has the answer near the top or has essentially no idea. DistMult/ComplEx
have no top-10 mass to speak of (3.0% each) and three quarters of their
queries beyond rank 1,000 — their rank distributions are what uniform
random ranking looks like (random: mean 2,489, median 2,489, 80% beyond
1,000), with a small excess of rank-1 hits. The H@1 inversion is visible
here as a shape difference: TransE's 9 rank-1 hits against 245 rank 2–3
hits (a 1:27 ratio), DistMult's 26 rank-1 hits against 12 rank 2–3 hits
(a 2:1 ratio). TransE spreads its hits across ranks 2–10; the runners-up
concentrate what little they have at rank 1. That shape difference is the
whole MRR story: MRR rewards TransE's 245 rank-2–3 hits (RR 0.33–0.5)
far more than the runners-up's extra 17–19 rank-1 hits.

### 12.2 Head vs tail prediction asymmetry

| Model | Tail-query MRR | Head-query MRR | Paired diff [95% CI] | Tail H@1 / Head H@1 | Tail mean rank / Head mean rank |
|---|---|---|---|---|---|
| TransE | 0.0742 | 0.0740 | +0.0002 [−0.0037, 0.0041] | 0.0031 / 0.0039 | 1,085.6 / 1,102.0 |
| DistMult | 0.0183 | 0.0156 | — | 0.0109 / 0.0094 | 2,380.8 / 2,308.1 |
| ComplEx | 0.0198 | 0.0163 | — | 0.0117 / 0.0102 | 2,208.8 / 2,239.8 |

There is no head/tail asymmetry for TransE (paired CI includes zero, and
the point difference 0.0002 is a tenth of the bootstrap SE) — as the full
symmetry of the graph predicts. This also disposes of the popularity
baseline's direction asymmetry as a concern (Phase 5+6 §5.4, quantified as
≤ 0.001): the two directions are the same task on this graph, twice. The
one asymmetry that does exist is the head-self artefact's symmetry: the
top-1 is the query's own endpoint 98.0% of the time in the tail direction
and 97.9% in the head direction (§2.4).

### 12.3 Per-relation performance (detail in §5.1)

- Condition dominates and scores best (0.0888, n = 558); the next relations
  by size score 0.044–0.066, except require (0.1276, n = 22) and contain
  (0.1357, n = 20) — the two highest per-relation MRRs in the table, both
  on n ≤ 22 triples, i.e. noisy maxima over 15 relations with ≥ 10 test
  triples. No per-relation MRR above 0.14 exists anywhere in the benchmark.
- The failure mode by relation frequency (§5.1): frequent 0.0803, mid
  0.0592, seen-rare 0.0512, unseen 0.0919. The expected monotone ordering
  holds once the unseen triples are separated; the anomaly is the unseen
  subset, and its explanation is proximity (§5.2), not relation learning.
- TransE beats both runners-up on every relation group and every relation
  with ≥ 20 test triples except "provide" (n = 34), where ComplEx (0.0424)
  beats TransE (0.0359); at n = 10 DistMult beats TransE on "define"
  (0.1033 vs 0.0528). Among relations with ≥ 20 test triples DistMult never
  exceeds 0.0282 (support) and ComplEx never exceeds 0.0424 (provide).
  There is no relation on which any model but TransE works, and no relation
  on which TransE works well.

### 12.4 Where the models fail, in one paragraph

TransE fails by ranking the truth deep (median 425) on two thirds of
queries, and by spending its rank-1 slot on the query entity itself (98%);
it succeeds, when it succeeds, by placing the truth in ranks 2–10 on the
back of entity proximity, most reliably on Condition triples and on
unseen-relation triples where proximity is the only signal available.
DistMult and ComplEx fail almost everywhere (median rank ≈ random) except
for a handful of rank-1 hits. RotatE and the GNN fail everywhere including
rank 1 (5 and 8 rank-1 hits in 2,560 queries). The QA arm fails at the
first hop (middle in top 5 in 23.5% of questions) and therefore cannot
succeed at the second. The common cause is not a training bug — the
refits reproduce exactly, the losses behave as reported — it is that the
graph's signal is entity co-occurrence in a sparse, keyword-labelled
extraction, and none of the five learned models extracts more than a
proximity ranking from it.

## 13. Sensitivity and worst-case bounds

| Sensitivity | Measurement | Effect on headline |
|---|---|---|
| Second split (pair-shuffle seed 123, new in this phase) | TransE test MRR 0.0646, val 0.0723, best epoch 30; proximity 0.0636 | **−0.0095 MRR** vs the published split (0.0741) — ~3× the bootstrap SE (0.0029) and ~3× the training-seed range (0.0034) |
| Training seed (42/7/123) | Test MRR 0.0741 / 0.0776 / 0.0769 (mean 0.0762 ± 0.0018) | Range 0.0034; published seed 42 is the *lowest* of the three — the headline is not a lucky-seed pick |
| Embedding dim (32/64/128) | Test MRR 0.0735 / 0.0741 / 0.0771 | +0.0036 from 32 → 128, within seed noise; capacity is not the binding constraint |
| ComplEx epochs (80 → 120) | Best epoch 100, val 0.0268, test 0.0189 (vs 0.0181) | +0.0008; plateaus by epoch 100, still 3.9× below TransE |
| Same-epoch CV (own best epoch) | TransE@20 0.0577 ± 0.0008; DistMult@70 0.0135 ± 0.0013; ComplEx@80 0.0147 ± 0.0012 | Runners-up lift +0.0008/+0.0011; ranking unchanged; TransE CV drops −0.0019 |
| Relation label (proximity / shuffled controls, new) | Proximity 0.0721; shuffled (3 perms) 0.0754; true−proximity +0.0021 [0.0008, 0.0035]; true−shuffled −0.0013 [−0.0030, 0.0006] | The relation contributes ~0.002 MRR; a shuffled relation scores the same as the true one |
| CV folds (notebook) | TransE folds 0.0598 / 0.0593 / 0.0598 | Fold spread 0.0005 — but folds overlap the main test set, so this is not independent evidence (§18) |
| QA first hop | True middle in top 5 in 47/200 (23.5%) | KG acc@5 is 0.6596 given first-hop success vs 0.0588 given failure — the QA headline is a first-hop headline |
| QA paired test (new) | McNemar acc@5 p = 0.04 (31 vs 16 discordant); acc@1 p ≈ 4.8×10⁻⁷ (22 vs 0) | TF-IDF's win is now established, marginally at acc@5; flipping 8 discordant pairs would erase it |
| Test-selection (see §16) | Winner's curse 0.0000; TransE argmax in 10,000/10,000 resamples | Negligible on MRR; the procedure is still wrong, and the report still states it |

So the coherent worst case for the headline is: **the published 0.0741 is
0.0646 on a second split — the headline carries a split-to-split variation
of ~0.01, three times its own bootstrap SE — and the part of it that is
not entity proximity is 0.0021 MRR points.** The paper must carry the
second-split number beside the headline, not in a caveat three sections
later. The floor is a *lower* bound in the strict sense only for the
split-123 number (it is measured, not argued); the true split-to-split
spread is unknown from two splits, and the honest statement is that the
headline's sampling uncertainty (±0.003) understates its split uncertainty
(~±0.01).

## 14. Per-relation confidence intervals and subgroup analysis

### 14.1 TransE headline CIs (exact bootstrap, 10,000 resamples, seed 42 — verified in this phase against Phase 5+6)

| Quantity | n | Point estimate [95% CI] |
|---|---|---|
| TransE test MRR | 2,560 queries | 0.0741 [0.0685, 0.0799] |
| TransE test H@10 | 2,560 | 0.2383 [0.2223, 0.2551] |
| TransE test H@1 | 2,560 | 0.0035, Wilson [0.0019, 0.0067] |
| TransE test H@3 | 2,560 | 0.0992, Wilson [0.0882, 0.1114] |
| DistMult test MRR | 2,560 | 0.0170 [0.0130, 0.0213] |
| ComplEx test MRR | 2,560 | 0.0181 [0.0140, 0.0225] |
| TransE − DistMult (paired) | 2,560 | +0.0572 [0.0505, 0.0641], 0/10,000 resamples ≤ 0 |
| TransE − ComplEx (paired) | 2,560 | +0.0561 [0.0494, 0.0629], 0/10,000 resamples ≤ 0 |
| TransE − popularity baseline (MRR) | — | +0.0402 (point gap; no per-query ranks saved for the baseline) |

Reading: with n = 2,560 the headline MRR is nailed down to ±0.006 points;
the uncertainty that matters is not sampling uncertainty but the subgroup
spread (§14.2), the split sensitivity (§13, ±0.01) and the proximity
decomposition (§2.3), which the headline CI hides. The TransE CI
[0.0685, 0.0799] sits 0.82 points below the 90% gate — "90% not honestly
reachable" is a confidence statement for *these models* (§17) — but the
gate was evaluated on test, and the "not reachable" claim is unscoped
(Phase 4 banned claim; §21, O-11/O-16).

### 14.2 Subgroup analysis — per-group, per-relation, Condition, head/tail (verified in this phase)

- **By train-count group (TransE):** frequent 0.0803 [0.0733, 0.0872];
  mid 0.0592 [0.0497, 0.0691]; rare ≤5 (incl. unseen) 0.0712 [0.0504,
  0.0942]; seen-rare (1–5) 0.0512 [0.0296, 0.0771]; unseen 0.0919 [0.0577,
  0.1311]. The rare and mid CIs overlap substantially; the rare>mid gap
  (+0.0120, CI [−0.0113, 0.0373]) is not established (§5.1).
- **Condition vs the rest (TransE):** Condition 0.0888 [0.0800, 0.0978]
  vs non-Condition 0.0628 [0.0562, 0.0701] — non-overlapping CIs. The
  headline is Condition-driven, and the difference (0.0260) is four times
  the headline's bootstrap SE.
- **Head vs tail (TransE):** tail 0.0742 vs head 0.0740, paired diff
  +0.0002 [−0.0037, 0.0041] — no asymmetry (§12.2).
- **By entity degree:** 68.75% of test triples touch an entity with train
  degree ≤ 2; no per-degree MRR table exists in the project, and this
  phase did not compute one (the ranks file plus the split would support
  it — open item for Phase 12). The degree statistic is reported as a
  scope fact, not as a subgroup result.
- No demographic, spec-area or entity-type subgroup exists in the
  evaluation beyond relation/degree/Condition, so no subgroup analysis
  beyond per-group, per-relation, Condition and head/tail is possible. The
  tables in §5.1 and §12 *are* the subgroup analysis the data supports.

## 15. Calibration (audit-computed — NOT project output)

**Status in the project: missing, and the concept needs translating.**
Ranking metrics have no calibration in the classification sense — there is
no predicted probability to compare against an observed frequency, and the
project outputs no probabilities at all (the scores are unnormalised
negative squared distances; the training loss is a cross-entropy over
in-batch scores, so in-batch softmax probabilities exist during training
but are never reported, stored or calibrated). The analogue of calibration
here is the **rank distribution / Hits profile**: what fraction of the
model's top-ranked predictions are correct, and how does correctness vary
with rank. That is what §12.1 measures, and it is the calibration
statement for this benchmark:

| Rank band | TransE: share of queries | Of which correct (by construction) | Reading |
|---|---|---|---|
| Rank 1 (the model's top prediction) | 100% of queries have one | 9/2,560 correct (0.35%) | The model's most confident prediction is wrong 99.65% of the time |
| Top 3 | — | 254/2,560 correct (9.92%) | — |
| Top 10 | — | 610/2,560 correct (23.83%) | The truth is in the top 10 a quarter of the time |
| Rank 11–100 | 248/2,560 (9.69%) | — | Thin middle: the model rarely ranks the truth here |
| Rank 101+ | 1,702/2,560 (66.48%) | — | Two thirds of queries: effectively no signal |

Reading: **the model is catastrophically miscalibrated at rank 1 in the
sense that matters for use.** If the top-1 prediction were quoted as an
answer — which is what the demo does, and what any QA or completion use
would do — it would be wrong 99.65% of the time, and in 98% of cases the
quoted answer would be the query entity itself (§2.4). There is no
recalibration that fixes this: the rank-1 slot is occupied by the
self-entity by construction of the TransE score (score(h,r,h) = −||R[r]||²
with small ||R[r]||), not by a threshold that could be moved. The honest
calibration statement for the final paper is the Hits profile itself, with
the head-self rate beside H@1: "the model places the truth first in 0.35%
of queries, in the top 10 in 23.8%, and beyond rank 100 in 66.5%".
No reliability diagram exists in the project and none is constructed here
beyond the rank bands above, because there are no predicted probabilities
to bin. A future run that wants a calibration analysis should save the
in-batch softmax probabilities (or a temperature-scaled variant) and report
a reliability diagram on them — see §19.

## 16. Test-selection effect — quantified

### 16.1 What happened

The original notebook (cell 31) selects the best model by **test MRR**
(`best = max(RESULTS, key=lambda r: r["test_mrr"])`) — the winner is
chosen by test, in code, explicitly — and every downstream analysis (CV
best-model choice, overfit verdict, QA, per-relation breakdown, demo) uses
that test-selected model. The corrected notebook selects by validation MRR
(TransE, val MRR 0.0768), with the same winner and the same numbers
(Phase 3, C-01). The report still says "TransE is the best model by test
MRR" (§4.1; §21, O-9) and "best model by test MRR (0.0741, Hits@10
0.2383)" in the abstract's neighbourhood. Phase 5+6 check 1 is a PASS for
the corrected notebook and a FAIL for the original; the 90% gate is also
evaluated on test (§17).

### 16.2 What the test-selection cost, in headline points

Paired bootstrap, 10,000 resamples, seed 42, on the 2,560 test queries,
all three refit models, computed in this phase from the stored ranks:

| Quantity | Value |
|---|---|
| Headline under test-selection (TransE, test MRR) | 0.0741 |
| Headline under val-selection (TransE, val MRR 0.0768 — best of five) | 0.0741 (same winner) |
| Headline under CV-selection (TransE, CV 0.0596 — best of five) | 0.0741 (same winner) |
| **Cost of the wrong selection rule, as measured** | **0.0000 points** |
| Bootstrap resamples where some *other* model beats TransE on test MRR | **0.0%** (0 of 10,000; TransE argmax in 10,000/10,000) |
| Winner's-curse bound, test MRR (mean over resamples of max-other − TransE) | **0.0000 points** (TransE wins by a margin in every resample); positive part **0.0000** |

Reading: the procedure is wrong and the outcome, this time, is barely
affected **on the metric that was used to select** — because TransE leads
the runner-up by 0.0572 MRR points, ~20× its bootstrap SE, TransE is the
argmax in all 10,000 resamples, so picking the max of the models overfits
the test set by exactly nothing measurable, and the val-selection headline
differs from the test-selection headline by 0.0000 points. Both facts must
be stated together: a 0.0000-point bound does not excuse test-based
selection, it only bounds its damage here. **But the bound is
metric-specific, and on the metric a deployment would need — Hits@1 — the
selection is inverted:** DistMult (0.0102) and ComplEx (0.0109) both beat
TransE (0.0035) at rank 1, so had the winner been selected by H@1 the
winner would have been ComplEx, not TransE. The reported bootstrap
interval for test MRR [0.0685, 0.0799] is therefore optimistic by at most
~0.00 points on MRR — negligible against the interval's own width, and
negligible against the 0.0095-point split sensitivity (§13) and the
proximity decomposition (§2.3), which are the uncertainties that actually
matter for this headline. What the bound does *not* cover: the selection
among the models is only one use of the test set — the 90% gate, the
demo's test rows, the per-relation breakdown, and this audit's own ablation
comparisons (including §2.3) also look at test, and each such look spends a
little more of the holdout.

### 16.3 What the flaw costs the paper

The paper *can* present 0.0741 as an approximately unbiased estimate of
the selected model's test MRR — the winner's-curse bound is 0.0000 points
and the val−test gap is small (0.0027). What it cannot present is (a)
"TransE is the best model" as an established result (on Hits@1 it is the
worst KGE model; on a second split it scores 0.0646); or (b) the 0.0741 as
the product of a clean selection procedure (in the original notebook it is
the max of six models on the same set it is reported on — the corrected
notebook fixes this, and the report must say so); or (c) the test set as
unspent (the gate, the demo, the breakdown and this audit all look at it).
The fix is the design in §19, which the corrected notebook already
implements for selection.

## 17. The 90% gate — is "not honestly reachable" the right conclusion?

Short answer: **as a statement about these six models as configured, yes —
and it is established with confidence intervals, not just a point estimate.
As a statement about the dataset, no — it is unproven and probably false
in the unscoped form.** Both sides, with the evidence:

**For "not honestly reachable" (the scoped claim):**

- Best test MRR 0.0741; best exact-bootstrap 95% upper bound **0.0799** —
  still 0.82 below 0.90. Best val MRR 0.0768; best CV mean 0.0596 (same-epoch
  0.0577); best seed-42-refit test MRR across all ablation arms 0.0776
  (TransE seed 7); best second-split test MRR 0.0646. No model reaches 0.90
  on test, validation or CV, at any dimension (32/64/128 → 0.0735/0.0741/
  0.0771), seed (range 0.0034) or epoch budget tried (ComplEx plateaus at
  120 epochs, best epoch 100, test 0.0189).
- The gap is 0.83 MRR points — ~290 bootstrap SEs (0.0029) and ~240
  training-seed sds (0.0018). No knob tried moves any model by more than
  0.004. To reach 0.90, at least 80% of queries would need rank 1 (with all
  others at rank 2) and Hits@10 would need to be ≥ 0.889 (vs 0.2383 now) —
  and the model's rank-1 slot is occupied by the query entity 98% of the
  time (§2.4). The gate fails by an order of magnitude, not a margin.
- The structural facts point the same way: 383/611 relations have ≤ 5
  training triples; 68.75% of test triples touch a train-degree-≤2 entity;
  23.2% have an endpoint never seen in training; the train graph is 653
  components. There is little learnable structure for these models to find.

**Against (the unscoped claim — an artefact of the untuned NumPy setup is possible):**

- **No hyperparameter tuning was performed for any model** (M2): dim 64, LR
  0.005 (GNN 0.05), batch 1,024, in-batch negatives, Adam defaults are all
  fixed a priori. The literature warns directly against ceiling claims from
  untuned comparisons: Kadlec et al. 2017 (Phase 4, source 21) — a tuned
  DistMult beats 27 of 29 published models; Ali et al. 2021 (source 23) —
  configuration alone moves models to state-of-the-art on standard
  benchmarks, after 24,804 GPU-hours. This project ran one configuration
  per model with no search, in hand-written NumPy, with no torch/PyKEEN
  implementation and no ConvE/TuckER arm.
- **No text-augmented model was tried.** The report's own §5 argues this is
  the most promising direction, and TF-IDF's win shows the text carries
  signal the structure does not: the gold description names the answer in
  157/200 QA questions, and 46/55 of TF-IDF's acc@5-correct answers are
  named in a retrieved description. A model that used description text as
  features would have more to learn from than the graph alone. (Blocked in
  part on the dataset side: the chunk file holds no text — P2-1 — but edge
  descriptions exist, and TF-IDF already uses them.)
- **The one hard structural bound does not rule out 0.90.** The 64
  unseen-relation triples cap MRR at ~0.95, not below 0.90 (§5.2) — and
  TransE already scores 0.0919 on them via proximity. Nothing in the data
  rules out a 0.90 in principle; the data only rule it out for these six
  configurations.
- **The negative-sampling and loss regimes are untested alternatives.**
  Negatives are in-batch only; the loss is cross-entropy over the in-batch
  diagonal, not a margin ranking loss; there is no uniform-negative or
  hard-negative arm and no margin hyperparameter anywhere in the code
  (Phase 5+6 §5.6). Whether a different negative regime would reorder the
  models is untested.

**Verdict:** the report's sentence must be scoped, in every place it
appears (Abstract, §4.1, §5, §6, §7): "the 0.90 target is not honestly
reachable **on this dataset with these six models as configured** (best
test MRR 0.0741, bootstrap 95% upper bound 0.0799; no hyperparameter search
was run and no tuned or text-augmented model was tried, so the ceiling for
the dataset itself is unmeasured)". The unscoped "not honestly reachable on
this dataset" (Phase 4 banned claim) must not survive into the final paper.
The tuned-PyKEEN arm (Phase 4 open item 3) is the experiment that would
decide how much of the gap is setup artefact and how much is data — see §19.

## 18. Generalisation — what is and is not established

- **Established:** the ranking (TransE > ComplEx ≈ DistMult > GNN >
  RotatE) is stable across the val/test/CV selection rules, across 3
  training seeds, across dims 32–128, across the same-epoch CV, and across
  a second split (0.0646, still 3.4× the runners-up's level on the
  published split). The TransE-vs-runners-up gap is ~20 bootstrap SEs.
  The *ordering* generalises within this dataset.
- **Established (negative):** the absolute level does not generalise even
  within this dataset: a second split moves TransE test MRR by −0.0095
  (0.0741 → 0.0646), three times the bootstrap SE. The headline's sampling
  CI [0.0685, 0.0799] understates its split uncertainty. Any sentence that
  quotes 0.0741 without the second-split number overstates its precision.
- **Not established:** generalisation beyond this dataset (no second KG, no
  Rel-13, no other release — §7); generalisation to unseen relations
  (beyond the accidental 64 triples, which TransE scores 0.0919 on via
  proximity — §5.2); generalisation to unseen entities (23.2% of test
  triples have an endpoint never seen in training, and no held-out-entity
  split was run); generalisation of the QA result beyond the well-connected
  76.8% of test triples the questions cover.
- **The CV is not an independent confirmation** (M3, check 5 PARTIAL): its
  fold validation sets are drawn from all 12,914 cleaned triples and
  therefore overlap the main test set, so the CV validates the *procedure*
  (TransE at fixed settings generalises roughly as CV predicts: CV 0.0596
  vs test 0.0741, consistent with ~8,600 vs 10,344 training triples), not
  the *selection* and not the test numbers. The same-epoch CV (§13) closes
  the epoch half of M3; the overlap half can only be closed by the §19
  design (a validation set carved out of train, never touching test).
- **What would establish generalisation:** repeated splits (≥ 3 split seeds
  with CIs on the split-to-split spread), a held-out-relation split and a
  held-out-entity split by design (not by accident), and an external KG
  (blocked: Rel-13 gated + licence). None exists. The final paper must
  state the generalisation scope as "this dataset, this split, these six
  fixed configurations" and carry the second-split number (0.0646) beside
  the headline.

## 19. Validation design (NOT executed — design only)

A design that would fix the test-based selection wording (O-9, already
fixed in the corrected notebook — the design below is for the *next* run),
the single-split headline, the unmeasured tuned ceiling, the unmeasured
text signal, the unmeasured relation signal, the missing per-question QA
outcomes, and the missing calibration together:

Freeze the current split (seed 42, 10,344/1,290/1,280) as the *locked*
test set and carve the selection split out of train — fit on a random 80%
of train pairs, selection on the remaining 20% (~2,000 triples, large
enough for per-group selection) — then run: (a) a **tuned PyKEEN arm**
(TransE/DistMult/ComplEx/RotatE/ConvE, torch, validation-based
hyperparameter search over dim, LR, negatives, loss — the Phase 4 open
item 3 that decides how much of the 0.90 gap is setup artefact); (b) a
**text-augmented arm** (description text as features — the report's own §5
direction; TF-IDF already shows the text carries answer signal); (c) a
**relation-ablation arm** (the §2.3 controls as a designed experiment:
proximity-only and shuffled-relation baselines reported beside every model,
so no future headline can mistake proximity for relation learning); (d) a
**repeated-split arm** (3 split seeds, TransE refit on each, reporting the
split-to-split spread with CIs — the §13 finding must be re-won with
≥ 3 splits, not 2); (e) a **held-out-relation arm** (a designed split
holding out whole relations, not the accidental 64 triples) and a
**held-out-entity arm** (entities unseen in training by design, scored
separately); (f) a **QA arm that saves per-question outcomes** for both
methods (so the paired McNemar test in §4.2 is available without a
reconstruction refit) and reports first-hop success (middle in top 5) as a
co-primary metric beside acc@1/acc@5; (g) a **calibration arm** (save the
in-batch softmax probabilities and the per-query ranks; report the Hits
profile and a reliability diagram, and the head-self rate as a standard
diagnostic for TransE-family models on symmetric graphs); then refit the
selected model on fit + selection and evaluate *once* on the locked test
set, reporting MRR (primary) and H@1/H@10 (co-primary) with bootstrap CIs,
the per-group and per-relation tables with CIs, the Condition vs
non-Condition split, the second-split number, and the 90% gate evaluated
on the selection set rather than the test set — and what this design does
not fix is the single-dataset scope itself (needs a second KG, blocked on
Rel-13 gating + licence), the absence of source text (needs a dataset
release that ships the text), and the QA task's narrowness (needs real
telecom questions, not keyword triples).

## 20. Open items (Phases 9+10; D68-* are new, others carried)

| # | Item | Owner phase |
|---|---|---|
| D68-1 | **Major — relation labels carry ~0.002 MRR over proximity; shuffled relation scores the same as the true one.** Report the proximity and shuffled-relation controls beside every model; do not claim the model learned relation semantics. | Phase 12 / 22 |
| D68-2 | **Major — "unlearnable by construction" is false for TransE (0.0919 on unseen-relation triples).** Rewrite §3.1/§6 with the per-model numbers (TransE 0.0919, DistMult 0.0015, ComplEx 0.0009) and the proximity explanation. | Phase 12 / 22 |
| D68-3 | **Major — head-self top-1 in 98% of test queries, both directions.** Replace the demo anecdote with the measured rates; state H@1 0.0035 with the head-self rate in the same sentence. | Phase 12 / 22 |
| D68-4 | **Major — "best model" unqualified (M1 carried, sharpened).** Qualify as best on MRR/Hits@10 among the six fixed configurations; state the H@1 inversion and the frequent/Condition H@1 = 0.0000 beside the headline. | Phase 12 / 22 |
| D68-5 | **Major — QA win is now paired-established (McNemar p = 0.04 at acc@5) but is a description-matching artefact; the KG method fails at the first hop (23.5%).** Headline the acc@1 gap, report acc@5 with the p-value and the 157/200 description advantage, and report first-hop success as a co-primary metric. | Phase 12 / 22 |
| D68-6 | **Major — headline is split-sensitive (second split 0.0646, Δ −0.0095); CV overlaps test (M3 carried, sharpened).** Carry the second-split number beside the headline; describe the CV as a procedure check, not an independent confirmation. | Phase 12 / 22 |
| D68-7 | **Major — 90% gate unscoped (Phase 4 narrowing, carried).** Scope to "with these six models as configured" everywhere; the tuned-PyKEEN arm (§19) is the experiment that decides the dataset ceiling. | Phase 12 / 22 |
| D68-8 | **Major — no hyperparameter tuning for any model (M2 carried).** Disclose as a limitation; "best" means best of the six fixed configurations only. | Phase 12 / 22 |
| D68-9 | **Major — marker-node "inflation" framing overstates (Phase 4 narrowing, carried).** Say "demonstrated for the popularity baseline; embedding models were not run on the full graph". | Phase 12 / 22 |
| D68-10 | Minor — rare>mid finding not established (diff +0.012, CI includes 0) and its offered explanation contradicted (r = 0.008; seen-rare below mid). Drop the interpretation; report the decomposition. | Phase 12 / 22 |
| D68-11 | Minor — staged numbers still in report (popularity 0.0320/0.2492, TF-IDF 0.28, description counts 342/139/19). Replace with corrected 0.0339/0.2481, 0.275, 344/137/19. | Phase 12 / 22 |
| D68-12 | Minor — "best model by test MRR" wording (C-01). Corrected notebook selects by val MRR; winner's curse 0.0000 — fix the wording, keep the winner. | Phase 12 / 22 |
| D68-13 | Minor — CV "±" is the sample std (ddof=1), convention unstated (m8); CV/test overlap undisclosed (M3 detail). State both. | Phase 12 / 22 |
| D68-14 | Minor — overfit verdict rests on an arbitrary 0.15 rule and a train subsample the model trained on (m4). Keep the verdict, label the rule as the author's. | Phase 12 / 22 |
| D68-15 | Minor — demo n=3 presented without the full-test head-self measurement (§2.4). Label it illustrative; quote the 98% rate. | Phase 12 / 22 |
| D68-16 | Minor — GNN LR-0.05 prototype claim unverifiable (C-06); loss-per-triple mislabelled (C-04). Attribute the prototype to the build log or drop it; fix the label. | Phase 12 / 22 |
| D68-17 | Minor — Rel-13 401 not re-verified live; mirror "identical files" not byte-verified; "105 downloads" unverifiable (P2-3, P2-11). Soften to "could not be downloaded in this work" / drop the download count. | Phase 12 / 22 |
| D68-18 | Minor — QA coverage 76.8% and Condition dominance not stated (P2-6 carried). State both in the QA section. | Phase 12 / 22 |
| D68-19 | Minor — relation-label noise (Condition/condition, 44 comma-relations) not mentioned (P2-7 carried). Mention in the data description; "611 relations" overstates distinct semantic relations. | Phase 12 / 22 |
| D68-20 | Info — report discloses the TF-IDF information advantage, the CV epoch asymmetry, and labels both mechanism interpretations as interpretations (positive findings). Keep all three disclosures. | Phase 22 |
| D68-21 | Info — leakage-free split design is correct and necessary (100% symmetric graph); refits reproduce exactly (positive findings). Keep the design; cite it as the methodological contribution. | Phase 22 |
| D68-22 | Info — 297/1,280 test triples (23.2%) have an endpoint entity never seen in training. Record as a structural bound on learnability. | Phase 12 |
| D68-23 | Info — DistMult/ComplEx rank distributions are indistinguishable from random (median rank ~2,300–2,450 vs random 2,489). Carry as the runners-up characterisation. | Phase 12 |
| OI-24 | Carried: Kaggle Code-tab live check (Phase 4 open item 1 — highest priority; decides whether "first benchmark on this dataset" survives); Rel-13 401 live re-verification (Phase 4 open item 2); tuned PyKEEN arm (Phase 4 open item 3); text-augmented model arm (Phase 4 open item 4); add a reference list (Phase 4 open item 8); per-degree MRR table (new, §14.2). | Phase 12 / 22 |

## 21. Overreaching sentences in report.md — quoted verbatim with section numbers

Method: every sentence below was read in the on-disk
`kaggle-original/68-3gpp-telecom-kg/report.md` and is quoted exactly; the
"why it overreaches" column cites the phase record that disproves or
qualifies it. **20 sentences.**

**Positive findings first:** the report never claims a new model, never
claims state-of-the-art, never compares 0.0741 with FB15k-237 numbers, and
never gives deployment advice — the Phase 4 banned claims on those points
are absent from the body. The three failed dataset claims are verified
findings (Phase 2). The TF-IDF information advantage, the CV epoch
asymmetry, and the interpretation-labelling of both mechanism explanations
are disclosed honestly in the body. The overreach is concentrated in the
provenance sentence in §1, the "unlearnable" claim in §3.1/§6, the staged
numbers in §4.1/§4.4/§5, the unscoped 90% claim, and the "first verified
benchmark" sentence in §7.

| # | report.md location | Verbatim sentence | Why it overreaches | Corrected wording |
|---|---|---|---|---|
| O-1 | §1 Introduction | "The graph is extracted from Release 19 specifications by a language-model pipeline, and each triple carries provenance back to a source text chunk." | "Provenance back to a source text chunk" is false as stated (P2-4): provenance is id-level only, the chunks file holds no text on any of its 896,453 rows, 114 node chunk refs point at absent ids, and 172 nodes have no provenance at all. A chunk id is not a source text chunk. | "The graph is extracted from Release 19 specifications by a language-model pipeline (as stated by the dataset publisher; no construction paper exists), and each triple carries an id-level provenance link to a chunk id — but the chunk file holds no text, so no triple can be checked against source wording." |
| O-2 | §2.3 Sibling graph | "Its graph file is gated: the download returns HTTP 401 without authorisation, so its contents could not be inspected." | The 401 was not re-verified live in Phase 2 or Phase 4 (P2-3): no live browser was available and the Rel-13 page did not surface in search. On-disk state is consistent (README + LICENSE only, no .graphml), but the 401 itself rests on the build log's word. | "Its graph file could not be downloaded in this work (the build log records HTTP 401 without authorisation; the 401 was not re-verified live), so its contents could not be inspected." |
| O-3 | §2.3 Sibling graph | "The repository `otellm/telecom-kg-rel19` is the same Release 19 dataset mirrored (identical files, `kg/` instead of `tkg/`)." | "Identical files" was not byte-verified (Phase 2, §4): only the live tree page's matching 303 MB total and file layout were checked; no download was made. | "The repository `otellm/telecom-kg-rel19` appears to be the same Release 19 dataset mirrored (same 303 MB total and file layout on its live tree page, `kg/` instead of `tkg/`); file-level identity was not byte-verified." |
| O-4 | §2.4 What the files contain | "The page claims 105 downloads and a 303 MB size; the actual download measured 303 MB." | "105 downloads" is unverifiable (P2-11): it does not appear in the fetched live page text and cannot be verified from disk. Immaterial, but do not cite it as verified. | "The dataset page lists a 303 MB size; the actual download measured 303 MB." |
| O-5 | §2.6 Extraction quality audit | "Every entry has an empty entity_type, an empty description and empty chunk_ids (6,044 of 6,044 in each case); only source_files is populated, with local author-machine paths such as /Users/linabarrieh/Downloads/TKG/Rel-19/32_series/32156-j20/kv_store_full_entities.json." | "Only source_files is populated" is imprecise (P2-9): `entity_id` (equal to the key, 6,044 distinct) and `release` (Rel-19 on all) are also populated — neither carries entity information, but the sentence as written is false. | "Every entry has an empty entity_type, an empty description and empty chunk_ids (6,044 of 6,044 in each case); of the remaining fields, only source_files carries information, with local author-machine paths such as /Users/linabarrieh/Downloads/TKG/Rel-19/32_series/32156-j20/kv_store_full_entities.json (entity_id merely repeats the key, and release is Rel-19 on all entries)." |
| O-6 | §2.6 Extraction quality audit | "In a separate 500-edge sample, the edge description mentions both the head and the tail entity in 342 cases (68.4%), exactly one of them in 139 cases (27.8%) and neither in 19 cases (3.8%)." | Staged values (Phase 3, C-03): the corrected notebook (relation-matched description lookup) gives 344 / 137 / 19. | "In a separate 500-edge sample, the edge description mentions both the head and the tail entity in 344 cases (68.8%), exactly one of them in 137 cases (27.4%) and neither in 19 cases (3.8%)." |
| O-7 | §2.7 Cleaning | "The data were 100% ready for training at this point, with all noise counts reported above and no training run yet." | "100% ready" overstates: the relation-label noise (Condition/condition split, 44 comma-relations — P2-7) is not reported anywhere in the paper, and the QA coverage limit (76.8% — P2-6) is unstated. The cleaning is deterministic and exact; the readiness claim is not. | "The cleaned graph (12,914 triples, 4,977 nodes, 611 relations) was then used for training, with the noise counts reported above; two limitations are recorded here: the relation labels carry case variants and comma-joined lists (Section 2.6), and the QA set covers only 76.8% of test triples (Section 3.4)." |
| O-8 | §3.1 Task and split | "Training relations present number 544 of 611; 64 test triples have a relation never seen in training and are unlearnable by construction." | "Unlearnable by construction" is false for TransE (new in this phase, §5.2): TransE scores 0.0919 on those 64 triples, above its overall 0.0741, with H@1 0.0391 — via entity proximity, not relation learning. DistMult (0.0015) and ComplEx (0.0009) do score ~random on them. | "Training relations present number 544 of 611; 64 test triples have a relation never seen in training, so no model can learn their relation semantics; DistMult and ComplEx score ~random on them (0.0015/0.0009), while TransE scores 0.0919 on them via entity proximity — which shows the benchmark's signal is proximity, not relation learning." |
| O-9 | §4.1 Link prediction | "TransE is the best model by test MRR (0.0741, Hits@10 0.2383)." | Two faults: the selection was made on test MRR (Phase 3, C-01 — fixed in the corrected notebook, which selects by validation MRR 0.0768 with the same winner); and "best model" is unqualified (M1: TransE is the worst KGE model at Hits@1, 0.0035 vs 0.0102/0.0109, and never ranks first on frequent relations or Condition). | "TransE is the best model by validation MRR (0.0768; test MRR 0.0741, Hits@10 0.2383) among the six fixed configurations tried — best on MRR and Hits@10, but the worst of the three KGE models at Hits@1 (0.0035)." |
| O-10 | §4.1 Link prediction | "The popularity baseline on the cleaned graph scores test MRR 0.0320 and Hits@10 0.0648." | Staged value (Phase 3, C-02): the corrected notebook (stable tie-break) gives 0.0339 / 0.0641. The conclusion (only TransE beats it on MRR) survives. | "The popularity baseline on the cleaned graph scores test MRR 0.0339 and Hits@10 0.0641." |
| O-11 | §4.1 Link prediction | "The same baseline on the unfiltered full graph scores test MRR 0.2492 and Hits@10 0.2706." | Staged value (Phase 3, C-02): the corrected notebook gives 0.2481 / 0.2714. The full-graph number answers a different (trivial) task — 52% of its test triples end at REF or DEF — and must not be compared with the cleaned number as if one were inflated and the other true (§3.2). | "The same baseline on the unfiltered full graph scores test MRR 0.2481 and Hits@10 0.2714 — on a different test set, 52% of whose triples end at REF or DEF, so the two numbers describe different tasks." |
| O-12 | §4.1 Link prediction | "The best honest model is kept, and the 0.90 target is reported as not honestly reachable on this dataset." | "Not honestly reachable on this dataset" is unscoped (Phase 4 narrowing; §17): it holds for these six models as configured (best bootstrap upper bound 0.0799), but no hyperparameter search, tuned implementation or text-augmented model was tried, and the one hard structural bound (unseen relations) caps MRR at ~0.95, not below 0.90. | "The best honest model is kept, and the 0.90 target is reported as not honestly reachable on this dataset with these six models as configured (best test MRR 0.0741, bootstrap 95% upper bound 0.0799); no tuned or text-augmented model was tried, so the ceiling for the dataset itself is unmeasured." |
| O-13 | §4.1 Link prediction | "TransE's training loss per triple barely moves, from 10.33 at epoch 10 to 10.20 at epoch 40, yet it generalises best." | Mislabelled (Phase 3, C-04): the printed value is the sum of the two directional per-triple losses (tail + head), not a single per-triple loss. The values are correct as printed; the label is wrong. | "TransE's training loss per triple, tail plus head directions summed, barely moves, from 10.33 at epoch 10 to 10.20 at epoch 40, yet it generalises best." |
| O-14 | §4.2 Cross-validation | "The cross-validation ranking matches the held-out test ranking exactly, and the fold-to-fold variation is small (standard deviations 0.0003 to 0.0011), so the ranking is stable, not a single-split artefact." | "Not a single-split artefact" is not established by this CV (M3): the fold validation sets are drawn from all cleaned triples and overlap the main test set, so the CV is a procedure check, not an independent confirmation — and this phase's second split moves TransE test MRR by −0.0095 (§13). The fold-to-fold variation is small because the folds share most of their data with each other and with test. | "The cross-validation ranking matches the held-out test ranking exactly, and the fold-to-fold variation is small (standard deviations 0.0003 to 0.0011) — but the fold validation sets overlap the main test set, so the CV is a procedure check, not an independent confirmation; a second split scores TransE at 0.0646 against 0.0741 on the published split." |
| O-15 | §4.4 Two-hop QA | "The retrieval baseline wins on both accuracy@1 (0.11 against 0.00) and accuracy@5 (0.28 against 0.20)." | Staged acc@5 (Phase 3, C-03): the corrected notebook gives 0.275 (55/200). The conclusion now rests on a paired test (McNemar exact p = 0.04 at acc@5, p ≈ 4.8×10⁻⁷ at acc@1 — new in this phase), and the win is driven by the description advantage (gold description names the answer in 157/200 questions). | "The retrieval baseline wins on both accuracy@1 (0.11 against 0.00, McNemar exact p ≈ 4.8×10⁻⁷) and accuracy@5 (0.275 against 0.20, McNemar exact p = 0.04) — a win driven by the description advantage: the gold second-hop description names the answer in 157/200 questions." |
| O-16 | §4.5 Per-relation-group breakdown | "A likely reason is that rare relations have very few distinct candidate tails, so ranking among them is easier, but that explanation was not separately tested and is offered as an interpretation, not a measured fact." | The report labels it interpretation (honest) — but this phase tested it, and it fails (§5.1): the rare>mid gap (+0.012) has bootstrap 95% CI [−0.0113, 0.0373] (not established); seen-rare relations score *below* mid (0.0512 vs 0.0592); and the correlation between log distinct training tails and TransE MRR across relations is r = 0.008. The gap is entirely the unseen-relation subset. | "The rare group (0.0712) scores above the mid group (0.0592), but the gap is not statistically established (bootstrap 95% CI [−0.0113, 0.0373]) and is entirely driven by the unseen-relation triples (0.0919); seen-rare relations score 0.0512, below mid. The candidate-tail explanation is not supported (r = 0.008) and is dropped." |
| O-17 | §4.6 Final prediction demo | "That is a visible TransE artefact on this fully symmetric graph: for the candidate tail equal to the head, the TransE score is minus the squared norm of the relation embedding, and if that norm is small relative to the distances to other candidates, the head itself ranks first. This mechanism is offered as an interpretation of the observed pattern, not as a separately measured fact." | The mechanism is now a measured fact, and the demo understates its scope (§2.4): the head is the top-1 prediction in 98.0% of tail queries and the tail in 97.9% of head queries (median rank of the self-entity 1, both directions). It is not a demo curiosity — it is the model's dominant behaviour, and the reason Hits@1 is 0.0035. | "That is a measured TransE artefact on this fully symmetric graph: for the candidate tail equal to the head, the TransE score is minus the squared norm of the relation embedding, and the head itself ranks first in 98.0% of test tail queries (97.9% in the head direction) — which is why test Hits@1 is 0.0035." |
| O-18 | §5 Discussion | "Any future work on this graph that does not remove those edges will report inflated numbers." | Extrapolation, not measurement (Phase 4 narrowing; §3.2): demonstrated for the popularity baseline only (0.2481 full-graph vs 0.0339 cleaned); no embedding model was ever run on the full graph, so the inflation for learned models is plausible but unmeasured. | "Any future work on this graph that does not remove those edges will report inflated numbers for a popularity-style baseline (0.2481 on the full graph against 0.0339 cleaned); embedding models were not run on the full graph, so the inflation for them is plausible but unmeasured." |
| O-19 | §5 Discussion | "What would be needed to reach 0.90? Nothing in this benchmark suggests a different embedding model would close a gap from 0.0741 to 0.90." | Unscoped, and no tuned model was tried (§17): no hyperparameter search, no torch/PyKEEN implementation, no ConvE/TuckER, no text-augmented model — while the literature shows tuning alone moves models to state-of-the-art on standard benchmarks (Kadlec et al. 2017; Ali et al. 2021). | "What would be needed to reach 0.90? Nothing in this benchmark — six fixed, untuned configurations — suggests a different embedding model as configured here would close a gap from 0.0741 to 0.90; whether a tuned or text-augmented model could is unmeasured." |
| O-20 | §7 Conclusion | "This paper delivers the first verified link-prediction and two-hop QA benchmark on the 3GPP Release 19 telecom knowledge graph, on a leakage-free split, with three-fold cross-validation and a measured extraction audit." | "First verified" needs its three qualifications attached (Phase 4, §3.1): "verified" means audit-verified (Phases 2–3 reproduced every number from disk), not peer-reviewed and not externally replicated; "first" is verified by search only, with the Kaggle Code-tab check still pending; and the "first" window is ~10 months of first-mover time, with KG-RAG, SPECTRA and SEM-RAG already doing closely related graph-over-3GPP work. | "This paper delivers the first link-prediction and two-hop QA benchmark on the 3GPP Release 19 telecom knowledge graph as far as search can establish (audit-verified, not peer-reviewed; the Kaggle Code-tab check is pending), on a leakage-free split, with three-fold cross-validation and a measured extraction audit." |

## 22. Issue list (Phases 9+10)

### Critical (0)

None. No reported headline number is wrong (the test MRR/H@10 values
reproduce exactly from the stored ranks); no result is fabricated; the
test-based model selection of the original notebook is already fixed by the
Phase 3 corrected notebook; the new findings in this phase (proximity,
head-self, unseen-relation, split sensitivity) qualify the paper's
interpretation, they do not falsify its numbers.

### Major (9)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| D68-1 | **Relation labels carry ~0.002 MRR over entity proximity; a shuffled relation scores the same as the true one.** Proximity-only 0.0721 vs true 0.0741; shuffled mean 0.0754; paired diffs +0.0021 [0.0008, 0.0035] and −0.0013 [−0.0030, 0.0006]. The benchmark measures entity proximity, not relation learning. | §2.3, §13, §14 | Report the proximity and shuffled-relation controls beside every model; do not claim the model learned relation semantics. |
| D68-2 | **"Unlearnable by construction" is false for TransE.** Unseen-relation triples: TransE 0.0919 [0.0577, 0.1311], H@1 0.0391, vs DistMult 0.0015 / ComplEx 0.0009 (~random). Proximity (0.0734) explains it. Stated in §3.1 and §6. | §5.2, §21 O-8 | Rewrite with per-model numbers and the proximity explanation. |
| D68-3 | **Head-self top-1 in 98% of test queries, both directions.** Tail top-1 = head 1,254/1,280; head top-1 = tail 1,253/1,280; median rank of self-entity 1. Explains H@1 0.0035; demo 0/3 understates it. | §2.4, §6, §21 O-17 | Replace the demo anecdote with the measured rates; state H@1 with the head-self rate in the same sentence. |
| D68-4 | **"Best model" unqualified (M1 carried, sharpened).** TransE worst KGE at H@1 (0.0035 vs 0.0102/0.0109); frequent-group H@1 0.0000 (0/1,664); Condition H@1 0.0000 (0/1,116). | §2.4, §5.1, §8, §21 O-9 | Qualify as best on MRR/Hits@10 among the six fixed configurations; state the H@1 inversion beside the headline. |
| D68-5 | **QA win is paired-established (McNemar p = 0.04 at acc@5) but is a description-matching artefact; the KG method fails at the first hop.** Gold description names the answer in 157/200; 46/55 TF-IDF acc@5-correct answers named in a retrieved description; true middle in top 5 in 47/200 (23.5%); KG acc@5 0.6596 given first-hop success vs 0.0588 given failure. | §4.2, §21 O-15 | Headline the acc@1 gap; report acc@5 with the p-value, the description advantage and the first-hop rate. |
| D68-6 | **Headline is split-sensitive; CV overlaps test (M3 carried, sharpened).** Second split TransE 0.0646 (Δ −0.0095, ~3 bootstrap SEs); CV folds overlap the main test set, so the CV is a procedure check, not an independent confirmation. | §13, §16, §18, §21 O-14 | Carry the second-split number beside the headline; describe the CV as a procedure check. |
| D68-7 | **90% gate unscoped (Phase 4 narrowing, carried).** "Not honestly reachable on this dataset" holds for the six fixed configurations (upper bound 0.0799) but no tuned model was tried; the structural cap is ~0.95, not below 0.90. | §17, §21 O-12/O-19 | Scope to "with these six models as configured" everywhere; run the tuned-PyKEEN arm (§19). |
| D68-8 | **No hyperparameter tuning for any model (M2 carried).** Dim 64, LR 0.005, batch 1,024, in-batch negatives, Adam defaults all fixed a priori. | Phase 5+6 §5.8; §17 | Disclose as a limitation; "best" means best of the six fixed configurations only. |
| D68-9 | **Marker-node "inflation" framing overstates (Phase 4 narrowing, carried).** Demonstrated for the popularity baseline only; no embedding model was run on the full graph; full-graph vs cleaned compares different test sets. | §3.2, §21 O-11/O-18 | Say "demonstrated for the popularity baseline; embedding-model inflation unmeasured". |

### Minor (10)

| # | Issue | Evidence |
|---|---|---|
| D68-10 | Rare>mid finding not established (diff +0.012, CI [−0.0113, 0.0373]) and its offered explanation contradicted (r = 0.008; seen-rare 0.0512 < mid 0.0592; gap entirely unseen triples). | §5.1, §21 O-16 |
| D68-11 | Staged numbers still in report (popularity 0.0320/0.2492, TF-IDF 0.28, description counts 342/139/19). Corrected: 0.0339/0.2481, 0.275, 344/137/19. | §21 O-6/O-10/O-11/O-15 |
| D68-12 | "Best model by test MRR" wording (C-01). Corrected notebook selects by val MRR; winner's curse 0.0000 — fix the wording, keep the winner. | §16, §21 O-9 |
| D68-13 | CV "±" is the sample std (ddof=1), convention unstated (m8); CV/test overlap undisclosed (M3 detail). | §9, §21 O-14 |
| D68-14 | Overfit verdict rests on an arbitrary 0.15 rule and a train subsample the model trained on (m4); val−test gap (0.0027) is the stronger evidence. | §5.3 |
| D68-15 | Demo n=3 presented without the full-test head-self measurement (98%). | §2.4, §6 |
| D68-16 | GNN LR-0.05 prototype claim unverifiable (C-06); loss-per-triple mislabelled (C-04). | §21 O-13 |
| D68-17 | Rel-13 401 not re-verified live; mirror "identical files" not byte-verified; "105 downloads" unverifiable (P2-3, P2-11). | §21 O-2/O-3/O-4 |
| D68-18 | QA coverage 76.8% and Condition dominance (89/200 second hops) not stated in the report (P2-6 carried). | §4.1 |
| D68-19 | Relation-label noise (Condition/condition split, 44 comma-relations) not mentioned (P2-7 carried); "611 relations" overstates distinct semantic relations. | §3.2, §21 O-7 |

### Info (4)

| # | Issue | Evidence |
|---|---|---|
| D68-20 | Positive: report discloses the TF-IDF information advantage, the CV epoch asymmetry, and labels both mechanism interpretations as interpretations. Keep all three disclosures. | §4.2, §9 |
| D68-21 | Positive: leakage-free split design is correct and necessary (100% symmetric graph); refits reproduce exactly. Keep the design; cite it as the methodological contribution. | §0, §9 |
| D68-22 | 297/1,280 test triples (23.2%) have an endpoint entity never seen in training — a structural bound on learnability, recorded. | §2.5 |
| D68-23 | DistMult/ComplEx rank distributions are indistinguishable from random (median rank ~2,300–2,450 vs random 2,489; 74–75% of queries beyond rank 1,000). | §12.1 |

**Issue count (Phases 9+10 only): 0 critical, 9 major, 10 minor, 4 info — 23 total.**

---

# Evidence index

All files under `~/workspace/master-research-audit/working/68/` (originals untouched; no notebook re-executed; two light refits only):

| File | Contents |
|---|---|
| `phase9_10_domain_robustness.md` (this file) | Phases 9 + 10 report |
| `phase9_10_analysis.py` + `phase9_10_log_a.txt` | Artefact-only recomputation: rank distribution, head-vs-tail, per-relation / train-count bins (verified against cell 38 and `phase5_6_groups_corrected.json`), candidate-tail test, gate arithmetic, bootstrap verification (10k resamples), sensitivity verification from Phase 5+6 JSONs, QA question-text audit, cleaned-graph connectivity / train-degree sparsity |
| `phase9_10_refit_qa.py` + `phase9_10_log_b.txt` | TransE refit (seed 42, verified test MRR 0.0741385, best epoch 20); head-self top-1 rates; proximity (r = 0) and shuffled-relation controls; per-question QA reconstruction (KG 0/40, TF-IDF 22/55 verified) with McNemar tests and first-hop decomposition |
| `phase9_10_followup.py` + `phase9_10_log_c.txt` | Refit repeat: fixed head-query top-1 (chunk carries the true tail); per-query RRs for true/proximity/shuffled (3 permutations) with paired bootstrap CIs; TF-IDF description-only naming check (46/55) |
| `phase9_10_split123.py` + `phase9_10_log_d.txt` | Second split (pair-shuffle seed 123): TransE test MRR 0.0646, proximity 0.0636 |
| `phase9_10_results.json` | All computed numbers (rank distribution, bins, per-relation ≥10 table, candidate-tail test, gate arithmetic, bootstrap verification, sensitivity verification, QA text audit, graph structure, unseen-relation detail, head-self, proximity controls + paired CIs, QA paired/McNemar, split-123) |

**Blockers:** none. **Open items carried forward:** the §19 validation design (tuned PyKEEN arm, text-augmented arm, relation-ablation arm, repeated splits, held-out-relation/entity arms, per-question QA outcomes, calibration arm); the 20 overreaching sentences (§21) for the Phase 12 rewrite; the Kaggle Code-tab live check (Phase 4 open item 1); the Rel-13 401 live re-verification; a per-degree MRR table; a reference list for the final paper.
