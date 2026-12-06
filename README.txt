License: Creative Commons Zero v1.0 Universal
Version 1.0
Date: 2026-12-11

Title: Data Curation Profile on Identity and Memory in Linguistics  

Contributors:
Michaela Richter, UCLA
Maren Arther, UCLA

Project Description:
This is a data curation profile for the academic field of linguistics with a particular emphasis on identity and memory. In coding a selection of 59 articles, our goal was to produce a snapshot of the availability, accessibility, and methodology of domain-specific research data in online journals and repositories.

This profile was compiled for INFS262A: Data Management and Practice as part of the Masters in Library and Information Science program at the University of California, Los Angeles. 


Data Dictionary:
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
|              COLUMN NAME             |             FORMAT OR CONTROLLED VOCABULARY               |                           DESCRIPTION                     |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| DOI/URL                              | doi.org/...                                               | DOI of article                                            |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Title                                | Title                                                     | Article title as it appears in the journal                |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Author                               | Firstname M. Lastname; Firstname M. Lastname              | Author's name as Firstname Lastname and a single middle   |
|                                      |                                                           | initial followed by a period where relevant               |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Journal Name                         | Journal Name                                              | Journal name as it appears                                |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Data Availability Statement          | Not Required; Required                                    | If the journal requires a data availability statement     |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Data Availability Requirement        | Not Required; Deposit in Repository Required; Encouraged  | If the journal has any requirements about making data     |
|                                      |                                                           | publicly available                                        |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Publication Year                     | YYYY                                                      | Year of article publication                               |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Country of Research                  | Country; Country; Country                                 | Where the research is being conducted or site of data     |
|                                      |                                                           | collection (note: often NOT the same as the researcher's  |
|                                      |                                                           | institution or publisher's location!)                     |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Open Access                          | Yes; No; Hybrid                                           | Is the article open access?                               |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Data Collected                       | Data reuse; Sociolinguistic Interviews; Elicitation;      | When an article was reusing data, the type of data in the |
|                                      | Observational Study; Experimental Study; Survey;          | original dataset is listed following Data reuse (ex. Data |
|                                      | Naturalistic Language; Brain Scans; Spectrogram           | reuse; Elicitation). If the researcher collected          |
|                                      |                                                           | additional data as well as reusing data, that precedes    |
|                                      |                                                           | Data reuse.                                               |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Language of Data                     | Language; Language; Language                              | Language studied in the work. If the language is a        |
|                                      |                                                           | dialect, the parent language and dialect are listed       |
|                                      |                                                           | separately.                                               |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Data Deposited? (Use Federer, et     | access restricted; location not stated; upon request;     | We applied Federer et al.'s Data Availability Statement   |
| al 2018 categories)                  | in paper; in SI; in paper and SI; repository; combination;| (DAS) coding categories to DAS when they were present;    |
|                                      | N/A; other                                                | if no DAS was included, we chose the category that best   |                              
|                                      |                                                           |  matched the data and its location in the article itself. |                
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| DOI/URL of Data Deposit              | www...                                                    | DOI or URL of data deposit                                |
|                                      | doi.org/...                                               |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| What data repository?                | Repository Name                                           | Repository of data deposit                                |
|                                      |                                                           |                                                           |                   
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| DOI of Cited Data Paper?             | doi.org/...                                               | DOI of data paper if relevant                             |
|                                      |                                                           |                                                           |
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+
| Funding Source                       | Funder; None                                              | Funding institution if identified by authors. Does not    |     
|                                      |                                                           | include specific grant numbers. Where no funders are      |
|                                      |                                                           | named, we write None.                                     |     
+--------------------------------------+-----------------------------------------------------------+-----------------------------------------------------------+

Article Selection: 
We identified articles for selection by using the UCLA linguistics research guide. We identified relevant journals first (Journal of Memory and Language, Journal of Language, Identity, and Education, and MDPI Languages). We then searched Linguistics and Language Behavior Abstracts (LLBA) for articles containing the keywords "identity" and "memory." 

Data Methodology and Cleaning:
We removed any articles we were unable to access the full contents of. We also did not include any articles that relied on theoretical or literature reviews for their data.

In constructing our dataset, we added several columns. We added Language of data, Country of research, Open Access?, Data Availability Statement, and Data Availability Requirement. We decided to separate values by semicolons when there were multiple per cell. In formatting Author Name we included first name, middle initial followed by a period (when applicable), and last name. 

When initially compiling the funding data, we included individual project grant numbers. During the cleaning process, we decided that wasn’t a meaningful data point and would also be difficult to standardize for further analysis. We opted to remove the individual project identifiers from the Funding Source column altogether and include the funding institutions in our analysis.

We used Python to identify inconsistencies in our data. We used it to format everything in title case when appropriate (for example, Data Collected, but not Article Title. Data Deposited is also all in lowercase because Federer et al's original coding categories are in lowercase). Python was also useful for identifying human error that could be corrected manually. For example, we spelled sociolinguistic wrong (sociolingustic) in one case, and elicitation (eliciation) in another. We filled empty cells with "Not applicable" for DOI/URL of Data Deposit, What data repository?, and DOI of Cited Data Paper?. We exported our cleaned data to a different CSV file at the end of our process. This CSV and our Python script is included in the Data Curation Profile. 

Guidance for Reuse:
We hope that our findings prove useful for researchers in the field, in particular assessing the viability of data reuse. 

