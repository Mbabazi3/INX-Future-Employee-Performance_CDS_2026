# Analysis

## INX Future Inc. Employee Performance Analysis

Interpretation of the data and the choices made, from data processing to
model evaluation.

## 1. Data processing and transformations

- Dataset: 1,200 employees and 28 columns. The target,
  `PerformanceRating`, has three observed classes: Good (194; 16.17%),
  Excellent (874; 72.83%) and Outstanding (132; 11.00%). No Low-rated
  employees are present.
- Processing checks recorded: missing values, three kinds of
  duplicates, blank and whitespace values, logical consistency of age,
  experience and tenure, valid ordinal and nominal values (16 of 16
  passed), and numerical ranges (11 of 11 passed).
- **Result: no cleaning was needed.** The processed file was compared
  with the raw data after saving; nine checks passed. No values were
  changed, removed or capped.
- Outliers: the IQR rule flagged seven numerical variables. For
  example, 15.67% of `TrainingTimesLastYear` were flagged, although
  this is a discrete count from 0 to 6. Values were retained because
  they were considered plausible.
- Modelling transformations:
  - `PriorWorkExperienceYears` =
    `TotalWorkExperienceInYears - ExperienceYearsAtThisCompany`
    (mean 4.25 years; median 2; 32.9% have none).
  - Nominal variables were one-hot encoded; unknown categories are
    ignored at prediction time.
  - Scaling was applied to Logistic Regression and Support Vector
    Classifier; tree-based models used raw values.
  - `EmpDepartment` was excluded from the models because it is
    highly associated with `EmpJobRole`.
- Rare categories: 13 of 19 job roles represent fewer than 5% of
  employees. They were retained without grouping.

## 2. Department-wise performance (insight 1)

Department Employees Mean rating

---

Development 361 3.09
Data Science 20 3.05
Human Resources 54 2.93
Research & Development 343 2.92
Sales 373 2.86
Finance 49 2.78

- All departments have a median rating of 3 (Excellent). Development
  has the highest Outstanding proportion (12.19%); Finance has the
  highest Good proportion (30.61%); Sales has the largest number of
  Good ratings (87).
- Kruskal--Wallis: H = 44.92, p \< 0.001; effect size
  (epsilon-squared) = 0.033. Differences are statistically
  significant, but the effect is small.
- Holm-corrected Dunn tests: Development is higher than Finance (p =
  0.0008), Research & Development (p = 0.0002) and Sales (p \<
  0.0001). The other 12 pairs are not significant.
- Data Science (20 employees) and Finance (49) have small samples, so
  their results should be interpreted cautiously.
- Department and job role are highly associated (Cramér's V = 0.9754;
  18 of 19 roles occur in one department). Department differences may
  partly reflect the roles within each department.
- **\[confirm\]** Department-level drivers, such as overtime and
  environment satisfaction, and whether the environment-satisfaction
  pattern holds within departments, have not been examined.

## 3. Factors associated with performance (insight 2)

### Exploratory associations

---

Factor Statistic Interpretation

---

Environment Spearman = 0.397 Strongest ordinal
satisfaction association. 39.1% of
employees at Low and
40.5% at Medium
satisfaction are rated
Good, compared with
0.8% at High and Very
High.

Last salary hike Spearman = 0.274; Median hike: 21% for
percentage Kruskal--Wallis H = Outstanding, compared
235.6 with 14% for Good and
Excellent.

Years since last Spearman = -0.270; H = Good performers average
promotion 124.9 3.70 years since
promotion, compared
with 1.91 for Excellent
and 1.86 for
Outstanding.

Work-life balance Spearman = 0.114; H = Weak association; mean
18.7 2.99 for Outstanding
and 2.63 for Good.

Overtime Chi-square = 11.28, p = Statistically
0.0035; Cramér's V = significant but weak
0.097 association.

Job satisfaction, Not significant in the No statistically
relationship reported tests significant
satisfaction, relationship
attrition, education identified.
background, gender and  
 business travel

---

### Full-factor model permutation importance

Permutation importance was measured on the test set using Macro F1 and
20 repeats.

    Rank Factor                          Mean importance

---

       1 Environment satisfaction                  0.310
       2 Last salary hike percentage               0.280
       3 Years since last promotion                0.105
       4 Job role                                  0.069
       5 Years in current role                     0.058

The exploratory analysis and permutation importance agree on the top
three factors. These are the answer to insight 2.

**Caveats** - Salary increases and promotions may follow performance
ratings rather than cause them. The results show association, not
causation. - None of the three leading factors is available at the
recruitment stage. - Importance was calculated on the test set, which
was also used during model development. It applies to this model and
evaluation set; grouped importance and direction-of-effect analysis are
not established by permutation importance alone.

## 4. Correlation, interactions and feature selection

- Numerical predictors include correlated tenure measures: company
  tenure with current role (0.87), company tenure with current manager
  (0.84), current role with manager (0.75), and age with total
  experience (0.65). The largest VIF was 4.55, below the selected
  threshold of 5; the variables were retained in the full-factor
  model.
- Ordinal predictors were weakly correlated; the strongest
  relationship was 0.109 between education level and job level.
