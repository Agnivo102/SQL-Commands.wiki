Any meaningful information is data. 

Any place where data is stored is a database. Maximum of them are unstructured database. 

If the data is in row and column format then its a structured database. 

d is data. db is database. ms is management system. 

With a dbms we can't form relation between multiple database. 

So there came the concept of rdbms. 

Any application that follows 12 rules of cords can be called a rdbms. 

We use database for transaction like entering some values, retrieving some values. 

Each column is called field, each row is called record. 

Transactions can only be done through SQL. 

All transaction follows property of ACID :- 

A :- Atomicity:- Any transaction that begins must begin. In between if its interrupted is not a transaction. 

C :-  Consistency :- The volume of data before the transaction and after the transaction is the same. 

I :- Isolation:- All transactions are Isolated to each other. 

D :- Durability :- When I saved data into the database it will remain the same unless someone changes it. 

If the database is in server we can use a tool called SQL+ to connect to that database. To interact with the database we will use SQL. 

SQL :-  5 types

DDL : Data Definition Language 
DML : Data Manipulation Language 
DCL : Data Control Language
TCL : Transaction Control Language
DQL : Data Query Language


DDL               DML          DCL          TCL           DQL
Create          Insert        Grant     Commit  Select
Alter              Update     Revoke  Rollback
Drop              Delete
Truncate 

In a linux system there is a system directory etc. Inside there is a file oratab which contains information about databases. 


<img width="977" height="592" alt="image" src="https://github.com/user-attachments/assets/5d29f0d2-2a06-4d8b-8ce0-7665cfe75964" />

Forget the comments. Look at the last 2 lines. They are the databases in the system. 

In linux every thing is a process. A database running is also a process. Lets check is the database is running or not.

ps -ef | grep pmon :- pmon is process monitor of oracle database in linux.  

<img width="730" height="130" alt="image" src="https://github.com/user-attachments/assets/5ed383cc-a8b1-4958-829b-154064fb284e" />

This database is running. 


. oraenv :- Set up an oracle environment

give the database name. 


<img width="802" height="164" alt="image" src="https://github.com/user-attachments/assets/61c390ea-58ac-466a-ba58-9ebbe13d99f3" />


sqlplus hr/oracle : sqlplus is the tool to connect with a database. Database can be anywhere but we need sqlplus to connect to it. hr is the user name. oracle is the password. 


<img width="778" height="293" alt="image" src="https://github.com/user-attachments/assets/f576037e-19cc-443c-9f98-781f5eead370" />


The database environment is open. You can write SQL statements in this. 

show user: to know who am I, like whoami in linux.

Also sql is not case sensetive

<img width="285" height="111" alt="image" src="https://github.com/user-attachments/assets/b95a5b49-a0c7-4862-b071-90d44f622615" />


clear screen : to clear the screen.

3 ways to get out of sqlplus:- 
i. Press !. This will temporarily exit the sqlplus. If typed "exit" here it will again go into the sqlplus. 
ii. Press ho. This will also temporarily exit the sqlplus. If typed "exit" here it will again go into the sqlplus. 
iii. Press exit. This will also permanently exit the sqlplus.

Shift cmd c copies in linux. 


Data center is the building which stores the server. These server store the data base. 

Database has objects. Objects are tables, views, functions, triggers, procedures, cursors, packages. We store data in the objects. 

Table and views are 2 types of objects we will deal with. 

Select * from tab; :- tab is a table which will store all the object or tables information of the user. ';' explain to the system that the query is completed. 

<img width="900" height="866" alt="image" src="https://github.com/user-attachments/assets/dc57d353-85eb-4feb-8bfe-fbb661ca0e05" />


The answer is in an unstructured format. Because the first column tname is taking so much space. For that



col tname for a20 :- col is the short form of column. tname is the name of the column. for a20 will only take 20 characters for the column tname. 


<img width="548" height="425" alt="image" src="https://github.com/user-attachments/assets/ede4d3f4-44f8-401d-8595-9af79c155e46" />




r :- r means repeat last command. 



l :- Display  the last queries used. 

We store mainly in tables. 

desc tablename :- Description of the table. Like the name of its fields (columns), their types, and whether the values of them can be null or not. 

<img width="767" height="324" alt="image" src="https://github.com/user-attachments/assets/5bd4e934-09af-4620-9897-d4eca08ef865" />



set line 100 :- set that the screen will display 100 characters in a single line so that there are no overlap. 



set pagesize 150 :- set the page size over 150. 



Select employee_id, salary from employees:

