# Testing and Validation

## Purpose

Automated testing was introduced to verify that the enhancements implemented throughout CS-499 function correctly and remain maintainable.

The goal of testing was to validate software engineering improvements, database security enhancements, and algorithm functionality.

---

## PasswordUtils Tests

Validated:

- BCrypt hash generation
- Password verification
- Invalid password rejection
- Secure storage behavior

---

## SessionManager Tests

Validated:

- Session creation
- User persistence
- Session retrieval
- Logout functionality

---

## EventService Tests

Validated:

- User-specific event ownership
- Case-insensitive searching
- Search result filtering
- Event sorting

---

## AlertService Tests

Validated:

- Alert retrieval
- Alert prioritization
- Unread alert ordering
- Priority-based sorting

---

## Search Debouncing Enhancement

The final implementation introduced search debouncing.

Example:

0 ms: User enters "c"

200 ms: User enters "a"

400 ms: User enters "t"

Without debouncing:

c -> search
ca -> search
cat -> search

With debouncing:

c
ca
cat

Wait 500 ms

Search executes once.

Benefits:

- Reduced processing
- Fewer search executions
- Improved responsiveness
- Better user experience

---

## Test Results

[Automated Testing Results](../asset/test-results.jpg)

All automated tests completed successfully.
