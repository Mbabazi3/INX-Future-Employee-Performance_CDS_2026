# Final Project Requirement

## INX Future Inc. Employee Performance Analysis

**IABAC Project Code:** 10281\
**Project:** Employee Performance Analysis\
**Organization:** INX Future Inc.\
**Document purpose:** Record the original business problem, project
objectives, dataset characteristics, analytical scope, implemented
modelling decisions, verified results and remaining validation
requirements.

---

## 1. Business Background

INX Future Inc. is presented in the project scenario as a leading data
analytics and automation company. Its employee performance index is
steady, but the company has experienced a decline in service-delivery
performance and an eight-percentage-point drop in client satisfaction.

Leadership does not want to solve the problem by laying off employees or
taking punitive action without understanding the underlying causes. Such
actions could further affect employee morale and the company's
reputation as an employer.

The CEO therefore seeks a data-driven investigation of employee
performance. The project is intended to identify meaningful performance
patterns, understand factors associated with employee ratings, provide
indicators that may inform management decisions and investigate whether
employee performance can be predicted from available information.

## 2. Business Problem and Project Objectives

The central business problem is to understand the factors associated
with employee performance at INX Future Inc. and provide evidence that
can guide appropriate action to improve performance while protecting
employee morale.

The project is expected to:

1.  Analyse employee performance across departments.
2.  Identify the three most important factors affecting or associated
    with employee performance.
3.  Develop and evaluate a trained machine learning model that predicts
    employee performance from input factors, with the project scenario
    identifying recruitment as an intended use case.
4.  Recommend practical actions that could help improve employee
    performance based on the analysis.

The analysis distinguishes between information available when recruiting
a new employee and workplace or employment information observed after an
employee has joined the organization. This distinction is necessary
because post-hire information cannot automatically be treated as a valid
input to a recruitment-time prediction model.

## 3. Required Business Insights and Where They Are Addressed

---

\# Required insight Expected output Main project
location

---

1 Department-wise Department-level Analysis, section
performance counts, 2
performance  
 distributions and  
 comparisons,  
 supported by  
 appropriate  
 statistical tests  
 and visualizations

2 Top three factors Three leading Analysis, section
associated with factors, supported 3
employee by statistical  
 performance analysis, feature  
 importance and  
 interpretation of  
 relationship  
 direction

3 A trained model Recruitment-time Analysis,
that predicts model evaluated sections 5 and 6
employee against a  
 performance baseline, with a  
 separate  
 full-factor model  
 for understanding  
 existing  
 employees;  
 intended use and  
 limitations  
 clearly stated

4 Recommendations Practical Summary, section
to improve recommendations 5.3
employee linked to the  
 performance findings and  
 business problem

---

## 4. Dataset Description and Data Quality

### 4.1 Dataset source

The supplied project dataset is the INX Future Inc. Employee Performance
dataset.

**Source file:**
`INX_Future_Inc_Employee_Perform_CDS_Project2_Data_V1.8.xls`

**Workbook worksheets:** - `INX_Future_Inc_Employee_Perform` ---
employee records. - `Data Definitions` --- descriptions of the dataset
fields.

The dataset was supplied through the programme and was not collected
independently by this project.

### 4.2 Dataset structure

The processed dataset contains **1,200 employee records and 28
columns**.

Dataset element Description

---

Observation unit An employee record
Identifier `EmpNumber`
Target variable `PerformanceRating`
Predictive task Classification of employee performance rating
Identifier columns 1
Target columns 1
Ordinal variables 7
Nominal variables 8
Numerical variables 11

The variable counts account for all 28 columns: one identifier, one
target, seven ordinal, eight nominal and eleven numerical variables.

### 4.3 Target distribution

The target variable, `PerformanceRating`, contains three observed
classes:

    Rating Category        Employees    Percentage

---

         2 Good                  194        16.17%
         3 Excellent             874        72.83%
         4 Outstanding           132        11.00%
           **Total**       **1,200**   **100.00%**

Rating 1 (Low) does not occur in the supplied observations. There are
therefore no observed Low performers in this dataset, and the models
cannot learn to predict that category.

### 4.4 Data quality and reference files

The processing notebook records the following validation results:

- No missing values.
- No duplicate employee records or duplicate identifiers.
- No blank or padded categorical text values.
- No identified logical inconsistencies in the reviewed fields.

The project reference files include:

