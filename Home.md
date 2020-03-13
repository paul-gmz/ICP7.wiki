# ICP7 (Cassandra)
## Introduction
Cassandra is an independent column based No SQL tool where you can create key-space and tables in that key-space. For this ICP, I have created a key-space named "employee" and in this key-space I have created a table named "emp". Then I imported the data into the table and performed several queries. 

## Input & Output
* After I have created the table "emp", I imported the data from 'employee_entries.csv' into the emp table with `COPY employee.emp (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) FROM 'employee_entries.csv' WITH DELIMITER='|' AND HEADER=TRUE;`.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/import_1.PNG)
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/import_2.PNG)
* I inserted few more records into the table. Then I performed all the queries. `select employee_id, lastname, jobtitle, hiredate from emp;` displays employee_id, lastname, jobtitle, hiredate for all the employees.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/1.PNG)
* `select lastname, salary from emp where jobtitle='clerk' allow filtering;` displays lastname and salary of the employees if their jobtitle is clerk. I received 2 records. As I inserted few employee records whose title is clerk.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/2.PNG)
* `select lastname, jobtitle, salary from emp where hiredate='2000-02-18' allow filtering;` displays lastname, jobtitle, salary of the employees whose hiredate is 2000-02-18.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/3.PNG)
## Limitation/Issues
## References