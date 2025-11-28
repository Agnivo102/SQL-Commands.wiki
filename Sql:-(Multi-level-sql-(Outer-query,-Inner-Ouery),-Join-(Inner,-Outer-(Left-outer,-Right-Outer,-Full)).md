Suppose any application example amazon. There is list of products which we can search. If we click the product it will show the details of it like the price etc. This is tbe frontend. 


Behind this front there is another layer which contain Bussiness logic in it. If we click on any product this click comes in the bussiness logic layer through session variable in backend. In backend all the logics are written in this server area or Bussiness logic layer. For example if after clicking on a product we get the response that this product is not delivered in your area. This comes from the logic written in Bussiness logic area. After passing these logical checks if the condition satisfies then the product information is showed. This information of the product are stored in database which is the 3rd layer. 

So basically when the user request something this request comes here in the Bussiness logic area which communicates with the database to give the data which is then displayed to the user in frontend. This communication with the database is done through sql query. 

Another example an user is creating an account in amazon. First that information comes to the bussiness logic area and it validates the information. If the information is found eligible for account creation then the information is stored in the database. This communication between the bussiness logic area and the database is done through sql query. 


Displays the employee who receives maximum salary. In where cause we can't write single value return function. So, we do this. 


Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = (Select max(salary) from employees);

The first query is called outer query and the query in the bracket is called inner query or sub query. Inner query always executes first. The inner query will give the max salary value and the outer query will become this : 

Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = 24000; 

This will give the name of the employee who earns maximum salary. 

We can write n number inner queries in a sql query. 


Select max(salary) from employees where salary < (select max(salary) from employees);

This will give the second highest salary. 



Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary = (Select max(salary) from employees where salary < (select max(salary) from employees));


This will give the  person who is earning the second highest salary. The inner most query will execute first. So this "select max(salary) from employees" will execute first. Then this will execute. Select max(salary) from employees where salary < 24000. This will return the second highest salary. So finally the outer query will execute which will give the name of the person earning that salary. 


Select employee_id, first_name || ' ' || last_name "Full name" from employees where salary > (select avg(salary) from employees);

Will the display the employee who are earning more that the average salary. 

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

Id                             Salary                          dept_id                   
1                               373377                             20
5                               834474                             30
6                               7363736                           50                  
8                               373377                             60
9                               834474                             80
10                             834474                            110
11                             834474                            120



Department


dept_id                   dept_name      
10                        Security           
20                        IT                                       
30                        Admin                              
50                        Advertisement                               
60                        Finance                           
80                             Management                  
100                           HR                                     

For example with the above table

Inner join: Display:

Id          Salary               dept_id  dept_name
1           373377             20          IT
5           834474             30          Admin
6           7363736           50         Advertisement             
8           373377             60         Finance 
9           834474             80         Management

Only the records containing the common values in dept_id field 20, 30, 50, 60 and 80 are displayed in both tables. 


Left Outer join: Display:

Id          Salary            dept_id     dept_name
1           373377             20          IT
5           834474             30          Admin
6           7363736           50         Advertisement             
8           373377             60         Finance 
9           834474             80         Management
10        834464              110      null
11        834464              120      null

The records containing the common values in dept_id field in both tables are 20, 30, 50, 60 and 80. Also 110 and 120 are there in left table but not in right table. In left outer join all the records of the left table are displayed and only the matching values of the right table are displayed. So 20, 30, 50, 60, 80, 110, 120 are displayed.


Right Outer join: Display:

Id          Salary            dept_id     dept_name
null       null                    10          Security 
1           373377             20          IT
5           834474             30          Admin
6           7363736           50         Advertisement             
8           373377             60         Finance 
9           834474             80         Management
null       null.                  100        HR

The records containing the common values in dept_id field in both tables are 20, 30, 50, 60 and 80. Also 10 and 100 are there in right table but not in left table. In right outer join all the records of the right table are displayed and only the matching values of the left table are displayed. So 10, 20, 30, 50, 60, 80, 100 are displayed. 


Full join: Display:

Id          Salary            dept_id     dept_name
null       null                    10          Security 
1           373377             20          lT
5           834474             30          Admin
6           7363736           50         Advertisement             
8           373377             60          Finance 
9           834474             80          Management
null       null                    100        HR
10.       834474              110       null
11.       834474              120       null

In full join all records are displayed. So all the records, 10, 20, 30, 50, 60, 80, 100, 110, 120 all are displayed. 


Join sql :- 

1st way:- 

Select employees.employee_id, employees.first_name, employees.salary, departments.department_id, departments.department_name from employees inner join departments on employees.department_id = departments.department_id; 



2nd way: with alias:

Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id; 

Display all the employees from marketing department 

Select e.employee_id,  e.first_name || ' ' || e.last_name "Full name", d.department name from employees e inner join departments d on e.department_id = d.department_id where d.department_name like 'Marketing';


Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e left outer join departments d on e.department_id = d.department_id; 


Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from departments d right outer join employees e on e.department_id = d.department_id; 


Both will show the same things.

 In the first query I have written employees table in the left side of the inner join. So the join will consider employees as the left table and departments as right table. So left outer join will show all the records from left table (employees) and only the matching records from the right table (department). 


In the second query I have written departments table in the left side of the inner join. So the join will consider departments as the left table and employees as right table. So right outer join will show all the records from right table (employees) and only the matching records from the left table (department).

So they both will show the same thing. 



Select e.employee_id, e.first_name, e.salary, e.department_id, d.department_name from employees e right outer join departments d on e.department_id = d.department_id; 

This query will display only the matching records in the first_name, salary and department_id field and all the records of the department_name field. 


Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e right outer join departments d on e.department_id = d.department_id; 

This query will display only the matching records in the first_name, salary and all the records of the department_id and department_name field. What changed is that in this second one department_id field is taken from departments table instead of the employees table and this query with right outer join will display all the records of departments table and only the matching records of employees table. 



Select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name from employees e full join departments d on e.department_id = d.department_id; 


This will display all the records from both the table. 
