# Communities and Crime

### A multivariate analysis of socioeconomic predictors of crime

What conditions make a community more prone to violent crime, and which of them actually predict it? This project applies a full multivariate-statistics toolkit to the UCI *Communities and Crime* dataset to answer that question. Rather than lean on a single model, it triangulates: it checks distributional assumptions, tests group differences, reduces dimensionality, fits both a regression and a classifier, and finally segments communities into interpretable clusters. The consistent signal across every method is that **economic pressure — large households, low per-capita income, high poverty, low homeownership, and heavy rent burden — is the strongest driver of high crime rates.**

This is the write-up and presentation for a graduate course project in **STAT 467 (Multivariate Statistics)** at Middle East Technical University (METU).

---

## Research question

> How do socioeconomic factors contribute to a community's crime rate, and which factors best predict it?

The response variable is the number of violent crimes per population. Predictors span economics, housing, demographics, language, and policing.

---

## Analysis flow

```mermaid
flowchart TD
    A[Data<br/>UCI Communities & Crime<br/>2 nominal + 9 continuous predictors] --> B[Multivariate normality checks<br/>QQ plots · histograms · scatterplot matrix]
    B --> C[Hotelling's T-squared<br/>urban vs suburban]
    B --> D[MANOVA<br/>+ individual follow-up tests]
    C --> E[Dimensionality reduction]
    D --> E
    E --> F[PCA<br/>scree plot]
    E --> G[Factor Analysis<br/>promax / varimax rotation]
    F --> H[Regression<br/>continuous response]
    G --> H
    F --> I[Random Forest<br/>categorical response]
    G --> I
    H --> J[Clustering<br/>interpreted community segments]
    I --> J
    J --> K[Conclusions]
```

---

## Methods & tools

| Stage | Method | Purpose |
|---|---|---|
| Assumptions | Multivariate normality checks (QQ plots, histograms, scatterplot matrix) | Validate distributional assumptions before inference |
| Group differences | Hotelling's T-squared test | Compare urban vs suburban mean vectors |
| Group differences | MANOVA + individual follow-up tests | Test which variables differ across groups |
| Dimensionality reduction | Principal Component Analysis (scree plot) | Understand variance structure |
| Dimensionality reduction | Factor Analysis (promax & varimax rotation) | Recover latent socioeconomic factors |
| Prediction (continuous) | Regression on violent-crime rate | Predict crime rate, quantify fit |
| Prediction (categorical) | Random Forest classification | Predict high/low crime class |
| Segmentation | Clustering with interpreted segments | Profile community types |

---

## Results

| Model / analysis | Metric | Value |
|---|---|---|
| Regression (continuous response) | R-squared | 0.6184 |
| Regression (continuous response) | MAE | 0.0986 |
| Random Forest (categorical response) | Accuracy | 0.5995 |
| Random Forest (categorical response) | Sensitivity | 0.6942 |
| Random Forest (categorical response) | Specificity | 0.9094 |
| Random Forest (categorical response) | Balanced accuracy | 0.8018 |
| Factor Analysis — model 1 (9 vars, promax) | Cumulative variance | 0.66 |
| Factor Analysis — model 1 (9 vars, promax) | RMSR | 0.05 |
| Factor Analysis — model 1 (9 vars, promax) | TLI | 0.653 |
| Factor Analysis — model 2 (6 vars, varimax) | Cumulative variance | 0.58 |
| Factor Analysis — model 2 (6 vars, varimax) | RMSR | 0.01 |
| Factor Analysis — model 2 (6 vars, varimax) | TLI | Unstable |

### Interpreted clusters

Clustering surfaced a clear **high-crime segment** characterized by larger household size, lower per-capita income, high poverty rate, a high percentage of non-English speakers, lower homeownership, high rent burden, and a high percentage of foreign-born residents — the same economic profile that the regression and factor analysis independently pointed to.

---

## Key conclusions

- **Economic factors are the strongest predictors of high crime rate.** Large household size, low per-capita income, high poverty, low homeownership, and high rent-as-a-percentage-of-income consistently track with elevated crime.
- **Urban vs suburban status matters but does not predict.** The urban/suburban flag produces statistically significant differences across variables (Hotelling's T-squared and MANOVA), yet it is not itself a good predictor of the crime rate.
- **Policing variables are weak predictors.** Police per population and police budget per population show little predictive power, and both carry notable missing values.
- **Immigration and language are moderate predictors.** Percentage of foreign-born residents and percentage not speaking English well contribute moderately to the model.

---

## Dataset

**UCI Communities and Crime** — <https://archive.ics.uci.edu/dataset/183/communities+and+crime>

- 2 nominal predictors + 9 continuous predictors, and 1 continuous response (violent crimes per population).
- All continuous variables are normalized to the 0–1 range (values above 3 standard deviations set to 1, below -3 standard deviations set to 0).
- Predictors used include: urban/suburban flag, household size, per-capita income, percent under poverty, percent not speaking English well, percent owner-occupied housing, median rent as a percentage of household income, percent foreign-born, police per population, and police budget per population.

---

## Repository contents

This repository is the **write-up and presentation** for the project. The original analysis was carried out in **R**; the analysis code is not included here and can be added later.

```
communities-and-crime/
├── README.md
├── LICENSE
├── .gitignore
└── presentation/
    └── communities-and-crime-presentation.pdf
```

The full slide deck lives at `presentation/communities-and-crime-presentation.pdf`.

---

## Team

This was a two-person graduate team project:

- **Seyyed Mohammad Tavallaiyan**
- **Hermann Diderot Ndamen Noungang**

---

## License

Released under the [MIT License](LICENSE).

---

<sub>By Hermann Ndamen · <https://www.hermannndamen.com></sub>
