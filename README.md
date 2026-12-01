# Bookmarked — Full-Stack Book Tracking Application

Bookmarked is a full-stack web application I developed to manage
a personal book library, track reading activity, and maintain
database-backed reading statistics.

The application integrates a React frontend, Python Flask backend,
and SQLite relational database to support end-to-end CRUD operations,
REST API communication, database-level automation, and transaction
management.

I developed the application across the frontend, backend, and database
layers as my Arizona State University CSE 412 Database Management
final project in Spring 2025.

## Technical Highlights

- Developed a full-stack application integrating React, Python,
  Flask, and SQLite.
- Implemented REST API operations using GET, POST, PUT, and DELETE
  HTTP methods.
- Designed and implemented a relational database to manage book
  records and reading statistics.
- Implemented three row-level SQL triggers to automatically
  maintain read and unread totals.
- Incorporated explicit transaction handling, commits, rollbacks,
  and exception handling.
- Implemented frontend and backend input validation and
  parameterized SQL values.
- Used React hooks, state management, props, and callback functions
  to coordinate application behavior.
- Developed eight standalone SQL test scenarios demonstrating
  CRUD operations, aggregation, window functions, and conditional
  ordering.

## Technologies

| Category | Technologies and Concepts |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS |
| Backend | Python, Flask, Flask-CORS |
| Communication | REST API, HTTP, JSON, Fetch API |
| Database | SQLite, SQL |
| Frontend Concepts | React Hooks, State Management, Component Communication |
| Database Concepts | Relational Database Design, CRUD, Triggers, Constraints, Transactions, Window Functions |

## Application Features

Bookmarked allows users to:

- View and manage their personal book library.
- Add new books.
- Update existing book information.
- Delete books from the library.
- Search by title, author, or genre.
- Sort books by title, author, or genre.
- Expand individual books to view additional information.
- Track books that have been read.
- Track books currently being read.
- Track pre-ordered books.
- Track series membership and position within a series.
- View automatically updated library statistics.

## Application Interface

### Main Interface

The main interface combines the current library, reading statistics,
and forms for adding and updating book records within a single
application view.

![Bookmarked main interface](assets/Frontend-MainPage.jpg)

### Book Details

Users can expand individual books to view additional information,
including reading status, current-reading status, pre-order status,
and series information.

![Expanded book details](assets/Frontend-BookDetail.jpg)

### Adding Books

The Add Book workflow allows users to enter required book
information and optional reading and series details.

Input validation helps prevent incomplete or invalid information
from being submitted to the database.

Following a successful insertion, the library and associated
reading statistics are refreshed.

### Updating Books

Users can select an existing book from a dropdown menu to modify
its stored information.

The update form automatically populates the selected book's
current attributes, helping prevent users from accidentally
overwriting previously stored values.

Updated information is validated before being applied to the
database.

### Searching and Sorting

Users can search the library by title, author, or genre and
change the order in which books are displayed.

Searching and sorting are implemented within the React frontend
using JavaScript array and string operations.

## System Architecture

Bookmarked uses a three-layer application architecture that
separates user-interface behavior, backend request processing,
and persistent data management.

```mermaid
flowchart TD
    A["React Frontend"] <-->|HTTP Requests and JSON Responses| B["Python Flask Backend"]
    B <-->|SQL Queries and Transactions| C["SQLite Database"]
```

### Frontend

The React frontend is organized into functional components with
distinct responsibilities for displaying the library, managing
book forms, and presenting summary statistics.

Frontend implementation includes:

- Functional React components.
- State management using the useState hook.
- Data retrieval and refresh behavior using the useEffect hook.
- Component communication through props and callback functions.
- Controlled form inputs.
- Dynamic form population.
- Asynchronous HTTP requests using the Fetch API.
- Conditional rendering of additional book information.
- Client-side searching and sorting.
- User-facing validation and error messages.

Shared application state coordinates the retrieval of updated
book records and statistics following successful modifications.

### Backend

The Python Flask backend serves as the communication layer
between the React frontend and SQLite database.

