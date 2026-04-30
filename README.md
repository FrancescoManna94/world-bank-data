# world-bank-data
# Econometric Analysis of Panel Data: Life Expectancy and Economic Indicators

This repository contains the final project for the "Data Science per le Strategie Aziendali" (Data Science for Business Strategies) master's degree course. The project conducts an exploratory and econometric panel data analysis to investigate the relationship between life expectancy, GDP per capita, and various socio-economic factors across different countries.

## 📊 Dataset Overview
The data utilized in this project is sourced from the World Bank.
**Dimensions**: The dataset comprises 9,248 observations and 20 variables.
**Timeframe**: Observations span from 1960 to 2019, forming an unbalanced panel due to varying observation periods and missing data for developing countries.
**Target Variable**: Life Expectancy at birth (`lifeexpectancy`).
**Key Predictors**: GDP per capita (`gdp_capita`), Income classification (`income`), Gross domestic savings (`grossdomsavings_gdp`), Imports/Exports (`imports_gdp`, `exports_gdp`), CO2 emissions per capita (`co2_emissions_capita`), and Child mortality (`childmortality`).

## 🛠️ Methodology and Tools
The analysis was conducted using the **R programming language**

**Key R Packages Used:**
`plm`: For estimating panel data econometric models.
`ExPanDaR` & `ggplot2`: For interactive exploratory data analysis and visual representations of the data.

**Econometric Models Estimated:**
To handle the variance across different periods and subjects, several panel data models were constructed and compared:
1. **Pooling Model (Pooled OLS)**: Assumes independent and identically distributed observations.
2. **Fixed Effects Model (Oneway and Twoways)**: Controls for time-invariant unobserved individual characteristics (and time shocks in the twoway model).
3. **Random Effects Model (Oneway and Twoways)**: Assumes that variations across entities are random and uncorrelated with the predictor variables.

**Model Validation:**
**Breusch-Pagan Test**: Used to check for latent heteroskedasticity in the data.
**F-Test for Individual Effects**: Used to validate the significance of fixed effects over the pooled model.
**Hausman Test**: Used to choose between Fixed Effects and Random Effects models by testing for correlation between individual differences and explanatory variables.

## 📈 Key Findings
Based on the statistical tests (F-test and Hausman test), the **Fixed Effects model** was identified as the most robust and appropriate model for this dataset. 

The general conclusions drawn from the econometric estimations are:
**Economic Growth**: An increase in GDP per capita is significantly associated with an increase in life expectancy, confirming that economic well-being positively impacts health.
**Trade and Savings**: Higher gross domestic savings and increased imports show a positive correlation with life expectancy. Exports also have a positive effect, though less pronounced.
**Child Mortality**: As expected, child mortality is a critical factor that has a strongly negative and highly significant impact on overall life expectancy.
**CO2 Emissions**: Surprisingly, an increase in CO2 emissions showed a positive association with life expectancy.This counterintuitive result likely reflects an underlying correlation with industrialization and rapid economic development, rather than a direct health benefit.

## 🚀 How to Run the Code
1. Clone this repository to your local machine.
2. Ensure you have R installed along with the required libraries (`plm`, `ExPanDaR`, `ggplot2`, `tidyverse`, `readxl`, `knitr`).
3. Place the dataset `dati.xlsx` in the same working directory as the R script.
4. Run `worldBank_panelData.R` to execute the data cleaning, exploratory data analysis, and model estimations.
