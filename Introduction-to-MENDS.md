_Updated: July 7, 2026_

# Key Terms 

[Electronic health record](https://www.cms.gov/priorities/key-initiatives/e-health/records): An electronic health record (EHR) is an electronic version of a patient’s medical history that is maintained by a healthcare provider to document the patient’s medical conditions, visits, and care received. 

[Data governance](https://datagovernance.com/the-data-governance-basics/definitions-of-data-governance/): According to The Data Governance Institute, data governance is “a system of decision rights and accountabilities for information-related processes, executed to agreed-upon models which describe who can take what actions with what information, and when, under what circumstances, using what methods.” In simpler language, data governance is decision-making about how, when, and why data is accessed and used. 

[Data model](https://www.gooddata.com/blog/what-a-data-model/): A data model is “an abstract representation of data structures that are used to organize and manage data in a database or information system.” Data models define the relationships between pieces of information and provide a standardized framework for organizing, storing, and retrieving those pieces of information.  

[Aggregation](https://em360tech.com/tech-articles/what-data-aggregation-definition-benefits-examples): Data aggregation is “the process of collecting data from multiple sources and combining it into a single unified view.”  

In MENDS, data aggregation happens at two levels.  
* MENDS data contributors aggregate EHR data from several healthcare systems or clinics into a single patient-level dataset.  

* MENDS combines many patients records into aggregate surveillance measures for public health use by calculating counts, rates, or proportions to produce chronic disease indicators such as patient coverage (counts) by geographic areas or disease prevalence (proportions). 

# What is MENDS? 

[Multi-State EHR-Based Network for Disease Surveillance](https://chronicdisease.org/cphl/technical-assistance-hub/data-modernization/mends/) (MENDS) is a distributed network that leverages EHR data to generate timely prevalence estimates of chronic disease measures at national and local levels.  

# How does MENDS work?
 
[MENDS works](https://chronicdisease.org/wp-content/uploads/2025/06/How-MENDS-Works-sm.pdf) through partnerships with several data contributors that aggregate EHR data from their health system and/or clinic partners. MENDS processes data from partnered data contributors to calculate and provide validated chronic disease indicators to authorized public health users.
<p align="center">
<img width="1200" alt="IntroToMENDSDiagram" src="https://github.com/user-attachments/assets/59c701c7-8b9c-4090-afdb-c50addc6c33d" />
</p>

MENDS uses the [Electronic medical record Support for Public health](https://www.esphealth.org/) (ESP) software and data model to process EHR data into standardized tables and run disease detection algorithms to calculate public health metrics. 

Specific applications of MENDS data for public health purposes might include monitoring disease trends, informing policy, planning programs, and evaluating outcomes.  

# How does MENDS protect patient information? 

MENDS works closely with data contributors, data users, and data privacy experts to establish strong data governance requirements that ensure that patient records are protected, and that MENDS data are accessed and used appropriately.  

To protect privacy, neither the MENDS project team, including the Coordinating Center (National Association of Chronic Disease Directors), nor data users see the original individual patient record. MENDS only contains limited geographic and demographic information for analysis of trends by personal characteristics that can affect disease risks, like location, age, sex, or race/ethnicity. MENDS data are only provided to data users as aggregated measures, such as counts, rates, or proportions. Aggregate values are suppressed—that is, are removed or hidden—for groups with very small sample sizes to further protect individual patient information. 

MENDS data users are typically affiliated with a data contributor or a contributor’s health department partner, and many have signed data use agreements that specify how, when, and why they may access, use, or publish MENDS data. Access to and use of MENDS data is limited to authorized users who will apply the information to improve population health.  

# How do data users access MENDS data? 

MENDS data are presented to data users in several ways. The MENDS project team regularly analyzes data and develops specific data products like [publications](https://chronicdisease.org/cphl/technical-assistance-hub/data-modernization/mends/presentations-and-publications/), [reports and infographics](https://chronicdisease.org/cphl/technical-assistance-hub/data-modernization/mends/project-resources/) to inform the public health community about MENDS capacity.  

Authorized data users can access [validated chronic disease indicators](https://github.com/NACDD/MENDS-local-queries/wiki/Validated-Indicators) like hypertension or diabetes prevalence through [RiskScape](https://www.esphealth.org/riskscape). RiskScape is an interactive, web-based data visualization platform with pre-programmed and custom analyses.  

Data users who have specific data needs can also query MENDS using SQL code through a secure custom query portal. Data users can write custom queries for [validated indicators](https://github.com/NACDD/MENDS-local-queries/wiki/Validated-Indicators) with specific geographic or demographic groupings of interest or can [develop new algorithms](https://github.com/NACDD/MENDS-local-queries/wiki/Algorithm-Development) for conditions that are not yet established in MENDS.  

The [MENDS Local Queries GitHub](https://github.com/NACDD/MENDS-local-queries) is a user support tool for developing custom queries. We will continue to add information and tools to support query development. We also welcome suggestions about information and tools to add to the [MENDS Local Queries Wiki](https://github.com/NACDD/MENDS-local-queries/wiki). 

# Can the public access MENDS data? 

Direct access to MENDS data using RiskScape and custom query tools is limited to authorized data users. 

However, the public can access data products derived from MENDS, such as publications [in journals](https://chronicdisease.org/cphl/technical-assistance-hub/data-modernization/mends/presentations-and-publications/) and resources on the [MENDS website](https://chronicdisease.org/cphl/technical-assistance-hub/data-modernization/mends/project-resources/) and affiliated GitHub sites. 

MENDS has also been developing a public-facing dashboard to display several weighted and modeled chronic disease indicators for public access. As of June 2026, the public can access MENDS hypertension data using the MENDS Chronic Disease Data Dashboard. This dashboard presents weighted and modeled hypertension prevalence and control estimates from alongside supplementary community characteristics including sociodemographic variables.

View the dashboard to explore the data at national, state, and local levels here: [https://mendsdata.org/](https://mendsdata.org/). Additional indicators will be added in the near future.

# How can I contact MENDS? 

If you have questions, suggestions, or need support, please contact us at: [mends@chronicdisease.org](mailto:mends@chronicdisease.org)
