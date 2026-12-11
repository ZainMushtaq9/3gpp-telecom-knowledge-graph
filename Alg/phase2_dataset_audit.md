# Phase 2 — Dataset Authenticity & Quality Audit — Project 68: 3GPP Telecom Knowledge Graph (Release 19)

- **Date:** 8 Dec 2026 (audit run 8 Dec 2026, ~16:10–16:30 PKT)
- **Auditor:** Phase 2+3 worker (parent coordinator 0eb536b7)
- **Project folder:** `~/workspace/kaggle-original/68-3gpp-telecom-kg/`
- **Dataset:** Hugging Face `GSMA/telecom-kg-rel19` ("3GPP Rel-19 Telecom Knowledge Graph"), developed by Khalifa University Research Institute for Digital Future (KU-DF), published via GSMA Open Telco
- **Method:** independent recomputation from disk with `working/68/phase2_audit.py` (stdlib + pandas + NumPy + NetworkX, ~17 s; no download — the 303 MB dataset was already on disk). Full numeric output: `working/68/phase2_audit_results.json`. The live Hugging Face dataset page / README were fetched 8 Dec 2026 (page crawled 21 Nov 2026 07:15 UTC) and the on-disk `README.md` matches that live text. The Rel-13 sibling page did not surface in web search, so its gating was **not** re-verified live (see P2-3).
- **Verdict: PASS WITH QUALIFICATIONS — every dataset count in the report reproduces exactly from disk, the cleaning and the leakage-free split replay exactly, and the licence discrepancy is resolved (CC BY-NC 4.0 governs). But three structural facts change how the results must be read.** (1) The two headline "dataset" files are not what the dataset page says they are: the 896,453 "text chunks" contain no text at all (11,151 distinct ids reused across rows), and the 6,044-entry "entity mapping" holds no entity information (P2-1, P2-2). (2) Provenance is id-level only and can never be checked against source wording, because no 3GPP document text exists anywhere in the download (P2-4). (3) The QA set covers only 76.8% of test triples and is dominated by a single relation (P2-6). No fabrication was found in any dataset count.

## 1. Reproduction summary — every published count verified exactly

