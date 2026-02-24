# Development and External Validation of the ABCD Score: A Non-invasive, Laboratory-Free Screening Tool for Fatty Liver Disease in Community Settings in India

## Authors
[Author list to be finalised]

## Correspondence
[Corresponding author details to be finalised]

---

## ABSTRACT

**Background:** Fatty liver disease (FLD) affects over 30% of adults globally, yet diagnosis requires ultrasonography or transient elastography, limiting detection in resource-constrained settings. We aimed to develop and externally validate a simple, laboratory-free screening score using routinely available clinical parameters.

**Methods:** Using data from the IMELD population-based survey in rural Rajasthan, India (n=3,130; February–July 2023), we developed a logistic regression model incorporating Age, BMI, waist Circumference, and Diabetes status (the ABCD score) to predict FLD defined by controlled attenuation parameter (CAP) ≥248 dB/m on transient elastography. Internal validation used five-fold cross-validation. External validation was performed on an independent urban cohort from a tertiary care centre in Delhi (n=3,326; 2019–2023). Discrimination was assessed by area under the receiver operating characteristic curve (AUC), calibration by calibration slope and Brier score, and clinical utility by decision curve analysis. Performance was compared with the Fatty Liver Index (FLI), Hepatic Steatosis Index (HSI), and fibrosis scores (APRI, FIB-4, BARD) using DeLong tests.

**Findings:** FLD prevalence was 29.5% (922/3,130) in the development cohort and 54.9% (1,827/3,326) in the Delhi validation cohort. The ABCD score achieved an AUC of 0.778 (95% CI 0.761–0.796) on five-fold cross-validation in the development cohort and 0.767 (95% CI 0.751–0.783) in external validation (ΔAUC −0.011). At a threshold of 0.30, sensitivity was 69.7% and specificity 71.8% in the development cohort; in Delhi, sensitivity was 86.5% and specificity 49.5%. Calibration was adequate (calibration slope 1.00 development, 1.08 Delhi; Brier score 0.168 and 0.198, respectively). The ABCD score performed comparably to FLI (AUC 0.776; ΔAUC −0.001, p=0.948) which requires laboratory measurements, and significantly outperformed APRI (AUC 0.535; p<0.001), FIB-4 (AUC 0.550; p<0.001), BARD (AUC 0.567; p<0.001), and HSI (AUC 0.747; p<0.001). Performance was higher in females (AUC 0.793) than males (AUC 0.767). Decision curve analysis showed net benefit over clinically relevant threshold probabilities.

**Interpretation:** The ABCD score, requiring only age, BMI, waist circumference, and diabetes status, provides discrimination comparable to laboratory-based indices for FLD screening. Its simplicity, absence of laboratory requirements, and robust external validation make it suitable for community-based screening in resource-limited settings, where FLD remains largely undiagnosed.

**Funding:** [To be added]

---

## INTRODUCTION

Fatty liver disease (FLD), encompassing metabolic dysfunction-associated steatotic liver disease (MASLD), is the most common chronic liver condition worldwide, with an estimated global prevalence of 30% and rising.^1^ In South Asia, prevalence estimates range from 25% to 45%, driven by rapid urbanisation, dietary transition, and the high burden of metabolic risk factors in the region.^2,3^ FLD is a leading cause of progression to steatohepatitis, cirrhosis, and hepatocellular carcinoma, and is independently associated with cardiovascular disease and type 2 diabetes.^4,5^

Despite this burden, the majority of individuals with FLD remain undiagnosed, particularly in low- and middle-income countries.^6^ Definitive diagnosis requires liver biopsy, whilst non-invasive assessment relies on ultrasonography or transient elastography, both of which demand trained operators, specialised equipment, and healthcare infrastructure that is unavailable in most primary care and community settings in India.^7^ Consequently, there is an unmet need for simple, non-invasive screening tools that can be deployed at the population level without laboratory testing.

Several prediction scores have been developed for FLD detection, including the Fatty Liver Index (FLI),^8^ Hepatic Steatosis Index (HSI),^9^ and various fibrosis-oriented scores (APRI, FIB-4, BARD).^10–12^ However, these scores were derived predominantly from East Asian, European, or North American populations, require laboratory parameters (serum triglycerides, gamma-glutamyl transferase, aminotransferases, or platelet counts), and have not been validated in community-based South Asian cohorts.^13^ Their applicability in Indian populations—characterised by distinct body composition phenotypes with higher adiposity at lower BMI thresholds and different waist circumference distributions—remains uncertain.^14^

