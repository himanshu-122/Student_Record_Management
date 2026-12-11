# 🚀 Student Record Management System

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:06b6d4&height=220&section=header&text=Student%20Management%20System&fontSize=42&fontColor=ffffff&fontAlignY=35&animation=twinkling" width="100%"/>
</p>

<p align="center">
  **A Full-Stack Student Record Management Application**
  
  Java • JDBC • MySQL • HTML5 • CSS3 • JavaScript
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=openjdk"/>
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql"/>
  <img src="https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5"/>
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3"/>
  <img src="https://img.shields.io/badge/JavaScript-Logic-F7DF1E?style=for-the-badge&logo=javascript"/>
</p>

---

## 📌 About The Project

Student Record Management System is a full-stack web application designed to manage student information through an interactive dashboard.

The application uses Java for backend development, JDBC for database connectivity, and MySQL for storing student records. The frontend is developed using HTML, CSS, and JavaScript.

The main objective of this project is to make student record management easier, faster, and more organized.

### 🎯 Project Objectives

- Manage student information efficiently.
- Perform CRUD operations.
- Connect Java applications with MySQL.
- Understand frontend and backend integration.
- Practice Object-Oriented Programming concepts.
- Work with SQL queries and database management.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| ➕ Add Student | Add new student records |
| 📋 View Students | Display student information |
| 🔍 Search Student | Search records using student ID |
| ✏️ Update Student | Modify existing information |
| 🗑️ Delete Student | Remove student records |
| 📊 Dashboard | Display student statistics |

### 📊 Dashboard Highlights

- Total Students
- Average Marks
- Total Classes
- Student Records
- Search and Edit Options

---

## 🛠️ Technologies Used

### Backend
- Java
- JDBC
- Java HTTP Server
- JSON
- Object-Oriented Programming

### Frontend
- HTML5
- CSS3
- JavaScript
- Fetch API

### Database
- MySQL
- SQL
- Prepared Statements
- CRUD Operations

### Development Tools
- Visual Studio Code / IntelliJ IDEA
- MySQL Workbench
- Git
- GitHub

---

## 🧠 System Architecture

```text
                   USER
                     |
                     ▼
          ┌─────────────────────┐
          │      FRONTEND       │
          │                     │
          │   HTML / CSS / JS   │
          │                     │
          │     Dashboard       │
          │   Student Records   │
          └──────────┬──────────┘
                     |
                 Fetch API
                     |
                     ▼
          ┌─────────────────────┐
          │      BACKEND        │
          │                     │
          │        Java         │
          │     HTTP Server     │
          │      API Layer      │
          └──────────┬──────────┘
                     |
                    JDBC
                     |
                     ▼
          ┌─────────────────────┐
          │      DATABASE       │
          │                     │
          │       MySQL         │
          │                     │
          │      Students       │
          └─────────────────────┘
```

---

## 🔗 API Endpoints

The application provides REST-style endpoints for student record management.

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/students` | Get all students |
| POST | `/api/students` | Add a student |
| GET | `/api/students/{id}` | Search student |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

**Base URL:**

```text
http://localhost:8080/
```

**Example API:**

```text
http://localhost:8080/api/students
```

---

## 🗄️ Database Configuration

**Database Name:** `SMS`

**Table Name:** `students`

### Table Structure

| Column | Data Type | Description |
|---|---|---|
| studentId | INT | Unique student ID |
| name | VARCHAR(100) | Student name |
| age | INT | Student age |
| classNo | INT | Student class |
| marks | DOUBLE | Student marks |

### SQL Setup

Execute the following queries in MySQL Workbench:

```sql
CREATE DATABASE SMS;

USE SMS;

CREATE TABLE students (
    studentId INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    classNo INT NOT NULL,
    marks DOUBLE NOT NULL
);
```

---

## 📂 Project Structure

```text
Student-Record-Management-System/
│
├── Main.java
├── Student.java
├── StudentManager.java
├── DBconnection.java
│
├── html (1).html
│
├── Student Management Dashboard.png
├── Student Records.png
│
├── README.md
└── .gitignore
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone Repository

```bash
git clone https://github.com/himanshu-122/Student_Record_Management.git
```

```bash
cd Student_Record_Management
```

### 2. Create MySQL Database

Open MySQL Workbench and execute the SQL queries provided in the Database Configuration section.

### 3. Configure Database Connection

Open `DBconnection.java`.

Configure your local MySQL connection:

```java
private static final String URL =
        "jdbc:mysql://localhost:3306/SMS";

private static final String USER = "root";

private static final String PASSWORD =
        "YOUR_MYSQL_PASSWORD";
```

Use your own local MySQL credentials.

**Important:** Never upload your actual database password to GitHub.

### 4. Add MySQL Connector

Add MySQL Connector/J to the Java project classpath.

### 5. Run Application

Run:

```text
Main.java
```

The backend should start at:

```text
http://localhost:8080/
```

### 6. Open Application

Open your browser and visit:

```text
http://localhost:8080/
```

---

## 📸 Project Screenshots

### 🏠 Student Management Dashboard

![Student Management Dashboard](./Student%20Management%20Dashboard.png)

### 📋 Student Records

![Student Records](./Student%20Records.png)

---

## 🔄 CRUD Operations

CRUD stands for:

| Operation | Meaning |
|---|---|
| Create | Add new student records |
| Read | View student records |
| Update | Modify student information |
| Delete | Remove student records |

These operations help manage student information efficiently.

---

## 🎓 Skills Demonstrated

Through this project, I am practising and improving my knowledge of:

- Java Programming
- Object-Oriented Programming (OOP)
- JDBC Connectivity
- MySQL Database Management
- SQL Queries
- HTML5 and CSS3
- JavaScript
- API Integration
- Git and GitHub
- Full-Stack Application Development

---

## 🚀 Future Improvements

Some features that can be added in future versions:

- User Authentication
- Admin Login
- Advanced Search and Filtering
- Export Student Records to PDF
- Export Data to Excel
- Improved Responsive Design
- Advanced Dashboard Analytics
- Better Error Handling

---

## 👨‍💻 Developer

<p align="center">
  <img src="https://github.com/himanshu-122.png?size=180" width="150" alt="Himanshu Kumar"/>
</p>

<h3 align="center">Himanshu Kumar</h3>

<p align="center">
  B.Tech Computer Science & Engineering
</p>

<p align="center">
  **Aspiring Software Developer | Java | Web Development**
</p>

<p align="center">
  <a href="https://github.com/himanshu-122">
    <img src="https://img.shields.io/badge/GitHub-himanshu--122-181717?style=for-the-badge&logo=github"/>
  </a>
</p>

---

## 📚 Project Acknowledgement

This project is based on an existing open-source Student Management System.

Original source repository:

[Student Record Management – Original GitHub Repository](https://github.com/Iamrudrx/Student_Record_Management-System)

I am using this project as a learning reference and will maintain attribution while working on my own improvements and modifications.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,100:7c3aed&height=130&section=footer"/>
</p>

<p align="center">
  **Built with Java, MySQL and Web Technologies**
  
  ⭐ Thanks for visiting this repository!
</p>
