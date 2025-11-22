Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where department_id in (50, 80);




Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where salary between 8000 and 15000;




Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where commision is null;

= operator will not work with null

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name = "Peter";

<img width="820" height="245" alt="image" src="https://github.com/user-attachments/assets/d57fe41b-02a7-48cf-a339-3f0c0424b5bd" />
 
Double quotes doesn't work when comparing string. Use  single quotes.

Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name = 'Peter';




= operator will work but like operator is preferable.


Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like 'P%';

This will display the employees whose name starts with p. This will not work with = operator.


Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like '_P%';

This will display the employees whose name has p in second position. underscore represents a single value and % represents n number of values.


Select employee_id as empno, first_name || ' ' || last_name "Full Name", salary "Montly Salary" from employees where first_name like '_P%p_';

This will display the employees whose name has p in second position and second last position.


select count(employee_id) from employees; Give the count of the entire employyes

select sum(salary) from employees;


select avg(salary) from employees;



select round(avg(salary), 2) from employees; Give the value with 2 decimal places. 


select trunc(avg(salary), 2) from employees; Give the value with 2 decimal places. 


<img width="1555" height="712" alt="image" src="https://github.com/user-attachments/assets/56c03451-40eb-460e-a42a-67d83281fc63" />


select max(salary) from employees;


select min(salary) from employees;


select first_name, upper(first_name) from employees;



select first_name, initcap(first_name) from employees;


select first_name, substr(first_name, 1, 4) from employees;


select first_name, instr(first_name, 'e') from employees;


select distinct(salary) from employees;


To sort them:

select order by distinct(first_name) from employees;

By default everything is in ascending order so add desc to get the descending order.

select order by distinct(salary) desc from employees;


select order by salary desc, department_id desc, first_name desc from employees;

First will do the sorting based on salary, if the salary isnsame then will do the sorting based on department id. if department id is same then will o the sorting based on first name.  (Basically will do the sorting based on the sequence given)
