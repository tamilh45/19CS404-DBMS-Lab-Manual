# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

<img width="228" height="500" alt="image" src="https://github.com/user-attachments/assets/24f66f08-24c3-42c4-a6d6-4d99f71fbf50" />

```sql
select s.salesman_id,s.name from salesman s where (select count(c.customer_id) from customer c group by c.salesman_id having s.salesman_id=c.salesman_id)>1;
```

**Output:**

<img width="470" height="405" alt="image" src="https://github.com/user-attachments/assets/4fe2184e-35a8-46ad-8785-99a5833efbff" />

**Question 2**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose AGE is LESS than $30

<img width="415" height="521" alt="image" src="https://github.com/user-attachments/assets/4266d72e-8924-44a4-a521-7debe92252e6" />


```sql
SELECT *
FROM CUSTOMERS
WHERE AGE<30;
```

**Output:**

<img width="900" height="485" alt="image" src="https://github.com/user-attachments/assets/9d999dbc-1095-4de3-8c15-164f26052380" />


**Question 3**
---
Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

<img width="232" height="391" alt="image" src="https://github.com/user-attachments/assets/2bcb5f66-3244-439b-8a1c-1b9eeabc177a" />

```sql
SELECT name FROM customer
WHERE id IN (SELECT id FROM customer GROUP BY phone HAVING count(phone)=1);
```

**Output:**

<img width="362" height="390" alt="image" src="https://github.com/user-attachments/assets/3d1fdd7f-12e8-47a7-a7eb-79bdcfb7dcd6" />


**Question 4**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi and age below 30

<img width="413" height="425" alt="image" src="https://github.com/user-attachments/assets/936bbcda-9d92-4ede-8bec-e7b8cc1b81eb" />


```sql
SELECT*
FROM CUSTOMERS
WHERE AGE<30 AND ADDRESS='Delhi'
ORDER BY
CASE
WHEN NAME='Khilan' THEN 1
WHEN NAME='Ram' THEN 2
WHEN NAME='Kumar' THEN 3
ELSE 4
END;
```

**Output:**

<img width="936" height="317" alt="image" src="https://github.com/user-attachments/assets/77aa5f41-c1ef-456a-8666-9959b6b020c6" />


**Question 5**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is LESS than $2500.

<img width="432" height="467" alt="image" src="https://github.com/user-attachments/assets/a1d5c001-5b4a-4c04-b03d-6971491c9cfe" />


```sql
select * from customers where salary<2500;
```

**Output:**

<img width="905" height="397" alt="image" src="https://github.com/user-attachments/assets/4f555ea2-4439-4e8b-b268-c3d52ad6452c" />


**Question 6**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is EQUAL TO $1500.

<img width="415" height="426" alt="image" src="https://github.com/user-attachments/assets/88900bea-ad69-4846-a96b-42a5a3c5bf46" />


```sql
select * from customers where salary = 1500
```

**Output:**

<img width="910" height="311" alt="image" src="https://github.com/user-attachments/assets/b8e1ae6b-6588-49a6-b8ba-e5136f6b3828" />


**Question 7**
---
Write a SQL query to Retrieve the medications with dosages equal to the highest dosage

<img width="708" height="333" alt="image" src="https://github.com/user-attachments/assets/bb7a94b6-e797-4fc6-9919-0271408a55ff" />


```sql
SELECT *
FROM Medications
WHERE dosage=(SELECT MAX(dosage) FROM Medications);
```

**Output:**

<img width="660" height="347" alt="image" src="https://github.com/user-attachments/assets/f891df1d-e5f8-44fe-bc20-af536f7a0e18" />


**Question 8**
---
Write a SQL query that retrieves the all the columns from the Table Grades, where the grade is equal to the minimum grade achieved in each subject.

<img width="572" height="425" alt="image" src="https://github.com/user-attachments/assets/99ff86a2-9d30-423f-8220-5f1564d0550c" />


```sqlSELECT student_id,student_name,subject,grade
from GRADES
where (subject,grade) in(
select subject,min(grade)
from GRADES
group by subject);
```

**Output:**

<img width="1020" height="377" alt="image" src="https://github.com/user-attachments/assets/5966c23b-3c72-4824-88ae-be3b704f4e82" />


**Question 9**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi

<img width="411" height="422" alt="image" src="https://github.com/user-attachments/assets/6bcae5a3-4018-46f7-ae5b-83bc27d76bb0" />


```sql
select * from customers where Address='Delhi';
```

**Output:**

<img width="897" height="303" alt="image" src="https://github.com/user-attachments/assets/33fbc900-bcc6-4673-8583-a9a7d3476df3" />

**Question 10**
---
Write a SQL query that retrieve all the columns from the table "Grades", where the grade is equal to the maximum grade achieved in each subject.

<img width="572" height="426" alt="image" src="https://github.com/user-attachments/assets/3ca036d1-15c0-4435-99dd-0717c19c9700" />


```sql
select * from GRADES g1 where grade = (select max(grade) from GRADES g2 where g1.subject = g2.subject);
```

**Output:**

<img width="1013" height="373" alt="image" src="https://github.com/user-attachments/assets/57c050c0-e51c-4004-a8c4-a50bc8c65a16" />


<img width="1842" height="961" alt="image" src="https://github.com/user-attachments/assets/06aa7b85-9bdb-4fd2-aa8f-99b479c2ce57" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
