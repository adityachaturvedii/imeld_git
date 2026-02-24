# Supplementary Appendix

## Development and External Validation of the ABCD Score: A Non-invasive, Laboratory-Free Screening Tool for Fatty Liver Disease in Community Settings in India

---

## SUPPLEMENTARY TABLES

### Supplementary Table S1. Logistic Regression Coefficients for the ABCD Score

| Variable | Coefficient | Standardised Coefficient | Odds Ratio | 95% CI |
|---|---|---|---|---|
| Intercept | −1.078 | — | — | — |
| Waist Circumference | 0.346 | 4.399 | 1.413 | 1.162–1.719 |
| BMI | 0.770 | 3.349 | 2.160 | 1.776–2.628 |
| Age | 0.291 | 4.491 | 1.337 | 1.099–1.627 |
| Diabetes | 0.070 | 0.029 | 1.073 | 0.882–1.305 |

*Continuous variables were standardised (mean-centred, scaled by SD) prior to model fitting. The ABCD probability is calculated as: P(FLD) = 1 / (1 + exp(−(−1.078 + 0.346×WC_z + 0.770×BMI_z + 0.291×Age_z + 0.070×Diabetes))), where _z denotes the standardised value.*

---

### Supplementary Table S2. Five-Fold Cross-Validation Results

| Fold | N (train) | N (validation) | AUC | Sensitivity | Specificity | Accuracy |
|---|---|---|---|---|---|---|
| 1 | 2,504 | 626 | 0.761 | 78.3% | 67.2% | 70.4% |
| 2 | 2,504 | 626 | 0.792 | 80.4% | 64.5% | 69.2% |
| 3 | 2,504 | 626 | 0.790 | 87.0% | 60.4% | 68.2% |
| 4 | 2,504 | 626 | 0.787 | 77.8% | 71.0% | 73.0% |
| 5 | 2,504 | 626 | 0.755 | 64.3% | 75.3% | 72.0% |
| **Mean ± SD** | — | — | **0.777 ± 0.016** | — | — | — |

---

### Supplementary Table S3. Net Reclassification Improvement (NRI) and Integrated Discrimination Improvement (IDI)

#### Panel A: NRI Analysis

| Comparison | NRI (Total) | NRI (Events, FLD+) | NRI (Non-events, FLD−) | Interpretation |
|---|---|---|---|---|
| ABCD vs WC alone | 0.081 | 0.021 | 0.060 | Improved |
| ABCD vs BMI alone | 0.006 | 0.017 | −0.012 | Improved |
| ABCD vs FLI | −0.003 | 0.049 | −0.052 | No improvement |
| ABCD vs HSI | 0.041 | 0.074 | −0.033 | Improved |

#### Panel B: IDI Analysis

| Comparison | IDI | IS (ABCD) | IS (Reference) | Relative IDI | Interpretation |
|---|---|---|---|---|---|
| ABCD vs WC alone | 0.067 | 0.199 | 0.131 | 51.3% | Improved |
| ABCD vs BMI alone | 0.026 | 0.199 | 0.173 | 15.1% | Improved |
| ABCD vs FLI | −0.034 | 0.198 | 0.232 | −14.7% | No improvement |
| ABCD vs HSI | 0.104 | 0.198 | 0.095 | 109.4% | Improved |

*IS = discrimination slope (integrated sensitivity). NRI >0 indicates improved reclassification by the ABCD score relative to the comparator.*

---

### Supplementary Table S4. Sex-Stratified Model Performance (5-Fold Cross-Validation, Development Cohort)

