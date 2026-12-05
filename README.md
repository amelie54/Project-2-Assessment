# Project-2-Assessment
Cancer Genomes Assessment
# TCGA Capstone Project — `RPS27L` in Prostate Adenocarcinoma (`PRAD`)

## Project Question
Does RPS27L respond to TP53 loss in prostate adenocarcinoma (PRAD) both in terms of its expression across TCGA cancer types and tumour vs. normal samples, and specifically between TP53-mutant and TP53 wild type tumours?

## Assigned Variant & Cohort
- **Gene:** RPS27L
- **Cancer Type:** PRAD (Prostate Adenocarcinoma)
- **Cleaned Cohort Summary (PRAD):** 495 patients across 548 samples (496 tumour, 52 normal; median follow up 2.5 years; 10 deceased)

## How to Run the Notebooks
1. Copy or open the repository (tcga-capstone-2026 / your project repo) in **Google Colab** or **VS Code** with a Python 3 environment (numpy, pandas, matplotlib, scipy).
2. Open **Notebook 01** and **Notebook 02** and run cells in order from top to bottom (setting STUDENT_ID = "at735" where prompted in Notebook 02).
3. After any edits, run **Runtime → Restart and run all** (Colab) or **Kernel → Restart & Run All** (VS Code) so all self-checks, statistical comparisons, and plots execute cleanly from scratch before committing to GitHub.

## Conclusion
RPS27L is lower in TP53-mutant prostate adenocarcinoma, median difference -0.51 on the log2 scale, p = 2.12e-13 — consistent with RPS27L being switched on by p53, and losing that switch when p53 is lost.
