## Key Terms
[Demographics](https://leadershipdevelopment.extension.wisc.edu/articles/what-you-can-learn-about-your-community-from-demographics/): Demographics refer to information that can be used to group people for analysis based on individual characteristics that might affect risk behaviors, exposures, or health outcomes. 

[Disaggregation](https://www.prb.org/articles/building-up-communities-by-breaking-down-data/): The analytical process of breaking health metrics down by demographic groups like age, sex, or race and ethnicity to better understand differences in health conditions and identify opportunities for public health interventions. 

[Recoding](https://the.datastory.guide/hc/en-us/articles/4574203854991-Recoding): Replacing some of the existing data field values with new values to standardize the information for data analysis.  

Recoding may be necessary to: 

1. Correct problems in the data, such as the same information being coded in different ways across healthcare systems that contribute to a data system,  
1. Aggregate continuous or several categorical values into a larger grouping of interest, such as creating age groups from patient ages to simplify analysis, or 
1. Combine groupings of two different fields to match external data sources, such as combining race and ethnicity to produce race-ethnicity groupings to align with census tables. 

[Representativeness](https://bmjmedicine.bmj.com/content/2/1/e000399): In medical or population health studies, representativeness is the degree to which the sample population being studied will produce estimates that reflect the intended population. In practice, it means that the distribution of age, sex, race, and other characteristics in the sample reflect the underlying population the patients come from.

# How well do MENDS data match local and state populations? 

By their nature, electronic health record (EHR) data are a convenience sample of people who use healthcare. Since access to and use of healthcare services varies among people with different backgrounds, it is important to consider representativeness of the patient sample when using EHR data to public health surveillance.  

MENDS reviews patient coverage (that is, counts of patients who are receiving medical care at each geographic level) and representativeness annually and provides data contributors and users with a summary report for awareness of overall characteristics of the MENDS dataset compared to the U.S. Census. The national MENDS dataset generally matches the census age and ethnicity percentages.  

MENDS data slightly oversample women and include a higher proportion of White and Black patients and lower proportion of other racial groups compared to the census. Some of this deviation from census expectations may be due to regional differences in population demographics, since MENDS does not have even coverage in all states. These differences may also reflect underlying variation in healthcare access and use in the contributing healthcare systems. 

## Comparison of MENDS (2024) to the U.S. Census (2023)
### By age:
<img width=75% height=75% alt="Age" src="https://github.com/user-attachments/assets/aaf207f7-eba7-4a4d-a65a-aea3802e03a4" />

### By sex:
<img width=75% height=75% alt="Sex" src="https://github.com/user-attachments/assets/bd911b43-d042-44d9-9b43-3d31b22b30f0" />

### By race:
<img width=75% height=75% alt="Race" src="https://github.com/user-attachments/assets/baa10f90-8ae2-47b0-a484-0ca61ce7ac14" />

### By ethnicity:
<img width=75% height=75% alt="Ethnicity" src="https://github.com/user-attachments/assets/45649412-f96b-4ecf-8c2f-e82916c18c26" />

For custom queries at the state and local levels, MENDS encourages data users to assess patient counts and characteristics within their geographic areas of interest against [available census information](https://data.census.gov/) as part of routine data review and analysis. Reviewing patient counts and demographic profiles can help data users assess the reliability and potential generalizability of chronic disease estimates obtained from MENDS data.  

When MENDS patient demographic profiles deviate considerably from the underlying population’s characteristics, crude (unadjusted) chronic disease metrics obtained with a custom query should be used with caution. In these cases, metrics may not be generalizable to the broader community. Adjusted estimates obtained through statistical approaches such as weighting or modeling may be required to produce more reliable chronic disease metrics for geographic areas with low coverage or a poor demographic match to the community of interest. 

For interpreting metrics derived from EHR data, it is important to remember that the patients sampled in EHR data will always have one trait that may not be representative of everyone in the broader community—the dataset contains information on people who have access to and use healthcare services. 

# What demographic groups and subgroups are available in MENDS? 

MENDS has several demographic fields that can be used to explore population differences in health status or behavioral risks using disaggregation. 

These demographic fields include: 

* Age, 
* Sex,  
* Race, and 
* Ethnicity. 

Age is numerical and typically is analyzed as age groups that can be set by data user preference. Sex, race, and ethnicity may be coded differently among data contributors and health systems (for example, with female sex entered as “F”, “female”, or “FEMALE”). While data contributors generally work to standardize coding within their datasets, it is possible that the raw values for demographic groups could have multiple coded values that have the same meaning.  

Sometimes, data users may need to use raw values to efficiently identify and capture lower frequency demographic groups to understand the needs of a specific population. Data users may also wish to combine several lower frequency subgroups to get a sufficient sample size for analysis. Both needs can be addressed by manually recoding the data to the desired demographic subgroups to address any discrepancies in the raw values. 

Manually recoding of demographic groups can take additional time and effort to investigate available values within each demographic field and assign them to values in the script. For this reason, MENDS has a standardized demographic coding tables available to simplify recoding of these fields to standardized sex, race, and ethnicity subgroups. In the recoding process, granularity of potentially available racial groups may be lost since the standard recoding organizes patients under several high-level racial groups.  

The standardized recoded values in MENDS for sex, race, and ethnicity are: 

* Sex: M, F, U (male, female, or unknown/other), 
* Race: American Indian or Alaska Native, Asian, Black, Native Hawaiian or other Pacific Islander, White, Multiple Races, Other, and Unspecified, 
* Ethnicity: Hispanic, Not Hispanic, Unspecified 

The standardized recoded race and ethnicity values in MENDS are currently limited to several high-level groupings, such as “Asian” or “Hispanic”, which does not allow for a more granular analysis of community needs or behavioral risks that may differ among members of these higher-level groupings due to differences in socioeconomic factors or cultural experiences. This is a recognized limitation of using standardized high-level demographic categories for surveillance. Access to disaggregated demographic group estimates at a more granular level can [benefit understanding of local community health and resource needs](https://www.chcf.org/resource/disaggregating-unpacking-data-tell-truer-stories-ourselves/). In such cases, if additional demographic values are available in the raw data, manual recoding to meet a specific need may be required to meet a specific surveillance need. 

# How do I access and customize demographic groups in a custom query? 

Age values are stored numerically and need to be grouped for aggregate analysis. These groupings can be set by user preference using a standard CASE WHEN statement. 

Categorical demographic fields can be accessed directly from their source tables to obtain or manually recode the raw values. These can also be joined to other tables to recode based on standardized categories. 

Example queries will be added in the future to support users with the development of custom queries.