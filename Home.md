# ICP7 (Cassandra)
## Introduction
Cassandra is an independent column based No SQL tool where you can create key-space and tables in that key-space. For this ICP, I have created a key-space named "employee" and in this key-space I have created a table named "emp". Then I imported the data into the table and performed several queries. 

## Input & Output
* After I have created the table "emp", I imported the data from 'employee_entries.csv' into the emp table with `COPY employee.emp (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) FROM 'employee_entries.csv' WITH DELIMITER='|' AND HEADER=TRUE;`.
## Limitation/Issues
## References