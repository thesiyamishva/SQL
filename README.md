# 🏥 Hospital Management System (MySQL)

## 📌 Project Overview
The **Hospital Management System** is a database management project developed using MySQL. It is designed to manage hospital operations such as patient information, doctor details, appointments, medical records, billing, and departments.

This project demonstrates the practical implementation of SQL concepts, including database creation, table creation, CRUD operations, joins, subqueries, aggregate functions, date functions, string functions, and window functions.

## 🎯 Project Objectives
- Manage patient and doctor information.
- Maintain appointment records.
- Store medical records and prescriptions.
- Manage patient billing and payment status.
- Organize doctors by departments.
- Generate useful reports using SQL queries.
- Practice basic and advanced MySQL concepts.

## 🛠️ Technologies Used
- **Database:** MySQL
- **Language:** SQL
- **Tool:** MySQL Command Line Client

## 🗄️ Database Information

**Database Name:** `HospitalManagement`

### Database Tables

| No. | Table Name | Description |
|---|---|---|
| 1 | Patients | Stores patient details |
| 2 | Doctors | Stores doctor information |
| 3 | Appointments | Maintains appointment details |
| 4 | Medical_Records | Stores diagnosis and prescriptions |
| 5 | Billing | Maintains invoices and payments |
| 6 | Departments | Stores department information |
| 7 | Doctor_Department | Connects doctors with departments |

## 🔗 Database Relationships

- One patient can have multiple appointments.
- One doctor can handle multiple appointments.
- Patients and doctors are connected through medical records.
- Appointments are connected with billing records.
- Doctors and departments are connected through the Doctor_Department table.

## 📚 SQL Concepts Implemented

### 1. Database and Table Creation
- CREATE DATABASE
- USE DATABASE
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- DESC
- SHOW TABLES

### 2. Data Manipulation
- INSERT INTO
- UPDATE
- DELETE

### 3. Data Retrieval
- SELECT
- WHERE
- ORDER BY
- LIMIT
- DISTINCT

### 4. Operators
- AND
- OR
- IN
- NOT IN
- BETWEEN

### 5. Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MAX()
- MIN()

### 6. Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- UNION

### 7. Subqueries
- Nested SELECT queries
- Subqueries with IN
- Subqueries with GROUP BY and HAVING

### 8. Date and Time Functions
- CURDATE()
- DATE_SUB()
- DATEDIFF()
- MONTH()
- DATE_FORMAT()

### 9. String Functions
- UPPER()
- TRIM()

### 10. Conditional Functions
- IFNULL()
- COALESCE()
- CASE

### 11. Window Functions
- RANK()
- SUM() OVER()
- COUNT() OVER()

## 📊 Sample SQL Operations

**1. Display All Patients**
```sql
SELECT * FROM Patients;
```

**2. Find Doctors with Consultation Fees Above 1000**
```sql
SELECT *
FROM Doctors
WHERE consultation_fee > 1000;
```

**3. Display Patient Billing Details**
```sql
SELECT p.patient_id, p.name, b.amount
FROM Patients p
JOIN Billing b
ON p.patient_id = b.patient_id
ORDER BY b.amount DESC;
```

**4. Calculate Total Hospital Revenue**
```sql
SELECT SUM(amount) AS TotalRevenue
FROM Billing;
```

**5. Find Average Consultation Fee**
```sql
SELECT AVG(consultation_fee) AS AverageFee
FROM Doctors;
```

**6. Display Doctor and Department Names**
```sql
SELECT d.doctor_id, d.name,
       dep.department_name
FROM Doctors d
INNER JOIN Doctor_Department dd
ON d.doctor_id = dd.doctor_id
INNER JOIN Departments dep
ON dd.department_id = dep.department_id;
```

**7. Calculate Patient Hospital Stay Duration**
```sql
SELECT patient_id, name,
       DATEDIFF(discharge_date, admission_date)
       AS StayDuration
FROM Patients;
```

**8. Classify Doctors Based on Experience**
```sql
SELECT doctor_id, name, experience_years,
CASE
    WHEN experience_years > 15 THEN 'Senior'
    WHEN experience_years BETWEEN 5 AND 15 THEN 'Mid-Level'
    ELSE 'Junior'
END AS Doctor_Level
FROM Doctors;
```

## 📈 Sample Project Results

| Operation | Result |
|---|---:|
| Total Patients | 4 |
| Total Doctors | 4 |
| Total Departments | 3 |
| Total Appointments | 3 |
| Total Medical Records | 3 |
| Total Billing Records | 2 |
| Total Revenue | 800
