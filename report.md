---
title: ""
author: ""
date: ""
geometry: margin=1in
fontsize: 11pt
linestretch: 1.15
toc: false
---

\begin{titlepage}
\centering
\vspace*{1.5cm}

{\LARGE \textbf{Statistical Analysis Report on Student Achievement in Mathematics and Language}\par}
\vspace{1.2cm}

{\Large Independent Statistical Analysis Project\par}
\vspace{0.3cm}
{\large Author: Mert Voysal\par}
{\large Date: April 2026\par}

\vfill
\end{titlepage}

\newpage

# Table of Contents

\vspace{0.35cm}

\noindent 1.\ Introduction\dotfill 3\par
\vspace{0.25em}
\noindent 2.\ Problem Description and Data Overview\dotfill 4\par
\vspace{0.25em}
\noindent 3.\ Methods\dotfill 5--7\par
\vspace{0.25em}
\noindent 4.\ Results\dotfill 8--9\par
\vspace{0.25em}
\noindent 5.\ Summary and Discussion\dotfill 10\par
\vspace{0.25em}
\noindent References\dotfill 10\par

\newpage

# 1. Introduction

Educational performance analysis sits at the center of applied data science, since student outcomes are shaped by a mix of demographic, social, and institutional factors. Careful statistical modeling helps separate genuine group-level patterns from random variation and turns raw observations into interpretable evidence. In this study, I examine student scores in mathematics and language, with a specific focus on differences by gender and parental education level.

The analysis has two linked aims. First, it provides a descriptive picture of central tendency, spread, and distributional behavior for both subjects in the full sample and key subgroups. Second, it tests whether the observed subgroup differences are statistically credible under standard inferential frameworks. Gender comparisons are evaluated with Welch's two-sample t-test, which is appropriate when variances may differ and group sizes are not exactly equal. Differences across parental education categories are assessed with one-way ANOVA, followed by Tukey HSD post-hoc testing to identify which specific pairs differ while controlling family-wise error.

The report is structured to keep the full pipeline coherent, from preprocessing to interpretation. Data were imported with the correct separator and decimal settings, reshaped to a student-level wide format, explored through summary statistics and plots, and then analyzed with formal statistical tests aligned with the research questions. This type of integration is important in graduate-level data science, where technical accuracy and clear communication are both expected. As a result, the report provides not only statistical conclusions but also a transparent example of disciplined analytical reasoning in an end-to-end data science workflow.

\newpage

# 2. Problem Description and Data Overview

The source dataset contains student score records in long format, so each row represents one student-subject observation. The file was imported using semicolon separation and comma-decimal parsing, which correctly interprets values such as \(80{,}5\) as \(80.5\). During preprocessing, a non-informative index-like column was removed, text fields were standardized by trimming and lowercasing, score values were converted to numeric type, and incomplete or invalid records were excluded from the inferential dataset.

After cleaning, the data were reshaped from long to wide format, so each student appears once with separate mathematics and language columns. This step is methodologically important because it creates a direct student-level structure for subject-wise comparisons and group-based testing. The final analytical sample contains \(N = 486\) students, including 245 female and 241 male observations.

Parental education appears in four observed categories in the final sample: associate's degree (\(n = 177\)), bachelor's degree (\(n = 94\)), high school (\(n = 156\)), and master's degree (\(n = 59\)). Group sizes are unequal, which is common in observational education data and relevant when interpreting variability across categories.

Overall descriptive values show meaningful spread in both outcomes without extreme instability. Mathematics has mean \(66.3807\), standard deviation \(15.0546\), median \(66.0\), first quartile \(56.0\), third quartile \(77.75\), minimum \(23.0\), and maximum \(100.0\). Language has mean \(69.0010\), standard deviation \(14.4463\), median \(70.0\), first quartile \(58.0\), third quartile \(78.5\), minimum \(19.5\), and maximum \(100.0\). Taken together, these summaries indicate broadly similar dispersion across subjects, with a slightly higher central level in language.

\newpage

# 3. Methods

## 3.1 Descriptive Statistics and Boxplot-Based Distribution Analysis

The methodological sequence begins with descriptive statistics so that inferential findings are interpreted within a clear distributional context. For a score variable \(X\) observed over \(n\) students, the sample mean is

$$
\bar{X} = \frac{1}{n}\sum_{i=1}^{n} X_i
$$

which estimates central location. Dispersion is measured by the sample variance

$$
s^2 = \frac{1}{n - 1}\sum_{i=1}^{n}(X_i - \bar{X})^2
$$

and standard deviation

$$
s = \sqrt{s^2}
$$

both expressed in score units for direct interpretability. Robust spread is also captured by the interquartile range,

$$
\mathrm{IQR} = Q_3 - Q_1
$$

