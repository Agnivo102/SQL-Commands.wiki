Select e.employee_id, e.first_name, e.salary, e.department_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id where (e.department_id, e.salary) in (select department_id, max(salary) from employees group by department_id);

 I need department id and maximum salary together. They can't be separate as for example the maximum salary of a department can be a normal salary in another department. So I need both of them together. With = I cannot get multiple values but with in we can get multiple values together and compare them.


 The inner query will give the maximum salaries of each departments. Then the in operator will compare them and give the values which of the employees who receives maximum salary of that department. 


Display the employee earning more than average salary of their department. 


Select employee_id, first_name || ' ' || last_name "Full name", department_id, salary from employees,  (select avg(salary) sal department_id deptno from departments  group by department_id) where department_id = deptno and salary > sal;

Sort the list. 


Select employee_id, first_name || ' ' || last_name "Full name", department_id, salary from employees,  (select avg(salary) sal department_id deptno from departments  group by department_id) where department_id = deptno and salary > sal order by department_id; 


Another way to write this with giving allias to fields:

Select e.employee_id, e.first_name || ' ' || e.last_name "Full name", e.department_id, e.salary from employees e, (select avg(salary) sal department_id from employees group by department_id) d where e.department_id = d.department_id and e.salary > d.sal  order by e.department_id;



 select department_id, salary "More than average",  first_name || ' ' || last_name "Full Name" from employees, (select department_id dept_no, salary sal from employees where salary > avg(salary)) where department_id = dept_no and salary = sal;


select e.employee_id, e.first_name, e.salary, d.department_name, l.city from employees e inner join departments d on e.department_id = d.department_id inner join location l on d.location_id = l.location_id where l.city like 'Oxford';


Self join:  

select e.first_name || ' ' || e.last_name "Full Name", e.salary "Employee salary", e.manager_id, d.first_name, d.salary "Manager salary" from employees e inner join employees d on e.manager_id = d.employee_id where e.salary > d.salary;

<img width="1903" height="183" alt="image" src="https://github.com/user-attachments/assets/9dd69fca-26d5-4136-8136-0d5c34bed6a8" />

