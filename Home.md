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
* `select lastname, jobtitle and salary from emp where hiredate='2000-02-18' allow filtering;` displays lastname, jobtitle, salary of the employees if the hiredate is 2000-02-18.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/3.PNG)
* `select lastname, salary from emp;` displays lastname and salary of all the employees.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/4.PNG)
* `select lastname, salary, managerid from emp where salary=45000 allow filtering;` displays lastname, salary and managerid of the employees if their salary is equal to 45000
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/5.PNG)

### Bonus Question 
* I have created a custom index to use LIKE operator with this line of command `CREATE CUSTOM INDEX  fn_prefix ON emp (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex';`
* I have also created two functions to get the length of lastNames and change the string with 1st letter being capital and rest of the letters being lowercase.
*  `create or replace function employee.length(column text) returns NULL on NULL input returns int language javascript as $$ column.length $$;` creates a custom function that returns length of the string.
* `create or replace function employee.firstLetterUpper(s text) returns NULL on NULL input returns text language javascript as $$ s.charAt(0).toUpperCase() + s.slice(1).toLowerCase() $$;` creates a custom function that changes the string into 1st letter in capital and rest of the letters in lowercase.
* `select firstLetterUpper(lastname) as lastname, length(lastname) as lengthOfLastname from emp where lastname LIKE 'G%';` displays lastname in "Name" (1st letter capital, rest of the letter lowercase) format and length of the lastname if lastnames starts with G.
![](https://github.com/paul-gmz/ICP7/blob/master/documentation/bonus.PNG) 
## Limitation/Issues
I was having some issues while creating custom functions and index but after doing some research and looking at the documents i figured it out. 
## References
https://docs.datastax.com/en/dse/5.1/cql/cql/cql_reference/cql_commands/cqlCreateIndex.html
https://docs.datastax.com/en/dse/5.1/cql/cql/cql_reference/cql_commands/cqlCreateFunction.html