# Bookmarked — Full-Stack Book Tracking Application

Bookmarked is a full-stack web application I developed to manage
a personal book library, track reading activity, and maintain
database-backed reading statistics.

The application integrates a React frontend, Python Flask backend,
and SQLite relational database, supporting end-to-end CRUD
operations, REST API communication, database-level automation,
and transaction management.

I developed the application across the frontend, backend, and
database layers as my Arizona State University CSE 412 Database
Management final project in Spring 2025.

## Technical Highlights

- Developed a complete full-stack application using React,
  Python, Flask, and SQLite.
- Implemented five REST API operations using GET, POST, PUT,
  and DELETE HTTP methods.
- Designed and implemented a relational database schema.
- Developed three row-level SQL triggers to automatically
  maintain reading statistics.
- Implemented transaction handling with explicit commits
  and rollbacks.
- Used parameterized SQL values and application-level input
  validation.
- Implemented React state management, hooks, and component
  communication.
- Developed eight standalone SQL test scenarios, including
  aggregation, window functions, and conditional ordering.

## Technologies

| Category | Technologies and Concepts |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS |
| Backend | Python, Flask, Flask-CORS |
| Communication | REST API, HTTP, JSON, Fetch API |
| Database | SQLite, SQL |
| React Concepts | useState, useEffect, props, callbacks, controlled inputs |
| Database Concepts | CRUD, triggers, constraints, transactions, aggregation, window functions |

## Application Features

Bookmarked allows users to:

- View their personal book library.
- Add, update, and delete book records.
- Search by title, author, or genre.
- Sort books by title, author, or genre.
- Expand individual books to view additional information.
- Track finished books and books currently being read.
- Track pre-ordered books.
- Track series membership and position within a series.
- View automatically refreshed library statistics.

## Application Interface

### Main Interface

The main interface combines the current library, reading
statistics, and forms for adding and updating book records.

![Bookmarked main interface](assets/Frontend-MainPage.jpg)

### Expanded Book Details

Users can double-click individual books to display additional
information, including reading status, pre-order status, and
series information.

![Expanded book details](assets/Frontend-BookDetail.jpg)

### Adding and Updating Books

The Add Book form validates required fields and series
information before submitting a request to the backend.

The Update Book form allows users to select an existing book
from a dropdown menu and automatically populates the form
with its stored attributes.

Pre-populating the form helps prevent users from accidentally
overwriting existing values, particularly checkbox-based
reading and series statuses.

## System Architecture

The application separates user-interface behavior, backend
request processing, and persistent data management.

```mermaid
flowchart TD
    A["React Frontend"] <-->|HTTP / JSON| B["Python Flask REST API"]

    subgraph DB["SQLite Database"]
        C["Books Table"]
        D["SQL Triggers"]
        E["Counters Table"]

        C -->|INSERT / UPDATE / DELETE| D
        D --> E
    end

    B <-->|SQL Queries and CRUD| C
    B <-->|Read and Unread Totals| E
```

### Frontend

The React frontend is organized into functional components
with distinct responsibilities.

| Component | Responsibility |
| --- | --- |
| App | Parent component, shared refresh state, and application layout |
| BookList | Library display, searching, sorting, expanded details, and deletion |
| BookForm | Book creation and input validation |
| BookUpdateForm | Book selection, form pre-population, and record updates |
| Counters | Retrieval and display of library statistics |

I used React's useState and useEffect hooks to manage
component state and retrieve updated database-backed data.

Props and callback functions coordinate communication
between the parent and child components.

Following successful add, update, or delete operations,
the shared refresh state initiates retrieval of updated
book records and summary statistics.

Search and sorting functionality is implemented in the
frontend using JavaScript array and string operations.

### Backend

The Flask backend processes HTTP requests, validates
application inputs, executes SQL queries, and returns
JSON responses to the frontend.

The backend incorporates:

- REST API endpoint development.
- JSON request and response handling.
- Cross-origin communication using Flask-CORS.
- Reusable database connection and validation helpers.
- Parameterized SQL values.
- Explicit transaction handling.
- HTTP status codes and error responses.

## REST API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/books` | Retrieve all book records |
| POST | `/books` | Create a new book record |
| PUT | `/books/<id>` | Update supplied book attributes |
| DELETE | `/books/<id>` | Delete a book by its identifier |
| GET | `/counters` | Retrieve library summary statistics |

The API uses HTTP response status codes to communicate
successful operations, invalid input, missing records,
and database errors.

## Database Design

The SQLite database contains two primary tables:
`Books` and `Counters`.

### Books Table

Stores individual book records and their associated
reading and series information.

| Attribute | Type | Description |
| --- | --- | --- |
| bookID | INTEGER | Auto-incrementing primary key |
| title | TEXT | Required book title |
| author | TEXT | Required author name |
| genre | TEXT | Required book genre |
| isRead | BOOLEAN | Whether the book has been read |
| currentlyReading | BOOLEAN | Whether the book is currently being read |
| isPreOrder | BOOLEAN | Whether the book is pre-ordered |
| isSeries | BOOLEAN | Whether the book belongs to a series |
| numInSeries | INTEGER | Position within a series |

The title, author, and genre attributes use NOT NULL
constraints.

Optional reading and series status fields have default
values, and a series number of -1 represents an
unspecified series position.

### Counters Table

Maintains persistent summary values for read and unread
books.

| Attribute | Type | Description |
| --- | --- | --- |
| counterID | INTEGER | Primary key |
| totalRead | INTEGER | Number of books marked as read |
| totalUnread | INTEGER | Number of books marked as unread |

The counters are initialized to zero when creating an
empty application database.

## Database Triggers

