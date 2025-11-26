Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where department_id in (50, 80);


<img width="1604" height="691" alt="image" src="https://github.com/user-attachments/assets/6735676a-9d65-4b30-88be-c9f571aea38c" />



Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where salary between 8000 and 15000;


<img width="1640" height="760" alt="image" src="https://github.com/user-attachments/assets/6f829f13-01a2-48d8-b972-1e11f09d03e0" />


Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where commision is null;

= operator will not work with null

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name = "Peter";

<img width="820" height="245" alt="image" src="https://github.com/user-attachments/assets/d57fe41b-02a7-48cf-a339-3f0c0424b5bd" />
 
Double quotes doesn't work when comparing string. Use  single quotes.

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name = 'Peter';

<img width="1570" height="211" alt="image" src="https://github.com/user-attachments/assets/1643446e-8cc1-4f0b-b041-35f30883966a" />



= operator will work but like operator is preferable.


Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like 'P%';

This will display the employees whose name starts with p. This will not work with = operator.


<img width="1568" height="411" alt="image" src="https://github.com/user-attachments/assets/0f138264-4d8f-4f8f-a5c6-b70c93d50ef0" />



Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like '_e%';

This will display the employees whose name has e in second position. underscore represents a single value and % represents n number of values.

<img width="858" height="346" alt="image" src="https://github.com/user-attachments/assets/de17177c-7c5f-4751-b14d-88907141d94b" />



Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like '_e%e_';

This will display the employees whose name has e in second position and second last position.

<img width="872" height="262" alt="image" src="https://github.com/user-attachments/assets/a00041f2-37de-4cfb-9051-ae517f11de69" />



select count(employee_id) from employees; Give the count of the entire employyes

<img width="615" height="159" alt="image" src="https://github.com/user-attachments/assets/a6bc8326-d727-4fa2-b96c-af2314b35bcb" />



select sum(salary) from employees;

<img width="580" height="169" alt="image" src="https://github.com/user-attachments/assets/b5aba54d-63ac-42fe-9f87-954f96084c0a" />



select avg(salary) from employees;


<img width="588" height="157" alt="image" src="https://github.com/user-attachments/assets/82f70f19-7189-453d-9dac-05c310c12e24" />



select round(avg(salary), 2) from employees; Give the value with 2 decimal places. '

<img width="609" height="164" alt="image" src="https://github.com/user-attachments/assets/2f6dc80a-99bf-448d-b00f-7abfd9030b35" />



select trunc(avg(salary), 2) from employees; Give the value with 2 decimal places. 

<img width="619" height="173" alt="image" src="https://github.com/user-attachments/assets/5fc329e3-0756-4939-b4f4-64f29392dd9d" />



<img width="1555" height="712" alt="image" src="https://github.com/user-attachments/assets/56c03451-40eb-460e-a42a-67d83281fc63" />


select max(salary) from employees;

<img width="547" height="166" alt="image" src="https://github.com/user-attachments/assets/0481bef3-adab-40dc-b34e-fad5ef1d7766" />



select min(salary) from employees;

<img width="546" height="170" alt="image" src="https://github.com/user-attachments/assets/c4e1a302-2efd-4e01-b9be-7c9d6d89afe5" />



select first_name, upper(first_name) from employees;

<img width="792" height="342" alt="image" src="https://github.com/user-attachments/assets/680c449e-26b6-4737-925f-e5f743493315" />



select first_name, initcap(first_name) from employees;

<img width="733" height="451" alt="image" src="https://github.com/user-attachments/assets/868e84d4-83df-412e-ab1b-f84e35fd790c" />



select first_name, substr(first_name, 1, 4) from employees;

<img width="790" height="437" alt="image" src="https://github.com/user-attachments/assets/b3c88a48-75ae-46ac-b070-21deb8ed4662" />


select first_name, instr(first_name, 'e') from employees;

<img width="749" height="542" alt="image" src="https://github.com/user-attachments/assets/dcbfea08-9008-4d60-827c-c118971b7d55" />



select distinct(salary) from employees;

<img width="664" height="512" alt="image" src="https://github.com/user-attachments/assets/84107f22-706e-45aa-b831-acac7470bf29" />



To sort them:

 select distinct(salary) from employees order by salary;


<img width="834" height="599" alt="image" src="https://github.com/user-attachments/assets/0fca1219-bec0-4877-bbcc-e924275e32c8" />


By default everything is in ascending order so add desc to get the descending order.

 select distinct(salary) from employees order by salary desc;

<img width="821" height="465" alt="image" src="https://github.com/user-attachments/assets/0036f6db-249f-4541-95f9-2c3a5d82da11" />



select first_name, salary, department_id from employees order by salary desc, department_id desc, first_name desc;

First will do the sorting based on salary, if the salary isnsame then will do the sorting based on department id. if department id is same then will o the sorting based on first name.  (Basically will do the sorting based on the sequence given)


<img width="1328" height="851" alt="image" src="https://github.com/user-attachments/assets/027a2f22-77f1-4c54-90b1-7ba95041bd4a" />

