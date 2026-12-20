# Individual contribution statement

## 吴逸勋

Team S · Student ID 2144703 · Team identifier S

PDF content revision and LaTeX integration

GitHub: [https://github.com/wyx137/MTH321-Project3-I80-Report-Revision](https://github.com/wyx137/MTH321-Project3-I80-Report-Revision)

Revision [a3b9f8a](https://github.com/wyx137/MTH321-Project3-I80-Report-Revision/commit/a3b9f8ad05da0915fb650e48acd7856f71e1738f) · LaTeX source [report/source/main.tex](report/source/main.tex) · Revision log [REVISION_LOG.md](REVISION_LOG.md) · Baseline [d05226b](https://github.com/wyx137/MTH321-Project3-I80-Report-Revision/commit/d05226ba83941c0cdf6abd9fcd915f2e6308a385)

## Work completed

I revised the 35-page Team S report into the audited 40-page version in this repository. The reported numerical results, tables, figures and negative findings were preserved. The operations recorded in the revision commit are:

- merged all appendix material into §§1–6 and removed the appendix file and appendix headings;
- removed bold markup from headings, captions, table text and contents entries;
- rebuilt the unit-convention table around `mile`/`hour` PDE units and recorded the `ft`/`s` panel and solver conversions;
- corrected the derivation references in the stability table and the matching learning-outcome trace;
- standardised the alternating-mode stability test as a characteristic Courant-number test `c = |q'(0.2)| Δt / h ≤ 1`, distinct from the fixed-speed Rusanov bound `α Δt / h ≤ 1` (`α = v_f`);
- aligned figure captions, the `Nonlinear Lax–Wendroff` method name and the experiment-ledger notes with the text;
- rebuilt the contents, cross-references and PDF page anchors.

## Repository evidence

| Contribution | Read the work | Check the result |
|---|---|---|
| Revised 40-page PDF | [MTH321_Project3_I80_Report_FINAL_v2.pdf](report/MTH321_Project3_I80_Report_FINAL_v2.pdf) | [Commit a3b9f8a](https://github.com/wyx137/MTH321-Project3-I80-Report-Revision/commit/a3b9f8ad05da0915fb650e48acd7856f71e1738f) |
| LaTeX source | [main.tex](report/source/main.tex) | [Build notes](report/source/README_build.txt) |
| Operation log | [REVISION_LOG.md](REVISION_LOG.md) | [Verification table](REVISION_LOG.md#post-edit-verification) |
| Baseline 35-page report | [MTH321_Project3_I80_Report_FINAL.pdf](original/MTH321_Project3_I80_Report_FINAL.pdf) | [Baseline commit d05226b](https://github.com/wyx137/MTH321-Project3-I80-Report-Revision/commit/d05226ba83941c0cdf6abd9fcd915f2e6308a385) |

The revised PDF checks to 40 pages, 20 tables, 13 figures, 0 `Appendix` occurrences, 0 bold text spans, 0 undefined references, 0 overfull boxes and 0 LaTeX warnings; 64 `[TEAM-FILL: ...]` placeholders remain and there are 0 `[VERIFY-CODE: ...]` placeholders.