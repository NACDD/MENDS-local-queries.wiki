_Updated: July 1, 2026_

[Aggregation](https://em360tech.com/tech-articles/what-data-aggregation-definition-benefits-examples): Data aggregation is “the process of collecting data from multiple sources and combining it into a single unified view.”
In MENDS, data aggregation happens at two levels.  
* MENDS data contributors aggregate EHR data from several healthcare systems or clinics into a single patient-level dataset.  
* MENDS combines many patients records into aggregate surveillance measures for public health use by calculating counts, rates, or proportions to produce chronic disease indicators such as patient coverage (counts) by geographic areas or disease prevalence (proportions).

[Algorithm](https://www.geeksforgeeks.org/introduction-to-algorithms/): An algorithm is set of analytical instructions or decision rules that include or exclude specific information or individuals. Note that “electronic phenotype” and “algorithm” are often used interchangeably in this context.

[Case definition](https://ndc.services.cdc.gov/): A surveillance case definition is a set of uniform criteria used to define a disease for public health surveillance.

[Data governance](https://datagovernance.com/the-data-governance-basics/definitions-of-data-governance/): According to The Data Governance Institute, data governance is “a system of decision rights and accountabilities for information-related processes, executed to agreed-upon models which describe who can take what actions with what information, and when, under what circumstances, using what methods.” In simpler language, data governance is decision-making about how, when, and why data is accessed and used. 

[Data model](https://www.gooddata.com/blog/what-a-data-model/): A data model is “an abstract representation of data structures that are used to organize and manage data in a database or information system.” Data models define the relationships between pieces of information and provide a standardized framework for organizing, storing, and retrieving those pieces of information.

[Demographics](https://leadershipdevelopment.extension.wisc.edu/articles/what-you-can-learn-about-your-community-from-demographics/): Demographics refer to information that can be used to group people for analysis based on individual characteristics that might affect risk behaviors, exposures, or health outcomes.

[Disaggregation](https://www.prb.org/articles/building-up-communities-by-breaking-down-data/): The analytical process of breaking health metrics down by demographic groups like age, sex, or race and ethnicity to better understand differences in health conditions and identify opportunities for public health interventions.

[Electronic health record](https://www.cms.gov/priorities/key-initiatives/e-health/records): An electronic health record (EHR) is an electronic version of a patient’s medical history that is maintained by a healthcare provider to document the patient’s medical conditions, visits, and care received. 

[Electronic phenotype](https://pmc.ncbi.nlm.nih.gov/articles/PMC6583807/): An electronic phenotype operationalizes the case definition for extracting public health information from a specific data system by identifying patients with certain characteristics of interest (either exposures or outcomes).

[Incidence](https://www.cdc.gov/nchs/hus/sources-definitions/incidence.htm): The number of cases of disease having their onset during a specific period. This measure is often expressed as a rate (for example, the incidence of measles per 1,000 children aged 5–15 years during a specified year). Incidence is rarely used in electronic health record (EHR)-based chronic disease surveillance because the true date of disease onset is often unknown, and diagnosis date may reflect documentation timing rather than incident disease.

[Indicator](https://www.sciencedirect.com/science/article/abs/pii/S0033350605000053?via%3Dihub): A public health indicator is a standardized measure used to track and monitor a health condition or behavioral risk factor.  

[Prevalence](https://www.cdc.gov/nchs/hus/sources-definitions/prevalence.htm): The number of cases of a disease, number of infected people, or number of people with another attribute present during a specific period. This measure is often expressed as a [period prevalence](https://www.nimh.nih.gov/health/statistics/what-is-prevalence) (for example, the prevalence of diabetes per 1,000 people during a specified year). 

[Recoding](https://the.datastory.guide/hc/en-us/articles/4574203854991-Recoding): Replacing some of the existing data field values with new values to standardize the information for data analysis.

Recoding may be necessary to:

1. Correct problems in the data, such as the same information being coded in different ways across healthcare systems that contribute to a data system,
2. Aggregate continuous or several categorical values into a larger grouping of interest, such as creating age groups from patient ages to simplify analysis, or
3. Combine groupings of two different fields to match external data sources, such as combining race and ethnicity to produce race-ethnicity groupings to align with census tables.

[Representativeness](https://bmjmedicine.bmj.com/content/2/1/e000399): In medical or population health studies, representativeness is the degree to which the sample population being studied will produce estimates that reflect the intended population. In practice, it means that the distribution of age, sex, race, and other characteristics in the sample reflect the underlying population the patients come from.

[SQL (Structured Query Language)](https://www.geeksforgeeks.org/sql/what-is-sql/): a domain-specific, standardized programming language used to interact with relational database management systems, such as PostgreSQL or SQL Server. A relational database has data structured in rows and columns stored in several tables that are linked together through shared identification fields, or keys. 

SQL has several different dialects that are unique to specific relational database management systems, including postgreSQL and SQL Server T-SQL. These dialects are largely the same as standard (ANSI) SQL but do sometimes vary in their syntax for specific functions.

[Use case](https://mihin.org/what-is-a-use-case/): A use case is a unique instance of sharing a specific type of information regarding patients and their health.

[Validation](https://builtin.com/data-science/data-validation): Validation is the process of verifying data quality and the reliability and usefulness of measures calculated from the data.
* [Internal validation](https://www.cdc.gov/pcd/issues/2024/23_0409.htm) involves checking characteristics like data types, ranges, and consistency and comparing outputs of algorithms that assign specific conditions or risk factors with actual patient records to verify that the algorithms are classifying patients accurately. Internal validation helps ensure that the data are high quality and can provide correct measures. 

* [External validation](https://link.springer.com/article/10.1186/s12889-025-21633-7) involves comparing measures obtained from EHR data to another established data source, such as a population survey or completed research study, to assess whether the EHR-derived estimates are similar in size and provide analogous geographic and demographic patterns. External validation provides context to the measures to guide interpretation and use of the new EHR-based measures.