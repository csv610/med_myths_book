# Medical Myths

**Evidence-Based Questions and Answers**  
By Chaman Singh Verma

This repository contains the LaTeX source for *Medical Myths*, an educational reference that examines common health claims and explains what the evidence supports, what remains uncertain, and when readers should seek professional care. The manuscript includes a collection of widely circulated medical claims, a collection focused on beliefs associated with parts of India, and chapters on marketing, alternative medicine, Asian food and medicine, and claims spread by health professionals. It also contains appendices describing evidence verification and possible dataset and model-training workflows.

Each entry has a stable ID and presents the claim, an evidence status (`False`, `True`, or `Uncertain`), an explanation, and practical guidance. These labels describe the claim as stated; they are not judgments about people or communities.

## Medical disclaimer

This book is for education and is not a substitute for clinical examination, diagnosis, or individualized medical advice. Do not use an entry on its own to start, stop, or change a medicine, vaccine, supplement, diet, or treatment. For urgent symptoms, seek local emergency care. Medical recommendations change, so consult a qualified clinician and current public-health or professional guidance.

## Repository contents

- `med_myths.tex` — main manuscript, including its bibliography.
- `indian_myths.tex` — Indian Myths chapter, included by the main manuscript.
- `med_myths.pdf` — compiled book, when generated locally; the PDF may not be tracked in Git.

## Build the PDF

Install a LaTeX distribution such as TeX Live or MacTeX with the packages used by the manuscript (`geometry`, `hyperref`, `enumitem`, `amsmath`, `lmodern`, and `xurl`). From the repository root, run `pdflatex` twice so the table of contents and cross-references are resolved:

```sh
pdflatex -interaction=nonstopmode -halt-on-error med_myths.tex
pdflatex -interaction=nonstopmode -halt-on-error med_myths.tex
```

The resulting book is `med_myths.pdf`. LaTeX auxiliary files such as `.aux`, `.log`, `.out`, and `.toc` are build artifacts and do not need to be committed.

## Updating the manuscript

Keep entry IDs stable when editing an existing entry, and ensure citations resolve to bibliography items in `med_myths.tex`. Rebuild the PDF after changes to check that the source compiles and references are current. Because this is medical content, factual and safety claims should be checked against the cited evidence and current guidance before publication.

## License and reuse

No license is specified in this repository. Until one is added, do not assume that the content is available for reuse or redistribution.
