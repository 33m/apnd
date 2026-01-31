# Test Coverage Analysis

## Current State

- **1 test file** (`test/apnd_test.rb`) with ~10 test methods
- **2 of 11 source files** have any test coverage
- Estimated **10-15%** code coverage

## Tested Components

| Component | Coverage | Notes |
|-----------|----------|-------|
| `Notification` | Partial | Constructor, parsing, hex token, byte string, payload validation |
| `Daemon::Protocol` | Partial | Single/multiple notification reception, invalid packets, newline edge case |

## Untested Components

### High Priority

1. **`Daemon::AppleConnection`** — SSL/TLS connection, certificate loading, connect/disconnect/reconnect/write. Most critical component with zero tests.
2. **`Daemon`** — run!, process_notifications!, queue processing, error handling (EPIPE, SSL errors), periodic timer. Error recovery logic has multiple rescue blocks that are untested.
3. **`Feedback`** — find_stale_devices, receive, feedback parsing. Entirely untested.
4. **`CLI`** — Option parsing, argument validation, push/daemon commands. 195 lines with zero coverage.

### Medium Priority

5. **`Notification#push!` / `#open_upstream_socket`** — Socket communication path is untested.
6. **`Settings`** — 206 lines of configuration management with no tests. Defaults, mass assignment, nested setting classes.
7. **Error handling** — InvalidNotificationHeader paths not fully exercised. Protocol unbind method has a "totally broken" comment.

### Low Priority

8. **`Version`**, **`ServerConnection`** — Trivial but untested.
9. **Notification edge cases** — nil values, empty strings, invalid tokens, boundary payload sizes.

## Missing Test Infrastructure

- No mocking framework for sockets/SSL
- No test fixtures for binary notification data
- No integration tests
- Single test file for entire project

## Recommended Improvements

1. Add socket/SSL mocks and test `AppleConnection` (connect, write, reconnect, error paths)
2. Test `Daemon#process_notifications!` with a stubbed Apple connection
3. Test `Feedback#receive` with mock socket data
4. Test `CLI` option parsing and argument validation
5. Test `Settings` defaults and mass assignment
6. Test `Notification#push!` with a mock upstream socket
7. Fix the "totally broken" Protocol#unbind and add regression tests
