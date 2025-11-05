# Agata_Fietko ERD Summary

This repository contains an ERD modeled for `Agata_Fietko` in bigER syntax and a PlantUML file for visualization.

Files created:

- `university_model.erd` — bigER (`.erd`) model using Crow's Foot notation (entities, keys, relationships) for `Agata_Fietko`.
- `university_crowsfoot.puml` — PlantUML diagram for quick rendering of the ERD for `Agata_Fietko`.

Entities and primary keys:

- Student(student_id)
- Course(course_id)
- Instructor(instructor_id)
- Department(department_id)
- Enrollment(enrollment_id)

Foreign keys (represented as attributes):

- Course.department_id -> Department.department_id
- Course.instructor_id -> Instructor.instructor_id
- Enrollment.student_id -> Student.student_id
- Enrollment.course_id -> Course.course_id
- Instructor.department_id -> Department.department_id

Relationships (crow's foot cardinalities):

- Student 1 — 0..N Enrollment (one student can have many enrollments)
- Enrollment 0..N — 1 Course (an enrollment belongs to one course)
- Course 0..N — 1 Instructor (a course has one instructor; an instructor may teach many courses)
- Course 0..N — 1 Department (a course belongs to one department)
- Instructor 0..N — 1 Department (an instructor belongs to one department)

How to render the PlantUML file:

- In VS Code: install the PlantUML extension and open `university_crowsfoot.puml`.
- Using the PlantUML jar:

```bash
java -jar plantuml.jar university_crowsfoot.puml
```

Next steps:

- Validate the bigER syntax with the bigER extension if you use it in VS Code.
- Optionally generate SQL DDL from the model (we can add a DDL script).
- Normalize or extend the model (add CoursePrerequisites, Semester, Transcript, etc.).
