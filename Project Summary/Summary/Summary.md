# Summary

Project summary, analysis and recommendations for the INX Future Inc. Employee Performance project.

**IABAC Project Code:** 10281  
**Dataset:** INX Future Inc. Employee Performance  
**Records:** 1,200 employees  
**Columns:** 28  
**Target:** `PerformanceRating`

---

## 3. Project summary

The project investigates employee performance at INX Future Inc. in response to the business concerns described in the project brief, including declining service-delivery performance and reduced client satisfaction. It addresses four questions: how performance differs by department, which factors are most associated with performance, whether a model can predict performance at recruitment, and what management actions may help.

Five classifiers were compared: Logistic Regression, Decision Tree, Random Forest, Support Vector Classifier and Gradient Boosting. Models were evaluated using a stratified 80/20 train-test split and five-fold cross-validation. Macro F1 and balanced accuracy were considered alongside accuracy, with a Dummy Classifier that always predicts Excellent as the baseline.

Two modelling tracks were retained:

1. **Recruitment-time model:** a tuned Decision Tree using six features intended to be available before hiring.
2. **Full-factor model:** a tuned Gradient Boosting classifier using 22 employee features to analyse performance among existing employees.

The full-factor model performed strongly on the reviewed test set, while the recruitment model showed limited predictive value. The stronger full-factor result must not be interpreted as evidence that the model can predict applicant performance: it uses information recorded after employment.

The three leading factors in the full-factor analysis were environment satisfaction, last salary hike percentage and years since last promotion. These findings are supported by the exploratory statistical analysis and permutation importance, but they describe associations rather than proven causes.

## 4. Feature selection and engineering

### 4.1 Feature selection

