# Task 15 – AI for SQL

## Student Management Database using AI-Generated SQL Queries

### 📌 Project Overview

This project demonstrates how Artificial Intelligence (AI) can be used to generate, explain, execute, test, and improve SQL queries.

A **Student Management Database** is developed using MySQL 8+. AI is used to generate 10 SQL queries, starting from basic SQL operations and progressing to advanced concepts such as JOINs, aggregations, and subqueries.

Each query is executed and its actual output is manually compared with the expected result to verify correctness.

### 🎯 Objectives

- Use AI to generate SQL queries.
- Understand basic and advanced SQL concepts.
- Create and manage a relational database.
- Perform operations using SELECT, WHERE, ORDER BY, and GROUP BY.
- Understand INNER JOIN, LEFT JOIN, and multiple JOINs.
- Perform aggregate calculations.
- Write and execute subqueries.
- Verify query results manually.
- Identify and correct AI-generated SQL mistakes.

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| MySQL 8+ | Database management |
| SQL | Query development |
| Python (Optional) | Query testing automation |
| AI Tools | SQL query generation and correction |
| Git & GitHub | Version control and documentation |

### 🗄️ Database Design

The project contains five relational database tables.

**1. Students**
- student_id – Primary Key
- student_name
- email
- department_id – Foreign Key
- year

**2. Departments**
- department_id – Primary Key
- department_name

**3. Courses**
- course_id – Primary Key
- course_name
- department_id – Foreign Key
- course_fee

**4. Enrollments**
- enrollment_id – Primary Key
- student_id – Foreign Key
- course_id – Foreign Key
- enrollment_date
- status

**5. Payments**
- payment_id – Primary Key
- student_id – Foreign Key
- amount
- payment_date
- payment_status

### 📊 Sample Data

The database includes realistic sample records:

| Table | Minimum Records |
|---|---:|
| Students | 10 |
| Departments | 4 |
| Courses | 6 |
| Enrollments | 15 |
| Payments | 15 |

All records are sample data created for educational purposes.

### 💻 SQL Queries Implemented

The project includes 10 SQL queries.

| No. | SQL Concept | Description |
|---|---|---|
| 01 | SELECT | Display all students |
| 02 | WHERE | Find students from a specific department |
| 03 | ORDER BY | Sort students by name |
| 04 | GROUP BY | Count students in each department |
| 05 | INNER JOIN | Display students with their departments |
| 06 | LEFT JOIN | Display all students, including those without enrollments |
| 07 | Multiple JOINs | Display student, course, and enrollment details |
| 08 | Aggregation | Calculate total payments for each student |
| 09 | Subquery | Find students whose payments exceed the average payment |
| 10 | Advanced Query | Find departments with the highest course enrollment count |

### 📂 Project Structure

```text
Task_15_AI_For_SQL/
│
├── README.md
│
├── database/
│   ├── schema.sql
│   └── sample_data.sql
│
├── queries/
│   ├── 01_select.sql
│   ├── 02_where.sql
│   ├── 03_order_by.sql
│   ├── 04_group_by.sql
│   ├── 05_inner_join.sql
│   ├── 06_left_join.sql
│   ├── 07_multiple_joins.sql
│   ├── 08_aggregation.sql
│   ├── 09_subquery.sql
│   └── 10_advanced_query.sql
│
├── docs/
│   ├── query_explanations.md
│   ├── expected_results.md
│   ├── query_verification.md
│   └── ai_corrections.md
│
├── learning_notes.md
└── ai_usage.md
```

### ⚙️ Installation and Execution

**Step 1: Install MySQL**

Install MySQL Server 8+ and MySQL Workbench.

**Step 2: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 3: Navigate to the Project Folder**

```bash
cd "Task_15_AI_For_SQL"
```

**Step 4: Create the Database**

Open MySQL Workbench and execute:

```sql
SOURCE database/schema.sql;
```

**Step 5: Insert Sample Data**

```sql
SOURCE database/sample_data.sql;
```

**Step 6: Execute SQL Queries**

Execute all 10 SQL files in the `queries/` folder individually using MySQL Workbench.

**Step 7: Verify Results**

Compare the actual query outputs with the expected results documented in:

- `docs/expected_results.md`
- `docs/query_verification.md`

### 🧪 Testing and Verification

All 10 SQL queries are designed to be executed against the sample Student Management Database.

Each query is verified based on:

1. SQL syntax correctness.
2. Correct table relationships.
3. Appropriate JOIN conditions.
4. Expected number of records.
5. Correct calculation of aggregate values.
6. Accuracy of actual and expected outputs.

Any mistakes identified during testing are documented along with their corrections in `docs/ai_corrections.md`.

### 🤖 AI Usage

AI tools are used to:

- Generate SQL queries based on requirements.
- Explain SQL syntax and concepts.
- Suggest appropriate JOIN conditions.
- Identify ambiguous column references.
- Debug incorrect SQL queries.
- Improve query readability and performance.
- Support query verification and documentation.

AI-generated queries are reviewed and executed before being considered correct.

### 📚 Learning Outcomes

After completing this project, I gained practical knowledge of:

- Relational database design.
- Primary keys and foreign keys.
- SQL data retrieval and filtering.
- Sorting and grouping records.
- Different types of JOIN operations.
- Aggregate functions such as COUNT() and SUM().
- Subqueries and nested SELECT statements.
- Advanced SQL query writing.
- AI-assisted SQL development.
- Query testing, debugging, and verification.

### 🔐 Best Practices

- Use sample data only.
- Define primary and foreign key constraints.
- Use explicit column names instead of SELECT *.
- Avoid ambiguous column names.
- Use appropriate JOIN conditions.
- Use parameterized queries when accepting external input.
- Verify AI-generated SQL before execution.
- Keep database credentials outside source code.

### 👩‍💻 Project Information

**Task:** 15 – AI for SQL  
**Project:** Student Management Database  
**Domain:** Database Management System  
**Database:** MySQL 8+  
**Language:** SQL  
**Development Approach:** AI-Assisted SQL Development

### 📌 Conclusion

This project demonstrates how AI can simplify SQL query development and improve database learning. By creating a Student Management Database and implementing 10 SQL queries, the project provides practical experience with basic, intermediate, and advanced SQL concepts.

It also highlights the importance of manually executing, testing, verifying, and correcting AI-generated queries before using them.

---

**Developed as part of the AI-Assisted Software Development Internship – Task 15.**
