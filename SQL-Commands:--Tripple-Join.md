 select department_id, salary "More than average",  first_name || ' ' || last_name "Full Name" from employees, (select department_id dept_no, salary sal from employees where salary > avg(salary)) where department_id = dept_no and salary = sal;


select e.employee_id, e.first_name, e.salary, d.department_name, l.city from employees e inner join departments d on e.department_id = d.department_id inner join location l on d.location_id = l.location_id where l.city like 'Oxford';


Self join:  

select e.first_name || ' ' || e.last_name "Full Name", e.salary "Employee salary", e.manager_id, d.first_name, d.salary "Manager salary" from employees e inner join employees d on e.manager_id = d.employee_id where e.salary > d.salary;

<img width="1903" height="183" alt="image" src="https://github.com/user-attachments/assets/9dd69fca-26d5-4136-8136-0d5c34bed6a8" />