- `Data_Definitions.csv`
- `Ordinal_Labels.json`
- `Data_Dictionary.csv` --- a 28-row dictionary recording field
  meaning, type and analytical role.

`Attrition` is treated as a post-employment outcome and is not used as a
predictor in the modelling feature sets.

## 5. Constraints and Modelling Assumptions

### 5.1 Availability of information at hiring

A recruitment-time model can only use information reasonably available
before an applicant joins the organization.

Environment satisfaction, salary hike, promotion history, overtime and
tenure are observed after employment begins. They are therefore not
valid recruitment-time inputs.

### 5.2 Two distinct modelling tracks

Two models are maintained to answer different questions:

1.  **Recruitment model:** uses six hiring-related features to
    investigate whether the available information contains useful signal
    for predicting the performance categories.
2.  **Full-factor model:** uses 22 employee attributes, including
    post-hire information, to analyse performance patterns and identify
    influential factors among existing employees.

The full-factor model must not be represented as a pre-employment or
recruitment-screening model.

### 5.3 Existing employees as a proxy for applicants

The dataset contains existing employee records, not a dataset of
applicants with independently observed future performance outcomes. The
recruitment model therefore uses existing employees as a proxy to
investigate the predictive value of the available hiring-time
attributes. Its results do not establish how accurately future
applicants' performance can be predicted.

### 5.4 Sensitive and excluded attributes

The recruitment model excludes:

- `Gender`
- `MaritalStatus`
- `Age`
- `DistanceFromHome`

Age is retained in the full-factor model for analysis of existing
employees. Sensitive attributes may be used for auditing model
behaviour, but their presence in the dataset does not justify using them
to screen applicants.

### 5.5 Causation and outliers

Salary increases and promotion history may reflect previous performance
assessments rather than cause subsequent performance. Statistical
relationships and model feature importance are interpreted as
associations, not proof of causation.

Outliers identified during exploration are treated as valid observations
and retained unless a specific data-quality issue is established.

## 6. Analytical Scope and Methods

The project covers:

- Data understanding, validation and preparation.
- Exploratory analysis of employee characteristics and performance.
- Department-level performance analysis.
- Statistical investigation of relationships between employee
  characteristics and performance.
- Feature availability assessment and feature selection.
- Feature engineering.
- Development, comparison and evaluation of classification models.
- Interpretation of model results and business recommendations.

### 6.1 Department-wise performance

Department performance is examined using employee counts, performance
distributions and summary statistics.

The Kruskal--Wallis test is used to assess whether performance
distributions differ across departments. Effect size is reported to
describe the magnitude of the difference. Where appropriate, Dunn's
pairwise comparisons with Holm correction are used to identify
department pairs that differ while controlling for multiple comparisons.

### 6.2 Statistical analysis of employee factors

The project uses statistical tests appropriate to the variable types and
questions, including:

- Spearman correlation for monotonic relationships involving ordinal
  or ranked variables.
- Kruskal--Wallis tests for comparing distributions across groups.
- Chi-square tests for relationships between categorical variables.
- Effect sizes alongside p-values to distinguish statistical
  significance from practical magnitude.

### 6.3 Feature importance

Permutation importance is used to assess how much the full-factor
model's performance changes when individual features are permuted.
Exploratory analysis is used to interpret the direction of the
relationship between leading predictors and performance.

Feature importance describes model reliance on a feature. It does not
establish that changing the feature will cause employee performance to
change.

## 7. Modelling Design and Feature Sets

### 7.1 Recruitment-time model

**Purpose:** Assess whether attributes available at recruitment contain
sufficient predictive information to distinguish Good, Excellent and
Outstanding performance among the observed employee records.

The current training and prediction notebooks implement these six
recruitment features:

1.  `EducationBackground`
2.  `EmpJobRole`
3.  `EmpEducationLevel`
4.  `EmpJobLevel`
5.  `NumCompaniesWorked`
6.  `PriorWorkExperienceYears`

`PriorWorkExperienceYears` is derived as:

`TotalWorkExperienceInYears - ExperienceYearsAtThisCompany`

**Decision on `EmpJobLevel`:** The current notebook implementation
retains `EmpJobLevel`, on the assumption that it represents the
seniority level of the vacancy being recruited for. This assumption must
be applied carefully: the source employee dataset records an employee's
job level. For recruitment use, the value must represent the advertised
position, not an applicant's current or future employment level. The
training and prediction feature lists must remain consistent.

