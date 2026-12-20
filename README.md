# MTH321 Project 3 — I-80 Report Revision

Individual record of 吴逸勋's PDF-content revision of the Team S MTH321 Project 3 report on traffic flow on I-80.

- Revised report: [MTH321_Project3_I80_Report_FINAL_v2.pdf](report/MTH321_Project3_I80_Report_FINAL_v2.pdf) — 40 pages (title page plus 39 printed pages)
- LaTeX source: [report/source/main.tex](report/source/main.tex) — 7 `.tex` files and 12 figures
- Revision log: [REVISION_LOG.md](REVISION_LOG.md)
- Individual contribution statement: [CONTRIBUTION.md](CONTRIBUTION.md)
- Baseline snapshot: [original 35-page report](original/MTH321_Project3_I80_Report_FINAL.pdf)

## Scope of the revision

The numerical core, tables, figures and negative findings of the report were preserved. The revision merged all appendix material into the main text and removed the appendix section, removed bold markup throughout, rebuilt the unit-convention table, corrected the stability-table and learning-outcome cross-references, made the alternating-mode stability test an explicit characteristic Courant-number test, aligned captions and method names with the text, and rebuilt the contents and cross-references.

Checked properties of the revised PDF:

| Check | Result |
|---|---:|
| Pages | 40 (title page plus 39 printed pages) |
| Numbered tables | 20 |
| Numbered figures | 13 |
| `Appendix` occurrences | 0 |
| Bold text spans in PDF | 0 |
| `\textbf` or `\bfseries` commands | 0 |
| Undefined references / overfull boxes / LaTeX warnings | 0 / 0 / 0 |
| `[TEAM-FILL: ...]` placeholders | 64 |
| `[VERIFY-CODE: ...]` placeholders | 0 |

## Build

```text
cd report/source
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Run three times from a clean checkout, or until the log reports no changed labels and no undefined references. All figures are in `report/source/figures/`; no shell escape is needed. Replace every `[TEAM-FILL: ...]` placeholder before submission.