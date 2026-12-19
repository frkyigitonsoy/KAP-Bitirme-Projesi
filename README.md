# Stock Price Movement Prediction Using KAP Announcements

**Boğaziçi University · MIS 492 Graduation Project · January 2025**

**Authors:** Ahmet Ünlüyurt and Faruk Yiğit Önsoy

**My contribution (Faruk Yiğit Önsoy):** I was responsible for the Turkish-language sentiment analysis and the machine-learning approach, including feature engineering, Random Forest modeling, hyperparameter tuning and evaluation. This repository highlights my work on that research pipeline.

## Project summary

This project investigates whether financial disclosures published on Türkiye's Public Disclosure Platform (KAP) contain useful signals for predicting short-term movements in banking stocks. It combines Turkish-language financial text analysis with historical market and macroeconomic features, then evaluates machine-learning models over three-day and seven-day prediction horizons.

The research addresses a practical question: **Can structured market indicators and the sentiment of public corporate disclosures improve direction-of-movement classification?**

## Research design

| Component | Scope |
| --- | --- |
| Observation period | 2019–2023 |
| Banking stocks | Garanti BBVA, İş Bankası and Yapı Kredi |
| Text inputs | KAP corporate disclosures |
| Structured inputs | Stock and banking-index trends, USD/TRY, TLREF, gold-price trends, inflation |
| Target | Negative, neutral or positive movement; ±1% threshold |
| Models | Random Forest classifiers for 3-day and 7-day horizons |
| Evaluation | Five held-out folds; randomized hyperparameter search; macro-averaged precision, recall and F1 |

## Methodology

1. **Collect and preprocess data:** Compile KAP disclosures and align them with historical financial indicators.
2. **Extract sentiment:** Score Turkish-language announcement text using a sentiment lexicon and preprocessing pipeline.
3. **Engineer features:** Compute stock/index trends and incorporate macroeconomic indicators.
4. **Assemble modeling data:** Join disclosure sentiment, numerical predictors and movement labels.
5. **Train and tune:** Fit class-weighted Random Forest classifiers with randomized hyperparameter search across five folds.
6. **Evaluate:** Compare accuracy, macro precision, macro recall, macro F1 and feature importance across the horizons.

## Results

The following are the unweighted means across the five folds in the **saved cross-validation workbooks**.

| Horizon | Accuracy | Macro precision | Macro recall | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| 3 days | 62.09% | 60.69% | 56.57% | 57.10% |
| 7 days | 65.43% | 63.64% | 57.25% | 58.46% |

The seven-day model achieved higher average accuracy in these saved results. The feature-importance workbooks rank five-day gold-price changes highest in both horizons, illustrating the relevance of market and macroeconomic context. Sentiment was included as a feature, but feature importance alone does not establish a causal effect.

> **Results note:** The original executive summary and final report cite approximately 62% and 68% accuracy. The archived fold-level workbooks yield 62.09% and 65.43% when averaged directly. The table above reports the reproducible arithmetic of those workbooks rather than treating the differing seven-day figures as equivalent. The notebooks have not been independently re-executed during publication.

### Feature importance

![Three-day Random Forest feature importance](DATASETS/Random%20Forest%20Outputs/3day%20Model/1%25%20Es%CC%A7ik/feature_importances_plot_3day.png)

*Source: original three-day model output; feature importance is model-specific, not causal.*

## Repository guide

| File or folder | Contents |
| --- | --- |
| [Feature engineering notebook](Features.ipynb) | Turkish sentiment processing and financial feature engineering |
| [Data integration notebook](DATASETS/Dataframe%20Merge.ipynb) | Consolidation of features and model labels |
| [3-day model notebook](DATASETS/Random%20Forest_3day.ipynb) | Random Forest training, tuning and evaluation |
| [7-day model notebook](DATASETS/Random%20Forest_7day.ipynb) | Random Forest training, tuning and evaluation |
| [Cross-validation datasets](DATASETS/K-Fold%20Cross%20Validation%20DataSets) | Model-ready train/test fold spreadsheets |
| [Model outputs](DATASETS/Random%20Forest%20Outputs) | Saved evaluation metrics, predictions and feature-importance plots |
| [Executive summary](docs/Executive-Summary.docx) | Original research overview |
| [Final report](docs/Final-Report.docx) | Original co-authored academic project report; the README focuses on my individual research contribution |

## Running the notebooks

Use a Python environment with the packages in `requirements.txt`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

The notebooks are preserved from the original project, with saved execution outputs cleared. Some original file paths need adjustment to your working directory, and the feature-generation workflow requires external source data and lexicons that are not redistributed here. The model-ready fold datasets and saved output files support inspection of the completed experiments. Dependency versions were not recorded, so this is an academic archive rather than a tested one-command reproduction.

## Limitations and future work

- Turkish financial sentiment lexicons have limited coverage of specialized corporate language.
- Random Forest importance indicates model usage of a feature, not causal influence.
- Historical fold-validation performance should not be interpreted as evidence of prospective live trading returns; future work should include strictly time-ordered out-of-sample evaluation.
- A potential next step is combining domain-specific Turkish text representations with robust quantitative modeling.

## Publication scope

This public portfolio archive omits unrelated account exports, cache files, duplicate drafts, bundled third-party example code, source market datasets, raw disclosure documents and external lexicon resources pending redistribution review. No open-source license has been selected.