| Claim (dataset page / README / report) | Independent recomputation | Match |
|---|---|---|
| Nodes 21,540; edge instances 31,718 | Same | ✅ exact |
| Distinct triples 23,472; distinct directed pairs 22,536; distinct undirected pairs 11,268 | Same | ✅ exact |
| Duplicate triple instances 8,246 (26%); 3,374 twice; 1,034 3+ times; max multiplicity 59 | Same | ✅ exact |
| Distinct (head, relation) pairs 14,644; distinct (relation, tail) pairs 14,644; mean triples per directed pair 1.41 | Same | ✅ exact |
| Node attributes complete: 9 attributes on 21,540/21,540 nodes | Same | ✅ exact |
| 45 distinct entity types; Concept 8,894 (41.29%), Terminology 6,766 (31.41%), Technology 2,353 (10.92%), UNKNOWN 1,524 (7.08%), Signal 616 (2.86%); SEP-merged types 489 (Concept<SEP>UNKNOWN 303, Terminology<SEP>UNKNOWN 105, Technology<SEP>UNKNOWN 51); Document 223, Application 181, Attribute 149, Organization 143, Category 47, Benefit 23, Challenge 18 | Same | ✅ exact |
| Edge attributes complete for 8 fields on 31,718/31,718; conditions on 8,134; id on 7,164; empty keywords 0; empty description 26 | Same | ✅ exact |
| Edge weights: 1.0 on 30,046; 2.0 on 1,534; 3.0 on 98; 4.0 on 32; 5.0 on 4; 6.0 on 4 | Same | ✅ exact |
| 613 distinct relations; top 3 Reference 9,624 / Definition 6,966 / Condition 6,492 = 72.77%; top 10 = 81.99%; counts 0 / 401 / 93 / 90 / 29 (1 / 2–5 / 6–10 / 11–50 / >50); median 4; 479 below 10 | Same | ✅ exact |
| Degree: 0 on 14,740 (68.4%); 1 on 0; 2–9 on 5,617; 10+ on 1,183; max 9,624; mean 2.95; median 0; hubs REF 9,624, DEF 6,966, present document 458, apiRoot 426, Resource URI 364, UE 248, Simple data types 244, HTTP/2 242, Resource Definition 218, NEF 172 | Same | ✅ exact |
| 14,828 weakly connected components: 14,740 size 1; 87 size 2–8; 1 size 6,557; largest 6,557 nodes / 31,326 edges; 14,983 nodes outside it; isolated 14,740; self-loops 0 | Same | ✅ exact |
| Edges touching REF/DEF 16,590 (52.3%), only Reference/Definition; REF 4,812 in / 4,812 out; DEF 3,483 in / 3,483 out | Same | ✅ exact |
| Fully symmetric: 22,536/22,536 directed pairs have reverse (share 1.0); 11,268 both directions; 0 one-direction | Same | ✅ exact |
| created_at: nodes 1,770,153,232–1,770,237,121; edges 1,770,153,230–1,770,237,108; 23.3-hour window (2026-02-03–04); all nodes/edges Rel-19; 427 nodes with SEP-merged created_at | Same | ✅ exact |
| Name quality: `)##` 192; newline 111; `<` 84; empty source_id 172; name length 1–2: 270; length 80+: 43; entity_id ≠ raw_entity_id 747; raw_entity_id SEP 594; source_id SEP 1,481 | Same | ✅ exact |
| Node descriptions empty 7,049 (32.73%); distinct descriptions 14,297; most common "" (7,049), "3GPP TR 21.905 [1]" (25), "TR 21.905 [5]" (9), "TR 21.905 [1]" (9), "5)##" (6) | Same | ✅ exact |
| Provenance: node chunk refs 23,440, found 23,326 (99.51%), 114 missing across 25 distinct ids; edge chunk refs 32,740, found 32,536 (99.38%) | Same | ✅ exact |
| Chunks file: 896,453 rows, 0 bad/empty lines, 6 fields on all rows, text empty on ALL rows (share 1.0), 11,151 distinct chunk ids, 885,302 duplicate-id rows, all Rel-19; series 38: 256,298; 33: 148,106; 23: 103,735; 24: 98,112; 28: 62,332; 22: 59,768; 35: 53,811; 29: 41,911; 26: 37,451; 32: 13,849; 37: 11,074; 34: 3,863; 31: 3,108; 21: 1,670; 27: 1,365 | Same | ✅ exact |
| entities.json: 6,044 entries, all keys `doc-*`; entity_type / description / chunk_ids empty on 6,044/6,044; source_files populated on 6,044/6,044 (author-machine local paths) | Same | ✅ exact |
| Download 303 MB | 303,014,723 B = 303.0 MB on disk | ✅ exact |
| Cleaned graph: 12,914 triples, 4,977 nodes, 611 relations, 5,989 undirected pairs; Condition 5,642 (43.69%); 420 relations ≤ 5 triples | Same (replay §5) | ✅ exact |
| Split (seed 42, undirected-pair grouped): pairs 4,793 / 598 / 598; triples train 10,344, val 1,290, test 1,280; pair overlaps 0/0/0; reverse leakage 0/0; train relations 544/611; 64 test triples with unseen relation; 2,560 queries both directions | Same (replay §6) | ✅ exact |
| `cleaned_triples.npz` (12,914 × 3) identical to recomputed cleaning; `entities_list.json` (4,977) and `relations_list.json` (611) match recomputed lists | `np.array_equal` True; both lists match | ✅ exact |
| QA set: 200 questions built (seed 42); first 5 match the report's examples verbatim | Same (replay §7) | ✅ exact |
| Edge descriptions mention both head and tail in 342/500 (seed 42) | Independent seed-123 sample: 338/500 (67.6%) — consistent | ✅ consistent |
| Rel-19 vs Rel-13: 68% more nodes, 218% more edges | 68.3% / 218.1% | ✅ exact |

## 2. Source, organisation, and provenance

