# SECTION A - BASIC SELECT

**1. Display all columns and all records from the EMPLOYEES table.**

Command - desc employees;

<img width="919" height="385" alt="image" src="https://github.com/user-attachments/assets/33ec93c6-aaac-4ec1-bfa7-d06d66f4c829" />


**2. Display the EMPLOYEE_ID, FIRST_NAME, LAST_NAME, and SALARY of all employees.**

Command - select EMPLOYEE_ID, FIRST_NAME, LAST_NAME,salary from employees;

<img width="1151" height="683" alt="image" src="https://github.com/user-attachments/assets/397f13df-8eda-49b5-b2ba-7776bdce6b11" />


**3. Display FIRST_NAME, LAST_NAME, and JOB_ID from the EMPLOYEES table.**

command - > select FIRST_NAME, LAST_NAME, JOB_ID from employees;

<img width="723" height="673" alt="image" src="https://github.com/user-attachments/assets/35bc7071-7b17-4b56-abee-28fa1cb2fc69" />


**4. Display the employee's FIRST_NAME and SALARY. Rename the columns as EMPLOYEE_NAME and**
**MONTHLY SALARY.**

command - select first_name||' '||  salary  "EMPLOYEE_NAME and MONTHLY SALARY" from employees;

<img width="992" height="629" alt="image" src="https://github.com/user-attachments/assets/a85bc8f3-3688-437c-bd54-597ea7126e34" />


**5. Display the employee's FIRST_NAME, SALARY, and annual salary of every employee.**

command -> select first_name, salary, salary*12 "ANNUAL SALARY" from employees;

<img width="924" height="626" alt="image" src="https://github.com/user-attachments/assets/e39f4a5f-40de-4858-995b-5093e9c18281" />


**6. Display the employee's FIRST_NAME and salary after adding a 10% increment.**

command -  select first_name, salary, salary+salary*0.1 from employees;

<img width="797" height="628" alt="image" src="https://github.com/user-attachments/assets/65404f84-8180-434c-8c02-5a87ac9190d2" />

**7. Display all unique DEPARTMENT_ID values from the EMPLOYEES table.**

command - select department_id from employees;

<img width="569" height="627" alt="image" src="https://github.com/user-attachments/assets/96e34b7e-d8ca-4061-b1c9-36d39128025c" />


8. **Display the employee's first name and last name as a single column named FULL_NAME.**

command -  select first_name||' '||Last_name "FULL_NAME" from Employees;

<img width="790" height="628" alt="image" src="https://github.com/user-attachments/assets/cb712277-8fed-4313-82e3-f028221453d6" />


# SECTION B - WHERE CLAUSE & OPERATORS

**9. Display all employees whose salary is greater than 10,000.**

command -  select first_name, salary from employees where salary > 10000;

<img width="750" height="499" alt="image" src="https://github.com/user-attachments/assets/976a49fc-6d5f-41cf-8080-dc13fe887a2c" />


**10. Display all employees whose salary is less than or equal to 5,000.**

command - select first_name, salary from employees where salary<=5000;

<img width="815" height="536" alt="image" src="https://github.com/user-attachments/assets/3c8c1373-4883-4420-8fee-efb5d08311a3" />


**11. Display employees whose salary is between 5,000 and 10,000.**

command - SELECT employee_id, first_name, last_name, salary FROM employees
WHERE salary BETWEEN 5000 AND 10000;

<img width="829" height="756" alt="image" src="https://github.com/user-attachments/assets/37cbfafb-ec75-4652-bebb-883fc727fbe9" />


**12. Display employees who belong to department 50.**

command -  select first_name,last_name,department_id from employees where department_id=50;

<img width="964" height="635" alt="image" src="https://github.com/user-attachments/assets/fbcd2f79-e59e-4029-93e5-0e3b7b5b2936" />


**13. Display employees who belong to departments 20, 50, or 80.**

command - 
 select first_name,last_name,department_id from employees where department_id in(20,50,80);

<img width="1066" height="56" alt="image" src="https://github.com/user-attachments/assets/1038b91b-9d7d-4127-bfa2-513ae8f900ab" />
<img width="768" height="843" alt="image" src="https://github.com/user-attachments/assets/c72fc85e-3b1e-4bf4-acf2-cf1b1ca2ba30" />


