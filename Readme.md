# 🎓 Student Management System (Java + MySQL)

A simple **console-based Java application** to manage students with **MySQL database integration**.  
Features include adding students, viewing all students, and deleting students by ID.  
Built using **Java (IntelliJ IDEA)** and **MySQL Workbench** with JDBC connection.

---

## 📌 Features
- ➕ Add a new student
- 📋 View all students
- ❌ Delete a student by ID

---

## 🛠️ Requirements
- Java 8 or later
- IntelliJ IDEA (Community or Ultimate)
- MySQL Server + MySQL Workbench
- MySQL Connector/J (JDBC driver)

---

## ⚙️ Setup Instructions

### 1. Create the Database
Run the following SQL in **MySQL Workbench** (or import `schema.sql`):

```sql
CREATE DATABASE student_db;
USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    grade VARCHAR(10) NOT NULL
);