- **Source:** Hugging Face `GSMA/telecom-kg-rel19`, developed by KU-DF (authors Yang, Bariah, Lu, Debbah, 2026), published via GSMA Open Telco; underlying data are 3GPP Release 19 specifications. The on-disk copy arrived via the Hugging Face cache (`.cache/huggingface` metadata present under `data/gsma-rel19/`).
- **Files on disk (3 data files, 303 MB):** `tkg/rel19_3gpp_telecom_kg.graphml` (31,915,826 B), `chunks/rel19_text_chunks.jsonl` (207,220,421 B), `mappings/entities.json` (63,878,476 B), plus the dataset `README.md` (3,359 B). No licence file is shipped with the Rel-19 dataset itself. No 3GPP specification text is present in any file.
- **Text-chunk provenance (which 3GPP documents):** the chunk file's `ts` field identifies **364 distinct 3GPP technical specifications** (e.g. `28552-j30` = TS 28.552, `32156-j20` = TS 32.156), spread over 3GPP series 21–38, with series 38 dominant (256,298 rows, 28.6%). Every row's `source_file` is an author-machine local path (`/Users/linabarrieh/Downloads/TKG/Rel-19/<series>_series/<ts>/kv_store_text_chunks.json`), so the file records *where the chunks lived on the author's machine*, not a retrievable source. The same 11,151 chunk ids are reused across many specifications (885,302 duplicate-id rows), so a chunk id does not identify a unique piece of text even in principle. Because `text` is empty on all 896,453 rows, **no triple can be checked against the wording of its source specification** — provenance is an id-level link only (P2-4).
- **No sampling:** the notebook uses the full download; no rows are sampled or held back. The only exclusions are the five cleaning decisions (§5), applied before training.

## 3. Licence and permitted use — CC BY-NC 4.0 governs (discrepancy RESOLVED)

- **Evidence (live page, fetched 8 Dec 2026; page crawled 21 Nov 2026 07:15 UTC):**
  - YAML front matter of the dataset README: `license: cc-by-4.0`.
  - Body of the same README, "License" section: *"This dataset is released under the **Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)** license. The dataset is derived from publicly available 3GPP specifications. Users must provide appropriate attribution and may not use the dataset for commercial purposes."*
  - The on-disk `README.md` contains both statements verbatim (metadata line `license: cc-by-4.0` present; body CC BY-NC 4.0 sentence present), so the on-disk copy matches the live page.
  - The Hugging Face dataset page itself displays the metadata licence (CC BY 4.0) as the page badge while the README body says CC BY-NC 4.0 — the discrepancy is live and unresolved by the publisher.
- **Resolution:** **CC BY-NC 4.0 governs.** It is the author-written licence statement in the body of the README, and it is the more restrictive of the two. The metadata tag is most plausibly a default/wrong tag (the same `cc-by-4.0` tag appears on the duplicated mirrors). A reader who relied on the metadata alone would wrongly conclude commercial use is allowed. The report's treatment (CC BY-NC 4.0 governing, §2.2) is correct and must be kept.
- **What CC BY-NC 4.0 permits/forbids for this paper:** share and adapt the material (derivatives allowed — no ShareAlike clause), **with attribution** (to Yang, Bariah, Lu, Debbah / KU-DF / GSMA Open Telco, with a link to the licence and an indication of changes), and **non-commercial use only** — commercial use is forbidden. Research use in this paper, and publication of results/figures derived from it, is permitted with attribution. Redistributing the dataset or an adapted version commercially is forbidden; non-commercial redistribution would require attribution. The underlying 3GPP specifications remain subject to 3GPP's own terms; the README states the dataset is "derived from publicly available 3GPP specifications".
- **Caveats:** (a) this is a licence *interpretation*, not legal advice — the two statements genuinely conflict and only the publisher can remove the conflict; the paper should keep the disclosure and, if published, note that the metadata tag disagrees. (b) The README's own citation block points at `https://huggingface.co/datasets/otellm/telecom-kg-rel19` (the mirror) rather than the canonical `GSMA/telecom-kg-rel19` URL — a minor inconsistency in the publisher's README, not in this paper. (c) The mirror `otellm/telecom-kg-rel19` shows the same 303 MB size and the same file layout (chunks / kg / mappings / README.md 3.37 kB) on its live tree page; its README licence text was **not** separately fetched in this audit (no verbatim README URL for the mirror was available to this worker) — recorded as unchecked, not as confirmed.
- **No licence conflict with this audit:** no data are redistributed; the audit works on the local copy only, for non-commercial research, with attribution in the report.

