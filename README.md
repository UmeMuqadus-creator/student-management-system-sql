# Student Management System Sql Project

**Level:** Intermediate SQL Project  
**Description:** A relational database system for managing students, courses, instructors, enrollments, and grades. Includes sample data and intermediate-level queries for analysis.

```sql
CREATE DATABASE studentManagementDatabase;
USE studentManagementDatabase;
CREATE DATABASE → Creates a new database
USE → Selects the database for operations


CREATE TABLE students (
    studentId INT PRIMARY KEY AUTO_INCREMENT,
    studentName VARCHAR(50) NOT NULL,
    studentEmail VARCHAR(100) UNIQUE,
    studentDepartment VARCHAR(50)
);

CREATE TABLE courses (
    courseId INT PRIMARY KEY AUTO_INCREMENT,
    courseName VARCHAR(50) NOT NULL,
    courseCredits INT CHECK (courseCredits > 0)
);

CREATE TABLE instructors (
    instructorId INT PRIMARY KEY AUTO_INCREMENT,
    instructorName VARCHAR(50),
    instructorDepartment VARCHAR(50)
);

CREATE TABLE enrollments (
    enrollmentId INT PRIMARY KEY AUTO_INCREMENT,
    studentId INT,
    courseId INT,
    instructorId INT,
    enrollDate DATE,
    
    FOREIGN KEY (studentId) REFERENCES students(studentId),
    FOREIGN KEY (courseId) REFERENCES courses(courseId),
    FOREIGN KEY (instructorId) REFERENCES instructors(instructorId),
    
    UNIQUE (studentId, courseId)
);

CREATE TABLE results (
    resultId INT PRIMARY KEY AUTO_INCREMENT,
    enrollmentId INT,
    resultMarks INT CHECK (resultMarks BETWEEN 0 AND 100),
    resultGrade CHAR(2),
    
    FOREIGN KEY (enrollmentId) REFERENCES enrollments(enrollmentId)
);

INSERT INTO students (studentName, studentEmail, studentDepartment) VALUES
('Ali Khan', 'ali@gmail.com', 'CS'),
('Sara Ahmed', 'sara@gmail.com', 'IT'),
('Usman Tariq', 'usman@gmail.com', 'CS'),
('Ayesha Malik', 'ayesha@gmail.com', 'SE');

INSERT INTO courses (courseName, courseCredits) VALUES
('Database Systems', 3),
('Data Structures', 4),
('Operating Systems', 3),
('Mathematics', 2);

Instructors
INSERT INTO instructors (instructorName, instructorDepartment) VALUES
('Dr. Hassan', 'CS'),
('Dr. Fatima', 'IT');

Enrollments
INSERT INTO enrollments (studentId, courseId, instructorId, enrollDate) VALUES
(1, 1, 1, '2026-01-10'),
(1, 2, 1, '2026-01-10'),
(2, 1, 2, '2026-01-12'),
(3, 3, 1, '2026-01-15'),
(4, 2, 2, '2026-01-18');

Results
INSERT INTO results (enrollmentId, resultMarks, resultGrade) VALUES
(1, 85, 'A'),
(2, 78, 'B'),
(3, 90, 'A'),
(4, 60, 'C'),
(5, 45, 'F');

1️⃣ Student + Course + Grade ✅
SELECT s.studentName, c.courseName, r.resultGrade
FROM students s
JOIN enrollments e ON s.studentId = e.studentId
JOIN courses c ON e.courseId = c.courseId
JOIN results r ON e.enrollmentId = r.enrollmentId;

2️⃣ Students Not Enrolled ❗
SELECT studentName
FROM students
WHERE studentId NOT IN (
    SELECT studentId FROM enrollments
);

3️⃣ GPA Calculation ❗
SELECT 
    s.studentName,
    ROUND(AVG(
        CASE 
            WHEN r.resultGrade = 'A' THEN 4
            WHEN r.resultGrade = 'B' THEN 3
            WHEN r.resultGrade = 'C' THEN 2
            WHEN r.resultGrade = 'F' THEN 0
        END
    ),2) AS GPA
FROM students s
JOIN enrollments e ON s.studentId = e.studentId
JOIN results r ON e.enrollmentId = r.enrollmentId
GROUP BY s.studentName;

4️⃣ Rank Students ❗
SELECT 
    studentName,
    GPA,
    RANK() OVER (ORDER BY GPA DESC) AS rank_position
FROM (
    SELECT 
        s.studentName,
        AVG(
            CASE 
                WHEN r.resultGrade = 'A' THEN 4
                WHEN r.resultGrade = 'B' THEN 3
                WHEN r.resultGrade = 'C' THEN 2
                WHEN r.resultGrade = 'F' THEN 0
            END
        ) AS GPA
    FROM students s
    JOIN enrollments e ON s.studentId = e.studentId
    JOIN results r ON e.enrollmentId = r.enrollmentId
    GROUP BY s.studentName
) t;

5️⃣ Course Performance ❗
SELECT 
    c.courseName,
    AVG(r.resultMarks) AS avg_marks
FROM courses c
JOIN enrollments e ON c.courseId = e.courseId
JOIN results r ON e.enrollmentId = r.enrollmentId
GROUP BY c.courseName
ORDER BY avg_marks DESC;

6️⃣ Pass/Fail Count ❗
SELECT 
    c.courseName,
    SUM(CASE WHEN r.resultMarks >= 50 THEN 1 ELSE 0 END) AS passed,
    SUM(CASE WHEN r.resultMarks < 50 THEN 1 ELSE 0 END) AS failed
FROM courses c
JOIN enrollments e ON c.courseId = e.courseId
JOIN results r ON e.enrollmentId = r.enrollmentId
GROUP BY c.courseName;

7️⃣ Students Above Average ❗
SELECT s.studentName, r.resultMarks
FROM students s
JOIN enrollments e ON s.studentId = e.studentId
JOIN results r ON e.enrollmentId = r.enrollmentId
WHERE r.resultMarks > (
    SELECT AVG(resultMarks) FROM results
);

8️⃣ Top 3 Students ❗
SELECT 
    s.studentName,
    AVG(r.resultMarks) AS avg_marks
FROM students s
JOIN enrollments e ON s.studentId = e.studentId
JOIN results r ON e.enrollmentId = r.enrollmentId
GROUP BY s.studentName
ORDER BY avg_marks DESC
LIMIT 3;

⭐ Bonus: GPA View ❗
CREATE VIEW student_gpa AS
SELECT 
    s.studentId,
    s.studentName,
    ROUND(AVG(
        CASE 
            WHEN r.resultGrade = 'A' THEN 4
            WHEN r.resultGrade = 'B' THEN 3
            WHEN r.resultGrade = 'C' THEN 2
            WHEN r.resultGrade = 'F' THEN 0
        END
    ),2) AS GPA
FROM students s
JOIN enrollments e ON s.studentId = e.studentId
JOIN results r ON e.enrollmentId = r.enrollmentId
GROUP BY s.studentId, s.studentName;

## ✨ Project Highlights

* **Complete relational database design**
* **Real-world academic system simulation**
* **Intermediate SQL queries**
* **Data analysis using SQL**

---
**Real-world queries implemented**