- Department and job role are redundant (Cramér's V = 0.9754). Job
  role was retained because it describes the position more
  specifically.
- **Recruitment model features (six):** `EducationBackground`,
  `EmpEducationLevel`, `EmpJobRole`, `EmpJobLevel`,
  `NumCompaniesWorked` and `PriorWorkExperienceYears`.
- Excluded from recruitment: post-employment variables, department,
  business travel, hourly rate, age, gender, marital status and
  distance from home. Sensitive attributes are excluded from
  recruitment prediction; age remains in the full-factor model for
  existing-employee analysis.
- Feature-set comparison (four, five and six features) showed small
  differences. The six agreed features were retained. Decision Tree
  Macro F1 was approximately 0.33 across the candidate sets.
- Job level had a weak negative association with performance (Spearman
  = -0.081, p = 0.005).
- **\[confirm\]** The training notebook should explicitly document why
  PCA was not used. Interactions were not manually engineered;
  tree-based models can learn non-linear splits and interactions.
- **Important recruitment input assumption:** `EmpJobRole` and
  `EmpJobLevel` must describe the vacancy, not the applicant's current
  or future job. They cannot distinguish applicants applying for the
  same role and level.

## 5. Algorithm and training (insight 3)

- **Algorithms compared:** Logistic Regression, Decision Tree, Random
  Forest, Support Vector Classifier and Gradient Boosting.
- **Data split:** stratified 80/20 split (960 training, 240 test;
  `random_state=42`). Models were compared using cross-validation on
  the training data. Macro F1 was the main selection measure,
  alongside accuracy, balanced accuracy and class-level metrics.
- **Dummy baseline:** always predicts Excellent.

### Test results (240 records)

---

Model Accuracy Macro F1 Balanced Recall: Good
accuracy / Excellent /
Outstanding

---

Dummy baseline 0.7292 0.2811 0.3333 0 / 1.00 / 0

Recruitment: 0.6208 0.4182 0.4205 0.36 / 0.75 /
tuned Decision 0.15
Tree

Full-factor: 0.9417 0.9134 0.8922 0.90 / 0.97 /
tuned Gradient 0.81
Boosting

---

### Recruitment model

- Decision Tree was tuned by GridSearchCV (216 combinations; five-fold
  stratified cross-validation). Selected settings included entropy,
  minimum leaf size 2, minimum split size 5 and class weights
  favouring Good and Outstanding.
- Cross-validation Macro F1 was 0.3609. Test Macro F1 was 0.4182, but
  test accuracy (0.6208) was below the Dummy baseline (0.7292).
- Training Macro F1 was 0.7507, a gap of approximately 0.39 from
  cross-validation, indicating overfitting. The model identified only
  4 of 26 Outstanding employees.
- **Conclusion:** the recruitment model has limited predictive value
  and must not be used to screen, rank, shortlist or reject
  applicants.

### Full-factor model

- Gradient Boosting had the strongest initial cross-validation results
  (accuracy 0.9229; Macro F1 0.8814).
- RandomizedSearchCV evaluated 40 parameter combinations using
  five-fold cross-validation. The tuned model used approximately 285
  estimators, learning rate 0.01015, depth 5 and subsample 0.7069.
- Tuned cross-validation Macro F1 was 0.8952; test accuracy was
  0.9417, Macro F1 0.9134, balanced accuracy 0.8922 and macro
  one-vs-rest ROC-AUC 0.982.
- It correctly classified 226 of 240 test records.
- **Conclusion:** the full-factor model performs strongly for analysis
  of existing employees. It includes post-employment information and
  is not a recruitment model.

**Why the models differ:** hiring-time features contain much less
predictive information than the full set of employee and workplace
attributes. The full-factor model includes environment satisfaction,
salary increases and promotion history, which are unavailable at hiring
and may partly reflect previous performance decisions.

**Limits:** the test set was reused during model development and
contains only 240 records, including 26 Outstanding employees. Test
results may be optimistic and need independent validation.

## 6. Fairness and use in hiring

- The recruitment model is weak: it identifies only 4 of 26
  Outstanding test employees and has lower accuracy than always
  predicting Excellent. It must not be used to screen or rank
  applicants.
- Gender, marital status, age and distance from home are excluded from
  the recruitment model. Age is included in the full-factor model for
  existing-employee analysis only.
- Job role and job level describe the vacancy; they cannot distinguish
  applicants applying for the same post.
- Neither model should be the sole basis for hiring, promotion,
  compensation or other consequential employment decisions.

## 7. Outstanding analytical checks and limitations

1. Further validate the recruitment model to establish whether its improvement over the Dummy Classifier is reliable, potentially through permutation testing or repeated cross-validation.
2. Complete a fairness audit across relevant employee groups before considering any operational use of the models.
3. Further investigate whether the relationships between performance, environment satisfaction and overtime persist within individual departments.
4. Confirm that recruitment prediction inputs for job role and job level describe the advertised vacancy rather than an applicant's current or future position.
5. The full-factor model is intended for existing-employee analysis and should not be used for recruitment predictions.
6. Neither model should be the sole basis for hiring, promotion, compensation or other consequential employment decisions.
