# PROJECT DOCUMENTATION

## Freelancer Project & Payment Management System Using Core Java

**Student Name:** Tuba Khan

**AF Code:** __________________

**Project Type:** Console-Based Java Application

**Technology Stack:** Core Java, Java Collections Framework, File Handling

**Development Environment:** Eclipse IDE

**Project Level:** Beginner to Intermediate

**Document Version:** 1.0

---

# 1. Project Overview

## 1.1 Project Title

Freelancer Project & Payment Management System

## 1.2 Introduction

The Freelancer Project & Payment Management System is a console-based application developed using Core Java. It is designed to manage clients, their projects, and the payments received for those projects.

The application allows users to add, view, search, and delete client records. It also provides functionality to manage projects, update project status, record payments, and generate financial reports.

The system uses Java Collections Framework to manage records during program execution and text files to store data permanently.

## 1.3 Problem Statement

Freelancers often manage client details, project information, payment records, and pending amounts manually.

Managing these records manually can cause difficulties such as duplicate entries, incorrect payment calculations, difficulty tracking project progress, and loss of important information.

The proposed system provides a simple console-based solution to organize client, project, and payment information in one application.

## 1.4 Objectives

- To maintain client information systematically.
- To manage projects associated with registered clients.
- To record and manage project payments.
- To prevent invalid and duplicate payment entries.
- To track project status.
- To calculate total received and pending amounts.
- To store and retrieve records using text files.
- To demonstrate Core Java programming concepts through a practical application.

## 1.5 Project Scope

The system is designed for individual freelancers who want to maintain basic records of their clients, projects, and payments.

The initial version focuses on client management, project management, payment management, financial reporting, and file-based data storage.

Advanced features such as graphical interfaces, database connectivity, online payment processing, and multi-user access are not included in the current version.

---

# 2. Functional Requirements

The application provides the following functionality.

| Module | Description |
|---|---|
| Client Management | Adds, displays, searches, and deletes client records. |
| Project Management | Adds, displays, and searches projects and updates their status. |
| Payment Management | Records and displays payments associated with projects. |
| Financial Reports | Calculates project values, received amounts, and pending amounts. |
| File Management | Saves and loads client, project, and payment records using text files. |
| Main Menu | Provides a console-based menu to access application features. |

## 2.1 Non-Functional Requirements

- **Usability:** The application provides a simple menu-driven console interface.
- **Reliability:** Input validation and exception handling help manage invalid data and file-related errors.
- **Maintainability:** The application is divided into separate classes and interfaces.
- **Data Storage:** Records are stored in separate text files.
- **Performance:** Java Collections Framework is used to manage records during program execution.

---

# 3. Technology Stack

| Technology | Purpose |
|---|---|
| Core Java | Implements application logic and functionality. |
| Java OOP Concepts | Organizes the application using classes, objects, inheritance, abstraction, and encapsulation. |
| Interfaces | Defines operations for client, project, and payment management. |
| Java Collections Framework | Uses Vector to store records dynamically. |
| Iterator | Traverses collection elements. |
| Exception Handling | Handles invalid input and file-related errors. |
| File Handling | Reads and writes application data in text files. |
| Eclipse IDE | Used for writing, organizing, and executing Java code. |
| JDK | Provides the Java development and execution environment. |

---

# 4. System Architecture

The application follows a simple layered structure based on its responsibilities.

**Presentation Layer:** The Main class provides the console menu and accepts user input through the Scanner class.

**Application / Business Logic Layer:** Manager classes handle client, project, payment, and report operations.

**Model Layer:** Client, Project, and Payment classes represent the application's data. BaseRecord provides a common abstract parent class.

**Storage Layer:** FileManager handles reading and writing records using text files.

## Request Flow

1. The user starts the Java application.
2. The Main class displays the menu.
3. The user selects an operation.
4. The relevant manager class performs the requested operation.
5. The application displays the result in the console.
6. The FileManager class saves or loads records using text files.
7. The application continues until the user selects the exit option.

---

# 5. Data Storage Design

## 5.1 Storage Type

The application uses text files for permanent data storage instead of a database.

The following three files are used:

- `clients.txt`
- `projects.txt`
- `payments.txt`

## 5.2 File: clients.txt

This file stores client information.

| Field | Data Type | Description |
|---|---|---|
| Client ID | Integer | Unique client identification number |
| Name | String | Client's name |
| Email | String | Client's email address |
| Phone | String | Client's contact number |

## 5.3 File: projects.txt

This file stores project information.