| Model/Score | Type | AUC | Sensitivity (%) | Specificity (%) | PPV (%) | NPV (%) |
|---|---|---|---|---|---|---|
| **Male (n=1,958; FLD prevalence 26.0%)** | | | | | | |
| WC alone | ABCD component | 0.715 | 66.4 | 67.3 | 41.6 | 85.1 |
| BMI alone | ABCD component | 0.744 | 64.2 | 75.4 | 47.8 | 85.7 |
| WC + BMI | ABCD subset | 0.750 | 73.3 | 67.3 | 44.0 | 87.8 |
| WC + BMI + Age | ABCD subset | 0.768 | 76.4 | 65.6 | 43.9 | 88.8 |
| ABCD (all 4) | Full model | 0.769 | 71.7 | 70.3 | 45.9 | 87.6 |
| FLI | Established | 0.763 | 74.1 | 68.8 | 45.8 | 88.2 |
| HSI | — | — | — | — | — | — |
| APRI | Established | 0.511 | 76.2 | 28.0 | 27.1 | 77.0 |
| FIB-4 | Established | 0.570 | 75.4 | 37.4 | 29.7 | 81.2 |
| BARD | Established | 0.618 | 74.5 | 47.6 | 33.3 | 84.1 |
| **Female (n=1,172; FLD prevalence 35.2%)** | | | | | | |
| WC alone | ABCD component | 0.719 | 67.6 | 67.7 | 53.2 | 79.3 |
| BMI alone | ABCD component | 0.801 | 76.5 | 70.6 | 58.6 | 84.7 |
| WC + BMI | ABCD subset | 0.802 | 79.2 | 68.8 | 58.0 | 85.9 |
| WC + BMI + Age | ABCD subset | 0.803 | 76.8 | 71.4 | 59.4 | 85.0 |
| ABCD (all 4) | Full model | 0.800 | 77.2 | 69.8 | 58.2 | 84.9 |
| FLI | Established | 0.787 | 76.2 | 71.0 | 59.0 | 84.5 |
| APRI | Established | 0.544 | 68.9 | 38.3 | 37.8 | 69.3 |
| FIB-4 | Established | 0.515 | 78.8 | 28.2 | 37.4 | 71.0 |
| BARD | Established | 0.646 | 83.3 | 36.8 | 41.7 | 80.2 |

---

### Supplementary Table S5. Subgroup Performance of the ABCD Score

| Subgroup | Cohort | N | FLD Prevalence (%) | AUC | 95% CI |
|---|---|---|---|---|---|
| **By Sex** | | | | | |
| Male | Development | 1,958 | 26.0 | 0.767 | 0.741–0.791 |
| Male | Delhi | 1,689 | 60.2 | 0.749 | 0.724–0.773 |
| Female | Development | 1,172 | 35.2 | 0.793 | 0.767–0.818 |
| Female | Delhi | 1,636 | 49.5 | 0.790 | 0.769–0.810 |
| **By Age Group** | | | | | |
| 18–39 years | Development | 1,433 | 20.9 | 0.782 | 0.754–0.812 |
| 18–39 years | Delhi | 1,368 | 34.1 | 0.720 | 0.691–0.749 |
| 40–59 years | Development | 1,141 | 37.4 | 0.751 | 0.721–0.779 |
| 40–59 years | Delhi | 1,426 | 66.6 | 0.716 | 0.688–0.741 |
| ≥60 years | Development | 556 | 35.3 | 0.740 | 0.698–0.782 |
| ≥60 years | Delhi | 531 | 77.2 | 0.789 | 0.741–0.834 |
| **By Diabetes Status** | | | | | |
| No diabetes | Development | 2,433 | 27.3 | 0.767 | 0.747–0.790 |
| No diabetes | Delhi | 2,637 | 45.8 | 0.750 | 0.730–0.768 |
| Diabetes | Development | 697 | 37.2 | 0.788 | 0.752–0.821 |
| Diabetes | Delhi | 688 | 90.0 | 0.704 | 0.634–0.773 |

---

### Supplementary Table S6. Risk Stratification by ABCD Probability Categories (Development Cohort)

| Risk Category | Predicted Probability | N | FLD Cases | Observed Prevalence |
|---|---|---|---|---|
| Very Low | <20% | 1,317 | 130 | 9.9% |
| Low | 20–40% | 973 | 301 | 30.9% |
| Moderate | 40–60% | 523 | 276 | 52.8% |
| High | 60–80% | 243 | 162 | 66.7% |
| Very High | >80% | 74 | 53 | 71.6% |

---

### Supplementary Table S7. Comparison of Machine Learning Algorithms (5-Fold Cross-Validation, Development Cohort)

