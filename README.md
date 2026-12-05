# PS-project-Predicting-a-Film-s-Box-Office-Failure

# Statistical Research Project

## Team Members
- Maria-Daryna Zahariuk
- Yuliana Ivanchenko
- Artem Serhiychuk

## Research Topic
Predicting a Film's Box Office Failure (Flop Prediction)

## Research Goal
Identify film characteristics associated with box office failure and check whether logistic regression, using only information available before release, can distinguish films at risk of failure on held-out data.

## Dataset
- Sources: [TMDB 5000](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?resource=download) · [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset?select=movies_metadata.csv) · [IMDb Movies](https://www.kaggle.com/datasets/elvinrustam/imdb-movies-dataset) · [Popular TMDB (1,000 records)](https://www.kaggle.com/datasets/ursmaheshj/top-10000-popular-movies-tmdb-05-2023) · [Hollywood Hits and Flops](https://www.kaggle.com/datasets/sujaykapadnis/hollywood-hits-and-flops-2007-2023)
- Variables: film title, release year and date, genres, worldwide gross, production budget, runtime, production companies, director, writer, actors, IMDb rating (descriptive only, not used for prediction), plus derived variables: gross-to-budget ratio, failure indicator, horror indicator, release month.

## Hypotheses
1. **H1.** Horror films have a different probability of box office failure from non-horror films.
2. **H2.** Box office failure is associated with the month of theatrical release.

## Methodology
- Descriptive statistics and visualization (`film.ipynb`)
- Hypothesis testing (`hypothesis_testing.ipynb`), significance level 0.05. Two types of tests are used:
  - **z-test**: two-proportion z-test for H1 and post-hoc month comparisons; Wald z-test for logistic regression coefficients
  - **Pearson chi-square test of independence** for H2
- Each test is written in five steps: data, hypotheses, test statistic, rejection region, p-value
- Sensitivity checks: stricter failure definition (gross < budget) and tests inside budget quartiles with Bonferroni correction
- Logistic regression classifier with a stratified 75/25 train/test split, compared with a majority class baseline and a budget-only model

## Main Results
| Test | Result |
|---|---|
| H1, two-proportion z-test | Horror films fail less often (42.6% vs 50.2%), z = -4.13, p < 0.001. Rejected H0. |
| H1, strict definition | Same direction (27.0% vs 30.5%), z = -2.06, p = 0.039. Weaker evidence. |
| H1, inside budget quartiles | Significant only in the 2nd and 3rd quartiles ($6m to $40m). No difference for the cheapest and the most expensive films. |
| H1, logistic regression | Horror odds ratio 0.67, Wald z = -3.71, p < 0.001, with budget and other predictors fixed. |
| H2, chi-square test | chi2 = 93.9, df = 11, p < 0.001, Cramér's V = 0.12 (weak association). Rejected H0. |
| H2, post-hoc z-tests | June and July have lower failure rates, September higher (Bonferroni level 0.0042). |
| H2, inside budget quartiles | Significant in 3 of 4 quartiles; the lowest quartile is just above the Bonferroni level. |
| Classifier (test set) | Accuracy 0.61, ROC AUC 0.67, vs 0.51 accuracy for the majority class and AUC 0.53 for budget only. |

All tests show associations, not causal effects. See the Limitations section of `hypothesis_testing.ipynb`.

## Project Structure
- `film.ipynb` - data integration, cleaning, descriptive statistics, figures
- `hypothesis_testing.ipynb` - hypothesis tests, sensitivity checks, logistic regression
- `data/raw_data/` - original Kaggle CSV files (not tracked, download from the links above)
- `data/cleaned_data/` - cleaned datasets and descriptive tables
- `results/` - tables with all test results, model metrics and coefficients
- `figures/` - visualizations
- `reports/` - research reports

## Data Preparation and Output Files

The original datasets were standardized, integrated, and cleaned to obtain a unified dataset with one observation per film. Records without valid budget or worldwide gross values were excluded. Missing non-essential attributes were preserved as missing values rather than replaced with zeros. All financial values are expressed in millions of nominal US dollars.

The data preparation process generated five CSV files:

- **`movies_cleaned.csv`** - the main cleaned dataset containing 14 variables: film title, release year, script type, genres, worldwide gross, budget, distributor, IMDb rating, release date, director, writer, runtime, production companies, and actors.

- **`movies_analysis_ready.csv`** - an extended version of the cleaned dataset containing five additional variables: gross-to-budget ratio, two box office failure indicators based on different financial thresholds, horror genre indicator, and release month. These variables support exploratory analysis and subsequent hypothesis testing.

- **`integration_audit.csv`** - a record of data integration and cleaning decisions, including film identifiers, retention or exclusion decisions, selected financial data sources, and the number of distinct candidate budget and gross values. This file improves the transparency and reproducibility of the cleaning process.

- **`descriptive_statistics.csv`** - summary statistics for numerical variables, including sample size, mean, standard deviation, minimum, maximum, quartiles, median, interquartile range, skewness, and excess kurtosis.

- **`missing_values.csv`** - the number and percentage of missing observations for each variable in the analysis-ready dataset.

## Definition of Box Office Failure

A film is classified as a box office failure if its worldwide gross is less than twice its production budget. Otherwise, it is classified as a non-failure.

The threshold accounts approximately for additional marketing and distribution expenses and the fact that studios receive only a portion of box office revenue. However, it remains a heuristic rather than an exact measure of profitability.

The primary threshold is used for hypothesis testing, while the stricter criterion of worldwide gross below the production budget is retained for sensitivity analysis.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. To rebuild the cleaned data, put the raw CSV files into `data/raw_data/` and run `film.ipynb`.
3. Run `hypothesis_testing.ipynb`. It only needs `data/cleaned_data/movies_analysis_ready.csv`.

## Ideas for Further Analysis
1. Do horror films succeed even with small budgets? (partly answered by H1)
2. Does the release month affect success? (answered by H2)
3. How strongly does the budget affect success?
4. Are some production companies more successful than others?
5. Do new production companies have "beginner's luck"?
   