One of the primary technical features of Bookmarked is
the implementation of three row-level SQL triggers that
maintain summary statistics directly within the database.

### AFTER INSERT

The insert trigger references the NEW row to determine
the reading status of the newly created book.

It increments either the read or unread counter.

### AFTER DELETE

The delete trigger references the OLD row to determine
the reading status of the removed book.

It decrements the appropriate counter and uses MAX()
to prevent negative counter values.

### AFTER UPDATE

The update trigger references both the OLD and NEW
rows to determine whether a book's read status has
changed.

It adjusts both counters when a book transitions
between read and unread.

A conditional WHEN clause prevents counter updates
when the reading status remains unchanged.

### Counter Behavior

| Operation | Read Counter | Unread Counter |
| --- | --- | --- |
| Insert read book | +1 | No change |
| Insert unread book | No change | +1 |
| Delete read book | -1 | No change |
| Delete unread book | No change | -1 |
| Change unread to read | +1 | -1 |
| Change read to unread | -1 | +1 |
| Update without changing read status | No change | No change |

The triggers demonstrate the use of:

- Row-level database automation.
- OLD and NEW row references.
- SQL CASE expressions.
- Conditional trigger execution.
- Aggregate counter maintenance.
- Database-level consistency.

Maintaining these counters within the database eliminates
the need for the React frontend to independently calculate
read and unread totals.

## Library Statistics

The application displays four summary statistics retrieved
through the `/counters` endpoint.

| Statistic | Implementation |
| --- | --- |
| Total Read | Trigger-maintained database counter |
| Total Unread | Trigger-maintained database counter |
| Total Pre-Ordered | SQL COUNT query |
| Total Currently Reading | SQL COUNT query |

This combines persistent, trigger-maintained summary values
with aggregate queries executed when statistics are requested.

## Data Validation and Error Handling

Validation is implemented across the frontend, backend,
and database layers.

### Frontend Validation

- Required inputs for title, author, and genre.
- Conditional series number requirements.
- Numeric parsing and validation of series information.
- Book selection requirements for update operations.
- Confirmation before deleting book records.
- User-facing success and error messages.

### Backend Validation

- Required-field validation for book creation.
- Reusable text, boolean, and integer validation helpers
  for book updates.
- Conversion of supported boolean representations.
- Default values for optional book attributes.
- Verification that a book exists before deletion.
- HTTP error responses for invalid input and database errors.

### Database Constraints

- Primary key constraints.
- Auto-incrementing book identifiers.
- NOT NULL constraints for required fields.
- Default values for optional attributes.
- Parameterized SQL values for CRUD operations.

## Transaction Management

I implemented explicit SQLite transaction handling for
database modifications using:

- BEGIN to initiate transactions.
- COMMIT following successful SQL modifications.
- ROLLBACK when SQL modifications fail.
- Exception handling for database errors.
- Connection cleanup using finally blocks.

Individual attribute updates are handled through a reusable
backend helper function.

The project demonstrates transaction management and
database mechanisms supporting ACID principles, including
atomicity, consistency, isolation, and durability.

## SQL Testing and Advanced Queries

In addition to the full-stack application, I developed a
standalone SQL script containing the database schema,
sample data, trigger definitions, and eight SQL test
scenarios.

The script can be executed independently of the React
frontend and Flask backend.

### CRUD Test Scenarios

Six scenarios demonstrate:

1. Retrieving the number of books by a particular author.
2. Updating reading status after finishing a book.
3. Deleting pre-ordered books.
4. Inserting a book using required information and default
   optional values.
5. Updating previously unspecified series information.
6. Retrieving book records grouped by title.

### Advanced SQL Queries

Two additional queries demonstrate more complex SQL concepts.

#### Genre Ranking

Uses COUNT(), GROUP BY, and the RANK() window function
to calculate the number of books within each genre and
rank genres by their book counts.

#### Conditional Book Ordering

Uses CASE expressions within an ORDER BY clause to:

- Display series books before standalone books.
- Organize series books by author and series number.
- Organize standalone books by title.

These scenarios demonstrate SQL capabilities beyond the
application's standard CRUD functionality.

## Application Workflow

A typical book modification follows this workflow:

1. The user interacts with a React component.
2. The frontend submits an HTTP request to Flask.
3. The backend processes and validates the supplied data.
4. The backend executes the corresponding SQL operation.
5. Database triggers update dependent counters when necessary.
6. The SQL transaction is committed or rolled back.
7. The backend returns an HTTP response.
8. Following a successful response, React retrieves updated
   book records and library statistics.

## Engineering Skills Demonstrated

### Full-Stack Development

- React component development.
- State management and React hooks.
- Controlled forms and dynamic user interfaces.
- REST API development.
- Python backend development.
- JSON serialization and HTTP communication.
- Frontend, backend, and database integration.

### Database Development

- Relational database design.
- SQL CRUD operations.
- Primary keys and database constraints.
- Row-level database triggers.
- Transaction management.
- Aggregate SQL queries.
- SQL window functions.
- Conditional SQL expressions.
- Database initialization.
- Standalone SQL testing.

### Software Engineering

- Separation of application responsibilities.
- Reusable helper functions.
- Input validation.
- Error and exception handling.
- Data integrity and consistency.
- Component-based application architecture.

## Project Information

| Category | Details |
| --- | --- |
| University | Arizona State University |
| Course | CSE 412 — Database Management |
| Semester | Spring 2025 |
| Project Type | Final Course Project |
| Application Type | Full-Stack Database-Backed Web Application |

## Source Code

The original source code remains private because this
application was developed as university coursework.

This public repository documents the application's
functionality, architecture, database design, implementation
decisions, and technical outcomes without publishing the
original course solution.
