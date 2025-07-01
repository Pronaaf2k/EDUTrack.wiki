# Software Requirements Specification (SRS)

**Project:** EduTrack  
**Institution:** North South University  
**Version:** 1.0  
**Status:** Draft  
**Last Updated:** 1st July 2025

## [Chapter 1: Introduction](#chapter-1-introduction)

### [1.1 Purpose](#11-purpose)

EduTrack is a modern Records and Data System (RDS) designed to streamline academic and administrative processes for universities. Its primary purpose is to replace the existing outdated RDS with a more responsive, reliable, and user-friendly solution, leveraging contemporary web technologies like ReactJS, Vite, Tailwind CSS, and MongoDB. EduTrack introduces new features such as direct grade dispute, degree progress tracking, integrated library and scholarship services, and enhanced student self-service tools. This Software Requirements Specification (SRS) outlines all functional and non-functional requirements, providing a comprehensive reference for stakeholders involved in the development, deployment, and maintenance of EduTrack.

### [1.2 Intended Audience](#12-intended-audience)

This Software Requirements Specification (SRS) is intended for all stakeholders involved in the development, use, and maintenance of EduTrack at North South University (NSU). The primary audience includes:

- **Current NSU Students:** End-users who will access academic records, track degree progress, dispute grades, and utilize student services.
- **Faculty Members, Department Chairs, and Deans:** Users responsible for entering grades, reviewing student records, and overseeing academic administration.
- **NSU IT Administration:** Technical staff involved in deploying, maintaining, and supporting the EduTrack platform.
- **Development Team:** Individuals or groups responsible for building and updating the system.

This document ensures a shared understanding of system requirements across these groups, supporting successful implementation and ongoing improvement of EduTrack.

### [1.3 Intended Use](#13-intended-use)

The intended audience of our SRS has been declared in the previous section. In this section, we will discuss how they can use the SRS for better understanding.

#### [1.3.1 IT Administrators](#131-it-administrators)
IT administrators will use the SRS to understand system requirements, deployment considerations, and key administrative tasks associated with EduTrack.

#### [1.3.2 Developers](#132-developers)
Developers will reference the SRS for functional and non-functional requirements, ensuring proper implementation of features and ongoing system maintenance.

#### [1.3.3 Future System Maintainers](#133-future-system-maintainers)
Future maintainers will rely on the SRS to guide updates, bug fixes, and enhancements to EduTrack, ensuring continued compliance with university standards.

#### [1.3.4 Project Coordinators (if applicable)](#134-project-coordinators-if-applicable)

For this project, coordination and oversight are provided by the following individuals:

**Development Team:**
- Sumaya Suimee (2211218042)
- Most Yeanur Akter (2121800642)
- Atique Shahrier Chaklader (2132882642)
- Samiyeel Alim Binaaf (2212779042)

**Faculty Supervisor:**  
- Md. Musfique Anwar (MMA1)

**Teaching Assistant (TA):**  
- Assaduzzaman Munna (2211796042)


> *Note: The SRS is not intended for general student or faculty use; it is a technical reference for those responsible for building, deploying, and maintaining the EduTrack system.*

### [1.4 Product Scope](#14-product-scope)

EduTrack is designed to manage and streamline academic data and student self-service operations for North South University (NSU). Its primary goal is to replace the legacy RDS platform with a modern, fast, and user-friendly system that meets the needs of students, faculty, and administration.

#### [1.4.1 Purpose](#141-purpose)
- Provide a centralized platform for managing academic records and student services.
- Enhance user experience by offering faster response times and a mobile-friendly interface.

#### [1.4.2 Benefits and Objectives](#142-benefits-and-objectives)
- Accelerate access to academic data and administrative processes.
- Simplify workflows for students, faculty, and administrators.
- Introduce new and improved features for better academic support.
- Ensure compatibility with modern devices and browsers.

#### [1.4.3 Unique Features](#143-unique-features)
- Direct grade dispute system.
- Degree progress tracking and visualization.
- Integrated library services (search, reserve, view borrowing history).
- Digital scholarship and financial aid management.
- Additional student services: routine generation, attendance, semester drop, RFID and parking requests, course advising, and more.

#### [1.4.4 Alignment with University Goals](#144-alignment-with-university-goals)
- Supports NSU’s digital transformation initiatives.
- Provides a scalable foundation for future academic and administrative services.
- Enables continuous improvement in line with evolving university needs.

### [1.5 Risk Definitions](#15-risk-definitions)

