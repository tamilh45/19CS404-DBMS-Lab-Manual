# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name") and all columns from the "test_results" table (aliased as "t"), with an inner join on the "patient_id" column and a condition filtering for test results with the test name 'Blood Pressure'.

<img width="660" height="456" alt="image" src="https://github.com/user-attachments/assets/8f7c0ad0-9389-4860-be8d-75a633af3b68" />


```sql
SELECT p.first_name as patient_name, t.*  
FROM patients p
INNER JOIN test_results t ON p.patient_id = t.patient_id
WHERE p.admission_date BETWEEN '2024-01-01' AND '2024-01-31'
```

**Output:**

<img width="1270" height="365" alt="image" src="https://github.com/user-attachments/assets/aaca82fa-c969-40e8-94eb-102491ed6a8a" />


**Question 2**
---
SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.

<img width="703" height="940" alt="image" src="https://github.com/user-attachments/assets/8e97c420-7d71-49e9-b5de-6c26430ca943" />

```sql
SELECT a.cust_name, a.city, b.ord_no,
       b.ord_date, b.purch_amt AS "Order Amount", 
       c.name, c.commission 
FROM customer a 
LEFT OUTER JOIN orders b 
ON a.customer_id = b.customer_id 
LEFT OUTER JOIN salesman c 
ON c.salesman_id = b.salesman_id;
```

**Output:**

<img width="1295" height="870" alt="image" src="https://github.com/user-attachments/assets/0c93c96c-b8b2-4311-90c8-11e1b434eb65" />


**Question 3**
---
Write the SQL query that achieves the selection of the first name from the "patients" table and all columns from the "surgeries" table, with an inner join on the "patient_id" column. Include conditions to filter for patients discharged between '2024-03-01' and '2024-03-31' but not admitted during the same period.

<img width="508" height="467" alt="image" src="https://github.com/user-attachments/assets/61b59a50-a3aa-44d6-b0b6-90837c46d514" />

```sql
SELECT p.first_name,s.*
FROM patients p
INNER JOIN surgeries s ON p.patient_id = s.patient_id
WHERE p.discharge_date BETWEEN '2024-03-01' AND '2024-03-31'
AND p.admission_date NOT BETWEEN '2024-03-01' AND '2024-03-31'
```

**Output:**

<img width="1067" height="312" alt="image" src="https://github.com/user-attachments/assets/f8e22c37-4c60-431f-9641-0c1b293f7b81" />


**Question 4**
---
Write a SQL statement to join the tables salesman, customer and orders so that the same column of each table appears once and only the relational rows are returned. 

<img width="971" height="941" alt="image" src="https://github.com/user-attachments/assets/64f493e9-0c42-425b-85d2-d8be487ed1aa" />


```sql
SELECT 
    orders.ord_no, 
    orders.purch_amt, 
    orders.ord_date, 
    customer.cust_name, 
    customer.city AS customer_city, 
    customer.grade, 
    salesman.name AS salesman_name, 
    salesman.city AS salesman_city, 
    salesman.commission
FROM 
    orders
JOIN 
    customer ON orders.customer_id = customer.customer_id
JOIN 
    salesman ON orders.salesman_id = salesman.salesman_id;
```

**Output:**

<img width="1298" height="872" alt="image" src="https://github.com/user-attachments/assets/c5458f10-54b3-4b9a-9f6b-825487f83252" />


**Question 5**
---
Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.

<img width="373" height="310" alt="image" src="https://github.com/user-attachments/assets/211b599d-7821-42be-8012-b7618af3ee17" />


```sql
SELECT s.name as salesman_name,  c.cust_name as customer_name
FROM salesman s
LEFT JOIN customer c ON s.salesman_id = c.salesman_id
```

**Output:**

<img width="653" height="653" alt="image" src="https://github.com/user-attachments/assets/f122d5ad-ba0c-4b9b-badf-8b5df7c5f9d2" />


**Question 6**
---
From the following tables write a SQL query to locate those salespeople who do not live in the same city where their customers live and have received a commission of more than 12% from the company. Return Customer Name, customer city, Salesman, salesman city, commission.  

<img width="580" height="541" alt="image" src="https://github.com/user-attachments/assets/599eb3f2-5097-4e37-b31d-e535f4780fcf" />

```sql
SELECT a.cust_name AS "Customer Name", 
       a.city, 
       b.name AS "Salesman", 
       b.city, b.commission  
FROM customer a  
INNER JOIN salesman b  
ON a.salesman_id = b.salesman_id 
WHERE b.commission > 0.12 
AND a.city <> b.city;
```

**Output:**

<img width="1047" height="452" alt="image" src="https://github.com/user-attachments/assets/47675f47-4523-4543-8dbd-b5f59af4f572" />

**Question 7**
---
Write the SQL query that achieves the selection of the "cust_name" column from the "customer" table (aliased as "c") and the "commission" column from the "salesman" table (aliased as "s"), with a left join on the "salesman_id" column.

<img width="431" height="287" alt="image" src="https://github.com/user-attachments/assets/9868c7d7-dfd2-45f7-9f3b-6f4e7fc99809" />


```sql
SELECT c.cust_name , s.commission
FROM customer c
LEFT JOIN salesman s on c.salesman_id = s.salesman_id
```

**Output:**

<img width="875" height="655" alt="image" src="https://github.com/user-attachments/assets/98831bcb-a19e-46a0-8097-9d831b148fed" />

**Question 8**
---
Write the SQL query that achieves the selection of all columns from the "nurses" table (aliased as "n"), with an inner join on the "department_id" column and a condition filtering for nurses in the 'Pediatrics' department.

<img width="533" height="413" alt="image" src="https://github.com/user-attachments/assets/2e22fa08-7023-41ff-ab28-3ccbd89833b4" />


```sql
SELECT n.* 
FROM nurses n
INNER JOIN departments d ON n.department_id = d.department_id
WHERE d.department_name = 'Pediatrics'
```

**Output:**

<img width="905" height="312" alt="image" src="https://github.com/user-attachments/assets/4cef2ea7-302e-4e0d-b115-6d05cba59532" />


**Question 9**
---
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id. 

<img width="512" height="576" alt="image" src="https://github.com/user-attachments/assets/964943f9-74bc-4fe2-a0ad-5f1969b2753b" />


```sql
SELECT a.cust_name, a.city, a.grade, 
       b.name AS "Salesman", b.city 
FROM customer a 
LEFT OUTER JOIN salesman b 
ON a.salesman_id = b.salesman_id 
WHERE a.grade < 300 
ORDER BY a.customer_id;
```

**Output:**

<img width="1095" height="557" alt="image" src="https://github.com/user-attachments/assets/0c3133f4-ad4f-42cd-b997-fc2e4e229e30" />


**Question 10**
---
From the following tables write a SQL query to display the customer name, customer city, grade, salesman, salesman city. The results should be sorted by ascending customer_id.  

<img width="491" height="607" alt="image" src="https://github.com/user-attachments/assets/df42340a-4f94-4784-9ffd-50ebd48662f4" />


```sql
SELECT a.cust_name, a.city, a.grade, 
       b.name AS "Salesman", b.city 
FROM customer a 
LEFT JOIN salesman b 
ON a.salesman_id = b.salesman_id 
ORDER BY a.customer_id;
```

**Output:**

<img width="1072" height="656" alt="image" src="https://github.com/user-attachments/assets/c52d4cf2-b626-474a-9182-726a003c1bb5" />


<img width="1831" height="952" alt="image" src="https://github.com/user-attachments/assets/e3889463-eb1e-425a-87e1-4c68743efa8b" />

## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
