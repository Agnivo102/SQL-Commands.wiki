Suppose any application example amazon. There is list of products which we can search. If we click the product it will show the details of it like the price etc. This is tbe frontend. 


Behind this front there is another layer which contain Bussiness logic in it. If we click on any product this click comes in the bussiness logic layer through session variable in backend. In backend all the logics are written in this server area or Bussiness logic layer. For example if after clicking on a product we get the response that this product is not delivered in your area. This comes from the logic written in Bussiness logic area. After passing these logical checks if the condition satisfies then the product information is showed. This information of the product are stored in database which is the 3rd layer. 

So basically when the user request something this request comes here in the Bussiness logic area which communicates with the database to give the data which is then displayed to the user in frontend. This communication with the database is done through sql query. 

Another example an user is creating an account in amazon. First that information comes to the bussiness logic area and it validates the information. If the information is found eligible for account creation then the information is stored in the database. This communication between the bussiness logic area and the database is done through sql query. 


Displays the employee who receives maximum salary. In where cause we can't write single value return function. So, we do this. 


Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = (Select max(salary) from employees);

<img width="809" height="178" alt="image" src="https://github.com/user-attachments/assets/c7998f88-e69d-4e72-8c9a-c71c7587a263" />



The first query is called outer query and the query in the bracket is called inner query or sub query. Inner query always executes first. The inner query will give the max salary value and the outer query will become this : 

Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = 24000; 



This will give the name of the employee who earns maximum salary. 

We can write n number inner queries in a sql query. 



Select max(salary) from employees where salary < (select max(salary) from employees);

This will give the second highest salary. 

<img width="811" height="189" alt="image" src="https://github.com/user-attachments/assets/3d823024-b9c6-45a1-a7ca-e3b6f06a63a9" />




Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = (Select max(salary) from employees where salary < (select max(salary) from employees));


This will give the  person who is earning the second highest salary. The inner most query will execute first. So this "select max(salary) from employees" will execute first. Then this will execute. Select max(salary) from employees where salary < 24000. This will return the second highest salary. So finally the outer query will execute which will give the name of the person earning that salary. 


<img width="824" height="226" alt="image" src="https://github.com/user-attachments/assets/a2c56e0a-dbf9-4297-92bd-8be1becd8ed6" />



Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary > (select avg(salary) from employees);

Will the display the employee who are earning more that the average salary. 

<img width="828" height="524" alt="image" src="https://github.com/user-attachments/assets/8cf6a24a-7109-44cc-8939-64034d0572d6" />


Join:-  
1. Inner Join or equi join


2. Outer Join:- 3 types: 
   i. Left outer Join
   ii. Right Outer join
   iii. Full join


3. Self join



1. 2 tables there is a common field dept_id. Joining them is called inner join or equi join. 
If values are common between 2 tables then only those common values will be displayed in inner join. 

2. In left outer join it will only all the fields from the left table and only the common field betwee the tables. 

3. In right outer join it will only all the fields from the right table and only the common field betwee the tables. 

4. In full join all the values will be displayed. 


Employee

<img width="1145" height="557" alt="image" src="https://github.com/user-attachments/assets/f469975e-c612-4fee-8ea8-69c159fcd61d" />



Department

<img width="1050" height="598" alt="image" src="https://github.com/user-attachments/assets/fd415fca-ee34-4a01-8361-6adac5bb8f85" />
                                  

For example with the above table

Inner join: Display:

<img width="1115" height="600" alt="image" src="https://github.com/user-attachments/assets/831352f0-f945-46fb-b079-815f51348517" />


Only the records containing the common values in dept_id field 20, 30, 50, 60 and 80 are displayed in both tables. 


Left Outer join: Display:

<img width="1011" height="683" alt="image" src="https://github.com/user-attachments/assets/e760d1ef-a97c-492c-a8c8-790353dbb8e6" />


The records containing the common values in dept_id field in both tables are 20, 30, 50, 60 and 80. Also 110 and 120 are there in left table but not in right table. In left outer join all the records of the left table are displayed and only the matching values of the right table are displayed. So 20, 30, 50, 60, 80, 110, 120 are displayed.


Right Outer join: Display:


<img width="908" height="603" alt="image" src="https://github.com/user-attachments/assets/cab927d2-6e46-4c87-a1a2-5550d09a0c69" />


The records containing the common values in dept_id field in both tables are 20, 30, 50, 60 and 80. Also 10 and 100 are there in right table but not in left table. In right outer join all the records of the right table are displayed and only the matching values of the left table are displayed. So 10, 20, 30, 50, 60, 80, 100 are displayed. 


