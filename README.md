# High blood pressure in US adults: a survey-weighted analysis of NHANES 2009-2012

This project asks which demographic, socioeconomic and lifestyle factors are associated with high measured blood pressure in US adults. It uses the National Health and Nutrition Examination Survey (NHANES), and the analysis follows the survey's complex sampling design (weights, strata and clusters).

The full write-up, with code and figures, is in `analysis.html`. Open it in any browser.

## Main findings

- About 15% of US adults (95% CI 14% to 16%) had blood pressure of 140/90 or higher at the examination. The unweighted sample gives 18%, because NHANES oversamples groups at higher risk.
- Age is the strongest factor, and it works differently for men and women. Men have higher risk until about age 70. Women's risk then rises faster and overtakes men's.
- After adjustment, Black adults (OR 1.9 vs White adults) and adults with obesity (OR 1.5 vs BMI under 25) have higher odds, and the highest income group has lower odds than people below the poverty line (OR 0.76).
- A first model with three age groups failed the Archer-Lemeshow goodness-of-fit test (p = 0.002). A model with a spline of age interacting with sex passed (p = 0.29) and was better calibrated.
- Multiple imputation of missing income gave almost the same results. Ignoring the survey design understated most standard errors, by up to 30%.

## Methods

- Domain (subpopulation) analysis with the `survey` package
- Survey-weighted prevalence estimates by subgroup
- Survey-weighted logistic regression (`svyglm`) and design-based Wald tests
- Archer-Lemeshow goodness-of-fit test for survey data, calibration plots, weighted AUC
- Natural cubic splines and an age-by-sex interaction
- Standardised (average predicted) risk curves
- Multiple imputation with `mice`, pooled with Rubin's rules (`mitools`)
- Comparison with a naive unweighted model

## Data

The data come from the `NHANES` R package (`NHANESraw`), which contains the 2009-2010 and 2011-2012 NHANES cycles with the original survey design variables. No download or registration is needed.

## How to run it

1. Install R and RStudio.
2. Install the packages:

   ```r
   install.packages(c("NHANES", "survey", "mitools", "mice", "dplyr", "tidyr",
                      "ggplot2", "rmarkdown", "knitr"))
   ```

3. Open `analysis.Rmd` in RStudio and click **Knit**, or run:

   ```r
   rmarkdown::render("analysis.Rmd")
   ```

It takes about a minute. The multiple imputation step is the slowest part.

## Files

| File | What it is |
|---|---|
| `analysis.Rmd` | All code and the written analysis |
| `analysis.html` | The rendered report |
| `figures/` | The figures from the report as PNG files |

## Limitations

The outcome uses measured blood pressure only. This dataset has no information on blood pressure medication, so people whose blood pressure is controlled by treatment count as not having high blood pressure. The data are cross-sectional and from 2009-2012. Details are in Section 10 of the report.
