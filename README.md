# NHANES-Health-Risk-Projects

### Can Clinical Data Reveal Hidden Health Risks?
*A Multivariate Approach to Identifying Latent Health Profiles*

**Data Analysis · Unsupervised Learning · Clustering · Statistical Diagnostics · Public Health Analytics**

## Project Overview
This project investigates whether adult health risk is better understood as a set of distinct latent profiles or as a continuum. Using the **NHANES 2013–2014** dataset, I analyze clinical measurements to identify hidden health structures and assess whether the resulting risk groups are both **interpretable** and **robust**.

The practical motivation is to support more precise **screening, follow-up, and resource allocation** in public health settings. Rather than relying only on overall averages, this project examines whether meaningful low-risk, high-risk, and intermediate-risk groups emerge from the data.

## Dataset
- **Source:** NHANES 2013–2014
- **Population:** 5,367 U.S. adults
- **Final analytical sample:** 4,931 complete-case observations
- **Clinical variables used:**
  - Waist circumference
  - BMI
  - Systolic blood pressure
  - Diastolic blood pressure
  - Total cholesterol
  - HDL cholesterol
  - Glycohemoglobin
  - Creatinine

Demographic variables such as **age, income, gender, education, and race/ethnicity** were used for post-hoc interpretation of the identified health profiles.

## Methods
The analysis follows a multi-step framework:

1. **Data cleaning and preprocessing**
   - Removed ID variables
   - Excluded height and weight to reduce redundancy with BMI
   - Standardized clinical variables
   - Applied a complete-case approach to handle missing values

2. **Exploratory Data Analysis**
   - Examined skewness, outliers, and variable dependence
   - Used Bartlett’s test, KMO, and Mardia’s test to assess the data structure

3. **PCA (dimension reduction)**
   - Reduced the clinical variables into a lower-dimensional representation
   - Retained 3 components based on parallel analysis

4. **GMM (latent profile identification)**
   - Applied Gaussian Mixture Modeling to the retained PCA scores
   - Selected a 3-cluster solution using BIC and interpretability considerations

5. **ICA (mechanism interpretation)**
   - Used ICA to interpret the physiological dimensions underlying the clusters

6. **Demographic interpretation**
   - Compared clusters across age, income, gender, education, and race/ethnicity

7. **Robustness check**
   - Repeated the clustering pipeline with kernel PCA to test whether the identified structure depends heavily on the original linear representation

## Key Findings
- The project identifies **three interpretable health profiles**:
  - **Low-risk group**
  - **High-risk group**
  - **Intermediate-risk group**

- The **high-risk group** shows elevated obesity, blood pressure, glycohemoglobin, and creatinine, indicating a **multi-burden health profile** rather than a single abnormal indicator.

- ICA suggests that the cluster structure is driven by multiple physiological dimensions, especially:
  - **Obesity**
  - **Cardiovascular risk**
  - **Kidney–metabolic dysfunction**

- Demographic interpretation shows that the high-risk group tends to be:
  - older,
  - lower in income ratio,
  - relatively lower in educational attainment.

- The robustness check shows that the **high-risk cluster remains stable** across nonlinear representations, while the boundary between low-risk and intermediate-risk individuals is less sharp.

## Main Insight
The strongest and most consistent conclusion is the existence of a **distinct and robust high-risk health profile**. At the same time, the weaker separation between lower-risk and intermediate-risk individuals suggests that **health risk is partly discrete and partly continuous**.

This implies that in practice:
- **high-risk group identification** can serve as a stable intervention target,
- while **intermediate-risk individuals** may be better managed with **continuous scoring or gradient-based monitoring** rather than rigid classification.

## Repository Structure
```bash
.
├── Project_3.ipynb          # Main analysis notebook
├── nhanes_data.csv          # Dataset used in the project
├── sta437_report_3.pdf      # Final report
└── README.md                # Project overview
