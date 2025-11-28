select first_name, replace(first_name, 'a', '@') from employees;

Will replace a with @ in every records in first_name field

<img width="869" height="888" alt="image" src="https://github.com/user-attachments/assets/8cf1e0e2-66cb-4de7-b8cb-c30ee22451fe" />

Trunc command? Not sure. why -3. Ask.


select salary, trunc(salary, -3) from employees;

<img width="675" height="891" alt="image" src="https://github.com/user-attachments/assets/dd5c3f7f-fe32-49be-b8b1-1b75db2846ee" />

Will find the closest thousand

select salary*0.1, trunc(salary*0.1, -2) from employees;

<img width="710" height="439" alt="image" src="https://github.com/user-attachments/assets/881f6536-ff41-4d67-96c2-86ca1cb55ff1" />


will find the closest hundred.

<img width="584" height="558" alt="image" src="https://github.com/user-attachments/assets/5bba4363-71d3-4cf6-ae66-2772f49d29b7" />

 select employee_id, max(salary) from employees group by employee_id having salary = max(salary);

<img width="1295" height="294" alt="image" src="https://github.com/user-attachments/assets/67c2709d-1492-47c6-9e8f-7502f914072a" />

Find out the employee having maximum salary