Backend responsibilities include:

- Processing HTTP requests.
- Handling JSON request and response data.
- Validating user-supplied information.
- Retrieving existing book records.
- Creating, updating, and deleting book records.
- Retrieving library summary statistics.
- Managing database connections and transactions.
- Handling database errors and returning appropriate responses.

Reusable helper functions support database connectivity,
input validation, and record modification.

Flask-CORS enables communication between the React frontend
and Flask backend.

### Database

The SQLite relational database provides persistent storage
for book information and reading statistics.

Database responsibilities include:

- Storing book records and associated attributes.
- Enforcing required-field constraints.
- Supporting CRUD operations.
- Executing aggregate SQL queries.
- Maintaining read and unread counters through database triggers.
- Supporting transaction-based database modifications.

## REST API and CRUD Operations

The Flask backend exposes REST API operations that allow
the frontend to retrieve and modify application data.

| HTTP Method | Application Functionality |
| --- | --- |
| GET | Retrieve book records and library statistics |
| POST | Create new book records |
| PUT | Modify existing book information |
| DELETE | Remove book records |

The API uses JSON for communication between the frontend
and backend.

HTTP response status codes communicate successful operations,
invalid input, missing records, and database errors.

This implementation connects user-interface interactions
directly to backend application logic and relational
database operations.

## Database Design

The relational database is organized around two primary
responsibilities: storing individual book records and
maintaining reading summary statistics.

### Book Records

Book records contain information such as:

- Title, author, and genre.
- Read and unread status.
- Current-reading status.
- Pre-order status.
- Series membership.
- Position within a series.

Required-field constraints ensure that essential book
information is provided, while default values support
optional reading and series information.

### Reading Statistics

A separate database table maintains persistent summary
values representing the number of read and unread books.

These values are automatically synchronized with changes
to book records through row-level SQL triggers.

## Database Triggers and Automated Counter Management

One of the primary technical features of Bookmarked is the
implementation of three row-level SQL triggers to maintain
consistent reading statistics directly within the database.

The triggers execute following:

- INSERT operations.
- UPDATE operations.
- DELETE operations.

### Insert Trigger

When a new book is added, the database automatically
increments either the read or unread counter based on
the book's reading status.

### Update Trigger

When a book transitions between read and unread, the
database automatically adjusts both counters.

Conditional trigger execution prevents unnecessary
counter modifications when the reading status remains
unchanged.

### Delete Trigger

When a book is removed, the database automatically
decrements the appropriate counter based on the
deleted book's reading status.

Additional safeguards prevent counter values from
becoming negative.

### Database-Level Automation

The trigger implementation demonstrates several SQL
concepts, including:

- Row-level trigger execution.
- OLD and NEW row references.
- Conditional CASE expressions.
- Conditional trigger execution.
- Automatic maintenance of aggregate values.
- Database-level consistency.

Centralizing counter maintenance within the database
eliminates the need for the React frontend to calculate
read and unread totals independently.

It also helps maintain consistency between stored book
records and the summary statistics presented to users.

## Library Statistics

The application displays four database-backed summary
statistics.

| Statistic | Implementation |
| --- | --- |
| Total Books Read | Trigger-maintained database counter |
| Total Books Unread | Trigger-maintained database counter |
| Total Books Pre-Ordered | SQL aggregate query |
| Total Books Currently Reading | SQL aggregate query |

The application combines persistent, trigger-maintained
counter values with aggregate SQL queries executed when
statistics are requested.

Following successful book modifications, the frontend
retrieves updated statistics from the backend.

## Data Validation and Error Handling

The application incorporates validation and error-handling
mechanisms across the frontend, backend, and database layers.

### Frontend Validation

- Required-field validation.
- Validation of series information.
- Numeric input parsing.
- Book selection requirements for update operations.
- Confirmation before deleting book records.
- User-facing success and error messages.

### Backend Validation

- Required-field validation for book creation.
- Reusable text, boolean, and integer validation helpers
  for book updates.
