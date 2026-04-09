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
<!--StartFragment--><h1 data-section-id="869wdv" data-start="3385" data-end="3409">2. Overall Description</h1>
<h2 data-section-id="171amzz" data-start="3411" data-end="3437">2.1 Product Perspective</h2>
<p data-start="3439" data-end="3539">The system is a <strong data-start="3455" data-end="3496">web-based distributed search platform</strong> composed of several integrated components:</p>
<ul data-start="3541" data-end="3651">
<li data-section-id="ftll8z" data-start="3541" data-end="3565">
Frontend web interface
</li>
<li data-section-id="14xjaqc" data-start="3566" data-end="3579">
Backend API
</li>
<li data-section-id="1fihxc8" data-start="3580" data-end="3595">
Search engine
</li>
<li data-section-id="tiq1m6" data-start="3596" data-end="3618">
Data scraping system
</li>
<li data-section-id="136dg7f" data-start="3619" data-end="3651">
Content Delivery Network (CDN)
</li>
</ul>
<p data-start="3653" data-end="3718">The system aggregates job listings from multiple sources such as:</p>
<ul data-start="3720" data-end="3779">
<li data-section-id="8iog6h" data-start="3720" data-end="3744">
corporate career pages
</li>
<li data-section-id="16y140z" data-start="3745" data-end="3752">
ANOFM
</li>
<li data-section-id="1o4aer" data-start="3753" data-end="3758">
OLX
</li>
<li data-section-id="1gvtkbg" data-start="3759" data-end="3769">
BestJobs
</li>
<li data-section-id="1rw2pxk" data-start="3770" data-end="3779">
EduJobs
</li>
</ul>
<hr data-start="3781" data-end="3784">

<h2 data-section-id="1gvorne" data-start="4011" data-end="4037">2.3 System Architecture</h2>
<h3 data-section-id="3x607k" data-start="4039" data-end="4063">Logical Architecture</h3>
<p data-start="4065" data-end="4119">The system architecture consists of four major layers:</p>
<h4 data-start="4121" data-end="4145">1. Extraction Layer</h4>
<p data-start="4146" data-end="4201">Automated scrapers responsible for retrieving job data.</p>
<p data-start="4203" data-end="4221">Technologies used:</p>
<ul data-start="4223" data-end="4245">
<li data-section-id="2q6buk" data-start="4223" data-end="4231">
Python
</li>
<li data-section-id="1rb6bft" data-start="4232" data-end="4240">
JMeter
</li>
<li data-section-id="yhmtt4" data-start="4241" data-end="4245">
C#
</li>
</ul>
<p data-start="4247" data-end="4313">Scrapers are triggered through <strong data-start="4278" data-end="4312">GitHub Actions CI/CD workflows</strong>.</p>
<hr data-start="4315" data-end="4318">
<h4 data-start="4320" data-end="4370">2. Gateway and Processing Layer (Central API)</h4>
<p data-start="4372" data-end="4413">A <strong data-start="4374" data-end="4396">PHP-based REST API</strong> responsible for:</p>
<ul data-start="4415" data-end="4532">
<li data-section-id="y4g0pp" data-start="4415" data-end="4441">
validating incoming data
</li>
<li data-section-id="1xlejc9" data-start="4442" data-end="4462">
cleansing job data
</li>
<li data-section-id="1pnqjef" data-start="4463" data-end="4487">
managing job documents
</li>
<li data-section-id="h7y92g" data-start="4488" data-end="4532">
providing query endpoints for the frontend
</li>
</ul>
<p data-start="4534" data-end="4618">The API acts as a <strong data-start="4552" data-end="4617">middleware between scrapers, Apache Solr, and the frontend UI</strong>.</p>
<p data-start="4620" data-end="4645">Supported API operations:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Method | Description
-- | --
GET | Retrieve job listings
POST | Insert new job data
PUT | Update job documents
DELETE | Remove outdated job entries

