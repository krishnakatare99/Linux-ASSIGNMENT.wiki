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

command - 

**12. Display employees who belong to department 50.**

command -  select first_name,last_name,department_id from employees where department_id=50;

<img width="964" height="635" alt="image" src="https://github.com/user-attachments/assets/fbcd2f79-e59e-4029-93e5-0e3b7b5b2936" />


**13. Display employees who belong to departments 20, 50, or 80.**

command - 
 select first_name,last_name,department_id from employees where department_id in(20,50,80);

<img width="1066" height="56" alt="image" src="https://github.com/user-attachments/assets/1038b91b-9d7d-4127-bfa2-513ae8f900ab" />
<img width="768" height="843" alt="image" src="https://github.com/user-attachments/assets/c72fc85e-3b1e-4bf4-acf2-cf1b1ca2ba30" />


**14. Display employees whose salary is not between 5,000 and 10,000.**


**15. Display employees whose first name starts with the letter A.**

command -  select first_name from employees where first_name like 'A%'

<img width="808" height="375" alt="image" src="https://github.com/user-attachments/assets/27fe0d0c-7d85-432c-8d64-b5d45f4ff46f" />


**16. Display employees whose last name contains the letters an.**

command - select last_name from employees where last_name like '%an%';

<img width="654" height="383" alt="image" src="https://github.com/user-attachments/assets/5e0dc969-8f22-40a8-8b38-817fc053e113" />


17. Display employees who do not belong to department 50.

command - 


18. Display employees whose COMMISSION_PCT is not null.

command - 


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













