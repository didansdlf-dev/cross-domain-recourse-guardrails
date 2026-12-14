# Auditable Algorithmic Recourse for Knowledge-Based Credit Decision Support

This repository contains the code, analysis notebooks, and manuscript source for the
paper "Auditable Algorithmic Recourse for Knowledge-Based Credit Decision Support:
Reliability Metrics and Constraint Guardrails Across Lending Contexts" (prepared for
Knowledge-Based Systems).

> Anonymized for double-blind review. Author names, affiliations, and the target
> journal are withheld in the blinded manuscript. This repository contains no
> identifying metadata. The manuscript cites the authors' own prior work through an
> anonymized placeholder that must be restored in the camera-ready version.

## Overview

The study extends a constraint-embedded counterfactual-explanation (CFE) recourse
framework ("risk guardrails") beyond its original two-dataset validation. It embeds
three financial-risk constraints, namely immutability, logical consistency, and an
action-cost bound, into the CFE objective and evaluates recourse reliability with two
complementary metrics (the Pathway Reliable Recourse Rate and the Borrower Reliable
Recourse Rate) across six benchmarks.

The methodological claim is that reliability is engineered at the constraint layer and
is independent of the counterfactual generator underneath it: the guardrails can be
placed on top of any generation method and make recourse feasibility a specifiable,
measurable, and auditable control rather than a property of a chosen algorithm.

- Transferability. The guardrail architecture is replicated on three additional
  binary retail-credit datasets, confirming two core properties: immutability
  eliminates immutable-variable violations, and full guardrails yield the highest
  Pathway Reliable Recourse Rate. With the two datasets from the original validation,
  this spans five lending contexts.
- Competing-method comparison. Full guardrails are benchmarked against four unguarded
  recourse generators (DiCE random, DiCE genetic, DiCE kd-tree, and a
  nearest-counterfactual baseline) under identical reliability metrics.
- Cross-design (generator independence). The identical guardrails are applied on top
  of three different generators (DiCE random, genetic, and kd-tree) and scored under
  the same metrics. The Violation Rate is driven to zero on every generator and every
  dataset, while the Pathway Reliable Recourse Rate recovers from below two percent
  (unguarded genetic and kd-tree) to between 83% and 96%. The generator governs reach,
  not reliability.
- Ordinal recourse (methodological extension). Recourse is reframed from binary
  approval to a crossing of the investment-grade boundary on corporate credit
  ratings, showing the framework transfers to a graded setting without architectural
  change.
- Equity (exploratory auxiliary analysis). Using two standard fairness benchmarks as
  methodological probes, recourse-accessibility gaps are decomposed into a
  decision-boundary-distance component and a residual, and a risk-stratified
  actionability threshold is evaluated. This is presented as a proof of concept rather
  than a validated fairness result.

## Repository structure

```
.
├── data/                 # Input datasets (see "Data" below)
├── notebooks/            # Single-cell, self-contained analysis notebooks
│   ├── 00_setup_and_data_profiling.ipynb
│   ├── 01_rq2_corporate_ordinal_recourse.ipynb
│   ├── 02_rq1_retail_transferability.ipynb
│   ├── 03_rq3_fairness_stratified_thresholds.ipynb
│   ├── 04_rq1b_competing_method_comparison.ipynb
│   └── 05_rq1c_crossdesign_guardrail_transfer.ipynb   # NEW: generator-independence
├── results/
│   ├── figures/          # Grayscale figures (PNG + PDF, 600 dpi)
│   └── tables/           # Result tables (CSV), including table_05_crossdesign_*
├── paper/                # Manuscript source (elsarticle)
│   ├── main.tex          # Blinded manuscript (no author information)
│   ├── appendix.tex      # Appendix, included by main.tex
│   ├── table_baseline_comparison.tex  # Competing-method table, input by main.tex
│   ├── table_crossdesign.tex          # NEW: cross-design table, input by main.tex
│   ├── supplementary.tex # Supplementary material (methods, per-seed table, figure)
│   ├── sup_perseed_table.tex          # Per-seed longtable, input by supplementary.tex
│   ├── references.bib    # Bibliography (author-year)
│   ├── title_page.tex    # Separate title page (author information; submit separately)
│   ├── highlights.tex    # Research highlights (submit separately)
│   └── figures/          # PDF figures used by the manuscript and supplement
├── requirements.txt
└── README.md
```

