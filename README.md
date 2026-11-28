# PS-project-Predicting-a-Film-s-Box-Office-Failure

# Statistical Research Project

## Team Members
- Maria-Daryna Zahariuk
- Yuliana Ivanchenko
- Artem Serhiychuk

## Research Topic
Predicting a Film's Box Office Fail (Flop Prediction)

## Research Goal
What we aim to investigate.

## Dataset
- Sources: [TMDB 5000](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?resource=download) · [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset?select=movies_metadata.csv) · [IMDb Movies](https://www.kaggle.com/datasets/elvinrustam/imdb-movies-dataset) · [Popular TMDB (1,000 records)](https://www.kaggle.com/datasets/ursmaheshj/top-10000-popular-movies-tmdb-05-2023) · [Hollywood Hits and Flops](https://www.kaggle.com/datasets/sujaykapadnis/hollywood-hits-and-flops-2007-2023)
- Variables: [List of variables]

## Hypotheses
1. Hypothesis 1
2. Hypothesis 2

## Methodology
- Descriptive statistics
- Data visualization
- Statistical hypothesis testing

## Project Structure
- `data/` — datasets
- `notebooks/` — Python analysis
- `figures/` — visualizations
- `reports/` — research reports

## Data Preparation and Output Files

The original datasets were standardized, integrated, and cleaned to obtain a unified dataset with one observation per film. Records without valid budget or worldwide gross values were excluded. Missing non-essential attributes were preserved as missing values rather than replaced with zeros. All financial values are expressed in millions of nominal US dollars.

The data preparation process generated five CSV files:

- **`movies_cleaned.csv`** — the main cleaned dataset containing 14 variables: film title, release year, script type, genres, worldwide gross, budget, distributor, IMDb rating, release date, director, writer, runtime, production companies, and actors.

- **`movies_analysis_ready.csv`** — an extended version of the cleaned dataset containing five additional variables: gross-to-budget ratio, two box office failure indicators based on different financial thresholds, horror genre indicator, and release month. These variables support exploratory analysis and subsequent hypothesis testing.

- **`integration_audit.csv`** — a record of data integration and cleaning decisions, including film identifiers, retention or exclusion decisions, selected financial data sources, and the number of distinct candidate budget and gross values. This file improves the transparency and reproducibility of the cleaning process.

- **`descriptive_statistics.csv`** — summary statistics for numerical variables, including sample size, mean, standard deviation, minimum, maximum, quartiles, median, interquartile range, skewness, and excess kurtosis.

- **`missing_values.csv`** — the number and percentage of missing observations for each variable in the analysis-ready dataset.

## Definition of Box Office Failure

A film is classified as a box office failure if its worldwide gross is less than twice its production budget. Otherwise, it is classified as a non-failure.

The threshold accounts approximately for additional marketing and distribution expenses and the fact that studios receive only a portion of box office revenue. However, it remains a heuristic rather than an exact measure of profitability.

The primary threshold is used for hypothesis testing, while the stricter criterion of worldwide gross below the production budget is retained for sensitivity analysis.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open the notebooks in Jupyter.
   
### Просто думки, які спали на думку (доповнюйте, це своєрідна генерація ідей, які може знадобляться)
1. Чи горор фільми заходять і з малим бюджетом
2. Чи впливає місяць випуску фільму на успіх
3. Наскільки бюджет впливає на успіх
4. Чи є компанія, яка більш успішна, ніж інші?
5. Чи є beginner's luck у компаній?
   
