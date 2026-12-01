# MangaDex Data Analysis

**University group project · 2026**  
**Team:** Aigerim Sagymbayeva and Jiaerken Aigeremu

## Question

How do manga entries in the MangaDex catalog differ in their characteristics, and how well can their metadata help predict whether a title is **completed** or **ongoing**?

## Data

- **Source:** [MangaDex API](https://api.mangadex.org/)
- **One row:** One manga entry in the MangaDex catalog
- **Original data:** 25,483 rows and 22 columns
- **After cleaning:** 25,479 rows
- **Variables:** Original language, publication status, genre tags, publication year, chapter and volume information, and other catalog metadata

The data were collected through the API and are included as [`mangadex_raw.csv`](mangadex_raw.csv). Some metadata, especially chapter and volume counts, are frequently missing; this affects which comparisons can be made reliably.

## Method

We cleaned the records, engineered features, explored distributions and relationships, and used statistical tests to examine differences in the catalog. We also applied **ARIMA and exponential smoothing (ETS)** to monthly catalog-entry counts because they are time-series methods suited to comparing alternative forecasts.

For the reconstructed analysis, a **Random Forest classifier** was trained to predict *completed* versus *ongoing* status from manga metadata. It can capture nonlinear patterns and combinations of categorical and numeric features. The notebook compares its test accuracy with a majority-class baseline.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, and scikit-learn.

## Main result

The newly trained Random Forest achieved **73.2% test accuracy**, compared with **54.7%** for the majority-class baseline, on 6,014 test records. The confusion matrix shows that it correctly classified 2,579 completed titles and 1,824 ongoing titles, while misclassifying 1,611 titles overall. This result demonstrates some predictive value in the available metadata, but does not mean completion status can be identified perfectly.

![Confusion matrix showing predictions for ongoing and completed manga](images/completion_confusion_matrix.png)

*Confusion matrix from the reconstructed Random Forest analysis; rows show actual status and columns show predicted status.*

## What I learned

This project strengthened my experience in working with API data, cleaning inconsistent metadata, and connecting exploratory analysis to statistical modeling. It also showed me why checking missing values and comparing models against a simple baseline matter when interpreting results.

## Files and reproducibility

| File | Description |
| --- | --- |
| [`mangadex_complete_analysis.ipynb`](mangadex_complete_analysis.ipynb) | Analysis notebook with code, explanations, graphs, and model evaluation |
| [`mangadex_raw.csv`](mangadex_raw.csv) | Dataset used by the notebook |
| [`Gagalings_presentation.pdf`](Gagalings_presentation.pdf) | Original group presentation |
| `images/completion_confusion_matrix.png` | Key result plot displayed above |

To reproduce the analysis, place the notebook and CSV together, install its imported Python packages, and run the notebook from top to bottom. The original scraping code is retained in the appendix but disabled by default, so the analysis uses the included CSV rather than querying MangaDex again.

**Note on reconstruction:** The original group's presentation and the preserved CSV were used to rebuild the analysis notebook because the full original analysis code was unavailable. The **73.2% Random Forest result is from the newly reconstructed analysis**, not the **68.6%** result reported in the original presentation. Other figures may also differ, so the notebook documents these differences rather than presenting them as identical experiments.
