# Student Information System (SIS)

## Project Overview

The Student Information System is a command-line application
developed as an individual term project for the System Programming
course at Fenerbahçe University.

The application manages student records using C++17 and
PostgreSQL within a containerized Docker environment.

## Project Status

- Version: v1.0
- Development: Completed
- Unit Tests: 10/10 passed
- Integration Checks: 10/10 passed
- GitHub Actions: Passed
- Milestones: 3/3 completed
- Project Board: 15/15 completed

## Features

- Student CRUD operations
- Partial student updates
- Input validation
- Transaction management
- Parameterized SQL queries
- Error handling and timestamped logging
- Persistent database storage
- Automated container management
- Continuous integration

## Technologies

| Technology | Purpose |
|---|---|
| C++17 | Application development |
| PostgreSQL | Database management |
| libpqxx | Database connectivity |
| Docker | Containerization |
| Bash | System automation |
| CMake | Build management |
| Git and GitHub | Version control |
| GitHub Actions | Continuous integration |
| ShellCheck | Bash static analysis |
| Ubuntu 24.04 LTS | Development environment |

## Weekly Progress

- [[Week 1 - Project Setup]]
- [[Week 2 - Docker and Bash]]
- [[Week 3 - Implementation and Final Delivery]]

## System Architecture

The application uses two Docker containers:

- sis-app — C++ application container
- sis-postgres — PostgreSQL database container

Both containers communicate through the sis-network
Docker bridge network.

Database records are stored in the sis-pgdata persistent
volume.

Docker Compose is not used.

## Development Workflow

The project follows a branch-based development workflow.

- main — Final release
- develop — Feature integration
- feature branches — Individual development tasks

Development progress was tracked using GitHub Issues,
Pull Requests, Milestones and GitHub Projects.

## Project Documentation

- [README](https://github.com/bensuselenpolat/sis-project/blob/main/README.md)
- [Installation Guide](https://github.com/bensuselenpolat/sis-project/blob/main/INSTALL.md)
- [User Manual](https://github.com/bensuselenpolat/sis-project/blob/main/MANUAL.md)

## Project Links

- [GitHub Repository](https://github.com/bensuselenpolat/sis-project)
- [Docker Hub](https://hub.docker.com/r/bensuselenpolat/sis-project-app)
- [GitHub Actions](https://github.com/bensuselenpolat/sis-project/actions)
- [Release v1.0](https://github.com/bensuselenpolat/sis-project/releases/tag/v1.0)
- [Milestones](https://github.com/bensuselenpolat/sis-project/milestones?state=closed)

## Author

Bensu Selen Polat

Department of Computer Engineering

Fenerbahçe University