| Algorithm | AUC (95% CI) | Sensitivity (%) | Specificity (%) | Accuracy (%) | Balanced Accuracy (%) |
|---|---|---|---|---|---|
| Logistic Regression | 0.777 (0.763–0.791) | 69.7 | 71.8 | 71.2 | 70.8 |
| Linear Discriminant Analysis | 0.777 (0.763–0.791) | 69.3 | 72.7 | 71.7 | 71.0 |
| Random Forest | 0.775 (0.764–0.785) | 71.0 | 70.7 | 70.8 | 70.9 |
| Quadratic Discriminant Analysis | 0.772 (0.762–0.781) | 68.2 | 73.4 | 71.9 | 70.8 |
| Naive Bayes | 0.772 (0.761–0.782) | 67.9 | 72.7 | 71.3 | 70.3 |
| Gradient Boosting | 0.768 (0.756–0.780) | 69.6 | 70.2 | 70.1 | 69.9 |
| CART (Decision Tree) | 0.737 (0.719–0.756) | 68.2 | 69.7 | 69.3 | 69.0 |
| SVM (RBF Kernel) | 0.732 (0.715–0.749) | 50.8 | 84.7 | 74.7 | 67.7 |

*All algorithms used the same four ABCD predictors. Logistic regression was selected as the final model based on highest AUC, interpretability, and clinical deployability.*

---

### Supplementary Table S8. Threshold-Specific Performance of the ABCD Score

#### Panel A: Overall (n=3,130; FLD Prevalence 29.5%)

| Threshold | Sensitivity (%) | Specificity (%) | PPV (%) | NPV (%) | Accuracy (%) | Suggested Use |
|---|---|---|---|---|---|---|
| 0.10 | 96.2 | 22.9 | 34.3 | 93.5 | 44.5 | Rule-out (high sensitivity) |
| 0.15 | 92.1 | 38.8 | 38.6 | 92.1 | 54.5 | Rule-out |
| 0.20 | 85.9 | 53.8 | 43.7 | 90.1 | 63.2 | Population screening |
| 0.25 | 78.5 | 64.4 | 47.9 | 87.8 | 68.5 | General screening |
| **0.30** | **69.7** | **71.8** | **50.8** | **85.0** | **71.2** | **Balanced (Youden optimal)** |
| 0.35 | 62.5 | 78.7 | 55.0 | 83.4 | 73.9 | Moderate rule-in |
| 0.40 | 53.3 | 84.2 | 58.5 | 81.2 | 75.1 | Moderate rule-in |
| 0.50 | 36.3 | 90.7 | 62.0 | 77.3 | 74.7 | Specialist referral |
| 0.60 | 23.3 | 95.4 | 67.8 | 74.9 | 74.2 | High-specificity rule-in |

#### Panel B: Male (n=1,958; FLD Prevalence 26.0%)

| Threshold | Sensitivity (%) | Specificity (%) | PPV (%) | NPV (%) | Accuracy (%) |
|---|---|---|---|---|---|
| 0.10 | 94.7 | 27.7 | 31.5 | 93.7 | 45.1 |
| 0.20 | 80.9 | 59.2 | 41.1 | 89.8 | 64.9 |
| 0.30 | 63.5 | 76.9 | 49.2 | 85.7 | 73.4 |
| 0.40 | 47.0 | 87.8 | 57.5 | 82.5 | 77.2 |
| 0.50 | 30.3 | 92.9 | 59.9 | 79.1 | 76.6 |

#### Panel C: Female (n=1,172; FLD Prevalence 35.2%)

| Threshold | Sensitivity (%) | Specificity (%) | PPV (%) | NPV (%) | Accuracy (%) |
|---|---|---|---|---|---|
| 0.10 | 97.1 | 22.0 | 40.4 | 93.3 | 48.5 |
| 0.20 | 90.8 | 48.0 | 48.7 | 90.5 | 63.1 |
| 0.30 | 78.2 | 67.2 | 56.5 | 85.0 | 71.1 |
| 0.40 | 65.1 | 79.6 | 63.4 | 80.7 | 74.5 |
| 0.50 | 50.8 | 86.6 | 67.3 | 76.4 | 74.0 |

---

### Supplementary Table S9. Risk Stratification by Combined Anthropometric and Metabolic Categories

| Diabetes Status | Risk Category | N | FLD Cases | Observed FLD Prevalence | OR | 95% CI |
|---|---|---|---|---|---|---|
| No diabetes | Low WC + Low BMI | 1,002 | 116 | 11.6% | 1.00 (ref) | 0.76–1.31 |
| No diabetes | High WC + Low BMI | 430 | 83 | 19.3% | 1.83 | 1.34–2.49 |
| No diabetes | Low WC + High BMI | 301 | 95 | 31.6% | 3.52 | 2.58–4.81 |
| No diabetes | High WC + High BMI | 700 | 369 | 52.7% | 8.51 | 6.67–10.87 |
| Diabetes | Low WC + Low BMI | 214 | 29 | 13.6% | 1.20 | 0.77–1.85 |
| Diabetes | High WC + Low BMI | 102 | 23 | 22.5% | 2.22 | 1.34–3.68 |
| Diabetes | Low WC + High BMI | 105 | 42 | 40.0% | 5.09 | 3.29–7.87 |
| Diabetes | High WC + High BMI | 276 | 165 | 59.8% | 11.35 | 8.34–15.46 |

