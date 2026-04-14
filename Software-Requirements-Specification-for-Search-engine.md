#  1. Introduction

## 1.1 Purpose
This document provides an overview of the entire Software Requirements Specification (SRS) for the Peviitor Open-Source Search Engine project. It details the purpose, scope, conventions, and intended audience to establish a shared mental model for developers, testers, and stakeholders contributing to the ecosystem.This document serves as the foundational blueprint for the ecosystem. It delineates the functional behaviors, external interfaces, and non-functional constraints required to build, maintain, and scale a massive, dynamic dataset of employment opportunities in Romania.

## 1.2 Product Scope
The Peviitor ecosystem is a distributed data aggregation and search platform designed to collect, index, and present job listings from corporate websites. The system avoids dependency on external corporate codebases by extracting data directly from target websites and indexing it into a centralized repository.

**The operational context of the software** is fundamentally divided into two primary processing loops:

-**The Background Ingestion Loop:** A network of over 100 specialized, automated web scrapers (**written in Python, C#, and JMeter**). These scrapers are triggered via** CI/CD pipelines (GitHub Actions)** to continuously extract, clean, structure, and push job data into the indexing engine via a secured API.

-**The Foreground Query Loop:** The frontend search interface communicates with a centralized search engine to retrieve job listings in real time. This loop handles high-volume search queries from job seekers, communicating with Solr through a PHP-based API wrapper to deliver matched employment opportunities with low latency.
**Key technologies include:**
- Apache Solr (indexing and search)
- PHP API wrapper
- Cloudflare CDN
- Web frontend (HTML, CSS, JavaScript)

## 1.3 Definitions, Acronyms, and Abbreviations

- **BFF API (Application Programming Interface):** In the context of Peviitor, this refers to the custom PHP-based wrapper that serves as the bridge between the Apache Solr index, the scrapers (for ingestion), and the frontend UI (for queries)
- **Apache Solr:** The core enterprise-search platform handling the indexing, storage, and retrieval of all job documents. It was defined based on peviitor_core project: job model and company model, maps to job core and company core. 
- **CDN (Content Delivery Network):** Infrastructure provided by Cloudflare used to securely and rapidly deliver the frontend UI assets over HTTPS. 
- **CI/CD (Continuous Integration / Continuous Deployment):** Represented primarily by GitHub Actions, which utilizes custom YML files on free Linux machines to automate the execution of web scrapers
- **Scraper :** A technology-agnostic script designed to navigate a specific corporate career website, extract job listing data, format it, and push it to the Peviitor API
- **AI Scraper** technology-agnostic prompt automated in Github Actions powered by Opencode and Big Pickle.This became universal scraper for any company, available at : [peviitor_opencode_AI_scrapers](https://github.com/peviitor-ro/peviitor_opencode_AI_scrapers)
- **UI:** User Interface; specifically, the web-based search engine interface built with JavaScript, HTML5, and CSS3
- **Mobile Android App** : a native React application for Android that runs on mobile device. 
- **Apache Solr server** is powered by raspberry pi 5 and PHP server and Apache Web Server is powered by raspberry pi 4. On raspberry pi 4 we have Nginx Proxy Manager which delivers SSL / secured connection / secured outside connection for both : https://solr.peviitor.ro and https://api.peviitor.ro . SSL are provided by Let's encrypt.
- **Joblio.ro** - a subproject that validates scraper output and help peviitor.ro to get latest open positions using web scrapers. 
- **Validator** : available at Admin.peviitor.ro based on your e-mail previously approved by the team. This validates the jobs from Joblio.
- **Automatic jobs importer**: runs automatically in Github Actions available at https://github.com/sebiboga/peviitor-joblio-scraper.

## 1.4 General Description
The platform aggregates job listings from multiple sources (company websites, ANOFM, Olx, Bestjobs, Edujobs) and makes them available to users in a single place.

**Main purpose:**
- simplifying the job search process
- centralizing job offers
- Enable job search by keywords and location
- Provide an overview of the total number of available jobs in Romania, updated daily
- completely free for candidates and companies
- no GDPR included

## 1.5 Intended Audience

This document targets the following stakeholders:

-Scraper Developers -Responsible for implementing and maintaining job extraction scripts.

-Frontend Developers - Responsible for building and maintaining the job search interface.

-QA and Performance Engineers - Responsible for testing, validation, and load testing.

System Architects / DevOps - Responsible for infrastructure, deployment pipelines, and system scalability.

<html>
<body>
1.4 General Description
The platform aggregates job listings from multiple sources (company websites, ANOFM, Olx, Bestjobs, Edujobs) and makes them available to users in a single place.

Main purpose:

simplifying the job search process
centralizing job offers
Enable job search by keywords and location
Provide an overview of the total number of available jobs in Romania, updated daily
completely free for candidates and companies
no GDPR included
1.5 Intended Audience
This document targets the following stakeholders:

-Scraper Developers -Responsible for implementing and maintaining job extraction scripts.

-Frontend Developers - Responsible for building and maintaining the job search interface.

-QA and Performance Engineers - Responsible for testing, validation, and load testing.

System Architects / DevOps - Responsible for infrastructure, deployment pipelines, and system scalability.

# 2. Overall Description
## 2.1 Product Perspective
The system is a web-based distributed search platform composed of several integrated components:

- Frontend web interface
- Backend API
- Search engine
- Data scraping system
- Content Delivery Network (CDN)
- The system aggregates job listings from multiple sources such as:

- corporate career pages
- ANOFM
- OLX
- BestJobs
- EduJobs
## 2.2 System Architecture
**Logical Architecture**
The system architecture consists of four major layers:

**1. Extraction Layer**
Automated scrapers responsible for retrieving job data.

Technologies used:

-Python
-JMeter
-C#
-Scrapers are triggered through GitHub Actions CI/CD workflows.

**2. Gateway and Processing Layer (Central API)**
A PHP-based REST API responsible for:

-validating incoming data
-cleansing job data
-managing job documents
-providing query endpoints for the frontend
-The API acts as a middleware between scrapers, Apache Solr, and the frontend UI.

**Supported API operations:**

Method | Description -- | -- GET | Retrieve job listings POST | Insert new job data PUT | Update job documents DELETE | Remove outdated job entries
All modification requests require API key authentication.

**3. Storage and Retrieval Layer**
The Apache Solr search engine maintains the production index of job listings.

**Responsibilities include:**

indexing job documents
handling search queries
ranking results
managing incremental updates
**4. Presentation Layer**
The Peviitor web interface allows users to search for job listings.

**Technologies:**

ReactJS
HTML5
CSS3
JavaScript
The frontend is delivered through Cloudflare CDN and secured with HTTPS.

## 2.3 Communication Interfaces
HTTPS/TLS
All communications between:

user browsers
scrapers
backend API
must use HTTPS encryption.

CDN Distribution
The frontend must be distributed through Cloudflare CDN for:

global performance
caching
DDoS protection
Data Format
All communication between system components must use:

JSON (JavaScript Object Notation).

## 2.4. System Workflows
**A. Search Flow**

-User inputs query
-Frontend sends request
-Backend queries search engine
-Results displayed
**B. Data Ingestion Flow**

-Scraper extracts jobs
-Data sent to backend
-Data indexed
-Jobs become searchable
## 2.5 Stakeholders
The system stakeholders include:

-Job seekers (end users)
-Platform administrators
-Volunteer developers
-Partner companies
## 2.6 Target Users
Primary user groups include:

-Students
-Graduates
-Job seekers in Romania


# 3. Functional Requirements
 
## 3.0 Product Functions

The system performs the following core operations:

- Users can search using keywords
- Filter by location, company, and optionally job type
- Display job listing
- Redirect users to original job posting
- API key management for developers
- Automated job data extraction
- Data cleansing and standardization
- Job document indexing

## 3.1 . Home page
- The system must display a main headline (e.g., “Locul de muncă visat la un click distanță” / “Your dream job at one click away”) on the landing page.
- The system must display the total number of available jobs in Romania (e.g., “Over 12840 jobs in Romania updated daily”)
- The system must update this number daily based on backend data
- The system must display a functional search field with a placeholder " Cauta un loc de munca" where the end-users can type the job name and a place holder "Adauga o locatie" where useers can click on it and select from a dropdown list a UAT
- The system must display a functional search button which redirects on the page with the jobs
- The system must display a footer with the links : "Alătură-te cauzei noastre](https://oportunitatisicariere.ro/#schedule), [Cum poți ajuta](https://oportunitatisicariere.ro/index.html#how-contribute), [Despre noi](https://oportunitatisicariere.ro/#team), [Misiune](https://oportunitatisicariere.ro/index.html#our-mission), [Condiții de utilizare](https://peviitor.ro/#/conditii-de-utilizare), [Politica de confidențialitate](https://peviitor.ro/#/politica-de-confidentialitate), some social media links (linkedin, discord, github, jitzi, dev) and the text © 2026 - Toate drepturile rezervate [ASOCIAȚIA OPORTUNITĂȚI ȘI CARIERE](https://www.oportunitatisicariere.ro/)

## 3.2 Logo
The system must display a functional logo which on click redirects to the homepage


## 3.3 Job Search

- The system must provide a primary search input field for “Search for a job” (keywords, job title, skill (ex:Excel), location, company, workmode)
- Users can search using keywords
- The system must provide a “Search” action button that triggers the query using the entered fields
- After submitting the search form, the system must display a list of relevant job results
- The X from the search field must work properly and delete the search items

## 3.4 Filtering

Filtering options include:
- Filter by location
- Filter by company
- Filter by job type (remote, full-time, etc.)
- Optional filter by workmode

## 3.5 Jobs results display

Job results shall display:
- Job title
- Company name
- Job location
- job tags
- link to apply

Clicking the company name may redirect to the company page.

## 3.6 Footer

The system shall display a footer including:

**Community links:**

- LinkedIn
- Discord
- GitHub
- Jitsi
- Dev.to

**Organizational links:**

- Join our cause
- How you can help
- About us
- Mission

**Legal links:**

- Terms of use
- Privacy policy

**Footer information must include:**

© Current Year – All rights reserved
ASOCIAȚIA OPORTUNITĂȚI ȘI CARIERE

## 3.7 Automatic Aggregation

The system: 
- Retrieves jobs from external sources (scraping/API)
- Updates data daily

## 3.8  API Integration

- Create, update, delete job listings
- Secure access via API key

## 3.9 Data Collection

- automated scraping of job listings
- data normalization and validation
- there are no: user accounts and  login/register functionality : ➡️ the platform does not collect personal data


# 4. Non-Functional Requirements 

## 4.0  UX and accessibility

- Provide ARIA labels for accessibility
- Allow users to perform a job search with minimal interaction
- Follow the design defined in the Figma document


## 4.1 Performance

- Fast search response (<2 seconds)


## 4.2 Availability
The platform must:
- Be available 24/7
- Support daily automated updates
- Provide a fallback page during outages

## 4.3 Security

- Avoid storing personal data → reduced GDPR risk
- Secure the API : API authentication via API keys
- Enforce HTTPS communication


## 4.4 Scalability

- Easy addition of new sources (scrapers)
- Indexing job listings from hundreds of companies
- Support increasing data and traffic

## 4.5 Usability

- Simple and intuitive UI
- Allow access without user accounts
- Allow instant job search access

## 4.6 Compatibility
- Responsive design
- Works on modern browsers
- Work on different OS
- Works on different devices (desktop, laptop, tablet, phone)


# 5. System Features
## 5.1 Job Search
**Description**

Allows users to search for job listings using keywords.

**Actors**

User

**Preconditions**
- System is online
- Job index is available

**Main Flow**
- User enters a keyword
- Request is sent to backend
- Backend queries search engine
- Results are displayed

**Postconditions**

Relevant jobs are shown.

**Functional Requirements**

FR-1: The system shall allow text-based search queries.
FR-2: The system shall return relevant results.
FR-3: The system may support partial matching.

## 5.2 Filtering
**Description**

Allows users to refine search results.

**Actors**

User

**Main Flow**
- User selects filters
- System applies filters
- Results update dynamically

**- Functional Requirements**

FR-4: Filter by location
FR-5: Filter by company
FR-6: Filter by job type (optional)

## 5.3 Job Listing
**Description**

Displays job results.

**Actors**

User

**Functional Requirements**

FR-7: Display job title, company, location, and application link
FR-8: Support pagination or infinite scroll

## 5.4 Job Redirect
**Description**

Redirects users to original job postings.

**Functional Requirements**

FR-9: Redirect to original URL
FR-10: Ensure fast and secure redirection

## 5.5 Data Aggregation
**Description**

Automatically collects job listings.

**Actors**

Scraper
Backend

**Functional Requirements**

FR-11: Automatic job collection
FR-12: Duplicate detection
FR-13: Data validation

## 5.6 API Integration
**Description**

Allows companies to manage job listings.

**Functional Requirements**

FR-14: Create jobs
FR-15: Update jobs
FR-16: Delete jobs
FR-17: API key authentication

## 5.7 Data Indexing
**Description**

Indexes job listings for fast search.

**Functional Requirements**

FR-18: Index job listings
FR-19: Incremental updates
FR-20: Periodic refresh

## 5.8 Error Handling
**Functional Requirements**

FR-21: User-friendly error messages
FR-22: Fallback page on downtime
FR-23: Error logging

## 5.9 Performance Optimization
**Functional Requirements**

FR-24: Response time under 2 seconds
FR-25: Caching frequently used queries
FR-26: CDN usage


# 6. Acceptance criteria:
- All test cases executed
- >96% pass rate
- No critical defects


# 7. Limitations

**Dependency on:**

- The structure of external websites (scrapers)
- Possible errors if the source websites change

## **8. Future Improvements**

AI for automatic aggregation (planned)
Job notifications

## **9. Conclusion**

peviitor.ro is an open-source job search engine designed to centralize and simplify access to employment opportunities in Romania, using modern technologies and automation.