# PS-project-Predicting-a-Film-s-Box-Office-Failure

# Statistical Research Project

## Team Members
- Maria-Daryna Zahariuk
- Yuliana Ivanchenko
- Artem Serhiychuk

## Research Topic
Predicting a Film's Box Office Failure (Flop Prediction)

## Research Goal
Identify film characteristics associated with box office failure using statistical hypothesis tests: whether horror films and the month of release are associated with the probability of failure.

## Dataset
- Sources: [TMDB 5000](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?resource=download) · [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset?select=movies_metadata.csv) · [IMDb Movies](https://www.kaggle.com/datasets/elvinrustam/imdb-movies-dataset) · [Top 10000 popular Movies TMDB](https://www.kaggle.com/datasets/ursmaheshj/top-10000-popular-movies-tmdb-05-2023) · [Hollywood Hits and Flops](https://www.kaggle.com/datasets/sujaykapadnis/hollywood-hits-and-flops-2007-2023)
- Variables: film title, release year and date, genres, worldwide gross, production budget, runtime, production companies, director, writer, actors, IMDb rating (descriptive only, not used for prediction), plus derived variables: gross-to-budget ratio, failure indicator, horror indicator, release month.

## Hypotheses
1. **H1.** Horror films have a different probability of box office failure from non-horror films.
2. **H2.** Box office failure is associated with the month of theatrical release.

## Methodology
- Descriptive statistics and visualization (`final_notebook.ipynb`, Part 1; working copy `film.ipynb`)
- Hypothesis testing (`final_notebook.ipynb`, Part 2; working copy `hypothesis_testing.ipynb`), significance level 0.05. Each hypothesis is checked with two methods:
  - **Pearson chi-square test of independence** (statistic t): is there any association between the feature and failure?
  - **Logistic regression with Wald z-tests** (outside the course, explained in the notebook): what is the direction of the association (sign of the coefficient b), also with the budget held fixed
- For H2 the regression uses 12 binary month features (0/1), and each coefficient b_m shows whether a month has more (positive) or fewer (negative) failures than an average month (the coefficients sum to zero)
- Each test is written in five steps: data, hypotheses, test statistic, rejection region, p-value. All formulas are given in the notebook, with the notation of the course (H0, H1, C_alpha, p(x), statistic t with o_ij and e_ij, degrees of freedom r, regression parameters a and b, lik(theta))
- Sensitivity check: the chi-square tests are repeated with a stricter failure definition (gross < budget)

## Main Results
| Test | Result |
|---|---|
| H1, chi-square (2 x 2) | Horror films fail less often (42.6% vs 50.2%), t = 17.1, r = 1, p < 0.001. H0 rejected. Cramér's V = 0.05 (weak). |
| H1, chi-square, strict definition | 27.0% vs 30.5%, t = 4.25, p = 0.039. Same direction, weaker evidence. |
| H1, logistic regression | Horror coefficient b_1 is negative: odds ratio 0.73 (z = -4.12), and 0.79 with log budget fixed (z = -3.10, p = 0.002). |
| H2, chi-square (2 x 12) | t = 93.9, r = 11, p < 0.001, Cramér's V = 0.12 (weak). H0 rejected; also with the strict definition. |
| H2, logistic regression, 12 month features (b_m) | Positive and significant: September, October. Negative and significant: June, July (Bonferroni level 0.0042). Same result with and without budget. |

All tests show associations, not causal effects. See the Limitations section of `final_notebook.ipynb`.

## Project Structure
- `final_notebook.ipynb` - the notebook submitted with the report: Part 1 (data integration, cleaning, descriptive statistics, figures) and Part 2 (chi-square tests and logistic regression for H1 and H2), with saved outputs
- `film.ipynb`, `hypothesis_testing.ipynb` - the two working notebooks that `final_notebook.ipynb` combines
- `reports/final_report.pdf` - final report (source: `reports/final_report.html`)
- `data/raw_data/` - original Kaggle CSV files (not tracked, download from the links above)
- `data/cleaned_data/` - cleaned datasets and descriptive tables
- `results/` - tables with all test results and regression coefficients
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
2. To rebuild the cleaned data, put the raw CSV files into `data/raw_data/` and run Part 1 of `final_notebook.ipynb` (or `film.ipynb`).
3. Run Part 2 of `final_notebook.ipynb` (or `hypothesis_testing.ipynb`). It only needs `data/cleaned_data/movies_analysis_ready.csv`.

## Ideas for Further Analysis
1. Do horror films succeed even with small budgets? (partly answered by H1)
2. Does the release month affect success? (answered by H2)
3. How strongly does the budget affect success?
4. Are some production companies more successful than others?
5. Do new production companies have "beginner's luck"?
   
