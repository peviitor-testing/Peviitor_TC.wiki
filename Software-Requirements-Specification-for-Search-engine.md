## # ## **1. Introduction**

_****1.1 Purpose****_
This document describes the functional and non-functional requirements for the peviitor.ro platform, a job search engine for jobs in Romania.

_**1.2 General Description**_
The platform aggregates job listings from multiple sources (company websites, ANOFM, etc.) and makes them available to users in a single place.

**Main purpose:**
- simplifying the job search process
- centralizing job offers
- Enable job search by keywords and location.
- Provide an overview of the total number of available jobs in Romania, updated daily.

## **2. General System Description**

**2.0 2. Stakeholders**

- Candidate / end user searching for a job.

- Administrator / technical team of peviitor.ro (content and infrastructure management).

_**2.1 System Type**_

Web application (frontend + backend + search engine)

_**2.2 Architecture**_

Frontend: ReactJS
Backend API: PHP
Search engine: Apache SOLR
Data ingestion: automated web scrapers

_**_2.3 Target Users_**_

Students

Graduates

Job seekers

Companies / HR departments

## **3. Functional Requirements**

**3.0 . Home page**
- The system must display a main headline (e.g., “Locul de muncă visat la un click distanță” / “Your dream job at one click away”) on the landing page.

- The system must display the total number of available jobs in Romania (e.g., “Over 12840 jobs in Romania updated daily”).

- The system must update this number daily based on backend data.



_**____3.1 Job Search____**_

1. The system must provide a primary search input field for “Search for a job” (keywords, job title, skills, etc.).
2. The user can search for jobs by: keywords, location, company)
3.The system must provide a “Search” action button that triggers the query using the entered fields.
4. After submitting the search form, the system must display a list of relevant job results 

_**_3.2 Result Filtering_**_

1. Filtering options include:
city
job type (remote, full-time, etc.)
company

**_**3.3 JOBS DISPLAY **_**

Displays: job title, company, location, link to apply

_**3.4 Automatic Aggregation**_

The system: retrieves jobs from external sources (scraping/API), , updates data daily

_**3.5 Company API Integration**_

Companies can:

add jobs via API

modify / delete jobs

_**3.6 No User Authentication**_

There are no:

user accounts

login/register functionality : ➡️ the platform does not collect personal data

**FOOTER ** : 

**3.6 Community and external resources**
The system must display icon links to:

The organization’s LinkedIn page.

The Discord server.

The GitHub repository.

The Jitsi room used by the community.

The Dev.to page listing articles tagged with “peviitor”.

**3.7 Get involved and organization**
1. The system must display a “Get involved!” section, with at least the following links:

- “Join our cause” (link to oportunitatisicariere.ro/#schedule).

- “How you can help” (link to oportunitatisicariere.ro/#how-contribute).

2. The system must display an “Organization” section, with links to:

- “About us”.

- “Mission”.

**3.8  Legal information**
- The system must provide a link to “Terms of use”.
- The system must provide a link to the “Privacy policy”.

**3.9 Other info:**
The current year (e.g., 2026).
The text “All rights reserved” (equivalent of “Toate drepturile rezervate”).
The organization name “ASOCIAȚIA OPORTUNITĂȚI ȘI CARIERE” as a link to its website.


## **4. Non-Functional Requirements** 
**4.0  UX and accessibility**

Search input fields must have appropriate aria-labels (e.g., “Caută un loc de muncă”, “Adaugă o locație”) for screen readers.
The interface must be optimized for quick action, allowing users to initiate their first job search with minimal steps (“job at one click away” concept).
There is a Figma document for the UX/UI of the search engine.

_**4.1 Performance**_

Fast search response (<2 seconds)

Scalability for thousands of jobs

_**4.2 Availability**_

System available 24/7

Automatic daily updates

_**4.3 Security**_

No personal data → reduced GDPR risk

API secured with token authentication

_**4.4 Scalability**_

Easy addition of new sources (scrapers)

Support for hundreds of companies

_**4.5 Usability**_

Simple and intuitive UI

No account required → instant access

## **5. Technical Requirements**

_**5.1 Backend**_

Language: PHP
REST API
Integration with SOLR

_**5.2 Frontend**_

ReactJS
API consumption

_**5.3 Data Layer**_

Apache SOLR (indexing and search)

## **6. Main Use Cases**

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

## **7. Limitations**

Dependency on:

the structure of external websites (scrapers)

Possible errors if the source websites change.


## **8. Future Improvements**

AI for automatic aggregation (planned)
Job notifications

## **9. Conclusion**

peviitor.ro is an open-source job search engine designed to centralize and simplify access to employment opportunities in Romania, using modern technologies and automation.