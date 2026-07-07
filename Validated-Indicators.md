# Key Terms

[Indicator](https://www.sciencedirect.com/science/article/abs/pii/S0033350605000053?via%3Dihub): A public health indicator is a standardized measure used to track and monitor a health condition or behavioral risk factor. 

[Validation](https://builtin.com/data-science/data-validation): Validation is the process of verifying data quality and the reliability and usefulness of measures calculated from the data. 

[Prevalence](https://www.cdc.gov/nchs/hus/sources-definitions/prevalence.htm): The number of cases of a disease, number of infected people, or number of people with another attribute present during a specific period. This measure is often expressed as a [period prevalence](https://www.nimh.nih.gov/health/statistics/what-is-prevalence) (for example, the prevalence of diabetes per 1,000 people during a specified year). 

[Incidence](https://www.cdc.gov/nchs/hus/sources-definitions/incidence.htm): The number of cases of disease having their onset during a specific period. This measure is often expressed as a rate (for example, the incidence of measles per 1,000 children aged 5–15 years during a specified year). Incidence is rarely used in electronic health record (EHR)-based chronic disease surveillance because the true date of disease onset is often unknown, and diagnosis date may reflect documentation timing rather than incident disease.

# What is an _indicator_?
A chronic disease indicator is a standardized measure used to track and monitor chronic diseases for public health surveillance. Indicators can be measures of condition incidence, prevalence, mortality, screening completion, or risk behaviors. Indicators are often broken down by geographic units and demographic groups (disaggregated) to provide a more nuanced understanding of community risks and resource needs (See also [Demographic and Risk Groups](https://github.com/NACDD/MENDS-local-queries/wiki/Demographic-Groups))  

Indicators are used to monitor trends over time, understand risk factors and resource needs, guide prevention strategies and policy decisions, and evaluate program performance. For example, the [Chronic Disease Indicators](https://www.cdc.gov/pcd/issues/2024/24_0109.htm) web tool compiles key measures from several surveys, vital records, and administrative data sets using standard definitions to obtain comparable estimates across the United States and among demographic groups. 

Some indicators in MENDS can also be used to group individuals by risk behavior to explore the association between individual characteristics (e.g., body mass index) or risk behaviors (e.g., smoking) and occurrence of other health conditions. For example, the prevalence of current smokers in a population can be a primary indicator for smoking cessation programs as described below. Grouping patients by smoking status categories—such as those who currently smoke, who previously smoked, and who have never smoked—can be used to examine differences in occurrence of other health outcomes (see also Demographic and Risk Groups).

# What is _validation_?
Validation is the process of verifying the quality of data and measures calculated from them. For EHR data applied to public health surveillance or research, two types of validation are typically used: 

[Internal validation](https://www.cdc.gov/pcd/issues/2024/23_0409.htm) involves checking characteristics like data types, ranges, and consistency and comparing outputs of algorithms that assign specific conditions or risk factors with actual patient records to verify that the algorithms are classifying patients accurately. Internal validation helps ensure that the data are high quality and can provide correct measures. 

[External validation](https://link.springer.com/article/10.1186/s12889-025-21633-7) involves comparing measures obtained from EHR data to another established data source, such as a population survey or completed research study, to assess whether the EHR-derived estimates are similar in size and provide analogous geographic and demographic patterns. External validation provides context to the measures to guide interpretation and use of the new EHR-based measures.

# How are indicators validated in MENDS?
MENDS data are validated in several stages to identify and correct errors. The MENDS Coordinating Center team (National Association of Chronic Disease Directors, NACDD) organizes validation stages. Stages 0 through 3 are internal validation, and Stage 4 is external validation. 

Stage | Description
-- | --
Stage 0: Data confirmation | The team sends each data contributor a list of the data domains they are expected to provide and asks them to confirm what they have. The MENDS Coordinating Center reviews their responses and follows up on anything unusual so that any missing pieces are caught before the process (extract, transfer, and load, or ETL script) is built to load the data into MENDS. This stage prevents completing initial data loads without key data elements.
Stage 1: Extract, transform, and load (ETL) script | ETL scripts are run on the MENDS database to check basic counts of patients, visits, vitals, labs, and prescriptions over time. The MENDS Coordinating Center reviews these summaries, and if something looks off, they review the source data and the ETL script to find the cause. When possible, the data are corrected, or the ETL script is updated, and a corrected dataset is extracted and loaded into MENDS.
Stage 2: Data characterization | SQL scripts are run on the MENDS database to look at how key data elements are distributed—for example, their minimum, maximum, average, and median values. The MENDS Coordinating Center reviews these summaries to make sure the data fall within expected ranges. This step helps confirm that the database is producing valid, clinically meaningful measures that can be used for epidemiologic analysis.
Stage 3: Algorithm | Randomly selected patient IDs are sent to the data contributor so they can check their own source system to determine whether the algorithm correctly flags the right conditions. The MENDS Coordinating Center reviews each data coordinator’s validation results. If fewer than 90% of the cases pass validation, the team updates the ETL, the source data, or the MENDS database as needed, and then sends a new set of patient IDs to the data contributor to retest.
Stage 4: External VALIDATION | Partner sites look at MENDS surveillance estimates alongside other trusted data sources—like BRFSS, NHANES, or claims-based estimates—to see whether the patterns and levels are consistent. This comparison helps confirm that MENDS is producing reasonable and credible population estimates.

#Which indicators have been validated in MENDS?
Several chronic disease indicators have been incorporated into MENDS as standard algorithms that can be reliably used across the entire network. These indicators have had [extensive internal validation](https://www.cdc.gov/pcd/issues/2024/23_0409.htm) with all data contributors to provide MENDS data users with a reasonable assurance that the data are high-quality and that condition algorithms will provide comparable information among data contributors and locations. 

Most of the validated indicators in MENDS are based on established algorithms developed for public health surveillance use in the Electronic medical record Support for Public Health ([ESP](https://www.esphealth.org/features#casereporting)) data model. These algorithms assess clinical information such as vital signs, diagnosis codes, laboratory results, social history, and prescription data to identify patients who have the condition of interest for calculating public health measures such as prevalence, incidence, or proportion of diagnosed patients who are receiving effective treatment—typically measured as “control” of the condition, which may be determined by evidence in the health record of receiving the recommended treatment or having re-attained normal physical measurements (or both). 

As of June 2026, validated indicators available in MENDS include:

Condition & Measure | Condition Name  (in nodis_x tables)* | References
-- | -- | --
Asthma Prevalence | asthma | [ESP Case Detection Algorithm - Asthma (document version 3.13)](https://espnet.atlassian.net/wiki/download/attachments/93585410/ESP%20Case%20Definition%20Asthma%20v3.13%202024-08-29.pdf?api=v2)
Diabetes Prevalence and Control | diabetes:diagnosed diabetes:type-2 diabetes:type-1 | [ESP Case Detection Algorithm - Diabetes Type 1/2 (document version 1.3)](https://espnet.atlassian.net/wiki/download/attachments/93585410/ESP%20Case%20Definition%20Diabetes%20v1.3_20230914.pdf?api=v2)
Hypertension Prevalence and Control | mendshypertension (1-year period prevalence) | [ESP Case Detection Algorithm - Hypertension Period Prevalence (document version 1.0)](https://public.3.basecamp.com/p/WNt21XSim7prLbG59estg6v3)
Body Mass Index (BMI) | Not applicable** | [ESP Case Detection Algorithm - Obesity (document version 1.41)](https://espnet.atlassian.net/wiki/download/attachments/93585410/ESP%20Obesity%20Case%20Definition%20v1.41%2020160607.docx?version=1&modificationDate=1527781673836&cacheVersion=1&api=v2)
Smoking Status | Not applicable** | [ESP Case Detection Algorithm – Smoking (document version 1.1)](https://espnet.atlassian.net/wiki/download/attachments/93585410/ESP%20Smoking%20Case%20Definition%2020130827.docx?version=1&modificationDate=1527781705365&cacheVersion=1&api=v2)