This section outlines potential risks associated with the development, deployment, and adoption of EduTrack.

#### [1.5.1 Data Migration Issues](#151-data-migration-issues)
- Risk of data loss, corruption, or inconsistency during the transition from the legacy RDS to EduTrack.

#### [1.5.2 Downtime During Transition](#152-downtime-during-transition)
- Possibility of service interruptions or reduced system availability while migrating users and data to the new platform.

#### [1.5.3 Feature Gaps and Coverage](#153-feature-gaps-and-coverage)
- Risk that not all required features from the old RDS will be implemented or that new features may not meet user expectations.

#### [1.5.4 Security Considerations](#154-security-considerations)
- Potential vulnerabilities in the new system; need for robust security measures and continuous monitoring.

#### [1.5.5 Technical Constraints](#155-technical-constraints)
- Hardware compatibility issues and unforeseen technical challenges may arise during deployment or scaling.

#### [1.5.6 Limited Resource Knowledge](#156-limited-resource-knowledge)
- Uncertainty about the scaling and structure of the current RDS may lead to resource allocation challenges during development and migration.

## [Chapter 2: Overall Description](#chapter-2-overall-description)

### [2.1 User Classes and Characteristics](#21-user-classes-and-characteristics)

In EduTrack, user classes are distinguished to address the specific roles and needs of students, faculty, department chairs, deans, IT administrators, and super admins:

#### [2.1.1 User Class: Students](#211-user-class-students)
**Characteristics:**
- Access and review personal academic records, grades, and degree progress.
- Submit grade disputes directly through the platform.
- Utilize student services such as library, financial aid, and course advising.
- Manage their own account details and personal information.

#### [2.1.2 User Class: Faculty](#212-user-class-faculty)
**Characteristics:**
- Enter and update grades for their assigned courses.
- Access class lists and student performance data.
- Respond to grade disputes and student queries.
- Maintain up-to-date personal and professional profiles.

#### [2.1.3 User Class: Department Chairs](#213-user-class-department-chairs)
**Characteristics:**
- Review and approve or reject student grade disputes within their department.
- Oversee department-level academic data and reports.
- Coordinate with faculty regarding course and grade management.

#### [2.1.4 User Class: Deans](#214-user-class-deans)
**Characteristics:**
- Monitor department-wide academic activities and performance metrics.
- Collaborate with department chairs on policy enforcement and academic decisions.
- Access higher-level academic reports and system analytics.

#### [2.1.5 User Class: IT Administrators](#215-user-class-it-administrators)
**Characteristics:**
- Manage backend operations, user accounts, and data integrity.
- Enforce platform security, monitor activity, and troubleshoot system issues.
- Oversee deployment, updates, and maintenance of EduTrack.

#### [2.1.6 User Class: Super Admin (Head of IT)](#216-user-class-super-admin-head-of-it)
**Characteristics:**
- Possess the highest-level administrative controls across the entire platform.
- Manage all users, system configurations, and critical operations.
- Ensure policy compliance, data protection, and business continuity.

Tailoring EduTrack to these user classes ensures each group experiences a seamless workflow, while administrators and super admins have the tools necessary to maintain the platform's overall reliability and security.

### [2.2 User Needs](#22-user-needs)

This section details the specific needs and expectations of each user class within EduTrack.

#### [2.2.1 Students](#221-students)
- Easy access to academic records, current grades, and degree progress.
- Simple process for submitting grade disputes and tracking their status.
- Intuitive self-service features for course advising, semester drop, scholarship applications, and library services.
- Fast and reliable access on both desktop and mobile devices.
- Timely notifications regarding academic deadlines, approvals, or account changes.

#### [2.2.2 Faculty](#222-faculty)
- Efficient interface for entering and updating course grades.
- Ability to view class rosters and relevant student performance data.
- Tools for managing and responding to grade dispute requests.
- Secure access to professional records and administrative tools.
- Notifications about grade submission deadlines and student communications.

#### [2.2.3 Department Chairs](#223-department-chairs)
- Overview dashboards for department academic performance and activities.
- Ability to review and approve or reject student grade disputes.
- Access to reports for faculty and student metrics within the department.
- Secure role-based access to sensitive data and decision-making tools.

#### [2.2.4 Deans](#224-deans)
- Department-wide reporting and analytics tools.
- Collaboration features for working with department chairs and faculty.
- High-level access to academic trends and policy enforcement tools.