**14. Display employees whose salary is not between 5,000 and 10,000.**

command - SELECT employee_id, first_name, last_name, salary FROM employees
WHERE salary NOT BETWEEN 5000 AND 10000;

<img width="895" height="464" alt="image" src="https://github.com/user-attachments/assets/ceb06e40-af61-49cc-b8dc-af557f5f1f85" />



**15. Display employees whose first name starts with the letter A.**

command -  select first_name from employees where first_name like 'A%'

<img width="808" height="375" alt="image" src="https://github.com/user-attachments/assets/27fe0d0c-7d85-432c-8d64-b5d45f4ff46f" />


**16. Display employees whose last name contains the letters an.**

command - select last_name from employees where last_name like '%an%';

<img width="654" height="383" alt="image" src="https://github.com/user-attachments/assets/5e0dc969-8f22-40a8-8b38-817fc053e113" />


**17. Display employees who do not belong to department 50.**

command - SELECT employee_id, first_name, last_name, department_id FROM employees
WHERE department_id <> 50;

<img width="843" height="654" alt="image" src="https://github.com/user-attachments/assets/7c796c47-6725-4d4f-8474-d1896335f043" />


**18. Display employees whose COMMISSION_PCT is not null.**

command - SELECT employee_id,first_name,last_name,commission_pct FROM employees
WHERE commission_pct IS NOT NULL;

<img width="858" height="645" alt="image" src="https://github.com/user-attachments/assets/b47bebd4-4577-4740-a530-095c03370212" />



# SECTION C - OPERATORS & CONCATENATION (||)

**19. Display each employee's first name and last name as FIRST_NAME LAST_NAME using the Oracle**
**concatenation operator ||.**

command -  select first_name||' '||last_name "FIRST_NAME LAST_NAME" from employees;

<img width="935" height="352" alt="image" src="https://github.com/user-attachments/assets/0ae76629-e71f-4222-955b-4d90a0b1b556" />

**20. Display each employee's name in the following format: Employee: Steven King using |.**

command -  select 'EMPLOYEE: '||first_name||' '||last_name from employees;

<img width="751" height="343" alt="image" src="https://github.com/user-attachments/assets/1abba1c0-b1c1-4276-b70d-e280fbfed546" />


**21. Display each employee's name and salary in the following format: Steven earns 24000 per month**
**using ||.**

command - select first_name||' earns '||salary||' per month' from employees;


<img width="824" height="217" alt="image" src="https://github.com/user-attachments/assets/94e16a2a-3205-49bb-8c7f-4891f4740e94" />


**22. Display the following information using ||: Steven King works as AD_PRES.**

command -  select  first_name||' '||last_name ||'works as AD_PRES' from employees;

<img width="884" height="340" alt="image" src="https://github.com/user-attachments/assets/f956cc18-16fd-471c-9ac6-fa5d19eb91c1" />


**23. Display each employee's name and department ID in the following format: Steven King - Department**
**90**

command - select first_name||' '||last_name||' department '||department_id from employees;

<img width="1017" height="340" alt="image" src="https://github.com/user-attachments/assets/a33dd14c-931e-4d82-89a8-789d41681c82" />


# SECTION D - SINGLE-ROW FUNCTIONS

**24. Display all employee first names in uppercase.**

command-  select UPPER(First_Name) from employees;

<img width="527" height="345" alt="image" src="https://github.com/user-attachments/assets/accb60dc-83e6-451d-96c1-e577634c204f" />


**25. Display all employee last names in lowercase.**

command-  select LOWER(Last_Name) from employees;

<img width="508" height="337" alt="image" src="https://github.com/user-attachments/assets/97e09b8e-0e03-41b9-abf1-10a9f304fc35" />


**26. Display each employee's first name and the number of characters in the first name.**

command -  SELECT first_name, LENGTH(first_name) AS name_length
FROM employees;

<img width="652" height="351" alt="image" src="https://github.com/user-attachments/assets/15cac864-7ecb-4971-8791-1a2ca34f16b8" />


**27. Display each employee's first name and the first three characters of the name.**

