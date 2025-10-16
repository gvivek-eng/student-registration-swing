# Student Registration System (Java Swing + MySQL)

This project is a simple student registration system built using **Java Swing** for the GUI and **MySQL** as the database.

## Features
- Add, update, delete student records
- Validate user input
- Store data in MySQL database

## Setup
1. Import the project into VS Code or any Java IDE.
2. Make sure MySQL server is running.
3. Update your DB credentials in `StudentRegistrationForm.java`.
4. Add `mysql-connector-j-9.4.0.jar` to your classpath.

## Database
```sql
CREATE DATABASE studentdb;
USE studentdb;
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    gender VARCHAR(10)
);