where \(Q_1\) and \(Q_3\) denote the 25th and 75th percentiles. The IQR is useful because it is less sensitive to extreme values than full-range metrics.

Descriptive summaries were computed for pooled outcomes and then stratified by gender and parental education. This layered approach improves inferential clarity by linking hypothesis tests to observed shifts in location and spread. In addition, four boxplots were generated: mathematics by gender, language by gender, mathematics by parental education, and language by parental education. Boxplots display medians, quartiles, and whisker ranges, giving a compact view of both central tendency and variability. In this report, they are used as part of model-checking logic, not only as visual support, by showing whether test outcomes correspond to visible distributional separation rather than isolated numerical summaries.

\newpage

## 3.2 Welch Two-Sample t-Test and One-Way ANOVA

Gender effects were tested separately for mathematics and language using Welch's two-sample t-test (Welch, 1947). Let subgroup means be \(\bar{X}_1\) and \(\bar{X}_2\), variances \(s_1^2\) and \(s_2^2\), and sizes \(n_1\) and \(n_2\). Welch's test statistic is

$$
t = \frac{\bar{X}_1 - \bar{X}_2}
{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}
$$

Unlike the equal-variance t-test, this formulation does not assume homoscedastic populations, which makes it suitable for observational educational data. The approximate degrees of freedom are computed by the Welch-Satterthwaite expression

$$
\nu \approx
\frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}
{\frac{\left(\frac{s_1^2}{n_1}\right)^2}{n_1 - 1}
+ \frac{\left(\frac{s_2^2}{n_2}\right)^2}{n_2 - 1}}
$$

The null hypothesis is

$$
H_0:\mu_1 = \mu_2
$$

and was evaluated two-sided for each subject outcome.

Parental education effects were evaluated through one-way ANOVA (Fisher, 1925), which tests

$$
H_0:\mu_1 = \mu_2 = \cdots = \mu_k
$$

across \(k\) education groups. The ANOVA statistic is

$$
F = \frac{MS_B}{MS_W}
= \frac{SS_B/(k - 1)}{SS_W/(N - k)}
$$

where between-group and within-group sums of squares are

$$
\begin{alignedat}{3}
SS_B &= \sum_{j=1}^{k} n_j(\bar{X}_j - \bar{X})^2
\quad &&\text{and}\quad &&
SS_W &= \sum_{j=1}^{k}\sum_{i=1}^{n_j}(X_{ij} - \bar{X}_j)^2
\end{alignedat}
$$

A large \(F\) indicates between-group separation exceeding what within-group variability alone would suggest; significant omnibus results therefore warrant post-hoc pairwise analysis (Maxwell and Delaney, 2004) to localize contrasts.

\newpage

## 3.3 Tukey HSD and Reporting Framework

Post-hoc inference used Tukey's HSD (Tukey, 1949) after significant ANOVA, comparing all pairwise means with family-wise error at \(\alpha = 0.05\). Each difference \((\bar{X}_i - \bar{X}_j)\) is assessed against a studentized-range threshold; equivalently, intervals take the form

$$
(\bar{X}_i - \bar{X}_j)\ \pm\
q_{\alpha; k, N-k}
\sqrt{
\frac{MS_W}{2}
\left(
\frac{1}{n_i} + \frac{1}{n_j}
\right)
}
$$

where \(q_{\alpha; k, N-k}\) is the studentized range critical value. A comparison is significant when zero is excluded from the adjusted interval, or equivalently when the adjusted \(p\)-value is below \(\alpha\).

The analysis proceeds descriptively, then via boxplots, Welch tests, ANOVA, and Tukey HSD, grounding claims in both numbers and visuals. All reported values reproduce from the Jupyter notebook \texttt{Analysis.ipynb} run in Python.

\newpage

# 4. Results

## 4.1 Descriptive and Gender-Based Inference

The pooled descriptive profile shows that language performance is modestly higher than mathematics performance in this sample. Mean language score is \(69.0010\), whereas mean mathematics score is \(66.3807\). Medians are \(70.0\) and \(66.0\), respectively, consistent with near-central concentration in both subjects. The interquartile ranges are \(20.5\) points for language \( (78.5 - 58.0) \) and \(21.75\) points for mathematics \( (77.75 - 56.0) \), indicating comparable mid-distribution spread.

Gender-stratified means reveal a clear subject-specific reversal. In mathematics, the male mean \((68.9461)\) exceeds the female mean \((63.8571)\). In language, the female mean \((73.0041)\) exceeds the male mean \((64.9315)\). Standard deviations are similar across genders in each subject, suggesting that mean displacement, rather than large variance divergence, is the dominant pattern.

