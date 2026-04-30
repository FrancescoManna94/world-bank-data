# world-bank-data
# Econometric Analysis of Panel Data: Life Expectancy and Economic Indicators

[cite_start]This repository contains the final project for the "Data Science per le Strategie Aziendali" (Data Science for Business Strategies) master's degree course[cite: 2, 4]. [cite_start]The project conducts an exploratory and econometric panel data analysis to investigate the relationship between life expectancy, GDP per capita, and various socio-economic factors across different countries[cite: 21, 22, 25].

## 📊 Dataset Overview
[cite_start]The data utilized in this project is sourced from the World Bank[cite: 27]. 
* [cite_start]**Dimensions**: The dataset comprises 9,248 observations and 20 variables[cite: 29].
* [cite_start]**Timeframe**: Observations span from 1960 to 2019, forming an unbalanced panel due to varying observation periods and missing data for developing countries[cite: 40, 186].
* [cite_start]**Target Variable**: Life Expectancy at birth (`lifeexpectancy`)[cite: 182].
* [cite_start]**Key Predictors**: GDP per capita (`gdp_capita`), Income classification (`income`), Gross domestic savings (`grossdomsavings_gdp`), Imports/Exports (`imports_gdp`, `exports_gdp`), CO2 emissions per capita (`co2_emissions_capita`), and Child mortality (`childmortality`)[cite: 183].

## 🛠️ Methodology and Tools
[cite_start]The analysis was conducted using the **R programming language**[cite: 24]. 

**Key R Packages Used:**
* [cite_start]`plm`: For estimating panel data econometric models[cite: 222].
* [cite_start]`ExPanDaR` & `ggplot2`: For interactive exploratory data analysis and visual representations of the data[cite: 45].

**Econometric Models Estimated:**
[cite_start]To handle the variance across different periods and subjects, several panel data models were constructed and compared[cite: 176, 177]:
1. [cite_start]**Pooling Model (Pooled OLS)**: Assumes independent and identically distributed observations[cite: 184].
2. [cite_start]**Fixed Effects Model (Oneway and Twoways)**: Controls for time-invariant unobserved individual characteristics (and time shocks in the twoway model)[cite: 178, 328, 329].
3. [cite_start]**Random Effects Model (Oneway and Twoways)**: Assumes that variations across entities are random and uncorrelated with the predictor variables[cite: 179, 306, 390].

**Model Validation:**
* [cite_start]**Breusch-Pagan Test**: Used to check for latent heteroskedasticity in the data[cite: 201, 208, 215].
* [cite_start]**F-Test for Individual Effects**: Used to validate the significance of fixed effects over the pooled model[cite: 294, 295].
* [cite_start]**Hausman Test**: Used to choose between Fixed Effects and Random Effects models by testing for correlation between individual differences and explanatory variables[cite: 318, 321].

## 📈 Key Findings
[cite_start]Based on the statistical tests (F-test and Hausman test), the **Fixed Effects model** was identified as the most robust and appropriate model for this dataset[cite: 299, 321, 485]. 

[cite_start]The general conclusions drawn from the econometric estimations are[cite: 468]:
* [cite_start]**Economic Growth**: An increase in GDP per capita is significantly associated with an increase in life expectancy, confirming that economic well-being positively impacts health[cite: 469, 470].
* [cite_start]**Trade and Savings**: Higher gross domestic savings and increased imports show a positive correlation with life expectancy[cite: 471, 473]. [cite_start]Exports also have a positive effect, though less pronounced[cite: 475, 476].
* [cite_start]**Child Mortality**: As expected, child mortality is a critical factor that has a strongly negative and highly significant impact on overall life expectancy[cite: 479, 480].
* **CO2 Emissions**: Surprisingly, an increase in CO2 emissions showed a positive association with life expectancy. [cite_start]This counterintuitive result likely reflects an underlying correlation with industrialization and rapid economic development, rather than a direct health benefit[cite: 477, 478].

## 🚀 How to Run the Code
1. Clone this repository to your local machine.
2. Ensure you have R installed along with the required libraries (`plm`, `ExPanDaR`, `ggplot2`, `tidyverse`, `readxl`, `knitr`).
3. Place the dataset `dati.xlsx` in the same working directory as the R script.
4. Run `worldBank_panelData.R` to execute the data cleaning, exploratory data analysis, and model estimations.

## 👥 Authors
* [cite_start]Barbieri Maria Rosaria [cite: 5]
* [cite_start]Alampi Antonio [cite: 6]
* [cite_start]Langè Francesco Giovanni [cite: 7]
* [cite_start]Mannarino Francesco [cite: 8]
* [cite_start]Franco Antonio [cite: 9]
* [cite_start]Gagliardi Cinzia [cite: 10]
* [cite_start]Lindia Pierfrancesco [cite: 11]
* [cite_start]Rizzo Francesco [cite: 12]