## 4. The gated Rel-13 sibling graph — what the report claims vs what is on disk

| Report claim (§2.3) | Check | Status |
|---|---|---|
| Rel-13 graph `otellm/3gpp_knowledgeGraph` (Nov 2025): 12,800 nodes / 9,970 edges per its README | On-disk `data/otellm-rel13/README.md` states exactly 12,800 nodes / 9,970 edges | ✅ confirmed from on-disk README |
| Graph file is gated: download returns HTTP 401 without authorisation | **Not re-verified live in this audit.** No live browser was available to this worker, and the Rel-13 dataset page did not surface in web search results, so no download attempt could be made. On-disk state is consistent with the claim: `data/otellm-rel13/` contains only `README.md`, `LICENSE` and `.cache` — **no `.graphml` file** | ⚠️ consistent, not re-verified |
| Its LICENSE is a confidential trial licence restricted to GSMA and its members, non-commercial, non-transferable, forbidding disclosure/publication of the material and of results to third parties (clauses 4.4, 9.1, 9.2) | Verified verbatim from the on-disk `LICENSE`: §1.1–1.2 (GSMA and members only, non-commercial trial), §2.3 (no distribution/sublicensing), §4.4 (shall not disclose, publish or disseminate the Licensed Materials to any third party), §9.1 (results shared only between GSMA and Khalifa University), §9.2 (shall not disclose or publish results to any third party) | ✅ confirmed |
| Cross-release Rel-13 → Rel-19 diff therefore cannot be built or published from this side | Follows from the above: no graph file on disk, and the licence on disk forbids publishing derived results | ✅ follows |
| `otellm/telecom-kg-rel19` is the same Rel-19 dataset mirrored (identical files, `kg/` instead of `tkg/`) | Live tree page shows the same 303 MB total and the same three components (chunks / kg / mappings / README.md); file-level identity not re-verified (no download made) | ⚠️ consistent, not byte-verified |

## 5. Cleaning — replays exactly

Cleaning decisions (report §2.7), replayed independently from the GraphML:

| Step | Result |
|---|---|
| (1) Remove all edges touching REF or DEF | 16,590 edge instances removed |
| (2) Deduplicate triples | 23,472 distinct → after (1), 12,914 distinct triples remain |
| (3) Remove isolated nodes | 4,977 nodes with edges remain (from 21,540) |
| Cleaned graph | **12,914 triples, 4,977 nodes, 611 relations, 5,989 undirected pairs** — exact |
| Condition share after cleaning | 5,642 / 12,914 = 43.69% |
| Relations with ≤ 5 triples after cleaning | 420 / 611 |

- The cleaning is deterministic and order-independent for steps (1)–(3) as implemented (set-based dedup). `cleaned_triples.npz` is **byte-identical in content** to the independent recomputation (`np.array_equal` True), and `entities_list.json` / `relations_list.json` match the recomputed sorted lists exactly.
- **P2-7 (Minor):** the cleaning silently drops the lowercase relation variants. The full graph has two case-folded duplicate relation groups — `Condition` (6,492) vs `condition` (12) and `Reference` (9,624) vs `reference` (142). After cleaning, `Condition` vs `condition` survive as **two distinct relations** (5,642 + 12 triples), so 43.8% of the cleaned graph's relation mass is split across two spellings of the same relation. The 142 lowercase `reference` triples were all REF/DEF-touching and were removed by step (1). Separately, **44 cleaned relations contain a comma** (e.g. `Condition,cause`, `Condition,define`, `create,release,update`, `depend on,relate`), covering 104 cleaned triples — these read as merged keyword lists rather than single relations. Neither defect is mentioned in the report. Effect is bounded (12 + 104 triples, ~0.9% of the cleaned graph) but it means the "611 relations" count overstates the number of distinct semantic relations, and any per-relation analysis inherits the split.
- **P2-8 (Info):** 68.4% of nodes are isolated before cleaning (14,740 of 21,540) and are dropped. The cleaned graph therefore describes only 23.1% of the published nodes. The report states this plainly (§2.4, §2.7); it is a property of the dataset, not of the paper — but any claim about "the 3GPP Rel-19 graph" that is really about the cleaned 4,977-node subgraph should say so.

