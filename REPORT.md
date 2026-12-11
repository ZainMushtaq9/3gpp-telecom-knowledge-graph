# Link Prediction and Two-Hop Question Answering on the 3GPP Release 19 Telecom Knowledge Graph: A First Benchmark and a Measured Negative Result

Status: NOT SUBMITTED. Corrected manuscript prepared for submission to IEEE Access (target venue); fallback Semantic Web Journal. This manuscript has not been submitted anywhere.

## Abstract

On the 3GPP Release 19 telecom knowledge graph published by GSMA (`GSMA/telecom-kg-rel19`; 21,540 nodes / 31,718 edges as published, cleaned to 12,914 triples / 4,977 nodes / 611 relations; licence CC BY-NC 4.0 as resolved), TransE (dim 64, fixed configuration, selected by validation MRR 0.0768) scores test MRR 0.0741 (bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries) and Hits@10 0.2383, Hits@1 0.0035, with cross-validation MRR 0.0596 ± 0.0003 (sample std) and a second split scoring 0.0646, beating the popularity baseline (0.0339) and the runners-up DistMult (0.0170) and ComplEx (0.0181) on MRR — but a relation-free entity-proximity ranking scores 0.0721 and a shuffled relation scores 0.0754, so the relation labels contribute ~0.002 MRR points; the top-1 prediction is the query entity itself in 98% of test queries; the headline is Condition-driven (Condition 0.0888 vs non-Condition 0.0628); and on 200 two-hop questions the KG method scores 0.00/0.20 against TF-IDF's 0.11/0.275 (McNemar p ≈ 4.8×10⁻⁷ at acc@1, p = 0.04 at acc@5) because the first hop recovers the middle entity in only 47/200 questions while the retrieval corpus's descriptions name the answer in 157/200 — so this is a first link-prediction and two-hop QA benchmark on this exact dataset and a measured negative result, not a telecom QA system, not a deployment, and not evidence that any model learned telecom relation semantics.

Six approaches are tried on a leakage-free split grouped by undirected pair: a popularity baseline, TransE, DistMult, ComplEx, RotatE and a CompGCN-style graph neural network, all evaluated with filtered mean reciprocal rank (MRR) and Hits@1/3/10, with three-fold cross-validation. No model reaches the 0.90 test target with these six models as configured; that is reported as an honest negative result, with the causes measured. A tuned PyKEEN arm (TransE, ComplEx, ConvE; 9 configurations, Section 4.7) finds its best configuration at test MRR 0.0766 (TransE, dim 64, lr 0.01, softplus loss) — a gain of +0.0025 over the notebook TransE — and a text-augmented arm that blends TransE with TF-IDF description similarity reaches 0.1544, still far below 0.90. The paper also verifies the dataset's own claims and finds three of them do not hold as stated: the 896,453 "text chunks" contain no text at all, the 6,044-entry entity mapping holds no entity information, and the licence in the README (CC BY-NC 4.0) disagrees with the metadata tag (CC BY 4.0). The planned cross-release comparison against the Rel-13 graph could not be built because that graph is gated and its licence forbids publishing derived results.

## 1. Introduction

Third-generation Partnership Project (3GPP) specifications define the behaviour of mobile networks, but they exist as thousands of pages of prose, tables and clause references. A knowledge graph turns that prose into triples (head entity, relation, tail entity) that a machine can traverse, complete and reason over. This paper works with the 3GPP Release 19 telecom knowledge graph published by GSMA Open Telco and developed by the Khalifa University Research Institute for Digital Future (KU-DF). The graph is extracted from Release 19 specifications by a language-model pipeline (as stated by the dataset publisher; no construction paper exists), and each triple carries an id-level provenance link to a chunk id — but the chunk file holds no text, so no triple can be checked against source wording.

This paper is a benchmark paper reporting a measured negative result — not a telecom question-answering system, not a deployment, not a validation of the extraction, and not evidence that any model learned telecom relation semantics. Two claims are made, and only these two. First, this is a link-prediction benchmark on the Release 19 graph itself: five learned models plus a popularity baseline are trained and compared on a leakage-free split, with three-fold cross-validation. Second, it is a two-hop question-answering benchmark on the same graph, comparing a KG method against a TF-IDF retrieval baseline on the same 200 questions. No claim of being the first model overall is made. The cross-release comparison against the earlier Rel-13 graph was planned but is blocked: the Rel-13 graph file is gated and its licence forbids publishing results derived from it (Section 2.3). The temporal and versioned angle is therefore not pursued, and the reason is stated here rather than hidden.

The headline finding is negative and is reported as such: no model reaches 90% on the held-out test set with these six models as configured, and the best model is far below it. The graph's structure explains why: 611 relations, 420 of them with five or fewer training triples, and a single relation (Condition) carrying 43.7% of the cleaned triples. The value of this paper is the verified benchmark, the measured extraction noise, and the demonstration of how much of the apparent signal in the raw graph is an artefact of two marker nodes. The sharpest result is a control the original benchmark never ran: a relation-free entity-proximity ranking scores test MRR 0.0721 against TransE's 0.0741, and a shuffled relation scores 0.0754, so the relation labels contribute ~0.002 MRR points over pure entity proximity. The benchmark as an evaluation cannot distinguish a model that learned relations from one that learned entity proximity, and the paper states that plainly beside every headline number.

The novelty scope is stated against the closest prior work. KG-RAG (Yuan et al.) builds a telecom KG from 3GPP/O-RAN specifications via LLM extraction and trains a TransE-style link-prediction model to propose missing edges, but it reports no link-prediction metric (MRR/Hits) anywhere, and its KG is not released. SPECTRA (Choi, Lee and Park) explicitly cites `GSMA/telecom-kg-rel19` as establishing the redistribution practice it follows. SEM-RAG (Yang, Bariah, Lu, Zou and Debbah) is the dataset authors' own graph work and does not use `GSMA/telecom-kg-rel19`. "First" in this paper means the first link-prediction and two-hop QA benchmark on this exact dataset as far as search can establish (audit-verified, not peer-reviewed; the Kaggle Code-tab check is pending), with a first-mover window of about 10 months.

## 2. Data

### 2.1 Source

