# SQL for Cybersecurity Analysis

## 📌 Project Overview
In this project, I practiced using SQL to query and analyze data, which is an essential skill in cybersecurity. SQL is commonly used by security analysts to investigate logs, detect suspicious activity, and manage large datasets.

The goal of this project was to understand how to retrieve, filter, and analyze data from databases.

---

## 🛠️ Tools Used
- SQL (Structured Query Language)
- Relational Databases

---

## 🔍 Basic Queries

I learned how to retrieve data from a database using SELECT and FROM.

### Examples:
```sql
SELECT * FROM employees;
SELECT employee_id FROM employees;
```

📖 This allows analysts to extract important data from systems and logs.

---

## 📊 Sorting Data

I used ORDER BY to sort results.

```sql
SELECT * FROM employees
ORDER BY department;

SELECT * FROM employees
ORDER BY city DESC;
```

📖 Sorting helps analyze patterns and organize data efficiently.

---

## 🎯 Filtering Data

I used WHERE to filter specific data.

```sql
SELECT * FROM employees
WHERE country = 'USA';

SELECT * FROM employees
WHERE region = 5 AND country = 'USA';
```

### Other filters:
```sql
WHERE salary > 50000
WHERE hiredate BETWEEN '2022-01-01' AND '2023-01-01'
WHERE title LIKE 'IT%'
WHERE country != 'Mexico'
```

📖 Filtering is very important in cybersecurity for identifying suspicious activity.

---

## 🔎 Searching and Patterns

I used LIKE with wildcards:

```sql
WHERE name LIKE 'A%'
WHERE name LIKE '%admin%'
```

📖 This helps detect unusual patterns, such as suspicious usernames.

---

## 🔗 Joining Tables

I learned how to combine data from multiple tables.

```sql
SELECT *
FROM employees
INNER JOIN machines
ON employees.device_id = machines.device_id;
```

Other joins:
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN

📖 This is useful for linking users to devices or activity logs.

---

## 📈 Aggregations

I used functions to analyze data:

```sql
SELECT COUNT(*) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT SUM(cost) FROM expenses;
```

📖 These are useful for reporting and detecting anomalies.

---

## 🧠 What I Learned

- How to query and extract data from databases  
- How to filter and analyze data using SQL  
- How to detect patterns and anomalies  
- How to combine multiple data sources  

---

## 🔐 Why This Is Important in Cybersecurity

SQL is widely used in cybersecurity for:
- analyzing logs  
- investigating incidents  
- detecting suspicious behavior  
- working with SIEM systems  

Security analysts often use SQL to find:
- failed login attempts  
- unusual user activity  
- data anomalies  

---

## 🚀 Future Improvements

- Practice with real log datasets  
- Combine SQL with Python  
- Use SQL in SIEM tools  
- Work on more advanced queries  
