# 🎓 Student Attendance and Performance Tracker

## 📌 Project Overview

The **Student Attendance and Performance Tracker** is a Database Management System (DBMS) project developed using SQL to efficiently manage student information, faculty details, course records, enrollments, attendance, assessments, and academic performance.

The project provides a structured database solution that helps educational institutions maintain student records, monitor attendance, and track academic results efficiently.

## 🎯 Objectives

- Maintain student and faculty information.
- Manage course details and faculty assignments.
- Track student course enrollments.
- Record and monitor student attendance.
- Manage assessments and examination details.
- Store and track students' academic marks.
- Establish relationships between database tables using primary and foreign keys.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Query Language:** SQL
- **Database Concepts:** DBMS, RDBMS, Primary Key, Foreign Key, Joins, Constraints
- **Database Design:** Entity Relationship Diagram (ER Diagram)

## 🗄️ Database Design

The database consists of seven main tables:

### 1. STUDENT
Stores student personal and academic information.

- student_id (Primary Key)
- student_name
- gender
- dob
- phone_number
- email
- department

### 2. FACULTY
Stores faculty information.

- faculty_id (Primary Key)
- faculty_name
- email
- phone_number

### 3. COURSE
Stores course details and faculty assignments.

- course_id (Primary Key)
- course_name
- credits
- semester
- faculty_id (Foreign Key)

### 4. ENROLLMENT
Maintains student course enrollment information.

- enrollment_id (Primary Key)
- student_id (Foreign Key)
- course_id (Foreign Key)
- academic_year

### 5. ATTENDANCE
Maintains student attendance records.

- attendance_id (Primary Key)
- enrollment_id (Foreign Key)
- attendance_date
- status

### 6. ASSESSMENT
Stores assessment details for each course.

- assessment_id (Primary Key)
- course_id (Foreign Key)
- assessment_type
- max_marks

### 7. MARKS
Stores student assessment performance.

- marks_id (Primary Key)
- assessment_id (Foreign Key)
- enrollment_id (Foreign Key)
- marks_obtained

## 🔗 Database Relationships

- One faculty member can handle multiple courses.
- One student can enroll in multiple courses.
- One course can have multiple student enrollments.
- One enrollment can have multiple attendance records.
- One course can have multiple assessments.
- One assessment can have multiple student marks records.
- One enrollment can have multiple marks records.

## ⚙️ Key Features

- Student information management.
- Faculty and course management.
- Student enrollment tracking.
- Attendance management.
- Assessment management.
- Academic marks management.
- Relational database structure with primary and foreign key relationships.

## 🚀 How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Execute the database and table creation scripts.
5. Insert sample records into the tables.
6. Execute SQL queries to retrieve and manage student information.
7. Use JOIN operations to retrieve related student, course, attendance, and marks information.

## 📚 SQL Concepts Demonstrated

- DDL (Data Definition Language)
- DML (Data Manipulation Language)
- DQL (Data Query Language)
- Primary Key and Foreign Key Constraints
- NOT NULL and UNIQUE Constraints
- SELECT, INSERT, UPDATE and DELETE
- WHERE, ORDER BY and GROUP BY
- Aggregate Functions
- SQL Joins
- Relational Database Design

## 🎓 Learning Outcomes

Through this project, I gained practical knowledge of:

- Designing relational database structures.
- Creating tables and defining relationships.
- Applying primary and foreign key constraints.
- Writing SQL queries for data management.
- Understanding database normalization concepts.
- Managing academic information using SQL.

## 👨‍💻 Author

**Dinesh K**

Aspiring Software Developer | Java | SQL | Full Stack Development

GitHub: [d7014543-a11y](https://github.com/d7014543-a11y)

---

⭐ If you find this project useful, consider giving it a star!
