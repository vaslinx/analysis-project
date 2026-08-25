# NHANES Data Analysis

## About project
This project demonstrates data cleaning, visualization, and statistical analysis using a sample NHANES dataset. 

## Dataset
* **Source**: NHANES — National Health and Nutrition Examination Survey
* **Publisher**: Centers for Disease Control and Prevention (CDC), USA
* **Description**: Official U.S. population data on health, nutrition, and body measurements
* **License**: Public Domain

## Project structure
* analysis.py
* project.ipynb
* project_clean.ipynb
* project.csv
* project_clean.csv

## Project Goals
* Data cleaning
* Creating categorical variables
* Calculating BMI
* Detecting outliers
* Building visualizations (histograms, boxplots, heatmaps)
* Correlation analysis

## Key Findings
**Correlation Heatmap**:
The correlation matrix shows a strong positive relationship between Weight and BMI (r = 0.95) and between Height and Weight (r = 0.94). The unexpectedly high BMI-Height correlation (r = 0.82) is explained by the fact that taller participants in this sample also tend to weigh more — weight overrides the effect of height in the BMI formula. Age shows a moderate correlation with BMI (r = 0.62), suggesting a tendency for BMI to increase with age.

**Age Distribution**:
The sample includes participants aged 17 to 81+. The largest groups are aged 40-45 and 55-60 (4 participants each), while the 75-80 group is the least represented (1 person). The overall sample size is extremely small (25 records), which significantly limits the ability to draw statistically meaningful conclusions.

**BMI Distribution**:
Most participants have a BMI in the 20-27 range, corresponding to normal weight and slight overweight. The largest group falls in the 26-27 BMI range (5 people). A small group with BMI 16-18 (3 people) likely represents children or adolescents. No values above 28 are present, which may reflect the small sample size (25 records).

**People by Age Group Distribution**:
The age group distribution confirms sample heterogeneity. The 41-60 (adult) group is the largest with 7 participants, while the 81+ (elder) group has only 2. The small size of each group (2-7 people) makes statistically meaningful analysis across age categories impossible.

**People by Age Group and Gender Distribution**:
Gender distribution is relatively balanced across most groups — in the 61-80, 18-40, and 81+ groups males and females are nearly equal (3:2, 3:3, 1:1). The only notable difference is in the 41-60 group where females slightly outnumber males (4 vs 3). The small size of each subgroup (1-4 people) makes it impossible to draw conclusions about gender differences within age categories.

**BMI by Age Group**:
BMI distribution differs noticeably across age groups. The 0-17 (child) group has the lowest median BMI (~18), consistent with normal values for children and adolescents. The 41-60 (adult) group shows the highest median BMI (~25) and the widest spread (16-28) — the only group at the boundary of overweight. Remaining groups (61-80, 18-40, 81+) have median BMI around ~24, within the normal range. The small sample size in each group limits the reliability of these observations.

**BMI by Gender**:
Median BMI is higher in males (~25) than in females (~22). The male box is wider (22-26.5) with a long lower whisker reaching 16.5 — indicating high variability. The female box is noticeably narrower (21-23) — values are more homogeneous. Two outliers are present in the female group (~27.4 and ~16-17.9) — values that differ significantly from the rest of the group. However, the small sample size (25 records) limits the reliability of conclusions about gender differences in BMI.

**BMI by Age Group (No Outliers, Z-score)**:
After outlier removal using the Z-score method (|z| > 3), the BMI distribution across age groups remained virtually unchanged — medians stayed at the same levels. The 0-17 group still shows the lowest BMI (~18) and the 41-60 group the highest (~25). This confirms that outliers had no significant impact on the overall distribution, and the findings from the previous analysis remain valid.

## Conclusion 
The analysis reveals several patterns: BMI is highest in the 41-60 age group (aout 25, at the upper boundary of normal) and lowest in children (about 18). According to the heatmap, BMI is most strongly driven by weight (r = 0.95). The unexpectedly high correlation between BMI and height (r = 0.82) is likely explained by the fact that taller participants in this sample also tend to weigh more - meaning weight overrides the effect of height in the BMI formula. Males show slightly higher BMI than females, with greater spread in values. However, drawing global conclusions about the causes of these differences is difficult - the sample size is too small for confident generalizations.

## Limitations:
* The dataset contains only 25 records, which is insufficient for statistically significant conclusions
* BMI does not account for muscle mass or body composition
* No data on diet, physical activity, or lifestyle factors
* The 81+ age group has too few observations for reliable conclusions

## Next Steps:
* Use the full NHANES dataset (thousands of records) for more reliable analysis
* Add statistical testing (t-test) to verify differences between groups
* Build a regression model to predict BMI

## How to Run
1. Clone the repository
2. Install dependencies:
   pip install pandas seaborn matplotlib
3. Open project.ipynb in Jupyter Notebook and run all cells

## Technologies
![Python](https://img.shields.io/badge/Python-3.10-blue)
![pandas](https://img.shields.io/badge/pandas-2.3.2-pink)
![seaborn](https://img.shields.io/badge/seaborn-0.13.2-red)
![matplotlib](https://img.shields.io/badge/matplotlib-3.10.7-purple)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Author
[vaslinx] · [GitHub]( https://github.com/vaslinx)