| Field | Data Type | Description |
|---|---|---|
| Project ID | Integer | Unique project identification number |
| Client ID | Integer | ID of the client associated with the project |
| Project Name | String | Name of the project |
| Description | String | Project description |
| Total Amount | Double | Total project cost |
| Status | String | Current project status |

## 5.4 File: payments.txt

This file stores payment information.

| Field | Data Type | Description |
|---|---|---|
| Payment ID | Integer | Unique payment identification number |
| Project ID | Integer | ID of the associated project |
| Amount | Double | Payment amount |
| Payment Date | String | Date of payment |

## 5.5 Data Relationships

The application maintains the following relationships:

- A client can have multiple projects.
- Each project is associated with a client through Client ID.
- A project can have multiple payment records.
- Each payment is associated with a project through Project ID.

The relationship between records is maintained using their respective IDs.

## 5.6 Data Storage Format

Records are stored in text files using the pipe (`|`) symbol as a separator.

Example:

**clients.txt**

```text
1|Rahul|rahul@gmail.com|9876543210
```

**projects.txt**

```text
101|1|Website Development|Business Website|15000.0|In Progress
```

**payments.txt**

```text
501|101|5000.0|10-12-2026
```

---

# 6. Module Description

The application consists of four main functional modules and supporting components.

## 6.1 Client Management Module

This module manages client information.

Main operations:

- Add Client: Registers a new client.
- View Clients: Displays all registered clients.
- Search Client: Searches for a client using Client ID.
- Delete Client: Removes a client record.

The ClientManager class implements the client operations defined in the ClientOperations interface.

## 6.2 Project Management Module

This module manages projects associated with registered clients.

Main operations:

- Add Project: Creates a new project for an existing client.
- View Projects: Displays all available projects.
- Search Project: Searches for a project using Project ID.
- Update Project Status: Changes the status of an existing project.

The ProjectManager class implements the project operations defined in the ProjectOperations interface.

It also uses ClientManager to verify the associated client.

## 6.3 Payment Management Module

This module manages payments received for projects.

Main operations:

- Record Payment: Adds a payment for an existing project.
- View Payments: Displays all recorded payments.
- Validate Payment: Checks whether the payment amount is valid.
- Prevent Duplicate Payment IDs: Avoids duplicate payment records.
- Calculate Total Paid: Calculates the total amount received for a particular project.

The PaymentManager class implements the payment operations defined in the PaymentOperations interface.

It uses ProjectManager to verify project details and validate payment records.

## 6.4 Report Management Module

This module generates financial information about projects.

Main operations:

- Calculate Total Project Value.
- Calculate Total Received Amount.
- Calculate Pending Amount.

The ReportManager class uses ProjectManager and PaymentManager to calculate financial details.

## 6.5 Supporting Components

**Main.java:** Controls application execution and displays the main menu.

**BaseRecord.java:** Provides a common abstract parent class for Client, Project, and Payment.

**Interfaces:** ClientOperations, ProjectOperations, and PaymentOperations define the operations that their respective manager classes must implement.

**FileManager.java:** Saves and loads records from the three text files.

---

# 7. Project Folder Structure

```text
Freelancer_Project_Payment/
│
├── src/
│   └── freelancerpayment/
│       │
│       ├── Main.java
│       │
│       ├── Client.java
│       ├── Project.java
│       ├── Payment.java
│       ├── BaseRecord.java
│       │
│       ├── ClientOperations.java
│       ├── ProjectOperations.java
│       ├── PaymentOperations.java
│       │
│       ├── ClientManager.java
│       ├── ProjectManager.java
│       ├── PaymentManager.java
│       ├── ReportManager.java
│       │
│       └── FileManager.java
│
├── clients.txt
├── projects.txt
├── payments.txt
│
├── .project
├── .classpath
└── .gitignore
```

The project is organized into separate Java classes to keep data representation, business operations, and file handling independent and manageable.

---

# 8. Development Methodology

The project follows a sequential development process.

1. **Requirement Analysis:** Identified the requirements for managing clients, projects, and payments.
2. **System Design:** Planned the application structure, classes, interfaces, and relationships.
3. **Class Development:** Created model classes for Client, Project, and Payment.
4. **Interface Development:** Defined operations for client, project, and payment management.
5. **Manager Development:** Implemented the business logic in separate manager classes.
6. **File Handling:** Implemented functionality to save and retrieve records using text files.
7. **Menu Development:** Created a console-based menu using the Main class.
8. **Testing:** Tested application operations and handled errors and invalid inputs.

---

# 9. Validation and Exception Handling

The application uses validation and exception handling to improve reliability.

### Input Validation

- Client IDs and Project IDs are checked when performing related operations.
- A project must be associated with an existing client.
- A payment must be associated with an existing project.
- Payment amount must be greater than zero.
- Total payments must not exceed the project's total amount.
- Duplicate Payment IDs are rejected.

