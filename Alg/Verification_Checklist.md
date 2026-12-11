# Verification Checklist — Project 68: 3GPP Release 19 Telecom Knowledge Graph

- **Project:** 68 — Link Prediction and Two-Hop Question Answering on the 3GPP Release 19 Telecom Knowledge Graph (`GSMA/telecom-kg-rel19`)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 8 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_68_3GPP_Telecom_KG/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/68/final/` (executed final notebook, Phase 22 DOCX/PDF, REPORT-corrected.md, CSVs, phase12_arms_summary.json, phase22_crosscheck.md, figures) and `~/workspace/master-research-audit/working/68/` (phase audit docs, `post_run_md5.txt`, `phase12_reexec_final_log.txt`); live project folder `~/workspace/kaggle-original/68-3gpp-telecom-kg/` for the originals check.
- **Method:** every check below was run programmatically against the Alg/ copies on 8 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; PIL for the PNGs; python-docx and `pdftotext`/`pdfinfo`/`pdfimages` for DOCX/PDF; md5/sha256 for byte-identity; CSV parser for row counts). No check result below is asserted from memory.

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `68-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4.5 |
| Cell count / types | PASS — **49 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 49 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–49 sequential, 0 error outputs**. This is the **executed** copy (the 58–66 precedent). |
| Inline images | PASS — **0 inline images** (figures are files, as in the corrected run; disclosed residual, see §4) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `43b68f7d32cd7fe47d6edece12d09b72`, identical to `working/68/final_run/68-final-run.ipynb`; size 2,475,273 bytes |
| Execution evidence | Phase 12 delivered run: `phase12_reexec_final_log.txt` — "status: SUCCESS / runtime_seconds: 4382.0 / execution_counts: [1..49] / errors: [] / kernel: python3 (venv_nb)". First attempt killed by a runtime restart at ~53 min (during S1, cell 47); recovered by a full from-scratch re-run with `run_final.py` hardened (per-cell timeout 3600 → 7200 s, per-cell checkpoint writes). See `phase12_verification_log.md`. |
| Stderr outputs | **15,350 stderr outputs, all in exec 47 (the S1 PyKEEN cell)** — tqdm training/evaluation progress bars plus 1× `TqdmWarning` (IProgress not found) and 2× torch `UserWarning` (`pin_memory` set with no accelerator). These are progress output and warnings, not errors; 0 error outputs in the notebook. Recorded, not a failure. |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (4,382.0 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The unexecuted source (`68-final.ipynb` in `working/68/final/`, 134,353 B, md5 `380a767fe57fe6e1c151128c342da34c`) was deliberately **not** shipped. |
| Last cell | PASS — final headline cell: builds `results_summary.csv` and `qa_summary.csv` from the in-notebook rows (provenance `phase12_final_run_2026-12-08: 68-final-run.ipynb (49 cells, SUCCESS, 4382.0 s)`). |

### Deliverable 2 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 239 paragraphs, 12 tables, 11 inline shapes |
| Sections | PASS — **14/14** present: Title block + 13 Heading 1s (Abstract, Keywords, 1. Introduction, 2. Related Work, 3. Research Gap and Contributions, 4. Materials and Methodology, 5. Experimental Setup, 6. Results, 7. Discussion, 8. Limitations and Threats to Validity, 9. Ethical Considerations, 10. Conclusion and Future Work, References). |
| Figures embedded | PASS — **11** inline shapes |
| Figure captions | PASS — **11/11** distinct caption numbers ("Figure 1" … "Figure 11") |
| Table captions | PASS — **12/12** distinct caption numbers ("Table 1" … "Table 12") |
| References | PASS — **22** reference-entry paragraphs ([1]–[22]) |
| Key numbers | PASS — 65-number DOCX↔PDF spot-check, 0 deltas (see §2). Headline counts in the DOCX (paragraphs + tables): 0.0741 ×32, 0.2383 ×9, 0.0035 ×18, 0.0768 ×10, 0.0596 ×7, 0.0339 ×10, 0.0766 ×7, 0.1544 ×7, 0.0721 ×10, 0.0754 ×9, 0.0646 ×10, 0.0727 ×5, 0.0888 ×4, 0.0628 ×4. |
| Licence + status | PASS — "CC BY-NC 4.0" ×11 and "CC BY 4.0" ×5 (the latter is the disclosed metadata disagreement, §2.2); "NOT SUBMITTED" ×3 in body text |
| Banned-claim sweep | PASS — see §3 (all occurrences negated or in a disclosed-correction context) |
| Byte-identical to Phase 22 DOCX | PASS — md5 `1d849ca63cb5beaa59f7dfb3bef3ae42`; size 900,855 bytes |

**Note on word counts:** the Phase 22 record is 14,383 words (content model). This phase's python-docx count is 13,859 words (paragraphs only, Python `split()`, tables not counted) — a counting-method artefact, not a content difference; the key-number counts above match the Phase 22 record exactly (see §2 for the DOCX↔PDF agreement).

### Deliverable 3 — `Project_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **38 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **11 unique embedded images** (`pdfimages -list`: 11 rows of type `image`, 11 distinct object IDs; the 11 additional `smask` entries are the images' alpha masks, not figures; rendered at 462–500 ppi) |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "10. Conclusion", References) |
| Key numbers | PASS — 65-number DOCX↔PDF spot-check, 0 deltas (see §2); every one of the 65 numbers occurs the same number of times in both outputs |
| Licence + status | PASS — "CC BY-NC 4.0" ×9 in raw extraction + 2 split across line breaks = 11 (see §2 artefact note); "NOT SUBMITTED" ×41 in extracted text (3 body + 38 running footers) |
| Banned-claim sweep | PASS — see §3 |
| Byte-identical to Phase 22 PDF | PASS — md5 `4af5ae9e9de32306ab8e5c761e2b13b4`; size 1,237,316 bytes |

**Note on word counts:** `pdftotext` on the PDF repeats the running header/footer on every page, so a raw PDF word count exceeds the DOCX count. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 4 — `graphs/` (11 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **11 PNGs** (fig01–fig11) |
| Resolution | PASS — **all 300 dpi** (PIL reports 299.9994 dpi for every file; pixel sizes 3000×1500 down to 2100×1500, fig09 3000×1800) |
| Byte-identity | PASS — **all 11 md5-identical** to the Phase 12 verified figures in `working/68/final/figures/` (and to `working/68/final_run/figures/`) |
| Figure list | fig01 entity types; fig02 relations; fig03 degree distribution; fig04 hub edges; fig05 model comparison; fig06 QA comparison; fig07 rank distribution; fig08 proximity controls; fig09 per-relation; fig10 QA first hop; fig11 second split. |

### Deliverable 5 — `REPORT-corrected.md` — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 71,727 B; 391 lines (matches the Phase 12 record exactly) |
| Byte-identical to source | PASS — md5 `1cb218e7e02e598de8e02c8dfe69b80e`, identical to `working/68/final/REPORT-corrected.md` |
| Placeholders | PASS — 0 placeholders (Phase 12 record; file byte-identical) |
| References | PASS — 22 references (Phase 12 record) |

### Deliverables 6–9 — CSVs + JSON — PASS

| File | Result |
|---|---|
| `results_summary.csv` | PASS — 1,648 B, **6 data rows + header** (6 models), provenance column present on every row; md5 `cdd0755657c056c627cf8e1edde3744f`, byte-identical to source |
| `qa_summary.csv` | PASS — 518 B, **2 data rows + header** (KG method vs TF-IDF), provenance column present on every row; md5 `56f03acbe3bd6ed71323548f0bca3234`, byte-identical to source |
| `qa_per_question.csv` | PASS — 18,536 B, **200 data rows + header** (verified with a CSV parser; `wc -l` reports 214 physical lines because some quoted fields contain embedded newlines); md5 `791234fc74dac5c01826fd92caece35d`, byte-identical to source |
| `phase12_arms_summary.json` | PASS — 4,755 B, valid JSON; headline + S1–S7 arms (S1 PyKEEN 9 configs with best softplus TransE 0.0766; S2 blended 0.1544; S3 proximity 0.0721 / shuffled 0.0754; S4 mean 0.0727; S5 held-out relations apply/contain/enable/include/involve; S6 first hop 47; S7 median rank 425); md5 `f7ba8c15a820d6c7efeb769864039814`, byte-identical to source |

### Deliverables 10–18 — Phase audit docs — PASS (all byte-identical to sources)

| File | Result |
|---|---|
| `phase2_dataset_audit.md` | PASS — 28,848 B, md5 `1b582113ade29b33cde56ea89e0daf75` |
| `phase3_code_audit.md` | PASS — 21,508 B, md5 `91c7602d4a511fedea9ddbe06833e623` |
| `phase4_novelty.md` | PASS — 92,698 B, md5 `35f4be853cad24f1fe759c6193f6ca65` |
| `phase5_6_model_validation.md` | PASS — 54,283 B, md5 `3158cfd0c16374cf2fa0aec4d4575d7e` |
| `phase7_8_graphs_consistency.md` | PASS — 61,875 B, md5 `f483e234b0ab337fa5003037247dbadf` |
| `phase9_10_domain_robustness.md` | PASS — 105,619 B, md5 `20ba1c3475f1efb9733503e42e53ee40` |
| `phase11_reviewer_simulation.md` | PASS — 118,299 B, md5 `9a893349296f0fb2ba44f8cf578d8754` |
| `phase12_verification_log.md` | PASS — 19,643 B, md5 `d5a05bc4e6c53e5a07ddbe1207fd257f` |
| `phase22_crosscheck.md` | PASS — 11,856 B, md5 `08f543f20e603e984ce09040df3adc43` (source: `working/68/final/phase22_crosscheck.md`) |

### Deliverable 19 — `README.md` — PASS

Delivery index: what each file is, headline results with their qualifications (0.0741 [0.0685, 0.0799] / 0.2383 / 0.0035; val 0.0768; CV 0.0596 ± 0.0003; popularity cleaned 0.0339; TF-IDF QA 0.11/0.275; KG QA 0.00/0.20; S1 tuned PyKEEN best test MRR 0.0766; S2 blended 0.1544; S3–S7 arms; split sensitivity; spent test set), the four Phase 12 reconciliations, licence CC BY-NC 4.0 governs (metadata CC BY 4.0 disagrees) + paper NOT SUBMITTED, target venue IEEE Access, Phase 11 MAJOR REVISION verdict, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), the deliverable-filename decision, the figures-folder name (`graphs/` per the 66 precedent), the not-shipped files, and the residuals. Headline numbers in the README were checked against the notebook/paper and the audit log. PASS.

### Deliverable 20 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **all files report OK** (see §5).

## 2. Headline numbers DOCX↔PDF (65 numbers, 0 real mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text. Minus signs were normalised (U+2212 → hyphen) before counting; the counts below are after normalisation. "1,093.8" is counted in its comma form (4/4); the bare form "1093.8" occurs 0× in both.

| Number | DOCX | PDF | Verdict |
|---|---|---|---|
| 0.0741 | 32 | 32 | OK |
| 0.0685 | 3 | 3 | OK |
| 0.0799 | 5 | 5 | OK |
| 0.2383 | 9 | 9 | OK |
| 0.0035 | 18 | 18 | OK |
| 0.0768 | 10 | 10 | OK |
| 0.0596 | 7 | 7 | OK |
| 0.0003 | 7 | 7 | OK |
| 0.0339 | 10 | 10 | OK |
| 0.0641 | 5 | 5 | OK |
| 0.0164 | 1 | 1 | OK |
| 0.0352 | 1 | 1 | OK |
| 0.2481 | 4 | 4 | OK |
| 0.2714 | 2 | 2 | OK |
| 0.11 | 16 | 16 | OK |
| 0.275 | 7 | 7 | OK |
| 0.00 | 175 | 175 | OK |
| 0.20 | 8 | 8 | OK |
| 0.0766 | 7 | 7 | OK |
| 0.2594 | 2 | 2 | OK |
| 0.0784 | 2 | 2 | OK |
| 0.1544 | 7 | 7 | OK |
| 0.4230 | 2 | 2 | OK |
| 0.1342 | 3 | 3 | OK |
| 0.3531 | 2 | 2 | OK |
| 0.0721 | 10 | 10 | OK |
| 0.0754 | 9 | 9 | OK |
| 0.0021 | 2 | 2 | OK |
| 0.0646 | 10 | 10 | OK |
| 0.0727 | 5 | 5 | OK |
| 0.0061 | 3 | 3 | OK |
| 0.0793 | 4 | 4 | OK |
| 0.0730 | 4 | 4 | OK |
| 0.0595 | 2 | 2 | OK |
| 0.0048 | 2 | 2 | OK |
| 0.0109 | 8 | 8 | OK |
| 0.1186 | 1 | 1 | OK |
| 0.1428 | 2 | 2 | OK |
| 0.0746 | 1 | 1 | OK |
| 0.0547 | 1 | 1 | OK |
| 0.0314 | 2 | 2 | OK |
| 0.0888 | 4 | 4 | OK |
| 0.0628 | 4 | 4 | OK |
| 0.0170 | 5 | 5 | OK |
| 0.0181 | 6 | 6 | OK |
| 0.0047 | 3 | 3 | OK |
| 0.0080 | 1 | 1 | OK |
| 0.0266 | 1 | 1 | OK |
| 0.0263 | 1 | 1 | OK |
| 0.0095 | 3 | 3 | OK |
| 0.0086 | 5 | 5 | OK |
| 0.6596 | 2 | 2 | OK |
| 0.0588 | 2 | 2 | OK |
| 425 | 5 | 5 | OK |
| 1,093.8 | 4 | 4 | OK |
| 0.0011 | 8 | 8 | OK |
| 0.0005 | 2 | 2 | OK |
| 0.0357 | 4 | 4 | OK |
| 0.0190 | 2 | 2 | OK |
| 0.0016 | 3 | 3 | OK |
| 0.0043 | 7 | 7 | OK |
| 0.0649 | 1 | 1 | OK |
| 0.0657 | 2 | 2 | OK |
| 0.0666 | 1 | 1 | OK |
| 0.0009 | 3 | 3 | OK |

**0 real mismatches.** This spot-check agrees with the Phase 22 cross-check (287 key numbers, 0 numeric mismatches). Two string-count deltas are proven `pdftotext` line-break artefacts, not drift (already recorded in Phase 22, re-verified here):

- **'CC BY-NC 4.0' (DOCX 11, PDF raw 9):** the PDF extraction contains "CC BY-NC" 10× plus one occurrence split as "CC BY-NC" at a line end with "4.0" on the next line (paper §2.2 area) — 10 + 1 = 11, matching the DOCX. Extraction artefact.
- **'leakage-free' (DOCX 6, PDF raw 5):** the PDF extraction contains "leakage-" 5× plus one occurrence rendered "leakagefree" where the hyphen fell at a line break (line 2156 of the extraction) — 5 + 1 = 6, matching the DOCX. Extraction artefact. (Phase 22 recorded the same artefact for the phrase 'leakage-free split', DOCX 4 vs PDF 3.)
- **'NOT SUBMITTED' (DOCX 3, PDF 41):** 38 running footers + 3 body occurrences, as Phase 22 recorded. Not a mismatch.

## 3. Banned-claim sweep

Counts are exact-phrase occurrences.

| Term | DOCX | PDF | REPORT-corrected.md | Verdict |
|---|---|---|---|---|
| "state-of-the-art" | 2 | 2 | — | All negated |
| "SOTA" | 0 | 0 | 0 | Clean |
| "RE-GCN" | 0 | 0 | 0 | Clean |
| "TLogic" | 0 | 0 | 0 | Clean |
| "leakage-free" | 6 | 5* | — | Qualified usage (leakage-free split, verified in Phase 3/5+6); see artefact note in §2 |

\* PDF raw count 5; the 6th occurrence is the "leakagefree" line-break artefact (see §2), so the true count is 6 = DOCX 6.

**Contexts (DOCX — the PDF contexts are the same sentences):**

- "state-of-the-art" ×2, both negated: (1) "claims no state-of-the-art result, compares its 0.0741 with no FB15k-237 number, and gives no deployment advice"; (2) "This paper never claims a new model, never claims state-of-the-art, never compares 0.0741 with FB15k-237 numbers, and never gives deployment advice."
- "leakage-free" ×6, all qualified: the split is leakage-free by construction (grouped by undirected pair, pair overlaps 0, reverse triples 0 — verified in Phase 3 and Phase 5+6, leakage 0/0), and the paper states the test-selection qualification beside it; the word is never used to claim the paper's conclusions are selection-free.
- Staged values (0.0320, 0.0648, 0.2492, 0.2706, 0.28) appear only as disclosed superseded values (Phase 22 record).

## 4. §4 checklist — the four Phase 12 reconciliations

- **Description counts — VERIFIED PRESENT in both paper outputs and in the corrected report.** The paper states the convention beside each number: case-insensitive audit 157/200 and 46/55 vs case-sensitive notebook 150/200 and 44/55. The README states the reconciliation.
- **fig09 error bars — VERIFIED PRESENT.** fig09 uses 200 bootstrap resamples; the §4.5 table uses 10,000. Both stated.
- **Split mean 0.0727 — VERIFIED PRESENT.** The executed S4 four-split mean (0.0727 ± 0.0061) is the value in the paper, the arms summary and this checklist; §2 counts confirm 0.0727 ×5 in both outputs.
- **S5 held-out relation list — VERIFIED PRESENT.** The executed list (apply/contain/enable/include/involve) is used in the paper and in `phase12_arms_summary.json`; the plan draft's provide/require is not used.
- **Residuals carried forward (disclosed in the paper's Section 8, not hidden):** S8 Kaggle Code-tab live check not done; S9 Rel-13 401 live re-verification not done; inline-image count 0 in the executed notebook (figures are files); the four reconciliations above; test set spent on selection (CANNOT-FIX); no torch/PyKEEN in the original notebook environment (S1 used a separately installed CPU torch + PyKEEN — stated).

## 5. Checksums and ZIP verification

- `SHA256SUMS.txt` was computed after all files in `Alg/` were final (including this checklist and the README), covering every file in `Alg/` except itself. Re-verification with `sha256sum -c SHA256SUMS.txt` from inside `Alg/`: **all files OK** (30 entries — see the audit log for the final entry count and the ZIP hash).
- ZIP (Phase 15): `~/workspace/master-research-audit/Project_68_3GPP_Telecom_KG.zip` contains the complete `Project_68_3GPP_Telecom_KG/` folder (extracts to `Project_68_3GPP_Telecom_KG/Alg/...`). The ZIP was built fresh (never appended), extracted to a temp dir and verified: all 20 deliverables present (31 files including the 11 graphs), unique entries, `testzip` OK, and `sha256sum -c SHA256SUMS.txt` re-verified **all OK** inside the extracted copy, with the extracted tree diff-identical to `Alg/`. ZIP size and SHA-256 are recorded in the audit log (they are not repeated here because this checklist is itself inside the ZIP and cannot contain the ZIP's hash of itself — the ZIP hash is in the delivery report and the audit log).
- Originals untouched: nothing under the originals tree was edited, overwritten, or deleted in Phases 13–15 (no notebook execution was performed in this phase, so no side effect could occur). Re-verified after this phase's work: `md5sum -c working/68/post_run_md5.txt` from inside the project folder — **54/54 OK, 0 FAILED**. Nothing was submitted to or modified on Kaggle or GitHub.

## 6. Excluded files

**Nothing was excluded for carrying a wrong number.** The banned-claim sweep over every shipped file (§3) returns only negations, disclaimers, and disclosed-correction contexts in the paper outputs. No shipped file carries a known-wrong number as a fact, so nothing was excluded on that ground.

**Deliberately not shipped (pattern, not a wrong number):**

| File / item | Reason |
|---|---|
| `data` symlink in `working/68/final_run/` | Points outside the delivery tree (`~/workspace/kaggle-original/68-3gpp-telecom-kg/data`); the dataset is not part of the delivery and a symlink would break outside this machine |
| Unexecuted source `68-final.ipynb` (`working/68/final/`, 134,353 B) | The executed copy is the deliverable (58–66 precedent); the source stays in `working/68/final/` |
| `build_paper68.py` | Working artefact (paper builder); stays in `working/68/final/` |
| `crosscheck68.py` | Working artefact (cross-check script); stays in `working/68/final/` |
| `Project_Final_Report.html` | Intermediate build output; stays in `working/68/final/` |
| `phase12_reexec_final_log.txt`, `phase12_reexec_final_stdout.txt` | Phase 12 execution logs; stay in `working/68/final/` |

## 7. Section 18 status recommendation — VERIFIED WITH LIMITATIONS (PROPOSED)

**Proposed label: VERIFIED WITH LIMITATIONS** (from the allowed set: VERIFIED, VERIFIED WITH LIMITATIONS, NEEDS CORRECTION, NOT VERIFIED, BLOCKED). Proposed by the Phases 13/14/15 worker; the coordinator/parent confirms the final label.

**Justification.** The work itself is verified to the full extent the audit program can verify it:

- The final notebook (49 code cells, 0 markdown, 0 comments, 0 docstrings) executes clean from a clean kernel (Phase 12, delivered run 4,382.0 s, 0 errors, 0 inline images) and the shipped executed copy is byte-identical to the Phase 12 executed notebook.
- Every headline number that can be checked reproduces exactly (Phase 3 clean-kernel re-execution, headlines exact; Phase 5+6 independent refits; Phase 12 headline reproduction table, every row matched; Phase 22 DOCX↔PDF key-number cross-check, 0 mismatches across 287 numbers; this phase's 65-number DOCX↔PDF spot-check, 0 deltas).
- All 12 MUST-FIX reviewer items were implemented; the validation redesign R1/R2 conditioned their verdicts on was executed (S1: tuned PyKEEN arm, best test MRR 0.0766; S2: text-augmented blend 0.1544; S3–S7 all executed) and its results are in the notebook, the report and the paper.
- The figures are the 300-dpi set, byte-identical to the Phase 12 verified figures.
- The licence is resolved (CC BY-NC 4.0 governs; the metadata disagreement is disclosed), unlike Projects 60/61 where the licence was the blocker.

**Why not VERIFIED:** four limitations prevent an unqualified label, and marking VERIFIED just because the notebook executes would misrepresent them:

1. **S8 Kaggle Code-tab live check not done.** The "first benchmark on this dataset" claim stands only as "first as far as search can establish" — a text fetch returned no readable content and a live browser is needed.
2. **S9 Rel-13 401 live re-verification not done.** The Rel-13 graph could not be re-verified live (needs HF auth); the cross-release comparison stays unbuilt.
3. **The test set was spent on selection (CANNOT-FIX).** The original project selected by test MRR with no validation split; the winner's-curse bound on MRR is 0.0000 and val/CV selection pick the same winner, but the procedure cannot be retroactively un-spent, and the headline's real fragility is split sensitivity (second split −0.0095), not sampling noise.
4. **Inline-image count 0.** The executed notebook carries no inline images — the figures are files. A presentation difference from the 66 precedent (19 inline PNGs), not a correctness defect, but recorded so the label is not overstated.

**Why not a lower label:** NEEDS CORRECTION would require an uncorrected defect in the deliverables — there is none (every MUST-FIX item is implemented; the residuals above are missing live checks and disclosed limitations, not wrong results in the shipped files). NOT VERIFIED / BLOCKED would misrepresent a package whose numbers, code, figures, and paper all pass QC; the missing items block *submission as a stronger paper*, not verification of the work that was done. VERIFIED WITH LIMITATIONS is the honest label: the audit is complete, the numbers are verified to the extent the data and machine allow, and the limitations that remain are disclosed in the paper's Section 8, not hidden.
