Concatenate : 
select employee_id, concat(first_name, last_name) "Full name" from employees;

Similar to ( first_name || last_name ).

<img width="987" height="735" alt="image" src="https://github.com/user-attachments/assets/51b4f769-eb60-4df9-b16f-5aa558ba11d7" />


But there is no space in them. 

Select lpad(first_name, 20, '#') from employees;

This will make the first_name columns have exactly 20 characters by adding remaining characters will be filled by # in the left side. 

<img width="682" height="425" alt="image" src="https://github.com/user-attachments/assets/8301ad57-ae21-4e1a-945c-97146e7d1544" />



Select rpad(first_name, 20, '#') from employees; 

This will also make the first_name columns have exactly 20 characters by adding remaining characters will be filled by # in the right side. These 2 functions always tames space as by default. 

<img width="676" height="474" alt="image" src="https://github.com/user-attachments/assets/712fde95-2ffd-4b8b-847b-772c3d0ba6f8" />


Select concat(rpad(first_name, 20, ' '), last_name) "Full name" from employees;

col "Full name" for a30;

<img width="865" height="625" alt="image" src="https://github.com/user-attachments/assets/28d78c8f-fb29-4070-9e4b-7d70016185d5" />



This is giving too many extra space between the names. 

Select concat(rpad(first_name,  length(first_name)+1, ' '), last_name) "Full name" from employees;

All names are of different characters so a fixed number will not work here. So use a dynamic value which comes from the length function. 

<img width="1158" height="456" alt="image" src="https://github.com/user-attachments/assets/51d23442-b4fe-41b3-b65d-c9a2049a2604" />



Select employee_id, first_name || ' ' || last_name, salary, commission_pct, salary + (salary * commission_pct) "Total Salary" from employees;

<img width="1589" height="106" alt="image" src="https://github.com/user-attachments/assets/1e00a8ca-8c08-4dfa-92af-d0658f70ff64" />


<img width="1282" height="976" alt="image" src="https://github.com/user-attachments/assets/93575211-2060-4a1d-8510-e4df03c5257d" />


With this command the column net salary is giving null value in those records where the commission is null. Also can't apply filter here since I want the total salary for all the records. So we need to convert the null value (junk value) into a value. 



nvl - Null to value function. 

Select employee_id, first_name || ' ' || last_name, salary, nvl (commission_pct, 0),  salary + (salary * nvl(commission_pct, 0)) "Total Salary" from employees;

This nvl function convert the null value into 0. So we will get the values for all the records.


<img width="1770" height="747" alt="image" src="https://github.com/user-attachments/assets/a2a72304-1f3e-41c6-8ac3-1f12db8b4b5a" />



Select sysdate from dual:

In oracle there are 2 main users sysuser, system. sys user is admin user. A temporary table by admin. One row and one column. A dummy column. Dual is a dummy table which returns the value. 

<img width="534" height="154" alt="image" src="https://github.com/user-attachments/assets/180b279a-48d3-484d-a3a7-568e76d60852" />


Select employee_id, hire_date from employees;

<img width="736" height="417" alt="image" src="https://github.com/user-attachments/assets/38694bc3-33cb-4122-9de7-bc5f707443dc" />


Select employee_id, hire_date, to_char(hire_date, 'dd/mm/yyyy') from employees;


<img width="1594" height="744" alt="image" src="https://github.com/user-attachments/assets/6633cdc7-0114-4432-9b88-774013ed6c15" />


<img width="1589" height="702" alt="image" src="https://github.com/user-attachments/assets/82481c7d-bcf0-49ef-a2a3-bf754561e64c" />


<img width="1606" height="740" alt="image" src="https://github.com/user-attachments/assets/804ef3c1-9e79-4103-86be-8cfabc2c20da" />


To char changes the date format to string format and we can set to any kind of format we want. 


Select employee_id, hire_date from employees where hire_date > to_date('31/12/2024', 'dd/mm/yyyy');

Everything we write in keyboard is treated as string by the system. So comparing with a date type field will give an error. So we need to convert string into date format. For that to_date function. You can write the date in any format but you have to give the corrosponding format after the comma. 

<img width="1199" height="742" alt="image" src="https://github.com/user-attachments/assets/8fddef69-2e7e-4743-84f7-853918d0dc4e" />


This command will give the employees joined after 31 dec, 2024. 

Select employee_id, hire_date from employees where hire_date between to_date('31/12/2006', 'dd/mm/yyyy') and  to_date('31-12-2007', 'dd-mm-yyyy');

<img width="1647" height="529" alt="image" src="https://github.com/user-attachments/assets/48f77fe5-1a76-4be1-ac15-367f0a58ca37" />



Select to_char(hire_date, 'yyyy'), extract (year from hire_date) from employees;

They both will only give the year. 

