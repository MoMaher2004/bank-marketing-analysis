# Bank Marketing Analysis

Independent data analysis portfolio project examining term-deposit subscription patterns in historical Portuguese bank telemarketing data. The notebook covers data quality, exploratory analysis, customer segmentation, campaign KPIs, visualization and business recommendations.

## Dataset
[UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing), `bank-additional-full.csv` (41,188 original records, 21 columns including the target). See the UCI page for attribution and license, and the archive for the matching `bank-additional-names.txt` documentation. `bank-names.txt`, if included, describes a different version of the dataset.

Source: Moro, S., Cortez, P., & Rita, P. (2014). A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, 62, 22–31. https://doi.org/10.1016/j.dss.2014.03.001

## Run locally
From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The notebook reads `bank-additional-full.csv` from the repository root. Review the saved outputs and data-quality decisions before interpreting recommendations. Historical observational data does not establish causality. Exclusions can change the representativeness of the analyzed sample.