## 6. Split construction — pair-grouped, replays exactly, leakage-free by design

- **Split rule (notebook cell 23):** group the 12,914 cleaned triples by undirected (head, tail) pair (5,989 pairs), shuffle the pair keys with `np.random.default_rng(42)`, take the first 10% of pairs as test (598 pairs), the next 10% as validation (598 pairs), the rest as train (4,793 pairs). Triples: train 10,344, validation 1,290, test 1,280.
- **Replay (independent implementation):** every count reproduces exactly, including pair overlaps 0/0/0 and reverse-leakage 0/0.
- **Why the grouping was necessary:** the graph is fully symmetric, and the replay confirms **all 1,280 test triples have their reverse present in the full cleaned graph**. A random directed-edge split would have leaked every test triple's reverse into training. The pair grouping is the correct design and it works.
- **Unseen relations:** 544 of 611 relations appear in training; **64 test triples (5.0%) carry a relation never seen in training** and are unlearnable by construction. The report discloses this (§3.1). 383 of 611 relations have ≤ 5 training triples.
- **Imbalance (the binding property of this dataset):** one relation (Condition) carries 43.69% of cleaned triples; 420/611 relations have ≤ 5 triples; the median relation count is 4 (full graph) / the cleaned graph's relation distribution is equally skewed. Any per-relation claim must be read against this skew (Phase 10).
- **No temporal split is possible:** all nodes/edges carry release Rel-19 and `created_at` spans a single 23.3-hour extraction window (2026-02-03–04). There is no temporal signal; a time-based split cannot be constructed. The report states this (§2.4, §3.2).

## 7. The QA set (200 questions) — construction, coverage, fairness

- **Construction (notebook cell 35, replayed exactly):** permute the 1,280 test triples with `default_rng(42)`; for each test triple (head, relation 1, middle), pick a random training triple outgoing from the middle entity (middle, relation 2, answer) as the second hop; stop at 200 questions. The first 5 replayed questions match the report's examples verbatim.
- **Coverage gap (P2-6, Major):** **297 of 1,280 test triples (23.2%) have no training triple outgoing from their middle entity**, so no question can be built from them. The QA set therefore covers only **983/1,280 (76.8%) of test triples**, and the covered subset is biased toward well-connected middle entities. The report does not state this coverage limit.
- **Composition:** 186 distinct answers across 200 questions (14 answers repeat). Second-hop relation is Condition in 89/200 questions (44.5%); first-hop relation is Condition in 84/200 (42.0%). The QA benchmark is therefore dominated by a single relation, mirroring the graph's skew — the "two-hop QA" result is mostly a "Condition two-hop" result. 64 distinct second-hop relations appear.
- **Answer provenance:** every answer is the tail of a *training* triple by construction, so answers are never test-triple tails. Question text is only the head entity name plus the two relation keywords; the middle entity and the answer are never in the question.
- **TF-IDF baseline fairness:** the corpus is training-triple edge descriptions only (10,344 documents), so no test triple text is ever in the corpus — no leak. The baseline does have the disclosed information advantage: the second-hop training triple's description is in the corpus and names the answer (the independent seed-123 check finds edge descriptions mention both head and tail in 67.6% of sampled non-marker edges, consistent with the report's 68.4%). The report discloses this advantage (§4.4) and frames TF-IDF as a lower bound, not a tuned system. That framing is fair.
- **KG method fairness:** the KG method's first hop is scored with the best model and filtered against all known true tails (standard filtered evaluation); the second hop traverses training triples only. No test information is used to build the questions beyond the first hop itself, which is the task definition.

## 8. Missing values, duplicates, corruption, outliers

