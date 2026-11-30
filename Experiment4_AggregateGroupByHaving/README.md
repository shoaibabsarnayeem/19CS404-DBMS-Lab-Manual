# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- How many patients have insurance coverage valid in each year?

Sample table:Insurance Table

name               type
-----------------  ----------
InsuranceID        INTEGER
PatientID          INTEGER
InsuranceCompany   TEXT
PolicyNumber       TEXT
PolicyHolder       TEXT
ValidityPeriod     TEXT
For example:

Result
ValidityYear  TotalPatients
------------  -------------
2024          3
2025          1
2027          4
2031          2

```sql
-- SELECT 
    SUBSTR(ValidityPeriod, 1, 4) AS ValidityYear,
    COUNT(DISTINCT PatientID) AS TotalPatients
FROM Insurance
GROUP BY ValidityYear
ORDER BY ValidityYear;
```

**Output:**

<img width="488" height="237" alt="image" src="https://github.com/user-attachments/assets/27016d8d-e8dd-40e7-aa99-45e42f550486" />


**Question 2**
---
--How many patients have expired insurance coverage for each insurance company?

Sample table:Insurance Table



For example:

Result
InsuranceCompany  TotalExpiredPatients
----------------  --------------------
ABC Insurance     1
DEF Insurance     1
GHI Insurance     1
JKL Insurance     1
MNO Insurance     1
PQR Insurance     1
STU Insurance     1
VWX Insurance     1
XYZ Insurance     1
YZA Insurance     1


```sql
SELECT
    InsuranceCompany,
    COUNT(DISTINCT PatientID) AS TotalExpiredPatients
FROM Insurance
WHERE SUBSTR(ValidityPeriod, 15, 10) < DATE('now')
GROUP BY InsuranceCompany
ORDER BY InsuranceCompany;
```

**Output:**

<img width="628" height="508" alt="image" src="https://github.com/user-attachments/assets/525a7451-bc85-410a-a2d8-285fa3d5406f" />

**Question 3**
---
What is the average age of doctors in each medical specialty?

Sample table:Doctors Table



For example:

Result
Specialty          AvgAge
-----------------  ----------
Endocrinology      44.0
Gastroenterology   39.0
Neurology          41.0
Obstetrics         53.0
Pediatrics         48.0
Urology            44.0


```sql
--SELECT
    Specialty,
    ROUND(AVG(strftime('%Y', 'now') - strftime('%Y', DateofBirth)), 1) AS AvgAge
FROM Doctors
GROUP BY Specialty
ORDER BY Specialty;
```

**Output:**
<img width="295" height="201" alt="image" src="https://github.com/user-attachments/assets/d125024f-8908-4aa8-9188-7dccc5eb1b4e" />

**Question 4**
---
Write a SQL query to find how many employees have an income greater than 50K?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

```sql
SELECT COUNT(*) AS employees_count
FROM employee
WHERE income > 50000;
```

**Output:**

<img width="330" height="200" alt="image" src="https://github.com/user-attachments/assets/5f3c7d23-0216-412f-ae07-b75f824d8c33" />


**Question 5**
---
-Write a SQL query to find the average length of names for people living in Chennai?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_name_length
---------------
10.0

```sql
SELECT
    AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**

!<img width="315" height="173" alt="image" src="https://github.com/user-attachments/assets/9fc317ae-41af-475a-a524-1d0f4d682c06" />

**Question 6**
---
-- Write a SQL query to find  how many employees work in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

```sql
-- SELECT COUNT(*) AS employees_in_california
FROM employee
WHERE city = 'California';
```

**Output:**

<img width="387" height="175" alt="image" src="https://github.com/user-attachments/assets/b8de9cb3-b9cb-4492-b439-a67bcc9f295f" />


**Question 7**
---
Write a SQL query to Calculate the average income of the employees with names starting with 'A': 

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

Result
avg_income
----------
5000000.0
```sql
SELECT AVG(income) AS avg_income
FROM employee
WHERE name LIKE 'A%';
```

**Output:**

<img width="253" height="177" alt="image" src="https://github.com/user-attachments/assets/e5ecd78a-5505-460c-9f2d-ba22b9558de4" />


**Question 9**
---
-- Write the SQL query that performs grouping by age groups and displays the maximum salary for each group, excluding groups where the maximum salary is not greater than 8000. 

Note: Calculate the age group as multiples of 5.

Eg., 20,22,23 comes in age group 20. 

25,27,29 comes in age group 25.

Sample table: customer1



For example:

Result
age_group   MAX(salary)
----------  -----------
20          10000
25          8500


```sql
SELECT
    (age / 5) * 5 AS age_group,
    MAX(salary) AS "MAX(salary)"
FROM customer1
GROUP BY age_group
HAVING MAX(salary) > 8000
ORDER BY age_group;
```

**Output:**

<img width="400" height="210" alt="image" src="https://github.com/user-attachments/assets/c50e282d-941c-4f11-93b7-a1d375224539" />


**Question 10**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the average work hours for each occupation, and includes only those occupations where the average work hour falls between 10 and 12.

Sample table: employee1



For example:

Result
occupation  AVG(workhour)
----------  -------------
Business    10.0
Engineer    12.0


```sql
SELECT
    occupation,
    AVG(workhour) AS "AVG(workhour)"
FROM employee1
GROUP BY occupation
HAVING AVG(workhour) BETWEEN 10 AND 12
ORDER BY occupation;
```

<img width="411" height="227" alt="image" src="https://github.com/user-attachments/assets/bdd449e7-37cc-4bee-ad60-c508efee8eec" />

**Output:**




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