*Elevated WC defined as ≥90 cm (male) or ≥80 cm (female). Elevated BMI defined as ≥23 kg/m² (Asian criteria). Reference category: non-diabetic with low WC and low BMI.*

---

### Supplementary Table S10. DeLong Pairwise Comparisons of AUC (Development Cohort)

| Comparison | ABCD AUC | Comparator AUC | ΔAUC | p-value | Significant |
|---|---|---|---|---|---|
| ABCD vs FLI | 0.777 | 0.776 | −0.001 | 0.948 | No |
| ABCD vs HSI | 0.777 | 0.747 | 0.029 | <0.001 | Yes |
| ABCD vs APRI | 0.777 | 0.535 | 0.241 | <0.001 | Yes |
| ABCD vs FIB-4 | 0.777 | 0.550 | 0.226 | <0.001 | Yes |
| ABCD vs BARD | 0.777 | 0.567 | 0.209 | <0.001 | Yes |

---

### Supplementary Table S11. Performance of the ABCD Score by BMI Category (Development Cohort)

| BMI Category | N | FLD Prevalence | AUC | 95% CI |
|---|---|---|---|---|
| Underweight (<18.5 kg/m²) | 528 | 8.3% | 0.537 | 0.450–0.631 |
| Normal (18.5–22.9 kg/m²) | 1,220 | 17.0% | 0.685 | 0.643–0.720 |
| Overweight (23–24.9 kg/m²) | 492 | 34.6% | 0.629 | 0.579–0.681 |
| Obese I (25–29.9 kg/m²) | 692 | 53.2% | 0.594 | 0.554–0.637 |
| Obese II (≥30 kg/m²) | 198 | 67.2% | 0.598 | 0.508–0.681 |

*Within-category AUCs are expectedly lower than overall AUC because BMI—the strongest predictor—has restricted range within each stratum. The score retains ability to discriminate using the remaining predictors (WC, age, diabetes).*

---

### Supplementary Table S12. Age-Stratified Performance of the ABCD Score

| Age Group | Cohort | N | FLD Prevalence | AUC |
|---|---|---|---|---|
| 18–29 years | Development | 675 | 15.1% | 0.770 |
| 18–29 years | Delhi | 594 | 25.1% | 0.721 |
| 30–39 years | Development | 758 | 26.0% | 0.769 |
| 30–39 years | Delhi | 774 | 41.1% | 0.697 |
| 40–49 years | Development | 653 | 34.3% | 0.747 |
| 40–49 years | Delhi | 804 | 59.3% | 0.706 |
| 50–59 years | Development | 488 | 41.6% | 0.750 |
| 50–59 years | Delhi | 622 | 76.0% | 0.721 |
| 60–69 years | Development | 355 | 38.0% | 0.742 |
| 60–69 years | Delhi | 393 | 79.1% | 0.799 |
| ≥70 years | Development | 201 | 30.3% | 0.729 |
| ≥70 years | Delhi | 138 | 71.7% | 0.772 |

---

### Supplementary Table S13. Laboratory Parameters by FLD Status (Development Cohort)

| Variable | FLD− (Mean ± SD) | FLD+ (Mean ± SD) | p-value |
|---|---|---|---|
| ALT (U/L) | 25.2 ± 15.5 | 34.2 ± 28.1 | <0.001 |
| AST (U/L) | 31.6 ± 15.5 | 36.1 ± 19.8 | <0.001 |
| GGT (U/L) | 22.6 ± 16.9 | 28.2 ± 24.3 | <0.001 |
| Triglycerides (mg/dL) | 123.4 ± 68.3 | 160.8 ± 87.5 | <0.001 |
| Platelets (×10³/µL) | 222.4 ± 75.8 | 230.2 ± 71.8 | 0.002 |

*Laboratory parameters are shown for descriptive purposes. None are included in the ABCD score.*

---

### Supplementary Table S14. Missing Data Summary (Development Cohort)

