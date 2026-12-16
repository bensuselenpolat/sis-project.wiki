# Testing and Validation

## Testing Strategy

The Student Information System was tested using unit tests,
integration tests, manual functional tests and continuous
integration.

## 1. Unit Testing

Unit tests verify input validation functions independently
of the database.

The tests are executed using CTest.

```bash
sudo docker exec sis-app ctest \
  --test-dir /app/build \
  -R ValidationTest \
  --no-tests=error \
  --output-on-failure
```

### Results

- Total tests: 10
- Passed: 10
- Failed: 0
- Success rate: 100%

## 2. Integration Testing

Integration tests verify communication between the C++
application and the PostgreSQL database.

```bash
sudo bash tests/test_integration.sh
```

**Warning:** Run integration tests only against a test
database. The script removes records with ID 987654321
during cleanup.

### Test Results

| Test Case | Result |
|---|---|
| Add student | Passed |
| List student | Passed |
| Partial update | Passed |
| Updated email verification | Passed |
| Unchanged name verification | Passed |
| Duplicate ID rejection | Passed |
| Invalid email rejection | Passed |
| Failed update data preservation | Passed |
| Delete student | Passed |
| Deletion verification | Passed |

All 10 integration checks passed successfully.

## 3. Manual Testing

The following operations were verified manually:

- Student creation and listing
- Partial student updates
- Student deletion
- Database connectivity
- Container startup and shutdown
- Database reset and cancellation
- Persistent data storage

## 4. Data Persistence Testing

A student record was created and updated.

The system was stopped using stop.sh and restarted
using start.sh.

The student record and updated email address were
successfully retrieved after the restart.

This confirmed that the persistent Docker volume
preserved database records.

## 5. Bash Script Validation

All management scripts passed Bash syntax checks.

Static analysis was performed using ShellCheck.

```bash
shellcheck scripts/*.sh tests/*.sh
```

Result: Passed without warnings.

## 6. Continuous Integration

GitHub Actions automatically performs:

- Repository checkout
- ShellCheck analysis
- Test environment preparation
- Docker image build
- PostgreSQL initialization
- Unit testing
- Integration testing
- Container cleanup

The final workflow on the main branch passed successfully.

[GitHub Actions](https://github.com/bensuselenpolat/sis-project/actions)

## 7. Docker Hub Verification

The published v1.0 image was pulled from Docker Hub
and tested on Linux ARM64.

Database connectivity and all 10 validation unit
tests passed successfully.

The published image manifest includes both
AMD64 and ARM64 architectures.

## Final Results

| Category | Result |
|---|---|
| Unit Tests | 10/10 |
| Integration Checks | 10/10 |
| Manual CRUD Testing | Passed |
| Data Persistence | Passed |
| ShellCheck | Passed |
| GitHub Actions | Passed |
| Docker Hub Verification | Passed |

[[Home]]