| Area | Finding |
|---|---|
| Missing values (graph) | No missing node attributes (9/9 on all nodes); no missing edge attributes for the 8 core fields; `conditions` present on 8,134/31,718 and `id` on 7,164/31,718 (optional fields, not missing data). Node descriptions empty on 7,049 (32.73%); 172 nodes have empty `source_id` (no provenance at all). |
| Missing values (chunks) | `text` empty on 896,453/896,453 rows — total, not partial, missingness (P2-1). All other fields present on all rows. |
| Missing values (entities.json) | `entity_type`, `description`, `chunk_ids` empty on 6,044/6,044 entries — total missingness (P2-2). |
| Duplicates | 8,246 duplicate triple instances (26.0% of edge instances); max multiplicity 59. Deduplication is a cleaning step, not data loss. Chunk file: 885,302 duplicate-id rows (98.8% of rows share an id with another row). |
| Corruption | 0 bad/empty lines in the chunks file (JSONL parses cleanly). GraphML loads cleanly as a MultiDiGraph. No corrupt rows found anywhere. |
| Outliers | Degree distribution is extreme by construction (REF 9,624, DEF 6,966; 68.4% of nodes degree 0). Edge weight 6.0 on 4 edges; weight is otherwise 1.0 on 94.7% of edges. No outliers were dropped; none needed dropping. |
| Label quality | Entity names carry extraction noise (192 `)##`, 111 newline, 84 `<`, 43 names ≥ 80 chars, 270 names of length 1–2 — mostly real abbreviations). Relation labels are free-text keywords with case variants and comma-joined lists (P2-7). 1,524 nodes (7.08%) are type UNKNOWN; 489 carry SEP-merged types. 747 nodes have `entity_id` ≠ `raw_entity_id`. |

## 9. Triple spot-check against source text (10 random cleaned triples, seed 7)

Because the chunks file holds no text, triples cannot be checked against source specifications. They were checked against their own edge descriptions instead:

| Head | Relation | Tail | Edge description (truncated) | Reading |
|---|---|---|---|---|
| Nchf_SpendingLimitControl service | Condition | Nchf_SpendingLimitControl API | `{apiRoot}/<apiName>/<apiVersion>` | Description does not mention either entity — noise |
| ECF request | triggered by | Solution #8 | ECF request is the initiating factor for Solution #8… | Coherent |
| Provisioning | include | TSCAI input Information | Provisioning involves the inclusion of TSCAI input Information… | Coherent |
| hop limit | configure | 5G ProSe Layer-3 multi-hop UE-to-UE Relay | …supports configuration of a hop limit… | Coherent |
| 6.2.3.4.1 | Condition | resource | The resource is used to monitor changes… | Head is a bare clause number |
| Access-Network-Charging-Address AVP | not forward | inter-operator interface | …should not be forwarded over an inter-operator interface | Coherent |
| UDSF | Condition | Subscription Expiry Notification | The UDSF sends the Subscription Expiry Notification… | Coherent |
| CALLED_PARTY | Condition | NOTE 1 | CALLED_PARTY is an enumeration value of MediaInitiatorFlag… | Tail is a bare note label |
| PCF | obtain | AMF | PCF obtains UE-related… information from AMF | Coherent |
| apiRoot | Condition | Table 6.1.3.2.2-1 | Resource URI includes the variable apiRoot as defined in Table 6.1.3.2.2-1 | Coherent |

7/10 are coherent restatements; 3/10 show the extraction noise the report already measures (bare clause numbers / note labels as entities, one unrelated description). Consistent with the report's sampled audit (§2.6). **The deeper point stands: no triple in this sample — or in the dataset — can be verified against the 3GPP source text, because that text is not in the download.**

