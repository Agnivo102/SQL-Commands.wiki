Concatenate : 
select employee_id, concat(first_name, last_name) "Full name" from employees;

Similar to ( first_name || last_name ).

But there is no space in them. 

Select lpad(first_name, 20, '#') from employees;

This will make the first_name columns have exactly 20 characters by adding remaining characters will be filled by # in the left side. 

Select rpad(first_name, 20, '#') from employees; 

This will also make the first_name columns have exactly 20 characters by adding remaining characters will be filled by # in the right side. These 2 functions always tames space as by default. 

Select concat(rpad(first_name, 20, ' '), last_name) "Full name" from employees;

col "Full name" for a30;


This is giving too many extra space between the names. 

Select concat(rpad(first_name,  length(first_name)+1, ' '), last_name) "Full name" from employees;

All names are of different characters so a fixed number will not work here. So use a dynamic value which comes from the length function. 

Select empno, first_name || ' ' || last_name, salary, commission_pct, salary + (salary * commission_pct) "Total Salary" from employees;

With this command the column net salary is giving null value in those records where the commission is null. Also can't apply filter here since I want the total salary for all the records. So we need to convert the null value (junk value) into a value. 

nvl - Null to value function. 

Select empno, first_name || ' ' || last_name, salary, nvl (commission_pct, 0),  salary + (salary * nvl(commission_pct, 0)) "Total Salary" from employees;

This nvl function convert the null value into 0. So we will get the values for all the records.



Select sysdate from dual:

In oracle there are 2 main users sysuser, system. sys user is admin user. A temporary table by admin. One row and one column. A dummy column. Dual is a dummy table which returns the value. 


Select employee_id, hire_date from employees;

Select employee_id, hire_date, to_char(hire_date, 'dd/mm/yyyy') from employees;

<img width="1594" height="744" alt="image" src="https://github.com/user-attachments/assets/6633cdc7-0114-4432-9b88-774013ed6c15" />


<img width="1589" height="702" alt="image" src="https://github.com/user-attachments/assets/82481c7d-bcf0-49ef-a2a3-bf754561e64c" />


<img width="1606" height="740" alt="image" src="https://github.com/user-attachments/assets/804ef3c1-9e79-4103-86be-8cfabc2c20da" />


To char changes the date format to string format and we can set to any kind of format we want. 


Select employee_id, hire_date from employees where hire_date > to_date('31/12/2024', 'dd/mm/yyyy');

Everything we write in keyboard is treated as string by the system. So comparing with a date type field will give an error. So we need to convert string into date format. For that to_date function. You can write the date in any format but you have to give the corrosponding format after the comma. 

This command will give the employees joined after 31 dec, 2024. 

Select employee_id, hire_date from employees where hire_date between to_date('31/12/2006', 'dd/mm/yyyy') and  to_date('31-12-2007', 'dd-mm-yyyy');

Select to_char(hire_date, 'yyyy'), extract (year from hire_date) from employees;

They both will only give the year. 

Select employee_id, first_name, hire_date, extract( year from sysdate) - extract (year from hire_date) "Number of years" from employees;

Sys date will give today's date and it will subtract the year of hire date and will give number of years. 


Hw. Give the exact command which will give exact number of days, years, months. 



Select add_months(sysdate, 2) from dual;

Sysdate is a dummy column of any table. If used with employees instaed of dual then it would have given 170 records. 

This command will give the date if 2 months later.

Select last_day(sysdate) from dual;


Select to_char(last_day(sysdate), 'Day dd-Mon-yyyy') from employees;

Formating the date. 


Select count(*) where department_id = 50;


Select department_id, count(*) from employees group by department_id;

This will give number of emplyees working in each department. To use a single value return function with a field name you need to use group by clause. 

Select department_id, count(*) from employees  where department_id !=50  group by department_id;

Sort this :- 

Select department_id, count(*) from employees  where department_id !=50  group by department_id order by department_id ;

With where clause we cannot use any single value written function. 

Select department_id, count(*) from employees  group by department_id order by department_id having count(*) < 10;


Sql structure:

Select <field name/ field names separated by '> from <table name/view name> where <condition> group by <field name> having <conditions for single value return function like count, sum> order by <field name>;

Without where clause we can use group by but without group by we cannot use having. This structure should be maintained for every query. 


Select first_name, count(*) from employees group by first_name having count(*) > 1; 


Give the names of the employees who have their first name same as any other 

Select extract(year from hire_date) "Year", count(*) "Number of employees" from employees group by extract (year from hire_date) order by extract (year from hire_date);

Will give the count of employees joining each year. 

Select substr(first_name, 1, 1) "Name", count (*) "Count of Emplyees" from employees group by substr(first_name,1, 1) order by substr(first_name,1, 1); 

Displays the count of emplyees according ti their alphabatical order. 