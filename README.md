# Artur Mikłasewicz – Test Automation Architect | Senior SDET | QA Lead

Jelenia Góra, Poland · Remote only, B2B contract
[LinkedIn](https://www.linkedin.com/in/amiklasewicz/) · Articles on dev.to: [7 sins of modern QA](https://dev.to/amiklasewicz/7-sins-of-modern-qa-3a0k), [The end is near](https://dev.to/amiklasewicz/the-end-is-near-the-end-of-the-failed-project-again-2p5b), [Dear recruiter, dear candidate](https://dev.to/amiklasewicz/dear-recruiter-dear-candidate-4ldc)

This page is the full version of my CV, with more detail about each role and project.

## Table of Contents
- [About Me](#about-me)
- [Skills](#skills)
- [Professional Experience](#professional-experience)
  - [Velliv](#velliv)
  - [Mostly.ai](#mostlyai)
  - [Jeppesen (a Boeing Company)](#jeppesen-a-boeing-company)
  - [Pegasystems](#pegasystems)
  - [Intive](#intive)
  - [3Shape](#3shape)
    - [Software Test Leader](#role-software-test-leader)
    - [Software Test Engineer](#role-software-test-engineer)
  - [Softbay](#softbay)
    - [Hospital Registration System](#project-hospital-registration-system)
    - [Medical Employee Management Portal (e-zdrowie)](#project-medical-employee-management-portal-e-zdrowie)
    - [Hospital Information System (HIS) Adjustment](#project-hospital-information-system-his-adjustment)
    - [Cloud Storage System for Medical Documentation](#project-cloud-storage-system-for-medical-documentation)
- [Project: Shootio](#project-shootio)
- [Education and Certificates](#education-and-certificates)
- [Languages](#languages)

---

## About Me
I am a test automation architect and Quality Assurance (QA) lead with over 12 years in test automation, automation architecture and team leadership, including over 5 years leading QA teams, two of them as QA Lead and Head of QA at Mostly.ai.

I take work from start to finish. I have designed and built test automation frameworks from scratch at several companies, for web, desktop, mobile and API applications in C#, TypeScript and Python, rolled them out and led the teams that developed them further at Mostly.ai and Pegasystems; they stayed in use for years. My work has helped teams reach 95% regression automation coverage and release several times a week instead of once a week, run UI tests up to 6x faster and cut test data retrieval from 20 minutes to 30 seconds.

I took Shootio, an app I built with my wife, from idea to a Google Play release, including its cloud backend and a computer vision model I trained and evaluated. I have tested AI/ML products since 2022 and use AI agents in my daily work. I have also supported FDA, BSI, ISO 27001 and SOC 2 audits.

## Skills
- **Languages:** C#, TypeScript, Python, JavaScript, SQL, Java, Dart
- **Automation:** Playwright, Pytest, xUnit, Selenium, TestCafe, UFT Developer, Appium, WebdriverIO, SpecFlow, Tosca
- **Testing:** E2E, regression, API (REST, Postman), contract (Pact), performance (JMeter), security (OWASP ZAP, Burp Suite), accessibility, manual
- **Cloud and CI/CD:** AWS, Azure, GCP, Docker, Kubernetes, GitHub Actions, GitLab CI, Jenkins, TeamCity
- **AI/ML:** ML model evaluation and regression benchmarking, LLM/GenAI feature testing, LLM integration (AWS Bedrock), computer vision (YOLOX), PyTorch, ONNX
- **AI-assisted engineering:** agentic AI workflows (multi-agent planning, coding and code review), Claude Code, Cursor, GitHub Copilot, custom agent rules and skills
- **Practices and leadership:** framework architecture, quality strategy, shift-left, BDD, test data management, hiring, mentoring, Agile/Scrum

## Professional Experience

### **Velliv**
- **Role:** Senior Test Automation Engineer
- **Dates:** Mar 2025 – Present
- **Domain:** Insurance and pensions
- **Projects:** A test framework for the company's external partner integrations during the API migration to a new technology stack, and a new desktop UI automation framework.

### Responsibilities:

   #### API Automation Framework
   - Defined the requirements, designed the architecture of the partner API integration test framework and built it with a team of 3.
   - Created stable, reusable test data for very complex endpoint schemas.
   - Optimized several slow SQL queries that gather test data, cutting some from 20 minutes to 30 seconds.
   - Added the tests to the CI/CD pipelines and kept them reliable across environments.
   - Worked closely with the development and DevOps teams to fit the automation to the product architecture.

   #### Desktop UI Automation
   - Designed and built, on my own, a new desktop UI automation framework from scratch in UFT Developer, replacing the old UFT One framework.
   - Compared with the old UFT One framework, UI tests run up to 3x faster overall and up to 6x faster in parts of the regression suite.
   - Built a proof of concept that detects and collects desktop UI selectors automatically.
   - Made the existing UI test stack more stable.

   #### Automation Across the Company
   - Led the rollout of automation in the company and wrote the standards and documentation.
   - Shared the knowledge and good practices with other departments.
   - Built a shared test reporting tool meant as the common base for all API and UI test repositories.

   #### AI-Assisted Work
   - Plan, write and review automation code with several GitHub Copilot agents working together.

### Tech Stack:
   - **Programming Languages:** C#, SQL
   - **Test Frameworks & Tools:** xUnit, UFT Developer
   - **Cloud:** AWS
   - **Version Control & CI/CD:** GitHub, CI/CD pipelines
   - **AI Tools:** GitHub Copilot
   - **API Testing:** Postman
   - **Development Environment:** Visual Studio Code
   - **Project Management:** Jira

---

### **Mostly.ai**
- **Role:** Senior Test Automation Engineer, then QA Lead, then Head of QA (via Superdevs)
- **Dates:** Jan 2022 – Mar 2025
- **Domain:** AI synthetic data platform
- **Project:** Test automation and QA for an AI-powered synthetic data generation product.

### Responsibilities:

   #### Automation Framework
   - Designed and built the test automation framework, then led the QA engineers who developed it further.
   - Automated 95% of the identified regression test cases across UI, API and the Python client.
   - This helped the team move from one release a week to several releases a week.
   - Wrote new automated tests across the UI, API and other test layers.

   #### AI/ML Testing
   - Tested every fine-tuned model version, comparing weights and results with the previous versions.
   - Built a results database with hundreds of runs per model version on the same data and settings, and trend charts showing whether the quality metrics improved or regressed between versions.
   - Wrote scripts that gather and analyze data for testing the ML models.
   - Prepared proofs of concept for UI, API and AI/ML testing.

   #### Contract and Security Testing
   - Added contract tests with Pact.
   - Ran security tests with OWASP ZAP and Kali Linux tools.

   #### QA Roadmap and Shift-Left
   - Created the company's QA roadmap, with short- and long-term goals and milestones.
   - Introduced a shift-left approach and worked with the development teams to test earlier.

   #### Team Leadership and Hiring
   - Hired every QA engineer on the team and led the technical interviews.
   - Managed a team of 3 QA engineers: guidance, mentoring and direction.

   #### Audits, Releases and Customer Issues
   - Supported the ISO 27001 and SOC 2 audits.
   - Did daily manual testing and ran the QA checks before each release.
   - Worked with the Customer Success team to track down and fix issues reported by customers.

### Tech Stack:
   - **Automation Tools:** Playwright, TestCafe, Pytest, Pact
   - **Programming Languages:** TypeScript, JavaScript, Python
   - **Security:** OWASP ZAP, Kali Linux
   - **Cloud & Containers:** Azure, GCP, Docker, Kubernetes, microservices
   - **Data & Monitoring:** PostgreSQL, Grafana
   - **Version Control & CI/CD:** GitHub, GitHub Actions
   - **Development Environment:** Visual Studio Code
   - **API Testing:** Postman
   - **Project Management:** Jira, Xray

---

### **Jeppesen (a Boeing Company)**
- **Role:** Senior Test Automation Engineer (contract)
- **Dates:** Nov 2021 – Dec 2021
- **Domain:** Aviation software
- **Project:** Testing aircraft leasing and maintenance applications.

### Responsibilities:

   #### Test Automation
   - Started test automation in TestCafe.

   #### Manual Testing
   - Tested new features by hand.

   #### API Testing Training
   - Introduced Postman and trained the Scrum Master in API testing: UAT preparation went from 2 hours to 30 minutes.

   #### Documentation
   - Wrote documentation that helped the team understand and maintain the test processes.

### Tech Stack:
   - **Automation Tool:** TestCafe
   - **Programming Language:** JavaScript
   - **Version Control & CI/CD:** GitLab, GitLab CI
   - **Development Environment:** Visual Studio Code
   - **API Testing:** Postman
   - **Project Management:** Jira

---

### **Pegasystems**
- **Role:** Senior Test Automation Engineer / Lead
- **Dates:** Mar 2020 – Nov 2021
- **Domain:** CRM software
- **Project:** Test automation of 6 corporate sites, including the main company page, internal sites for employee management, community portals and client training sites.

### Responsibilities:

   #### Automation Framework
   - Designed and built the automation framework for the corporate sites, then led the team developing it further.

   #### Load and Accessibility Testing
   - Designed and ran load tests and accessibility tests before releases.

   #### CI/CD Pipelines
   - Built and maintained CI/CD pipelines in GitLab CI.

   #### Team Leadership
   - Managed a team of 6 international testers and organized their work.
   - Led technical interviews for QA candidates.

   #### Training and Workflows
   - Trained the QA team in new testing techniques and tools.
   - Reorganized the QA workflows and introduced new tools.
   - Made the QA team's work more visible across the company.

### Tech Stack:
   - **Automation Tools:** TestCafe, Nightwatch, WebdriverIO
   - **Programming Language:** JavaScript
   - **Version Control & CI/CD:** GitLab, GitLab CI
   - **Performance & Monitoring:** JMeter, New Relic
   - **Security:** Burp Suite
   - **Cross-Browser Testing:** BrowserStack
   - **Development Environments:** Visual Studio Code, PhpStorm
   - **API Testing:** Postman
   - **Project Management:** Jira

---

### **Intive**
- **Role:** Senior QA Engineer
- **Dates:** Oct 2018 – Mar 2020
- **Domain:** VOD apps for web and mobile
- **Project:** VOD applications for web, Android and iOS, for 4 brands.

### Responsibilities:

   #### Application Testing
   - Tested the mobile and web applications on all platforms.

   #### Test Automation
   - Wrote automated tests in TypeScript/TestCafe for web and Python/Appium for mobile.
   - Built automation solutions that fit the project's needs.

   #### Team Leadership
   - Led a team of 5 testers: set priorities and planned the work against project timelines.
   - Onboarded and trained new team members in the project's tools and processes.

   #### Test Planning and Processes
   - Prepared test plans and wrote test cases.
   - Set up and improved the test processes.

   #### Proofs of Concept and Client Work
   - Built proofs of concept and agreed on solutions with the client.

### Tech Stack:
   - **Automation Tools:** TestCafe, Appium, Tosca
   - **Programming Languages:** TypeScript, Python
   - **API & Performance Testing:** Postman, API Fortress, JMeter
   - **Test Management:** TestRail, Zephyr
   - **CI/CD:** Jenkins
   - **Development Environment:** Visual Studio Code
   - **Project Management:** Jira

---

### **3Shape**
- **Domain:** 3D scanners for dental and audio (medical devices)

#### **Role:** Software Test Leader
- **Dates:** Sep 2017 – Sep 2018

### Responsibilities:

   #### Team Leadership
   - Led testers across the TRIOS, LAB, AUDIO and X1 scanner departments.

   #### QA Processes
   - Owned the QA processes for all scanner departments and kept improving them.

   #### Regulatory Audits
   - Prepared the software for FDA and BSI audits from the testing side.

   #### Recruitment and Training
   - Ran recruitment and training for the QA team.

### Tech Stack:
   - **Programming Language:** C#
   - **Test Frameworks & Tools:** TestStack White, SpecFlow
   - **CI/CD:** TeamCity
   - **Testing Types:** Manual Tests, Test Automation

---

#### **Role:** Software Test Engineer
- **Dates:** May 2016 – Sep 2017
- **Project:** Quality of the low-level client software and diagnostic tools for 16 types of scanners.

### Responsibilities:

   #### Software and Hardware Testing
   - Tested the software and the scanner hardware.

   #### Test Automation
   - Developed desktop automation in C#.

   #### Releases and Production Support
   - Managed the release process with the teams involved.
   - Did root cause analysis of production problems.
   - Worked closely with the production team, and with mechanical engineers and developers in Copenhagen.

   #### System Images
   - Created system images so environments were set up the same way everywhere.

   #### QA Department Growth
   - Helped grow the QA department and improve its processes.

### Tech Stack:
   - **Programming Languages:** C#, Delphi
   - **Test Frameworks & Tools:** TestStack White, SpecFlow
   - **CI/CD:** TeamCity
   - **Testing Types:** Manual Tests, Test Automation

---

### **Softbay**
- **Role:** Software Test Engineer
- **Dates:** Mar 2014 – May 2016
- **Domain:** Healthcare software

#### **Project:** Hospital Registration System
- **Description:** A hospital registration system offered to medical clinics as a subscription, for better patient management.

### Responsibilities:
   - Tested the software by hand and with automated tests.
   - Ran performance tests and analyzed the requirements for scalability and reliability.
   - Wrote and maintained the test documentation.

### Tech Stack:
   - **Programming Language:** Java
   - **Automation Tool:** Selenium
   - **Testing Types:** Manual Testing, Test Automation
   - **Project Management:** Jira

---

#### **Project:** Medical Employee Management Portal (e-zdrowie)
- **Description:** A portal for managing medical employees, adapted for hospitals in the Mazovian district as part of the "e-zdrowie" project. We worked as a subcontractor, fitting existing software to the hospitals' needs.

### Responsibilities:
   - Took part in software audits before the purchase, reviewed the existing documentation and filled its gaps.
   - Tested the application and proposed new functions.
   - Coordinated the rollout in Mazovian district hospitals.
   - Set up basic test automation.

### Tech Stack:
   - **Programming Language:** Java
   - **Automation Tool:** Selenium
   - **Testing Types:** Manual Testing, Test Automation

---

#### **Project:** Hospital Information System (HIS) Adjustment
- **Description:** Adjusting an inherited HIS with very little documentation, to improve its UI and process flow for the hospitals' needs.

### Responsibilities:
   - Tested the system by hand and with automated tests.
   - Analyzed the requirements and wrote the test documentation, including a coverage matrix.
   - Analyzed the user flows and proposed new functions that fit the hospitals better.

### Tech Stack:
   - **Programming Language:** Java
   - **Automation Tool:** Selenium
   - **Testing Types:** Manual Testing, Test Automation
   - **Project Management:** Jira

---

#### **Project:** Cloud Storage System for Medical Documentation
- **Description:** A secure cloud storage system for medical documentation, built on an existing solution: we completed the documentation and added new functions.

### Responsibilities:
   - Wrote the technical and test documentation.
   - Analyzed the requirements, tested by hand and added basic automation.
   - Proposed new functions to improve the system and its security.

### Tech Stack:
   - **Programming Language:** Java
   - **Automation Tool:** Selenium
   - **Testing Types:** Manual Testing, Test Automation
   - **Project Management:** Jira

---

## Project: Shootio
- **Role:** Co-Creator and Technical Lead
- **Dates:** Oct 2025 – Present
- **What it is:** An AI app for sport shooters, released on [Google Play](https://play.google.com/store/apps/details?id=com.shootio.app). It finds and scores bullet holes on a photo of a target, and tracks training sessions, stats, weapons and ammo.
- **Team:** Built with my wife alongside my full-time job. She leads UI/UX and many of the app features; I lead the tech stack, backend, AI model and test automation.

### Responsibilities:

   #### Architecture and Backend
   - Chose the tech stack and built the serverless AWS backend, the environments and the GitHub Actions CI.
   - Did the security hardening for the Google Play release.

   #### Computer Vision Model
   - Chose, trained and tuned a YOLOX model on about 8,000 labeled images that finds and scores bullet holes.
   - The model runs on the phone as INT8 ONNX.
   - Built a model evaluation setup with regression checks: about 95% precision and recall.

   #### Testing
   - Wrote the test plan and built the automated unit and widget tests for the main screens, run in CI.
   - Tested the LLM-based AI coach chat (AWS Bedrock).

   #### AI-Assisted Development
   - Used Cursor for about half of the development time.
   - Set up, together with my wife, a Claude Code agent workflow with custom rules and skills: agents plan, implement and review each change.

### Tech Stack:
   - **App:** Flutter, Dart
   - **Backend:** TypeScript, AWS (Lambda, DynamoDB, S3, Cognito, Bedrock, EC2)
   - **AI/ML:** Python, PyTorch, YOLOX, ONNX Runtime, Label Studio
   - **CI/CD:** GitHub Actions
   - **AI Tools:** Claude Code, Cursor

---

## Education and Certificates
- **West Pomeranian University of Technology, Szczecin** – BSc, Computer Science, specialty: Programming
- **University of Szczecin** – Postgraduate studies, Human Resources Management
- **Certificate:** ISTQB Certified Tester Foundation Level (CTFL)

## Languages
Polish – native · English – C1 · German – A2 · Spanish – A1