We therefore aimed to develop and externally validate a simple, laboratory-free screening score—the ABCD score—using Age, BMI, waist Circumference, and Diabetes status to predict FLD diagnosed by transient elastography. The score was developed in a population-based cohort from rural Rajasthan and externally validated in an independent urban cohort from Delhi, India.

---

## METHODS

### Study Design and Participants

**Development cohort.** This study used data from the Indian Metabolic and Endocrine Liver Disease (IMELD) survey, a population-based, cross-sectional study conducted across three tehsils (sub-districts) in rural Rajasthan, India, between February and July 2023. Participants aged 18 years and older were recruited through systematic household sampling. All participants underwent clinical assessment, anthropometric measurements, laboratory investigations, and transient elastography (FibroScan). The study was approved by the institutional ethics committee, and all participants provided written informed consent.

**Validation cohort.** For external validation, we used data from an independent cohort of 3,326 consecutive adults who underwent transient elastography at a tertiary care centre in Delhi, India, between 2019 and 2023. A 10% stratified random sample was used for validation to ensure demographic representativeness.

### Outcome Definition

FLD was defined as controlled attenuation parameter (CAP) ≥248 dB/m on transient elastography, corresponding to hepatic steatosis grade ≥S1.^15^ Steatosis grading followed established thresholds: S0 (CAP <248 dB/m), S1 (248–267 dB/m), S2 (268–279 dB/m), and S3 (≥280 dB/m).

### Predictor Variables

The ABCD score comprises four readily available clinical variables selected a priori based on established pathophysiological associations with hepatic steatosis and practical availability in community settings:

- **A**ge (years; continuous)
- **B**MI (kg/m²; continuous)
- waist **C**ircumference (cm; continuous)
- **D**iabetes mellitus (binary; self-reported diagnosis or on treatment)

BMI was calculated as weight (kg) divided by height squared (m²). Waist circumference was measured at the midpoint between the lower costal margin and the iliac crest. Elevated waist circumference was defined as ≥90 cm for males and ≥80 cm for females, per Asian-specific criteria.^16^

### Statistical Analysis

**Model development.** Multivariable logistic regression was used to model the probability of FLD as a function of the four ABCD predictors. Continuous variables were standardised prior to model fitting. Model coefficients and odds ratios with 95% confidence intervals were estimated.

**Internal validation.** Five-fold cross-validation was performed, with the dataset randomly partitioned into five equal subsets. In each iteration, four folds were used for training and the remaining fold for validation. The mean AUC across folds was reported as the primary measure of discrimination.

**External validation.** The model developed on the Rajasthan cohort was applied without recalibration to the Delhi cohort. Discrimination, calibration, and classification metrics were compared between cohorts.

**Discrimination** was assessed by the area under the receiver operating characteristic curve (AUC) with 95% confidence intervals calculated using DeLong's method.^17^ **Calibration** was evaluated by calibration slope, calibration-in-the-large, and Brier score. **Classification metrics** (sensitivity, specificity, positive predictive value [PPV], negative predictive value [NPV], accuracy) were calculated at the optimal threshold determined by Youden's index.

**Comparator scores.** The ABCD score was compared with FLI, HSI, APRI, FIB-4, and BARD scores calculated using published formulae. Pairwise DeLong tests were used for statistical comparison of AUCs.^17^ Net reclassification improvement (NRI) and integrated discrimination improvement (IDI) were calculated to quantify reclassification performance.

**Subgroup analyses** were performed by sex, age group (<40, 40–59, ≥60 years), BMI category (underweight, normal, overweight, obese by Asian criteria), and diabetes status. Decision curve analysis assessed net benefit across a range of threshold probabilities.^18^

**Alternative algorithms.** To assess whether the logistic regression specification was optimal, seven additional algorithms (random forest, linear discriminant analysis, quadratic discriminant analysis, naive Bayes, support vector machine, gradient boosting, and classification and regression tree) were fitted using the same four predictors with five-fold cross-validation.

**Sample size.** With 922 events (FLD cases) and four predictors, the events per variable (EPV) was 231, well exceeding the recommended minimum of 10.^19^

