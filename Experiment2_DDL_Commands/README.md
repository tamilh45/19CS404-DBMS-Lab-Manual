# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--

Create a table named `Attendance` with the following constraints:

- `AttendanceID` as INTEGER should be the primary key.
- `EmployeeID` as INTEGER should be a foreign key referencing the Employee table.
- `AttendanceDate` as DATE.
- `Status` as TEXT should be one of 'Present', 'Absent', 'Leave'.

<img width="1046" height="132" alt="image" src="https://github.com/user-attachments/assets/0f96e6d0-b01f-49dd-ba7b-eb7403ba8238" />


```sql
CREATE TABLE Attendance(
AttendanceID INTEGER PRIMARY KEY,
EmployeeID INTEGER,
AttendanceDate DATE,
Status TEXT CHECK(Status='Present'OR Status='Absent'OR Status='Leave'),
FOREIGN KEY(EmployeeID) REFERENCES Employees(EmployeeID)
);
```

**Output:**

<img width="1275" height="256" alt="image" src="https://github.com/user-attachments/assets/3002638b-f348-43ab-881e-ac3830acfa86" />


**Question 2**
---
Create a table named Members with the following columns:

- MemberID as INTEGER
- MemberName as TEXT
- JoinDate as DATE

For example:

<img width="632" height="137" alt="image" src="https://github.com/user-attachments/assets/5abc99d6-ae2d-429a-a4c3-710ff15df2ef" />

```sql
CREATE TABLE Members (
    MemberID INTEGER,
    MemberName TEXT,
    JoinDate DATE
);
```

**Output:**

<img width="1253" height="312" alt="image" src="https://github.com/user-attachments/assets/dd4f1589-989f-417f-b8c9-25f390227620" />


**Question 3**
---
Insert a record with EmployeeID 001, Name Sarah Parker, Position Manager, Department HR, and Salary 60000 into the Employee table.

For example:

<img width="667" height="103" alt="image" src="https://github.com/user-attachments/assets/7ab0d667-5a97-48e0-be49-2b0614d076c7" />



```sql
INSERT INTO Employee(EmployeeID,Name,Position,Department,Salary) VALUES (1,'Sarah Parker','Manager','HR',60000);
```

**Output:**

<img width="1212" height="200" alt="image" src="https://github.com/user-attachments/assets/1d03ffc2-13ea-4ad3-9cbe-c825ec90d2c3" />


**Question 4**
---
Write a SQL Query  to add attribute Date_of_joining as Date and rename the attribute job_title as Designation in the table 'Employees'

For example:

<img width="643" height="162" alt="image" src="https://github.com/user-attachments/assets/a1ef6dfd-4062-42e9-9371-c1fb8e5f22e5" />

```sql
ALTER TABLE Employees
ADD COLUMN Date_of_joining Date;

ALTER TABLE Employees
RENAME COLUMN job_title TO Designation;
```

**Output:**

<img width="1221" height="257" alt="image" src="https://github.com/user-attachments/assets/4815681e-41cc-4ad2-bd2c-25fd6cd5b6ff" />


**Question 5**
---
Create a new table named contacts with the following specifications:

- contact_id as INTEGER and primary key.
- first_name as TEXT and not NULL.
- last_name as TEXT and not NULL.
- email as TEXT.
- phone as TEXT and not NULL with a check constraint to ensure the length of phone is at least 10 characters.

<img width="1252" height="127" alt="image" src="https://github.com/user-attachments/assets/add3543f-3950-4e2c-84ee-ce26731ca657" />


```sql

CREATE TABLE contacts(
contact_id INTEGER primary key,
first_name TEXT not null,
last_name TEXT not null,
email TEXT,
phone TEXT not null check(length(phone)>=10));
```

**Output:**

<img width="1266" height="282" alt="image" src="https://github.com/user-attachments/assets/6601af60-27d7-4f38-b566-3004b9003748" />


