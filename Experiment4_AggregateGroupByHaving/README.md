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
How many prescriptions were written for each medication?

<img width="742" height="442" alt="image" src="https://github.com/user-attachments/assets/4b834651-532e-4a08-a945-fbe37dcba653" />

```sql
SELECT Medication, COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="628" height="612" alt="image" src="https://github.com/user-attachments/assets/db69ffb6-0000-4b2b-a40c-684d23675fe5" />

**Question 2**
---
What is the average dosage prescribed for each medication?

<img width="717" height="436" alt="image" src="https://github.com/user-attachments/assets/9a1b79c0-8b6e-446a-abde-bf9e08fbe911" />

```sql
select Medication,avg(Dosage) as AvgDosage from prescriptions group by Medication;
```

**Output:**

<img width="480" height="622" alt="image" src="https://github.com/user-attachments/assets/72597294-f5f1-4aeb-adc0-b9d202072f7e" />

**Question 3**
---
What is the total number of medications prescribed for each patient?

<img width="722" height="442" alt="image" src="https://github.com/user-attachments/assets/3aded31f-bdeb-4c98-ba20-b46dd569c850" />

```sql
SELECT PatientID,COUNT(*) AS TotalMedications
FROM Prescriptions
GROUP BY PatientID;
```

**Output:**

<img width="503" height="611" alt="image" src="https://github.com/user-attachments/assets/f7cd49bd-65c8-423c-be46-2fb0056ee958" />

**Question 4**
---
Write a SQL query to find What is the age difference between the youngest and oldest employee in the company.

<img width="220" height="321" alt="image" src="https://github.com/user-attachments/assets/7a650695-f2e0-4593-bcad-d9a7646a3db3" />

```sql
SELECT MAX(age) - MIN(age) AS age_difference
FROM employee;
```

**Output:**

<img width="321" height="287" alt="image" src="https://github.com/user-attachments/assets/6c69724c-38e2-44e3-a418-f7b7c6884c5f" />

**Question 5**
---
Write a SQL query to find the average length of names for people living in Chennai?

<img width="177" height="307" alt="image" src="https://github.com/user-attachments/assets/5759fee8-5368-445c-acf4-b7a6b041cf92" />

```sql
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city='Chennai';
```

**Output:**

<img width="330" height="285" alt="image" src="https://github.com/user-attachments/assets/0cfcb58e-9265-45b6-96eb-d9c1d0317f61" />

**Question 6**
---
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

<img width="632" height="330" alt="image" src="https://github.com/user-attachments/assets/15343472-978d-4155-94b1-bf284f86e35d" />

```sql
select count(*) as COUNT from customer
where city <> "Noida";
```

**Output:**

<img width="308" height="282" alt="image" src="https://github.com/user-attachments/assets/194e5870-902c-43e3-8ffe-676b7d582797" />

**Question 7**
---
Write a SQL query to find how many employees have an income greater than 50K?

<img width="172" height="308" alt="image" src="https://github.com/user-attachments/assets/b040c9c4-6b6e-4f8e-832b-bce85d276dde" />

```sql
select count(*)  as employees_count from employee where income>50000;
```

**Output:**

<img width="336" height="283" alt="image" src="https://github.com/user-attachments/assets/0b962224-da91-4555-b9be-f63db34bc91e" />

**Question 8**
---
Which cities (addresses) in the "customer1" table have an average salary lesser than Rs. 15000

<img width="588" height="383" alt="image" src="https://github.com/user-attachments/assets/942376b5-1193-4222-b265-f2d0d9790dc1" />

```sql
SELECT address,AVG(salary)
FROM customer1
group by address
HAVING AVG(salary)<15000;
```

**Output:**

<img width="473" height="503" alt="image" src="https://github.com/user-attachments/assets/7a1f5583-732d-4347-aa75-d28060408d26" />

**Question 9**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

<img width="588" height="297" alt="image" src="https://github.com/user-attachments/assets/52caa831-2529-4f5d-89d1-b9238587039e" />

```sql
SELECT age,MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income)>2000000;
```

**Output:**

<img width="422" height="322" alt="image" src="https://github.com/user-attachments/assets/4fd7287e-6aa2-4208-a9b1-81db44ea089a" />

**Question 10**
---
Write the SQL query that accomplishes the selection of total number of products for each category from the "products" table, and includes only those products where the minimum category ID is less than 3.

<img width="588" height="317" alt="image" src="https://github.com/user-attachments/assets/abec6cf5-757b-48a4-aaac-01cc4533e08e" />

```sql
SELECT category_id, count(product_name)
FROM products
GROUP BY category_id
HAVING category_id < 3
```

**Output:**

<img width="568" height="317" alt="image" src="https://github.com/user-attachments/assets/536987b0-7d2d-4fd8-bdd7-0f50d6c2dd56" />


<img width="1851" height="947" alt="image" src="https://github.com/user-attachments/assets/505416ce-3979-4343-901a-ce3b08ea1fa5" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