| Variable | N Missing | % Missing | N Complete |
|---|---|---|---|
| Age | 0 | 0.0% | 3,130 |
| Gender | 0 | 0.0% | 3,130 |
| BMI | 0 | 0.0% | 3,130 |
| Waist Circumference | 0 | 0.0% | 3,130 |
| Diabetes | 0 | 0.0% | 3,130 |
| CAP (dB/m) | 0 | 0.0% | 3,130 |
| Platelets | 23 | 0.7% | 3,107 |

*All ABCD score predictors and the outcome variable (CAP) had complete data. Complete case analysis was used.*

---

### Supplementary Table S15. Comparison with Published FLD Prediction Tools

| Score | Population | N | Reported AUC | Variables Required | Validation |
|---|---|---|---|---|---|
| ABCD (this study) | South Asian (India) | 3,130 | 0.778 | Age, BMI, WC, Diabetes | External (Delhi, n=3,326) |
| FLI (Bedogni 2006) | Italian | 496 | 0.84 | BMI, WC, TG, GGT | Internal only |
| HSI (Lee 2010) | Korean | 10,724 | 0.81 | AST/ALT, BMI, DM, Sex | Internal only |
| LAP (Bedogni 2010) | Brazilian | 1,060 | 0.79 | WC, TG | Internal only |
| ZJU Index (Wang 2015) | Chinese | 7,841 | 0.82 | BMI, FPG, TG, AST/ALT | Internal only |

*The ABCD score is the only tool developed and externally validated in an Indian community-based population, and the only tool requiring no laboratory parameters.*

---

### Supplementary Table S16. Suggested Clinical Thresholds for the ABCD Score

| Clinical Scenario | Recommended Threshold | Sensitivity | Specificity | Suggested Action |
|---|---|---|---|---|
| Population screening | 0.20 | 85.9% | 53.8% | Lifestyle counselling referral |
| Primary care triage | 0.30 | 69.7% | 71.8% | Further investigation (ultrasound) |
| Specialist referral | 0.50 | 36.3% | 90.7% | Hepatology consultation |

---

### Supplementary Table S17. TRIPOD Adherence Checklist

| Item | Section | Description | Adherence |
|---|---|---|---|
| 1 | Title | Identify study as development/validation | Yes |
| 2 | Abstract | Structured summary | Yes |
| 3a | Introduction | Explain medical context | Yes |
| 3b | Introduction | Specify objectives | Yes |
| 4a | Methods | Describe source of data | Yes |
| 4b | Methods | Specify key study dates | Yes |
| 5a | Methods | Specify key elements of study setting | Yes |
| 5b | Methods | Describe eligibility criteria | Yes |
| 6a | Methods | Clearly define outcome | Yes |
| 6b | Methods | Report actions for blinding outcome | Yes |
| 7a | Methods | Define all predictors | Yes |
| 7b | Methods | Report handling of predictors | Yes |
| 8 | Methods | Sample size justification | Yes (EPV >10) |
| 9 | Methods | Handling of missing data | Yes (complete case) |
| 10a | Methods | Describe statistical methods | Yes |
| 10b | Methods | Describe model building | Yes |
| 10c | Methods | Describe model specification | Yes |
| 10d | Methods | Specify all performance measures | Yes |
| 10e | Methods | Describe validation methods | Yes (5-fold CV + external) |
| 11 | Methods | Provide risk groups if used | Yes |
| 12 | Results | Report model development method | Yes |
| 13a | Results | Describe participant flow | Yes |
| 13b | Results | Describe participant characteristics | Yes (Table 1) |
| 14a | Results | Report number of events | Yes |
| 14b | Results | Report unadjusted associations | Yes |
| 15a | Results | Present full model | Yes (coefficients) |
| 15b | Results | Explain predictor use | Yes |
| 16 | Results | Report performance measures | Yes (AUC, calibration) |
| 17 | Discussion | Discuss limitations | Yes |
| 18 | Discussion | Discuss interpretation | Yes |
| 19a | Discussion | Discuss clinical implications | Yes |
| 19b | Other | Supplementary materials | Yes |
| 20 | Other | Funding statement | Yes |

---

## SUPPLEMENTARY FIGURES

