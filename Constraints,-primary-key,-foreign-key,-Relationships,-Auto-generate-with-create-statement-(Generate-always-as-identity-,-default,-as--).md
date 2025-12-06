Select tname from tab;

Can see how many tables are in the database. Tab is a table which stores information about existing tables. 

Alter table emp1 add dept_name varchar(40);

Create table dept
(
dept_id number(4) primary key,
dname varchar(40)
);


Create table dept
(
dept_id number(4),
dname varchar(40),
constraint cname primary key (d_id)
);

These will give the same result. The difference is that we can't directly drop the primary key constraint with the first approach. For that we need to drop the column first then we can drop it. 




Alter table emp2 drop constraint cname;


Create table a1
(
key number(10),
Info varchar(100),
constraint c1 primary key(key),
constraint c2 unique (info)
);



<img width="457" height="170" alt="image" src="https://github.com/user-attachments/assets/420aa34e-7569-4153-bc23-46a9ff86e840" />


<img width="552" height="269" alt="image" src="https://github.com/user-attachments/assets/737483d6-3d00-4d28-ae65-249ca0d8beb7" />


<img width="912" height="275" alt="image" src="https://github.com/user-attachments/assets/210f2d6c-22a7-44bc-a408-4799cc74edd4" />




Primary key is mandatory for nearly every table specially master tables. 


Now for example in case of separately tabkes for department and employee. The employee table will have a field department_id. We need to restrict that field in such a way that it will only take values which are already in the department table. Because if there is not such a constraint then an employee will be assigned a department which doesn't exist in the company. 

For that porpose we need to use a constraint. A foreign key constraints. That foreign key constraint will create a relation between 2 tables. 

Add a new field in the emp1 table.

A primary key should be use in a foriegn key constraint. 

Alter table emp1 add dept_id number(4);


Alter table emp1 add constraint frn foreign key (dept_id) references dept(dept_id);


<img width="890" height="688" alt="image" src="https://github.com/user-attachments/assets/6ca6ad23-3a5c-4e47-bd56-f340e8c23bd5" />



Then create the relationship. 


<img width="863" height="350" alt="image" src="https://github.com/user-attachments/assets/36509199-046b-4ef9-ae5a-bd307a89096d" />


<img width="938" height="205" alt="image" src="https://github.com/user-attachments/assets/488f86fd-c125-4884-add8-001711e2d8bd" />


<img width="1014" height="776" alt="image" src="https://github.com/user-attachments/assets/30e43791-ff51-4196-b510-0102cbfbf694" />



<img width="1206" height="555" alt="image" src="https://github.com/user-attachments/assets/aa2f7020-073b-4a6f-af63-1567b0442c15" />



Lets try to create another relation between 2 more tables:









This create a foreign key constraint in emp1 table and create a relationship between these 2 tables. This foreign key constraint will now restrict the values entering into the dept_id field. The restriction is that only the values present in the dept table can be added into that field of emp1 table. 

Now we can insert a value into dept table and then only we can enter value into emp1 table. 


One more thing about foreign key constraint relation. We can make the fields of different names like dept_id is one and its reference is deptno this is possible. The relation will be created. But the main thing is that the data type should match. 


Select e.empno, e.ename, e.salary, d.dept_id, d.dname from emp1 e inner join dept d on e.dept_id = d.dept_id;


Select e.empno, e.ename, e.salary, d.dept_id, d.dname from emp1 e, dept d where e.dept_id = d.dept_id;


These 2 will give the same result. The second approach os called equi join. I used these in some query before. 

Another thing is that if the name of columns are different in both tables then we don't need to use e.ename or d.dept. we can just use the names as it is like ename, dept. 


Select empno, ename, salary, dept_id, dname from emp1 , dept where dept_id = deptno;



Create table emp2 as select * from employees;


This is will create a copy of the table employees into table emp2 structure and record both. 


<img width="808" height="495" alt="image" src="https://github.com/user-attachments/assets/9b2ea3d3-c174-4324-b1be-9e0b39c6e217" />



Create table emp3 as select * from employees;

Delete from emp3;

OR


Create table emp3 as select * from employees where employee_d is null;


This both will just copy the structure of the table. For the second one I have used a condition that never will fulfil. Employee_id is primary key which cannot be null. So this condition will never fulfil. 


Create table e1
(
empno number(6) generated always as identity,
ename varchar2(20),
salary number(10) default 15000,
bonus number(6),
Total_sal number(20) as (salary + bonus)
);



<img width="506" height="244" alt="image" src="https://github.com/user-attachments/assets/5d3f431f-d33c-4032-a750-90ce97ca4c87" />


<img width="921" height="841" alt="image" src="https://github.com/user-attachments/assets/98613ffa-7866-4b69-ab61-36379522d445" />


For the first column even if we don't give values here it will auto generate value from 1,2,3 ....n. 

The salary value will be default 15000 of not given any value. 

Total_sal will be the multiplication of salary and bonus automatically. 