command - 
SELECT first_name, SUBSTR(first_name, 1, 3) AS first_three_chars
FROM employees;


<img width="824" height="355" alt="image" src="https://github.com/user-attachments/assets/143cf70a-4387-485a-87d3-7a9707ad2909" />



**28. Display each employee's salary rounded to the nearest thousand.**

command -  SELECT first_name, ROUND(salary, -3) AS rounded_salary
FROM employees;

<img width="711" height="355" alt="image" src="https://github.com/user-attachments/assets/12b87108-a568-4376-a588-d3ec23b89d13" />



**29. Display each employee's salary and the remainder when the salary is divided by 1,000.**

command - SELECT first_name, salary, MOD(salary, 1000) AS remainder
FROM employees;

<img width="715" height="374" alt="image" src="https://github.com/user-attachments/assets/143a3191-c8c3-456b-a128-af66c00d9a8a" />


**30. Display each employee's first name after replacing every occurrence of the letter a with @.**

command - SELECT first_name, REPLACE(first_name, 'a', '@') AS modified_name
FROM employees;

<img width="794" height="385" alt="image" src="https://github.com/user-attachments/assets/862c3d6c-e133-4060-a8db-0334d6132ebc" />


# SECTION E - DATE FUNCTIONS

**31. Display the employee's first name and HIRE_DATE.**

command - select first_name, hire_date from employees;

<img width="559" height="341" alt="image" src="https://github.com/user-attachments/assets/80dd6137-9758-4339-b0ac-767477d8615f" />


**32. Display the employee's first name and hire date in the format DD-MON-YYYY.**

command -  SELECT first_name, TO_CHAR(hire_date, 'DD-MON-YYYY') AS hire_date
FROM employees;


<img width="800" height="360" alt="image" src="https://github.com/user-attachments/assets/dac3c059-f4be-4096-8c67-532f2fd18616" />




**33. Display the employee's first name and the number of months they have worked in the company using**
**MONTHS_BETWEEN().**

command - SELECT first_name, MONTHS_BETWEEN(SYSDATE, hire_date) AS months_worked FROM employees;


<img width="847" height="341" alt="image" src="https://github.com/user-attachments/assets/8da2cff0-536f-46b9-bbaa-3b9b901c01a4" />



**34. Display the employee's first name and calculate the date exactly 6 months after their HIRE_DATE**.

command - SELECT first_name, ADD_MONTHS(hire_date, 6) AS date_after_6_months FROM employees;


<img width="617" height="390" alt="image" src="https://github.com/user-attachments/assets/64e564b0-440e-482d-8d62-855a0984a34e" />


**35. Display the employee's first name and calculate the date 30 days after their HIRE_DATE.**

command - SELECT first_name, hire_date + 30 AS date_after_30_days FROM employees;

<img width="488" height="376" alt="image" src="https://github.com/user-attachments/assets/fe1319f6-d49d-454c-88fa-b32f17c92677" />


**36. Display employees who were hired after 01-JAN-2005.**

command - SELECT first_name, hire_date FROM employees WHERE hire_date > TO_DATE('01-JAN-2005', 'DD-MON-YYYY');


<img width="581" height="395" alt="image" src="https://github.com/user-attachments/assets/2e83bc35-c6f0-46d7-a282-e2f820453122" />


**37. Display employees who were hired during the year 2006.**

command - SELECT first_name, hire_date FROM employees
WHERE hire_date BETWEEN TO_DATE('01-JAN-2006', 'DD-MON-YYYY') AND TO_DATE('31-DEC-2006', 'DD-MON-YYYY');


<img width="682" height="408" alt="image" src="https://github.com/user-attachments/assets/e8a2390b-0583-4818-9fa7-30df4155ec1a" />


# SECTION F - MULTI-ROW / AGGREGATE FUNCTIONS

**38. Find the total number of employees in the EMPLOYEES table.**

command - select count(*) from employees;

<img width="444" height="133" alt="image" src="https://github.com/user-attachments/assets/907ac647-ed81-479c-8e11-195d35271b28" />


**39. Find the total salary paid to all employees.**

 command -  select sum(salary) from employees;

<img width="470" height="132" alt="image" src="https://github.com/user-attachments/assets/3c94ca60-fa23-4a9b-91e1-46df8a8443ce" />


