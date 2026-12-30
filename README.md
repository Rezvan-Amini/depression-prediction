# Depression Prediction Using Socioeconomic Factors

This project explores the relationship between socioeconomic factors and depressive symptoms. I compared three machine learning models to see how well factors such as income, savings, and employment status could predict depression screening outcomes.
[View the full notebook](depression_prediction.ipynb)

**Data**

The dataset includes 3,813 observations from 1,271 participants across three survey waves between 2020 and 2022. After removing observations with missing PHQ-9 results, 3,497 remained for analysis.

A PHQ-9 score of 10 or higher was considered a positive screening result, not a clinical diagnosis.

**Results**

Depressive symptoms were most common in the low-income, low-savings group (40.64%). Interestingly, they were also more common in the high-income, low-savings group (25.29%) than in the low-income, high-savings group (19.67%).

After hyperparameter tuning, the random forest achieved the highest test accuracy (75.9%), while the decision tree achieved the highest recall (38.5%) and F1-score (0.430).

The decision tree identified 12 more positive cases than the random forest, but it also produced 26 more false positives.

**Limitations**

All three models reached about 74–76% accuracy, but they still missed more than 60% of the positive cases. Because most observations were negative, accuracy alone gave an incomplete picture of model performance.

The findings show associations between socioeconomic factors and depressive symptoms but cannot establish causation.

**Tools** · Python, pandas, NumPy, Matplotlib, scikit-learn, and Jupyter Notebook

**Data Source** · [Ettman et al. (2024)](https://doi.org/10.1371/journal.pone.0304549) · [Dataset](https://doi.org/10.1371/journal.pone.0304549.s002) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