**Question 6**
---
Write a SQL query to modify the Student_details table by adding a new column Email of type VARCHAR(50) and updating the column MARKS to have a default value of 0.

<img width="952" height="126" alt="image" src="https://github.com/user-attachments/assets/5e0650b6-ec93-420a-8aae-05297ca5389d" />


```sql

ALTER TABLE Student_details
ADD COLUMN Email VARCHAR(50);
ALTER TABLE Student_details
ADD COLUMN MARKS default 0;
```

**Output:**

<img width="1272" height="210" alt="image" src="https://github.com/user-attachments/assets/6335e858-452f-4761-9d84-7fb227a4b4ac" />

**Question 7**
---
Create a table named Invoices with the following constraints:

- InvoiceID as INTEGER should be the primary key.
- InvoiceDate as DATE.
- Amount as REAL should be greater than 0.
- DueDate as DATE should be greater than the InvoiceDate.
- OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

<img width="1116" height="122" alt="image" src="https://github.com/user-attachments/assets/020ecd84-be49-433e-a779-1b6049825a30" />


```sql

CREATE TABLE Invoices(
InvoiceID INTEGER PRIMARY KEY,
InvoiceDate DATE,
Amount REAL CHECK(Amount>0),
DueDate DATE CHECK(DueDate>InvoiceDate),
OrderID INTEGER,
FOREIGN KEY(OrderID) REFERENCES Orders(OrderID));
```

**Output:**

<img width="1283" height="257" alt="image" src="https://github.com/user-attachments/assets/e651123a-06e8-44e2-85a4-ccc927f26254" />


**Question 8**
---
Insert all employees from Former_employees into Employee

Table attributes are EmployeeID, Name, Department, Salary

<img width="442" height="155" alt="image" src="https://github.com/user-attachments/assets/6692d8c3-4a94-4ac9-812c-4ae9141a874e" />


```sql

INSERT INTO Employee(EmployeeID, Name, Department, Salary)
SELECT EmployeeID, Name, Department, Salary
FROM Former_employees;
```

**Output:**

<img width="811" height="222" alt="image" src="https://github.com/user-attachments/assets/960cbe82-ae34-412e-9315-349841e763a0" />

**Question 9**
---
Create a table named Orders with the following constraints:

- OrderID as INTEGER should be the primary key.
- OrderDate as DATE should be not NULL.
- CustomerID as INTEGER should be a foreign key referencing Customers(CustomerID).

<img width="972" height="122" alt="image" src="https://github.com/user-attachments/assets/f28ba8e8-41db-4b10-919b-45a89437510c" />

```sql

CREATE TABLE Orders(
OrderID INT PRIMARY KEY,
OrderDate DATE NOT NULL,
CustomerID INT,
FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID));
```

**Output:**

<img width="1256" height="240" alt="image" src="https://github.com/user-attachments/assets/c72d4dfb-dd2e-48b1-b8ba-05033a2f47b6" />

**Question 10**
---
Write a SQL Query for inserting the below values in the table Customers

<img width="517" height="157" alt="image" src="https://github.com/user-attachments/assets/3265d11d-a4fb-400e-9402-19ee341bc08d" />

```sql
INSERT INTO Customers(ID,NAME,AGE,ADDRESS,SALARY) VALUES(1,'Ramesh',32,'Ahmedabad',2000);
INSERT INTO Customers(ID,NAME,AGE,ADDRESS,SALARY) VALUES(2,'Khilan',25,'Delhi',1500);
INSERT INTO Customers(ID,NAME,AGE,ADDRESS,SALARY) VALUES(3,'Kaushik',23,'Kota',2000);
```

**Output:**

<img width="1013" height="227" alt="image" src="https://github.com/user-attachments/assets/ace9e0b3-b6c4-4129-8ea8-e4a010ea0047" />


<img width="1837" height="903" alt="image" src="https://github.com/user-attachments/assets/9cf5b9b6-95ae-4017-b100-222e02ca8fdc" />

## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
