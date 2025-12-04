When first creating a table first ask what are the fields. Then ask what type of data will be in those fields. If its numeric type then the data type will be number. 

create table emp1
(
empno number // If written like this like nothing after the number that will only take 13 digit number only. so write like this. so write empno number(3),
ename char(40) // this will also work but we write // varchar2(40),


 create table emp1
    (
    empno number(3),
    ename varchar2(40),