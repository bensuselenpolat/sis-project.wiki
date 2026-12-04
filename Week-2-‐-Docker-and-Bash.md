# Week 2 - Docker and Bash

## December 5, 2026

### Completed Tasks

- Created a new branch for PostgreSQL setup.
- Downloaded the PostgreSQL Docker image.
- Created a bridge network named `sis-network`.
- Created a persistent volume named `sis-pgdata`.
- Created the `.env` file for database settings.
- Created and started the PostgreSQL container.
- Updated the `start.sh` script.
- Tested the database connection.
- Created and merged Pull Request #11.
- Completed Issue #6 and updated the project board.

### Testing

- ShellCheck test passed.
- PostgreSQL started successfully.
- Database connection worked.
- The start script worked when I ran it multiple times.
- Database data was saved after removing and creating the container again.
- Tested the script with a new network and volume.
- Removed the temporary test files and containers.

### Problems and Solutions

**Problem 1:** The Ubuntu system date was incorrect.

**Solution:** I checked the system time with `timedatectl`. The system time was synchronized automatically.

**Problem 2:** PostgreSQL password authentication failed.

**Solution:** I changed the database password using the PostgreSQL command line and tested the connection again. The connection worked successfully.

### What I Learned

- How to create Docker networks and volumes.
- How to run a PostgreSQL container.
- How to keep database data after removing a container.
- How to use environment variables for database settings.
- How to automate Docker commands with Bash scripts.

### Next Steps

- Create the `.env.example` file.
- Complete the Bash management scripts.
- Build and run the application container.
- Improve error handling.
- Push the application image to Docker Hub.
- Continue testing and updating the documentation.