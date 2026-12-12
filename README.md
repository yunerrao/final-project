# Intergenerational Educational Attainment in the United States

**Author:** Yuner Rao  
**Course:** STATS 506 — Computing for Data Analytics  
**Institution:** University of Michigan  
**Semester:** Fall 2026

## Research Question

Has the Association Between Parental Education and Educational Attainment Changed Across Generations?

## Project Overview

This project investigates how the relationship between parental education and individual educational attainment has changed across birth cohorts in the United States. Using data from the General Social Survey (GSS), the study combines exploratory data analysis, linear regression, statistical inference, and robustness analysis to examine intergenerational educational associations.

## Data

- Source: General Social Survey (GSS), 1972–2024
- Original sample: 75,699 observations
- Primary analytical sample: 42,487 observations
- Common-sample parental education analysis: 39,609 observations
- Birth cohorts: Before 1940, 1940–1959, 1960–1979, and 1980 or later

The original dataset is available at:

https://gss.norc.org/get-the-data.html

## Statistical Methods

- Data cleaning and transformation
- Exploratory data analysis
- Ordinary Least Squares (OLS)
- Multiple linear regression
- Interaction models
- Nested model comparison and F-tests
- Regression diagnostics
- HC3 heteroskedasticity-robust standard errors
- Survey-weighted sensitivity analysis
- Common-sample paternal and maternal education comparison

## Key Findings

- Average educational attainment increased across birth cohorts.
- Parental education remains positively associated with individual educational attainment across all cohorts.
- The strength of this association differs significantly across birth cohorts.
- Between the earliest and youngest cohorts, the estimated paternal education coefficient decreased by approximately 15.47%, while the maternal education coefficient decreased by approximately 26.33% in the common-sample analysis.
- The weakening of intergenerational educational associations is not monotonic.
- Robustness analyses support the main findings.

These results represent statistical associations rather than causal effects.

## Repository Contents

- `README.md`: Project overview and documentation.
- `.qmd` file: Complete reproducible analysis, including R code, statistical models, visualizations, and interpretations.
- `.html` file: Rendered data analysis report.

## Reproducibility

To reproduce the analysis:

1. Download the GSS cumulative dataset from the official website.
2. Install R, RStudio, Quarto, and the R packages specified in the QMD file.
3. Update the data file path in the QMD file to match your local environment.
4. Open the QMD file in RStudio and render the document.

## AI Attribution

ChatGPT was used to assist with research question development, R programming, debugging, statistical interpretation, and documentation. All reported empirical results were obtained from statistical analyses conducted in R.
