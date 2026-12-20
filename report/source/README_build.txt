Build instructions
1. Run at this folder: pdflatex -interaction=nonstopmode main.tex (run three times from a clean checkout, or until the log reports no changed labels and no undefined references).
2. All figures are in figures/; no shell escape is needed.
3. Replace every [TEAM-FILL: ...] placeholder before submission (search for \teamfill in the .tex files). The report has no functional dependency on placeholder content.
4. Files: main.tex, sec1.tex, sec2.tex, sec34.tex, sec47.tex, sec57.tex, biblio.tex, and figures/. There is no appendix file; the contribution statements, claim audit, source record, experiment ledger and traceability table are integrated into Sections 3-6.
5. Headings, captions, contents entries and table text use regular weight; do not reintroduce \textbf or bold section fonts.