</div></div>
<p data-start="4831" data-end="4892">All modification requests require <strong data-start="4865" data-end="4891">API key authentication</strong>.</p>
<hr data-start="4894" data-end="4897">
<h4 data-start="4899" data-end="4934">3. Storage and Retrieval Layer</h4>
<p data-start="4936" data-end="5017">The <strong data-start="4940" data-end="4969">Apache Solr search engine</strong> maintains the production index of job listings.</p>
<p data-start="5019" data-end="5044">Responsibilities include:</p>
<ul data-start="5046" data-end="5145">
<li data-section-id="ly3ci5" data-start="5046" data-end="5070">
indexing job documents
</li>
<li data-section-id="ggxef9" data-start="5071" data-end="5096">
handling search queries
</li>
<li data-section-id="ofsi4k" data-start="5097" data-end="5114">
ranking results
</li>
<li data-section-id="1cm886a" data-start="5115" data-end="5145">
managing incremental updates
</li>
</ul>
<hr data-start="5147" data-end="5150">
<h4 data-start="5152" data-end="5178">4. Presentation Layer</h4>
<p data-start="5180" data-end="5251">The <strong data-start="5184" data-end="5210">Peviitor web interface</strong> allows users to search for job listings.</p>
<p data-start="5253" data-end="5266">Technologies:</p>
<ul data-start="5268" data-end="5305">
<li data-section-id="ka8c4w" data-start="5268" data-end="5277">
ReactJS
</li>
<li data-section-id="16pevk0" data-start="5278" data-end="5285">
HTML5
</li>
<li data-section-id="1j40wpk" data-start="5286" data-end="5292">
CSS3
</li>
<li data-section-id="1oinkpn" data-start="5293" data-end="5305">
JavaScript
</li>
</ul>
<p data-start="5307" data-end="5383">The frontend is delivered through <strong data-start="5341" data-end="5359">Cloudflare CDN</strong> and secured with HTTPS.</p>
<hr data-start="5385" data-end="5388">
<h2 data-section-id="1amwvtn" data-start="5390" data-end="5421">2.4 Communication Interfaces</h2>
<h3 data-section-id="1e5w6a1" data-start="5423" data-end="5436">HTTPS/TLS</h3>
<p data-start="5437" data-end="5464">All communications between:</p>
<ul data-start="5466" data-end="5506">
<li data-section-id="su257q" data-start="5466" data-end="5481">
user browsers
</li>
<li data-section-id="1af5s2n" data-start="5482" data-end="5492">
scrapers
</li>
<li data-section-id="cu4fqs" data-start="5493" data-end="5506">
backend API
</li>
</ul>
<p data-start="5508" data-end="5538">must use <strong data-start="5517" data-end="5537">HTTPS encryption</strong>.</p>
<h3 data-section-id="1dlnnqt" data-start="5540" data-end="5560">CDN Distribution</h3>
<p data-start="5561" data-end="5625">The frontend must be distributed through <strong data-start="5602" data-end="5620">Cloudflare CDN</strong> for:</p>
<ul data-start="5627" data-end="5675">
<li data-section-id="1k37pa3" data-start="5627" data-end="5647">
global performance
</li>
<li data-section-id="88g201" data-start="5648" data-end="5657">
caching
</li>
<li data-section-id="568ojb" data-start="5658" data-end="5675">
DDoS protection
</li>
</ul>
<h3 data-section-id="1qvh385" data-start="5677" data-end="5692">Data Format</h3>
<p data-start="5693" data-end="5746">All communication between system components must use:</p>
<p data-start="5748" data-end="5786"><strong data-start="5748" data-end="5785">JSON (JavaScript Object Notation)</strong>.</p>
<hr data-start="5788" data-end="5791">

## 2.5. System Workflows
**A. Search Flow**
- User inputs query
- Frontend sends request
- Backend queries search engine
- Results displayed

**B. Data Ingestion Flow**
- Scraper extracts jobs
- Data sent to backend
- Data indexed
- Jobs become searchable

<h2 data-section-id="t2jt2n" data-start="5793" data-end="5812">2.6 Stakeholders</h2>
<p data-start="5814" data-end="5846">The system stakeholders include:</p>
<ul data-start="5848" data-end="5942">
<li data-section-id="1oyacf3" data-start="5848" data-end="5873">
Job seekers (end users)
</li>
<li data-section-id="1303grj" data-start="5874" data-end="5899">
Platform administrators
</li>
<li data-section-id="mv81np" data-start="5900" data-end="5922">
Volunteer developers
</li>
<li data-section-id="pcuzmv" data-start="5923" data-end="5942">
Partner companies
</li>
</ul>
<hr data-start="5944" data-end="5947">
<h2 data-section-id="qjkh30" data-start="5949" data-end="5968">2.6 Target Users</h2>
<p data-start="5970" data-end="5998">Primary user groups include:</p>
<ul data-start="6000" data-end="6047">
<li data-section-id="1bd52uq" data-start="6000" data-end="6010">
Students
</li>
<li data-section-id="nlp73i" data-start="6011" data-end="6022">
Graduates
</li>
<li data-section-id="ubw3kz" data-start="6023" data-end="6047">
Job seekers in Romania
</li>
</ul>
<!--EndFragment-->
</body>
</html>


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