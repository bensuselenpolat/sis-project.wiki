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

## December 5, 2026 - Additional Progress

### Completed Tasks

- Created the `.env.example` file.
- Updated `start.sh` to use environment variables.
- Updated the `stop.sh` script.
- Created the `status.sh` script.
- Created and merged Pull Requests #12 and #13.
- Completed two more self-reviews.
- Updated Issues #7 and #8.
- Updated the project board.

### Testing

- ShellCheck tests passed.
- Tested different database names and usernames.
- Tested the stop script multiple times.
- Checked that the database volume was not deleted.
- Tested the status script while PostgreSQL was running and stopped.
- Restarted PostgreSQL successfully.

### What I Learned

- How to use environment variables in Bash.
- How to stop and remove Docker containers.
- How to check container, network and volume status.
- How to protect database data when stopping the system.

### Next Steps

- Complete the application container integration.
- Create the reset and push scripts.
- Improve error handling.
- Push the application image to Docker Hub.
- Complete the remaining tests.

### Daily Progress

- 5 commits
- 3 merged pull requests
- 3 self-reviews


## December 7, 2026

### Completed Tasks

- Created the `.dockerignore` file.
- Updated the `start.sh` script.
- Built and started the C++ application container.
- Connected both containers to the same bridge network.
- Added environment variables to the application container.
- Added trap and cleanup for startup errors.
- Created a public Docker Hub repository.
- Pushed the initial application image to Docker Hub.
- Updated README.md with Docker instructions.
- Created and merged Pull Request #14.
- Completed a self-review.
- Updated issues and the project board.

### Testing

- Docker build completed successfully.
- Both containers started successfully.
- Network communication test passed.
- Environment variables were checked.
- Repeated startup test passed.
- Start, stop and status scripts worked correctly.
- Database volume was preserved.
- Error and cleanup test passed.
- ShellCheck tests passed.
- Docker Hub push and pull tests passed.
- Public Docker Hub access was verified.

### Problems and Solutions

- The Ubuntu system date was incorrect. Restarted the time synchronization service.
- The C++ application closed after printing its message. Used a running container and docker exec to run the application.
- Tested a startup error in a separate test environment. The cleanup function removed the test containers and network without deleting the database volume.

### What I Learned

- How to connect two Docker containers.
- How to use trap in Bash scripts.
- How to handle startup errors.
- How to build, tag, push and pull Docker images.
- How to publish an image on Docker Hub.

### Docker Hub

https://hub.docker.com/r/bensuselenpolat/sis-project-app

The initial image supports Linux ARM64.

### Daily Progress

- 4 commits
- 1 merged pull request
- 1 self-review

### Week 2 Total Progress

- 9 commits
- 4 merged pull requests
- 4 self-reviews
- Initial Docker Hub image published

### Next Steps

- Implement the C++ database connection using libpqxx.
- Implement CRUD operations.
- Complete reset.sh and push.sh.
- Add input validation and logging.
- Complete unit and integration tests.
- Set up GitHub Actions CI.
- Complete final documentation.