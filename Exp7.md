# GROUP BY & ADVANCED QUERIES (EMPLOYEE TABLE)

## 1. Compute the no. of days remaining in this year

```sql
SELECT DATEDIFF('2026-12-31', CURDATE()) AS REMAINGING_DAYS;
```

## 2. Find the highest and lowest salaries and the difference between them

```sql
SELECT 
MAX(SAL) AS MAXIMUM_SALARY,
MIN(SAL) AS MINIMUM_SALARY,
MAX(SAL) - MIN(SAL) AS SALARY_DIFF
FROM EMPLOYEE;
```

## 3. List employees whose commission is greater than 25% of their salaries

```sql
SELECT * FROM EMPLOYEE
WHERE COMM > SAL * 0.25;
```

## 4. Make a query that displays salary in dollar format

```sql
SELECT CONCAT('$', SAL/90.97) AS SALARY_IN_DOLLARS FROM EMPLOYEE;
```

## 5. Create a matrix query to display job, salary by department number, and total salary

```sql
SELECT JOB,
SUM(CASE WHEN DEPTNO = 10 THEN SAL ELSE 0 END) AS DEPTNO_10,
SUM(CASE WHEN DEPTNO = 20 THEN SAL ELSE 0 END) AS DEPTNO_20,
SUM(CASE WHEN DEPTNO = 30 THEN SAL ELSE 0 END) AS DEPTNO_30,
SUM(CASE WHEN DEPTNO = 40 THEN SAL ELSE 0 END) AS DEPTNO_40,
SUM(SAL) AS TOTAL_SAL
FROM EMPLOYEE
GROUP BY JOB;
```

## 6. Display total number of employees hired in 1980, 1981, 1982, and 1983

```sql
SELECT YEAR(HIREDATE), COUNT(*) AS TOTAL_EMPLOYEE_HIRED_ON_THAT_YEAR
FROM EMPLOYEE
GROUP BY YEAR(HIREDATE);
```

## 7. Query to get the last Sunday of any month

```sql
SELECT DATE_SUB(
LAST_DAY(CURDATE()),
INTERVAL(DAYOFWEEK(LAST_DAY(CURDATE())) - 1) DAY) AS LAST_SUNDAY;
```

## 8. Display department numbers and total number of employees in each department

```sql
SELECT DEPTNO, COUNT(*) AS TOTAL_COUNT
FROM EMPLOYEE
GROUP BY DEPTNO;
```

## 9. Display the various jobs and total number of employees in each job group

```sql
SELECT JOB, COUNT(*) AS TOTAL_EMPLOYEE
FROM EMPLOYEE
GROUP BY JOB;
```

## 10. Display department numbers and total salary for each department

```sql
SELECT DEPTNO, SUM(SAL) AS TOTAL_SAL 
FROM EMPLOYEE
GROUP BY DEPTNO;
```