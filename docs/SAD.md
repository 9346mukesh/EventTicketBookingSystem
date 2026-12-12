# Software Architecture Document (SAD)
## Event Ticket Booking System

| Document Information | Details |
|---|---|
| Project Name | Event Ticket Booking System |
| Document | Software Architecture Document |
| Version | 1.0 |
| Status | Initial Baseline — incomplete, non-authoritative |
| Frontend | React + JavaScript |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migration Tool | Alembic |
| Backend Testing | Pytest + HTTPX |

---

## 1. Introduction

### 1.1 Purpose

This document describes the software architecture of the Event Ticket Booking System.

It defines the system structure, architectural approach, technology stack, application components, communication between layers, security approach, and testing architecture.

The architecture is designed to support maintainability, scalability, testability, and separation of responsibilities.

### 1.2 Project Scope

The system provides the following functionality:

- User registration and authentication.
- Role-based access control for USER and ADMIN.
- Event creation and management.
- Upcoming event listing and searching.
- Ticket booking and seat availability management.
- Booking history.
- Booking cancellation.
- Administrative event and seat management.

### 1.3 Architectural Goals

- Maintain a clear separation of responsibilities.
- Keep business logic independent of API routes.
- Enforce database-level integrity.
- Support automated testing at multiple levels.
- Follow Test-Driven Development (TDD).
- Provide secure authentication and authorization.
- Support future feature enhancements.

---

## 2. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | User interface |
| Programming Language | JavaScript | Frontend implementation |
| Styling | Tailwind CSS | Responsive UI |
| Backend | FastAPI | REST API development |
| Language | Python | Backend implementation |
| Validation | Pydantic | Request and response validation |
| ORM | SQLAlchemy | Database interaction |
| Database | PostgreSQL | Persistent data storage |
| Migration | Alembic | Database schema migrations |
| Authentication | JWT | Token-based authentication |
| Unit Testing | Pytest | Business logic testing |
| API Testing | HTTPX | API integration testing |
| Version Control | Git | Source code management |

---

## 3. Architectural Style

The application follows a **Layered Architecture**.

The backend is organized into five primary components:

1. Routers
2. Services
3. Repositories
4. Schemas
5. Models
6. Core (config/security)

The testing structure is independently organized into:

1. Unit Tests
2. Integration Tests
3. End-to-End Tests

### 3.1 High-Level System Architecture

```mermaid
flowchart TB
    U[User / Administrator]

    subgraph FE[Frontend - React + JavaScript]
        UI[Pages and Components]
        HOOKS[Hooks and State Management]
        API[API Service Layer]
    end

    subgraph BE[Backend - FastAPI]
        ROUTES[Routes]
        SCHEMAS[Pydantic Schemas]
        SERVICES[Business Services]
        MODELS[SQLAlchemy Models]
        CONFIG[Config and Security]
    end

    DB[(PostgreSQL Database)]

    U --> UI
    UI --> HOOKS
    HOOKS --> API
    API -->|HTTP / JSON / JWT| ROUTES
    ROUTES --> SCHEMAS
    ROUTES --> SERVICES
    SERVICES --> MODELS
    SERVICES --> CONFIG
    MODELS --> DB
```

---

## 4. Frontend Architecture

### 4.1 Frontend Responsibilities

The frontend provides the user interface for customers and administrators.

Responsibilities include:

- User registration and login.
- Displaying upcoming events.
- Event search and filtering.
- Ticket booking.
- Viewing personal bookings.
- Cancelling bookings.
- Administrative event management.

### 4.2 Frontend Structure

```text
frontend/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── common/
│   │   ├── events/
│   │   ├── bookings/
│   │   └── layout/
│   │
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── EventDetails.jsx
│   │   ├── MyBookings.jsx
│   │   └── AdminDashboard.jsx
│   │
│   ├── services/
│   │   ├── api.js
│   │   ├── authService.js
│   │   ├── eventService.js
│   │   └── bookingService.js
│   │
│   ├── hooks/
│   ├── routes/
│   ├── context/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
│
└── package.json
```

### 4.3 Frontend Design Principles

- Reusable components.
- Consistent API communication.
- Centralized API service layer.
- Consistent error handling.
- Protected routes based on authentication and role.
- Responsive design using Tailwind CSS.

---

## 5. Backend Architecture

### 5.1 Backend Responsibilities

The backend manages application business logic, authentication, authorization, data validation, and database operations.

### 5.2 Backend Project Structure

```text
backend/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── events.py
│   │   └── bookings.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── event_service.py
│   │   └── booking_service.py
│   │
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── user_repository.py
│   │   ├── event_repository.py
│   │   └── booking_repository.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── event.py
│   │   └── booking.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── event.py
│   │   └── booking.py
│   │
│   └── core/
│       ├── __init__.py
│       ├── settings.py
│       ├── database.py
│       └── security.py
│
├── tests/
├── alembic/
├── alembic.ini
├── requirements.txt
└── pytest.ini
```

### 5.3 Layer Responsibilities

#### Routers

- Define REST API endpoints.
- Receive HTTP requests.
- Validate request data through schemas.
- Invoke service methods.
- Return appropriate HTTP responses.

Routers must not contain business logic.

#### Services

- Implement application business rules.
- Coordinate database operations.
- Enforce booking and cancellation rules.
- Manage event operations.
- Handle transactional operations.

Services contain the core application logic.

#### Repositories

- Encapsulate database queries and row locking.
- Keep SQL/SQLAlchemy access out of routers.
- Return domain objects to services.

#### Schemas

- Validate incoming request data.
- Define API response structures.
- Enforce data types and validation rules.
- Prevent unintended exposure of sensitive fields.

Pydantic schemas are separate from SQLAlchemy database models.

#### Models

- Represent PostgreSQL database tables.
- Define columns and relationships.
- Map application objects to database records.

Database constraints remain authoritative for data integrity.

#### Core

- Manage environment variables.
- Configure PostgreSQL connections.
- Configure SQLAlchemy sessions.
- Manage JWT settings and password hashing.
- Provide shared application configuration.

---

## 6. Backend Request Flow

```mermaid
flowchart TD
    A[Client HTTP Request]
    B[FastAPI Route]
    C[Request Schema Validation]
    D[Authentication and Authorization]
    E[Service Layer]
    F[SQLAlchemy Model / Session]
    G[(PostgreSQL)]
    H[Response Schema]
    I[HTTP Response]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> F
    F --> E
    E --> H
    H --> I
```

Each request passes through the appropriate validation and security checks before business logic is executed.

---

## 7. Authentication and Authorization

### 7.1 Authentication

The application uses token-based authentication with JWT.

Authentication functionality includes:

- User registration.
- User login.
- Password hashing.
- JWT token generation.
- JWT token validation.
- Token expiration validation

---

> **Document status: INCOMPLETE / NON-AUTHORITATIVE.**
> This file is truncated at the end of §7.1. Remaining sections (authorization
> details, testing architecture, deployment, etc.) are not present. For
> authoritative requirements and schema, use [`RTM.md`](RTM.md) and
> [`DDD.md`](DDD.md). This file must not override them.