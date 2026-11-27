# Online Examination System – DBMS Project

A desktop-based **Online Examination System** developed using **Python, Tkinter, and SQLite**. The application is designed to simplify examination management by providing separate functionalities for students, teachers, and administrators.

The project demonstrates practical Database Management System (DBMS) concepts, including relational database design, primary and foreign keys, constraints, SQL views, triggers, CRUD operations, and automated database operations.

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Technology Stack](#technology-stack)
- [System Roles](#system-roles)
- [Features](#features)
- [Database Design](#database-design)
- [Database Relationships](#database-relationships)
- [SQL Concepts Implemented](#sql-concepts-implemented)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Screenshots](#screenshots)
- [Project Report](#project-report)
- [Contributors](#contributors)

## Overview

The Online Examination System provides a graphical interface for managing examinations and related academic activities.

The application uses **Tkinter** for its desktop GUI and **SQLite** for persistent data storage. Its modular design separates user management, exam management, question management, student performance tracking, and report generation.

The system supports three types of users:

- **Students:** Enroll in examinations, attempt exams, and view their performance.
- **Teachers:** Create and manage examinations, maintain questions, and review student results.
- **Administrators:** Manage users, oversee examination activities, and generate reports.

## Objectives

The primary objectives of this project are:

- Provide a convenient platform for conducting examinations digitally.
- Simplify the management of users, examinations, and questions.
- Automate examination evaluation and score calculation.
- Generate reports for analyzing student and examination performance.
- Maintain examination-related records using a relational database.
- Demonstrate the practical application of SQL features for data integrity and automation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and backend |
| Tkinter | Graphical user interface |
| SQLite | Relational database management |
| SQL | Database queries, views, triggers, and CRUD operations |

## System Roles

| Role | Responsibilities |
|---|---|
| Student | Exam enrollment, examination participation, and performance tracking |
| Teacher | Exam creation, question management, and result review |
| Administrator | User management, system oversight, and report generation |

## Features

### User Management
- User authentication and role-based access.
- Separate access levels for students, teachers, and administrators.
- User information management.

### Examination Management
- Create and manage examinations.
- Associate examinations with teachers.
- Manage examination-related information.

### Question Bank
- Store and manage examination questions.
- Associate questions with their respective examinations.
- Maintain question information, difficulty levels, and correct answers.

### Student Management and Performance Tracking
- Manage student examination enrollments.
- Record examination submissions.
- Track student scores and performance history.

### Reports and Notifications
- Retrieve student performance information.
- Generate examination performance statistics.
- Maintain notifications related to examination activities.

## Database Design

The database schema documented in the project report consists of **eight main relational tables**.

| Table | Description |
|---|---|
| `users` | Stores user information, credentials, and roles |
| `exams` | Stores examination details and associated teacher information |
| `questions` | Stores questions, difficulty levels, correct answers, and marks |
| `enrollments` | Maintains student enrollment records for examinations |
| `results` | Stores examination results and scores |
| `notifications` | Stores user notifications, timestamps, and read status |
| `submissions` | Stores answers submitted by students |
| `question_logs` | Maintains records of question modifications |

### Database Constraints

The schema uses relational database constraints to maintain data consistency:

- **Primary Keys (PK):** Uniquely identify records in each table.
- **Foreign Keys (FK):** Establish relationships between related tables.
- **NOT NULL:** Prevents required fields from containing NULL values.
- **UNIQUE:** Ensures usernames are unique.
- **CHECK:** Restricts values such as user roles and question difficulty levels.
- **DEFAULT:** Provides default values for fields such as notification timestamps and read status.

Examples of the documented constraints include:
- User roles: `student`, `teacher`, and `admin`.
- Question difficulty levels: `easy`, `medium`, and `hard`.
- Notification timestamps defaulting to the current timestamp.

## Database Relationships

The database uses the following relationships:

| Relationship | Cardinality | Description |
|---|---|---|
| Users → Exams | One-to-Many | A teacher can create multiple exams |
| Exams → Questions | One-to-Many | An exam can contain multiple questions |
| Users → Enrollments | One-to-Many | A student can enroll in multiple exams |
| Exams → Enrollments | One-to-Many | An exam can have multiple student enrollments |
| Users → Notifications | One-to-Many | A user can receive multiple notifications |
| Enrollments → Results | One-to-One | Each enrollment is associated with a result |
| Enrollments → Submissions | One-to-Many | An enrollment can have multiple submitted answers |
| Questions → Submissions | One-to-Many | A question can have multiple student submissions |
| Questions → Question Logs | One-to-Many | A question can have multiple modification records |

### Entity Relationship Diagram

The ER diagram illustrates the database entities, their attributes, primary keys, foreign keys, and relationships.

![Online Examination System ER Diagram](docs/er_diagram.png)

## SQL Concepts Implemented

An important objective of this project is to demonstrate practical DBMS concepts through the examination management application.

### 1. CRUD Operations

The application uses SQL queries to perform the four fundamental database operations:

- **CREATE:** Insert users, exams, questions, enrollments, and other records.
- **READ:** Retrieve user information, exam details, questions, enrollments, and results.
- **UPDATE:** Modify existing database records.
- **DELETE:** Remove records when required.

The report includes queries for authentication, examination retrieval, student enrollment information, performance analysis, and examination statistics.

### 2. SQL Views

The project report documents six database views:

| View | Purpose |
|---|---|
| `user_roles` | Retrieves user information along with roles |
| `upcoming_exams` | Provides information about upcoming examinations |
| `exam_details` | Retrieves examination details |
| `student_performance_history` | Displays student performance history |
| `exam_result_statistics` | Provides examination result statistics |
| `question_bank` | Retrieves question bank information |

Views help simplify frequently used queries and provide reusable representations of database information.

### 3. SQL Triggers

The project report documents six triggers for automating database operations:

| Trigger | Purpose |
|---|---|
| User registration trigger | Generates notifications after user registration |
| Question update trigger | Records changes made to examination questions |
| New exam trigger | Generates notifications when a new exam is created |
| Exam result trigger | Generates notifications related to examination results |
| Student enrollment trigger | Generates notifications after student enrollment |
| Auto-grading trigger | Calculates scores by comparing submitted answers with correct answers |

Triggers demonstrate how database-level automation can reduce repetitive application logic and help maintain consistency.

### 4. Transactions and Data Integrity

The project explores database transactions and relational constraints to support consistent database operations.

### 5. Performance Analysis

SQL queries are used to retrieve and analyze examination performance, including:

- Individual student scores.
- Student performance percentages.
- Highest scores in examinations.
- Average examination scores.
- Examination pass rates.
- Student enrollment information.

## Project Structure

# Project Structure

```
└── GUI-Exam-System-DBMS-Project
    ├── database
    │   └── online_exam.db
    ├── docs
    │   ├── er_diagram.png
    │   └── Online-Exam-System-DBMS-Project-Report.pdf
    ├── database_setup.py
    ├── exam_management.py
    ├── gui.py
    ├── main.py
    ├── question_bank.py
    ├── README.md
    ├── reports.py
    ├── student_management.py
    ├── triggers_and_notifications.py
    ├── user_management.py
    └── utils.py
```


*Note: The structure above is the intended organized layout. Keep the database and documentation paths consistent with the actual project files.*

## Installation and Setup

### Prerequisites

- Python 3.x
- Tkinter
- SQLite3

Python's `sqlite3` module is included in the standard library. Tkinter is also included with many Python installations, although some Linux distributions require installing it separately.

### 1. Clone the Repository

```bash
git clone https://github.com/samyam0913/GUI-Exam-System-DBMS-Project.git
```

### 2. Navigate to the Project Directory

```bash
cd GUI-Exam-System-DBMS-Project
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Linux/macOS**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 4. Initialize the Database

```bash
python database_setup.py
```

### 5. Run the Application

```bash
python main.py
```

*Make sure the database initialization and execution commands match the actual database setup and entry point in the source code.*

## Project Report

The complete academic project report contains the system architecture, ER diagram, database schema, SQL commands, CRUD queries, sample data insertion, login process, and password management discussion.

[View the Project Report](docs/Online-Exam-System-DBMS-Project-Report.pdf)

## Contributors

**Samyam Giri**  
PUL078BEI035

**Sandip Acharya**  
PUL078BEI036

Department of Electronics and Computer Engineering  
Institute of Engineering, Pulchowk Campus  
Tribhuvan University, Nepal

---

**Project:** GUI-based Examination System – DBMS Project
**Developed using:** Python, Tkinter, SQLite, and SQL