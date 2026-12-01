# 👨‍💼 Employee Management REST API – Flask & SQLModel

\<p align="center">
&#x20; \<b>Python • Flask • SQLModel • Database Management • REST API\</b>
\</p>

\<p align="center">
&#x20; A hands-on Employee Management application demonstrating REST API development, SQLModel ORM, database operations, and SQL query practice using Python and Flask.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />
&#x20; \<img src="[https://img.shields.io/badge/Flask-REST%20API-black?logo=flask](https://img.shields.io/badge/Flask-REST%20API-black?logo=flask)" />
&#x20; \<img src="[https://img.shields.io/badge/SQLModel-ORM-green](https://img.shields.io/badge/SQLModel-ORM-green)" />
&#x20; \<img src="[https://img.shields.io/badge/SQL-Database-orange](https://img.shields.io/badge/SQL-Database-orange)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Learning-success](https://img.shields.io/badge/Status-Learning-success)" />
\</p>

---

## 📌 About the Project

**Employee Management REST API** is a Python backend development project built using the Flask framework and SQLModel ORM.

This project demonstrates how to develop RESTful APIs to manage employee information and perform database operations using a structured repository pattern.

The application supports creating, retrieving, updating, and deleting employee records. It also includes SQL queries for practicing database operations, filtering, sorting, grouping, and aggregate functions.

The primary goal of this project is to understand backend API development, database integration, SQLModel ORM, and practical CRUD implementation.

## 🎯 Project Objectives

- Understand Flask REST API development.
- Implement CRUD operations using HTTP methods.
- Work with SQLModel ORM.
- Create and manage employee database records.
- Understand database sessions and transactions.
- Practice SQL queries and database operations.
- Learn repository pattern implementation.
- Improve Python backend development skills.

## 🛠️ Technologies Used

| Technology           | Purpose                           |
| -------------------- | --------------------------------- |
| Python               | Backend programming               |
| Flask                | REST API development              |
| SQLModel             | ORM and database models           |
| SQL                  | Database queries                  |
| PostgreSQL-style SQL | SQL practice and table operations |
| Python-dotenv        | Environment variable management   |

## 📂 Project Structure

```text
Learn_git/
│
├── db.py
│   └── Database configuration
│
├── db_init.py
│   └── Database table initialization
│
├── irepo.py
│   └── Repository interface / definitions
│
├── main.py
│   └── Flask application and API endpoints
│
├── models.py
│   └── Employee database model
│
├── repo.py
│   └── Employee CRUD operations
│
├── sql_queries.txt
│   └── SQL practice queries
│
├── .gitignore
├── LICENSE
└── README.md
```

## 🏗️ System Architecture

The application follows a layered backend architecture.

```mermaid
flowchart TD
    A["Client / API Request"] --> B["Flask Application"]
    
    B --> C["API Routes"]
    
    C --> D["EmployeeRepository"]
    
    D --> E["SQLModel Session"]
    
    E --> F["Database Engine"]
    
    F --> G[("Employee Database")]
    
    G --> F
    F --> E
    E --> D
    D --> C
    C --> H["JSON Response"]
    H --> A

    I["Employee Model"] --> E
    J["Database Configuration"] --> F
```

### Architecture Components

1. **Client:** Sends HTTP requests to the API.
2. **Flask Application:** Handles incoming API requests.
3. **API Routes:** Process employee CRUD operations.
4. **Employee Repository:** Contains database operation logic.
5. **SQLModel Session:** Manages database interactions.
6. **Database Engine:** Establishes the database connection.
7. **Employee Model:** Defines the employee table structure.
8. **JSON Response:** Returns the API result to the client.

## 📊 Employee Database Model

The application uses an Employee model with the following fields:

| Field             | Data Type | Description                |
| ----------------- | --------- | -------------------------- |
| employee_id       | Integer   | Primary key                |
| first_name        | String    | Employee first name        |
| last_name         | String    | Employee last name         |
| department        | String    | Employee department        |
| salary            | Float     | Employee salary            |
| hire_date         | Date      | Employee joining date      |
| performance_score | Integer   | Employee performance score |
| email             | String    | Employee email address     |

## 🔗 API Endpoints

The Flask application provides the following REST API endpoints:

| HTTP Method | Endpoint                   | Operation               |
| ----------- | -------------------------- | ----------------------- |
| POST        | `/employee`                | Create employee         |
| GET         | `/employees`               | Retrieve all employees  |
| GET         | `/employees/<employee_id>` | Retrieve employee by ID |
| PUT         | `/employees/<employee_id>` | Update employee         |
| DELETE      | `/employees/<employee_id>` | Delete employee         |

### CRUD Operations

**1. Create Employee – POST**

Adds a new employee record to the database.

**2. Read Employees – GET**

Retrieves all employee records or an individual employee using their ID.

**3. Update Employee – PUT**

Updates the details of an existing employee.

**4. Delete Employee – DELETE**

Deletes an employee record using the employee ID.

## 🗄️ SQL Practice

The `sql_queries.txt` file contains practical SQL exercises covering:

- CREATE TABLE
- INSERT INTO
- WHERE conditions
- LIKE operator
- BETWEEN operator
- AND conditions
- NULL handling
- GROUP BY
- HAVING
- CASE statements
- CONCAT function
- ORDER BY
- LIMIT

These exercises help strengthen SQL programming and database querying skills.

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/gowripriya521/Learn_git.git
```

### Step 2: Navigate to the Project

```bash
cd Learn_git
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### Step 5: Install Required Packages

```bash
pip install flask sqlmodel python-dotenv
```

Also install the appropriate database driver for your configured database.

### Step 6: Configure Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_database_connection_string
```

Replace the placeholder with your actual database connection string.

### Step 7: Initialize Database Tables

```bash
python db_init.py
```

### Step 8: Run the Flask Application

```bash
python main.py
```

The application runs on:

```text
http://127.0.0.1:8001
```

## 🧪 API Testing

You can test the API endpoints using Postman or another HTTP client.

Example employee JSON request:

```json
{
    "first_name": "Rahul",
    "last_name": "Kumar",
    "department": "IT",
    "salary": 50000,
    "hire_date": "2026-11-01",
    "performance_score": 4,
    "email": "rahul@example.com"
}
```

Send this JSON body using the POST method to:

```text
http://127.0.0.1:8001/employee
```

## 📚 Key Concepts Learned

- Flask application development
- RESTful API architecture
- HTTP methods and status codes
- SQLModel ORM
- Database connection management
- Database sessions
- Repository pattern
- CRUD operations
- SQL queries and filtering
- Python environment variables

## 🚀 Future Improvements

- Add request validation.
- Implement proper exception handling.
- Add API documentation.
- Implement pagination.
- Add authentication and authorization.
- Improve database error handling.
- Add automated API testing.

## 👩‍💻 About the Developer

**Gowri Priya**

Aspiring Python Backend Developer interested in Python programming, REST API development, database management, SQL, and backend application development.

This project is part of my continuous learning journey in Python backend development.

## 🤝 Connect With Me

- GitHub: [@gowripriya521](https://github.com/gowripriya521)
- LinkedIn: [Gaddam Gowri Priya](https://www.linkedin.com/in/gaddam-gowripriya/)