**40. Find the average salary of all employees.**

command -  select avg(salary) from employees;

<img width="496" height="128" alt="image" src="https://github.com/user-attachments/assets/2934d0e0-015a-4153-b4cb-576de9b72866" />


**41. Find the highest and lowest salary in the company.**

command - select max(salary), min(salary) from employees;

<img width="622" height="128" alt="image" src="https://github.com/user-attachments/assets/b8c288fb-0776-4637-b87a-231c5d866702" />


**42. Find the total number of employees who receive a commission.**

command -  SELECT COUNT(commission_pct) from employees;

<img width="574" height="140" alt="image" src="https://github.com/user-attachments/assets/f04f3d62-7843-4a31-a180-07c85eb513fd" />



# SECTION G - GROUP BY


**43. Display the number of employees in each department.**

count -  select department_id, COUNT(*) from employees group by department_id;

<img width="836" height="428" alt="image" src="https://github.com/user-attachments/assets/330ff50a-a59a-4916-93b2-9665329f4864" />



**44. Display the total salary paid for each department.**

command - select department_id, sum(salary) from employees group by department_id;

<img width="890" height="467" alt="image" src="https://github.com/user-attachments/assets/20396532-48ef-45ed-b9c7-693455ebe4f3" />


**45. Display the average salary for each department.**

command -  select department_id, avg(salary) from employees group by department_id;

<img width="920" height="421" alt="image" src="https://github.com/user-attachments/assets/acc405d5-a42b-4a42-89ff-bc69e1165328" />



**46. Display the highest salary for each job ID.**

command -  SELECT job_id, MAX(salary) AS highest_salarynFROM employees
GROUP BY job_id

<img width="465" height="713" alt="image" src="https://github.com/user-attachments/assets/08af6e40-acee-490d-b381-76e8a7ca5037" />


# SECTION H - JOINS

**47. Display the following information for every employee: Employee ID, First Name, Last Name,**
**Department Name. Join EMPLOYEES and DEPARTMENTS.**

command -SELECT
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name
FROM employees e JOIN departments d ON e.department_id = d.department_id;

<img width="469" height="184" alt="image" src="https://github.com/user-attachments/assets/7895f70d-8d73-438b-b395-6e9ca7211bdc" />
<img width="880" height="582" alt="image" src="https://github.com/user-attachments/assets/3e6e5b6e-09f1-4fe9-a71b-46246ab9bac2" />




**48. Display the following information: Employee Name, Job ID, Job Title, Salary. Join EMPLOYEES and**
**JOBS.**

command - SELECT
    e.first_name || ' ' || e.last_name AS employee_name,
    e.job_id,
    j.job_title,
    e.salary
FROM employees e JOIN jobs j
    ON e.job_id = j.job_id;

<img width="665" height="192" alt="image" src="https://github.com/user-attachments/assets/59cdd8f7-e287-4011-a12e-b8dac4850745" />
<img width="882" height="603" alt="image" src="https://github.com/user-attachments/assets/e4b2037b-0401-4d84-b765-157101013c63" />



**49. Display the following information: Employee ID, Employee Name, Department Name, Job Title,**
**Salary. Use EMPLOYEES, DEPARTMENTS, and JOBS.**

command - SELECT
    e.employee_id,
    e.first_name || ' ' || e.last_name AS employee_name,
    d.department_name,
    j.job_title,
    e.salary
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id
JOIN jobs j
    ON e.job_id = j.job_id;


<img width="836" height="249" alt="image" src="https://github.com/user-attachments/assets/ff0f8551-ee69-46d9-aa07-2974d35d54e9" />
<img width="597" height="566" alt="image" src="https://github.com/user-attachments/assets/b087a7ae-b18a-4411-9e7d-4b67bf026416" />




**50. Display every department along with the number of employees working in each department.**
**Departments with zero employees must also be displayed.**

command - SELECT
    d.department_name,
    COUNT(e.employee_id) AS employee_count
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
ORDER BY d.department_id;


<img width="708" height="476" alt="image" src="https://github.com/user-attachments/assets/bb0f57dc-1dee-4bab-a84e-479bb3b058e0" />






