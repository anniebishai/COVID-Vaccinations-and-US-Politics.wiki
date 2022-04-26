Welcome to the COVID-Vaccinations-and-US-Politics wiki!

# Data Sources

- Vaccination administration progress: [CDC](https://data.cdc.gov/Vaccinations/COVID-19-Vaccinations-in-the-United-States-County/8xkx-amqh) We used March 1, 2021, September 1, 2021, and March 1, 2022 as "checkpoints" in rates of first dose administration, series completeion, and booster administration. 
- Census information: Included in the above CDC dataset; original source is the [2019 Vintage Census Population Estimates](https://www.census.gov/newsroom/press-kits/2020/population-estimates-detailed.html).
- Social vulnerability and uninsurance data (2018): [Agency for Toxic Substances and Disease Registry (ATSDR)](https://www.atsdr.cdc.gov/placeandhealth/svi/data_documentation_download.html)
- Vaccine hesitancy data: [Institute for Health Metrics and Evaluation (IHME)](https://www.healthdata.org/acting-data/covid-19-vaccine-hesitancy-us-county-and-zip-code), measured Feb. 18, 2022 through Feb. 24, 2022. [(Complete Methodology)](https://www.healthdata.org/node/8770)
    * Hesitancy measures are calculated based on response to the question, "If a vaccine to prevent COVID-19 (coronavirus) were offered to you today, would you choose to get vaccinated?" by respondents who indicate they have not already received a vaccine. Our hesitancy measures for a given county are based on the mean of zip-code-level predictions by IHME.
- 2020 election results: [Ajaypal Singh on Kaggle](https://www.kaggle.com/ajaypalsinghlo/us-election-2020-president-county-candidate/data?select=president_county_candidate.csv)

## Missing Data and Caveats

- In the CDC vaccine-tracking dataset, which contains data reported by vaccine providers, 469 of 3138 counties were missing values for one or more of the dates we sampled. Some causes of missing or incomplete dataa are listed [here](https://www.cdc.gov/coronavirus/2019-ncov/vaccines/distributing/about-vaccine-data.html), but we were not able to find specific reasons for the non-reporting of every county. Based on the distribution of data, we ascertained that the data was not missing at random. A substantial portion of the missing data (74% of the missing values on one of the three dates used) are from counties in Texas, where there is known and extreme [partisanship](https://www.texasattorneygeneral.gov/news/releases/texas-vs-fed-er-al-vac-cine-mandates) around federal COVID policy. Considering this and the fact that the missing vaccination data comprised over 10% of the total observations, we chose not to omit these rows from the analysis or modeling. They are represented as 0.0 in the data.

- In order to minimize the impact of missing data, we created a column in which zero (missing) values from the September 2021 vaccination columns are imputed as the mean of March 2021 and March 2022 values. We also added a binary feature for each vaccination checkpoint date in which observations were "flagged" as missing or not. Imputed September values were used in the clustering model along with the "missing" feature, thus mathematically differentiating rows that were imputed from those that contain real vaccination data.

- Alaska's election districts to not correspond to its counties, so county-wide data from the 2020 election is not included here. Rather, the values for election data in all Alaska counties reflect a state average.

# Data Dictionary

**[dataset as .csv file](./clean_data/final_data_formodeling.csv)**

| Feature | Type | Description |
|---------|------|--------|
| County_State | string | County and state |
| Administered_Dose1_Recip_030121, 090121, 030122 | float | Number of people residing in the county who have received at least one dose of a covid vaccine, reported on March 1, 2021, September 1, 2021, and March 1, 2022 |
| Administered_Dose1_Pop_Pct_030121, 090121, 030122 | float | Percent of Total Pop with at least one dose of a covid vaccine, reported on March 1, 2021, September 1, 2021, and March 1, 2022 |
| Dose1_Pop_Pct_090121_impute | float | Same as Dose1_Pop_Pct_090121, but with 0s from non-reporting counties replaced with the mean of that county's March 2021 and March 2022 data |
| Series_Complete_Pop_Pct_090121, 030122 | float | Percent of people who are fully vaccinated (have second dose of a two-dose vaccine or one dose of a single-dose vaccine) based on the jurisdiction and county where recipient lives, reported on September 1, 2021 and March 1, 2022 |
| Series_Complete_Pop_Pct_090121_impute | float | Same as Series_Complete_Pop_Pct_090121, but with 0s from non-reporting counties replaced with the mean of that county's March 2021 and March 2022 data |
| Booster_Doses_Vax_Pct_030122 | float | Percent of people who are fully vaccinated and have received a booster (or additional) dose of a covid vaccine, reported on March 1, 2022 |
| Missing_March21 | integer | 0 = county reported vaccine data on March 1, 2021; 1 = county did not report, and value is 0
| Missing_Sept21 | integer | 0 = county reported vaccine data on Sept 1, 2021; 1 = county did not report, and value is 0
| Missing_March22 | integer | 0 = county reported vaccine data on March 1, 2022; 1 = county did not report, and value is 0
| Pct_Uninsured | float | Percent of people without health insurance |
| SVI_Socio | float | Mean social vulnerability percentile, Socioeconomic theme |
| SVI_HHDisab | float | Mean social vulnerability percentile, Household Composition & Disability theme |
| SVI_Minority | float | Mean social vulnerability percentile, Minority Status & Language theme |
| SVI_HousingTransp | float | Mean social vulnerability percentile, Housing Type & Transportation theme |
| SVI_Overall | float | Mean social vulnerability percentile, overall |
| SVI_Ctgy | float | Quartile in which the county falls in overall SVI score |
| Metro_Status | float | 0 = non-metro, 1 = metro
| Census2019 | float | Total population |
| Census2019_18to64Pop | float | Population aged 18-64 |
| Census2019_65PlusPop | float | Population aged 65 and over |
| Census2019_Pct_65Plus | float | Population aged 65 and over as a percent of total population | 
| Pct_Hesitant_Feb22 | float | Mean population percentage responding that they would "probably," "probably not," or "definitely not" take a Covid vaccine |
| Pct_Somewhat_Hesitant_Feb22 | float | Mean population percentage responding that they would "probably" or "probably not" take a Covid vaccine |
| Pct_Highly_Hesitant_Feb22 | float | Mean population percentage responding that they would "definitely not" take a Covid vaccine |
| Hesitant_nzip | float | Hesitancy percentage (mean) times number of zip code districts from which mean was taken |
| Somewhat_Hesitant_nzip | float | Somewhat-hesitant mean times number of zip code districts from which mean was taken |
| Highly_Hesitant_nzip | float | High-hesitancy mean times number of zip code districts from which mean was taken |
| Candidate_Won | float | 0 = Joe Biden; 1 = Donald Trump |
| Pct_Trump | float | Votes for Trump as a percent of total votes |
| Pct_Biden | float | Votes for Biden as a percent of total votes |
