# Troubleshooting

This page documents common issues encountered during
the development and testing of the Student Information
System and their solutions.

## 1. Docker Build Failure

### Problem

CMake configuration failed because the test source
files were missing from the Docker image.

### Cause

The Dockerfile did not copy the tests directory
into the application container.

### Solution

The following instruction was added to the Dockerfile.

```dockerfile
COPY tests/ ./tests/
```

The application image was rebuilt successfully.

Related pull request: [PR #24](https://github.com/bensuselenpolat/sis-project/pull/24)

## 2. PostgreSQL Version Consistency

### Problem

Using the latest PostgreSQL image could introduce
unexpected major version changes.

### Solution

The PostgreSQL major version was explicitly specified
to improve environment consistency.

```text
postgres:19
```

Related pull request: [PR #25](https://github.com/bensuselenpolat/sis-project/pull/25)

## 3. GitHub Actions Deprecation Warning

### Problem

GitHub Actions reported a Node.js 20 deprecation
warning for the checkout action.

### Solution

The checkout action was upgraded from v4 to v6
for Node.js 24 compatibility.

```yaml
- name: Checkout repository
  uses: actions/checkout@v6
```

The updated workflow completed successfully.

Related pull request: [PR #26](https://github.com/bensuselenpolat/sis-project/pull/26)

## 4. Docker Image Architecture Compatibility

### Problem

The development environment uses ARM64 architecture.
The initial Docker image supported only ARM64 systems.

### Solution

Docker Buildx and QEMU were configured to enable
multi-platform image builds.

Supported platforms:

- linux/amd64
- linux/arm64

The published image manifest was verified using:

```bash
docker buildx imagetools inspect \
  bensuselenpolat/sis-project-app:latest
```

## 5. Database Connection Issues

If the application cannot connect to PostgreSQL,
check the system status.

```bash
sudo bash scripts/status.sh
```

Verify that:

- Both containers are running.
- PostgreSQL is ready.
- The Docker network is available.
- Database credentials are correctly configured.
- The database hostname is sis-postgres.

## 6. Database Persistence

Stopping the system preserves the database volume.

```bash
sudo bash scripts/stop.sh
```

Check available volumes using:

```bash
sudo docker volume ls
```

The sis-pgdata volume should remain available.

## 7. Database Reset

The reset script permanently removes stored database
records and initializes a clean database.

An explicit RESET confirmation is required.

Any other response cancels the operation.

Important data should be backed up before performing
a database reset.

## 8. Docker Hub Authentication

Publishing an application image requires Docker Hub
authentication and repository write permission.

```bash
sudo docker login
```

Passwords and access tokens must never be committed
to the repository.

## Related Documentation

- [[System Architecture]]
- [[Testing and Validation]]
- [[Home]]