The dataset is Hugging Face `GSMA/telecom-kg-rel19` (https://huggingface.co/datasets/GSMA/telecom-kg-rel19), developed by Khalifa University Research Institute for Digital Future (KU-DF) and published via GSMA Open Telco. The underlying data are 3GPP Release 19 specifications. The dataset was created in 2026. The download is 303 MB: a GraphML knowledge graph (32 MB), a JSONL chunk index (207 MB) and an entity-mapping file (64 MB).

### 2.2 Licence

There is a licence discrepancy in the dataset page. The Hugging Face metadata states CC BY 4.0; the README body, written by the authors, states CC BY-NC 4.0 with attribution required and no commercial use, and states the dataset is derived from publicly available 3GPP specifications. This work treats CC BY-NC 4.0 as the governing licence, because it is the more restrictive, author-stated licence. All use here is research and non-commercial, with attribution. The discrepancy is disclosed so that a reader does not rely on the metadata alone.

### 2.3 Sibling graph and the blocked cross-release diff

The earlier 3GPP knowledge graph `otellm/3gpp_knowledgeGraph` (November 2025, Release 13) reports 12,800 nodes and 9,970 edges in its README, against 21,540 nodes and 31,718 edges for Release 19, so Release 19 is 68% larger in nodes and 218% larger in edges. Its graph file could not be downloaded in this work (the build log records HTTP 401 without authorisation; the 401 was not re-verified live), so its contents could not be inspected. A live fetch of its Hugging Face page on 8 Dec 2026 confirms the gating in another form: the page states that access requires agreeing to share Hugging Face information and logging in to review the conditions before the files can be reached. Its LICENSE is a confidential trial licence restricted to GSMA and its members, non-commercial and non-transferable, and it forbids disclosure or publication of the material and of results derived from it to third parties (clauses 4.4, 9.1, 9.2). The cross-release Rel-13 to Rel-19 diff therefore cannot be built or published from this side, and the temporal and versioned angle of the original plan is dropped. The work that follows uses only the Release 19 graph. The repository `otellm/telecom-kg-rel19` appears to be the same Release 19 dataset mirrored (same 303 MB total and file layout on its live tree page, `kg/` instead of `tkg/`); file-level identity was not byte-verified.

### 2.4 What the files actually contain

The GraphML file loads as a directed MultiDiGraph with 21,540 nodes and 31,718 edge instances, matching the claimed counts exactly. Distinct (head, relation, tail) triples number 23,472; distinct directed (head, tail) pairs 22,536; distinct undirected pairs 11,268. The dataset page lists a 303 MB size; the actual download measured 303 MB.

Node attributes are complete: all nine attributes (created_at, description, entity_id, entity_type, file_path, raw_entity_id, release, source_file, source_id) are present on 21,540 of 21,540 nodes. There are 45 distinct entity types. The largest are Concept 8,894 (41.29%), Terminology 6,766 (31.41%), Technology 2,353 (10.92%), UNKNOWN 1,524 (7.08%) and Signal 616 (2.86%). A further 489 nodes carry SEP-merged types such as Concept<SEP>UNKNOWN (303), Terminology<SEP>UNKNOWN (105) and Technology<SEP>UNKNOWN (51). The remaining types are Document 223, Application 181, Attribute 149, Organization 143, Category 47, Benefit 23 and Challenge 18.

Edge attributes are complete for created_at, description, file_path, keywords, release, source_file, source_id and weight (31,718 of 31,718 each). The conditions field is present on 8,134 edges and the id field on 7,164. No edge has an empty keyword; 26 edges have an empty description. Edge weights are 1.0 on 30,046 edges, 2.0 on 1,534, 3.0 on 98, 4.0 on 32, 5.0 on 4 and 6.0 on 4.

There are 613 distinct relation keywords. The top three, Reference 9,624 (30.34%), Definition 6,966 (21.96%) and Condition 6,492 (20.47%), together account for 23,082 of 31,718 edges (72.77%). The next relations are include 720, use 628, support 604, contain 290, enable 238, provide 234, require 210, apply 196, value 162, involve 152, reference 142, defined in 138, trigger 128, define 108, address 106, send 98 and manage 86. The top 10 relations total 26,006 edges (81.99%). No relation has count 1; 401 relations have counts 2 to 5, 93 have counts 6 to 10, 90 have counts 11 to 50 and 29 have counts above 50. The median relation count is 4, and 479 of 613 relations have counts below 10.

The degree distribution is extreme. 14,740 nodes (68.4%) have degree 0; 0 nodes have degree 1; 5,617 nodes have degree 2 to 9; 1,183 nodes have degree 10 or more. Maximum degree is 9,624, mean degree 2.95 and median degree 0. The top hubs are REF (9,624), DEF (6,966), present document (458), apiRoot (426), Resource URI (364), UE (248), Simple data types (244), HTTP/2 (242), Resource Definition (218) and NEF (172). There are 14,828 weakly connected components: 14,740 components of size 1, 87 of size 2 to 8, and one component of size 6,557. The largest component holds 6,557 nodes and 31,326 edges; 14,983 nodes sit outside it.

The graph is fully symmetric: all 22,536 directed pairs have their reverse present (share 1.0), giving 11,268 undirected pairs with both directions, 0 pairs with one direction only and 0 self-loops. A random split of directed edges would therefore leak, because every test triple's reverse would sit in the training set; the split in Section 3.1 groups by undirected pair for this reason.

Duplicate triples are common: of 31,718 triple instances, 23,472 are distinct, so 8,246 instances (26%) are duplicates. 3,374 triples appear twice, 1,034 appear 3 or more times, and the maximum multiplicity of one triple is 59. Mean triples per directed pair is 1.41. Distinct (head, relation) pairs and distinct (relation, tail) pairs are both 14,644.

There is no temporal signal. Node created_at spans 1,770,153,232 to 1,770,237,121 and edge created_at spans 1,770,153,230 to 1,770,237,108, a 23.3-hour extraction window (2026-02-03 to 2026-02-04), and every node and edge carries release Rel-19. 427 nodes have created_at values containing SEP-merged values. Temporal models therefore do not apply.

![Entity type distribution](figures/fig01_entity_types.png)

Figure 1. Entity type distribution over all 21,540 published nodes. 300 dpi.

![Relation distribution, log scale](figures/fig02_relations.png)

Figure 2. Relation distribution over all 31,718 published edges, log scale. 300 dpi.

![Degree distribution](figures/fig03_degree_distribution.png)

Figure 3. Degree distribution over all 21,540 published nodes. 300 dpi.

### 2.5 The REF and DEF marker nodes

REF (degree 9,624) and DEF (degree 6,966) are marker nodes, not telecom entities. 16,590 of 31,718 edges (52.3%) touch REF or DEF, and all of those edges carry the relation Reference (9,624) or Definition (6,966). REF has 4,812 in-edges and 4,812 out-edges; DEF has 3,483 in-edges and 3,483 out-edges. Their edges record that an entity has a reference or a definition, not a semantic relation between two entities. They are removed before modelling (Section 2.7); full-graph numbers are reported only as an inflation comparison (Section 4.1).

![Edges touching the REF and DEF marker nodes](figures/fig04_hub_edges.png)

Figure 4. Edges touching the REF and DEF marker nodes, 16,590 of 31,718 published edges (52.3%). 300 dpi.

### 2.6 Extraction quality audit

The graph is extracted by a language-model pipeline, so its noise was measured rather than assumed. Global name-quality counts: 192 nodes have the double-hash marker in their name (for example "IETF RFC 7232 clause 3.3)##"), 111 have a newline in their name, 84 have "<" in their name, 172 have an empty source_id, 270 have a name of length 1 to 2, 43 have a name of length 80 or more, 747 have an entity_id that differs from their raw_entity_id, 594 have SEP in their raw_entity_id and 1,481 have SEP in their source_id. Short names are mostly real abbreviations such as 5G, 3G, AI and UE; long names are usually full clause titles, not errors.

Node descriptions are empty for 7,049 nodes (32.73%). Distinct node descriptions number 14,297 of 21,540, because descriptions are chunk-level text, not entity-level text: the most common description is the empty string (7,049 nodes), followed by "3GPP TR 21.905 [1]" (25 nodes), "TR 21.905 [5]" (9), "TR 21.905 [1]" (9) and "5)##" (6).

Provenance is an id-level link only. Node chunk references total 23,440, of which 23,326 are found in the chunks file (99.51%); 114 are missing, across 25 distinct chunk ids. Edge chunk references total 32,740, of which 32,536 are found (99.38%). Because the chunks file holds no text (Section 2.6, next paragraph), provenance cannot be checked against source wording.

A sampled audit of 40 edges (10 each from Reference, Definition, Condition and other relations, seed 42) and 20 nodes (seed 42) found the following. Reference and Definition edges are structurally consistent marker edges. Condition edges show malformed names in about 3 of 10, for example "MBS session)##", "6.2.6.2.1)##" and "redirect)## (relationship<". Other relations show truncated names in about 1 of 10, for example "Integrity protection of NAS signall". Sampled nodes include the garbage fragment "Data Update using PUT)## (relationship<", the truncated name "Abbreviati", and "Information Element" and "OPLMN" with empty source_id, meaning no provenance at all. Most sampled names are real telecom terms. In a separate 500-edge sample, the edge description mentions both the head and the tail entity in 344 cases (68.8%), exactly one of them in 137 cases (27.4%) and neither in 19 cases (3.8%).

The chunks file has 896,453 rows and 0 bad or empty lines, with fields chunk_id, text, release, series, ts and source_file present on all rows. But text is empty ("") on all 896,453 rows (share 1.0). There are only 11,151 distinct chunk ids, so 885,302 rows are duplicate ids; the same chunk id is reused across many technical specifications and source files. All rows carry release Rel-19. The series distribution is dominated by series 38 (256,298 rows), 33 (148,106), 23 (103,735), 24 (98,112), 28 (62,332), 22 (59,768), 35 (53,811), 29 (41,911) and 26 (37,451), with the remainder in series 32 (13,849), 37 (11,074), 34 (3,863), 31 (3,108), 21 (1,670) and 27 (1,365). The file is therefore a chunk-to-specification index, not 896,453 text chunks, and a text-retrieval baseline over these chunks is impossible as specified.

The entity-mapping file `entities.json` has 6,044 entries, all of whose keys start with "doc-". Every entry has an empty entity_type, an empty description and empty chunk_ids (6,044 of 6,044 in each case); of the remaining fields, only source_files carries information, with local author-machine paths such as /Users/linabarrieh/Downloads/TKG/Rel-19/32_series/32156-j20/kv_store_full_entities.json (entity_id merely repeats the key, and release is Rel-19 on all entries). The file maps 6,044 document ids to file lists, not entities to chunks. It holds no entity names, no types, no descriptions and no chunk links, so the page claim of 6,044 unique entities cannot be reproduced from this file.

Relation labels carry noise that the cleaning does not remove: the vocabulary splits case variants (Condition vs condition) and contains 44 comma-joined lists (for example "activate,require"), so "611 relations" overstates the number of distinct semantic relations. That noise is reported here rather than cleaned, because merging labels would invent identities.

### 2.7 Cleaning

Five cleaning decisions were applied before any training. (1) Remove all edges touching REF or DEF: 16,590 edge instances, because they are marker edges, not semantic relations. (2) Remove duplicate triples, keeping one copy of each (head, relation, tail) triple. (3) Remove isolated nodes, which carry no relation and cannot be scored by a graph model. (4) Keep every remaining relation, including the 420 relations with five or fewer triples, and report tail performance separately. (5) Keep malformed entity names as they are, with no renaming or merging, because renaming would invent identities; their counts are reported in Section 2.6.

The cleaned graph has 12,914 distinct triples, 4,977 nodes with edges, 611 relations and 5,989 undirected pairs. Condition accounts for 5,642 triples (43.69%); 420 of 611 relations have counts of five or fewer. The cleaned graph (12,914 triples, 4,977 nodes, 611 relations) was then used for training, with the noise counts reported above; two limitations are recorded here: the relation labels carry case variants and comma-joined lists (Section 2.6), and the QA set covers only 76.8% of test triples (Section 3.4).

## 3. Methods

### 3.1 Task and split

The headline task is link prediction: given (head, relation, ?) predict the tail, and given (?, relation, tail) predict the head. Because the graph is fully symmetric (Section 2.4), the split groups by undirected pair with seed 42: 80% train, 10% validation, 10% test. Undirected pairs total 5,989 (train 4,793, validation 598, test 598), giving triples train 10,344, validation 1,290 and test 1,280. Pair overlaps are 0 between every pair of splits, test triples whose reverse is in train number 0, and validation triples whose reverse is in train number 0, so the leakage check passed. Training relations present number 544 of 611; 64 test triples have a relation never seen in training, so no model can learn their relation semantics; DistMult and ComplEx score ~random on them (0.0015/0.0009), while TransE scores 0.0919 on them via entity proximity — which shows the benchmark's signal is proximity, not relation learning. The metric is filtered mean reciprocal rank (MRR) and Hits@1/3/10, filtered against all known triples. Each test triple is scored in both directions, so the test set yields 2,560 queries. The 0.90 target in the project brief is a test MRR of 0.90; it is not reached, and Section 4 reports that plainly.

### 3.2 Models

Six approaches are tried. (1) Popularity baseline: the most frequent tail per relation (and most frequent head per relation), computed from the training triples only. (2) TransE. (3) DistMult. (4) ComplEx. (5) RotatE. (6) A CompGCN-style graph neural network: two message-passing layers with mult composition of neighbour and relation embeddings, a DistMult decoder, and exact manual backpropagation. No deep-learning library was installed in the environment for the original six models (no torch, no PyKEEN, no torch_geometric), so all five learned models are implemented in NumPy with Adam and in-batch negatives: each batch of 1,024 positives is scored against the 1,024 tails in the same batch, giving 1,023 negatives per positive at no extra sampling cost. Embedding dimension is 64 and learning rate is 0.005 for the KGE models. The GNN uses learning rate 0.05, not 0.005: as recorded in the project build log, in a prototype at 0.005 its training loss did not move in 20 epochs, while at 0.05 it learned and reached validation MRR 0.0086 at epoch 30 before overfitting. A full per-relation R-GCN is not built: with 611 relations the per-relation weight matrices cannot be trained reliably from 10,344 triples in NumPy. Temporal models do not apply, because every node and edge carries release Rel-19 and the created_at values span a single 23-hour extraction window, so there is no temporal signal inside the graph.

No hyperparameter tuning was performed for any of the six models: embedding dimension 64, learning rate 0.005 (0.05 for the GNN), batch 1,024, in-batch negatives, Adam defaults, and early stopping only were all fixed a priori. "Best" in this paper therefore means best of the six fixed configurations only. A tuned torch/PyKEEN arm is run in Section 4.7, and it is reported as a separate experiment, not as a correction to the six fixed configurations.

Training uses early stopping on validation MRR, checked every 10 epochs with patience 2 checks, restoring the best epoch. Maximum 80 epochs for KGE models, 120 for the GNN.

### 3.3 Cross-validation

Three-fold cross-validation over undirected pairs (seed 7). The best model is cross-validated at 40 epochs per fold; the other models at 20 epochs per fold (reduced-epoch CV, disclosed here). Per-fold scores and mean ± standard deviation are reported, where the standard deviation is the sample standard deviation (ddof=1). Fold sizes are (8,626 train, 4,288 validation), (8,606, 4,308) and (8,596, 4,318) triples. The fold validation sets are drawn from all 12,914 cleaned triples and therefore overlap the main test set, so the CV is a procedure check, not an independent confirmation of the test numbers.

### 3.4 Two-hop question answering

200 two-hop questions are built from test triples (seed 42): the first hop is a test triple (head, relation 1, middle), the second hop is a training triple from the middle entity (middle, relation 2, answer). Examples: "test conditions | cover | Power supply options | require | answer RF parameters", "update | require | Application Server | refer | answer 3GPP TS 23.228", "subscriptionId | include | Resource URI | Condition | answer Table 6.1.3.2.2-1", "5G MBS Session control role | initiate | MC Service server | Condition | answer Media", "local policy | Condition | MCData client | Condition | answer MCData user". The KG method scores the first hop with the best model, takes the top 5 intermediate entities, traverses the training graph along relation 2 and returns the top tail; accuracy@1 counts the best path's answer, accuracy@5 counts the answer appearing among the 5 best paths' answers. The retrieval baseline is TF-IDF over training-triple edge descriptions only, so no test triple text is ever in the retrieval corpus, queried with the head entity name and the two relation keywords; accuracy@1/@5 are computed the same way. The TF-IDF baseline is a lower bound, not a tuned retrieval system: the 896,453-row chunk file carries no text, so a vector-RAG baseline over the chunks is impossible as specified.

The questions are a head-entity name plus two relation keywords, not natural-language questions — this is graph-path recovery, not question answering, and its numbers must never be compared with HotpotQA F1 or TeleQnA accuracy. The 200 questions cover only the well-connected part of the test set (983/1,280 test triples, 76.8%, can seed a question at all); Condition is 89/200 second hops and 84/200 first hops; 50/200 questions are Condition on both hops; 59/200 have the same relation on both hops; 17/200 answers (8.5%) are bare clause/table/note labels. The comparison is a comparison of information channels (text vs structure), not of two QA systems on equal footing: the KG method sees only (head, relation) ids, TF-IDF sees prose that names the answer.

## 4. Results

### 4.1 Link prediction

The popularity baseline on the cleaned graph scores test MRR 0.0339 and Hits@10 0.0641. The same baseline on the unfiltered full graph scores test MRR 0.2481 and Hits@10 0.2714 — on a different test set, 52% of whose triples end at REF or DEF, so the two numbers describe different tasks. The full-graph baseline looks far stronger only because 52% of its test triples end at REF or DEF, which popularity predicts perfectly. That number answers a different (trivial) task; it is not wrong, it is uninteresting. All model results below are on the cleaned graph.

| Model | Val MRR | Val H@1 | Val H@3 | Val H@10 | Test MRR | Test H@1 | Test H@3 | Test H@10 | Epochs | Best epoch |
|---|---|---|---|---|---|---|---|---|---|---|
| Popularity baseline | - | - | - | - | 0.0339 | 0.0164 | 0.0352 | 0.0641 | - | - |
| TransE | 0.0768 | 0.0043 | 0.1109 | 0.2333 | 0.0741 | 0.0035 | 0.0992 | 0.2383 | 40 | 20 |
| DistMult | 0.0266 | 0.0209 | 0.0256 | 0.0341 | 0.0170 | 0.0102 | 0.0148 | 0.0305 | 80 | 70 |
| ComplEx | 0.0263 | 0.0202 | 0.0264 | 0.0353 | 0.0181 | 0.0109 | 0.0187 | 0.0301 | 80 | 80 |
| RotatE | 0.0095 | 0.0066 | 0.0074 | 0.0109 | 0.0047 | 0.0020 | 0.0023 | 0.0051 | 30 | 10 |
| CompGCN-GNN | 0.0086 | 0.0039 | 0.0054 | 0.0147 | 0.0080 | 0.0031 | 0.0063 | 0.0125 | 50 | 30 |

TransE test MRR 0.0741 (bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries), Hits@10 0.2383 (CI 0.2223–0.2551), Hits@1 0.0035 (9/2,560; Wilson 95% CI 0.0019–0.0067), Hits@3 0.0992 (Wilson 95% CI 0.0882–0.1114); CV MRR 0.0596 ± 0.0003 (sample std, 3 folds); popularity baseline 0.0339; second split (pair-shuffle seed 123) test MRR 0.0646; relation-free proximity control 0.0721; shuffled-relation control 0.0754. TransE is the best model by validation MRR (0.0768; test MRR 0.0741, Hits@10 0.2383) among the six fixed configurations tried — best on MRR and Hits@10, but the worst of the three KGE models at Hits@1 (0.0035). It is the only model to beat the popularity baseline on MRR. DistMult (test MRR 0.0170, bootstrap 95% CI 0.0130–0.0213) and ComplEx (0.0181, CI 0.0140–0.0225) fall below the baseline on MRR and on Hits@10 (0.0305 and 0.0301 against 0.0641). RotatE and the GNN fall below the popularity baseline on both reported baseline metrics, test MRR and Hits@10. The paired differences are decisive on MRR: TransE−DistMult +0.0572 (bootstrap 95% CI 0.0505–0.0641) and TransE−ComplEx +0.0561 (CI 0.0494–0.0629), with 0/10,000 bootstrap resamples at or below 0. No model reached 0.90 test MRR. That is the honest outcome on this graph: 611 relations, 43.7% of triples on one relation, 420 relations with five or fewer triples, and 68.4% of nodes isolated before cleaning. The best honest model is kept, and the 0.90 target is reported as not honestly reachable on this dataset with these six models as configured (best test MRR 0.0741, bootstrap 95% upper bound 0.0799); the tuned PyKEEN arm and the text-augmented arm in Section 4.7 test how much of that gap is setup artefact, and neither closes it (best tuned test MRR 0.0766; best blended test MRR 0.1544).

A relation-free entity-proximity ranking (score −||h−t||², relation vector set to zero) scores test MRR 0.0721 against TransE's 0.0741, and a shuffled relation embedding scores 0.0754 (3 permutations: 0.0764, 0.0736, 0.0762); paired bootstrap (10,000 resamples) gives true−proximity +0.0021 [0.0008, 0.0035] and true−shuffled −0.0013 [−0.0030, 0.0006]. The relation labels contribute ~0.002 MRR points over pure entity proximity, and a shuffled relation is indistinguishable from the true one — so this benchmark cannot distinguish a model that learned relations from one that learned entity proximity. The finding replicates on a second split (true 0.0646, proximity 0.0636). The relation-ablation arm in Section 4.7 re-runs these controls as a designed experiment inside the final notebook.

TransE is the best model on MRR and Hits@10 among the six fixed configurations tried, but the worst of the three KGE models at Hits@1 (0.0035, 9/2,560, vs DistMult 0.0102 and ComplEx 0.0109); its top-1 prediction is the query entity itself in 98.0% of tail queries (1,254/1,280) and 97.9% of head queries (1,253/1,280), which is why Hits@1 is 0.0035. On frequent relations TransE never ranks the truth first (H@1 0.0000, 0/1,664 queries) and on Condition never (H@1 0.0000, 0/1,116). The rank profile is: rank 1: 9 queries (0.35%); ranks 2–3: 245 (9.57%); ranks 4–10: 356 (13.91%); ranks 11–50: 161; ranks 51–100: 87; ranks 101–1,000: 849; beyond rank 1,000: 853 (33.3%); median rank 425, mean rank 1,093.8 (random 2,489). DistMult and ComplEx are near-random (median rank 2,448/2,295; ~75% of queries beyond rank 1,000).

The original notebook selected the best model by test MRR; the corrected notebook selects by validation MRR, with the same winner and the same numbers. The winner's-curse bound on MRR is 0.0000 points (TransE is the argmax in 10,000/10,000 bootstrap resamples), but the bound is metric-specific: on Hits@1 the selection inverts (ComplEx 0.0109 > TransE 0.0035). The 90% gate was also evaluated on test in this version.

Training loss trajectories show why the ranking is what it is. TransE's training loss per triple, tail plus head directions summed, barely moves, from 10.33 at epoch 10 to 10.20 at epoch 40, yet it generalises best. DistMult's loss falls from 5.59 at epoch 10 to 0.95 at epoch 80, and ComplEx's from 4.25 at epoch 10 to 0.99 at epoch 80, meaning both fit the training in-batch task almost perfectly, yet their test MRRs are 0.0170 and 0.0181: they memorise the training triples and generalise worse. RotatE's loss falls from 1.69 at epoch 10 to 0.97 at epoch 30 while its validation MRR falls from 0.0095 to 0.0064, the same pattern in miniature. The GNN's loss falls from 12.51 at epoch 10 to 1.53 at epoch 50 while its validation MRR peaks at 0.0086 at epoch 30 and then stalls: it learns the training set and overfits. The random baseline for this task is a test MRR of 0.00183.

![Model comparison on the cleaned graph, test set](figures/fig05_model_comparison.png)

Figure 5. Model comparison on the cleaned graph, test set, n = 2,560 queries. Popularity baseline included. 300 dpi.

### 4.2 Cross-validation

| Model | CV MRR per fold | CV MRR mean | CV MRR std | CV Hits@10 mean |
|---|---|---|---|---|
| TransE | 0.0598, 0.0593, 0.0598 | 0.0596 | 0.0003 | 0.1898 |
| DistMult | 0.0138, 0.0124, 0.0117 | 0.0127 | 0.0011 | 0.0197 |
| ComplEx | 0.0146, 0.0138, 0.0125 | 0.0136 | 0.0011 | 0.0202 |
| RotatE | 0.0054, 0.0031, 0.0043 | 0.0043 | 0.0011 | 0.0050 |
| CompGCN-GNN | 0.0042, 0.0041, 0.0047 | 0.0043 | 0.0003 | 0.0072 |

TransE's cross-validation MRR mean is 0.0596 with standard deviation 0.0003, and its Hits@10 mean is 0.1898 with standard deviation 0.0042; its per-fold Hits@10 values are 0.1858, 0.1894 and 0.1942. The cross-validation ranking matches the held-out test ranking exactly, and the fold-to-fold variation is small (standard deviations 0.0003 to 0.0011, sample std, ddof=1) — but the fold validation sets overlap the main test set, so the CV is a procedure check, not an independent confirmation; a second split scores TransE at 0.0646 against 0.0741 on the published split. TransE's CV mean (0.0596) sits below its test MRR (0.0741), which is consistent with the CV folds training on fewer triples (about 8,600 against 10,344) and with 40 epochs per fold against the 20-epoch best checkpoint on the main split. The headline's sampling uncertainty (±0.003) understates its split uncertainty (~±0.01): the second split (pair-shuffle seed 123) scores TransE test MRR 0.0646 (Δ −0.0095, ~3 bootstrap SEs), and the repeated-split arm in Section 4.7 measures the spread over four splits.

Same-epoch CV (each model at its own best epoch) lifts the runners-up by only +0.0008/+0.0011 (DistMult@70 0.0135 ± 0.0013, ComplEx@80 0.0147 ± 0.0012, TransE@20 0.0577 ± 0.0008); the ranking is unchanged.

### 4.3 Overfit and underfit verdict

For the best model, TransE, a 1,280-triple subsample of the training set (the same size as the test set) scores MRR 0.3323 and Hits@10 0.8859, against validation MRR 0.0768 and test MRR 0.0741. The train-minus-test MRR gap is 0.2582, and the validation-minus-test gap is 0.0027. The verdict is overfit: the train subsample MRR is more than 0.15 above test MRR, so the model memorises training triples and generalises weakly. The 0.15 threshold is the author's rule, not a standard; the validation-minus-test gap (0.0027) is the stronger evidence that the test number is not a split artefact. The best model is kept because it is the strongest honest performer, not because it is good in absolute terms. Its test MRR of 0.0741 is far below the 0.90 target, and that gap is reported, not hidden. RotatE and GNN numbers were not re-run in the model-validation phase (no saved model parameters or score functions existed) and rest on the corrected notebook run.

### 4.4 Two-hop question answering

| Method | Accuracy@1 | Accuracy@5 | Correct@1 | Correct@5 | Questions |
|---|---|---|---|---|---|
| KG method, best model TransE | 0.00 | 0.20 | 0 of 200 | 40 of 200 | 200 |
| TF-IDF retrieval baseline | 0.11 | 0.275 | 22 of 200 | 55 of 200 | 200 |

The retrieval baseline wins on both accuracy@1 (0.11 against 0.00, McNemar exact p ≈ 4.8×10⁻⁷) and accuracy@5 (0.275 against 0.20, McNemar exact p = 0.04) — a win driven by the description advantage: the gold second-hop description names the answer in 157/200 questions (case-insensitive substring match; the in-notebook case-sensitive count is 150/200). The acc@5 win is marginal (p = 0.04; flipping 8 discordant pairs would erase it) — headline the acc@1 gap. The KG method's accuracy@1 of 0 is expected given the underlying link-prediction model: TransE's test Hits@1 is 0.0035, so the first hop almost never recovers the true middle entity at rank 1, and the second hop then starts from a wrong intermediate. The KG method still recovers the answer among its 5 best paths in 40 of 200 questions. The TF-IDF baseline has an information advantage that is not a leak: 68.8% of sampled edge descriptions mention both the head and the tail entity by name, so the description text of the answer triple itself names the answer.

The KG method fails at the first hop: the true middle entity is in the top 5 in only 47/200 questions (23.5%). Conditional on first-hop success the KG method recovers the answer in 31/47 (66.0%); conditional on failure, in only 9/153 (5.9%). Counting the description advantage precisely: of the 55 TF-IDF acc@5-correct answers, 46 are named in a retrieved description only (26 of them in the top-1 document's description); counting the full retrieved document string (head name + relation + description) the count is 51/55. The two counts measure different strings and are both reported here. Both counts use case-insensitive substring matching; the final notebook's case-sensitive counts are 44/55 (description only) and 150/200 for the gold-description count below — the differences are answers whose name differs from the description only by case. The 200 questions cover only the well-connected part of the test set (983/1,280 test triples, 76.8%, can seed a question at all); Condition is 89/200 second hops and 84/200 first hops; 50/200 questions are Condition on both hops; 17/200 answers (8.5%) are bare clause/table/note labels. The questions are a head-entity name plus two relation keywords, not natural-language questions — this is graph-path recovery, not question answering, and its numbers must never be compared with HotpotQA F1 or TeleQnA accuracy. The comparison is a comparison of information channels (text vs structure), not of two QA systems on equal footing: the KG method sees only (head, relation) ids, TF-IDF sees prose that names the answer. The retrieval baseline is weak by design, the question text is only a head entity name and two relation keywords, and the corpus is edge description text, not prose. It is a lower bound, not a tuned RAG system, because the 896,453-row chunk file carries no text to retrieve over.

![Two-hop QA on 200 questions, KG method versus retrieval baseline](figures/fig06_qa_comparison.png)

Figure 6. Two-hop QA on 200 questions, KG method versus retrieval baseline, n = 200. 300 dpi.

### 4.5 Per-relation-group breakdown for the best model

| Group | Test triples | MRR | Hits@1 | Hits@3 | Hits@10 |
|---|---|---|---|---|---|
| Frequent, train count 100 plus | 832 | 0.0803 | 0.0000 | 0.1184 | 0.2512 |
| Mid, train count 6 to 99 | 318 | 0.0592 | 0.0031 | 0.0645 | 0.2170 |
| Rare, train count 5 or fewer | 130 | 0.0712 | 0.0269 | 0.0615 | 0.2077 |

Bootstrap 95% CIs (10,000 resamples of the per-query reciprocal ranks, audit-computed from the saved ranks): frequent [0.0736, 0.0872]; mid [0.0499, 0.0695]; rare [0.0504, 0.0945]; seen-rare (train count 1–5) [0.0292, 0.0769]; unseen [0.0574, 0.1316]; Condition [0.0801, 0.0979] vs non-Condition [0.0559, 0.0701].

The frequent group scores best (MRR 0.0803). The rare group (0.0712) scores above the mid group (0.0592), but the gap is not statistically established (bootstrap 95% CI [−0.0113, 0.0373]) and is entirely driven by the unseen-relation triples (0.0919); seen-rare relations score 0.0512, below mid. The candidate-tail explanation is not supported (r = 0.008) and is dropped.

The headline is Condition-driven: Condition (558/1,280 test triples) MRR 0.0888 vs non-Condition 0.0628, with non-overlapping CIs. Excluding Condition, the headline would be 0.0628, not 0.0741. Condition is a catch-all keyword for "this triple holds under these conditions", so the best headline number comes from the least meaningful relation in the vocabulary.

Per-relation MRR (relations with at least 20 test triples; bootstrap 95% CIs, 10,000 resamples, audit-computed):

| Relation | Test triples | Train triples | TransE MRR | 95% CI |
|---|---|---|---|---|
| Condition | 558 | 4,498 | 0.0888 | [0.0801, 0.0979] |
| include | 68 | 384 | 0.0591 | [0.0379, 0.0835] |
| support | 54 | 406 | 0.0437 | [0.0274, 0.0614] |
| use | 44 | 414 | 0.0661 | [0.0434, 0.0902] |
| provide | 34 | 150 | 0.0359 | [0.0150, 0.0599] |
| require | 22 | 132 | 0.1276 | [0.0732, 0.1881] |
| contain | 20 | 206 | 0.1357 | [0.0950, 0.1788] |

TransE beats both runners-up on every relation group and every relation with ≥ 20 test triples except "provide", where ComplEx (0.0424) beats TransE (0.0359) on n = 34; at n = 10, DistMult beats TransE on "define" (0.1033 vs 0.0528).

![Per-relation TransE MRR](figures/fig09_per_relation.png)

Figure 9. Per-relation TransE MRR with bootstrap 95% CIs, relations with at least 20 test triples. Error bars use 200 bootstrap resamples from the final notebook; the table above uses 10,000 resamples — point estimates identical, the figure's intervals are wider. 300 dpi.

### 4.6 Final prediction demo

Three test triples, sampled with seed 99, scored by the best model TransE. The model predicts the top-1 tail without filtering.

| Sample | Head | Relation | True tail | Predicted tail | Verdict |
|---|---|---|---|---|---|
| 1 | inter-RAT | involve | Measurements of inter-RAT E-UTRAN cells | inter-RAT | INCORRECT |
| 2 | location information | include | 7.5.2.1 | location information | INCORRECT |
| 3 | NR | Condition | 3.5.2A | NR | INCORRECT |

Demo correct: 0 of 3. All three top-1 predictions are the head entity itself. That is a measured TransE artefact on this fully symmetric graph: for the candidate tail equal to the head, the TransE score is minus the squared norm of the relation embedding, and the head itself ranks first in 98.0% of test tail queries (97.9% in the head direction) — which is why test Hits@1 is 0.0035. The demo (0/3) is representative of 98% of test queries, not an unlucky anecdote, and is labelled here as a visible failure mode. A telecom engineer shown this demo would conclude the model does not understand the question — correctly.

### 4.7 Phase 12 validation arms

Seven validation arms were run inside the final notebook (49 cells, 4,382.0 s, 0 errors) to test whether the headline is a setup artefact: a relation ablation (S3), repeated splits (S4), held-out-relation and held-out-entity arms (S5), a paired QA rerun with per-question outcomes saved (S6), a calibration arm (S7), a text-augmented arm (S2), and a tuned PyKEEN arm (S1). Every number below is an executed output of that notebook; the arm summary is in `phase12_arms_summary.json` and the per-question QA outcomes in `qa_per_question.csv`.

#### 4.7.1 S3 — Relation ablation (designed experiment)

TransE was refit with the notebook training code (seed 42, dim 64) and the same test set scored three ways. The refit reproduces the headline exactly: validation MRR 0.0768, test MRR 0.0741, Hits@1 0.0035, Hits@10 0.2383. The relation-free proximity ranking (relation vector set to zero) scores test MRR 0.0721, Hits@10 0.2391; the shuffled-relation control scores 0.0764, 0.0736 and 0.0762 across three permutations (mean 0.0754). Paired bootstrap (10,000 resamples) gives true−proximity +0.0021 [0.0008, 0.0035], with 0.02% of resamples at or below 0, and true−shuffled (seed 7) −0.0023 [−0.0046, −0.0001]. The top-1 prediction is the query entity itself in 1,254/1,280 tail queries (98.0%) and 1,253/1,280 head queries (97.9%).

Per-degree MRR (target entity's training degree, TransE refit, n = 2,560 queries):

| Target-entity train degree | n queries | MRR |
|---|---|---|
| 0 | 594 | 0.0109 |
| 1–2 | 564 | 0.1186 |
| 3–5 | 392 | 0.1428 |
| 6–10 | 436 | 0.0746 |
| 11–50 | 426 | 0.0547 |
| 51+ | 148 | 0.0314 |

The pattern is not monotone: mid-degree entities (3–5) score best (0.1428), unseen entities score near-random (0.0109), and the most connected entities score worst among seen entities (0.0314 at degree 51+). The headline is therefore not carried by the hubs; it is carried by the mid-degree core, while the 594 queries whose target never appears in training contribute almost nothing.

![Proximity controls](figures/fig08_proximity_controls.png)

Figure 8. Proximity controls: TransE (true relation) 0.0741, relation-free proximity 0.0721, shuffled relation 0.0754 (mean of 3 permutations). n = 2,560 queries. 300 dpi.

#### 4.7.2 S4 — Repeated splits

TransE was refit on two new undirected-pair splits (seeds 7 and 2026) with the same protocol. Split seed 7: test MRR 0.0793 (validation 0.0757, best epoch 70), proximity 0.0787. Split seed 2026: test MRR 0.0730 (validation 0.0751, best epoch 50), proximity 0.0720. The proximity gap replicates on both splits (+0.0006 and +0.0010). Over four splits — published seed 42 (0.0741), audit seed 123 (0.0646, audit-computed, not rerun here), seed 7 (0.0793) and seed 2026 (0.0730) — the mean is 0.0727, sample standard deviation 0.0061, range 0.0147. Note that split seed 7 scores HIGHER than the published split: the headline is not an upper bound on split variation, and the ±0.003 bootstrap uncertainty understates the ~±0.01 split uncertainty.

![Second split](figures/fig11_second_split.png)

Figure 11. Repeated splits: TransE test MRR on four splits (0.0741, 0.0646, 0.0793, 0.0730), mean 0.0727, sample std 0.0061. 300 dpi.

#### 4.7.3 S5 — Held-out-relation and held-out-entity arms

Five relations with training count ≥ 100, excluding Condition, were held out entirely — the first five by relation index: apply (144), contain (206), enable (182), include (384), involve (126). A TransE refit trained without them (9,302 train triples) scores test MRR 0.0595, Hits@10 0.2292 on the 120 test triples whose relation was never trained on. That is below the accidental unseen-relation score in the main run (0.0919, audit-computed) but far above random (~0.0018): TransE generalises to unseen relations through entity proximity.

The held-out-entity arm is the opposite result. 150 test entities with training degree ≥ 3 were removed from training entirely; a refit trained without them (8,324 train triples) scores test MRR 0.0048, Hits@10 0.0036 on the 418 test triples touching a held-out entity (32.7% of the test set). TransE does not generalise to unseen entities at all: without a trained embedding, the entity cannot be ranked. The asymmetry is the cleanest statement of what this model learns — it learns which entities belong together, and it needs to have seen the entities to do it.

#### 4.7.4 S6 — QA rerun with per-question outcomes

The QA comparison was rerun and every question's outcome saved to `qa_per_question.csv` (200 rows: KG and TF-IDF correct@1/@5, first-hop middle in top 5, first-hop rank, answer named in description, gold description names answer). The rerun reproduces the corrected run exactly: KG 0.00/0.20, TF-IDF 0.11/0.275; first hop recovers the true middle in top 5 in 47/200; KG accuracy@5 given first-hop success 0.6596, given failure 0.0588. McNemar exact two-sided p-values computed in-notebook from the saved outcomes: acc@1 p = 4.8×10⁻⁷ (TF-IDF-only 22, KG-only 0), acc@5 p = 0.0400 (TF-IDF-only 31, KG-only 16). The in-notebook case-sensitive description counts are 150/200 (gold description names the answer) and 44/55 (TF-IDF acc@5-correct answers named in a retrieved description); the audit's case-insensitive counts are 157/200 and 46/55 (Section 4.4).

![QA first hop](figures/fig10_qa_first_hop.png)

Figure 10. QA first hop: the true middle entity is in the top 5 in 47/200 questions; KG accuracy@5 is 0.6596 when the first hop succeeds and 0.0588 when it fails. n = 200. 300 dpi.

#### 4.7.5 S7 — Calibration

A per-query softmax over all 4,977 candidates (unfiltered) gives mean top-1 probability 0.0011 and mean probability of the true entity 0.0005 — barely above the uniform probability 0.0002. The model is uniformly unconfident: all 2,560 queries fall in the lowest probability decile (top-1 probability below 0.1), so the decile reliability table has a single populated bin (fraction rank-1 correct 0.0035). Median rank is 425, mean rank 1,093.8. The Hits profile by rank band:

| Rank band | n queries | Share |
|---|---|---|
| 1 | 9 | 0.0035 |
| 2–3 | 245 | 0.0957 |
| 4–10 | 356 | 0.1391 |
| 11–50 | 161 | 0.0629 |
| 51–100 | 87 | 0.0340 |
| 101–1,000 | 849 | 0.3316 |
| 1,001+ | 853 | 0.3332 |

Two-thirds of queries rank the true entity below 100. The top-1 probability is the probability the model assigns to its top-ranked candidate — the query entity itself in 98% of queries — so the calibration failure and the head-self artefact are the same fact viewed twice.

![Rank distribution](figures/fig07_rank_distribution.png)

Figure 7. Rank distribution of the true entity over 2,560 TransE test queries (log-scale rank axis). Median rank 425. 300 dpi.

#### 4.7.6 S2 — Text-augmented arm

1,015 of 4,977 cleaned entities (20.4%) have an empty description, so text features are missing for a fifth of the graph. TF-IDF cosine similarity between the head entity's description and each candidate's description, with no graph model at all, scores test MRR 0.1342, Hits@10 0.3531 — nearly double the graph-only TransE (0.0741). Blending TransE with the text score (per-query z-scored sum) reaches test MRR 0.1544, Hits@10 0.4230 — more than double TransE — but Hits@1 stays 0.0, because the head-self artefact still occupies the top rank. The description text carries far more ranking signal than the graph structure does; even so, the blended result is far below 0.90, and a fifth of the entities have no text to blend.

#### 4.7.7 S1 — Tuned PyKEEN arm

No torch or PyKEEN was installed on this machine at the start of Phase 12. One CPU-only install attempt succeeded (`pip install torch --index-url https://download.pytorch.org/whl/cpu`, torch 2.15.0+cpu; `pip install pykeen`, PyKEEN 1.11.1; both exits 0). The arm uses the full entity and relation mapping from the cleaned triples, so no test triple is dropped, and my own filtered evaluation on all 1,280 test triples (the notebook protocol), not the pipeline's default evaluation. Nine configurations × 100 epochs, early stopping on validation MRR, best selected by validation MRR only:

| Model | Dim | lr | Negs/pos | Loss | Inverse | Val MRR | Test MRR | Test H@1 | Test H@10 |
|---|---|---|---|---|---|---|---|---|---|
| TransE | 64 | 0.01 | 1 | default (margin) | No | 0.0360 | 0.0357 | 0.0000 | 0.1141 |
| TransE | 128 | 0.01 | 1 | default (margin) | No | 0.0325 | 0.0356 | 0.0008 | 0.1137 |
| TransE | 64 | 0.001 | 1 | default (margin) | No | 0.0030 | 0.0025 | 0.0000 | 0.0043 |
| TransE | 64 | 0.01 | 32 | default (margin) | No | 0.0183 | 0.0190 | 0.0000 | 0.0668 |
| TransE | 64 | 0.01 | 1 | softplus | No | 0.0784 | 0.0766 | 0.0008 | 0.2594 |
| ComplEx | 64 | 0.01 | 1 | default | No | 0.0016 | 0.0017 | 0.0000 | 0.0020 |
| ComplEx | 128 | 0.01 | 1 | default | No | 0.0028 | 0.0027 | 0.0012 | 0.0020 |
| ComplEx | 64 | 0.001 | 1 | default | No | 0.0017 | 0.0016 | 0.0000 | 0.0023 |
| ConvE | 64 | 0.001 | 1 | default | Yes | 0.0074 | 0.0043 | 0.0008 | 0.0070 |

The best configuration by validation MRR is TransE (dim 64, lr 0.01, softplus loss): validation MRR 0.0784, test MRR 0.0766, Hits@10 0.2594 — a gain of +0.0025 test MRR and +0.0211 Hits@10 over the notebook TransE. Its same-epoch 3-fold CV (100 epochs, same fold design as the notebook CV) is 0.0649, 0.0657, 0.0666 (mean 0.0657, sample std 0.0009), above the notebook TransE CV of 0.0596.

Three things in this table matter more than the best number. First, the loss function, not the framework, decides the result: PyKEEN's default margin-loss TransE (0.0357) is less than half the notebook's in-batch softmax TransE (0.0741), and only the softplus (logistic) loss matches the notebook — so a "PyKEEN TransE" number without a loss function attached is meaningless. Second, more negatives hurt under the margin loss (32 negatives per positive: 0.0190, below 1 negative's 0.0357). Third, ComplEx collapses under PyKEEN defaults (0.0016–0.0027, against the notebook's 0.0181) and ConvE scores 0.0043 — in the same range as the notebook's RotatE and GNN, which confirms the inverse-triples relation mapping is aligned (a misaligned mapping would score ~0.000x). The net finding is that tuning gains +0.0025 test MRR over the notebook TransE: the 0.90 gap is not a tuning artefact, and no tuned configuration in this grid comes close to closing it.

## 5. Discussion

TransE wins because it is the simplest model and the graph is too sparse and too relation-heavy for anything more complex to help. With each node receiving on average 2.08 incoming training edges and 611 relations, message passing cannot add signal beyond the embeddings themselves: the CompGCN-style GNN reaches validation MRR 0.0086 and then memorises the training set (training loss 1.53 at epoch 50 against validation MRR 0.0086). DistMult and ComplEx fit the training in-batch task almost perfectly (loss about 0.95) and generalise worse than TransE, which never fits the training task well (loss about 10.2) but generalises best. RotatE fits the training task fastest (loss 1.69 by epoch 10) and generalises worst of the KGE models (test MRR 0.0047). The pattern is consistent: on this graph, fitting the training objective harder means memorising, not learning transferable structure.

But the win is a win on entity proximity, not on relation learning. A relation-free proximity ranking scores 0.0721 against TransE's 0.0741, and a shuffled relation scores 0.0754. The relation labels contribute ~0.002 MRR points, and the model learned which 3GPP entities belong together, not how they belong together: "PCF — Condition — AMF" and "PCF — obtain — AMF" would rank nearly identically. There is no telecom-specific relation in the vocabulary — Condition, include, use, support, provide, require, contain, apply, value, involve, trigger, send, manage, define, generate — and no protocol semantics in the task (no state machine, no procedure, no message flow), no network topology, no versioning, no time. The unseen-relation triples make the same point from the other side: TransE scores 0.0919 on triples whose relation it never saw, because proximity carries signal about them. The unseen triples do not cap MRR below 0.90: even treating them as random, the ceiling would be 0.9501; with their measured 0.0919 it is 0.9546.

The popularity baseline (test MRR 0.0339) is a meaningful floor: it beats RotatE and the GNN outright, and it beats DistMult and ComplEx on MRR and Hits@10. Only TransE clears it on MRR. The full-graph popularity baseline (test MRR 0.2481) shows how easily this dataset flatters a model: remove the REF and DEF marker edges and the same baseline falls to 0.0339. Any future work on this graph that does not remove those edges will report inflated numbers for a popularity-style baseline (0.2481 on the full graph against 0.0339 cleaned); embedding models were not run on the full graph, so the inflation for them is plausible but unmeasured.

The QA result follows from the link-prediction result. A KG method built on a model with Hits@1 0.0035 cannot answer two-hop questions at accuracy@1, because the first hop already fails. The retrieval baseline wins because the edge descriptions name the answer entities. That is not a defect in the comparison: it shows that on this dataset the textual descriptions carry more answer signal than the graph structure does, which is a property of the extraction (descriptions are chunk-level text that often restates the triple) rather than of the methods.

What would be needed to reach 0.90? Nothing in this benchmark — six fixed, untuned configurations — suggests a different embedding model as configured here would close a gap from 0.0741 to 0.90; the tuned and text-augmented arms in Section 4.7 show the gap is not a setup artefact either (best tuned 0.0766, best blended 0.1544). The binding constraints are the data: 420 relations with five or fewer training triples, 64 test triples whose relation never appears in training, malformed entity names, and 32.73% of nodes with no description. A model that could use the description text and the specification text as features, rather than the graph alone, would have more to learn from; but the chunk file that should supply that text contains none, so that route is blocked on this dataset release as published. The tuned PyKEEN arm and the text-augmented arm in Section 4.7 test how much of the gap is setup artefact: the tuned arm's best configuration (TransE, dim 64, lr 0.01, softplus loss) scores test MRR 0.0766, a gain of +0.0025 over the notebook TransE and still far below 0.90, and the text-augmented arm reaches 0.1544 by blending TransE with TF-IDF description similarity — description text alone scores 0.1342, nearly double the graph-only result, so the text carries far more ranking signal than the graph structure does.

## 6. Limitations

- The 0.90 target was not reached by any model with these six models as configured; the best test MRR is 0.0741, far below 0.90. This is an honest negative result on this graph, not a modelling failure to hide. No tuned or text-augmented model was part of the six; the tuned PyKEEN arm and the text-augmented arm are reported separately in Section 4.7.
- The cross-release Rel-13 to Rel-19 diff could not be built: the Rel-13 graph is gated and its licence forbids publishing derived results.
- The RAG arm over the 896,453 chunks is impossible as specified because the chunk file contains no text; the TF-IDF baseline over edge descriptions is a replacement, not the planned vector-RAG comparison.
- The entity-mapping file (entities.json, 6,044 entries) carries no entity types, descriptions or chunk links, so the "6,044 unique entities" claim cannot be reproduced from it and no entity-to-chunk mapping exists.
- Extraction noise is real and measured (Section 2.6): malformed and truncated entity names, 172 nodes with no provenance, 114 dangling chunk references. Malformed names were kept as-is (no renaming), so some triples carry noisy labels. Relation labels carry case variants and comma-joined lists, so "611 relations" overstates distinct semantic relations.
- 64 test triples have a relation never seen in training, so no model can learn their relation semantics; DistMult and ComplEx score ~random on them (0.0015/0.0009), while TransE scores 0.0919 on them via entity proximity.
- All six models are NumPy implementations; no torch, PyKEEN or torch_geometric was available for them. The GNN is a two-layer CompGCN-style model, not a full per-relation R-GCN. A tuned PyKEEN arm (torch, PyKEEN 1.11.1) is run separately in Section 4.7.
- No hyperparameter tuning was performed for any of the six models — "best" means best of the six fixed configurations only.
- The original notebook selected the best model by test MRR; the corrected notebook selects by validation MRR (0.0768) with the same winner and the same numbers. The winner's-curse bound on MRR is 0.0000 points, but the bound is metric-specific: on Hits@1 the selection inverts (ComplEx 0.0109 > TransE 0.0035). The test set was already spent on selection, the 90% gate, the demo, the per-relation breakdown and the audit's own ablation comparisons; that selection bias cannot be undone retroactively, and the headline is reported with the winner's-curse bound and the H@1 inversion alongside it.
- Cross-validation for non-best models uses 20 epochs per fold (reduced from the 40 used for the best model), disclosed in Section 3.3. The fold validation sets overlap the main test set, so the CV is a procedure check, not an independent confirmation.
- The submitted version of this report carried no confidence interval of any kind; the corrected manuscript adds bootstrap 95% CIs for the headline MRRs and Hits@k, paired bootstrap CIs for the model differences and the proximity controls, and per-group CIs throughout Section 4.
- The relation labels contribute ~0.002 MRR over pure entity proximity, and a shuffled relation is indistinguishable from the true one; this benchmark cannot distinguish a model that learned relations from one that learned entity proximity.
- TransE's top-1 prediction is the query entity itself in 98.0% of tail queries and 97.9% of head queries; no recalibration can fix a rank-1 slot occupied by construction, and the project outputs no probabilities.
- The headline is split-sensitive: a second split scores TransE at 0.0646 against 0.0741 on the published split, and the repeated-split arm in Section 4.7 measures the spread over four splits. The headline's sampling uncertainty (±0.003) understates its split uncertainty (~±0.01).
- The QA set covers only 76.8% of test triples (983/1,280), is Condition-dominated (89/200 second hops), and its questions are keyword triples, not natural-language questions. The TF-IDF win is decisive at acc@1 (McNemar p ≈ 4.8×10⁻⁷) but marginal at acc@5 (p = 0.04) and driven by the description advantage; the KG method fails at the first hop (true middle in top 5 in 47/200).
- "TransE beats both runners-up on every relation" does not hold without exception: on "provide" (n = 34) ComplEx (0.0424) beats TransE (0.0359).
- RotatE and GNN numbers were not re-run in the model-validation phase and rest on the corrected notebook run. No model files exist (no saved parameters or ranks — the audit had to refit to get them).
- One graph, one release, one split. Performance outside this dataset is unknown; there is no second KG, no Rel-13 comparison, and no temporal signal (a single 23.3-hour extraction window). The cleaned graph keeps 4,977 of 21,540 published nodes (23.1%); the modelling statements are about the cleaned subgraph, mostly about its Condition-dominated core.
- Provenance is id-level only. No triple in this dataset can be verified against the 3GPP source wording, by this paper or by any reader of the release as published.
- There is little learnable structure for these models to find: most relations and most test entities are barely seen in training — 383/611 relations have ≤ 5 training triples (420/611 have ≤ 5 triples in the cleaned graph), 68.75% of test triples touch a train-degree-≤2 entity, 23.2% have an endpoint never seen in training, and the train graph is 653 components.
- The notebook's cell 39 originally printed the expectation that the rare relation group would score worst; that print was corrected in the 6 Dec 2026 verification loop to state the measured ranking (frequent 0.0803, rare 0.0712, mid 0.0592), because its own numbers contradict the expectation.
- The mechanism offered for the demo's head-self predictions (Section 4.6) is now a measured fact (98.0%/97.9%), not an interpretation; the rare-group candidate-tail explanation (Section 4.5) was tested and is dropped (r = 0.008).
- The original notebook re-executes cleanly in 998.3 s (40/40 cells, 0 errors) and the corrected notebook in 989.6 s (40/40, 0 errors); the final notebook re-executes cleanly in 4,382.0 s (49/49 cells, 0 errors), including all Phase 12 validation arms. The 1,402 s interrupted run quoted in the submitted version is not used.
- The licence discrepancy (CC BY 4.0 metadata against CC BY-NC 4.0 README) is resolved in favour of the README; a reader who relies on the metadata alone would reach a different conclusion about commercial use.
- This paper never claims a new model, never claims state-of-the-art, never compares 0.0741 with FB15k-237 numbers, and never gives deployment advice. The three failed dataset claims are verified findings, and the TF-IDF information advantage, the CV epoch asymmetry and the interpretation-labelling of the mechanism explanations are disclosed honestly in the body.

## 7. Conclusion

This paper delivers the first link-prediction and two-hop QA benchmark on the 3GPP Release 19 telecom knowledge graph as far as search can establish (audit-verified, not peer-reviewed; the Kaggle Code-tab check is pending), on a leakage-free split, with three-fold cross-validation and a measured extraction audit. TransE is the best model by validation MRR (0.0768; test MRR 0.0741, Hits@10 0.2383) among the six fixed configurations tried, and it is also overfit (train-subsample MRR 0.3323 against test 0.0741). No model reaches 0.90 with these six models as configured, and the QA comparison is won by a TF-IDF retrieval baseline (accuracy@1 0.11 against 0.00) because the graph's description text names the answers while its structure is too sparse and relation-heavy to support multi-hop reasoning. The dataset as published also fails three of its own claims: its chunks carry no text, its entity mapping carries no entity information, and its licence metadata disagrees with its README. The benchmark, the audit and the negative results are the contribution.

In one sentence: on the 3GPP Release 19 telecom knowledge graph published by GSMA (`GSMA/telecom-kg-rel19`; 21,540 nodes / 31,718 edges as published, cleaned to 12,914 triples / 4,977 nodes / 611 relations; licence CC BY-NC 4.0 as resolved), TransE (dim 64, fixed configuration, selected by validation MRR 0.0768) scores test MRR 0.0741 (bootstrap 95% CI 0.0685–0.0799, n = 2,560 queries) and Hits@10 0.2383 — the best on MRR and Hits@10 among six fixed configurations (five learned models plus a popularity baseline, leakage-free undirected-pair split, 3-fold CV), beating the corrected popularity baseline (0.0339) and the runners-up DistMult (0.0170) and ComplEx (0.0181) on MRR — but a relation-free entity-proximity ranking scores 0.0721 and a shuffled relation scores 0.0754, so the relation labels contribute ~0.002 MRR points; TransE is the worst of the three KGE models at Hits@1 (0.0035, 9/2,560, vs 0.0102/0.0109) because its top-1 prediction is the query entity itself in 98% of test queries; the headline is Condition-driven (Condition 0.0888 vs non-Condition 0.0628, non-overlapping CIs) and split-sensitive (second split 0.0646); on 200 two-hop questions the KG method scores 0.00/0.20 against TF-IDF's 0.11/0.275, a win that is decisive at acc@1 (McNemar p ≈ 4.8×10⁻⁷) but marginal at acc@5 (p = 0.04) and driven by the description advantage (the gold description names the answer in 157/200 questions), with the KG method failing at the first hop (true middle in top 5 in 47/200); and the 0.90 target is not reached with these six models as configured (best bootstrap upper bound 0.0799) — so this is the first link-prediction and two-hop QA benchmark on this exact dataset as far as search can establish (audit-verified, not peer-reviewed; the Kaggle Code-tab check is pending) and a measured negative result about entity proximity on an extraction graph, not a telecom QA system, not a deployment, and not evidence that any model learned telecom relation semantics.

This manuscript has not been submitted anywhere. The target venue is IEEE Access; the fallback is the Semantic Web Journal. The stretch venue IEEE Network is not attempted: it requires the tuned, text-augmented and relation-ablation arms to exist as submission-strength results, and those arms are reported here as validation experiments (Section 4.7), not as a telecom advance.

## Data availability

Dataset: Hugging Face `GSMA/telecom-kg-rel19` (CC BY-NC 4.0 as resolved in Section 2.2). Notebook, results_summary.csv, qa_summary.csv, qa_per_question.csv, phase12_arms_summary.json, figures, build log and verification log are delivered with this report. No model files exist (no saved parameters or ranks — the audit had to refit to get them); data via Hugging Face (public, CC BY-NC 4.0). No data was published to Kaggle or GitHub as part of this work.

## References

1. Yang, Y., Bariah, L., Lu, Y. & Debbah, M. (2026). Hugging Face dataset `GSMA/telecom-kg-rel19` — `@dataset` record only, no paper. https://huggingface.co/datasets/GSMA/telecom-kg-rel19
2. Bordes, A., Usunier, N., Garcia-Durán, A., Weston, J. & Yakhnenko, O. (2013). Translating Embeddings for Modeling Multi-relational Data. Advances in Neural Information Processing Systems 26 (NeurIPS 2013). https://neurips.cc/virtual/2013/poster/4044
3. Yang, B., Yih, W., He, X., Gao, J. & Deng, L. (2015). Embedding Entities and Relations for Learning and Inference in Knowledge Bases. Proc. ICLR 2015. https://arxiv.org/abs/1412.6575
4. Trouillon, T., Welbl, J., Riedel, S., Gaussier, É. & Bouchard, G. (2016). Complex Embeddings for Simple Link Prediction. Proc. ICML 2016. https://arxiv.org/abs/1606.06357
5. Sun, Z., Deng, Z.-H., Nie, J.-Y. & Tang, J. (2019). RotatE: Knowledge Graph Embedding by Relational Rotation in Complex Space. Proc. ICLR 2019. https://arxiv.org/abs/1902.10197
6. Vashishth, S., Sanyal, S., Nitin, V. & Talukdar, P. P. (2020). Composition-based Multi-Relational Graph Convolutional Networks. Proc. ICLR 2020. https://arxiv.org/abs/1911.03082
7. Toutanova, K. & Chen, D. (2015). Observed versus latent features for knowledge base and text inference. Workshop on Vector Space Modeling for NLP (ACL 2015). No arXiv ID or DOI was retrieved for this paper; it is cited without one.
8. Dettmers, T., Minervini, P., Stenetorp, P. & Riedel, S. (2018). Convolutional 2D Knowledge Graph Embeddings. Proc. AAAI 2018. https://arxiv.org/abs/1707.01476
9. Kadlec, R., Bajgar, O. & Kleindienst, J. (2017). Knowledge Base Completion: Baselines Strike Back. Rep4NLP Workshop, ACL 2017. https://arxiv.org/abs/1705.10744
10. Akrami, F., Saeef, M. S. et al. (2020). Realistic Re-evaluation of Knowledge Graph Completion Methods. Proc. ACM SIGMOD 2020. https://doi.org/10.1145/3318464.3380599
11. Ali, M., Berrendorf, M., Hoyt, C. T., Vermue, L., Galkin, M., Sharifzadeh, S., Fischer, A., Tresp, V. & Lehmann, J. (2021; journal 2022). Bringing Light Into the Dark: A Large-scale Evaluation of Knowledge Graph Embedding Models Under a Unified Framework. IEEE Transactions on Pattern Analysis and Machine Intelligence 44(12), 8825–8845. https://doi.org/10.1109/TPAMI.2021.3124805
12. Rossi, A., Firmani, D., Matinata, A., Merialdo, P. & Barbosa, D. (2021). Knowledge Graph Embedding for Link Prediction: A Comparative Analysis. ACM Transactions on Knowledge Discovery from Data 15(2), 1–49. https://doi.org/10.1145/3424672
13. Yuan, D., Zhou, H., Wu, D., Liu, X., Chen, H., Xin, Y. & Zhang, J. (2025, updated 2026). Enhancing Large Language Models (LLMs) for Telecommunications using Knowledge Graphs and Retrieval-Augmented Generation (KG-RAG). arXiv. https://arxiv.org/abs/2503.24245
14. Choi, S., Lee, J. & Park, J. (2026). SPECTRA. Zenodo. https://doi.org/10.5281/zenodo.20034871
15. Yang, Y., Bariah, L., Lu, Y., Zou, H. & Debbah, M. (2026). SEM-RAG. arXiv. https://arxiv.org/abs/2605.08997
16. Kim, G., Ron, D., Singh, S., Moogi, S., Gajjar, P., Koduri, V. V. N. K. S. R., Hong, E. K. & Shah, V. K. (2026). TelcoAgent. arXiv. https://arxiv.org/abs/2606.19821
17. Maatouk, A., Ayed, F., Piovesan, N., De Domenico, A., Debbah, M. & Luo, Z.-Q. (2023; journal 2025). TeleQnA: A Benchmark Dataset to Assess Large Language Models Telecommunications Knowledge. IEEE Network. https://arxiv.org/abs/2310.15051
18. Nikbakht, R., Benzaghta, M. & Geraci, G. (2024). TSpec-LLM. arXiv. https://arxiv.org/abs/2406.01768
19. Karim, I., Mubasshir, K. S., Rahman, M. M. & Bertino, E. (2023). SPEC5G: A Dataset for 5G Cellular Network Protocol Analysis. Findings of IJCNLP-AACL 2023, 20–38. https://arxiv.org/abs/2301.09201
20. Yang, Z., Qi, P., Zhang, S., Bengio, Y., Cohen, W. W., Salakhutdinov, R. & Manning, C. D. (2018). HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering. Proc. EMNLP 2018, 2369–2380. https://arxiv.org/abs/1809.09600
21. Zhang, Y., Dai, H., Kozareva, Z., Smola, A. & Song, L. (2018). Variational Reasoning for Question Answering with Knowledge Graph. Proc. AAAI 2018. https://doi.org/10.1609/aaai.v32i1.12057
22. Saxena, A., Tripathi, A. & Talukdar, P. (2020). Improving Multi-hop Question Answering over Knowledge Graphs using Knowledge Base Embeddings. Proc. ACL 2020, 4498–4507. https://aclanthology.org/2020.acl-main.412/
