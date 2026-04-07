 ## **1. Introduction**

_****1.1 Purpose****_
This document provides an overview of the entire Software Requirements Specification (SRS) for the Peviitor Open-Source Search Engine project. It details the purpose, scope, conventions, and intended audience to establish a shared mental model for developers, testers, and stakeholders contributing to the ecosystem.This document serves as the foundational blueprint for the ecosystem. It delineates the functional behaviors, external interfaces, and non-functional constraints required to build, maintain, and scale a massive, dynamic dataset of employment opportunities in Romania.

**1.2 Product Scope**
The Peviitor ecosystem is a distributed data aggregation and search platform designed to collect, index, and present job listings from corporate websites. The system avoids dependency on external corporate codebases by extracting data directly from target websites and indexing it into a centralized repository.

**The operational context of the software** is fundamentally divided into two primary processing loops:

-**The Background Ingestion Loop:** A network of over 100 specialized, automated web scrapers (**written in Python, C#, and JMeter**). These scrapers are triggered via** CI/CD pipelines (GitHub Actions)** to continuously extract, clean, structure, and push job data into the indexing engine via a secured API.

-**The Foreground Query Loop:** The frontend search interface communicates with a centralized search engine to retrieve job listings in real time. This loop handles high-volume search queries from job seekers, communicating with Solr through a PHP-based API wrapper to deliver matched employment opportunities with low latency.
**Key technologies include:**
- Apache Solr (indexing and search)
- PHP API wrapper
- Cloudflare CDN
- Web frontend (HTML, CSS, JavaScript)

**1.3 Definitions, Acronyms, and Abbreviations**:

- **API (Application Programming Interface):** In the context of Peviitor, this refers to the custom PHP-based wrapper that serves as the bridge between the Apache Solr index, the scrapers (for ingestion), and the frontend UI (for queries).
- **Apache Solr:** The core enterprise-search platform handling the indexing, storage, and retrieval of all job documents.
- **CDN (Content Delivery Network):** Infrastructure provided by Cloudflare used to securely and rapidly deliver the frontend UI assets over HTTPS.
- **CI/CD (Continuous Integration / Continuous Deployment):** Represented primarily by GitHub Actions, which utilizes custom YML files on free Linux machines to automate the execution of web scrapers.
- **JMeter (Apache JMeter):** An open-source application repurposed within the Peviitor ecosystem to both write/execute automated web scrapers and conduct performance/load testing on the system's infrastructure.
- **Scraper :** A technology-agnostic script designed to navigate a specific corporate career website, extract job listing data, format it, and push it to the Peviitor API.
- **UI:** User Interface; specifically, the web-based search engine interface built with JavaScript, HTML5, and CSS3.

_**1.4 General Description**_
The platform aggregates job listings from multiple sources (company websites, ANOFM, Olx, Bestjobs, Edujobs) and makes them available to users in a single place.

**Main purpose:**
- simplifying the job search process
- centralizing job offers
- Enable job search by keywords and location
- Provide an overview of the total number of available jobs in Romania, updated daily
- completely free for candidates and companies
- no GDPR included

**1.5 1.4 Intended Audience**

This document targets the following stakeholders:

-Scraper Developers -Responsible for implementing and maintaining job extraction scripts.

-Frontend Developers - Responsible for building and maintaining the job search interface.

-QA and Performance Engineers - Responsible for testing, validation, and load testing.

System Architects / DevOps - Responsible for infrastructure, deployment pipelines, and system scalability.

## **2. General System Description**


_**2.0 System Type**_

Web application (frontend + backend + search engine)
The system consists of multiple integrated components : 
- Frontend (web interface)
- Backand API
- Search engine (e.g. Apache Solr)
- Data scrapers
- CDN (e.g Cloudfare)
2.1 Product Perspective

The system is a web-based distributed search platform composed of several integrated components:

Frontend web interface
Backend API
Search engine
Data scraping system
Content Delivery Network (CDN)

The system aggregates job listings from multiple sources such as:

corporate career pages
ANOFM
OLX
BestJobs
EduJobs

_**2.2 Architecture**_


**System workflow** 
Search flow: User inputs query --> Frontend --> Backend --> Search engine --> Results displayed
Data ingestion flow :  Scraper extracts data --> Backend --> Indexed --> Jobs searchable

**Technologies:**
- Frontend : HTML, CSS, React JS
- Backend : PHP
- Search Engine : Apache Solr
- Scraping : Python/Java/JS
- CI/CD Github Actions
- Sentry

**Logical architecture:**
The system architecture includes four major layers:

**Extraction Layer** – automated scrapers extracting job data (JMeter, Python, C#) triggered by GitHub Actions. 

**The Gateway & Processing Layer (Central API):** – PHP API gateway validating and cleaning  hosted on a dedicated Application Web Server. It receives structured data from the scrapers, cleanses it, updates the index, and serves formatted results to the frontend.
<html>
<body>
<!--StartFragment--><p style="color: rgb(29, 29, 29); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The API acts as a middleware between scrapers, frontend UI, and Apache Solr.</p><p style="color: rgb(29, 29, 29); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Supported operations:</p><div class="yiv8591464225ydpc5da545eTyagGW_tableContainer" style="line-height: 1.5; color: rgb(29, 29, 29); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="yiv8591464225ydpc5da545egroup yiv8591464225ydpc5da545eTyagGW_tableWrapper yiv8591464225ydpc5da545eflex yiv8591464225ydpc5da545eflex-col-reverse yiv8591464225ydpc5da545ew-fit" style="line-height: 1.5;">
Methods : 

- GET - Retrieve job listings
- POST -  Insert new job data
- PUT -  Update job documents
- DELETE -  Remove outdated jobs

</div></div><p style="color: rgb(29, 29, 29); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">All modification requests require a<span> </span><strong>valid API key</strong>.</p><!--EndFragment-->
</body>
</html>

**The Storage & Retrieval Layer (Apache Solr):** – The core enterprise search engine maintaining the production index of all job listings.


**The Presentation Layer (UI):** web interface for job seekers (peviitor.ro), constructed using JavaScript, ReactJS, HTML5, and CSS3. It is served over HTTP/1.1 (secured by HTTPS) and distributed globally via the Cloudflare CDN.

**Communication/Network Interfaces**
To ensure data integrity, low latency, and high availability, the following communication standards must be maintained:
HTTPS/TLS: All communications between the user's browser, the scrapers, and the central API must be encrypted using HTTPS to prevent man-in-the-middle attacks and ensure data integrity.
Content Delivery Network (CDN): The frontend search engine (peviitor.ro) must utilize the Cloudflare CDN infrastructure. This ensures global load balancing, rapid asset delivery, and protection against Distributed Denial of Service (DDoS) attacks.
Data Format: All payloads transferred between the scrapers, the API, and the frontend UI must strictly adhere to the JSON (JavaScript Object Notation) format.


_**_2.3 Target Users_**_

Students

Graduates

Job seekers


## **3. Functional Requirements**
 
**Product Functions**

The system performs the following core operations:

- Users can search using keywords
- Filter by location, company, and optionally job type
- Display job listing
- Redirect users to original job posting
- API key management for developers
- Automated job data extraction
- Data cleansing and standardization
- Job document indexing

**3.0 . Home page**
- The system must display a main headline (e.g., “Locul de muncă visat la un click distanță” / “Your dream job at one click away”) on the landing page.

- The system must display the total number of available jobs in Romania (e.g., “Over 12840 jobs in Romania updated daily”).

- The system must update this number daily based on backend data.
- The system must display a functional search field with a placeholder " Cauta un loc de munca" where the end-users can type the job name and a place holder "Adauga o locatie" where useers can click on it and select from a dropdown list a UAT.
- The system must display a functional search button which redirects on the page with the jobs. 
- The system must display a footer with the links : "Alătură-te cauzei noastre](https://oportunitatisicariere.ro/#schedule), [Cum poți ajuta](https://oportunitatisicariere.ro/index.html#how-contribute), [Despre noi](https://oportunitatisicariere.ro/#team), [Misiune](https://oportunitatisicariere.ro/index.html#our-mission), [Condiții de utilizare](https://peviitor.ro/#/conditii-de-utilizare), [Politica de confidențialitate](https://peviitor.ro/#/politica-de-confidentialitate), some social media links (linkedin, discord, github, jitzi, dev) and the text © 2026 - Toate drepturile rezervate

[ASOCIAȚIA OPORTUNITĂȚI ȘI CARIERE](https://www.oportunitatisicariere.ro/)

_**____3.0 Logo ____**_
The system must display a functional logo which on click redirects to the homepage.



_**____3.1 Job Search____**_

1. The system must provide a primary search input field for “Search for a job” (keywords, job title, skill (ex:Excel), location, company, workmode).
2.The system must provide a “Search” action button that triggers the query using the entered fields.
3. After submitting the search form, the system must display a list of relevant job results 
4. The X from the search field must work properly and delete the search items. 

_**_3.2 Result Filtering_**_

1. Filtering options include:
city
job type (remote, full-time, etc.)
company
workmode

**_**3.3 JOBS DISPLAY **_**

Displays: job title, company, location, link to apply, job tags
When the user click on the company name, it redirects to 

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

**3.7 Community and external resources**
The system must display icon links to:

The organization’s LinkedIn page.

The Discord server.

The GitHub repository.

The Jitsi room used by the community.

The Dev.to page listing articles tagged with “peviitor”.

**3.8 Get involved and organization**
1. The system must display a “Get involved!” section, with at least the following links:

- “Join our cause” (link to oportunitatisicariere.ro/#schedule).

- “How you can help” (link to oportunitatisicariere.ro/#how-contribute).

2. The system must display an “Organization” section, with links to:

- “About us”.

- “Mission”.

**3.9  Legal information**
- The system must provide a link to “Terms of use”.
- The system must provide a link to the “Privacy policy”.

** Other info:**
The current year (e.g., 2026).
The text “All rights reserved” (equivalent of “Toate drepturile rezervate”).
The organization name “ASOCIAȚIA OPORTUNITĂȚI ȘI CARIERE” as a link to its website.


## **4. Non-Functional Requirements**  

**4.0  UX and accessibility**

- Search input fields must have appropriate aria-labels (e.g., “Caută un loc de muncă”, “Adaugă o locație”) for screen readers.
- The interface must be optimized for quick action, allowing users to initiate their first job search with minimal steps (“job at one click away” concept).
- Responsive design
- There is a Figma document for the UX/UI of the search engine.


_**4.1 Performance**_

- Fast search response (<2 seconds)


_**4.2 Availability**_

- System available 24/7

- Automatic daily updates
- Fallback page 

_**4.3 Security**_

- No personal data → reduced GDPR risk

- API secured with token authentication

_**4.4 Scalability**_

- Easy addition of new sources (scrapers)

- Support for hundreds of companies

- support increasing data and traffic

_**4.5 Usability**_

- Simple and intuitive UI

- No account required → instant access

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

## **6. 0. System Features
6.1 Job Search
Description
Allows users to search for job listings using keywords.

Actors
User
Preconditions
System is online
Job index is available
Main Flow
User enters a keyword
Request is sent to backend
Backend queries search engine
Results are displayed
Postconditions
Relevant jobs are shown
Functional Requirements
FR-1: The system shall allow text-based search queries
FR-2: The system shall return relevant results
FR-3: The system may support partial matching
6.2 Filtering
Description
Allows users to refine search results.

Actors
User
Main Flow
User selects filters
System applies filters
Results update dynamically
Functional Requirements
FR-4: Filter by location
FR-5: Filter by company
FR-6: Filter by job type (optional)
6.3 Job Listing
Description
Displays job results.

Actors
User
Functional Requirements
FR-7: Display job title, company, location, link
FR-8: Support pagination or infinite scroll
6.4 Job Redirect
Description
Redirects users to original job postings.

Main Flow
User clicks job
System redirects externally
Functional Requirements
FR-9: Redirect to original URL
FR-10: Ensure fast and secure redirection
6.5 Data Aggregation
Description
Automatically collects job listings.

Actors
Scraper
Backend
Main Flow
Scraper extracts data
Data is normalized
Data is sent to backend
Data is indexed
Functional Requirements
FR-11: Automatic job collection
FR-12: Duplicate detection
FR-13: Data validation
6.6 API Integration
Description
Allows companies to manage job listings.

Actors
Companies
Backend API
Main Flow
API request sent
Request validated
Data stored/updated
Functional Requirements
FR-14: Create jobs
FR-15: Update jobs
FR-16: Delete jobs
FR-17: API key authentication
6.7 Data Indexing
Description
Indexes job listings for fast search.

Actors
Backend
Search engine
Functional Requirements
FR-18: Index job listings
FR-19: Incremental updates
FR-20: Periodic refresh
6.8 Error Handling
Description
Handles errors and failures.

Functional Requirements
FR-21: User-friendly error messages
FR-22: Fallback page on downtime
FR-23: Error logging
6.9 Performance Optimization
Description
Improves system efficiency.

Functional Requirements
FR-24: Response time under 2 seconds
FR-25: Caching frequently used queries
FR-26: CDN usage **
- visitors (job seekers)
- administrators 
- developers (volunteers)



## **7. Acceptance criteria: **
- All test cases executed
- >96% pass rate
- No critical defects


## **8. Limitations**

Dependency on:

the structure of external websites (scrapers)

Possible errors if the source websites change.

## **9. Future Improvements**

AI for automatic aggregation (planned)
Job notifications

## **10. Conclusion**

peviitor.ro is an open-source job search engine designed to centralize and simplify access to employment opportunities in Romania, using modern technologies and automation.