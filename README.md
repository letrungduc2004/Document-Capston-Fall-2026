# TLU-GPMS – Requirements & Design Documentation

> Software Requirement Specification (SRS) and Software Design Specification (SDS) for the **Graduation Project Management System (GPMS)**, the capstone project of the Faculty of Information Technology, Thuy Loi University (Hanoi, 2026).

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Documents in this Repository](#-documents-in-this-repository)
3. [My Role & Contributions](#-my-role--contributions)
4. [Business Process Overview](#-business-process-overview)
5. [Diagram Highlights](#-diagram-highlights)
6. [Key Business Rules](#-key-business-rules)

---

## 🎯 Project Overview

**Problem.** Thuy Loi University managed the graduation project (đồ án tốt nghiệp) process manually with scattered Excel and Word files. This created a heavy administrative workload, data-entry errors, and no single place to track a student's progress from supervisor registration to final defense.

**Solution.** GPMS is a centralized web system that manages the full graduation project lifecycle:

`Supervisor registration → Topic approval → Outline review → Final report & plagiarism check → Examiner review → Defense council → Grading & minutes`

**Scope at a glance**

| Item              | Value                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Actors            | Admin, Head of Major, Lecturer (Supervisor, Commenting Lecturer, Examiner, Chairperson, Secretary, Council Member), Student |
| Business flows    | 8 (BF-01 → BF-08)                                                                                                           |
| Use cases         | 76                                                                                                                          |
| Screens           | 104                                                                                                                         |
| Database          | 40 tables, 66 foreign keys                                                                                                  |
| External services | Google OAuth 2.0, Cloudinary, SendGrid, Google Gemini                                                                       |

---

## 📂 Documents in this Repository

| Document                                                                                                                   | Description                                                                                                                                                                        | Pages |
| -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| [Report 3 – Software Requirement Specification](./Document%20Capston/Report_3_Software_Requirement_Specification.docx.pdf) | Context diagram, business flows, conceptual ERD, use cases, permission matrix, screen inventory, use case specifications, functional & non-functional requirements, business rules | 147   |
| [Report 4 – Software Design Specification](./Document%20Capston/Report_4_Software_Design_Specification.docx.pdf)           | Software architecture, package diagram, database design, class & sequence diagrams, security and performance design                                                                | 49    |

```text
.
├── Document Capston/
│   ├── Report_3_Software_Requirement_Specification.docx.pdf
│   └── Report_4_Software_Design_Specification.docx.pdf
├── images/                     # diagrams exported as PNG for quick preview
│   ├── Conceptual_Erd.drawio.png
│   ├── Context_Diagram.png
│   ├── Package_Diagram.png
│   └── Software_Architecture.png
└── README.md
```

---

## 🙋 My Role & Contributions

**Role:** Business Analyst

### In the SRS (Report 3)

| Deliverable                 | What I did                                                                                                                                                                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Context Diagram**         | Defined the system boundary of GPMS and its interactions with 9 actors and external services (Google OAuth, Cloudinary, Gemini, Email Service).                                                                                                                                 |
| **Use Case Diagrams**       | Modeled use cases per actor (User, Admin, Student, Supervisor, Commenting Lecturer, Examiner, Council Member, Chairperson, Secretary, Head of Major).                                                                                                                           |
| **Conceptual ERD**          | Modeled 30 business entities (business objects, transactions, associative entities) and their relationships.                                                                                                                                                                    |
| **Use Case Specifications** | Wrote 2 specifications, **UC-20 Register Supervisor** (Managing supervisor registration) and **UC-33 Approve/Reject Project Topic** (Manage students under the Supervisor's supervision), each with actors, pre/post-conditions, normal flow, alternative flows and exceptions. |

### In the SDS (Report 4)

| Deliverable                   | What I did                                                                                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Software Architecture**     | Designed the client–application–data–external service tiers (React SPAs, Spring Boot modular monolith, MySQL, third-party services).                 |
| **Package Diagram**           | Structured backend feature modules (controller / service / repository / dto / entity) and frontend feature folders.                                  |
| **Database Design**           | Translated the conceptual ERD into a physical schema of 40 tables.                                                                                   |
| **Class & Sequence Diagrams** | Designed the class diagram and sequence diagram for 2 of the 11 detailed flows: **Submit Advisor Registration** and **Review Advisor Registration**. |

**Summary:** 1 context diagram · all use case diagrams · 1 conceptual ERD · 2 use case specifications (SRS) · software architecture · package diagram · database design (40 tables) · 2 class + 2 sequence diagrams (SDS).

---

## 🔄 Business Process Overview

| ID    | Business Flow                              | Main Actors                        |
| ----- | ------------------------------------------ | ---------------------------------- |
| BF-01 | Import supervisors & eligible students     | Head of Major                      |
| BF-02 | Supervisor registration & assignment       | Student, Supervisor, Head of Major |
| BF-03 | Project title approval                     | Student, Supervisor                |
| BF-04 | Outline submission & approval              | Student, Commenting Lecturer       |
| BF-05 | Final report submission & plagiarism check | Student, Supervisor                |
| BF-06 | Defense council establishment              | Head of Major                      |
| BF-07 | Examiner assignment                        | Chairperson, Secretary             |
| BF-08 | Project defense & grading                  | Council, Secretary                 |

---

## 🖼 Diagram Highlights

### Context Diagram

![Context Diagram](./images/Context_Diagram.png)

### Conceptual ERD

![Conceptual ERD](./images/Conceptual_Erd.drawio.png)

### Software Architecture

![Software Architecture](./images/Software_Architecture.png)

### Package Diagram

![Package Diagram](./images/Package_Diagram.png)

---

## 📏 Key Business Rules

A selection of the rules captured in the SRS:

- **BR-02:** A student may have at most one pending registration or one active supervisor at a time.
- **BR-05:** The outline reviewer must differ from the primary supervisor and the co-supervisor.
- **BR-10:** Supervisor assignment uses two approval levels: the lecturer first, then the Head of Major.
- **BR-14:** A thesis must pass six stages in sequence; each action requires the correct current stage.
- **BR-17:** A thesis is disqualified if it misses a required milestone (title, outline, final report, examiner review).