Each notebook is self-contained in a single code cell with English comments, and
begins with a comment naming the notebook. Figures are produced in grayscale
(seaborn), saved as both PNG and PDF at 600 dpi without captions. Absolute file paths
are not printed, for anonymity.

## Reproducibility

- Python 3.10 or later.
- Fixed primary seed (42) and five-seed bootstrap `{42, 123, 456, 789, 2024}`,
  applied to all analyses including the cross-design and the equity analysis.
- XGBoost base classifiers under a common fixed hyperparameter configuration (held
  constant across datasets and seeds; no per-dataset tuning), so that differences in
  guardrail behavior cannot be attributed to model selection.
- DiCE for counterfactual generation (random search in the main analyses; random,
  genetic, and kd-tree in the cross-design), four pathways per case.
- 80/20 stratified train/test split; a ±20% action-cost window for continuous
  features, with an absolute ±1-step window for ordinal, zero-floor features.
- The equity accessibility measure uses a fast per-feature perturbation of the
  actionable variables rather than full counterfactual search, for tractability over
  the large fairness-benchmark populations.

### Cross-design note (notebook 05)

For credit_risk and gmsc, all three generators run on the full rejected population
over five seeds. For taiwan, whose six-dimensional ordinal repayment space makes
genetic search computationally prohibitive, the random and kd-tree arms run on a
250-borrower sample per seed; the guardrailed random arm reproduces the
full-population pattern. To run the taiwan genetic arm on adequate hardware, add
`"genetic"` to that dataset's generator list in the notebook and remove the sample
cap. The guardrailed kd-tree arm attains a zero Violation Rate but a low Borrower
Reliable Recourse Rate, because kd-tree returns training points that rarely fall
inside the per-borrower window and so seldom yields an in-range pathway; this
illustrates that the guardrails control reliability while the generator governs reach.

### Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### Run

Run the notebooks in order from the `notebooks/` directory (notebook `00` first):

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 00_setup_and_data_profiling.ipynb
jupyter nbconvert --to notebook --execute --inplace 01_rq2_corporate_ordinal_recourse.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_rq1_retail_transferability.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_rq3_fairness_stratified_thresholds.ipynb
jupyter nbconvert --to notebook --execute --inplace 04_rq1b_competing_method_comparison.ipynb
jupyter nbconvert --to notebook --execute --inplace 05_rq1c_crossdesign_guardrail_transfer.ipynb
```

Notebook `05` is run from the repository root (it reads `data/` and writes
`results/tables/`); the others are run from `notebooks/`. All tables and figures are
written under `results/`. The cross-design writes
`results/tables/table_05_crossdesign_perseed.csv` and
`results/tables/table_05_crossdesign_summary.csv`.

### Building the manuscript

```bash
cd paper
pdflatex main        # elsarticle.cls is provided by Overleaf / TeX Live
bibtex   main
pdflatex main
pdflatex main
```

The title page (`title_page.tex`) is compiled separately and submitted as its own
document, so that `main.pdf` remains blinded.

## Data

Place the following files in `data/` (all are public benchmarks):

| File | Role | Target |
|------|------|--------|
| `credit_risk_dataset.csv` | Retail credit (transferability) | binary default |
| `taiwan_raw.parquet` | Credit-card default (transferability) | binary default |
| `gmsc_raw.parquet` | Give Me Some Credit (transferability) | binary default |
| `corporate_rating.csv` | Corporate ratings (ordinal recourse) | multi-grade rating |
| `adult_raw.parquet` | Fairness probe (equity) | binary income |
| `compas_two_years.csv` | Fairness probe (equity) | binary recidivism |

Note. The `adult`, `taiwan`, and `gmsc` files may carry auxiliary columns (for
example `VIP`, `SEX_STD`, `EDU_STD`) that are not part of the original benchmarks; the
notebooks drop these before modeling. `AGE_YEARS` is a genuine age field in GMSC but a
synthetic duplicate in the other files, and is handled per dataset.

The `adult` and `compas` datasets are used solely as methodological fairness probes,
not as credit-scoring applications.

## Use of generative AI

During the preparation of the manuscript, the authors used Claude Opus 4.8 (Anthropic)
solely as an English-language editing aid, to check and improve grammar and
readability. The authors reviewed and edited all content and take full responsibility
for the work.

## License

Released for review and reproducibility purposes. See repository settings for license
terms.
