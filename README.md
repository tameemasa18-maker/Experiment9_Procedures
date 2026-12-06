# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To write and execute PL/SQL programs using procedures and functions to perform mathematical operations and display the results.

## SOFTWARE REQUIRED
- Oracle SQL Developer
- Oracle Database

## PROGRAMS

### 1. Write a procedure to find the square of a given number.

**SQL Code:**
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE find_square(p_num NUMBER)
IS
    v_square NUMBER;
BEGIN
    v_square := p_num * p_num;
    DBMS_OUTPUT.PUT_LINE('Square of ' || p_num || ' is ' || v_square);
END;
/

EXEC find_square(6);
```

**Output:**
```text
Square of 6 is 36
```

### 2. Write a function to calculate the factorial of a given number.

**SQL Code:**
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE FUNCTION get_factorial(p_num NUMBER)
RETURN NUMBER
IS
    v_fact NUMBER := 1;
BEGIN
    IF p_num < 0 OR p_num != TRUNC(p_num) THEN
        RAISE_APPLICATION_ERROR(-20001, 'Enter a non-negative integer');
    END IF;

    FOR i IN 1..p_num LOOP
        v_fact := v_fact * i;
    END LOOP;

    RETURN v_fact;
END;
/

DECLARE
    v_result NUMBER;
BEGIN
    v_result := get_factorial(5);
    DBMS_OUTPUT.PUT_LINE('Factorial is ' || v_result);
END;
/
```

**Output:**
```text
Factorial is 120
```

### 3. Write a procedure to check whether a given number is even or odd.

**SQL Code:**
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE check_even_odd(p_num NUMBER)
IS
BEGIN
    IF MOD(p_num, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(p_num || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(p_num || ' is Odd');
    END IF;
END;
/

EXEC check_even_odd(12);
```

**Output:**
```text
12 is Even
```

### 4. Write a function to reverse a given number.

**SQL Code:**
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE FUNCTION reverse_number(p_num NUMBER)
RETURN NUMBER
IS
    v_num NUMBER := ABS(TRUNC(p_num));
    v_rev NUMBER := 0;
BEGIN
    WHILE v_num > 0 LOOP
        v_rev := (v_rev * 10) + MOD(v_num, 10);
        v_num := TRUNC(v_num / 10);
    END LOOP;

    IF p_num < 0 THEN
        v_rev := -v_rev;
    END IF;

    RETURN v_rev;
END;
/

DECLARE
    v_result NUMBER;
BEGIN
    v_result := reverse_number(1234);
    DBMS_OUTPUT.PUT_LINE('Reversed number is ' || v_result);
END;
/
```

**Output:**
```text
Reversed number is 4321
```

### 5. Write a procedure to print the multiplication table of a given number.

**SQL Code:**
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE print_table(p_num NUMBER)
IS
BEGIN
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(
            p_num || ' x ' || i || ' = ' || (p_num * i)
        );
    END LOOP;
END;
/

EXEC print_table(5);
```

**Output:**
```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## RESULT
Thus, the PL/SQL programs using procedures and functions were written and executed successfully.

## EXECUTION INSTRUCTIONS
1. Open Oracle SQL Developer.
2. Connect to your Oracle database.
3. Enable output using `SET SERVEROUTPUT ON;`.
4. Copy and execute each program separately using **F5 (Run Script)**.
5. Check the output in the Script Output panel.
6. Capture the output screenshots and add them to your GitHub repository.

