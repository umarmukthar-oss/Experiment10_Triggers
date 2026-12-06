# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events such as INSERT, UPDATE, and DELETE.

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed when a specified event occurs on a table or view.

### Types of Triggers
- **BEFORE Trigger:** Executes before an INSERT, UPDATE, or DELETE operation.
- **AFTER Trigger:** Executes after an INSERT, UPDATE, or DELETE operation.
- **Row-level Trigger:** Executes once for each affected row.
- **Statement-level Trigger:** Executes once for the entire SQL statement.

### Basic Syntax

```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE OR AFTER INSERT OR UPDATE OR DELETE
ON table_name
FOR EACH ROW
BEGIN
    -- Trigger logic
END;
/
```

## PROGRAMS

### 1. Write a trigger to log every insertion into a table.

**SQL Code:**

```sql
SET SERVEROUTPUT ON;

-- Create employees table
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(50),
    designation VARCHAR2(30),
    salary NUMBER,
    dept_no NUMBER
);

-- Create employee_log table
CREATE TABLE employee_log (
    emp_id NUMBER,
    emp_name VARCHAR2(50),
    action VARCHAR2(20)
);

-- Create AFTER INSERT trigger
CREATE OR REPLACE TRIGGER trg_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log
    VALUES (:NEW.emp_id, :NEW.emp_name, 'INSERTED');
END;
/

-- Insert a new employee
INSERT INTO employees
VALUES (106, 'David', 'Tester', 32000, 40);

-- Display employee log
SELECT * FROM employee_log;
```

**Output:**

```text
1 row inserted.

EMP_ID   EMP_NAME   ACTION
------   --------   --------
106      David      INSERTED
```

### 2. Write a trigger to prevent deletion of records from a sensitive table.

**SQL Code:**

```sql
-- Create sensitive_data table
CREATE TABLE sensitive_data (
    data_id NUMBER PRIMARY KEY,
    data_name VARCHAR2(50)
);

-- Insert sample record
INSERT INTO sensitive_data
VALUES (1, 'Confidential Record');

-- Create BEFORE DELETE trigger
CREATE OR REPLACE TRIGGER trg_prevent_delete
BEFORE DELETE ON sensitive_data
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(
        -20001,
        'Deletion not allowed on this table.'
    );
END;
/

-- Attempt to delete a record
DELETE FROM sensitive_data
WHERE data_id = 1;
```

**Output:**

```text
Error starting at line:
ORA-20001: Deletion not allowed on this table.
ORA-06512: at "TRG_PREVENT_DELETE", line 3
ORA-04088: error during execution of trigger
'TRG_PREVENT_DELETE'
```

### 3. Write a trigger to automatically update a last_modified timestamp.

**SQL Code:**

```sql
-- Create products table
CREATE TABLE products (
    product_id NUMBER PRIMARY KEY,
    product_name VARCHAR2(50),
    price NUMBER,
    last_modified TIMESTAMP
);

-- Insert sample record
INSERT INTO products
VALUES (101, 'Laptop', 50000, NULL);

-- Create BEFORE UPDATE trigger
CREATE OR REPLACE TRIGGER trg_product_update
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/

-- Update product price
UPDATE products
SET price = 55000
WHERE product_id = 101;

-- Display updated record
SELECT product_id, product_name, price,
       TO_CHAR(last_modified,
       'DD-MON-YYYY HH24:MI:SS') AS last_modified
FROM products;
```

**Output:**

```text
1 row updated.

PRODUCT_ID   PRODUCT_NAME   PRICE    LAST_MODIFIED
----------   ------------   -----    --------------------
101          Laptop         55000    06-DEC-2026 [time]
```

*Note: The timestamp displays the actual date and time when you execute the UPDATE statement.*

### 4. Write a trigger to keep track of the number of updates made to a table.

**SQL Code:**

```sql
-- Create customer_orders table
CREATE TABLE customer_orders (
    order_id NUMBER PRIMARY KEY,
    customer_name VARCHAR2(50),
    amount NUMBER
);

-- Insert sample record
INSERT INTO customer_orders
VALUES (1, 'Arun', 5000);

-- Create audit_log table
CREATE TABLE audit_log (
    update_count NUMBER
);

-- Initialize counter
INSERT INTO audit_log
VALUES (0);

-- Create AFTER UPDATE trigger
CREATE OR REPLACE TRIGGER trg_order_update
AFTER UPDATE ON customer_orders
FOR EACH ROW
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1;
END;
/

-- Update order amount
UPDATE customer_orders
SET amount = 6000
WHERE order_id = 1;

-- Display update count
SELECT * FROM audit_log;
```

**Output:**

```text
1 row updated.

UPDATE_COUNT
------------
1
```

### 5. Write a trigger that checks a condition before allowing insertion into a table.

**SQL Code:**

```sql
-- Create BEFORE INSERT trigger
CREATE OR REPLACE TRIGGER trg_check_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary < 3000 THEN
        RAISE_APPLICATION_ERROR(
            -20002,
            'Salary below minimum threshold.'
        );
    END IF;
END;
/

-- Insert employee with valid salary
INSERT INTO employees
VALUES (107, 'Kiran', 'Developer', 5000, 20);

-- Attempt to insert employee with invalid salary
INSERT INTO employees
VALUES (108, 'John', 'Assistant', 2500, 30);
```

**Output:**

```text
1 row inserted.

Error starting at line:
ORA-20002: Salary below minimum threshold.
ORA-06512: at "TRG_CHECK_SALARY", line 4
ORA-04088: error during execution of trigger
'TRG_CHECK_SALARY'
```

## RESULT

Thus, the PL/SQL trigger programs were created and executed successfully to automate INSERT, UPDATE, and DELETE operations and enforce table-level conditions.

## EXECUTION INSTRUCTIONS

1. Open Oracle SQL Developer.
2. Connect to your Oracle database.
3. Enable output using `SET SERVEROUTPUT ON;`.
4. Execute each program separately using **F5 (Run Script)**.
5. Check the results in the Script Output panel.
6. Capture the output screenshots and upload them to your GitHub repository.

**Important Notes:**
- Execute the table creation statements only once.
- If you already created the `employees` table in Experiment 8, do not create it again. Use the existing table because it has the required columns.
- Execute the programs in order because Program 5 uses the `employees` table created in Program 1.
- The DELETE and invalid INSERT statements intentionally generate errors. These errors demonstrate that the triggers are working.

