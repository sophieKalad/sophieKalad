# SkillForge · A desktop learning platform

*Academic project · Java, Swing, JSON*

SkillForge connects course publishing, lesson progress, quizzes, and certificates in one desktop application.

## How a course moves through the system

| Role | Responsibilities |
| --- | --- |
| Instructor | Create courses, edit lessons, and review student progress |
| Administrator | Review pending courses and approve or reject them |
| Student | Enroll, complete lessons, take quizzes, and view certificates |

## When should a certificate be issued?

The certificate service checks that the student and course exist, that the course contains lessons, and that the student has completed every lesson. An empty course cannot earn a certificate.

When an eligible student requests a certificate again, the service looks up the existing certificate by course ID and returns it. This keeps the original record intact across repeated requests.

## Tracking progress

The analytics module computes average quiz scores and mean course progress across enrolled students. For example, if two students have completed 50% and 100% of the lessons, the dashboard metric is 75%. That is different from the share of students who have finished the course, which would be 50%.

Swing handles the interface. Java service classes implement the course rules, and a JSON persistence layer stores user and course records.