## 10. Findings register (Phase 2)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| P2-1 | **Major** | The 896,453 "text chunks" contain no text: `text` is empty on all 896,453 rows; only 11,151 distinct chunk ids exist. The file is a chunk-to-specification index (364 TS documents, series 21–38), not a text corpus. A text-retrieval / RAG baseline over the chunks is impossible as specified. | §1, §2 |
| P2-2 | **Major** | The 6,044-entry "entity mapping" holds no entity information: `entity_type`, `description` and `chunk_ids` are empty on 6,044/6,044 entries; keys are `doc-*` document ids, and `source_files` holds author-machine local paths. The page claim of "6,044 unique entities" cannot be reproduced from this file. | §1, §2 |
| P2-3 | **Major** | The Rel-13 gating claim (HTTP 401) was **not re-verified live** in this audit — no live browser was available and the Rel-13 dataset page did not surface in web search. On-disk state is consistent (README + LICENSE only, no `.graphml`), and the LICENSE clauses (4.4, 9.1, 9.2) were verified verbatim from the on-disk copy, but the 401 itself rests on the build log's word. Phase 12 should either re-verify it or soften the wording to "could not be downloaded in this work". | §4 |
| P2-4 | **Major** | Provenance is id-level only and unverifiable against source wording: no 3GPP document text exists anywhere in the download; 114 node chunk refs (25 distinct ids) and 204 edge chunk refs point at ids absent from the chunks file; 172 nodes have no provenance at all (empty `source_id`). | §1, §2, §9 |
| P2-5 | **Minor** | Licence discrepancy (metadata CC BY 4.0 vs README body CC BY-NC 4.0) is **live and unresolved by the publisher** as of the 21 Nov 2026 crawl. The report's resolution (CC BY-NC 4.0 governs) is correct and must be kept, but the paper should keep the disclosure — a reader relying on the metadata badge alone would wrongly conclude commercial use is allowed. | §3 |
| P2-6 | **Major** | QA set covers only 76.8% of test triples (297/1,280 have no train second hop) and is dominated by one relation (Condition: 89/200 second hops, 84/200 first hops). The coverage limit and the single-relation dominance are not stated in the report. | §7 |
| P2-7 | **Minor** | Relation labels are noisy: `Condition` vs `condition` survive as two distinct relations (5,642 + 12 triples); 44 cleaned relations contain commas (merged keyword lists, 104 triples). The "611 relations" count overstates distinct semantic relations. Not mentioned in the report. | §5 |
| P2-8 | **Info** | The cleaned graph keeps only 23.1% of published nodes (4,977 of 21,540); 68.4% are isolated and dropped. Stated in the report; keep the framing explicit wherever "the graph" is discussed. | §5 |
| P2-9 | **Info** | Report's "only source_files is populated" for entities.json is imprecise: `entity_id` (equal to the key, 6,044 distinct) and `release` (Rel-19 on all) are also populated — but neither carries entity information. Wording fix for Phase 12. | §1 |
| P2-10 | **Info** | The README citation block points at the mirror URL (`otellm/telecom-kg-rel19`) rather than the canonical `GSMA/telecom-kg-rel19`; the mirror's own README licence text was not separately fetched. Publisher-side inconsistencies; note, do not "fix" in the paper beyond citing the canonical URL. | §3 |
| P2-11 | **Info** | "105 downloads" (report §2.4) cannot be verified from disk and did not appear in the fetched live page text. Unverifiable, immaterial. | §1 |
| P2-12 | **Info** | All headline dataset counts reproduce exactly (shapes, attributes, degree, components, symmetry, duplicates, provenance, cleaning, split, QA construction). No fabrication or arithmetic error in any dataset count. | §1 |
| P2-13 | **Info** | The split design is correct and necessary: all 1,280 test triples have their reverse in the full graph, so a random directed split would have leaked 100% of test triples. The pair grouping eliminates it (0 reverse leakage, 0 pair overlap). | §6 |

## 11. Open items for later phases

1. Phase 12/22: state the QA coverage limit (76.8%) and the Condition dominance (P2-6) in the QA section; soften or re-verify the Rel-13 401 claim (P2-3); fix the entities.json wording (P2-9); mention the relation-label noise (P2-7) in the data description.
2. Phase 4: the dataset's three failed claims (empty chunks, empty entity mapping, licence split) are properties of the *dataset*, verified here — they strengthen, not weaken, the paper's audit contribution; cite them as verified findings.
3. Phase 6: the split is leakage-free as designed, but the 64 unseen-relation test triples and the 383 relations with ≤ 5 training triples bound what any model can learn — carry these numbers into the error analysis.
4. Phase 8: keep the CC BY-NC 4.0 licence citation and the discrepancy disclosure; cite the canonical `GSMA/telecom-kg-rel19` URL, not the mirror URL in the README's citation block.

---
*Phase 2 complete. All numbers above are recomputed from disk in this audit (`phase2_audit.py`, `phase2_audit_results.json`); stored CSVs, the report and the publisher's page were used only as comparison targets, never as the source of a claimed number. The live Hugging Face README was fetched 8 Dec 2026 (crawled 21 Nov 2026) and matches the on-disk copy.*