Welch inferential testing confirms that both differences are statistically significant. For mathematics, \(t = -3.7782\), \(df = 483.2323\), and \(p = 0.0001777\), rejecting equal means under the female-minus-male contrast orientation. For language, \(t = 6.4096\), \(df = 483.9976\), and \(p = 3.4668 \times 10^{-10}\), again rejecting equality with strong evidence. These results are fully consistent with the boxplot median shifts and subgroup mean separation.

This directional pattern aligns with a widely documented tendency in educational research: male advantages are more often observed in quantitative domains, while female advantages are often observed in verbal or language-related domains, although effect sizes remain context-dependent and population-specific (Lindberg, Hyde, Petersen, and Linn, 2010).

\newpage

## 4.2 Parental Education Effects, ANOVA, and Tukey Localization

Parental education is associated with systematic score differences in both subjects (Sirin, 2005). Mathematics means are \(62.2436\) for high school, \(67.8136\) for associate's degree, \(68.4362\) for bachelor's degree, and \(69.7458\) for master's degree. Language means are \(63.5321\), \(70.0226\), \(72.0585\), and \(75.5254\), respectively. The gradient is especially pronounced in language, where the high school group is clearly lower than higher education groups.

One-way ANOVA supports these observed separations. For mathematics, the omnibus result is \(F = 6.2229\), \(p = 0.0003751\). For language, \(F = 14.2406\), \(p = 6.6179 \times 10^{-9}\). Both tests reject the null hypothesis of equal group means, with stronger evidence in language as indicated by the larger \(F\) statistic and smaller \(p\)-value.

Tukey HSD clarifies the pairwise structure. In mathematics, significant contrasts are associate's degree versus high school (mean difference \(-5.57\), adjusted \(p = 0.0037\)), bachelor's degree versus high school (mean difference \(-6.1926\), adjusted \(p = 0.0079\)), and high school versus master's degree (mean difference \(7.5022\), adjusted \(p = 0.0055\)). Other mathematics contrasts are non-significant after multiplicity adjustment. In language, significant contrasts are associate's degree versus high school (mean difference \(-6.4905\), adjusted \(p = 0.0001\)), associate's degree versus master's degree (mean difference \(5.5028\), adjusted \(p = 0.0429\)), bachelor's degree versus high school (mean difference \(-8.5265\), adjusted \(p < 0.001\)), and high school versus master's degree (mean difference \(11.9934\), adjusted \(p < 0.001\)). Associate's versus bachelor's and bachelor's versus master's are non-significant. Overall, the post-hoc profile identifies the high school parental-education group as the main source of lower performance relative to higher-education categories.

\newpage

# 5. Summary and Discussion

This report provides a methodologically rigorous and internally consistent statistical evaluation of student achievement in mathematics and language. The analysis confirms significant gender differences in both outcomes, with higher male means in mathematics and higher female means in language, and it also shows robust parental-education effects across subjects. The inferential chain from Welch testing to ANOVA and Tukey localization is coherent with descriptive and visual evidence, indicating that the conclusions are stable features of the observed score structure rather than artifacts of isolated test statistics.

The parental-education findings are particularly important. Students in the high school parental-education category perform significantly below several higher-education groups, especially in language, where between-group separation is strongest. This pattern is consistent with broader evidence that educational capital in the household is associated with measurable variation in academic outcomes. At the same time, the present design is observational; therefore, conclusions are explicitly associational rather than causal. A causal extension would require richer covariate control, potentially including socioeconomic indicators, school-level effects, and longitudinal progression.

From a data science perspective, the project demonstrates strong end-to-end analytical practice: robust preprocessing under locale constraints, appropriate data restructuring, mathematically explicit inferential modeling, and disciplined interpretation aligned with reproducible outputs. The report is intended as a portfolio artifact showcasing reproducible statistical analysis and clear technical communication.

\vspace{0.35em}

# References

Fisher, R. A. (1925). *Statistical Methods for Research Workers*. Edinburgh, UK: Oliver and Boyd.

Lindberg, S. M., Hyde, J. S., Petersen, J. L., \& Linn, M. C. (2010). New trends in gender and mathematics performance: A meta-analysis. *Psychological Bulletin*, *136*(6), 1123--1135.

Maxwell, S. E., \& Delaney, H. D. (2004). *Designing Experiments and Analyzing Data: A Model Comparison Perspective* (2nd ed.). Mahwah, NJ: Psychology Press.

Sirin, S. R. (2005). Socioeconomic status and academic achievement: A meta-analytic review of research. *Review of Educational Research*, *75*(3), 417--453.

Tukey, J. W. (1949). Comparing individual means in the analysis of variance. *Biometrics*, *5*(2), 99--114.

Welch, B. L. (1947). The generalization of ``Student's'' problem when several different population variances are involved. *Biometrika*, *34*(1/2), 28--35.