<img width="1030" height="427" alt="image" src="https://github.com/user-attachments/assets/e1c32b39-7d20-4cff-9cf4-0b939170b950" />


Select employee_id, first_name, hire_date, extract( year from sysdate) - extract (year from hire_date) "Number of years" from employees;

<img width="1538" height="520" alt="image" src="https://github.com/user-attachments/assets/fc97745e-1321-47c9-9e97-0b6b54dcd5b4" />


Sys date will give today's date and it will subtract the year of hire date and will give number of years. 


Hw. Give the exact command which will give exact number of days, years, months. 

 select first_name || ' ' || last_name "Full Name", (extract(year from sysdate) - extract(year from hire_date) || 'years, ' || extract(month frpm sysdate) - extract(month from hire_date) || 'months, ' || extract(day from sysdate) - extract(day from hire_date) || 'days') "Number of years, months, days" from employees;

 select first_name || ' ' || last_name "Full Name", round(((sysdate - hire_date) / (12*30)), 0) || 'years' || round(((sysdate - hire_date) / 12), 0)) || 'months' || extract(day from sysdate) - extract(day from hire_date) || 'days' AS "Number of years, months, days" from employees;

<img width="1897" height="246" alt="image" src="https://github.com/user-attachments/assets/c8b98ba6-9211-4f88-86ed-bc50151e48c8" />


Select add_months(sysdate, 2) from dual;

<img width="615" height="177" alt="image" src="https://github.com/user-attachments/assets/c00be228-a538-485b-9b90-da7516e60a4a" />


Sysdate is a dummy column of any table. If used with employees instaed of dual then it would have given 170 records. 

This command will give the date if 2 months later.

Select last_day(sysdate) from dual;

<img width="548" height="169" alt="image" src="https://github.com/user-attachments/assets/34d385fd-1400-4927-b936-7508bd9a48e2" />



Select to_char(last_day(sysdate), 'Day dd-Mon-yyyy') from employees;

Formating the date. 

<img width="864" height="714" alt="image" src="https://github.com/user-attachments/assets/e96d6752-2774-4b7a-bf9d-737562bce5ab" />


Select count(*) from employees where department_id = 50;

<img width="806" height="158" alt="image" src="https://github.com/user-attachments/assets/223799d4-803a-4928-9157-9fe00144a9ec" />



Select department_id, count(*) from employees group by department_id;

This will give number of emplyees working in each department. To use a single value return function with a field name you need to use group by clause. 

<img width="923" height="485" alt="image" src="https://github.com/user-attachments/assets/028eb5e6-4c3b-4f5d-aa6d-7f4e5d8fc858" />



Select department_id, count(*) from employees  where department_id !=50  group by department_id;

<img width="1131" height="389" alt="image" src="https://github.com/user-attachments/assets/9c7db997-9017-4b20-a337-daa3a1bea732" />


Sort this :- 

Select department_id, count(*) from employees  where department_id !=50  group by department_id order by department_id ;

<img width="1380" height="362" alt="image" src="https://github.com/user-attachments/assets/6d9008d6-3d49-4f58-9772-c6febd7bc114" />


With where clause we cannot use any single value written function. 

Select department_id, count(*) from employees  group by department_id order by department_id having count(*) < 10;


<img width="1470" height="150" alt="image" src="https://github.com/user-attachments/assets/d0a7e599-9325-4c76-b527-076cd7bbca64" />


Sql structure:

Select <field name/ field names separated by '> from <table name/view name> where <condition> group by <field name> having <conditions for single value return function like count, sum> order by <field name>;

Without where clause we can use group by but without group by we cannot use having. This structure should be maintained for every query. 

Select department_id, count(*) from employees group by department_id having count(*) < 10 order by department_id; (correct structure)



<img width="1347" height="345" alt="image" src="https://github.com/user-attachments/assets/bf799b3a-b9f5-43ca-ac6a-693ef3099a6a" />




Give the names of the employees who have their first name same as any other :

Select first_name, count(*) from employees group by first_name having count(*) > 1; 

<img width="1029" height="466" alt="image" src="https://github.com/user-attachments/assets/3cb8992f-ef2f-449c-8df4-4aa3b21c7246" />


Select extract(year from hire_date) "Year", count(*) "Number of employees" from employees group by extract (year from hire_date) order by extract (year from hire_date);



Will give the count of employees joining each year. 


<img width="1859" height="306" alt="image" src="https://github.com/user-attachments/assets/98acb055-fad7-4f2c-a75f-cc9ad7852fb5" />


Select substr(first_name, 1, 1) "Name", count (*) "Count of Emplyees" from employees group by substr(first_name,1, 1) order by substr(first_name,1, 1); 

Displays the count of emplyees according ti their alphabatical order. 


<img width="1697" height="605" alt="image" src="https://github.com/user-attachments/assets/a285bf8c-9047-4a50-a707-2a785435dfde" />
