# Phase 22 cross-check record — Project 68 (3GPP Telecom Knowledge Graph, Release 19)

- Worker: Phase 22 subagent (depth 2/2), parent orchestrator 0eb536b7
- Date: 8 Dec 2026
- Builder: `working/68/final/build_paper68.py` — ONE content model renders both outputs
  (python-docx for DOCX + WeasyPrint 70.0 at `~/workspace/.venv-weasyprint/bin/weasyprint`
  for PDF from the same HTML). No hand edits to either output after the build.
  The builder lives in `final/` alongside the paper, per the task and the Project 66
  precedent. The first build passed the cross-check, so no rebuild was required.
  One presentational choice was checked during writing: Table 4's note states that the
  group counts (832 + 318 + 130 = 1,280) are triples and the queries are double that
  (2,560), matching the report's group table and the audit's frequent-group H@1 count
  (0/1,664 queries = 832 triples x 2 directions).

## Deliverables (working/68/final/)

| File | Size (bytes) | Pages |
|---|---|---|
| `Project_Final_Report.docx` | 900,855 | — (Word pagination, viewer-dependent) |
| `Project_Final_Report.pdf` | 1,237,316 | 38 (A4, pdfinfo) |
| `Project_Final_Report.html` | 103,530 | intermediate, same model |
| `build_paper68.py` | — | builder (single content model) |
| `crosscheck68.py` | — | cross-check script (this record's method) |
| `phase22_crosscheck.md` | — | this file |

- Word count (content model): 14,383 words.
- Sections: 14 exactly — Title, Abstract, Keywords, 1 Introduction, 2 Related Work,
  3 Research Gap and Contributions, 4 Materials and Methodology, 5 Experimental Setup,
  6 Results, 7 Discussion, 8 Limitations and Threats to Validity, 9 Ethical Considerations,
  10 Conclusion and Future Work, References. (13 H1 headings + the Title block;
  27 H2 subsections, 7 H3 subsections.)
- Tables: 12 (all 12 captions present in the PDF text). Figures: 11 (all 11 captions
  present in the PDF text; all 11 verified 300-dpi PNGs from `final/figures/` embedded in
  both outputs — DOCX 11 inline shapes; PDF 11 image objects + 11 transparency masks
  via pdfimages).
- References: 22.

## Number verification before writing (Phase 22)

Every number was checked against `REPORT-corrected.md` (391 lines, zero placeholders,
22 references, §4.7 validation arms) and the executed final notebook
`68-final-run.ipynb` (49 code cells, exec 1–49, 0 errors, runtime 4,382.0 s) before the
paper was written. Headline, model tables, CV folds, QA table, per-group and
per-relation tables, demo, rank profile, calibration, and all seven validation arms
(S1–S7) reproduce exactly from the corrected report and the final notebook's executed
outputs; `results_summary.csv` and `qa_summary.csv` in `final/` were re-read and match
the paper's Tables 1 and 3 cell for cell.

A systematic sweep in Phase 22 compared all 655 distinct numeric tokens in the paper
against REPORT-corrected.md (Unicode minus normalised to ASCII hyphen). Only 24 tokens
were not found verbatim, all resolved:
- 9 are section cross-references (4.9, 5.3, 5.4, 5.6, 6.3, 6.4, 6.5, 6.6, 6.7 —
  "Section x.y" pointers, not results);
- 5 are staged values named only as superseded (0.0320, 0.0648, 0.2492, 0.2706, 0.28),
  each labelled "staged" / "superseded" in the paper, never presented as the project's
  numbers;
- 2 are regex artefacts of the sweep itself ("-07" from "4.8e-07", "-40" from the range
  "1-40");
- 1 is the author's email local part ("5439" in zainmushtaq5439@gmail.com);
- 1 is a direct derivation (validation queries 2,580 = 1,290 triples x 2 directions,
  stated in the Table 1 caption);
- 1 is the counterfactual mean of the rounded split values (0.0728), stated only to
  explain why the executed mean is 0.0727;
- 4 are audit-computed values verified in the audit corpus (audit seed-123 validation
  MRR 0.0723 and best epoch 30, from Phase 9+10 §13 / the audit log; scratch-test drop
  counts 542/1,290 validation and 564/1,280 test, from the Phase 12 verification log §6);
- 3 are literature values from the Phase 4 / Phase 11 audit record (MetaQA 3-hop Hits@1
  62.5%; SEM-RAG 94.1% TeleQnA / 93.8% ORAN-Bench-13K; EmbedKGQA 94.8% on 3-hop MetaQA).
No token was invented: every result number traces to REPORT-corrected.md or to the final
notebook's executed outputs, labelled as such where audit-computed.

Two paired-difference estimates for true-minus-shuffled are both carried, with their
provenance stated: the audit's -0.0013 [-0.0030, 0.0006] (Section 6.1) and the S3
in-notebook seed-7 estimate -0.0023 [-0.0046, -0.0001] (Section 6.8.1); both include or
touch zero, and the paper states the shuffled relation is indistinguishable from the true
one under either.

## DOCX-vs-PDF cross-check (method)

Text extracted from DOCX (python-docx: paragraphs + all table cells) and from PDF
(pdftotext -layout), whitespace/unicode normalised, then the occurrence count of
every key number (287 distinct numeric strings: all headline numbers, every table
cell value, all CIs, CV folds, QA counts, per-group/per-relation/per-degree values,
split and held-out-arm values, calibration and rank-profile values, dataset counts,
and the disclosed staged values) compared between the two outputs.

- Result: 0 numeric mismatches. Every key number occurs the same number of times
  in DOCX and PDF.
- 2 flagged string-count deltas, investigated and proven pdftotext line-break
  artefacts, NOT content drift (no rebuild needed):
  1. 'leakage-free split' (DOCX 4, PDF 3): the 4th PDF occurrence is the Section 10
     sentence "on a leakage-free split, with three-fold cross-validation and a measured
     extraction audit", which pdftotext wraps as "leakage-" at the end of one line and
     "free split," at the start of the next (verified in the raw extraction, lines
     1641-1642). The phrase is present in the PDF; only the extraction breaks it.
  2. 'CC BY-NC 4.0' (DOCX 11, PDF 10): two PDF occurrences are broken across lines by
     pdftotext -layout ("CC BY-" / "NC 4.0" and "CC BY-NC" / "4.0"); after whitespace
     normalisation one rejoins and the other does not (verified in the raw extraction).
     All 11 occurrences are present in the PDF.
- 'NOT SUBMITTED': DOCX 3, PDF 41 — expected: the PDF footer repeats on all 38 pages
  (38) + 3 body occurrences. (DOCX paragraph extraction does not include the footer
  text, which also carries NOT SUBMITTED.)
- 'Table 6.': DOCX 2, PDF 2 (caption + one in-text pointer; equal in both).
- All 14 section headings: 1 occurrence each in both outputs. All 12 table captions
  and all 11 figure captions: 1 occurrence each in both outputs.

## Banned-claim sweep (both outputs)

- "0.0320" / "0.2492": 1 occurrence each in both outputs, ALL in the disclosed-staged
  context ("The staged popularity values (0.0320/0.0648) and full-graph values
  (0.2492/0.2706) are superseded by the corrected values above"). Never presented as
  the project's numbers. "0.28": 1 occurrence in both outputs, in the same disclosed
  context for TF-IDF acc@5.
- "state-of-the-art": 2 occurrences in both outputs, both negated ("claims no
  state-of-the-art result", "never claims state-of-the-art"). "SOTA": 0 occurrences.
- "RE-GCN": 0 occurrences. "TLogic": 0 occurrences. "first telecom KG": 0 occurrences.
  "first QA benchmark": 0 occurrences.
- "leakage-free split": 4 occurrences in DOCX (3 in PDF text extraction, line-break
  artefact — see above). The split is leakage-free under undirected-pair grouping
  (0 pair overlap, 0 reverse leakage), with the test-selection qualification disclosed
  in Sections 5.1 and 8; the paper never calls the headline unqualified.
- "NOT SUBMITTED": DOCX 3, PDF 41 (38 footers + 3 body).
- "CC BY-NC 4.0": DOCX 11, PDF 10 in extraction (line-break artefact — see above);
  all 11 present in the PDF.
- "IEEE Access": 2 occurrences in both outputs (target venue). "Semantic Web Journal":
  2 in both (fallback). "IEEE Network": 4 in both (stretch, not attempted).
- "Kaggle Code-tab check is pending": 4 occurrences in both outputs.
- "not a telecom QA system": 2 occurrences in both outputs.

## Required statements (Abstract and Limitations)

Both present in the Abstract AND in Section 8 (Limitations), and in Section 10
(Conclusion) where the task requires it:
- The proximity finding beside every headline: relation-free proximity 0.0721 and
  shuffled relation 0.0754 against TransE 0.0741; relation labels contribute ~0.002 MRR
  (true-proximity +0.0021 [0.0008, 0.0035]; true-shuffled -0.0013 [-0.0030, 0.0006]).
- Head-self top-1 in 98.0% of tail queries (1,254/1,280) and 97.9% of head queries
  (1,253/1,280); H@1 inversion (TransE worst of the three KGE models at H@1, 0.0035 vs
  DistMult 0.0102 / ComplEx 0.0109).
- 90% NOT reached — established ONLY for the six models as configured (best bootstrap
  upper bound 0.0799; structural cap ~0.95).
- Test set already spent on selection in the original notebook (CANNOT-FIX) — disclosed
  in Sections 5.1 and 8; the corrected notebook selects by validation MRR only.
- CV is NOT an independent confirmation of the test numbers (fold validation sets
  overlap the main test set); second split 0.0646; four-split mean 0.0727 +/- 0.0061.
- S1–S7 validation arms executed: tuned PyKEEN best TransE softplus test MRR 0.0766
  (+0.0025); text-augmented blended 0.1544; relation ablation refit 0.0741; repeated
  splits mean 0.0727; held-out relations 0.0595 (n = 120) / held-out entities 0.0048
  (n = 418); QA rerun with per-question outcomes (McNemar p = 4.8e-07 / 0.0400);
  calibration (mean top-1 probability 0.0011, median rank 425).
- QA: TF-IDF win decisive at acc@1 but marginal at acc@5 (p = 0.04); first-hop failure
  (47/200); description advantage with conventions stated (157/200 case-insensitive
  audit count vs 150/200 case-sensitive notebook count; 46/55 vs 44/55; 51/55 full-string
  count); 76.8% coverage; Condition-dominated.
- Three failed dataset claims: chunks hold no text; entity mapping holds no entity
  information; licence metadata (CC BY 4.0) disagrees with README (CC BY-NC 4.0, governing).
- Venue: target IEEE Access; fallback Semantic Web Journal; stretch IEEE Network (only
  after S1, S2, S3 — all now exist as validation arms, but reported as validation
  experiments, not a telecom advance, so the stretch is not attempted).
- Residuals disclosed in Section 8: S8 Kaggle Code-tab live check (not done, needs a live
  browser); S9 Rel-13 401 live re-verification (not done, needs HF auth); inline-image
  count 0 in the executed notebook (figures are files); the four Phase 12
  reconciliations (description-count conventions; fig09 200- vs 10,000-resample CIs;
  split mean 0.0727 from unrounded values; S5 held-out relation list); test set already
  spent on selection in the original notebook (CANNOT-FIX, disclosed); no torch/PyKEEN
  in the ORIGINAL notebook environment (the S1 arm used a separately installed CPU torch
  + PyKEEN — stated).

## Citations that could not be fully verified

- Toutanova & Chen (2015): no DOI or arXiv ID was retrieved for this paper; it is cited
  without one, as in the corrected report; flagged inside the reference.
- Akrami et al. (2020): author list given as "Akrami, F., Saeef, M. S. et al." in the
  corrected report; reproduced as such; DOI verified in the corrected report.
- All other reference DOIs/URLs are as verified in REPORT-corrected.md / Phase 4. No DOI
  was constructed or invented. RE-GCN and TLogic are not cited (no verified reference).
- The bootstrap CIs, paired bootstrap differences, McNemar p-values, winner's-curse
  bound (0.0000), per-group/per-relation CIs, second-split values (0.0646, val 0.0723,
  best epoch 30) and the S3 scratch-test drop counts (542/1,290, 564/1,280) are
  audit-computed (Phases 5+6 / 9+10 / 12) and are labelled audit-computed wherever they
  appear.