<img width="1038" height="970" alt="image" src="https://github.com/user-attachments/assets/10b46051-2874-4008-8172-f74efd828530" />

Lets increase the page size.


<img width="880" height="921" alt="image" src="https://github.com/user-attachments/assets/0336b5d5-2f9f-4735-8836-3b2526dac275" />



Display these 2 columns. 

Select employee_id as empno, salary as "Montly Salary" from employees;

<img width="888" height="827" alt="image" src="https://github.com/user-attachments/assets/fe15e667-a200-4840-9d05-e5e9bb280cb1" />



Display these 2 couluns but with these new names as the heading. When using any special character as an alias put it inside double quote. Also without double quotes it will only display in capital letter format. Inside double quotes any format we give will display. 



Select employee_id as empno, (salary * 12) "Yearly Salary" from employees; 


<img width="919" height="473" alt="image" src="https://github.com/user-attachments/assets/ab100f04-f968-4180-b5ed-13fabeb6bfee" />



as is not mandatory. It will still take the alias. 


Select employee_id empno, first_name as "First Name", last_name "Last name", salary as "Montly Salary", (salary *10)/100 "PF" from employees;

Select employee_id empno, first_name || last_name "Full name", salary as "Montly Salary", (salary *10)/100 "PF", salary * 4 "Queterly Salary" from employees where salary > 10000;

<img width="1895" height="932" alt="image" src="https://github.com/user-attachments/assets/7bc44f93-1cc6-487a-9d31-f393f6e45765" />


Select employee_id as empno, first_name || last_name "Full Name", salary "Montly Salary" from employees;

|| (double pipeline ) is called concatenate operator.  
This one wil not have a space between first name and last name. So, 

Select employee_id empno, first_name || ' ' || last_name "Full name", salary as "Montly Salary", (salary *10)/100 "PF", salary * 4 "Queterly Salary" from employees where salary > 10000;

<img width="1881" height="885" alt="image" src="https://github.com/user-attachments/assets/ef022da0-bc0f-40ae-9db5-f08966d2abed" />


<img width="1899" height="563" alt="image" src="https://github.com/user-attachments/assets/4d373486-18cf-4286-80c9-d406d869b0c2" />




Select employee_id empno, first_name || last_name "Full name", salary as "Montly Salary", (salary *10)/100 "PF", salary * 4 "Queterly Salary" from employees where salary > 10000;


<img width="1899" height="563" alt="image" src="https://github.com/user-attachments/assets/b3b29cbd-e8ef-4284-a3f4-8ea1e7b11f36" />




<img width="1899" height="563" alt="image" src="https://github.com/user-attachments/assets/cf1363f0-6252-439f-a61c-7049979651a5" />



This is the correct one. Use single quotes inside the concatenation operator. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where Salary > 10000;


<img width="1899" height="563" alt="image" src="https://github.com/user-attachments/assets/0ee08395-a59a-4259-a9c7-cba2aed22904" />


Displays the records of the ones whose salary is more than 10000. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where Salary < 10000;

<img width="1899" height="563" alt="image" src="https://github.com/user-attachments/assets/c3cc05be-a1a1-4233-9269-dd2146c8bed4" />



Displays the records of the ones whose salary is less than 10000. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where Salary = 10000;


<img width="1906" height="962" alt="image" src="https://github.com/user-attachments/assets/dfbe39cf-b320-45d5-9444-11515cf6a34b" />



Displays the records of the ones whose salary is  equal to 10000. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where Salary >= 10000;


Select employee_id empno, first_name || last_name "Full name", salary as "Montly Salary", (salary *10)/100 "PF", salary * 4 "Queterly Salary" from employees where salary <= 10000 and dept_id = 80;


Displays the records of the ones whose salary is greater than and equal to 10000. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where Salary >= 10000 and dept_id = 80;




Displays the records of the ones who work on department 80 and whose salary is greater than and equal to 10000. 

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where dept_id = 50 or dept_id = 80;


<img width="1911" height="713" alt="image" src="https://github.com/user-attachments/assets/251a8554-1613-4d37-8b33-c328fb7fad5e" />


Displays the records of the ones who work on department 80 or department 50. 


Select employee_id empno, first_name || ' ' || last_name "Full name", salary as "Montly Salary", (salary *10)/100 "PF", salary * 4 "Queterly Salary" from employees where department_id = 80 or department_id = 50;

<img width="1902" height="970" alt="image" src="https://github.com/user-attachments/assets/3b8058ea-81d1-40e9-af92-86fc2697e073" />
