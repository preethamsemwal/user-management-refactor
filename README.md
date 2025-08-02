## Task 1: Code Refactoring Challenge

### Major Issues Identified
- Use of raw SQL queries with string interpolation, causing SQL injection vulnerability.
- Passwords stored in plaintext, risking security.
- No input validation or sanitation for API requests.
- API responses inconsistent, often returned as plain strings instead of JSON.
- Poor error handling and improper HTTP status codes.
- Global SQLite connection and cursor, not thread-safe.
- Entire code was in one file, lacking modularity.
- No automated tests included.

### Changes Made
- Refactored code into modules: `app.py` (routes), `db.py` (database handling), `models.py` (user logic).
- Used parameterized SQL queries to prevent SQL injection.
- Added input validation for user data.
- Passwords hashed with `bcrypt` before storing.
- Standardized API responses to JSON with proper HTTP status codes.
- Improved error handling with descriptive messages.
- Managed SQLite connections with context managers for thread safety.
- Added logging for key events like user creation and deletion.
- Wrote basic unit tests with `pytest` for critical endpoints.
- Updated README with setup and usage instructions.

### Assumptions and Trade-offs
- Continued using SQLite for simplicity, although production should use more robust DB.
- Basic authentication only, no session/token management (out of scope).
- Limited test coverage due to time constraints.
- Kept Flask to maintain compatibility with original code.

### Future Improvements
- Add JWT-based authentication.
- Use migrations tools (e.g., Alembic).
- Add pagination to user listings.
- Improve test coverage.
- Use environment variables for config.
- Containerize with Docker for easier deployment.

### AI Usage Disclosure
- Used ChatGPT to assist with refactoring and best practice suggestions.
- Reviewed and modified all AI-generated code.
