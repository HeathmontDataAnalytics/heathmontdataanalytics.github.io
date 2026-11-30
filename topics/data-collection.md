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
- [Characteristics of Data Integrity](https://mrmatho.github.io/da-slides/data-integrity)
- [Validating Database and Spreadsheets](https://mrmatho.github.io/da-slides/data-validation)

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

### Unit 4 Outcome 1 Note

Existence, type and range checking are explained with SQL examples on the [Databases and SQL](/topics/databases.md) page. This page covers the other two Unit 4 Outcome 1 points: checking end-to-end data integrity and proofreading (see [Validating and Verifying Collected Data](#validating-and-verifying-collected-data) below).

---

## Learning Resources

- [ABS: Questionnaire design](https://www.abs.gov.au/websitedbs/d3310114.nsf/home/basic+survey+design+-+questionnaire+design)
- [Google Forms](https://forms.google.com/) and [Microsoft Forms](https://forms.office.com/) for building online surveys
- [OAIC: De-identification and the Privacy Act](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/handling-personal-information/de-identification-and-the-privacy-act)
- [Google Search operators (Google Search Help)](https://support.google.com/websearch/answer/2466433)
- [ACSC: Set and perform regular backups](https://www.cyber.gov.au/learn-basics/explore-basics/set-and-perform-regular-backups)

## Primary and Secondary Data

In Data Analytics we separate the data we collect into two categories: primary data and secondary data. Whether a given data collection is primary or secondary depends on how the data was collected. Data that is collected **by the researcher(s) themselves** is primary data, while data that was **collected by someone else** is secondary data.

The same data can be primary for one person and secondary for another. The temperature readings collected by the Bureau of Meteorology are primary data to the Bureau, but secondary data to a student who downloads them for their SAT.

For the SAT you need to collect **both** primary and secondary data to address your research question. Choose the method that will give you the data you actually need. Start from your research question, decide what data would answer it, then decide how to get that data.

## Primary Data Collection Methods

Primary data collection methods are those methods that are used to collect data directly from the source. These methods are used when the data needed is not already available, or when you need data about a specific group (such as students at your school) that nobody else has collected. The study design lists three methods: **surveys**, **interviews** and **observations**.

When collecting primary data from people, you must do so ethically and legally. This includes giving participants a participant information statement, getting consent, and de-identifying personal data. See the [Legal and Ethical Considerations](/topics/legal-ethical.md) page for more information.

### Surveys

A survey (or questionnaire) asks a group of people the same set of questions. Surveys can be conducted in person, over the phone, on paper or online (e.g. Google Forms or Microsoft Forms). Online surveys are the most common method for student projects because the responses are already in a digital format that can be exported to a spreadsheet.

Surveys can use different types of questions:

| Question type | Example | Type of data produced |
| --- | --- | --- |
| Multiple choice | *Which year level are you in? (10 / 11 / 12)* | Qualitative (categorical) |
| Rating / Likert scale | *How much do you agree: "I get enough sleep on school nights" (1 = Strongly disagree to 5 = Strongly agree)* | Quantitative (ordinal) |
| Numeric | *How many hours of sleep did you get last night?* | Quantitative |
| Open-ended | *What is the main thing that stops you getting enough sleep?* | Qualitative (needs coding) |

Tips for good survey design:

- Keep it short. Long surveys get fewer responses and less careful answers.
- Use closed questions (multiple choice, rating scales, numbers) where possible. They are much easier to analyse.
- Avoid leading questions (*"Don't you agree that homework is too long?"*) and double-barrelled questions (*"Is the canteen cheap and healthy?"*).
- Use validation in the form (e.g. a number between 0 and 24 for hours of sleep) to improve data quality at the point of collection.
- Test the survey on a few people before sending it out.

| Advantages | Disadvantages |
| --- | --- |
| Can collect data from a large number of people quickly and cheaply | Response rates can be low |
| Closed questions produce data that is easy to analyse and visualise | Little opportunity to ask follow-up questions or clarify meaning |
| Can be anonymous, which may lead to more honest answers | Respondents may misunderstand questions or answer carelessly |
| Every respondent gets the same questions, so responses are easy to compare | Self-selection: the people who choose to respond may not represent the whole group |
| Online surveys export directly to a spreadsheet | Poorly worded questions can bias the results |

### Interviews

An interview is a conversation where the researcher asks questions of one person (or a small group) and records the answers. Interviews can be conducted in person, over the phone, or through video conferencing. They are best when you need detailed, in-depth information about **why** people think or behave the way they do.

Interviews can be:

- **Structured**: the same questions, in the same order, for every interviewee. Easy to compare, but less flexible.
- **Semi-structured**: a set of prepared questions, with room for follow-up questions. This is the most common type for research projects.
- **Unstructured**: an open conversation around a topic. Very flexible, but hard to analyse and compare.

Interviews are useful for talking to an expert (e.g. a school sport coordinator or a local business owner) to understand a topic before designing a survey, or to explain patterns you found in other data.

| Advantages | Disadvantages |
| --- | --- |
| Rich, detailed responses that explain the reasons behind behaviour | Time consuming to conduct, transcribe and analyse |
| Follow-up questions can clarify answers or explore unexpected ideas | Only practical for a small number of participants |
| Interviewer can check the participant understood the question | Responses are mostly qualitative and need coding before they can be visualised |
| Good for accessing expert knowledge | Interviewer bias: the way questions are asked can influence answers |
| | Participants are not anonymous to the interviewer, so may be less honest |

### Observations

An observation involves watching and recording behaviour or events as they happen, rather than asking people about them. The researcher records what they see, often using a tally sheet, checklist or timed log. For example, a student might count how many students use each bin (general waste, recycling, compost) at lunchtime, or record how long the queue at the canteen is every five minutes.

Observations can be:

- **Structured**: the researcher decides in advance exactly what to count or record (e.g. a tally of cars, bikes and pedestrians entering the school gate between 8:15 and 8:45 am).
- **Unstructured**: the researcher writes notes about everything they notice. This produces qualitative data.
- **Participant** or **non-participant**: whether the observer joins in the activity or watches from outside.

Observation also includes data recorded by a device rather than a person. **Sensors** (e.g. a temperature probe, a noise meter app, a step counter, or a micro:bit counting people through a door) and simple **experiments** (where you change one thing and measure the result) both collect primary data by observing what actually happens. These can produce large amounts of accurate quantitative data, but you must check that the device is calibrated and working.

| Advantages | Disadvantages |
| --- | --- |
| Records what people actually do, not what they say they do | Only records *what* happens, not *why* |
| Does not rely on people agreeing to answer questions | Can be time consuming, and the event might not happen while you are watching |
| Structured observations produce quantitative data that is easy to analyse | People may change their behaviour if they know they are being watched |
| Sensors can collect large amounts of accurate data over long periods | Observer may miss events or record them inconsistently |
| | Ethical and legal issues if people can be identified (e.g. photos or video) |

### Choosing a Primary Data Collection Method

| If you need... | Consider... |
| --- | --- |
| Numeric data from many people (e.g. hours of sleep across the school) | A survey with closed questions |
| Reasons, opinions or expert knowledge from a few people | A semi-structured interview |
| Data about actual behaviour (e.g. how many people use the recycling bins) | A structured observation or sensor |
| Data about a physical environment (e.g. noise or temperature in classrooms) | Sensors or an experiment |

Many projects combine methods, e.g. an interview with an expert to help design a survey, followed by a survey of a large group.

## Secondary Data Collection Methods

Secondary data is not necessarily any less valuable than primary data. In fact, secondary data often allows a researcher to make use of data that would be impossible to collect otherwise, such as census data for the entire country, or decades of weather records. The study design lists two methods for collecting secondary data: **querying of data stored in large repositories** and **online searches**.

### Querying Large Repositories

A large repository is a big collection of stored data, often in a database, that can be searched and filtered. Rather than downloading everything, you select only the rows and columns you need. Many repositories have their own query tools (e.g. the ABS Data Explorer lets you choose the variables, regions and years before downloading), or you can download a dataset and query it yourself using SQL. Using SQL to retrieve, filter, sort and link data is covered on the [Databases and SQL](/topics/databases.md) page.

Common sources of large repositories include:

1. **Government data**: Government agencies collect a wide range of data on a variety of topics, and this data is often freely available to the public.
2. **Online data repositories**: Sites that host datasets from many contributors, often in CSV, JSON or Excel formats.
3. **Academic journals and research organisations**: Many publish the datasets used in their research.

### Online Searches

An online search uses a search engine (or a site's own search) to find data and information on the web. Online searches are useful for finding datasets you didn't know existed, background information that helps you interpret your data, and statistics reported in articles and reports.

To search effectively:

- Use specific keywords, e.g. `teenage sleep hours Australia statistics` rather than `how much do kids sleep`.
- Use search operators to narrow results:
  - `"exact phrase"`: only results containing that exact phrase, e.g. `"screen time" adolescents`
  - `site:`: only results from one site or domain, e.g. `obesity site:abs.gov.au` or `rainfall site:gov.au`
  - `filetype:`: only a certain type of file, e.g. `school enrolments filetype:csv`
  - `-word`: exclude a word, e.g. `jaguar speed -car`
  - `OR`: either term, e.g. `sleep (teenagers OR adolescents)`
- Use the search tools to limit results to recent dates when timeliness matters.

Information found through an online search must be **critically evaluated** before you use it. Ask:

- **Authority**: Who published this? Is it a government agency, university or reputable organisation, or an anonymous blog?
- **Accuracy**: Is the data supported by evidence? Can you confirm it in another source?
- **Currency**: When was it published or last updated? Is it recent enough for your question?
- **Purpose**: Why was it published? Is it trying to sell something or persuade you?
- **Relevance**: Does it actually help answer your research question?
- **Method**: How was the data collected? Reputable sources explain their methods.
- **Original source**: Is this where the data came from? Where possible, go back to the organisation that collected the data rather than a news article that reports it.

Whenever you use secondary data, you must reference it using APA. See the [Legal and Ethical Considerations](/topics/legal-ethical.md) page.

### Examples of Secondary Data Sources

- [Australian Bureau of Statistics (ABS)](https://www.abs.gov.au/)
- [data.gov.au](https://data.gov.au/)
- [DataVic](https://www.data.vic.gov.au/)
- [Bureau of Meteorology Climate Data Online](http://www.bom.gov.au/climate/data/)
- [Australian Institute of Health and Welfare (AIHW)](https://www.aihw.gov.au/)
- [Gapminder](https://www.gapminder.org/data/)
- [Our World in Data](https://ourworldindata.org/)
- [Kaggle Datasets](https://www.kaggle.com/datasets)

### Comparing Primary and Secondary Data

| | Primary data | Secondary data |
| --- | --- | --- |
| Who collected it | You (the researcher) | Someone else |
| Relevance | Designed specifically for your research question | May not match your question exactly; may need filtering or cleansing |
| Cost and time | Usually slower and more effort to collect | Usually quick and free to download |
| Size | Usually small (e.g. 50 survey responses) | Can be very large (e.g. millions of rows) |
| Control over quality | You control how it is collected | You rely on the collector's methods; you must check authenticity |
| Legal and ethical requirements | You must get consent and protect participants' privacy | You must reference the source and follow its licence terms |

## Quantitative and Qualitative Data

The data you collect will be either quantitative or qualitative, and this affects how easily it can be manipulated and visualised.

**Quantitative data** is numeric data that can be counted or measured, such as hours of sleep, temperature, test scores or population. Quantitative data can be used directly in calculations (average, median, standard deviation, correlation) and plotted on charts. Most secondary data from large repositories is quantitative.

**Qualitative data** describes qualities or categories and is usually made up of words, such as favourite subject, reasons for being late, or an interview transcript. Qualitative data can be:

- **Categorical**: a fixed set of options, e.g. year level, suburb, or *Yes/No*. These are easy to count and graph (e.g. a bar chart of the number of students in each year level).
- **Open-ended text**: free responses, e.g. *"Why do you use your phone before bed?"*. These cannot be graphed until they are **coded**.

### Suitability for Data Visualisations

| | Quantitative | Qualitative |
| --- | --- | --- |
| Can be used in calculations | Yes | Only after coding (counts and percentages) |
| Good for showing trends, relationships and patterns | Yes: line graphs, scatter plots, histograms | Patterns in categories: bar charts, pie charts |
| Explains *why* something happens | Rarely | Yes, useful for quotes and context in an infographic |
| Effort to prepare | Usually low (may need cleansing) | Higher, open responses must be read and coded |

A good SAT project often uses quantitative data to show **what** is happening and qualitative data to help explain **why**.

### Coding Qualitative Data

Coding is the process of reading through qualitative responses and assigning each one to a category (a **code**) so that the responses can be counted and visualised.

The process is:

1. Read through all (or a sample) of the responses to get a sense of the common ideas.
2. Create a list of codes (categories) that cover the main ideas. Include an *Other* code for responses that don't fit.
3. Go through each response and assign it a code. Some responses may need more than one code.
4. Count how many responses were assigned each code. The counts can now be visualised.
5. Review the codes. If lots of responses end up in *Other*, you may need to add or refine a code.
6. Record your codes and what each means (a coding key) so that the coding is consistent and can be checked by someone else.

**Example:** A survey asked *"What is the main reason you stay up late on school nights?"*

| Response | Code |
| --- | --- |
| "Finishing my homework" | Homework |
| "Scrolling TikTok lol" | Phone / social media |
| "I have a part-time job and get home at 10" | Work |
| "Gaming with friends" | Gaming |
| "Too much homework and then I watch YouTube" | Homework, Phone / social media |
| "I just can't fall asleep" | Other |

The coded data can now be summarised (e.g. Homework: 2, Phone / social media: 2, Work: 1, Gaming: 1, Other: 1) and shown as a bar chart. In a spreadsheet, you might add a *Code* column next to the responses and use `COUNTIF` to total each code.

Coding can also turn categories into numbers, e.g. *Strongly disagree* = 1 through to *Strongly agree* = 5, so that an average can be calculated.

### Identifying Trends, Relationships and Patterns

Once data is in a suitable form, it can be analysed to find:

- **Trends**: a general direction of change over time (e.g. house prices increasing each year).
- **Relationships**: a connection between two variables (e.g. students who sleep more tend to have higher test scores).
- **Patterns**: repeated or regular features in the data (e.g. visitor numbers peaking every school holiday).

These findings are what your visualisation should communicate to its audience.

## Characteristics of Data Integrity

**Data integrity** describes how reliable and trustworthy data is. The study design defines data integrity as *"the overall accuracy, authenticity, correctness, reasonableness, relevance and timeliness of data. Data with high integrity is more reliable and trustworthy, while data without integrity should not be used in calculations or be trusted to make decisions."*

You need to be able to describe each characteristic, and to explain how the data you have collected meets (or doesn't meet) each one.

| Characteristic | What it means | Example of a problem |
| --- | --- | --- |
| **Accuracy** | The data is free from errors and matches the real-world values it represents. | A survey respondent types their age as 61 instead of 16. |
| **Authenticity** | The data comes from a genuine, trustworthy source and is what it claims to be. | A "study" quoted on a social media post that can't be traced back to an original source. |
| **Correctness** | The data is complete and in the correct format, with values in the correct fields. | Dates entered as a mix of `DD/MM/YYYY` and `MM/DD/YYYY`, or a surname typed into the postcode column. |
| **Reasonableness** | The data is sensible and within the range of values that are possible or expected. | A student reports sleeping 30 hours a night, or a temperature of 85°C in Melbourne. |
| **Relevance** | The data is useful for answering the research question. | Collecting students' favourite colours when the research question is about sleep and academic results. |
| **Timeliness** | The data is up to date and available when it is needed. | Using 2006 census data to describe current internet use in Australian homes. |

### Improving Data Integrity

Data integrity can be improved at every stage:

- **When collecting**: use well-designed survey questions with validation (e.g. drop-down lists and number ranges), and choose authentic, recent secondary sources.
- **When storing**: use appropriate data types and field sizes in a database so that incorrect data is rejected.
- **When manipulating**: validate and cleanse the data (remove duplicates, fix formats, investigate outliers). See [Spreadsheets and Data Cleansing](/topics/spreadsheets.md).
- **When visualising**: verify that the visualisation matches the source data (see below).

## Validating and Verifying Collected Data

**Validation** checks data for reasonableness and completeness, either as it is entered or after it is stored. The three validation techniques in the study design are **existence checking**, **type checking** and **range checking**. These are explained with examples on the [Databases and SQL](/topics/databases.md) page.

**Verification** checks data for accuracy and consistency **after** it has been collected or entered, and throughout manipulation and analysis. The study design describes verification as including *"proofreading, confirming the data against other sources and checking that the data visualised is consistent with the data acquired/collected."*

Validation can tell you that a value is *possible* (e.g. an age of 17 is a whole number in the range 12 to 19). Only verification can tell you that it is *right* (the student is actually 16).

### Proofreading

Proofreading is a manual verification technique where a person carefully reads data and compares it to the original source to find errors. Examples include:

- comparing a sample of rows in your spreadsheet to the original paper survey forms or the downloaded CSV file
- checking interview transcripts against the recording
- reading the titles, labels, legends and annotations on your visualisation for spelling errors and incorrect values
- having someone else (a "second pair of eyes") check your data and visualisations

For large datasets you can't proofread every value, so proofread a **sample** of rows (e.g. the first 10, last 10 and 10 random rows), plus any values that look unusual.

### Checking End-to-End Data Integrity

End-to-end data integrity checking makes sure data has not been changed, lost or corrupted at any point from when it was **collected** to when it appears in a **visualisation**. Errors can creep in at each step: when data is entered, exported, imported into a database, queried, copied into a spreadsheet, transformed by formulas, or summarised in a chart.

Techniques for checking end-to-end integrity include:

| Stage | Check |
| --- | --- |
| Collection to storage | Does the number of records match? (e.g. 87 survey responses in Google Forms → 87 rows in the spreadsheet) |
| Import into database or spreadsheet | Were any rows dropped, or values converted to the wrong type (e.g. postcodes losing leading zeros, dates becoming text)? |
| Querying and filtering | Does the query return the expected number of rows? Spot check a few values against the source. |
| Calculations | Recalculate a total or average a different way (e.g. a calculator or a different function) and compare. |
| Visualisation | Do the values shown in the chart match the values in the data? Does the total in the infographic match the total in the spreadsheet? |

Documenting these checks (e.g. in a testing table or your project log) provides evidence that your findings are based on data with high integrity.

## Managing Data

Once you have collected data you need to manage it so it is not lost, can be found again, and is disposed of properly when it is no longer needed. The study design lists three procedures: **archiving**, **backups** and **disposal**.

### Archiving

Archiving is *"the process of moving data from a system that no longer needs to be accessed regularly to a less frequently accessed storage area for future use or to meet compliance requirements"* (VCAA). Archived data is kept for the long term, but is removed from the main system so it doesn't take up space or slow the system down.

Archiving is **not** the same as backing up:

| Backup | Archive |
| --- | --- |
| A **copy** of current data | The **original** data, moved out of the working system |
| Used to recover from data loss | Used for long-term storage, reference or legal compliance |
| Updated regularly | Rarely changed once stored |

Examples:

- A school archives the records of students who left more than a year ago.
- At the end of your SAT, you archive your raw survey data, database and spreadsheets to a separate folder or drive so they can be referred to if a question arises later.
- Organisations often must keep records for a set time by law (e.g. tax records for five years), so they archive them.

When archiving, label files clearly (with dates and descriptions), store them in a format that will still be readable in the future (e.g. CSV rather than a proprietary format), and keep them secure.

### Backups

A backup is a copy of data stored separately from the original, so it can be **restored** if the original is lost, deleted, corrupted or encrypted by ransomware. Backups can be run manually or scheduled to run automatically, and can be stored on a separate local drive, an external storage device, or in the cloud.

There are three types of backup in the study design:

| Type | What is copied | Advantages | Disadvantages |
| --- | --- | --- | --- |
| **Full** | All of the data, every time | Simplest and fastest to restore (only one backup needed) | Slowest to run and uses the most storage |
| **Incremental** | Only the data that has changed since the **last backup of any type** | Fastest to run and uses the least storage | Slowest to restore: needs the last full backup **plus every** incremental backup since |
| **Differential** | All the data that has changed since the **last full backup** | Faster to restore than incremental: needs only the last full backup **plus the latest** differential | Each differential gets larger every day until the next full backup |

**Example:** A full backup runs every Sunday. The data is lost on Thursday morning.

- With **incremental** backups on Mon, Tue and Wed, restoring needs: Sunday full + Monday + Tuesday + Wednesday incrementals (4 backups, in order).
- With **differential** backups on Mon, Tue and Wed, restoring needs: Sunday full + Wednesday differential (2 backups).

Good backup practice:

- Follow the **3-2-1 rule**: keep **3** copies of your data, on **2** different types of storage, with **1** copy offsite (e.g. in the cloud).
- Schedule backups automatically so that they are not forgotten.
- **Test** that backups can actually be restored.
- Protect backups with the same security (e.g. encryption, access controls) as the original data.

For your SAT, this might mean keeping your files in OneDrive or Google Drive (which keeps version history), plus a copy on a USB drive that you update at the end of each lesson.

### Disposal

Disposal is the secure, permanent removal of data that is no longer needed. Personal data in particular should not be kept longer than necessary. The privacy laws require organisations to destroy or de-identify personal information once it is no longer needed (see APP 11 and IPP 4 on the [Legal and Ethical Considerations](/topics/legal-ethical.md) page).

Simply deleting a file is **not** secure disposal: the data can often be recovered. Secure disposal methods include:

- **Secure deletion software**, which overwrites the data multiple times so it can't be recovered.
- **Degaussing**, which uses a strong magnetic field to erase magnetic hard drives.
- **Physical destruction**, such as shredding paper forms, or shredding, crushing or drilling hard drives and USB drives.
- **Deleting from all locations**, including backups, cloud storage, email attachments and the recycle bin.

For your SAT, once your project has been assessed and the data is no longer needed, you should securely delete any identifiable primary data (e.g. names or email addresses in survey responses), and shred any paper consent forms or surveys according to what you told participants in your participant information statement.

## Topic Questions

### Question 1

Explain the difference between primary and secondary data. Give an example of each that could be used to investigate the research question *"How does the amount of sleep Year 11 students get relate to their reported stress levels?"*

### Question 2

Priya wants to find out why students at her school are not using the new bike racks. Which primary data collection method (survey, interview or observation) would be most suitable? Justify your answer, including one disadvantage of the method you chose.

### Question 3

Describe one advantage and one disadvantage of using an online survey compared with interviews to collect data from students.

### Question 4

Write a search query using at least two search operators that would help find a downloadable CSV file of Victorian rainfall data from a government website. Explain what each operator does.

### Question 5

A survey asked *"What do you usually eat for breakfast?"* as an open-ended question. Describe the process Tom should follow to code the responses so that the results can be shown in a bar chart.

### Question 6

For each of the following, identify which characteristic of data integrity is most affected and explain why:

1. A student uses a 2009 report to describe current smartphone ownership among teenagers.
2. A dataset downloaded from an anonymous forum claims to show crime rates for each Melbourne suburb.
3. A survey response records a student's height as 1.65 cm.
4. A spreadsheet of survey results has the "Year level" and "Age" values swapped for several rows.

### Question 7

Explain the difference between validation and verification. Give an example of an error that validation would not detect but verification would.

### Question 8

Alana imported 152 survey responses into a database, queried them, then copied the results into a spreadsheet to create a chart. Describe **three** checks she could carry out to verify end-to-end data integrity.

### Question 9

A business makes a full backup every Saturday and an incremental backup every other day. Their server fails on Wednesday afternoon. List the backups needed to restore their data, and explain why a differential backup strategy would make restoring faster.

### Question 10

Explain the difference between archiving and backing up data. Give an example of when an organisation would archive data.

### Question 11

At the end of her SAT, Mai deletes the spreadsheet containing participants' names and email addresses from her laptop. Explain why this may not be a secure method of disposal, and describe what else she should do.