### Supplementary Figure S1. Subgroup Analysis: ABCD Score AUC by Clinical Subgroups
Grouped bar chart showing ABCD score AUC across clinical subgroups: by sex (Male 0.767, Female 0.793), age groups (18–39: 0.782; 40–59: 0.751; ≥60: 0.740), and diabetes status (No DM: 0.767; DM: 0.788) in the development cohort, with corresponding Delhi validation values. Error bars indicate 95% confidence intervals.
*(Corresponds to Figure 7 in plots/figures)*

### Supplementary Figure S2. Performance Heatmap by Sex and Feature Combination
Dual-panel heatmap showing model performance metrics (AUC, Sensitivity, Specificity, Accuracy) across 10 feature combinations for males (left) and females (right). Colour scale: red (poor, <0.55) → yellow (moderate) → green (good, >0.75). BMI-containing models consistently outperform WC-only models, especially in females (AUC 0.80 vs 0.72).
*(Corresponds to Figure 4 in plots/figures)*

### Supplementary Figure S3. Feature Importance: Standardised Logistic Regression Coefficients
Bar chart of standardised logistic regression coefficients showing relative predictor importance: BMI (highest, ~0.77), Waist Circumference (~0.35), Age (~0.29), Diabetes (~0.07). Sex-stratified analysis shows BMI importance is higher in females than males.
*(Corresponds to Figure 8 in plots/figures)*

### Supplementary Figure S4. Risk Score Distribution by FLD Status
Histogram/density plots showing ABCD probability score distribution by FLD status. FLD-negative cases cluster at lower probabilities (peak ~0.15–0.25), FLD-positive cases at higher probabilities (peak ~0.40–0.50), with moderate overlap demonstrating the score's discriminative capacity.
*(Corresponds to Figure 9 in plots/figures)*

### Supplementary Figure S5. Sensitivity-Specificity Trade-off Across Thresholds
Line plot showing sensitivity and specificity curves as functions of threshold (0.0–1.0). Curves cross at ~0.30 threshold where both metrics approximate 70%. Includes Youden's index marker at optimal threshold.
*(Corresponds to Figure 10 in plots/figures)*

### Supplementary Figure S6. Precision-Recall Curves
Precision-recall curves for development and validation cohorts. More informative than ROC for imbalanced data (29.5% prevalence in development cohort). Shows area under PR curve and comparison between cohorts.
*(Corresponds to Figure 11 in plots/figures)*

### Supplementary Figure S7. Probability Examples for Representative Patient Profiles
Visual examples showing predicted FLD probability for representative patient profiles: (1) Low-risk: young, normal BMI/WC, no diabetes → ~10% probability; (2) Moderate-risk: middle-aged, overweight, elevated WC → ~40%; (3) High-risk: older, obese, diabetic → ~75%.
*(Corresponds to Figure 12 in plots/figures)*

### Supplementary Figure S8. Confusion Matrices at Threshold 0.30
2×2 confusion matrices for both cohorts. Development: TP=643, FP=622, TN=1,586, FN=279. Validation: TP=1,580, FP=756, TN=743, FN=247. Shows the trade-off between sensitivity and specificity at the selected operating threshold.
*(Corresponds to Figure 13 in plots/figures)*

### Supplementary Figure S9. ABCD Score AUC by BMI Category
Grouped bar chart showing ABCD AUC stratified by BMI category (underweight, normal, overweight, obese) for overall, male, and female subgroups. Within-category performance reflects the restricted range of BMI within strata; the score retains discriminative ability using remaining predictors.
*(Corresponds to Figure 15 in plots/figures)*

### Supplementary Figure S10. Score Distribution Comparison by FLD Status
Violin/box plots comparing distributions of ABCD, FLI, and HSI scores between FLD+ and FLD− groups. All scores show significant separation (p<0.001), with ABCD and FLI showing greatest effect sizes.
*(Corresponds to Figure 16 in plots/figures)*

### Supplementary Figure S11. Hosmer-Lemeshow Calibration (Development and Delhi)
Dual-panel bar chart showing predicted vs observed FLD prevalence by risk decile. Close alignment indicates good calibration in both cohorts. Calibration slope: 1.00 (development), 1.08 (Delhi).
*(Corresponds to Figure 17 in plots/figures)*

### Supplementary Figure S12. Waterfall Plot of Individual Predictions
Horizontal bar chart showing ABCD probability for 50 randomly selected individuals, sorted by risk. Bars coloured by true FLD status (red=FLD+, blue=FLD−). Vertical line at threshold 0.30 shows classification boundary.
*(Corresponds to Figure 18 in plots/figures)*

