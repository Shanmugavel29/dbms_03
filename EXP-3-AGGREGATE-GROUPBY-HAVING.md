# DBMS PRACTICAL – EXPERIMENT 3
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** __________

## EXPERIMENT NO: 3
## TITLE: AGGREGATE FUNCTIONS, GROUP BY AND HAVING CLAUSE

## AIM
To perform aggregate functions such as COUNT, SUM, AVG, MAX and MIN, and to group and filter records using GROUP BY and HAVING clauses.

## SOFTWARE REQUIRED
- MySQL Server
- MySQL Command Line Client / MySQL Workbench

## PROCEDURE
1. Open the `DBMS_Lab` database after completing Experiment 2.
2. Use COUNT to count the number of student records.
3. Use SUM and AVG to calculate the total and average marks.
4. Use MAX and MIN to find the highest and lowest marks.
5. Apply GROUP BY to group students department-wise.
6. Apply HAVING to filter the grouped results based on an aggregate condition.

## PROGRAM
```sql
USE DBMS_Lab;

-- Count the total number of students
SELECT COUNT(*) AS Total_Students
FROM Student;

-- Calculate total marks
SELECT SUM(Marks) AS Total_Marks
FROM Student;

-- Calculate average marks
SELECT AVG(Marks) AS Average_Marks
FROM Student;

-- Find highest and lowest marks
SELECT MAX(Marks) AS Highest_Marks,
       MIN(Marks) AS Lowest_Marks
FROM Student;

-- Group students by department
SELECT Dept_ID, COUNT(*) AS Student_Count
FROM Student
GROUP BY Dept_ID;

-- Display departments having more than one student
SELECT Dept_ID, COUNT(*) AS Student_Count
FROM Student
GROUP BY Dept_ID
HAVING COUNT(*) > 1;

-- Display departments with average marks above 80
SELECT Dept_ID, AVG(Marks) AS Average_Marks
FROM Student
GROUP BY Dept_ID
HAVING AVG(Marks) > 80;
```

## OUTPUT
![Experiment 3 MySQL Output](images/exp3-output.png)

*Note: The image is an illustrative representation of the expected MySQL output. Run the SQL statements in MySQL to obtain your actual execution output.*

## RESULT
Thus, aggregate functions COUNT, SUM, AVG, MAX and MIN were executed successfully. GROUP BY and HAVING clauses were used to group and filter the records.
