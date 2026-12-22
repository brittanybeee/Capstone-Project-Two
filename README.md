# Where You Grow Up Matters

### Predicting Adult Income for Low-Income Children in the DC Region

**Springboard Data Science Career Track: Capstone Two**

## Project Question

**Which neighborhood characteristics best predict adult income for children raised in low-income families in the DC metro area?**

Children who start out in similar low-income families can end up with very different adult incomes depending on the neighborhood they grow up in. In this data, average household income at age 35 for children from low-income families ranges from about **\$19,500 to \$69,200** across DC-area Census tracts. This project looks at which neighborhood features, such as poverty rate, single-parent share, rent and population density, explain that gap.

## Data Source

All data comes from [**The Opportunity Atlas**](https://www.opportunityatlas.org/?%7B%22mapping%22%3A%22kfr%22%2C%22dataToggles%22%3A%7B%22parentIncome%22%3A%22p25%22%2C%22childRace%22%3A%22rP%22%2C%22childGender%22%3A%22gP%22%2C%22cohortTimeline%22%3A%22e%22%7D%2C%22compareDataToggles%22%3A%7B%22parentIncome%22%3A%22pall%22%2C%22childRace%22%3A%22rP%22%2C%22childGender%22%3A%22gP%22%2C%22cohortTimeline%22%3A%22e%22%7D%2C%22selectedChapterId%22%3A%22chapter1%22%2C%22compareFeatures%22%3A%22loc%22%2C%22selectedFeatureByID%22%3A11001010200%2C%22filters%22%3A%5B%5D%2C%22mode%22%3A%22standardMode%22%2C%22mapBounds%22%3A%5B%5B-77.29824387656735%2C38.72686964592006%5D%2C%5B-76.79125493105334%2C39.0687791383437%5D%5D%2C%22floatingPanelIsMinimized%22%3Afalse%2C%22showStoryMarkers%22%3Atrue%2C%22showHistogram%22%3Afalse%2C%22propertyShownOnMap%22%3A%22kfr_rP_gP_p25_e%22%7D) (Opportunity Insights and the U.S. Census Bureau), downloaded for the DC region map view.

| File | Contents | Role |
| :---- | :---- | :---- |
| `shown_tract_kfr_rP_gP_p25.csv` | Average household income at age 35 for children whose parents were at the 25th income percentile (all races and genders), by Census tract | **Target** |
| `shown_tract_allCharacteristics.csv` | Neighborhood characteristics by Census tract | **Predictors** |

**Coverage:** Census tracts in Washington DC; Montgomery, Prince George's and Anne Arundel counties in Maryland; and Arlington and Fairfax counties and the cities of Alexandria, Fairfax and Falls Church in Virginia.

## Key Findings

- **A wide gap:** adult income for children from low-income families ranges from about **\$19,500 to \$69,200** across 752 DC-area tracts.  
- **Location matters:** Virginia tracts average **$43,734**,Maryland**$35,160** and DC \*\*$28,266**(allsignificantlydifferent).WithinMaryland,MontgomeryCounty($42,041) far outpaces Prince George's County (\$30,966).  
- **Opportunity is concentrated:** of the 75 lowest-income tracts (bottom 10%), 63 are in DC, mostly Southeast and Northeast Washington, and 12 are in Prince George's County.  
- **Poverty and family structure:** tracts under 5% poverty average about **$42,400**vs.**$27,500** above 20% poverty. The single-parent share is one of the strongest predictors (r \= \-0.64) in every state.

![Adult income by state](figures/income_by_state.png)

## Final Model

Linear Regression, Random Forest and Gradient Boosting performed about the same in 5-fold cross-validation. **Linear Regression** was chosen with the one-standard-error rule because it is the easiest to explain, the fastest and the simplest to maintain.

| Model | CV RMSE | CV R² | Test RMSE | Test R² |
| :---- | :---- | :---- | :---- | :---- |
| Baseline (predict the mean) | \$9,670 | \-0.02 |  |  |
| **Linear Regression (final)** | **\$5,344** | **0.69** | **\$4,914** | **0.75** |
| Random Forest (tuned) | \$5,328 | 0.69 | \$5,323 | 0.71 |
| Gradient Boosting (tuned) | \$5,411 | 0.68 | \$5,313 | 0.71 |

On tracts it has never seen, the final model predicts adult income within about **\$4,900** and explains **75%** of the variation. Full details are in [`models/model_metrics.txt`](http://models/model_metrics.txt).

![Predicted vs. actual](figures/final_model_predicted_vs_actual.png)

## Recommendations

1. **Use the model as a screening tool** to prioritize the lowest-opportunity tracts, and study tracts that beat their predictions to learn what works.  
2. **Focus place-based programs on family and economic stability** (childcare, income and employment supports, youth programs) in tracts above 20% poverty.  
3. **Close the DC and Prince George's gap through regional partnerships:** support housing mobility for low-income families with children, and preserve affordable housing in higher-opportunity neighborhoods.

*These are associations, not proof of cause and effect, so programs should be piloted and evaluated.* Full report: [`Capstone_Final_Report.pdf`](http://Capstone_Final_Report.pdf)

## Project Steps

| Step | Notebook | What it does |
| :---- | :---- | :---- |
| 1\. Data Wrangling | `Capstone_Two_Data_Wrangling.ipynb` | Merges the two files and cleans missing values and duplicates. Result: 752 tracts × 17 columns |
| 2\. Exploratory Data Analysis | `Capstone_Two_EDA.ipynb` | Profiles, hypothesis tests, visualizations, log transforms and VIF-based feature selection |
| 3\. Pre-processing | `Capstone_Two_Preprocessing.ipynb` | State dummies (DC baseline), StandardScaler, 80/20 split stratified by state |
| 4\. Modeling | `Capstone_Two_Modeling.ipynb` | Baseline, Linear/Ridge/Lasso, Random Forest and Gradient Boosting with GridSearchCV. Final model selection |
| 5\. Final Report | `Capstone_Final_Report.pdf` | Problem, approach, findings, recommendations and further research |

## Final Model Features

| Feature | Description |
| :---- | :---- |
| `median_rent` | Median gross rent (\$/month), 2012-16 |
| `median_hh_income_1990` | Median household income of residents (\$), 1990 |
| `poverty_rate` | Share of residents below the poverty line, 2012-16 |
| `frac_nonwhite` | Share of residents who are non-white, 2010 |
| `frac_foreign_born` | Share of residents born outside the U.S., 2012-16 |
| `frac_single_parents` | Share of households with children headed by a single parent, 2012-16 |
| `log_pop_density` | Log of residents per square mile, 2010 |
| `frac_short_commute` | Share of workers with a commute under 15 minutes, 2012-16 |
| `census_response_rate` | Census mail-in response rate (%), a proxy for social capital |
| `state_MD`, `state_VA` | State dummies (DC is the baseline) |

**Target:** `income_age35`, average household income at age 35 (\$) for children whose parents were at the 25th income percentile.

## Repository Structure

```
├── Capstone_Final_Report.pdf
├── README.md
├── data/
│   ├── raw/                     # original Opportunity Atlas downloads (unedited)
│   └── processed/               # dc_tracts_clean.csv, eda_features.csv, X/y train and test files
├── notebooks/
│   ├── Capstone_Two_Data_Wrangling.ipynb
│   ├── Capstone_Two_EDA.ipynb
│   ├── Capstone_Two_Preprocessing.ipynb
│   └── Capstone_Two_Modeling.ipynb
├── models/
│   ├── final_linear_regression.joblib
│   ├── model_metrics.txt        # final model features, parameters, hyperparameters, metrics
│   └── model_comparison.csv
└── figures/                     # all charts used in the notebooks and report
```

## How to Run

1. Open the notebooks in [Google Colab](https://colab.research.google.com/) in order: Data Wrangling → EDA → Pre-processing → Modeling.  
2. Upload the two raw CSVs to `data/raw/` and run the Data Wrangling notebook. Each notebook saves the files the next one needs to `data/processed/`.  
3. In each notebook, choose **Runtime → Run all**.

**Requirements:** Python 3, `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`

## Author

Brittany Barrion, Springboard Data Science Career Track