- **Full-factor model:** 22 predictors were retained. `EmpNumber` was excluded as an identifier and `EmpDepartment` was excluded because it is highly associated with `EmpJobRole` (Cramér's V = 0.9754).
- **Recruitment model:** six features were selected based on intended availability before hiring: `EducationBackground`, `EmpEducationLevel`, `EmpJobRole`, `EmpJobLevel`, `NumCompaniesWorked` and `PriorWorkExperienceYears`.
- Post-employment variables, department, pay, age, gender, marital status and distance from home were excluded from recruitment prediction. Sensitive attributes were not used as recruitment predictors.

The job role and job level inputs must describe the advertised vacancy, not an applicant's current or future position. The available dataset contains existing employees rather than actual applicants, so this recruitment model is an approximation and cannot be validated against real applicant outcomes.

### 4.2 Transformations

The recorded data-quality checks found no issues requiring cleaning, and plausible outliers were retained. One derived feature was created:

`PriorWorkExperienceYears = TotalWorkExperienceInYears - ExperienceYearsAtThisCompany`

Nominal variables were one-hot encoded. Scaling was applied to Logistic Regression and Support Vector Classifier; tree-based models used unscaled values.

### 4.3 Correlations and interactions

Tenure-related variables were correlated (approximately 0.75–0.87), but the largest variance inflation factor was 4.55, below the selected threshold of 5, so the variables were retained. Department and job role were nearly redundant (Cramér's V = 0.9754); job role was retained for modelling and department for descriptive analysis.

PCA was not used because retaining the original variables makes the factors easier to interpret, and the observed VIF values did not indicate a need for dimensionality reduction. Tree-based models can capture non-linear relationships and interactions without manually creating interaction terms.

## 5. Results, analysis and insights

### 5.1 Interesting relationships

- **Environment satisfaction:** the strongest reported ordinal association with performance (Spearman = 0.397). The analysis reports that 39.1% of employees in the Low satisfaction group and 40.5% in the Medium group were rated Good, compared with 0.8% in the High and Very High groups. The submitted summary also reports that 97% of Good-rated employees were in the Low or Medium groups; retain this figure only after confirming its denominator against the final notebook output.
- **Last salary hike percentage:** positively associated with performance (Spearman = 0.274). Outstanding employees had a median salary hike of 21%, compared with 14% for Good and Excellent employees. The submitted notebook review reports that this pattern also held within each of the four departments with sufficient data for comparison. Salary hikes were similar across job roles (reported p = 0.78).
- **Years since last promotion:** negatively associated with performance (Spearman = -0.270). Good-rated employees averaged 3.70 years since promotion, compared with approximately 1.9 years for Excellent and Outstanding employees.
- **Other factors:** work-life balance had a weak association (Spearman = 0.114), and overtime had a weak association (Cramér's V = 0.097). The reported tests did not identify significant relationships for job satisfaction, relationship satisfaction, attrition, education background or gender. Attrition was reported as non-significant (p = 0.28).

Salary increases and promotion decisions may follow previous performance assessments. The relationships therefore do not establish that increasing salary or accelerating promotion will cause performance to improve.

### 5.2 Most important technique

The key modelling practice was comparing each classifier with a majority-class Dummy Classifier using Macro F1 and balanced accuracy, rather than relying on accuracy alone. Because the target classes are imbalanced, accuracy by itself can make a model that mostly predicts Excellent appear effective.

Permutation importance was used to rank the full-factor model's predictors. The leading results were:

| Rank | Factor                      | Mean importance |
| ---: | --------------------------- | --------------: |
|    1 | Environment satisfaction    |           0.310 |
|    2 | Last salary hike percentage |           0.280 |
|    3 | Years since last promotion  |           0.105 |

Other techniques included hyperparameter tuning, class weighting, cross-validation, an overfitting check comparing training and cross-validation scores, Kruskal–Wallis tests with Holm-corrected Dunn comparisons, Spearman correlation, Cramér's V and variance inflation factors.

### 5.3 Answers to the business questions

**1. Department-wise performance**

| Department             | Employees | Mean rating |
| ---------------------- | --------: | ----------: |
| Development            |       361 |        3.09 |
| Data Science           |        20 |        3.05 |
| Human Resources        |        54 |        2.93 |
| Research & Development |       343 |        2.92 |
| Sales                  |       373 |        2.86 |
| Finance                |        49 |        2.78 |

Development had the highest mean rating (3.09), while Finance had the lowest (2.78). Development also had the highest proportion of Outstanding ratings (12.19%). Finance had the highest proportion of Good ratings (30.61%), while Sales had the largest number of Good-rated employees (87).

The Kruskal–Wallis test found statistically significant departmental differences (H = 44.92, p < 0.001), but the effect was small (epsilon-squared = 0.033). Holm-corrected Dunn tests found Development significantly higher than Finance, Research & Development and Sales. Data Science (20 employees) and Finance (49) have relatively small samples, so their results should be interpreted cautiously. Departmental differences may also partly reflect the distribution of job roles.

**2. Top three factors**

The leading factors were environment satisfaction, last salary hike percentage and years since last promotion. Their permutation importance values were 0.310, 0.280 and 0.105 respectively. These are predictive importance estimates and statistical associations, not causal effects.

**3. Predictive model for hiring**

| Model                                 | Accuracy | Macro F1 | Balanced accuracy |
| ------------------------------------- | -------: | -------: | ----------------: |
| Dummy Classifier                      |   0.7292 |   0.2811 |            0.3333 |
| Recruitment – tuned Decision Tree     |   0.6208 |   0.4182 |            0.4205 |
| Full-factor – tuned Gradient Boosting |   0.9417 |   0.9134 |            0.8922 |

The recruitment model achieved Macro F1 of 0.4182 and balanced accuracy of 0.4205, compared with 0.2811 and 0.3333 for the Dummy Classifier. However, its accuracy (0.6208) was below the baseline (0.7292). It recognised 36% of Good and 15% of Outstanding employees, including only 4 of the 26 Outstanding employees in the test set. Its training Macro F1 (0.7507) was substantially higher than its cross-validation Macro F1 (0.3609), indicating overfitting.

**Conclusion:** the recruitment model should not be used to select, rank, shortlist or reject applicants.

The full-factor Gradient Boosting model achieved cross-validation Macro F1 of 0.8952, test accuracy of 0.9417, Macro F1 of 0.9134, balanced accuracy of 0.8922 and macro one-vs-rest ROC-AUC of 0.982. It correctly classified 226 of 240 test records. This model is for analysing existing employees only because it uses post-employment information.

**4. Recommendations**

- Investigate low and medium environment-satisfaction ratings through employee surveys, interviews and manager feedback. Identify specific issues involving working conditions, resources, team climate and management support before deciding on interventions.
- Review promotion criteria, career development opportunities and the timing and transparency of promotion decisions. Consider development conversations with employees who have gone a long time without progression.
- Review salary-hike and recognition processes for fairness and transparency. Assess whether salary changes reward previous performance or may contribute to future performance; the current analysis cannot establish causation.
- Investigate Finance and Sales, which have the highest share and largest count of Good ratings respectively. Compare rating proportions as well as counts, and consider differences in job-role composition. Learn from practices in Development without assuming that one department's practices will transfer unchanged to another.
- Do not use the current recruitment model to screen applicants. Collect appropriate hiring-stage information, such as structured interview assessments and job-related skills-test results, and consider rebuilding the model when sufficient applicant and subsequent performance data become available.
- Do not use gender, marital status or age to screen candidates. Any future employment-related model requires fairness assessment, independent validation and human oversight.

### 5.4 More business insights

- The target contains no Low-rated employees (rating 1). The observed improvement opportunity is therefore among the 194 employees rated Good (16.17% of the dataset), not a separately observed Low category.
- Work-life balance and overtime have statistically detectable but weak relationships with performance in the reported tests.
- Attrition was not significantly associated with performance in the reported analysis (p = 0.28).
- Salary hikes were reported as similar across job roles (p = 0.78), suggesting the observed salary-hike pattern was not explained simply by differences between job roles.
- Department and job role carry highly overlapping information. Role-level analysis can provide more specific detail, while department-level analysis remains useful for management reporting.

## 6. Limitations

- The analysis covers one company and 1,200 existing employees; it does not include actual job applicants or independently observed future applicant outcomes.
- The target contains 194 Good and 132 Outstanding employees, and no Low-rated employees. Class imbalance and the missing class limit what the models can learn.
- Cross-sectional associations do not establish cause and effect. Salary increases and promotion timing may themselves reflect previous performance decisions.
- The recruitment model is weak, shows signs of overfitting and has lower test accuracy than the majority-class baseline.
- The full-factor model uses post-employment variables and cannot be used for pre-employment screening.
- The 240-record test set was used during model development, and recruitment tuning selected settings on the same cross-validation folds used to report its score. Results may therefore be optimistic.
- The test set contains only 26 Outstanding employees, so class-specific metrics may vary with a different sample.
- The recruitment model's job role and job level inputs must represent the advertised vacancy. This assumption should be explicit because the source data records existing employees.
- Fairness and subgroup error-rate checks are still required before any operational use of a model in employment decisions.

---

**End of Summary**
