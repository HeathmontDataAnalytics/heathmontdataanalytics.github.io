# Data Collection Methods

## Overview

Data collection is the process of gathering and measuring information on targeted variables in an established system, which then enables one to answer relevant questions and evaluate outcomes. Data collection is a fundamental aspect of research, and it is important to understand the methods used to collect data. This section covers the main methods of data collection, including primary and secondary data collection methods.

## Related Slideshows

- [Research Questions](https://mrmatho.github.io/da-slides/research-questions)
- [Project Management and Collecting Primary Data](https://mrmatho.github.io/da-slides/primary-data-planning)
- [Consent](https://mrmatho.github.io/da-slides/informed-consent)
- [Data Management Planning](https://mrmatho.github.io/da-slides/data-management)
- [Legal Constraints on Data Collection](https://mrmatho.github.io/da-slides/data-collection-law)
- [Ethics in Data Analytics](https://mrmatho.github.io/da-slides/data-ethics)

## Data Collection in the Study Design

### Unit 3 Outcome 1

**Key Knowledge:**

- techniques for identifying, selecting, extracting and validating authentic data stored in large repositories, including:
  - downloading datasets in a range of formats
  - the use of SQL functions to retrieve, filter, sort and link dataset values (SELECT, FROM, WHERE, ORDER BY, INNER JOIN)
  - the use of Boolean operators (AND, NOT, OR) for WHERE statements
  - existence checking, type checking and range checking
- methods for referencing data sources using the American Psychological Association (APA) referencing system

**Key Skills:**

- identify, select, extract and validate relevant data from large repositories using database software
- use the APA referencing system to acknowledge intellectual property

### Unit 3 Outcome 2

**Key Knowledge:**

- methods for collecting primary data, including:
  - surveys
  - interviews
  - observations
- methods for collecting secondary data, including:
  - querying of data stored in large repositories
  - online searches
- characteristics of data types and data structures relevant to manipulating collected data
- suitability of quantitative and qualitative data for manipulation to prepare for data visualisations, including:
  - coding of qualitative data
  - identifying trends, relationships and patterns
- characteristics of data integrity, including:
  - accuracy
  - authenticity
  - correctness
  - reasonableness
  - relevance
  - timeliness
- procedures and techniques for the ethical collection of primary data, including:
  - using participant information statements and/or consent forms
  - de-identifying personal data
- key legal requirements for the protection of intellectual property and the collection, communication and security of data and information, including:
  - Copyright Act 1968 (Cwlth)
  - Health Records Act 2001 (HPP 1, 2, 4)
  - Privacy Act 1988 (Cwlth) (APP 3, 4, 5, 6, 11)
  - Privacy and Data Protection Act 2014 (IPP 1, 2, 4, 10)
- methods for referencing secondary sources using the APA referencing system to acknowledge intellectual property, including:
  - use of citations
  - creation of reference lists
- procedures and techniques for managing data, including:
  - archiving
  - backups (full, incremental, differential)
  - disposal

**Key Skills:**

- apply techniques for searching, collecting, referencing and managing data sets

### Unit 4 Outcome 1

**Key Knowledge:**

- techniques for improving data quality by validating and verifying data, including:
  - existence checking
  - type checking
  - range checking
  - checking end-to-end data integrity from collection to visualisation
  - proofreading

**Key Skills:**

- select and apply data validation, verification and testing techniques

The study design also states that *"primary and secondary data is then collected to address the research question using appropriate methods and considering legal requirements."*

*Study design key knowledge and key skills are taken verbatim from the VCE Applied Computing Study Design 2025-2028.*
**© Victorian Curriculum and Assessment Authority. For current versions and related content visit [www.vcaa.vic.edu.au](https://www.vcaa.vic.edu.au)**

---

### Unit 3 Outcome 2 Note

The legal requirements for collecting data and APA referencing are explained in more detail on the [Legal and Ethical Considerations](/topics/legal-ethical.md) page. Querying large repositories with SQL is covered on the [Databases and SQL](/topics/databases.md) page.

---

## Primary and Secondary Data

In Data Analytics we separate the data we collect into two categories: primary data and secondary data. Whether a given data collection is primary or secondary depends on how the data was collected. Data that is collected **by the researcher(s) themselves** is primary data, while data that was **collected by someone else** is secondary data.

### Primary Data Collection Methods

Primary data collection methods are those methods that are used to collect data directly from the source. These methods are used when the data needed is not already available. The most common primary data collection methods are:

1. **Surveys**: Surveys are a popular method of primary data collection. Surveys can be conducted in person, over the phone, through the mail, or online. Surveys have the advantage of being able to collect data from a large number of people in a relatively short amount of time. 

2. **Interviews**: Interviews are another common method of primary data collection. Interviews can be conducted in person, over the phone, or through video conferencing. Interviews can be structured, semi-structured, or unstructured, depending on the research question.

3. **Observations**: Observations are a method of primary data collection that involves watching and recording behavior.

When collecting primary data from people, you must do so ethically and legally. See the [Legal and Ethical Considerations](/topics/legal-ethical.md) page for more information.

### Secondary Data

Secondary data is not necessarily any less valuable than primary data. In fact, secondary data often allows a researcher to make use of data that would be impossible to collect otherwise. The most common sources of secondary data are:

1. **Government Data**: Government data is a valuable source of secondary data. Government agencies collect a wide range of data on a variety of topics, and this data is often freely available to the public.

2. **Online Data Repositories**: There are many online data repositories that provide access to a wide range of data sets.

3. **Academic Journals**: Academic journals are another valuable source of secondary data. Many academic journals publish data sets along with their articles, and these data sets are often freely available to the public.

### Online Searches

Online searches are a common way of finding secondary data, but they need to be done carefully. A general web search returns pages of very mixed quality, so you need to search strategically and evaluate what you find.

Tips for effective online searches:

- **Use specific keywords** rather than full sentences (e.g. `Victoria youth unemployment 2024 dataset` rather than *"how many young people are unemployed?"*).
- **Use quotation marks** to search for an exact phrase (e.g. `"median house price"`).
- **Use Boolean-style operators**: `AND` (or a space) to require both terms, `OR` to allow either term, and `-` (minus) to exclude a term (e.g. `climate data -opinion`).
- **Limit to a site or domain** with `site:` (e.g. `site:abs.gov.au population` or `site:gov.au`).
- **Limit to a file type** with `filetype:` to find datasets directly (e.g. `filetype:csv rainfall Melbourne`).
- **Use advanced search tools** such as date filters to find timely data.

Once you have found a source, evaluate it before using it:

- **Who published it?** Government agencies, universities and recognised organisations are generally more reliable than blogs or social media.
- **When was it published or updated?** Out-of-date data may no longer be relevant (see *timeliness*).
- **How was the data collected?** Reputable sources explain their methods.
- **Is it the original source?** Where possible, go back to the organisation that collected the data rather than a news article that reports it.

Remember to record the details of every source you use so you can reference it using APA (see the [Legal and Ethical Considerations](/topics/legal-ethical.md) page).

### Examples of Secondary Data Sources

- [Australian Bureau of Statistics (ABS)](https://www.abs.gov.au/)
- [data.gov.au](https://data.gov.au/)
- [Gapminder](https://www.gapminder.org/data/)
- [Kaggle Datasets](https://www.kaggle.com/datasets)

## Quantitative and Qualitative Data

Data collected for a visualisation can be either **quantitative** or **qualitative**.

| | Quantitative data | Qualitative data |
| --- | --- | --- |
| **What it is** | Numerical data that can be counted or measured | Descriptive data about qualities, opinions or categories |
| **Examples** | Age, temperature, number of visitors, test scores, sales figures | Survey comments, interview responses, favourite sport, colour, reasons for a choice |
| **Typical sources** | Sensors, closed survey questions, rating scales, existing datasets | Open-ended survey questions, interviews, observation notes |
| **Suitability for visualisation** | Ready to calculate with (totals, averages, ranges) and graph directly | Needs to be organised or **coded** before it can be counted and graphed |

Quantitative data is usually easier to manipulate, because you can sort it, calculate statistics and plot it straight away. Qualitative data often gives richer insight into *why* something is happening, but it must be prepared before it can be used in most visualisations.

### Coding Qualitative Data

**Coding** is the process of grouping qualitative responses into categories (codes) so they can be counted and analysed like quantitative data.

The general process is:

1. **Read through the responses** to get a feel for the common ideas.
2. **Create a set of codes** (categories) that cover the main themes. Keep them clear and distinct.
3. **Assign a code to each response.** Some responses may fit more than one code.
4. **Count the frequency of each code** and use these counts in your visualisation.
5. **Review the codes** — if lots of responses end up in "Other", you may need to add or refine a code.

**Example:** A survey asks students *"Why do you catch the bus to school?"*

| Response | Code |
| --- | --- |
| "It's too far to walk" | Distance |
| "Mum and Dad work early" | No other transport |
| "My friends catch it too" | Social |
| "It's quicker than walking" | Distance |
| "We don't have a car" | No other transport |

The coded data can now be counted (Distance: 2, No other transport: 2, Social: 1) and displayed in a bar chart.

Qualitative data can also be coded numerically. For example, a rating scale from *Strongly disagree* to *Strongly agree* can be coded as 1 to 5 so that averages can be calculated.

### Identifying Trends, Relationships and Patterns

Once data is in a suitable form, it can be analysed to find:

- **Trends** — a general direction of change over time (e.g. house prices increasing each year).
- **Relationships** — a connection between two variables (e.g. students who sleep more tend to have higher test scores).
- **Patterns** — repeated or regular features in the data (e.g. visitor numbers peaking every school holiday).

These findings are what your visualisation should communicate to its audience.
