# Land e-Forms Workflow System

Backend system for managing digital land e-form submissions with secure authentication,
multi-level approval workflows, and reliable data handling.

## Overview
The Land e-Forms Workflow System is a backend application designed to model real-world
administrative workflows used in large-scale public systems. The project focuses on
backend correctness, security, and scalability, and demonstrates how complex
approval-based processes can be implemented using clean and maintainable architecture.

The system exposes RESTful APIs that support form submission, status tracking, and
role-based approvals. Strong validation, structured error handling, and audit-friendly
design are emphasized throughout the implementation.

## Features
- RESTful APIs for end-to-end form lifecycle management
- JWT-based authentication with role-based access control (RBAC)
- Multi-level approval workflow with status transitions
- PostgreSQL schema design with indexing and optimized queries
- Redis integration for caching frequently accessed data
- Clean separation of Controller, Service, and Repository layers

## Tech Stack
- Java
- Spring Boot
- PostgreSQL
- Redis
- JWT, RBAC
- Git, Docker

## Architecture
Controller -> Service -> Repository
                     |
                 PostgreSQL
                     |
                   Redis

## Getting Started
### Prerequisites
- Java 17+
- Maven
- PostgreSQL
- Redis

### Run Locally
```
mvn spring-boot:run
```

## License
MIT
