

In industry there are separate tables for everything like separate tables for employees, department etc. Why is that?

Its due to normalisation.


 We do that to save disk space. For example in big enterprises there are millions of records. In those cases many employees will be in same department. In those cause department name have to be repeated many times. This waste so many space. This is called data redundancy which will cause the database to slow down. This is called normalisation. 

Suppose these are 1000 department and total number of employees are 100 million. So those 1000 department name will have to be repeated many times upto 100 million. This will save many space. 

For that problem we put the value which will be repeated many times into a separa table. Mainly we separate the string type and just put the id in the main table. That id will be repeated. Numerical value is 1 byte and string is 10 bytes. So by just repeating the id we are saving space. This process is called Normalization. 

Also the joins or segregation will make the transaction faster. 


