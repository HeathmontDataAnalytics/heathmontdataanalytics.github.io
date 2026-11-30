# Cybersecurity

## Overview

![Cybersecurity Image - Created by ChatGPT4o/Dall-E](/assets/images/cybersecurity.png)

Data security protects information from unauthorized access and breaches. This section covers encryption, data security best practices, and common cybersecurity threats.

## Related Slideshows

- [Characteristics of Data Integrity](https://mrmatho.github.io/da-slides/data-integrity)
- [Legal Constraints](https://mrmatho.github.io/da-slides/privacy-legislation)
- [Notifiable Data Breaches](https://mrmatho.github.io/da-slides/data-breach-notices)
- [Goals and Objectives of Medium and Large Organisations](https://mrmatho.github.io/da-slides/organisation-goals)
- [Disaster Recovery Plans](https://mrmatho.github.io/da-slides/disaster-recovery)
- [Emerging Trends in Cyber Security](https://mrmatho.github.io/da-slides/cybersecurity-trends)
- [Evaluating Security Strategies](https://mrmatho.github.io/da-slides/security-evaluation)
- [Ethics in Data Analytics](https://mrmatho.github.io/da-slides/data-ethics)
- [Encryption](https://mrmatho.github.io/da-slides/encryption)

## Security in the Study Design

### Unit 3 Outcome 2

**Key Knowledge:**

- procedures and techniques for managing data, including:
  - archiving
  - backups (full, incremental, differential)
  - disposal

### Unit 4 Outcome 1

**Key Knowledge:**

- techniques for implementing data security, including:
  - using security controls
  - developing an implementation plan
  - using a checklist to ensure controls are successfully implemented

**Key Skills:**

- implement procedures for securing data

### Unit 4 Outcome 2

**Key Knowledge:**

- emerging trends in cyber security, including:
  - the use of artificial intelligence to protect data
  - authentication procedures
  - threat detection and response
  - analytics of user behaviour
  - privacy protection
- goals and objectives of medium and large organisations
- the importance of data and information security to organisations, including:
  - safeguarding business operations
  - mitigating financial loss and reputational damage
  - compliance with legal obligations
- types of threats to the integrity and security of data and information used by organisations, including:
  - accidental
  - deliberate
  - events-based
- characteristics of data integrity, including:
  - accuracy
  - authenticity
  - correctness
  - reasonableness
  - relevance
  - timeliness
- consequences of diminished data integrity, including:
  - loss of reputation
  - poor decision-making
  - financial loss
  - legal issues
  - impacted operations
- criteria for evaluating the effectiveness of data and information security strategies, including:
  - confidentiality
  - integrity
  - availability
- key legislation that affects how organisations control the collection, communication and security of their data and information, including:
  - Health Records Act 2001 (HPP 1, 2, 4, 5)
  - Privacy Act 1988 (Cwlth) (APP 1, 3, 4, 5, 6, 7, 11)
  - Privacy and Data Protection Act 2014 (IPP 1, 2, 4, 5, 10)
- key legislation that instructs an organisation to notify impacted individuals and organisations in the event of an eligible data breach likely to result in serious harm, including:
  - Privacy Amendment (Notifiable Data Breaches) Act 2017 (Sections 26WE, 26WF, 26WH, 26WK, 26WL, 26WR)
- ethical issues arising from the implementation of data and information security practices, including:
  - data collection and use
  - identity theft
  - lack of transparency in the event of a cyber security incident
- applications of cryptographic techniques to protect data at rest and in transit, including:
  - use of ciphers
  - symmetric and asymmetric keys
  - use of hashing functions
- features of disaster recovery plans, including:
  - evacuation
  - backing up
  - restoration
  - communication
  - testing
- security controls for preventing and tracking unauthorised access to data and information and minimising data loss.

**Key Skills:**

- analyse a data breach and describe its impact on an organisation
- identify and evaluate the threats to the security of data and information
- examine and describe an organisation's current data and information security strategies
- propose and apply criteria to evaluate the effectiveness of current data and information security strategies
- identify and discuss possible legal and ethical consequences of ineffective data and information security strategies
- evaluate the disaster recovery plan for an organisation
- recommend and justify improvements to current data and information security strategies.

*Study design key knowledge and key skills are taken verbatim from the VCE Applied Computing Study Design 2025-2028.*
**© Victorian Curriculum and Assessment Authority. For current versions and related content visit [www.vcaa.vic.edu.au](https://www.vcaa.vic.edu.au)**

---

### Unit 4 Outcome 2 Note

The legislation and ethical issues in Unit 4 Outcome 2 are explained in more detail on the [Legal and Ethical Considerations](/topics/legal-ethical.md) page. The use of artificial intelligence to protect data is also covered on the [Machine Learning and AI](/topics/machine-learning.md) page.

---

## Evaluating Security Strategies: The CIA Criteria

The study design lists three criteria for evaluating how effective an organisation's data and information security strategies are. Together these are often called the **CIA triad**.

| Criterion | Question it asks | Examples of strategies that support it | Example of a failure |
| --- | --- | --- | --- |
| **Confidentiality** | Can only authorised people access the data? | Passwords and multi-factor authentication, role-based access control, encryption, physical locks on server rooms | A staff member emails a customer spreadsheet to the wrong person |
| **Integrity** | Is the data accurate, complete and protected from unauthorised change? | Validation checks, hashing to detect changes, audit logs, version control, limiting edit permissions | A hacker alters bank account numbers in a payroll file |
| **Availability** | Can authorised people access the data when they need it? | Regular backups, redundant servers, disaster recovery plans, protection against denial-of-service attacks, uninterruptible power supplies | Ransomware locks a hospital out of its patient records |

### Applying the Criteria

When evaluating a security strategy, take each criterion in turn and ask:

1. **Does the strategy improve confidentiality, integrity and/or availability?** Most strategies help with one criterion more than the others. For example, encryption mainly protects confidentiality, while backups mainly protect availability.
2. **How well does it do this?** Consider how easily the strategy could be bypassed, and whether it is actually being followed by staff.
3. **Does it weaken another criterion?** Security strategies often involve trade-offs. Very strict access controls improve confidentiality but can reduce availability if legitimate users can't get to the data they need.

A good evaluation uses specific evidence from the case study (e.g. *"Because backups are only taken monthly and stored in the same building, availability would be severely affected by a fire"*) rather than general statements.

When **proposing** criteria for the Unit 4 SAC, you can make the CIA criteria more specific to the organisation, for example: *"Only staff in the finance department can view employee salary data"* (confidentiality) or *"Customer records can be restored within 24 hours of a system failure"* (availability).

## Data Breach Case Studies

Analysing real data breaches is one of the best ways to prepare for the Unit 4 SAC, which asks you to *analyse a data breach and describe its impact on an organisation*.

### Analysing a Data Breach

When reading about a breach, try to answer these questions:

1. **What happened?** What data was accessed, how much, and when?
2. **What type of threat was it?** Accidental, deliberate or events-based? Internal or external?
3. **Which vulnerability was exploited?** What security control was missing or failed?
4. **Which of the CIA criteria were affected?** Confidentiality, integrity and/or availability?
5. **What was the impact?** Consider the consequences for the organisation (reputation, finances, legal issues, operations) and for the affected individuals (e.g. identity theft).
6. **What legal obligations applied?** Was it an eligible data breach under the Notifiable Data Breaches scheme? Which privacy principles may have been breached?
7. **How did the organisation respond?** Was it transparent and timely in notifying people?
8. **What should have been done differently?** Recommend and justify improvements.

### Medibank (2022)

In October 2022, criminals gained access to Medibank's systems using login credentials stolen from a third-party IT contractor. The attackers took personal and health claims data relating to around 9.7 million current and former customers. When Medibank refused to pay a ransom, the attackers published the data — including sensitive health information — on the dark web.

Points to consider:

- **Threat type:** deliberate, external attack (made possible by compromised credentials).
- **Vulnerability:** reports indicated that multi-factor authentication was not required on the access point the attackers used.
- **CIA:** a major failure of **confidentiality**.
- **Consequences:** severe reputational damage, significant remediation and legal costs, and civil penalty proceedings brought by the Australian Information Commissioner in the Federal Court in June 2024. The Commissioner alleges one contravention of the Privacy Act for each of the 9.7 million people affected, and alleges that Medibank failed to take reasonable steps to protect their personal information (APP 11). The case is still before the court, so check for updates.

Further reading:

- [Privacy watchdog sues Medibank over cyber hack - Sydney Morning Herald](https://www.smh.com.au/technology/privacy-watchdog-sues-medibank-over-cyber-hack-20240605-p5jjc6.html)
- [OAIC takes civil penalty action against Medibank - Office of the Australian Information Commissioner](https://www.oaic.gov.au/news/media-centre/oaic-takes-civil-penalty-action-against-medibank)
- See also the case studies on the [Legal and Ethical Considerations](/topics/legal-ethical.md) page.

### Optus (2022)

In September 2022, an attacker accessed the personal details of around 9.5 million current and former Optus customers (early reports said up to 9.8 million). The data included names, dates of birth, addresses and contact details. For about 2.1 million people it also included identity document numbers, such as driver's licence and passport numbers. The attacker got in through an internet-facing application programming interface (API) that did not require authentication.

Points to consider:

- **Threat type:** deliberate, external attack.
- **Vulnerability:** a publicly accessible system that should have been protected by access controls.
- **CIA:** a failure of **confidentiality**, with a high risk of identity theft for customers.
- **Consequences:** many customers needed to replace identity documents. Optus faced regulatory investigations, and both the Australian Communications and Media Authority (ACMA) and the Australian Information Commissioner took it to the Federal Court. In August 2025 the Commissioner filed civil penalty proceedings alleging that Optus failed to adequately protect the personal information of around 9.5 million Australians between October 2019 and September 2022. The case is still before the court, so check for updates.

Further reading:

- [Optus data breach - Queensland Government cyber security case study](https://www.qld.gov.au/community/your-home-community/cyber-security/cyber-security-for-queenslanders/case-studies/optus-data-breach)
- [Australian Information Commissioner takes civil penalty action against Optus - Office of the Australian Information Commissioner](https://www.oaic.gov.au/news/media-centre/australian-information-commissioner-takes-civil-penalty-action-against-optus)

## Key Concepts

- **Data Encryption**: Protecting data using encryption methods.
- **Access Management**: Role-based access control, two-factor authentication.
- **Cybersecurity Threats**: Phishing, malware, and ransomware.

## Learning Resources

- [Introduction to Encryption (Khan Academy: Cryptography)](https://www.khanacademy.org/computing/computer-science/cryptography)
- [Cybersecurity Basics](https://www.cisa.gov/cybersecurity)

## Example Exercises

### Example 1: Understanding Encryption

- Encrypt a message using a simple substitution cipher.

### Example 2: Identifying Phishing Attacks

- Analyze emails to identify potential phishing attempts.