### Supplementary Figure S13. Risk Category Distribution (Development vs Delhi)
Dual pie charts showing population distribution across risk categories: Very Low (<20%), Low (20–40%), Moderate (40–60%), High (>60%). Development: predominantly low-risk (rural); Delhi: higher proportion in elevated risk categories (urban, higher prevalence).
*(Corresponds to Figure 19 in plots/figures)*

### Supplementary Figure S14. Diabetes Impact on ABCD Probability by Sex
Box plots showing ABCD probability distributions stratified by diabetes status (Yes/No) and sex (Male/Female). Diabetes increases mean predicted risk by ~10–15 percentage points in both sexes. Effect more pronounced in males.
*(Corresponds to Figure 20 in plots/figures)*

### Supplementary Figure S15. BMI versus Waist Circumference Scatter Plot by FLD Status
Scatter plots (Male, Female panels) of BMI vs waist circumference, coloured by FLD status (red=FLD+, blue=FLD−). Reference lines at BMI=23 and sex-specific WC cutoffs (90 cm male, 80 cm female). FLD+ cases cluster in the upper-right quadrant (elevated both).
*(Corresponds to Figure 21 in plots/figures)*

### Supplementary Figure S16. Learning Curve
Training and validation AUC as functions of training set size (10%–100%). Both curves plateau by ~60% of data, indicating model stability and adequate sample size. Minimal gap between training and validation AUC suggests low overfitting risk.
*(Corresponds to Figure 23 in plots/figures)*

### Supplementary Figure S17. External Validation Metric Comparison
Grouped bar chart comparing six metrics (AUC, Sensitivity, Specificity, PPV, NPV, Accuracy) between development and Delhi cohorts. Shows AUC preservation (0.778→0.767) with expected shifts in other metrics due to prevalence difference (29.5%→54.9%).
*(Corresponds to Figure 24 in plots/figures)*

---

## MAPPING OF SUPPLEMENTARY MATERIALS TO SOURCE FILES

| Supplementary Item | Source Table/Figure File |
|---|---|
| Table S1 | Table6_Model_Coefficients.csv |
| Table S2 | Table10_CV_Fold_Results.csv |
| Table S3 | Table14_NRI_Analysis.csv, Table15_IDI_Analysis.csv |
| Table S4 | Table6_Model_Score_Comparison.csv, Table3_Sex_Stratified_5CV.csv |
| Table S5 | Table7_Subgroup_Analysis.csv |
| Table S6 | Table17_Prevalence_by_Risk.csv |
| Table S7 | Table7_Model_CV_Performance.csv |
| Table S8 | Table9_Threshold_Performance.csv, Table22_Threshold_Analysis.csv |
| Table S9 | Table4_Risk_Stratification.csv |
| Table S10 | Table8_DeLong_Comparisons.csv |
| Table S11 | Table11_BMI_Category_Performance.csv |
| Table S12 | Table12_Age_Stratified.csv |
| Table S13 | Table13_Lab_Values_by_FLD.csv |
| Table S14 | Table16_Missing_Data.csv |
| Table S15 | Table18_Published_Tools_Comparison.csv |
| Table S16 | Table20_Clinical_Thresholds.csv |
| Table S17 | Table19_TRIPOD_Checklist.csv |
| Figure S1 | Figure7_Subgroup_Analysis.png |
| Figure S2 | Figure4_Performance_Heatmap.png |
| Figure S3 | Figure8_Feature_Importance.png |
| Figure S4 | Figure9_Risk_Distribution.png |
| Figure S5 | Figure10_Sens_Spec_Tradeoff.png |
| Figure S6 | Figure11_PR_Curves.png |
| Figure S7 | Figure12_Probability_Examples.png |
| Figure S8 | Figure13_Confusion_Matrix.png |
| Figure S9 | Figure15_AUC_by_BMI.png |
| Figure S10 | Figure16_Score_Distribution.png |
| Figure S11 | Figure17_HL_Calibration.png |
| Figure S12 | Figure18_Waterfall_Predictions.png |
| Figure S13 | Figure19_Risk_Categories_Pie.png |
| Figure S14 | Figure20_Diabetes_Impact.png |
| Figure S15 | Figure21_BMI_WC_Scatter.png |
| Figure S16 | Figure23_Learning_Curve.png |
| Figure S17 | Figure24_External_Validation_Bar.png |
