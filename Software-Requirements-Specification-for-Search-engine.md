## **1. Introduction**

****1.1 Purpose****
This document describes the functional and non-functional requirements for the peviitor.ro platform, a job search engine for jobs in Romania.

**1.2 General Description**
The platform aggregates job listings from multiple sources (company websites, ANOFM, etc.) and makes them available to users in a single place.

**Main purpose:**
- simplifying the job search process
- centralizing job offers
2. General System Description
2.1 System Type

Web application (frontend + backend + search engine)

2.2 Architecture

Frontend: ReactJS
Backend API: PHP
Search engine: Apache SOLR
Data ingestion: automated web scrapers

2.3 Target Users

Students

Graduates

Job seekers

Companies / HR departments

3. Functional Requirements
3.1 Job Search

The user can search for jobs by:

keywords

location

company

The system returns relevant results in real time.

3.2 Result Filtering

Filtering options include:

city

job type (remote, full-time, etc.)

company

3.3 Job View

Displays:

job title

company

location

link to apply

3.4 Automatic Aggregation

The system:

retrieves jobs from external sources (scraping/API)

updates data daily

3.5 Company API Integration

Companies can:

add jobs via API

modify / delete jobs

3.6 No User Authentication

There are no:

user accounts

login/register functionality

➡️ the platform does not collect personal data

4. Non-Functional Requirements
4.1 Performance

Fast search response (<2 seconds)

Scalability for thousands of jobs

4.2 Availability

System available 24/7

Automatic daily updates

4.3 Security

No personal data → reduced GDPR risk

API secured with token authentication

4.4 Scalability

Easy addition of new sources (scrapers)

Support for hundreds of companies

4.5 Usability

Simple and intuitive UI

No account required → instant access

5. Technical Requirements
5.1 Backend

Language: PHP
REST API
Integration with SOLR

5.2 Frontend

ReactJS
API consumption

5.3 Data Layer

Apache SOLR (indexing and search)

6. Main Use Cases

UC1 – Job Search
Actor: User

enters a keyword

sees the list of jobs

UC2 – Filtering
Actor: User

selects a city

sees filtered results

UC3 – Add Job
Actor: Company

sends a job through the API

job appears in the system

7. Limitations

Dependency on:

the structure of external websites (scrapers)

Possible errors if the source websites change.

8. Future Improvements

AI for automatic aggregation (planned)

Personalized recommendations

Job notifications

9. Conclusion

peviitor.ro is an open-source job search engine designed to centralize and simplify access to employment opportunities in Romania, using modern technologies and automation.