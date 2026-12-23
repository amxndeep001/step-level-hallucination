# Detecting and Localising Process Errors in Mathematical LLM Reasoning (IEEE Overleaf Package)

1. Clone this repo, or upload it to Overleaf (**New Project → Import from GitHub**); main document: `main.tex`, compiler: **pdfLaTeX**.
2. Edit `main.tex` (title, authors, sections) and `references.bib`.
3. All figures reside in `figures/` and are referenced via `\graphicspath{{figures/}}`.

## Included Files
- `main.tex` – full IEEE two-column conference paper covering ProcessBench (1,300), zero-shot MR-GSM8K (500) & Hard2Verify (200), ProcessBench-free PRM800K (200/100 + 11,955-trajectory LoRA PRM fine-tuning) & Math-Shepherd (200/100), bidirectional cross-dataset transfer, 1.5B-to-7B verifier & probe backbone scaling across all 2,600 solutions, and 6-part multi-regime overfitting diagnostics
- `references.bib` – BibTeX references (22 entries formatted via `IEEEtran.bst`)
- `IEEEtran.cls`, `IEEEtran.bst` – official IEEE class and bibliography style (bundled for standalone compilation)
- `figures/` – publication figures (300 DPI PNG):
  - `fig1_pipeline.png` – two-stage verification & step-localisation architecture
  - `fig2_detection_auroc.png` – ProcessBench solution-level detection AUROC across splits
  - `fig3_localisation_progression.png` – step-level localisation exact/within-one progression
  - `fig4_controls_and_protocol.png` – probe validation controls & ProcessBench protocol F1
  - `fig5_ood_and_overfitting.png` – external/OOD/cross-dataset protocol F1 & multi-regime overfitting diagnostics

Code and results: https://github.com/amxndeep001/hallucination_llm (branch `second-benchmark-folder`)

Journal format: change line 1 of `main.tex` to `\documentclass[journal]{IEEEtran}`.
