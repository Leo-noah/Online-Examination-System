# Local Demonstration Guide

This walkthrough presents the Online Examination System as a learning
and portfolio prototype.

## 1. Prepare the application

Follow the root README to:

1. Start Apache and MySQL/MariaDB.
2. Import schema.sql into an empty demonstration database.
3. Configure database access.
4. Open the application locally.

For the documented XAMPP directory layout:

```text
http://localhost/uit-php/online_exam_system/login.php
```

Adjust the URL if your installation directory is different.

## 2. Prepare demonstration accounts

Create three separate accounts:

| Role | Suggested display name |
|---|---|
| Admin | Demo Administrator |
| Teacher | Demo Teacher |
| Student | Demo Student |

The current registration form requires Gmail-format addresses.
Use accounts you control.

Assign roles and approval states through the documented local setup
and admin workflow.

Do not publish passwords or use real student records.

## 3. Prepare demonstration content

Suggested content:

- Department: Information Technology.
- Course: Introduction to Programming.
- Exam: Programming Fundamentals Demo.
- Duration: 10 minutes.
- Two multiple-choice questions.
- One true/false question.
- One short-answer question.
- One long-answer question.

Use a small question set so expected scores can be calculated manually.

Configure the course, schedule and access settings so the demonstration
student is eligible to take the exam.

## 4. Demonstrate the admin workflow

Log in as the administrator.

Show:

1. Department and course management.
2. User approval or access management.
3. Teacher/student role and course relationships.

Explain which settings control access to the demonstration exam.

Log out before switching roles, or use separate browser profiles.

## 5. Demonstrate the teacher workflow

Log in as the teacher.

Show:

1. Creating the demonstration exam.
2. Setting the course, schedule and duration.
3. Adding supported question types.
4. Configuring correct answers and marks.
5. Checking the saved questions.
6. Making the exam available through the implemented access settings.

This demonstration does not require question images or an AI helper.

## 6. Demonstrate the student workflow

Log in as the demonstration student.

Show:

1. Viewing available exams.
2. Opening the eligible exam.
3. Starting the attempt.
4. Navigating questions and entering answers.
5. Submitting the exam.
6. Viewing available results.

Use a mixture of correct, incorrect and written answers to make the
grading workflow visible.

If demonstrating fullscreen or tab-switch handling, explain that these
are browser-side controls, not proof of cheating prevention.

## 7. Demonstrate grading and feedback

Return to the teacher account.

1. Open the student's submission.
2. Review objective-question scores.
3. Grade written answers.
4. Add feedback.
5. Save the result.
6. Configure answer-detail visibility if demonstrating that feature.

Return to the student account and show the permitted results and feedback.

Compare the total with the manually calculated expected score.
Record discrepancies as defects.

## 8. Explain the implementation

Briefly describe:

- PHP handling server-side requests.
- MySQL storing users, exams, questions and submissions.
- Separate admin, teacher and student workflows.
- Automatic objective marking and teacher-reviewed written answers.
- Frontend styles and scripts used by the application.

Distinguish implemented functionality from planned improvements.

## 9. Finish the demonstration

1. Log out.
2. Keep the demonstration database separate from real records.
3. Record the repository commit and environment used.
4. Document any failures encountered.
5. Update docs/TESTING.md with the checks actually performed.

## Current limitations

Refer to the root README for known limitations.

This walkthrough is not evidence that every feature has passed testing.
Only describe checks as successful after performing them.

The project remains a learning prototype until authorization, timing,
grading and other relevant issues have been resolved and verified.
