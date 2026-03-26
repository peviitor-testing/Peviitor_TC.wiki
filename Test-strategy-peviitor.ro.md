Test Strategy for PeViitor Search Engine

Project Name: Job Search Engine  
Prepared By: Dragoi Diana, Ivascu Teodor, Talmacel Ana-Maria, Ut Carmen  
Date: 19.03.2026


## 1. Introduction
This document outlines the testing strategy for a Job Search Platform that allows users to search for jobs using a search input and apply filters such as city, company, and work mode
(remote/on-site/hybrid).
This strategy defines the testing scope, approach, environments, and deliverables required to ensure the platform meets quality standards before release.
## 2. Scope
In Scope:
- Job search functionality
- Job listing results
- Filters (city, company, work mode)
- API endpoints for job search
- UI (layout, buttons, links, job card display) and responsive behavior
- Testing  types:
- Functional Testing
- Performance and usability
- Security Testing
- Compatibility Testing
- API testing 
- UI automation testing

Out of Scope:
- Admin functionalities (if not part of feature)
- External integrations (unless specified)
-  Third-Party Services
- Localization Testing
- Content Verification
- Payment systems

## 3. Objectives
- Verify that the home page functions correctly under different scenarios.
- Ensure accurate and relevant search results
- Ensure that clicking on a job listing correctly redirects the user to the original job posting page.
- Validate filtering logic and combinations
- Ensure that the application handles errors properly and provides clear messages when: no search results are found, invalid input is entered, external job links are unavailable.
- Ensure that the platform correctly integrates with external links (LinkedIn, GitHub, Discord etc.).
- Verify system performance (response time < 2 seconds)
- Ensure security of user inputs and API endpoints
- Validate UI against design specifications
- Ensure compatibility across browsers and devices

## 4. Test Approach
4.1 Functional Testing
- Search input: valid/invalid, empty, special characters
- Filters: 
   * City input with at least one character

   * Company input with at least three characters

   * Work mode: checkbox selection

   * Single/multi-select filters

   * Combined filters: correct results
- Interaction: search + filters
- Negative scenarios: no results, invalid combinations
- Verify that expired or invalid jobs are not displayed or are clearly remarked according to requirements.
- Other links functionality 
- Validate that interactive elements (search, filters, buttons, menus) remain usable on 
touch devices.

4.2 API Testing (Postman/Swagger)
- Validate search endpoint (/jobs?q=&city;=&company;=&mode;=)
- Verify status codes (200, 400, 500)
- Validate response structure (JSON schema)
- Edge cases: missing parameters, invalid inputs
- Verify correct error messages for invalid requests

4.3 Automation Testing (Playwright + JS)
- Automate critical flows: job search, applying filters, validating results
- Regression testing
- Cross-browser/devices execution
- Benefits: faster execution, repeatable tests, early detection of regressions

4.4 Performance Testing (< 2 sec)
- Search requests
- Filter combinations
- API response times
- Load testing (multiple users)
- Stress testing (high traffic scenarios)

4.5 Security Testing
- Cross-Site Scripting (XSS)
- Input validation
- API endpoint security

4.6 Usability Testing
- Ease of use for search and filters
- Clarity of UI elements
- User feedback: loading indicators, “no results” messages
- Overall user experience

4.7 Compatibility Testing
Browsers:
- Google Chrome (latest 2 versions)
- Mozilla Firefox (latest 2 versions)
- Microsoft Edge (latest 2 versions)
- Safari (latest 2 versions, where applicable)

Devices & Resolutions:
- Desktop: 1920 × 1080 (large), 1366 × 768 (medium)
- Mobile: 360 × 640 (small), 375 × 667 (medium), 414 × 896 (large)
- Tablet : small (768 × 1024) , medium (880x1120) , large (1024x1366)

Approach:
- Validate responsive layout
- Check search input, filters, and buttons
- Ensure no overlapping or broken UI elements
- Verify scrolling behavior
Tools:
- Browser DevTools (device emulation)
- Cross-browser testing tools (e.g., BrowserStack)

