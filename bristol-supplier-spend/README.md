# Bristol supplier spend

Applied audit analytics project based on public supplier payment data from Bristol City Council.

## Summary

This project analyzes supplier payments over £500 to build a practical review workflow around:

- spend concentration
- repeated payment patterns
- supplier-relative outliers
- risk-based prioritization

It is designed as an explainable case study aligned with audit, accounting, and financial data analysis.

## Dataset

Source:
- https://www.data.gov.uk/dataset/2dd91623-cbbc-4837-ba9f-1cfd1f38bb07/local-authority-spend-over-500-bristol-city-council

Working files used in the analysis:
- December 2025
- January 2026
- February 2026

Fields used include:
- supplier name
- amount
- payment date
- transaction number
- description fields

## Main questions

- Which suppliers concentrate the largest share of spend?
- Which payment patterns deserve review?
- Which transactions are unusual relative to supplier history?
- Can an explainable risk score help prioritize review work?

## Contents

```text
bristol-supplier-spend/
├─ README.md
├─ notebooks/
│  └─ bristol_supplier_spend_analysis.ipynb
├─ data/
│  └─ README.md
├─ outputs/
│  ├─ bristol-top-suppliers.png
│  ├─ bristol-top-categories.png
│  └─ bristol-risk-distribution.png
├─ pyproject.toml
└─ uv.lock
```

## Results included

The notebook includes:

- data cleaning and filtering
- supplier concentration analysis
- spend category analysis
- repeated payment pattern checks
- supplier-relative outlier analysis
- Benford-style first digit review
- rules-based risk scoring

## How to run

From this project directory:

```bash
uv sync
uv run jupyter notebook
```

Then open:

- `notebooks/bristol_supplier_spend_analysis.ipynb`

## Outputs

Exported charts are stored in:

- `outputs/`

These images can be reused in portfolio pages, README files, or project write-ups.

## Related links

- Portfolio write-up: https://frossi.dev/en/blog/audit-analytics-on-supplier-payments-bristol-supplier-spend-review/
- Spanish write-up: https://frossi.dev/es/blog/analitica-de-auditoria-sobre-pagos-a-proveedores-revision-de-supplier-spend-de-bristol/
