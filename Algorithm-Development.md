# Key Terms

[Case definition](https://ndc.services.cdc.gov/): A surveillance case definition is a set of uniform criteria used to define a disease for public health surveillance.

[Electronic phenotype](https://pmc.ncbi.nlm.nih.gov/articles/PMC6583807/): An electronic phenotype operationalizes the case definition for extracting public health information from a specific data system by identifying patients with certain characteristics of interest (either exposures or outcomes).

[Algorithm](https://www.geeksforgeeks.org/introduction-to-algorithms/): An algorithm is set of analytical instructions or decision rules that include or exclude specific information or individuals. Note that “electronic phenotype” and “algorithm” are often used interchangeably in this context.

[Use case](https://mihin.org/what-is-a-use-case/): A use case is a unique instance of sharing a specific type of information regarding patients and their health

# Why would I need to develop an algorithm?

MENDS has several [validated chronic disease indicators](https://github.com/NACDD/MENDS-local-queries/wiki/Validated-Indicators), such as hypertension and diabetes prevalence. Development and validation of these indicators takes time, so we do not yet have indicators for all conditions that might be of interest to MENDS data users.

If a condition of interest is not already established in MENDS as a validated indicator, you can work with your data contributor to develop your own case definition and electronic phenotype (algorithm) to obtain local surveillance information about your condition of interest.

# How do I develop an algorithm?

Developing an algorithm starts with establishing a strong understanding of your surveillance purpose or “use case” and the type of information that healthcare providers use to directly or indirectly document the presence of the condition of interest in electronic health record (EHR) data. You can perform a literature review or talk to healthcare providers who are experts on the condition of interest to learn more about the types of information to look for in EHR data.

You will use this information to develop an algorithm that identifies and counts the number of patients in your surveillance population (denominator) and the number of cases of your condition of interest (numerator). These values are used to calculate surveillance estimates, such as incidence or prevalence.

Once you have a working algorithm, it is important to compare your estimates to other established data sources to check that your algorithm is getting similar results (external validation).

If your results are very different from estimates provided by other established data sources, you should review your algorithm for potential sources of bias. Carefully compare your data and approach to the other data source.

The differences you have observed may reflect real differences in disease occurrence in your surveillance population. Or you might find opportunities to improve your algorithm to capture more possible cases or to exclude patients who do not have the condition of interest.

MENDS has several resources to help you take a systematic approach to developing and documenting a new algorithm: 
1. Developing Electronic Health Record-Based Electronic Phenotypes for Chronic Disease Indicators ([concept brief](https://chronicdisease.org/wp-content/uploads/2025/07/MENDS-Developing-EHR-Based-Electronic-Phenotypes.pdf))
2. MENDS Algorithm Development Worksheet ([pdf](https://github.com/user-attachments/files/23751209/MENDS.Algorithm.Development.Worksheet.Final.28.July.2025.pdf))
3. MENDS Algorithm Development Worksheet Fillable Tables ([xlsx](https://github.com/user-attachments/files/21487736/MENDS.Algorithm.Worksheet.Tables.Final.28.July.2025.xlsx))
