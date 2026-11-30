
# Understanding Statistical Tests, Effect Sizes and Power

**An interactive R Shiny app for exploring statistical inference through simulation.**

The app lets you define the *true* properties of simulated populations, draw random samples, run statistical tests, and observe how the results change when you adjust sample size, effect size, variability, significance level, and the statistical method. Because the population parameters are known, you can compare what a particular study *finds* with what is actually *true*.

Designed for students and instructors in introductory to intermediate statistics courses, the app emphasizes interpretation rather than memorizing test formulas.

**[Read the Student Guide](STUDENT_GUIDE.md)** for an explanation of every panel, the main controls, and ten guided experiments.

## Run the app locally

### Requirements

- **R**
- The **`shiny`** R package (the app's only additional package dependency)

All statistical calculations and plots use base R / `stats`. Once `shiny` is installed, the app runs locally and **does not require an internet connection**.

### Installation and launch

1. Download this repository or clone it with Git.
2. Open R or RStudio, and set your working directory to the folder containing `app.R`.
3. Run:

   ```r
   install.packages("shiny")  # only needed once
   shiny::runApp("app.R")
   ```

Alternatively, open `app.R` in RStudio and use **Run App**.

If you downloaded the R script under a different name (for example, `app(1).R`), rename it to **`app.R`** before following these steps.

The app is also hosted on shinyapps.io and on onrender.com, so you can try the app directly on your webbrowser.
Note: Both, shinyapps.io and onrender.com have usage limits. Just try the other one if one of them us not accessible. They are identical.


https://epiapps.shinyapps.io/Stattests_Teaching_App/  
https://stattests-teaching-app.onrender.com/

## Explore the five tabs

| Tab | What you can investigate |
| --- | --- |
| **Single study & power** | Population and sampling distributions, Welch's two-sample t-test, optional pooled Student t-test, Wilcoxon rank-sum test, Kolmogorov–Smirnov test, p-values, effect sizes, and rejection-probability/power curves. |
| **Repeated samples & CI coverage** | How mean estimates, t-test confidence intervals, significance decisions, coverage, and rejection frequencies vary across repeated independent studies. |
| **Independent 2x2: chi-square** | Two independent groups with binary outcomes; Pearson chi-square with and without Yates' correction, the signed phi coefficient, Cramér's V, and estimated power. |
| **McNemar: paired outcomes** | Paired binary responses; discordant pairs, uncorrected and continuity-corrected McNemar tests, the exact binomial version, and estimated power. |
| **F-test: equal variances** | Comparing two population variances under normality; the observed variance ratio, two-sided F-test, confidence interval for the variance ratio, and theoretical power. |

## What can you change?

The sidebar adapts to the selected tab. Depending on the experiment, you can change:

- **Significance level (`alpha`)**: the rejection threshold, from 0.01 to 0.10. For the t and F confidence intervals, the displayed confidence level is `1 - alpha`.
- **Sample sizes**: independent-group sizes `n_A` and `n_B`, a common number of observations per group, or the number of paired subjects.
- **True mean difference and population standard deviations**: control the size of the signal and individual-level variability in the continuous-outcome simulations.
- **Statistical tests**: compare Welch with pooled Student, and optionally add Wilcoxon or KS for the same two independent samples.
- **Binary-outcome probabilities**: set group-specific success probabilities or the probabilities and directions of within-person changes.
- **True variance ratio**: change how much the two normal populations differ in variability.
- **Repeated experiments**: choose how many studies to simulate and whether to display all their confidence intervals.

Buttons labeled **Draw a new ...** generate fresh samples under the selected model. Moving sliders ordinarily retains the underlying random draws, making it easier to inspect the consequences of changing one setting. Results from a single sample may nevertheless change in ways that do not exactly match the long-run trend.

## Suggested first experiments

1. **Sample size vs. power:** In *Single study & power*, increase both group sizes while keeping the true mean difference and population SDs fixed. Compare the population distributions, sampling distributions, and power curve.
2. **Sampling variability:** Keep the parameters fixed and repeatedly select **Draw a new random sample**. Watch the observed mean difference and p-value change, even though the underlying populations do not.
3. **Welch vs. Student:** Enable the pooled Student t-test, then choose unequal standard deviations and unequal sample sizes. Examine the separate *Type I error* comparison as well as the observed p-values.
4. **Confidence interval coverage:** In *Repeated samples & CI coverage*, increase the number of independent experiments and compare the observed coverage with the nominal confidence level.
5. **Paired vs. independent binary data:** Compare the *Independent 2x2* and *McNemar* tabs. Pay particular attention to what constitutes one observation and which null hypothesis each test evaluates.

For precise settings, interpretation questions, and further exercises, see the **[Student Guide](STUDENT_GUIDE.md)**.

## Statistical interpretation and limitations

- A **p-value** describes how extreme the observed result is under a specified null hypothesis and its assumptions; it is **not** the probability that the null hypothesis is true.
- **Power** is a long-run rejection probability under a specified alternative. Under a true null, the rejection frequency measures **Type I error** instead. A high rejection rate is not necessarily good if the test is poorly calibrated.
- Different tests can target **different hypotheses**. For example, Welch's t-test concerns equality of population means, while KS concerns equality of distributions. Equal means do not imply equal distributions.
- The continuous-outcome generators assume **normal populations**. The classical F-test is especially sensitive to departures from normality; the simulations do not cover every real-data scenario.
- The app uses **Monte Carlo estimates** for Welch/Student rejection curves, KS, independent chi-square, and McNemar; the Wilcoxon rejection curve uses a large-sample approximation. These estimates can vary slightly from their theoretical values or appear jagged. Under independent normal sampling, the F-test power calculation is exact.
- **Significance does not establish practical or clinical importance.** Nor does failure to reject a null hypothesis establish equivalence.
- Selecting whichever test produces the smallest p-value is not a valid general analysis strategy. The design, research question, and assumptions should determine the statistical method.

**This is an educational simulation app, not an automated decision aid for real research analyses.**

## Learning objectives

After working with the app, you should be able to distinguish a population parameter from a sample estimate; explain the roles of sample size, variability, and effect size; interpret p-values, power, Type I error, and confidence interval coverage; and select tests with appropriate attention to the data structure and null hypothesis.
