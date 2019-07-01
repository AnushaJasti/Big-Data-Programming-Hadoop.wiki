### Name : Anusha Jasti
### Class ID : 10

### Aim : 
1. Create a Keyspace 'test'.
2. Use the dataset Employee to perform queries. (You may change the dataset to your requirements)

### Procedure : 
* Cassandra Installation

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Cassandra.PNG?raw=true)

* Enter into the cql shell to perform functions by entering the command "cqlsh".

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/cqlsh.PNG?raw=true)

* Creating a Keyspace test

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/keyspace%20creation.PNG?raw=true)

* Use the keyspace test to perform queries, enter the command "use test".
* Now creating the table "emp" and display the empty table with all the columns.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/create%20table.PNG?raw=true)

* Inserting values into the table 'emp'.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/insert%20value.JPG?raw=true)

* The output of the table created is as below.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/table%20output.JPG?raw=true)

### Queries : 
1. Query to display the e_no,e_name,job_title,hire_date.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/query-1.PNG?raw=true)

2. Query to display name and salary of employee who are clerks.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/query-2.PNG?raw=true)

3. Query to display name,job,salary of employees who joined on ‘Jan 31 1999’.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/query-3.PNG?raw=true)

4. Query to display name and annual salary of all employees.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/query-4.PNG?raw=true)

5. Query to display name,dept no for the departments having dept no greater than 20.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/query-5.PNG?raw=true)

***

### Bonus :
* I have choosen the dataset books for the bonus part.
* Create the table books and importing data from book_entries.csv file.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-create%20table.PNG?raw=true)

* The output of the table books is as below.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-table.PNG?raw=true)

* Performing few queries on the table books.

1. Query to display author,book id whose category is fantasy.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-query-1.PNG?raw=true)

2. Query to display the maximum number of pages in all the books.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-query2.PNG?raw=true)

3. Query to display author,book id,publisher whose number of pages=500.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-query3.PNG?raw=true)

4. Query to display min number of pages in all the books.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-query4.PNG?raw=true)

5. Query to display author,category whose publisher is Penguin.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP7/Documentation/Bonus-query5.PNG?raw=true)

***

### References : 
* https://www.tutorialspoint.com/cassandra/cassandra_cqlsh.htm
* https://www.tutorialspoint.com/cassandra/cassandra_shell_commands.htm


