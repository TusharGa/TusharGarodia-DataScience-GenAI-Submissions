# Data Science & Generative AI (IB2AD0): Portfolio

**Tushar Garodia** · BSc Management, Warwick Business School · 2026–27

This repository contains my practical work for the IB2AD0 Data Science & Generative AI module: Google Colab notebooks covering the stages of a data science project, from cleaning and engineering data, through exploratory analysis with generative AI, to building and evaluating machine learning models. It will be extended as I work through the remaining modelling and generative AI topics.

## Contents

| Week | Notebook | What it shows |
|---|---|---|
| 2 | [Data and feature engineering in pandas](./Assignment_1/2_01_data_and_feature_engineering_in_pandas_COMPLETED.ipynb) | Building pandas DataFrames from dictionaries and lists; testing what happens when data is incomplete (a list of lists pads the gap with a missing value, while a dictionary of lists raises an error), and why shapes and missing values should be checked after every build or join |
| 3 | [Seminar: Titanic exploratory data analysis with generative AI](./Week_03_Directed_Learning/Week_03_Titanic_EDA_with_GenAI.ipynb) | EDA of 891 Titanic passengers in five steps, each with a written expectation, the exact prompt used and built-in checks: survival by sex, class, age and port; testing whether the Cherbourg advantage is a class effect; keeping genuine fare outliers that the IQR rule flags; filling missing ages by title median with a flag; and engineering family-size, per-person fare and encoded features for modelling |
| 3 | [Directed learning 2.02: joining DataFrames](./Week_03_Directed_Learning/2_02_Joining_DataFrames_COMPLETED.ipynb) | Comparing left, inner, right and outer joins of orders to products: which rows each keeps (an unsold product appears only in right and outer joins), how the outer join re-sorts rows, and how merging loses the order IDs stored in the index |
| 3 | [Directed learning 2.03: calculated fields and subsetting](./Week_03_Directed_Learning/2_03_Calculated_Fields_COMPLETED.ipynb) | Calculating product markup (and why markup differs from margin and from profit per unit), filtering orders under £20, and fixing a TypeError caused by numbers stored as text |
| 3 | [Directed learning 2.04: transforms and concatenation](./Week_03_Directed_Learning/2_04_Transforms_and_Concatenation_COMPLETED.ipynb) | Combining two months of sales data and comparing monthly mean and median sales: the January ranking of regions reverses between the two, and missing days filled with zero pull the mean down |
| 3 | [Directed learning 2.05: exploratory data analysis](./Week_03_Directed_Learning/2_05_Exploratory_Data_Analysis_COMPLETED.ipynb) | A standard first pass of EDA on 1,000 student records (shape, data types, missing values, duplicates, summaries and charts), with reflections on why these checks come first and how they serve as a benchmark for checking AI-generated code |
| 4 | [Seminar: decision trees tuned for recall](./Week_04_Directed_Learning/4_01_Decision_Trees_Seminar_COMPLETED.ipynb) | Predicting breast-cancer diagnoses with decision trees: a default tree against trees tuned by randomised search and 5-fold cross-validation for macro F1 and macro recall. All three score 93% accuracy, yet the tuned trees miss 6 of 42 cancers against 2 for the default tree, showing why the metric must match the goal (recall for the malignant class, not an average) and why random seeds are needed for reproducible results |
| 4 | [Directed learning 4.01: linear regression, statistics vs machine learning](./Week_04_Directed_Learning/4_01_Linear_Regression_COMPLETED.ipynb) | OLS (statsmodels) against LASSO (scikit-learn) on house prices. My check shows the notebook's 96% vs 76% gap comes mainly from an uncentered R² in a model without an intercept (0.741 once one is added; both approaches score about 0.76 on unseen data), and that without scaling LASSO drops two significant features. Also notes the ethical problem of a race-derived variable in the dataset |
| 4 | [Directed learning 4.02: logistic regression](./Week_04_Directed_Learning/4_02_Logistic_Regression_COMPLETED.ipynb) | Logistic regression on breast-cancer data. My check confirms the notebook describes the labels the wrong way round (0 = malignant), fixes scaler leakage by fitting on training data only, and shows that a 97.4% accurate model makes all its errors as missed cancers, with a comparison against the decision trees |
| 5 | [Directed learning 5.01: random forest and gradient boosting on credit data](./Week_05_Directed_Learning/5_01_Random_Forest_and_GBDT_COMPLETED.ipynb) | Logistic regression, random forest, GBDT and XGBoost predicting loan defaults (1,000 applicants). My check shows the notebook judged overfitting from training scores (GBDT and XGBoost: 1.000 on training, 0.657 in cross-validation) and tuned on macro precision, which taught the forest to approve 53 of 60 bad borrowers. Re-tuning on recall with class balancing cut this to 17, and a threshold analysis shows the lender's trade-off between bad loans and rejected good customers, where the lowest-cost model is less accurate than approving everyone |
| 5 | [Seminar: modelling hackathon](./Week_05_Directed_Learning/5_02_Modelling_Hackathon_COMPLETED.ipynb) | Predicting which of 140 students will fail: a majority-class baseline (75%), five models compared with cross-validation, an unrestricted random forest that overfits (1.000 train vs 0.643 test), and class balancing that raises fail recall from 0.143 to 0.714 at the cost of false alarms; ends with limitations (small sample, leakage, fairness of income proxies) and recommendations for a non-technical reader |
| 7 | [Seminar: salary exploratory data analysis](./Week_7_Seminar/Week_7_Seminar_Salary_EDA.ipynb) | EDA of 16,534 data-science salary records: removing 6,421 exact duplicates, using a single currency (USD), handling a right-skewed distribution with medians, and testing apparent patterns (company size, year, remote work) for mix effects such as location and seniority |

## Methods and tools

- **Language and libraries:** Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, statsmodels, SciPy
- **Environment:** Google Colab, with notebooks saved to this repository from Colab
- **Practice:** each notebook explains every step in text cells, includes built-in checks that the code worked (row counts, duplicates, missing values, mapping), and interprets the results
- **Modelling:** train-test splits, scaling fitted on training data only, hyperparameter tuning with cross-validation, fixed random seeds for reproducibility, and evaluation beyond accuracy (confusion matrices, precision, recall and F1 for each class)

## Use of generative AI

Generative AI (Claude) was used as a coding and learning assistant to help write the code. I ran every cell, checked each output against the results, and recorded the prompts, the checks within the notebooks, and the explanations.

## License

This work is released under the [MIT License](./LICENSE).
