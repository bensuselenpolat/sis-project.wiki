# Week 3 - Implementation and Final Delivery

## Weekly Objectives

The main objective of the third week was to complete
the C++ application, integrate PostgreSQL, automate
testing and prepare the final project release.

## Completed Tasks

### Database Integration

- Established PostgreSQL connectivity using libpqxx.
- Implemented environment-based database configuration.
- Implemented database schema initialization.
- Added transaction management and parameterized queries.

### Student Management

- Implemented student creation, listing, updating and deletion.
- Added partial update support.
- Implemented input validation.
- Added duplicate ID and missing record handling.
- Implemented timestamped logging and error handling.

### Bash Management Scripts

Completed and tested all five management scripts.

| Script | Purpose |
|---|---|
| start.sh | Start the application and database |
| stop.sh | Stop containers and preserve data |
| reset.sh | Reset the database with confirmation |
| status.sh | Display system status |
| push.sh | Build and publish Docker images |

### Automated Testing

| Test | Result |
|---|---|
| Unit tests | 10/10 passed |
| Integration checks | 10/10 passed |
| ShellCheck | Passed |
| Data persistence | Passed |
| Database reset | Passed |
| Docker Hub image verification | Passed |

### Continuous Integration

Implemented a GitHub Actions workflow that automatically
checks Bash scripts, builds the application and runs
unit and integration tests.

The final workflow on the main branch passed successfully.

### Docker Hub Publication

Published multi-platform Docker images supporting:

- linux/amd64
- linux/arm64

Release tags:

- latest
- v1.0

[Docker Hub Repository](https://hub.docker.com/r/bensuselenpolat/sis-project-app)

### Documentation

Completed the following documentation files:

- [README.md](https://github.com/bensuselenpolat/sis-project/blob/main/README.md)
- [INSTALL.md](https://github.com/bensuselenpolat/sis-project/blob/main/INSTALL.md)
- [MANUAL.md](https://github.com/bensuselenpolat/sis-project/blob/main/MANUAL.md)

## Challenges and Solutions

### Docker Build Failure

The Docker build initially failed because CMake required
test source files that were missing from the image.
The issue was resolved by including the tests directory
in the Dockerfile.

### GitHub Actions Compatibility

A Node.js deprecation warning was resolved by upgrading
the checkout action from v4 to v6.

### Cross-Platform Compatibility

Docker Buildx and QEMU were configured to build application
images for both AMD64 and ARM64 architectures.

## Final Project Status

- All 15 project board issues completed.
- All three milestones completed.
- Final development changes merged into main.
- GitHub Actions checks passed.
- Version v1.0 released.

[Final Pull Request #32](https://github.com/bensuselenpolat/sis-project/pull/32)

[GitHub Release v1.0](https://github.com/bensuselenpolat/sis-project/releases/tag/v1.0)

## Author

Bensu Selen Polat

Department of Computer Engineering

Fenerbahçe University