Full join: Display:

<img width="753" height="583" alt="image" src="https://github.com/user-attachments/assets/5ba96010-e480-4fb8-860e-2b0f64081aca" />


In full join all records are displayed. So all the records, 10, 20, 30, 50, 60, 80, 100, 110, 120 all are displayed. 


Join sql :- 

1st way:- 

Select employees.employee_id, employees.first_name, employees.salary, departments.department_id, departments.department_name from employees inner join departments on employees.department_id = departments.department_id; 

<img width="1086" height="907" alt="image" src="https://github.com/user-attachments/assets/fca6878a-38b0-4987-b03c-2b20266f15cd" />



2nd way: with alias:

Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id; 


<img width="1779" height="731" alt="image" src="https://github.com/user-attachments/assets/2e644ece-4adb-4ea8-9c70-50f902d21068" />


Display all the employees from marketing department 

Select e.employee_id,  e.first_name || ' ' || e.last_name "Full name", d.department_name from employees e inner join departments d on e.department_id = d.department_id where d.department_name like 'Marketing';


<img width="1890" height="207" alt="image" src="https://github.com/user-attachments/assets/6f04ce8a-c483-4fda-b20b-738d6d440206" />



Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e left outer join departments d on e.department_id = d.department_id; 

<img width="1847" height="659" alt="image" src="https://github.com/user-attachments/assets/73b556dc-b479-444e-b3f4-d4cbe7c007bb" />



Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from departments d right outer join employees e on e.department_id = d.department_id; 


<img width="1759" height="739" alt="image" src="https://github.com/user-attachments/assets/34fc1d17-1270-4dff-954c-7cd9ccb15bc5" />


Both will show the same things.

 In the first query I have written employees table in the left side of the inner join. So the join will consider employees as the left table and departments as right table. So left outer join will show all the records from left table (employees) and only the matching records from the right table (department). 


In the second query I have written departments table in the left side of the inner join. So the join will consider departments as the left table and employees as right table. So right outer join will show all the records from right table (employees) and only the matching records from the left table (department).

So they both will show the same thing. 



Select e.employee_id, e.first_name, e.salary, e.department_id, d.department_name from employees e right outer join departments d on e.department_id = d.department_id; 

This query will display only the matching records in the first_name, salary and department_id field and all the records of the department_name field.


<img width="1849" height="511" alt="image" src="https://github.com/user-attachments/assets/97115b5d-1ea3-4c7b-89b8-84b8717b6db4" />

<img width="1264" height="698" alt="image" src="https://github.com/user-attachments/assets/9c57b9e1-e2ba-4bcf-a904-d3f3e1a6d30b" />
 


Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e right outer join departments d on e.department_id = d.department_id; 

This query will display only the matching records in the first_name, salary and all the records of the department_id and department_name field. What changed is that in this second one department_id field is taken from departments table instead of the employees table and this query with right outer join will display all the records of departments table and only the matching records of employees table. 



<img width="1857" height="671" alt="image" src="https://github.com/user-attachments/assets/175159a3-cd76-484e-a9aa-8ad9b7c69f30" />

<img width="1178" height="682" alt="image" src="https://github.com/user-attachments/assets/2f97530a-afbb-4f08-b365-7d1662ce017e" />



Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e full join departments d on e.department_id = d.department_id; 


This will display all the records from both the table. 

<img width="1803" height="624" alt="image" src="https://github.com/user-attachments/assets/f41897b2-0f06-4925-9149-dbdb52a3d680" />


select d.department_name, max(e.salary) "Maximum Salary", e.first_name || ' ' || e.last_name "Full Name" from departments d left outer join employees e on d.department_id = e.department_id where salary = (select max(e.salary), d.department_name from employees e inner join departments d on e.department_id = d.department_id group by d.department_name) group by d.department_name, e.first_name || ' ' || e.last_name order by max(salary);


<img width="1910" height="302" alt="image" src="https://github.com/user-attachments/assets/92b15d7b-0532-4b96-af4d-d493a0020b56" />

select t1.department_name, t1.salary , t2.first_name || ' ' || t2.last_nname from (select max(e.salary) "Maximum Salary", d.department_name "Department" from employees e inner join departments d on e.department_id = d.department_id group by d.department_name order by max(salary) ) t1 inner join employees t2 on t1.department_id = t2.department_id order by t1."Maximum Salary";


<img width="1899" height="237" alt="image" src="https://github.com/user-attachments/assets/a3fb2398-4590-465d-a700-ddbfead48b16" />
