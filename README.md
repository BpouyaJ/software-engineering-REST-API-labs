# Software Engineering REST API Labs

This repository contains Software Engineering coursework labs focused on backend development, REST API design, CRUD operations, JSON-based communication, request validation, and basic software architecture concepts.

The project was created as part of my Software Engineering studies and demonstrates practical experience with designing and implementing backend API functionality.

---

## Project Overview

The main goal of this coursework project was to practice building backend services using REST principles.

The labs focus on:

* designing API endpoints
* handling HTTP requests and responses
* working with JSON data
* implementing CRUD operations
* validating user input
* returning meaningful HTTP status codes
* structuring backend code in a maintainable way
* testing API behavior with sample requests

---

## Key Concepts Practiced

### REST API Design

The project applies core REST concepts such as:

* `GET` for reading resources
* `POST` for creating resources
* `PUT` / `PATCH` for updating resources
* `DELETE` for removing resources
* route-based resource access
* stateless client-server communication

---

### CRUD Operations

The labs include backend operations for managing resources through standard CRUD functionality:

```text
Create
Read
Update
Delete
```

These operations are implemented through API endpoints and JSON request/response bodies.

---

### JSON Request and Response Handling

The project practices receiving structured JSON data from clients and returning JSON responses from the backend.

Example concept:

```json
{
  "id": 1,
  "name": "Example Resource",
  "status": "active"
}
```

---

### Validation and Error Handling

The labs include validation for common backend error cases, such as:

* missing required fields
* invalid input values
* invalid resource IDs
* resources not found
* incorrect request formats

The API returns appropriate HTTP status codes such as:

```text
200 OK
201 Created
400 Bad Request
404 Not Found
500 Internal Server Error
```

---

## Technical Skills Demonstrated

* REST API development
* HTTP methods and status codes
* JSON request/response handling
* CRUD backend logic
* request validation
* basic error handling
* modular backend structure
* Git version control
* debugging and endpoint testing

---

## Repository Structure

The repository may include multiple lab folders or implementations depending on the coursework structure.

Example structure:

```text
software-engineering-rest-api-labs/
  lab-01/
  lab-02/
  lab-03/
  README.md
```

Each lab contains source code and related files for a specific Software Engineering exercise.

---

## How to Run

The exact run command depends on the lab implementation and programming language used.

General workflow:

```text
1. Open the lab folder
2. Install required dependencies if needed
3. Start the backend application
4. Test the API endpoints using a browser, PowerShell, Postman, or another API client
```

Example API test with PowerShell:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/resources" -Method Get
```

---

## What I Learned

Through these labs, I practiced how backend APIs are designed and implemented in a structured way.

The most important learning outcomes were:

* understanding REST API principles
* designing clear backend routes
* handling JSON data
* validating input before processing
* returning meaningful HTTP responses
* separating backend responsibilities
* using Git for version control
* debugging and testing API behavior

---

## Relevance

This coursework is relevant to backend development roles because it demonstrates practical experience with REST APIs, HTTP communication, validation, and structured software development.

It also provides a foundation for larger backend projects such as my Go/MySQL adtech project, where I applied similar REST API and validation concepts in a more complete backend system.