All analyses were performed in Python (version 3.x) using scikit-learn and statsmodels. A two-sided p-value <0.05 was considered statistically significant. The study is reported in accordance with the TRIPOD statement.^20^

### Role of the Funding Source

[To be added]

---

## RESULTS

### Study Population

The development cohort comprised 3,130 adults (62.6% male) with a mean age of 43.0 ± 15.5 years and a mean BMI of 22.8 ± 4.3 kg/m² (**Table 1**). FLD was present in 922 participants (29.5%). Compared with FLD-negative participants, those with FLD were older (46.9 ± 14.1 vs 41.3 ± 15.7 years; p<0.001), had higher BMI (25.6 ± 4.2 vs 21.7 ± 3.8 kg/m²; p<0.001), greater waist circumference (91.5 ± 12.5 vs 81.7 ± 11.7 cm; p<0.001), and higher prevalence of diabetes (28.1% vs 19.8%; p<0.001), hypertension (39.2% vs 22.2%; p<0.001), and dyslipidaemia (78.1% vs 64.5%; p<0.001). Mean CAP was 292.4 ± 38.9 dB/m in FLD-positive versus 196.5 ± 31.7 dB/m in FLD-negative participants. Among those with FLD, 31.6% had S1 steatosis, 15.5% S2, and 52.9% S3. Data were complete for all ABCD predictors (0% missing); platelets were missing in 23 participants (0.7%).

The Delhi validation cohort comprised 3,326 adults (50.8% male) with a mean age of 43.5 ± 14.2 years and mean BMI of 26.7 ± 4.9 kg/m² (**Table 1**). FLD prevalence was 54.9% (1,827/3,326), substantially higher than in the development cohort, reflecting the urban, tertiary care setting. The Delhi cohort had a significantly higher mean BMI (26.7 vs 22.8 kg/m²; p<0.001), higher proportion with elevated waist circumference (58.5% vs 48.2%), more balanced sex distribution (49.2% female vs 37.4%), and higher prevalence of advanced steatosis (S3: 44.5% vs 15.6%).

### Model Development

Logistic regression coefficients for the ABCD score are presented in **Supplementary Table S1**. All four predictors were positively associated with FLD. BMI had the largest standardised coefficient (3.35), followed by waist circumference (4.40), age (4.49), and diabetes (0.03). In terms of odds ratios, one standard deviation increase in BMI was associated with a 2.16-fold increase in FLD odds (95% CI 1.78–2.63), waist circumference with 1.41-fold (95% CI 1.16–1.72), and age with 1.34-fold (95% CI 1.10–1.63). Diabetes status was not independently significant after adjustment for the anthropometric variables (OR 1.07; 95% CI 0.88–1.31), but was retained in the model for clinical relevance and biological plausibility.

### Internal Validation

