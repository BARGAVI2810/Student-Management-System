# Student Management System

This is a console-based Student Management System developed using Java and MySQL.

## Project Objective

The objective of this project is to manage student records using basic CRUD operations.

CRUD means:

- Create
- Read
- Update
- Delete

## Features

- Add Student
- View All Students
- Search Student by ID
- Update Student Details
- Delete Student
- Menu-driven console interface

## Technologies Used

- Java
- MySQL
- JDBC
- IntelliJ IDEA
- MySQL Workbench

## Database Details

Database Name:

studentdb

Table Name:

students

Table Fields:

- student_id
- name
- age
- gender
- department
- email
- phone

## How to Run the Project

1. Open the project in IntelliJ IDEA.
2. Make sure MySQL Server is running.
3. Add MySQL Connector/J to the project libraries.
4. Create the database and table using `database.sql`.
5. Update the MySQL username and password in `DBConnection.java`.
6. Run `Main.java`.

## Package Structure

```text
src
├── com.sms
│   └── Main.java
├── dao
│   └── StudentDAO.java
└── database
    └── DBConnection.java
