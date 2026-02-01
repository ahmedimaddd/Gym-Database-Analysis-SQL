# Gym Management System Database Analysis 🏋️‍♂️📊

## 📌 Project Overview
This project is a comprehensive **Relational Database Management System (RDBMS)** designed for a gym environment. It demonstrates the full data lifecycle—from **conceptual modeling (ERD)** and **normalization (3NF)** to **complex SQL querying** for business insights.

The database manages interconnected datasets including **Employee HR records, Member Subscriptions, Financial Transactions, and Equipment Maintenance**.

## 📂 Project Structure
* **`Gym_Database_System.sql`**: The core source code containing DDL (Schema), DML (Data Insertion), and Advanced Analytical Queries.
* **`Conceptual_ERD.jpg`**: High-level Entity-Relationship Diagram showing business entities and logical relationships.
* **`Relational_Schema.pdf`**: Detailed Physical Schema diagram illustrating table structures, primary keys, and foreign key constraints.
* **`Project_Documentation.pdf`**: Detailed documentation covering business rules, assumptions, and relationship cardinality descriptions.

## 🛠️ Key Features & Skills Demonstrated
* **Database Design:** Transformed business requirements into a **Conceptual ERD** and converted it into a **Normalized Relational Schema (3NF)** to ensure data integrity.
* **Advanced SQL Querying:** Utilized **Window Functions (`DENSE_RANK`)**, **CTEs (Common Table Expressions)**, and **Nested Subqueries** to derive actionable insights.
* **Data Integrity:** Implemented Composite Primary Keys (e.g., for multi-valued phone attributes) and Foreign Key constraints to maintain referential integrity across 15+ related tables.
* **Business Logic:** Modeled real-world scenarios such as shift scheduling, membership renewals, and calculated fields (e.g., dynamic age calculation).

## 📊 Visualizations
### Conceptual ER Diagram
*(See `Conceptual_ERD.jpg` for the full high-res version)*
This diagram maps out the logical relationships (One-to-One, One-to-Many) between entities like **Employees**, **Trainees**, and **Equipment**.

### Relational Schema
*(See `Relational_Schema.pdf` for the full version)*
This schema details the physical implementation, including column data types and foreign key mapping for the SQL tables.

## 🔍 Sample Analysis Queries
The `Gym_Database_System.sql` script includes analytical queries answering business questions such as:

### 1. Employee Salary Ranking (Window Functions)
*Identifies top-earning employees to assist in budget planning.*

```sql
SELECT Namee, Salary, 
DENSE_RANK() OVER (ORDER BY Salary DESC) as Salary_Rank
FROM Employee;

```

### 2. High Earner Analysis (CTEs)

*Filters employees earning above the company average using Common Table Expressions.*

```sql
WITH HighEarners AS (
    SELECT ID, Namee, Salary
    FROM Employee
    WHERE Salary > (SELECT AVG(Salary) FROM Employee)
)
SELECT * FROM HighEarners ORDER BY Salary DESC;

```

### 3. Training Session Logistics (Complex Joins)

*Connects Trainees, Lockers, and Trainers to visualize daily operational flow.*

```sql
SELECT T.Namee AS Trainee_Name, T.Workout_Plan, LR.Locker_Name, TR.Training_Sessions
FROM Trainee T
JOIN Lockers_Room LR ON T.Locker_Num = LR.Locker_No
LEFT JOIN Trainer TR ON T.Trainer_ID = TR.ID;

```

## 🚀 How to Run This Project

1. **Prerequisites:** Microsoft SQL Server & SSMS (SQL Server Management Studio).
2. **Download:** Clone this repository or download `Gym_Database_System.sql`.
3. **Execute:** Open the file in SSMS. The script includes a self-contained setup:
* Checks if the database exists (and cleans up old versions).
* Creates the Schema.
* Inserts Dummy Data.
* Runs the Analysis Queries automatically at the end.


4. **Run:** Press `F5` or click **Execute**.

## 💻 Tools Used

* **SQL (T-SQL)**
* **Microsoft SQL Server**
* **SSMS**
