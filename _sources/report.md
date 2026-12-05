# Results and Discussion

## Tabular Data

The Adult dataset has 48,790 rows. All six numeric features fail the normality test (p < 0.001). Pearson and Spearman correlations are both weak; for `age` and `hours_per_week`, they are 0.071 and 0.146. No pair has a correlation above 0.9.

Missing values appear in `workclass` (5.73%), `occupation` (5.75%), and `native_country` (1.75%). A logistic test finds that missingness is related to observed features (adjusted p < 0.001). This is not Little's MCAR test and cannot tell MAR from MNAR.

## Text Data

The IMDB dataset has 50,000 reviews with balanced labels. The average review has 234 words; the median is 176. The Zipf plot has a slope of -1.055 for the top 1,000 words, close to the expected value of -1. Common words such as "the" and "and" are kept for this analysis.