4.8 UI / GUI Testing (Figma)
- Validate UI against designs from Figma
- Layout, alignment, colors, fonts, spacing
- Responsive behavior
- Verify correct rendering and interaction on both portrait and landscape orientations 
where applicable.
- UI states (hover, focus, active)

4.9 Accessibility testing 
- Keyboard navigation
- Focus indicators on interactive elements
- Confirm that the interface is user-friendly, intuitive, and accessible for different user groups, 
including users with disabilities.

## 5. Test Environment
- QA / Staging environment
- Supported browsers and devices
- Test data setup (mock or real data)

## 6. Test levels 
- Unit Testing – performed by developers to validate individual components
- Integration Testing – validation of interaction between UI, API, and database(solr)
- System Testing – full end-to-end testing of the job search functionality

## 7. Test Data (Final)
Valid data:
- existing job titles (e.g., “QA”, “Java Developer”)
* city inputs with at least 1 character, 
* company names with at least 3 characters, 
* single or multiple filter selections (city, company, work mode)
- valid cities/companies/work modes in the search input


Invalid data:
- company inputs with fewer than 3 characters
* non-existing city, company, work mode in the search input
* invalid city inputs
- random strings (e.g., “xyz123”)
- special characters

Edge cases:
- very long input (>500 characters)
- empty search
- special characters and numbers
- case sensitivity (QA vs qa)
- all filters + search combinations
- zero results scenarios
- UI/UX edge cases (overlapping input, rapid typing)

No-result scenarios:
- valid input but no matching jobs

Additional notes:
- Include scenarios where users enter filter values directly in search input (e.g., “Cluj remote QA”)

## 8. Entry & Exit Criteria
Entry Criteria:
- Requirements defined
- Test environment ready
- API endpoints available

Exit Criteria:
- All critical test cases executed
- No high-severity defects open
- Performance criteria met (< 2 seconds)
- Automation tests successfully executed

## 9. Risks & Mitigation
Unavailability or poor quality of test data -->  Define data requirements early, automate data generation where possible, and maintain reusable anonymized datasets.
Changes to requirements during test execution --> Establish a clear change management process, impact analysis on existing test cases, and maintain prioritized regression suites.
Risk: Delays in test environment setup --> Plan and start environment setup early, and have backup environments ready.
UI inconsistencies -->  Figma comparison
Limited time for non-functional testing (performance, security, usability) -->  Plan non-functional tests in parallel with functional testing and prioritize critical  scenarios and entry points.
Slow API response --> Performance testing
Incorrect data --> API validation
Browser/device issues -->Cross-browser/device testing

## 10. Deliverables
- Test Plan
- Test cases
- API collections (Postman)
- Automation scripts and results (Playwright)
- Bug report

## 11. Defect Management
All discovered issues will be documented and tracked in a defect management system.
Each bug report will include:
- Title
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Screenshots or video evidence

## 12.Tools
**Test management&Documentation:**
Github 
GoogleSheets

**API Testing:**
Swagger - for API documentation and endpoint validation
Postman - for manual API testing and collections
Github Actions - worlkflows and deploy
Github Issues - bugs and data base

**Bug Tracking:**
Github Issues 
Sentry

**UI : **
Figma - for design 

**Performance Testing:**
Apache Jmeter

**Data base:**
Apache Solr

**CI/CD : **
Github Actions
Docker 

**Automation testing:**
Playwright - reporting , regression testing
Allure Reporting 
VS Code
Pycharm
Selenium 
Java 
Karate (Java) - Api
Robot framework 




 
## 13. Conclusion : 
This test strategy provides a structured and professional framework for validating the PeViitor job search engine home page and associated user journeys and aims to ensure that the job search engine meets all functional, performance, security, usability, and compatibility requirements. 
By following this strategy, we aim to deliver a reliable and user-friendly home page that provides an optimal experience for users.