#### [2.2.5 IT Administrators](#225-it-administrators)
- Robust backend management tools for accounts, data integrity, and system security.
- Real-time system monitoring and error reporting.
- Tools for deploying updates, troubleshooting, and maintaining uptime.
- Granular control over user roles, permissions, and platform configuration.

#### [2.2.6 Super Admin (Head of IT)](#226-super-admin-head-of-it)
- Full system access and control over all administrative operations.
- Tools for auditing system activity, enforcing policies, and managing crisis response.
- Comprehensive backup and recovery solutions.

#### [2.2.7 General User Needs](#227-general-user-needs)
- Secure and easy authentication for all users.
- Consistent, intuitive, and accessible user interface.
- Reliable notifications and communication for system events and actions.
- Comprehensive help and support resources.

### [2.3 Operating Environment](#23-operating-environment)

EduTrack is a web application utilizing modern frameworks and designed to operate smoothly for NSU users and admins.

#### [2.3.1 Development Environment](#231-development-environment)
- **Node.js (v18+) and npm/yarn** required to build and manage the project :contentReference[oaicite:1]{index=1}.
- **Minimum hardware**: 4 GB RAM, 10 GB storage recommended for development :contentReference[oaicite:2]{index=2}.
- **Code editor and browser** needed for development and testing: Chrome, Firefox, Edge, Safari :contentReference[oaicite:3]{index=3}.

#### [2.3.2 Front-end Runtime Environment](#232-front-end-runtime-environment)
- Uses **ReactJS (v19)** for UI with fast rendering via Virtual DOM and component-based architecture :contentReference[oaicite:4]{index=4}.
- **Vite** is used as the build tool and dev server; supports hot-module replacement and optimized production builds :contentReference[oaicite:5]{index=5}.
- **Tailwind CSS (v4.x)** integrated via `@tailwindcss/vite`, providing utility-first styling :contentReference[oaicite:6]{index=6}.

#### [2.3.3 Backend Database](#233-backend-database)
- Utilizes **MongoDB**, accessible via MongoDB Atlas or on-premise deployments—ideal for flexible, document-oriented data :contentReference[oaicite:7]{index=7}.

#### [2.3.4 Production Build and Deployment](#234-production-build-and-deployment)
- Front-end compiled via `vite build` or `npm run build`, generating hashed static assets for efficient caching :contentReference[oaicite:8]{index=8}.
- Can be served on Node/Express, Nginx, or any static HTTP server—ideal for containerized or cloud deployments :contentReference[oaicite:9]{index=9}.

#### [2.3.5 Interoperability](#235-interoperability)
- Communicates with backend services or third-party APIs using RESTful endpoints and JSON payloads.
- Vite proxy settings may route API calls during development to support cross-origin scenarios :contentReference[oaicite:10]{index=10}.

#### [2.3.6 Network Requirements](#236-network-requirements)
- Requires a stable internet connection (wired or Wi‑Fi) for development, deployment, and runtime.
- No heavy client-side computation; page interactions remain lightweight.

#### [2.3.7 Security Considerations](#237-security-considerations)
- All communication secured via HTTPS/TLS.
- Backend and database environments should follow NSU’s standard security configurations and firewall policies.
- Production build minimizes source exposure and includes best-practice optimizations :contentReference[oaicite:11]{index=11}.

### [2.4 Constraints](#24-constraints)

EduTrack’s development and deployment are subject to the following constraints:

#### [2.4.1 Technical Constraints](#241-technical-constraints)
- Must be developed using ReactJS, Vite, Tailwind CSS for the frontend, and MongoDB for the backend.
- All features must be accessible via modern web browsers.
- Integration with legacy data may be limited by incomplete knowledge of the current RDS structure.
- System must be scalable for future feature expansion.

#### [2.4.2 Time Constraints](#242-time-constraints)
- No strict deadlines set; development is ongoing and iterative.
- Feature rollout may be dependent on resource availability and data migration progress.

#### [2.4.3 Budget Constraints](#243-budget-constraints)
- Resource allocation is limited to available university or project team assets.
- Preference for open-source frameworks and free-tier services to minimize costs.

#### [2.4.4 Regulatory and Compliance Constraints](#244-regulatory-and-compliance-constraints)
- Must comply with university data privacy and security policies.
- Any integration or handling of student data must follow NSU’s and national data protection guidelines.

#### [2.4.5 Resource Constraints](#245-resource-constraints)
- Development team’s familiarity with legacy RDS architecture is limited, which may affect data migration and feature parity.
- Availability of skilled developers and IT administrators may fluctuate.

