# Bookmarked — Full-Stack Book Tracking Application

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

## Project Overview

Bookmarked is a full-stack web application designed to manage
a personal book library and maintain accurate reading statistics
through automated database operations.

The application integrates a React frontend, Python Flask backend,
and relational SQLite database to support book management,
searching, sorting, reading progress tracking, and automatically
updated summary statistics.

I independently developed the application across the frontend,
backend, and database layers as my Arizona State University
CSE 412 Database Management final project.

The project emphasizes full-stack integration, relational database
design, transaction management, data validation, and database-level
automation.

## Technical Highlights

- Developed a full-stack web application integrating React,
  Flask, and SQLite.
- Implemented end-to-end CRUD operations connecting the user
  interface, backend, and relational database.
- Designed a relational database schema to store book information,
  reading statuses, series details, and summary counters.
- Implemented row-level SQL triggers for INSERT, UPDATE, and
  DELETE operations to automatically maintain read and unread totals.
- Incorporated transaction handling, commit and rollback behavior,
  and input validation to support data integrity.
- Implemented search, sorting, and interactive book management
  workflows through a React frontend.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS |
| Backend | Python, Flask |
| Communication | REST-style HTTP requests |
| Database | SQLite, SQL |
| Database Concepts | Relational database design, row-level triggers, constraints, transactions |

## Application Features

- View and manage a personal book library.
- Add, update, and delete book records.
- Search and sort existing books.
- Track read and unread books.
- Track books currently being read.
- Track pre-ordered books.
- Manage series information and book order within a series.
- View automatically maintained read and unread totals.
- Validate required book information before database operations.

## Application Interface

### Main Library

The main interface displays the current book library alongside
summary statistics and forms for adding and updating records.

![Bookmarked main interface](assets/Frontend-MainPage.jpg)

### Book Details

Users can expand individual books to view additional information,
including reading status, pre-order status, and series information.

![Expanded book details](assets/Frontend-BookDetail.jpg)

### Adding and Updating Books

The application provides forms for creating new book records and
modifying existing records.

Required fields are validated before database operations, and
changes are reflected in the library and associated summary
statistics.

## System Architecture

The application is organized into three primary layers, separating
user-interface behavior, backend request handling, and persistent
data management.

```mermaid
flowchart TD
    A["React Frontend"] <-->|HTTP Requests and Responses| B["Python Flask Backend"]
    B <-->|SQL Operations and Results| C["SQLite Database"]
    C --> D["Book Records"]
    D -->|INSERT / UPDATE / DELETE| E["Database Triggers"]
    E --> F["Read and Unread Counters"]
```

### Frontend

The React frontend manages user interaction and application
presentation, including:

- Library display and expanded book details.
- Forms for creating and updating records.
- Search and sorting functionality.
- Reading status and series information.
- Display of database-backed summary statistics.
- Communication with the Flask backend.

### Backend

The Python Flask backend connects frontend requests to the
relational database and handles:

- HTTP request processing.
- Input validation.
- Database queries.
- Book creation, retrieval, updates, and deletion.
- Transaction management.
- Returning updated data to the frontend.

### Database

The SQLite database manages persistent book records and summary
counters while enforcing database-level constraints and maintaining
counter consistency through SQL triggers.

## Database Design

The relational database stores book information and maintains
summary statistics independently of the frontend.

Book records include:

| Attribute | Purpose |
| --- | --- |
| Title | Identifies the book |
| Author | Stores author information |
| Genre | Categorizes the book |
| Read Status | Indicates whether the book has been read |
| Currently Reading | Tracks books in progress |
| Pre-order Status | Identifies pre-ordered books |
| Series Status | Indicates whether the book belongs to a series |
| Number in Series | Tracks the book's position within a series |

A separate database structure maintains aggregate read and unread
book counts.

These values are automatically synchronized with changes to book
records through database triggers.

## Database Triggers and Automated Counter Management

One of the primary technical features of Bookmarked is the use
of row-level SQL triggers to maintain consistent summary statistics
directly within the database.

I implemented triggers that execute following:

- `INSERT` operations
- `UPDATE` operations
- `DELETE` operations

The triggers adjust the appropriate counters whenever book records
are created, modified, or removed.

| Database Operation | Read Counter | Unread Counter |
| --- | --- | --- |
| Insert a read book | +1 | No change |
| Insert an unread book | No change | +1 |
| Delete a read book | -1 | No change |
| Delete an unread book | No change | -1 |
| Update unread to read | +1 | -1 |
| Update read to unread | -1 | +1 |
| Update without changing read status | No change | No change |

Implementing this behavior at the database level eliminates the
need for the frontend to independently calculate read and unread
totals.

It also centralizes counter-maintenance logic within the database,
helping maintain consistency between stored book records and the
summary statistics presented to users.

## Data Integrity and Transaction Management

The application incorporates database-level and application-level
safeguards to support reliable data modification.

These include:

- Required-field constraints for core book information.
- Input validation before database operations.
- Transaction handling for data-modification operations.
- Commits following successful database operations.
- Rollbacks when database operations fail.
- Automated synchronization of dependent counter values.

Transaction management helps ensure that unsuccessful operations
do not leave partially applied changes in the database.

Database triggers further support consistency by maintaining
dependent summary values as book records change.

## End-to-End Application Workflow

A typical data-modification workflow follows these steps:

1. A user adds, updates, or deletes a book through the React
   interface.
2. The frontend sends the corresponding HTTP request to the
   Flask backend.
3. The backend processes the request and validates the supplied
   information.
4. The backend executes the appropriate SQL operation.
5. Database triggers update dependent counter values when
   necessary.
6. The transaction is committed following a successful operation
   or rolled back if the operation fails.
7. Updated application data is returned to the frontend and
   displayed to the user.

This workflow demonstrates integration between user-interface
components, backend request handling, relational database
operations, and database-level automation.

## Engineering Skills Demonstrated

### Full-Stack Development

- React-based frontend development.
- Python backend development with Flask.
- Frontend and backend integration.
- REST-style HTTP communication.
- End-to-end CRUD implementation.

### Database Development

- Relational database design.
- SQL queries and data-modification operations.
- Database constraints.
- Row-level database triggers.
- Automated counter management.
- Transaction management.
- Commit and rollback behavior.

### Software Engineering

- Separation of frontend, backend, and database responsibilities.
- Input validation.
- Data integrity and consistency.
- Integration across application layers.
- Translating application requirements into functional software.

## Project Information

| | |
| --- | --- |
| Institution | Arizona State University |
| Course | CSE 412 — Database Management |
| Project Type | Final Course Project |
| Development | Individual Full-Stack Application |
| Application Type | Database-Backed Web Application |

## Source Code Availability

The original source code remains private because this application
was developed as university coursework.

This public repository serves as a technical portfolio, documenting
the application's functionality, architecture, database design,
implementation decisions, and project outcomes without publishing
the original course solution.
