# System Architecture

## Overview

The Student Information System uses a container-based
architecture that separates the C++ application from
the PostgreSQL database.

## Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[Command Line Interface]
    B --> C[C++ Application - sis-app]
    C -->|libpqxx| D[PostgreSQL - sis-postgres]
    D --> E[Persistent Volume - sis-pgdata]
    F[Bash Management Scripts] --> C
    F --> D
```

## Docker Components

| Component | Name | Responsibility |
|---|---|---|
| Application | sis-app | Execute student management commands |
| Database | sis-postgres | Store student records |
| Network | sis-network | Container communication |
| Volume | sis-pgdata | Persistent database storage |

## Application Layer

The application is implemented using C++17 and compiled
using CMake.

Its responsibilities include:

- Processing command-line arguments
- Validating student information
- Executing CRUD operations
- Managing database transactions
- Handling errors
- Logging application events

## Database Layer

PostgreSQL stores student records in the students table.

The application communicates with PostgreSQL through
the libpqxx library using parameterized SQL queries.

## Network Configuration

Both containers communicate through a dedicated
Docker bridge network named sis-network.

The application connects to the database using
the container hostname sis-postgres and port 5432.

## Persistent Storage

The sis-pgdata volume preserves database records
when containers are stopped and recreated.

Data persistence was verified by creating a student,
restarting the system and retrieving the same record.

## Container Lifecycle

| Script | Responsibility |
|---|---|
| start.sh | Initialize and start the system |
| stop.sh | Remove containers and network |
| status.sh | Display resource availability |
| reset.sh | Reset storage after explicit confirmation |
| push.sh | Build and publish the application image |

## Design Decisions

Docker Compose is not used. Container orchestration
is implemented through Bash scripts to demonstrate
Linux system programming and automation concepts.