- Default values for optional attributes.
- Verification that records exist before deletion.
- Exception handling for database operations.
- HTTP error responses for invalid input and database errors.

### Database Safeguards

- Primary key constraints.
- Automatically generated book identifiers.
- NOT NULL constraints for required information.
- Default values for optional attributes.
- Parameterized SQL values.
- Automated maintenance of dependent counter values.

These mechanisms help support data integrity and provide
feedback when application operations cannot be completed
successfully.

## Transaction Management and ACID Principles

I implemented explicit transaction handling for database
modification operations.

Transaction management includes:

- Explicit transaction initiation.
- Commits following successful SQL modifications.
- Rollbacks when SQL modifications fail.
- Exception handling for database errors.
- Database connection cleanup.

The project incorporates database mechanisms supporting
ACID principles:

| Principle | Application Implementation |
| --- | --- |
| Atomicity | Explicit transaction boundaries and rollback behavior for individual database modifications |
| Consistency | Database constraints, input validation, and automated counter maintenance |
| Isolation | SQLite transaction isolation mechanisms |
| Durability | Committing successful database modifications to persistent storage |

These mechanisms demonstrate how application-level validation,
transaction management, and relational database features work
together to support reliable data modification.

## SQL Testing and Advanced Queries

In addition to developing the full-stack application, I
created a standalone SQL script containing database
initialization logic, sample data, and eight SQL test scenarios.

The script allows database operations and SQL behavior to
be examined independently of the React frontend and
Flask backend.

The SQL scenarios demonstrate:

- Data retrieval and filtering.
- Insertion, modification, and deletion of records.
- Aggregate functions.
- Grouping and ordering.
- Conditional SQL expressions.
- SQL window functions.
- Ranking grouped data.
- Conditional ordering based on record attributes.

The advanced queries demonstrate the ability to perform
more complex data analysis and organization directly
within a relational database, beyond the application's
standard CRUD operations.

## Full-Stack Application Workflow

A typical book modification follows this workflow:

1. The user performs an action through the React interface.
2. The frontend sends an HTTP request to the Flask backend.
3. The backend processes and validates the supplied information.
4. The backend executes the corresponding SQL operation.
5. Database triggers update dependent counter values when necessary.
6. The SQL modification is committed or rolled back.
7. The backend returns an HTTP response.
8. Following a successful response, the frontend retrieves
   updated book records and library statistics.

This workflow demonstrates integration between user-interface
components, backend application logic, and relational database
operations.

## Engineering Skills Demonstrated

### Frontend Development

- React component development.
- React hooks and state management.
- Component communication.
- Controlled forms and dynamic user interfaces.
- Asynchronous HTTP requests.
- Client-side searching and sorting.
- Input validation and user feedback.

### Backend Development

- Python application development.
- Flask REST API development.
- HTTP request and response handling.
- JSON communication.
- Reusable helper functions.
- Input validation.
- Exception and error handling.
- Database connectivity.

### Database Development

- Relational database design.
- SQL and CRUD operations.
- Database constraints.
- Parameterized SQL values.
- Row-level database triggers.
- Automated counter management.
- Transaction management.
- ACID principles.
- Aggregate SQL queries.
- SQL window functions.
- Conditional SQL expressions.
- Standalone SQL testing.

### Software Engineering

- End-to-end application development.
- Separation of application responsibilities.
- Component-based architecture.
- Frontend, backend, and database integration.
- Reusable application logic.
- Data integrity and consistency.
- Translating application requirements into functional software.

## Project Information

| Category | Details |
| --- | --- |
| University | Arizona State University |
| Course | CSE 412 — Database Management |
| Semester | Spring 2025 |
| Project Type | Individual Final Course Project |
| Application Type | Full-Stack Database-Backed Web Application |
| Development Scope | Frontend, Backend, and Database |

## Source Code Availability

The original source code and academic deliverables remain
private because this application was developed as university
coursework.

This public repository documents the application's functionality,
technologies, architecture, engineering decisions, and technical
accomplishments without publishing the original coursework
solution.
