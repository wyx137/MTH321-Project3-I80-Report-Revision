# PDF revision log

- Baseline: `original/MTH321_Project3_I80_Report_FINAL.pdf` — 35 pages
- Revised output: `report/MTH321_Project3_I80_Report_FINAL_v2.pdf` — 40 PDF pages (title page plus 39 printed pages)
- Source: `report/source/` — `main.tex`, `sec1.tex`, `sec2.tex`, `sec34.tex`, `sec47.tex`, `sec57.tex`, `biblio.tex`, `README_build.txt` and 12 figure files
- Scope: no reported numerical value was changed and no stated limitation was removed

## Operations on the PDF content

1. Front matter and pagination. Rebuilt the contents after all edits so the contents, abstract, section references and page numbers agree with the 40-page revised PDF. The title page and student-detail fields keep `[TEAM-FILL: ...]` placeholders where team facts are unavailable.

2. Appendix integration and removal. Moved the former appendix material into the main sections and deleted the appendix file and appendix headings: contribution statements and handover record into §6.5; shock mass check into §4.1; AI claim audit and challenge checks into §6.3–§6.4; NGSIM I-80 source record into §4.5; experiment ledger, claim–evidence matrix and learning-outcome traceability into §3.

3. Content and argument. Kept the verified numerical core, all tables, all figures and the honest negative findings. Updated wording so the text distinguishes primary and secondary quantities of interest, identifies the reduced-model limits, gives the seven formulation-gate answers, records Q0–Q2 and ends the main text with the labelled next decisive question.

4. Units and dimensional consistency. Rebuilt the unit-convention table around the PDE system in `mile` and `hour` (`veh/mi`, `veh/h`, `veh/(mi·h)`) and recorded the `ft`/`s` panel and solver conversions. Corrected the `Derived in` references in the stability table to point to the derivations in §2.1 and §2.2 rather than §2.3, and corrected the matching learning-outcome references.

5. Stability wording. Standardised the alternating-mode test as a characteristic Courant-number test `c = |q'(0.2)| Δt / h` with threshold `|c| ≤ 1`, explicitly distinct from the fixed-speed Rusanov bound `α Δt / h ≤ 1` with `α = v_f`. The original values `0.8000`, `1.2000`, `0.044` and `12.84` were retained.

6. Captions, naming and ledger notes. Aligned figure captions with the compared schemes, used the full name `Nonlinear Lax–Wendroff` in the method table, and clarified the E8 and E10 notes in the experiment ledger. No experiment result was altered.

7. Typography. Removed bold markup throughout: headings, captions, table text and contents entries use regular weight. No `\textbf` or `\bfseries` command remains in the source and the PDF has 0 bold text spans.

8. Reproducibility and cross-references. Rebuilt the table of contents and all cross-references after editing; fixed the duplicate PDF page anchor caused by the title page; kept the existing figure files and source build instructions. The final LaTeX log has 0 undefined references, 0 overfull boxes and 0 LaTeX warnings.

## Post-edit verification

| Check | Baseline | Revised |
|---|---:|---:|
| PDF pages | 35 | 40 |
| Bold text spans in PDF | 53 | 0 |
| Numbered tables | 9 | 20 |
| Numbered figures | 5 | 13 |
| `Appendix` occurrences in PDF text | 0 | 0 |
| `\textbf` or `\bfseries` in source | — | 0 |
| `[TEAM-FILL: ...]` placeholders | — | 64 |
| `[VERIFY-CODE: ...]` placeholders | — | 0 |
| Undefined references / overfull boxes / LaTeX warnings | — | 0 / 0 / 0 |

## Build check

The revised PDF was produced from `report/source/main.tex` with `pdflatex -interaction=nonstopmode -halt-on-error main.tex`. A clean extraction build was run to settle labels; the generated PDF matched the revised report text and page count. The cover, title page and all figures are included; no external data are needed to compile.