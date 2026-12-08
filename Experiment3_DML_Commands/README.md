# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a SQL statement to Increase the salary by 500 and email as 'updated' for employees with job ID 'SA_REP' and commission percentage greater than 0.15

Employees table

---------------
employee_id

first_name

last_name

email

phone_number

hire_date

job_id

salary

commission_pct

manager_id

department_id

<img width="908" height="217" alt="image" src="https://github.com/user-attachments/assets/b6fbec5d-410a-4850-87d7-801a601ca538" />

```sql
UPDATE Employees
SET salary = salary + 500,
    email = 'updated'
WHERE job_id = 'SA_REP'
AND commission_pct > 0.15;
```

**Output:**

<img width="1242" height="450" alt="image" src="https://github.com/user-attachments/assets/8aad6bf2-bb78-4696-af65-9320095b1682" />

**Question 2**
---
Decrease the reorder level by 30 percent where the product name contains 'cream' and quantity in stock is higher than reorder level in the products table.

PRODUCTS TABLE

name               type

-----------------  ---------------

product_id         INT

product_name       VARCHAR(100)

category           VARCHAR(50)


cost_price         DECIMAL(10,2)

sell_price         DECIMAL(10,2)

reorder_lvl        INT

quantity           INT

supplier_id        INT

<img width="211" height="137" alt="image" src="https://github.com/user-attachments/assets/a63bce91-10ad-4716-8706-a9d929bf7424" />

```sql
UPDATE PRODUCTS
SET reorder_lvl = reorder_lvl *0.7
WHERE product_name LIKE '%cream%' AND quantity > reorder_lvl;
```

**Output:**

<img width="1242" height="442" alt="image" src="https://github.com/user-attachments/assets/7a83c77a-05ed-42e3-bc09-ebd2286720ae" />

**Question 3**
---
For products with a profit % less than 30% of selling price, update the selling price to provide a profit margin of 35% over cost price of the product in the products table.

PRODUCTS TABLE

name               type           


-----------------  ---------------       

product_id         INT         

product_name       VARCHAR(100)       

category           VARCHAR(50)           

cost_price         DECIMAL(10,2)         

sell_price         DECIMAL(10,2)           

reorder_lvl        INT         

quantity           INT            

supplier_id        INT          

<img width="1022" height="263" alt="image" src="https://github.com/user-attachments/assets/01dafa4d-b8f6-48f6-9f79-7bcaf616730b" />

```sql
UPDATE products   
SET sell_price = ROUND(cost_price * (100 + 35) / 100)
WHERE (sell_price - cost_price) / sell_price * 100 < 30;
```

**Output:**

<img width="1233" height="437" alt="image" src="https://github.com/user-attachments/assets/f444f69d-2a63-4d87-87e2-a31fd52c671a" />

**Question 4**
---
Write a SQL statement to Increase quantity of all products by 10% to adjust for surplus stock counted

Products table

---------------
product_id
product_name
category
cost_price
sell_price
reorder_lvl
quantity
supplier_id

```sql
update Products
set quantity=quantity*1.1;
```

**Output:**

<img width="1235" height="527" alt="image" src="https://github.com/user-attachments/assets/8159e76f-3639-4be8-b020-93a2ce08435b" />

**Question 5**
---
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

Employees table

---------------

employee_id

first_name

last_name

email

phone_number

hire_date

job_id

salary

commission_pct

manager_id

department_id

<img width="845" height="138" alt="image" src="https://github.com/user-attachments/assets/0b6fa32c-30a9-423d-8b8d-4fe5c038e875" />

```sql
update EMPLOYEES set email='not available' ,commission_pct ='0.55' where department_id ='110';
```

**Output:**

<img width="1230" height="343" alt="image" src="https://github.com/user-attachments/assets/7b107662-bf1c-4cee-98ef-0dbfb00841d5" />

**Question 6**
---
Write a SQL query to delete a doctor from Doctors table whose Specialization is 'Pediatrics' and First name is 'Michael'.

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization

```sql
DELETE FROM Doctors
WHERE specialization = 'Pediatrics'
AND first_name = 'Michael';
```

**Output:**

<img width="963" height="332" alt="image" src="https://github.com/user-attachments/assets/ab7e4f85-48d3-45f8-ab06-2aebf896ee97" />

**Question 7**
---
Write a SQL query to Delete All Doctors with a NULL Specialization

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization

<img width="521" height="283" alt="image" src="https://github.com/user-attachments/assets/108d9572-a0ce-433b-941b-43b7e8c6ad35" />

```sql
DELETE FROM Doctors
WHERE specialization IS NULL;
```

**Output:**

<img width="962" height="813" alt="image" src="https://github.com/user-attachments/assets/20c4574b-f2bc-4b1b-a79c-109b6e73b7cb" />

**Question 8**
---
Write a SQL query to Delete customers with 'GRADE' 2 and 'CUST_NAME' starting with 'M', and whose 'PAYMENT_AMT' is less than 3000

<img width="1225" height="300" alt="image" src="https://github.com/user-attachments/assets/ab47757b-2ddf-4f84-97f3-14de4e7d6368" />

```sql
DELETE FROM Customer
WHERE GRADE = 2
AND CUST_NAME LIKE 'M%'
AND PAYMENT_AMT < 3000;
```

**Output:**

<img width="1232" height="358" alt="image" src="https://github.com/user-attachments/assets/3c88abb9-4320-4061-8017-18c5d135a29d" />

**Question 9**
---
Write a SQL query to Delete customers with 'GRADE' 3 or 'AGENT_CODE' 'A008' whose 'OUTSTANDING_AMT' is less than 5000

<img width="1232" height="308" alt="image" src="https://github.com/user-attachments/assets/8e893c63-aa6b-455c-ad7e-7849558e0376" />

```sql
DELETE FROM Customer
WHERE GRADE = 3 OR AGENT_CODE = 'A008'
AND OUTSTANDING_AMT < 5000;
```

**Output:**

<img width="1236" height="360" alt="image" src="https://github.com/user-attachments/assets/bcd854d9-12fd-4a18-805f-ed4dfef101e2" />

**Question 10**
---
Write a SQL query to Delete customers from 'customer' table where 'WORKING_AREA' is 'New York'.

<img width="1187" height="391" alt="image" src="https://github.com/user-attachments/assets/64fd706d-7c1a-4f60-be71-b447085bc6a2" />

```sql
DELETE FROM Customer
WHERE WORKING_AREA = 'New York';
```

**Output:**

<img width="1232" height="657" alt="image" src="https://github.com/user-attachments/assets/8246fb7f-1225-42a0-8910-1125412cdd67" />

<img width="1847" height="902" alt="image" src="https://github.com/user-attachments/assets/3ddcc546-4c99-4921-92e7-a508693762ed" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