`EmpDepartment` is not included in the recruitment feature list; the
feature assessment identifies a strong association between department
and job role. The recruitment feature set also excludes Gender, Marital
Status, Age and DistanceFromHome.

### 7.2 Full-factor model

**Purpose:** Analyse performance patterns among existing employees and
identify the employee and workplace factors most influential to model
predictions.

The current implementation uses 22 predictors:

**Nominal variables** - `EducationBackground` - `EmpJobRole` -
`BusinessTravelFrequency` - `OverTime`

**Ordinal variables** - `EmpEducationLevel` -
`EmpEnvironmentSatisfaction` - `EmpJobInvolvement` - `EmpJobLevel` -
`EmpJobSatisfaction` - `EmpRelationshipSatisfaction` -
`EmpWorkLifeBalance`

**Numerical variables** - `Age` - `DistanceFromHome` - `EmpHourlyRate` -
`NumCompaniesWorked` - `EmpLastSalaryHikePercent` -
`TotalWorkExperienceInYears` - `TrainingTimesLastYear` -
`ExperienceYearsAtThisCompany` - `ExperienceYearsInCurrentRole` -
`YearsSinceLastPromotion` - `YearsWithCurrManager`

`EmpDepartment` is excluded from this model because it is highly
associated with `EmpJobRole` in the analysis (Cramér's V = 0.9754).
`EmpNumber` is excluded because it is an identifier. `Attrition` is
treated as a post-employment outcome and is not a predictor.
`PerformanceRating` is the target variable.

The current final model is a tuned Gradient Boosting Classifier.

## 8. Model Evaluation and Success Measures

### 8.1 Evaluation approach

The modelling workflow uses a stratified 80/20 train-test split:

- Training set: 960 records.
- Test set: 240 records.
- Random state: 42.

Cross-validation is performed using the training data, followed by
evaluation on the held-out test set.

A Dummy Classifier that always predicts the majority class (Excellent)
is used as the baseline. Since the target is imbalanced, accuracy alone
is insufficient.

The main evaluation measures are:

- Macro F1.
- Balanced accuracy.
- Per-class precision and recall.
- Confusion matrix.
- ROC-AUC where probability estimates and the multiclass setting
  support its use.

Cross-validation results and held-out test results are reported
separately and are not treated as interchangeable estimates.

### 8.2 Dummy baseline

The majority-class Dummy Classifier test-set results are:

Measure Result

---

Accuracy 0.7292
Macro F1 0.2811
Balanced accuracy 0.3333

### 8.3 Recruitment-time model results

The current training notebook reports the following results for the
tuned Decision Tree and the Dummy Classifier:

Measure Recruitment Decision Tree Dummy Classifier

---

Held-out test accuracy 0.6208 0.7292
Held-out test macro F1 0.4182 0.2811
Held-out test balanced accuracy 0.4205 0.3333
Cross-validation macro F1 0.3609 0.2809

Recruitment model held-out test F1 by class:

Class F1-score

---

Good 0.35
Excellent 0.76
Outstanding 0.15

The recruitment model has limited predictive performance, particularly
for Outstanding employees. It has lower accuracy than the majority-class
baseline, although its macro F1 and balanced accuracy are higher. These
results do not support using the model to screen, rank or reject
applicants.

### 8.4 Full-factor model results

The current tuned Gradient Boosting model reports:

Measure Result

---

Cross-validation macro F1 0.8952
Held-out test accuracy 0.9417
Held-out test macro F1 0.9134
Held-out test balanced accuracy 0.8922
Held-out test macro one-vs-rest ROC-AUC 0.9820

Held-out test recall by class:

Performance category Recall

---

Good 0.90
Excellent 0.97
Outstanding 0.81

These results apply to the full-factor model, which uses information
about existing employees. They must not be presented as evidence of
recruitment-time predictive performance.

## 9. Three Leading Full-Factor Predictors

The training notebook's held-out-test permutation importance results
are:

Predictor Mean importance Standard deviation across permutations

---

`EmpEnvironmentSatisfaction` 0.310206 0.042368
`EmpLastSalaryHikePercent` 0.279896 0.024963
`YearsSinceLastPromotion` 0.105447 0.027177

The EDA reports a negative Spearman association between
`YearsSinceLastPromotion` and `PerformanceRating` (−0.2697). The mean
time since the last promotion was:

Performance category Mean years since last promotion

---

Good 3.70
Excellent 1.91
Outstanding 1.86

This indicates that employees in the higher performance categories
generally had shorter periods since their last promotion. It does not
establish that promotion causes higher performance; promotion history
may itself reflect prior performance assessments.

The standard deviations shown for permutation importance measure
variation across the 20 permutation repeats on the same test set. They
are not confidence intervals and do not measure stability across
independent samples or cross-validation folds.

## 10. Fairness, Responsible Use and Limitations

- Gender, marital status and age are sensitive or potentially
  sensitive attributes. Model prediction errors should be examined
  across these groups before any operational use.
- DistanceFromHome is excluded from recruitment features in the
  current design.
- Fairness analysis should report group sample sizes and relevant
  error measures, including class-level recall and
  false-positive/false-negative rates where meaningful. Age should be
  examined using clearly defined age bands and sample sizes.
- Sensitive attributes are for auditing model behaviour, not for
  screening applicants.
- The recruitment model must not be used to screen, rank or reject
  candidates. The available hiring-related features do not provide
  sufficiently reliable prediction across all performance categories.
- The full-factor model is intended for analysis of existing
  employees. It uses post-hire attributes, including satisfaction,
  salary changes and promotion history, and is not suitable for
  pre-employment assessment.
- Salary increases and promotion history may follow previous
  performance assessments. Predictive importance does not establish
  causation.
- The dataset contains existing employees rather than prospective
  applicants with independently observed future outcomes. Recruitment
  predictions therefore do not establish actual future hiring
  outcomes.
- The dataset contains no examples of the Low performance category.
  The models cannot predict a category they were not trained to
  recognise.
- The held-out test set has been used during model development and
  comparison. Reported test performance may therefore be optimistic
  and requires independent validation before deployment.
- Predictions must not be the sole basis for hiring, promotion,
  compensation, disciplinary or other consequential employment
  decisions. Human judgement, fair procedures and further validation
  remain necessary.

## 11. Additional Validation Before Final Sign-off

The following status reflects inspection of the three current notebooks
supplied in this conversation. Items described as not found should be
checked against any later notebook changes before final submission.

---

Validation item Current status

---

Department Kruskal--Wallis test, Implemented in the EDA notebook
effect size and Holm-adjusted Dunn  
 comparisons

Direction of the Implemented and supported by EDA
`YearsSinceLastPromotion`  
 relationship

Three leading full-factor Implemented using 20 repeats on the
permutation importance values held-out test set

Full-factor balanced accuracy and Implemented
per-class recall

Full-factor multiclass ROC-AUC Implemented

Statistical permutation test of Not found in the current uploaded
model performance against chance or notebooks
a baseline

Recruitment-model ROC-AUC Not found in the current uploaded
notebooks

Fairness audit of model prediction Not found in the current uploaded
errors by gender, marital status notebooks
and age groups

Grouped permutation importance Not found in the current uploaded
notebooks

Importance stability and Not found in the current uploaded
uncertainty estimates across notebooks
cross-validation folds

---

## 12. Project Structure and Completion Criteria

### 12.1 Project deliverables

**Notebooks** - Data processing. - Exploratory data analysis. -
Visualisation. - Model training. - Model prediction.

**Documents** - Requirement. - Analysis. - Summary.

### 12.2 Completion criteria

The project will be considered complete when it:

1.  Addresses all four expected business deliverables.
2.  Documents data preparation, feature definitions and modelling
    decisions transparently.
3.  Reports department-level differences with appropriate statistical
    tests, effect size and corrected post-hoc comparisons where
    applicable.
4.  Identifies and interprets the three leading full-factor predictors
    without making causal claims.
5.  Evaluates the recruitment-time and full-factor models as separate
    modelling tasks and compares them with a Dummy Classifier baseline.
6.  Reports class-sensitive evaluation metrics and clearly states the
    limitations of each model.
7.  Completes or explicitly documents the additional validation items in
    Section 11.
8.  Provides practical recommendations supported by the analysis and
    appropriate responsible-use safeguards.

**Submission deadline:** Seven days from receipt of the project brief,
11:59 PM. **12/01/2026**

---

**Reference:** IABAC, _CDS Project 2 --- INX Future Inc. Employee
Performance_, Project Code 10281, supplied project brief.