### Exception Handling

The application uses Java exception handling to manage unexpected situations.

Examples include:

- `IOException`: Handles file input/output errors.
- `FileNotFoundException`: Handles cases where a text file is not found.
- `NumberFormatException`: Handles invalid numeric values while loading records from files.

The FileManager class uses try-catch blocks to handle file-related exceptions and invalid stored records.

---

# 10. Testing

Testing is performed to verify that the application works as expected.

## 10.1 Test Cases

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC01 | Add a client with valid details | Client is added successfully. |
| TC02 | View registered clients | All available clients are displayed. |
| TC03 | Search for an existing client | Matching client details are displayed. |
| TC04 | Delete an existing client | Client record is deleted. |
| TC05 | Add a project for an existing client | Project is added successfully. |
| TC06 | Add a project for a non-existing client | Project addition is rejected. |
| TC07 | Search for an existing project | Matching project details are displayed. |
| TC08 | Update project status | Project status is updated. |
| TC09 | Record a valid payment | Payment is recorded successfully. |
| TC10 | Enter a payment amount greater than the remaining project amount | Payment is rejected. |
| TC11 | Enter a duplicate Payment ID | Duplicate payment is rejected. |
| TC12 | Generate a financial report | Total, received, and pending amounts are displayed. |
| TC13 | Save application records | Records are stored in text files. |
| TC14 | Restart the application | Previously saved records are loaded. |

## 10.2 Types of Testing

- **Functional Testing:** Verifies that each application feature works correctly.
- **Integration Testing:** Checks communication between manager classes and supporting classes.
- **Validation Testing:** Checks how the application handles invalid inputs.
- **File Handling Testing:** Verifies saving and loading of records.
- **Exception Testing:** Checks whether unexpected errors are handled appropriately.

---

# 11. Installation and Execution

## 11.1 Prerequisites

- Java Development Kit (JDK).
- Eclipse IDE.
- Git (optional, for version control).
- GitHub account (for hosting the project repository).

## 11.2 Steps to Run the Project

1. Install the JDK and Eclipse IDE.
2. Open Eclipse IDE.
3. Import the `Freelancer_Project_Payment` project into the workspace.
4. Ensure that the JDK is configured in the project's Build Path.
5. Open the `freelancerpayment` package.
6. Locate the `Main.java` file.
7. Right-click `Main.java`.
8. Select **Run As → Java Application**.
9. The main menu will appear in the Eclipse console.
10. Select the required menu option and follow the instructions displayed in the console.

## 11.3 Data Storage

The application uses the following text files in the project folder:

- `clients.txt`
- `projects.txt`
- `payments.txt`

The Save Data option stores the current records in these files. When the application starts, previously saved records can be loaded again.

---

# 12. Limitations

The current version has the following limitations:

- The application provides a console-based interface only.
- Data is stored in text files instead of a database.
- The application does not include user authentication or login functionality.
- The application is designed for basic individual freelancer record management.
- Online payment processing is not implemented.
- Advanced graphical reports and charts are not included.
- Multi-user access and cloud-based storage are not supported.

These limitations may be addressed in future versions.

---

# 13. Future Enhancements

The following features can be considered for future development:

1. Graphical User Interface (GUI).
2. Database connectivity for more structured data storage.
3. User login and authentication.
4. Client-wise and project-wise advanced reports.
5. Export reports to PDF or Excel.
6. Automatic payment reminders.
7. Search and filtering improvements.
8. Backup and restore functionality.
9. Improved project and payment tracking.

---

# 14. Conclusion

The Freelancer Project & Payment Management System demonstrates the practical implementation of Core Java concepts through a console-based application.

The project provides functionality for managing client records, projects, payments, and financial reports. It uses object-oriented programming concepts, interfaces, collections, iteration, exception handling, and file handling to organize and manage application data.

The application helps freelancers maintain their basic business records in an organized manner and provides a foundation for developing more advanced project and payment management systems in the future.

---

# 15. References

1. Oracle Java Documentation — https://docs.oracle.com/en/java/
2. Java Collections Framework — https://docs.oracle.com/javase/tutorial/collections/
3. Java I/O Documentation — https://docs.oracle.com/javase/tutorial/essential/io/
4. Eclipse IDE Documentation — https://help.eclipse.org/
5. Git Documentation — https://git-scm.com/doc
6. GitHub Documentation — https://docs.github.com/

---

*This documentation describes the current version of the Freelancer Project & Payment Management System. Update the implementation details, screenshots, test results, and other project information whenever the application is modified.*
