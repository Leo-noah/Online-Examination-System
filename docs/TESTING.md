# Manual Testing Guide

This guide covers the Online Examination System's main workflows.

It is a test plan, not a record of passed tests. Run the checks locally
and record the actual results.

## Test environment

Record:

- Date and repository commit.
- PHP version.
- MySQL/MariaDB version.
- Browser and version.
- Local installation path.
- Tester.

Use a separate demonstration database with fictional accounts and content.

## Preparation

1. Start Apache and MySQL/MariaDB.
2. Import schema.sql into an empty demonstration database.
3. Configure database access consistently across the application.
4. Create separate admin, teacher and student accounts.
5. Create a department and course.
6. Assign the relevant course/year relationships.
7. Confirm PHP errors can be inspected in local server logs.

Do not publish passwords, populated database dumps or personal information
with test results.

## Test cases

### Registration and login

| ID | Check | Expected result |
|---|---|---|
| AUTH-01 | Register with valid required fields | Account is created according to the approval workflow |
| AUTH-02 | Register an existing email or username | Duplicate registration is rejected clearly |
| AUTH-03 | Submit mismatched passwords | Registration is rejected |
| AUTH-04 | Log in with incorrect credentials | Access is denied |
| AUTH-05 | Log in with each role | User reaches the appropriate dashboard |
| AUTH-06 | Log out, then revisit a protected URL | Authentication is required again |
| AUTH-07 | Open a protected route without logging in | Access is denied without changing data |
| AUTH-08 | Open an admin route as a student or teacher | Access is denied without changing data |

### Admin workflow

| ID | Check | Expected result |
|---|---|---|
| ADMIN-01 | Create and edit a department | Changes are saved and displayed correctly |
| ADMIN-02 | Create and edit a course | Course information and relationships remain correct |
| ADMIN-03 | Update user role or approval state | Changes match the intended user only |
| ADMIN-04 | Submit invalid or duplicate values | Application handles them without corrupting data |

### Teacher workflow

| ID | Check | Expected result |
|---|---|---|
| TEACH-01 | Create an exam with valid settings | Exam is saved with the intended course, schedule and duration |
| TEACH-02 | Edit an exam | Saved values match the changes |
| TEACH-03 | Add each supported question type | Question text, answer and marks are stored correctly |
| TEACH-04 | Import supported question text | Imported questions match the intended numbering and types |
| TEACH-05 | Upload a permitted question image | Image is stored and displayed correctly |
| TEACH-06 | Submit an invalid upload | File is rejected without executing or exposing it |
| TEACH-07 | Access another teacher's exam or grading records | Unauthorized access and changes are denied |

### Student exam workflow

| ID | Check | Expected result |
|---|---|---|
| EXAM-01 | View available exams | Eligibility, schedule and access settings are respected |
| EXAM-02 | Open an unavailable exam by direct URL | Access is denied |
| EXAM-03 | Start an eligible exam | Correct questions and exam information appear |
| EXAM-04 | Submit answers normally | One intended attempt is recorded |
| EXAM-05 | Refresh during an exam | Refresh does not grant extra examination time |
| EXAM-06 | Submit twice or double-click submit | Duplicate attempts or duplicate marks are prevented |
| EXAM-07 | Submit after the deadline | Server applies the documented deadline policy |
| EXAM-08 | Request a retake without permission | Retake is rejected |
| EXAM-09 | Change submitted question or exam identifiers | Answers cannot be assigned to unauthorized questions or exams |

### Grading and results

Use a small exam with manually calculated expected scores.

| ID | Check | Expected result |
|---|---|---|
| MARK-01 | Submit known correct and incorrect objective answers | Automatic marks match the configured question marks |
| MARK-02 | Leave answers blank | Marks follow the documented unanswered-question policy |
| MARK-03 | Submit written answers | Teacher can review and grade them |
| MARK-04 | Enter negative or excessive manual marks | Invalid marks are rejected |
| MARK-05 | Save teacher feedback | Feedback remains attached to the correct submission |
| MARK-06 | View results as a student | Only that student's permitted results are visible |
| MARK-07 | Change a result identifier in the URL | Another student's result is not exposed |
| MARK-08 | Toggle answer-detail visibility | Students see details only when permitted |

## Browser-script checks

If fullscreen and tab-switch handling are enabled:

1. Start an exam.
2. Exit fullscreen once.
3. Switch tabs once.
4. Observe the warning, counter and submission behavior.
5. Confirm only the intended handler runs.

Check that shared JavaScript and inline JavaScript do not attach duplicate
handlers.

Browser-side restrictions do not establish cheating prevention and can
be bypassed. Important eligibility, timing and submission rules must be
checked on the server.

## Asset cleanup checks

After changing or removing shared assets:

- Open admin, teacher and student pages.
- Check the browser console and Network panel.
- Confirm no required files return 404.
- Check menus, modals, timers and question navigation.
- Upload and display a question image.
- Verify no PHP require/include error occurs.
- Confirm removed AI-helper controls and requests are no longer referenced.

## Existing limitations to verify

The project README identifies areas requiring further work, including:

- Authorization and teacher ownership checks.
- CSRF protection.
- Server-side timing and retake enforcement.
- Consistent grading.
- Upload validation.
- Session and login handling.

A failed check should be recorded as a defect, not removed from the plan.

## Results log

Complete after testing:

| Test ID | Status: PASS / FAIL / NOT RUN | Actual result | Evidence or issue |
|---|---|---|---|
| AUTH-01 | NOT RUN | | |
| EXAM-04 | NOT RUN | | |
| MARK-01 | NOT RUN | | |

Add rows for all checks performed.

Use fictional data in screenshots. Do not claim all tests passed unless
every listed test was actually run successfully.