### [2.5 Assumptions](#25-assumptions)

The following assumptions are made regarding the development and deployment of EduTrack:

- Users (students, faculty, chairs, deans) will have access to modern devices and up-to-date web browsers.
- The university IT infrastructure will support hosting and maintaining a web-based application and MongoDB database.
- NSU IT administrators and development team members will have the necessary permissions to access, migrate, and manage academic data from the legacy RDS.
- Users are expected to have basic digital literacy to navigate and utilize web-based self-service systems.
- University policies regarding data privacy and user security will remain stable throughout the project.
- Adequate and stable internet connectivity will be available for all users accessing EduTrack.
- Stakeholders will provide timely feedback and input as features are developed and rolled out.
- Required open-source frameworks and tools (ReactJS, Vite, Tailwind CSS, MongoDB) will remain actively maintained during the project lifecycle.

## [Chapter 3: Requirements](#chapter-3-requirements)

### [3.1 Functional Requirements](#31-functional-requirements)

#### [3.1.1 Degree Progress Tracking](#311-degree-progress-tracking)
**As a** student,  
**I want** to view my completed and remaining courses,  
**So that** I can easily track my progress toward graduation.

*Acceptance Criteria:*
- The system displays a clear breakdown of completed, in-progress, and pending courses for my degree.
- I can filter by semester, department, or course type.

#### [3.1.2 Course Grades](#312-course-grades)
**As a** student,  
**I want** to see all my past and current course grades,  
**So that** I can monitor my academic performance.

*Acceptance Criteria:*
- All grades (past and current) are shown, organized by semester.
- I am notified when new grades are posted.

#### [3.1.3 Library Services](#313-library-services)
**As a** student,  
**I want** to search for books, reserve them, and view my borrowing history,  
**So that** I can easily access and manage library resources online.

*Acceptance Criteria:*
- I can search by title, author, or ISBN.
- I can reserve books and get a confirmation.
- I can view a list of borrowed books and due dates.

#### [3.1.4 Scholarship and Financial Aid](#314-scholarship-and-financial-aid)
**As a** student,  
**I want** to view available scholarships, apply, upload documents, and track approval status,  
**So that** I can efficiently manage my scholarship and financial aid process.

*Acceptance Criteria:*
- Available scholarships and financial aid programs are listed.
- Application forms support document uploads.
- I can check the status of my application at any time.

#### [3.1.5 Service Requests (RFID, Semester Drop, Car Parking, etc.)](#315-service-requests)
**As a** student,  
**I want** to submit requests (e.g., RFID, semester drop, car parking) through a single interface,  
**So that** I don’t have to visit multiple offices or forms.

*Acceptance Criteria:*
- All available request types are visible from one dashboard.
- I receive status updates as my requests are processed.

#### [3.1.6 Course Advising (Add/Drop)](#316-course-advising)
**As a** student,  
**I want** to add or drop courses online,  
**So that** I can manage my course registration easily and quickly.

*Acceptance Criteria:*
- System enforces prerequisites, maximum credits, and drop deadlines.
- Confirmation is shown for successful add/drop actions.

#### [3.1.7 Routine Generation and Attendance](#317-routine-generation-and-attendance)
**As a** student,  
**I want** to generate my class routine and check my semester attendance,  
**So that** I can organize my time and keep track of my presence.

*Acceptance Criteria:*
- My class schedule can be generated and downloaded.
- Attendance records are updated and viewable by course.

#### [3.1.8 Grade Dispute](#318-grade-dispute)
**As a** student,  
**I want** to dispute my grade directly from EduTrack,  
**So that** I can request a review without extra paperwork.

*Acceptance Criteria:*
- I can select any posted grade and submit a dispute form.
- The system confirms when my dispute is submitted and shows its review status.

---

### [3.2 Nonfunctional Requirements](#32-nonfunctional-requirements)

- **Performance:**  
  - The system should respond to user actions within 2 seconds under normal load.
- **Safety:**  
  - The system must protect data integrity during all transactions, especially for course registration and grade submissions.
- **Security:**  
  - All user data (academic, personal, financial) must be encrypted in transit (HTTPS/TLS) and at rest.
  - Only authorized users can access or modify sensitive information; role-based access control is enforced.
- **Quality (Usability, Reliability):**  
  - The interface must be intuitive, with clear navigation for all user roles.
  - Target system uptime is 99.9% or higher during academic periods.