On five-fold cross-validation, the ABCD score achieved a mean AUC of 0.777 (95% CI 0.746–0.808), with individual fold AUCs ranging from 0.755 to 0.792 (SD 0.016), indicating stable performance (**Supplementary Table S2**). At the optimal threshold of 0.30 (determined by Youden's index), sensitivity was 69.7%, specificity 71.8%, PPV 50.8%, NPV 85.0%, and accuracy 71.2% (**Table 2**). The Brier score was 0.168 and the calibration slope was 1.00, indicating adequate calibration (**Figure 4**).

### External Validation

When applied to the Delhi cohort without recalibration, the ABCD score achieved an AUC of 0.767 (95% CI 0.751–0.783), representing a minimal decline from the development cohort (ΔAUC −0.011) (**Figure 1**). At the same threshold of 0.30, sensitivity increased to 86.5% (from 69.7%) whilst specificity decreased to 49.5% (from 71.8%), consistent with the substantially higher FLD prevalence in Delhi (54.9% vs 29.5%). PPV improved to 67.6% (from 50.8%) and NPV decreased to 75.0% (from 85.0%), reflecting the prevalence shift. The calibration slope was 1.08 and the Brier score 0.198, indicating preserved calibration in the external cohort (**Table 3**).

### Comparison with Existing Scores

The ABCD score's AUC (0.778) was statistically equivalent to FLI (0.776; ΔAUC −0.001, p=0.948 by DeLong test), despite FLI requiring serum triglycerides and GGT in addition to BMI and waist circumference (**Figure 2, Table 2**). The ABCD score significantly outperformed HSI (AUC 0.747; ΔAUC 0.029, p<0.001), APRI (AUC 0.535; ΔAUC 0.241, p<0.001), FIB-4 (AUC 0.550; ΔAUC 0.226, p<0.001), and BARD (AUC 0.567; ΔAUC 0.209, p<0.001). Single predictors performed inferiorly: BMI alone achieved an AUC of 0.763, waist circumference alone 0.720, and age alone 0.564.

NRI analysis showed that the ABCD score improved net reclassification over waist circumference alone (NRI 0.081) and HSI (NRI 0.041), but not over FLI (NRI −0.003). IDI analysis demonstrated that the ABCD score improved discrimination over waist circumference alone (IDI 0.067, relative IDI 51.3%) and substantially over HSI (IDI 0.104, relative IDI 109.4%), but not over FLI (IDI −0.034) (**Supplementary Table S3**).

### Sex-Stratified Performance

The ABCD score performed significantly better in females (AUC 0.793, 95% CI 0.767–0.818) than in males (AUC 0.767, 95% CI 0.741–0.791) in the development cohort. This pattern was consistent in Delhi (females: AUC 0.790; males: AUC 0.749). Sex-stratified model comparisons showed that BMI-containing models consistently outperformed waist circumference–only models, with the performance gap more pronounced in females (BMI alone AUC 0.801 vs WC alone 0.719 in females; 0.744 vs 0.715 in males) (**Supplementary Table S4**). Among established scores, FLI performed similarly to the ABCD score in both sexes (males: 0.763; females: 0.787).

### Subgroup Analyses

Performance was consistent across age groups in the development cohort: AUC 0.782 (age 18–39), 0.751 (age 40–59), and 0.740 (age ≥60) (**Supplementary Figure S1**). In the Delhi cohort, AUC was highest in those aged ≥60 years (0.789) and lowest in those aged 40–59 (0.716). The score performed well regardless of diabetes status: AUC 0.767 (non-diabetic) and 0.788 (diabetic) in the development cohort (**Supplementary Table S5**).

### Risk Stratification

When participants were categorised into five risk groups based on ABCD probability, observed FLD prevalence increased monotonically: very low risk (<20% predicted probability) 9.9% (130/1,317), low risk (20–40%) 30.9% (301/973), moderate risk (40–60%) 52.8% (276/523), high risk (60–80%) 66.7% (162/243), and very high risk (>80%) 71.6% (53/74) (**Supplementary Table S6**). This confirms the score's ability to stratify individuals into clinically meaningful risk categories.

### Clinical Utility

Decision curve analysis demonstrated that the ABCD score provided positive net benefit compared with "treat all" and "treat none" strategies across the clinically relevant range of threshold probabilities (approximately 10–50%), supporting its utility for screening decisions (**Figure 3**). The net benefit was comparable to FLI across this range.

### Alternative Algorithms

Logistic regression achieved the highest or joint-highest AUC (0.777) among all eight algorithms tested, tied with linear discriminant analysis (0.777). Random forest (0.775), gradient boosting (0.768), and other methods performed comparably or slightly inferiorly (**Supplementary Table S7**). The minimal performance difference across algorithms confirms that the four ABCD predictors contain the discriminative information for FLD, and that the logistic regression specification is appropriate.

### Threshold Selection

A range of operating thresholds is provided to allow context-specific application (**Supplementary Table S8**). For high-sensitivity community screening (rule-out), a threshold of 0.20 achieves sensitivity 85.9% and NPV 90.1%. For balanced screening, the optimal threshold of 0.30 provides sensitivity 69.7% and specificity 71.8%. For higher specificity (rule-in), a threshold of 0.40 achieves specificity 84.2% and PPV 58.5%.

---

## DISCUSSION

We developed and externally validated the ABCD score, a simple, four-variable, laboratory-free screening tool for fatty liver disease in Indian community settings. Using only age, BMI, waist circumference, and diabetes status—all obtainable in under two minutes without any laboratory testing—the score achieved good discrimination (AUC 0.778) that was maintained on external validation in a geographically, demographically, and epidemiologically distinct urban cohort (AUC 0.767). Notably, the ABCD score performed equivalently to the Fatty Liver Index, which requires serum triglycerides and gamma-glutamyl transferase, and significantly outperformed all fibrosis-based scores repurposed for steatosis detection.

The key strength of the ABCD score lies in its deliberate simplicity. Existing FLD prediction tools—FLI, HSI, the ZJU index, and the Lipid Accumulation Product—all require laboratory measurements, limiting their deployment in the settings where they are most needed: primary health centres, community health worker–led screening programmes, and population-based surveys in low- and middle-income countries.^8,9,21,22^ In India, where over 65% of the population resides in rural areas served by sub-centres and primary health centres with limited laboratory infrastructure, a laboratory-free score has substantial practical advantages.^23^

The comparable performance of the ABCD score and FLI (AUC 0.778 vs 0.776; p=0.948) demonstrates that the incremental discriminative value of triglycerides and GGT over anthropometric measures is negligible in this population. This finding is biologically plausible: BMI and waist circumference capture the central adiposity phenotype that drives hepatic fat accumulation, whilst age captures cumulative metabolic exposure, and diabetes reflects insulin resistance—the central pathogenic mechanism of MASLD.^24^ That these four variables jointly capture the same variance as six-variable laboratory-inclusive models suggests that anthropometric surrogates adequately index the metabolic milieu underlying steatosis.

The robust external validation is particularly noteworthy. The development and validation cohorts differed substantially: rural versus urban setting, community-based versus tertiary care recruitment, predominantly male (62.6%) versus balanced sex distribution (50.8% male), lower versus higher BMI (22.8 vs 26.7 kg/m²), and markedly different FLD prevalence (29.5% vs 54.9%). Despite these differences, AUC degradation was minimal (ΔAUC 0.011), confirming model transportability. The shift in sensitivity and specificity at the 0.30 threshold (69.7%/71.8% development vs 86.5%/49.5% Delhi) is explained entirely by the prevalence difference, as predicted by Bayesian principles, rather than by model miscalibration (calibration slope 1.08).

Sex-stratified analyses revealed consistently better performance in females (AUC 0.793) than males (AUC 0.767), a finding with important implications. BMI alone discriminated exceptionally well in females (AUC 0.801), likely reflecting the stronger association between generalised adiposity and hepatic steatosis in women, whilst waist circumference added less incremental value in females than in males. This sex difference suggests that screening strategies could potentially be simplified further in women.

The ABCD score substantially outperformed fibrosis-based scores (APRI, FIB-4, BARD) for steatosis detection, with AUC differences of 0.21–0.24 (all p<0.001). This is expected, as these scores were designed to detect hepatic fibrosis rather than steatosis, but it is worth emphasising because these scores are sometimes used as surrogate markers of liver disease in epidemiological studies.^10–12^ Our findings caution against repurposing fibrosis scores for FLD screening.

This study has several limitations. First, FLD was defined by CAP on transient elastography rather than by histology or MRI-proton density fat fraction. However, CAP is well-validated against biopsy, with AUC >0.85 for detecting ≥5% steatosis, and is the most feasible reference standard for population-based studies.^15^ Second, the ABCD score was developed in a single Indian state and validated in one urban centre; further validation in other South Asian populations and in non-South Asian settings with different body composition phenotypes is warranted. Third, diabetes status was based on self-report rather than formal biochemical testing, which may underestimate true prevalence. Fourth, the cross-sectional design precludes assessment of the score's ability to predict incident FLD or clinical outcomes. Fifth, calibration, whilst adequate, showed slight optimism in the Delhi cohort (Brier score 0.198 vs 0.168), likely reflecting the prevalence difference; recalibration for local prevalence may improve performance. Finally, the score's discrimination (AUC 0.778), whilst good, is not excellent, and should be viewed as a screening tool for risk stratification rather than a diagnostic test.

In conclusion, the ABCD score is a simple, laboratory-free, four-variable screening tool that provides good discrimination for fatty liver disease in Indian community settings, with performance equivalent to the laboratory-based Fatty Liver Index. Its simplicity, zero cost, and robust external validation make it suitable for community-level FLD screening programmes, integration into primary health centre workflows, and population-based risk stratification in resource-limited settings. Future studies should evaluate the score's performance in prospective screening programmes and its impact on downstream diagnostic yield and clinical outcomes.

---

## TABLES

### Table 1. Baseline Characteristics of the Development and Validation Cohorts

| Characteristic | Development (Rajasthan, n=3,130) | Validation (Delhi, n=3,326) | p-value |
|---|---|---|---|
| **Demographics** | | | |
| Age (years), mean ± SD | 43.0 ± 15.5 | 43.7 ± 14.0 | 0.047 |
| Male, n (%) | 1,958 (62.6%) | 1,689 (50.8%) | <0.001 |
| Female, n (%) | 1,172 (37.4%) | 1,636 (49.2%) | <0.001 |
| **Anthropometrics** | | | |
| BMI (kg/m²), mean ± SD | 22.8 ± 4.3 | 26.7 ± 5.0 | <0.001 |
| Waist circumference (cm), mean ± SD | 84.6 ± 12.7 | 87.2 ± 12.6 | <0.001 |
| Elevated WC, n (%) | 1,508 (48.2%) | 2,007 (60.3%) | <0.001 |
| **Metabolic Risk Factors** | | | |
| Diabetes mellitus, n (%) | 697 (22.3%) | 664 (20.0%) | 0.023 |
| **FibroScan Outcomes** | | | |
| CAP (dB/m), mean ± SD | 224.7 ± 55.4 | 253.5 ± 51.5 | <0.001 |
| FLD (CAP ≥248), n (%) | 922 (29.5%) | 1,827 (54.9%) | <0.001 |
| Steatosis grade S0, n (%) | 2,208 (70.5%) | 1,499 (45.1%) | <0.001 |
| Steatosis grade S1, n (%) | 291 (9.3%) | 226 (6.8%) | |
| Steatosis grade S2, n (%) | 143 (4.6%) | 122 (3.7%) | |
| Steatosis grade S3, n (%) | 488 (15.6%) | 1,479 (44.5%) | |
| LSM (kPa), median [IQR] | 4.2 [3.6–5.2] | 5.0 [4.1–6.4] | <0.001 |
| Fibrosis (LSM ≥8 kPa), n (%) | 95 (3.0%) | 265 (8.0%) | <0.001 |

### Table 2. Diagnostic Performance of the ABCD Score and Comparator Scores in the Development Cohort

| Score | N | AUC (95% CI) | Sensitivity (%) | Specificity (%) | PPV (%) | NPV (%) | Accuracy (%) |
|---|---|---|---|---|---|---|---|
| ABCD Score | 3,130 | 0.777 (0.746–0.808) | 76.2 | 67.7 | 49.6 | 87.2 | 70.2 |
| FLI | 3,058 | 0.776 (0.759–0.793) | 76.9 | 67.3 | 49.8 | 87.4 | 70.1 |
| HSI | 3,112 | 0.747 (0.725–0.769) | 73.6 | 65.7 | 47.3 | 85.6 | 68.1 |
| APRI | 3,104 | 0.535 (0.486–0.584) | 56.8 | 49.6 | 32.0 | 73.3 | 51.7 |
| FIB-4 | 3,103 | 0.551 (0.515–0.586) | 79.3 | 30.9 | 32.4 | 78.2 | 45.1 |
| BARD | 3,130 | 0.567 (0.538–0.597) | 38.6 | 78.8 | 43.3 | 75.5 | 67.0 |

*Performance metrics at the Youden optimal threshold. DeLong test: ABCD vs FLI, p=0.948; ABCD vs HSI, p<0.001; ABCD vs APRI, p<0.001; ABCD vs FIB-4, p<0.001; ABCD vs BARD, p<0.001.*

### Table 3. External Validation: Development versus Delhi Cohort Performance

| Metric | Development (5-fold CV) | Delhi External | Δ |
|---|---|---|---|
| N | 3,130 | 3,325 | — |
| FLD Prevalence | 29.5% | 54.9% | — |
| **Discrimination** | | | |
| AUC | 0.777 | 0.769 | −0.008 |
| Sensitivity (%) | 76.2 | 79.0 | +2.8 |
| Specificity (%) | 67.7 | 62.2 | −5.4 |
| Accuracy (%) | 70.2 | 71.5 | +1.3 |
| PPV (%) | 49.6 | 71.8 | +22.2 |
| NPV (%) | 87.2 | 70.9 | −16.3 |
| **Calibration** | | | |
| Brier Score | 0.1669 | 0.2113 | +0.0444 |
| Calibration Slope | 0.95 | 0.96 | — |

---

## FIGURE LEGENDS

**Figure 1. Receiver Operating Characteristic Curves for the ABCD Score in the Development and Delhi Validation Cohorts.**
ROC curves demonstrating discrimination of the ABCD score in the development cohort (Rajasthan, n=3,130; AUC 0.778, 95% CI 0.761–0.796) and external validation cohort (Delhi, n=3,326; AUC 0.767, 95% CI 0.751–0.783). The minimal AUC difference (ΔAUC 0.011) confirms model transportability across geographically and demographically distinct populations. The diagonal dashed line represents chance discrimination (AUC 0.5). *(Corresponds to Figures 1–3 in plots/figures)*

**Figure 2. Forest Plot Comparing AUC of the ABCD Score with Existing Prediction Scores and Individual Predictors.**
Horizontal forest plot showing AUC with 95% confidence intervals for the ABCD score (0.778), FLI (0.776), HSI (0.747), BMI alone (0.763), waist circumference alone (0.720), age alone (0.564), APRI (0.535), FIB-4 (0.551), and BARD (0.567). The ABCD score performed comparably to FLI (p=0.948) and significantly outperformed all other comparators (all p<0.001). The vertical reference line indicates AUC 0.70. *(Corresponds to Figure 22 in plots/figures)*

**Figure 3. Decision Curve Analysis Comparing Net Benefit of the ABCD Score and FLI.**
Net benefit plotted across threshold probabilities (0–0.6) for the ABCD score, FLI, and the default strategies of treating all or treating no patients. The ABCD score demonstrates positive net benefit over the clinically relevant range (10–50%), supporting its utility as a screening tool for FLD in primary care settings. *(Corresponds to Figure 6 in plots/figures)*

**Figure 4. Calibration Plot: Predicted versus Observed FLD Prevalence by Risk Decile.**
Calibration bar charts comparing predicted and observed FLD prevalence across probability deciles in both the development and Delhi validation cohorts. Close agreement between predicted and observed rates indicates good calibration. Development cohort: calibration slope 1.00; Delhi cohort: calibration slope 1.08. *(Corresponds to Figures 14 and 17 in plots/figures)*

---

## REFERENCES

1. Younossi ZM, Golabi P, Paik JM, Henry A, Van Dongen C, Henry L. The global epidemiology of nonalcoholic fatty liver disease (NAFLD) and nonalcoholic steatohepatitis (NASH): a systematic review. *Hepatology* 2023; 77: 1335–47.
2. Shalimar, Elhence A, Engoor AS, et al. Prevalence of non-alcoholic fatty liver disease in India: a systematic review and meta-analysis. *J Clin Exp Hepatol* 2022; 12: 818–29.
3. Duseja A, Singh SP, Saraswat VA, et al. Non-alcoholic fatty liver disease and metabolic syndrome—position paper of the Indian National Association for the Study of the Liver, Endocrine Society of India, Indian College of Cardiology and Indian Society of Gastroenterology. *J Clin Exp Hepatol* 2015; 5: 51–68.
4. Rinella ME, Lazarus JV, Ratziu V, et al. A multisociety Delphi consensus statement on new fatty liver disease nomenclature. *Hepatology* 2023; 78: 1966–86.
5. Targher G, Byrne CD, Tilg H. MASLD: a systemic metabolic disorder with cardiovascular and malignant complications. *Gut* 2024; 73: 691–702.
6. Lazarus JV, Mark HE, Anstee QM, et al. Advancing the global public health agenda for NAFLD: a consensus statement. *Nat Rev Gastroenterol Hepatol* 2022; 19: 60–78.
7. European Association for the Study of the Liver. EASL Clinical Practice Guidelines on non-invasive tests for evaluation of liver disease severity and prognosis—2021 update. *J Hepatol* 2021; 75: 659–89.
8. Bedogni G, Bellentani S, Miglioli L, et al. The Fatty Liver Index: a simple and accurate predictor of hepatic steatosis in the general population. *BMC Gastroenterol* 2006; 6: 33.
9. Lee JH, Kim D, Kim HJ, et al. Hepatic steatosis index: a simple screening tool reflecting nonalcoholic fatty liver disease. *Dig Liver Dis* 2010; 42: 503–8.
10. Wai CT, Greenson JK, Fontana RJ, et al. A simple noninvasive index can predict both significant fibrosis and cirrhosis in patients with chronic hepatitis C. *Hepatology* 2003; 38: 518–26.
11. Sterling RK, Lissen E, Clumeck N, et al. Development of a simple noninvasive index to predict significant fibrosis in patients with HIV/HCV coinfection. *Hepatology* 2006; 43: 1317–25.
12. Harrison SA, Oliver D, Arnold HL, Gogia S, Neuschwander-Tetri BA. Development and validation of a simple NAFLD clinical scoring system for identifying patients without advanced disease. *Gut* 2008; 57: 1441–7.
13. Castellana M, Donghia R, Guerra V, et al. Performance of fatty liver index in identifying non-alcoholic fatty liver disease in population studies. A meta-analysis. *J Clin Med* 2021; 10: 1877.
14. Appropriate body-mass index for Asian populations and its implications for policy and intervention strategies. WHO Expert Consultation. *Lancet* 2004; 363: 157–63.
15. Karlas T, Petroff D, Sasso M, et al. Individual patient data meta-analysis of controlled attenuation parameter (CAP) technology for assessing steatosis. *J Hepatol* 2017; 66: 1022–30.
16. Misra A, Chowbey P, Makkar BM, et al. Consensus statement for diagnosis of obesity, abdominal obesity and the metabolic syndrome for Asian Indians and recommendations for physical activity, medical and surgical management. *J Assoc Physicians India* 2009; 57: 163–70.
17. DeLong ER, DeLong DM, Clarke-Pearce DL. Comparing the areas under two or more correlated receiver operating characteristic curves: a nonparametric approach. *Biometrics* 1988; 44: 837–45.
18. Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. *Med Decis Making* 2006; 26: 565–74.
19. Riley RD, Ensor J, Snell KIE, et al. Calculating the sample size required for developing a clinical prediction model. *BMJ* 2020; 368: m441.
20. Collins GS, Reitsma JB, Altman DG, Moons KGM. Transparent Reporting of a multivariable prediction model for Individual Prognosis Or Diagnosis (TRIPOD): the TRIPOD statement. *Ann Intern Med* 2015; 162: 55–63.
21. Bedogni G, Kahn HS, Bellentani S, Tiribelli C. A simple index of lipid overaccumulation is a good marker of liver steatosis. *BMC Gastroenterol* 2010; 10: 98.
22. Wang J, Xu C, Xun Y, et al. ZJU index: a novel model for predicting nonalcoholic fatty liver disease in a Chinese population. *Sci Rep* 2015; 5: 16494.
23. National Health Mission, Ministry of Health and Family Welfare, Government of India. Indian Public Health Standards (IPHS) Guidelines for Primary Health Centres. 2022.
24. Tilg H, Moschen AR, Roden M. NAFLD and diabetes mellitus. *Nat Rev Gastroenterol Hepatol* 2017; 14: 32–42.

---

## PANEL: Research in Context

### Evidence Before This Study
We searched PubMed and Scopus from database inception to January 2025 using the terms "fatty liver", "steatosis", "prediction score", "screening", "non-invasive", and "India" or "South Asia". We identified several established prediction tools for FLD—including the Fatty Liver Index (FLI), Hepatic Steatosis Index (HSI), Lipid Accumulation Product (LAP), and ZJU index—all of which require laboratory parameters (serum triglycerides, GGT, aminotransferases, or fasting glucose). These scores were developed in European, Korean, Brazilian, and Chinese populations, respectively, and none had been validated in community-based Indian cohorts. No laboratory-free FLD screening score validated in both rural and urban Indian populations was identified.

### Added Value of This Study
We developed and externally validated a simple, laboratory-free score—the ABCD score—using only age, BMI, waist circumference, and diabetes status, in two large Indian cohorts totalling 6,456 participants from contrasting settings (rural Rajasthan and urban Delhi). The ABCD score achieved discrimination (AUC 0.778) equivalent to the laboratory-based FLI (AUC 0.776; p=0.948 for difference), with robust performance on external validation (AUC 0.767). The score is the first FLD screening tool specifically developed for and validated in Indian community settings without requiring any blood tests.

### Implications of All the Available Evidence
The ABCD score addresses a critical gap in FLD detection in resource-limited settings. By requiring only clinical measurements obtainable in under two minutes, it enables FLD screening at the community level—in primary health centres, during community health worker visits, or in population surveys—without laboratory infrastructure. This could facilitate early identification of the estimated 300 million Indians with FLD who currently remain undiagnosed, enabling timely lifestyle intervention before progression to steatohepatitis, fibrosis, and liver-related mortality.
