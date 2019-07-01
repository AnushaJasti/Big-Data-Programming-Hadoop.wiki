Name : Anusha Jasti

Class ID : 10

### Aim : 
1. Install Sqoop.
2. Use Sqoop to import and export mySQL tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
4. Perform three queries from databases.

## Part 1
* Create a database with name 'db1'.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-create%20db.PNG?raw=true)

* Create a table 'acad' and insert values into it.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-create%20table.png?raw=true)

* The output of the table is as below.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-table%20result.png?raw=true)

* Importing the table into HDFS.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-sqoop%20import1.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-sqoop%20import2.PNG?raw=true)

* Listing the files on the Hadoop file system.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-hadoop%20ls%20commands.PNG?raw=true)

* Importing into target directory.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-importing%20into%20target%20directory1.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-importing%20into%20target%20directory2.PNG?raw=true)

* Creating a table employee.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-create%20table%20for%20exporting1.PNG?raw=true)

* Export the table employee from Hadoop file system to mySQL.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-sqoop%20export%20command.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-sqoop%20export%20result.PNG?raw=true)

* Display the employee table.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%201/1-table%20employee%20result.PNG?raw=true)

***
## Part 2 
* Start hive
* Create table part2 in mySQL.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-create%20table%20part2.PNG?raw=true)

* Import the part2 table from mySQL to hive.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-sqoop%20import1.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-sqoop%20import%202.PNG?raw=true)

* Show and describe tables.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-show%20and%20describe%20table.PNG?raw=true)

* Display the table part2.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-start%20hive.PNG?raw=true)
* Create a table 'emp' in hive, and load the data from acad table.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-table%20emp%20and%20load%20data%20inpath.PNG?raw=true)

* Use the hadoop ls command to find the location of the emp table.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-location%20of%20hive%20tables.PNG?raw=true)

* Create another table 'empNew' to be used as target table.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-create%20mysql%20target%20table%20empNew.PNG?raw=true)

* Export the table from hive to mySQL using sqoop to empNew.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-hivetosql1.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-hivetosql2.PNG?raw=true)

* Display the exported table empNew.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%202/2-hive%20to%20mysql%20table%20result.PNG?raw=true)

***
## Part 3
* I am first creating a SQL table part3, and loading the shakespeare.txt data into the table.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-create%20sql%20part3%20table%20load%20shakespeare%20data.PNG?raw=true)

* Now I shall import the part3 table into the hive.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-sql%20import%20part3%201.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-sql%20import%20part3%202.PNG?raw=true)

* Show tables command results shows that the part3 is imported successfully into hive.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-imported%20part3%20to%20hive.PNG?raw=true)

* In order to perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20creation%201.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20creation%202.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20creation%203.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-show%20tables%20command.PNG?raw=true)

* Command and its respective result to perform statistics on the data.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-perform%20statistics.PNG?raw=true)

* Command and the output to perform wordcount on the data.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20result%201.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20result%202.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20result%203.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-table%20wordcount%20result%204.PNG?raw=true)

* Command and output to identify patterns.

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-identify%20patterns%201.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-identify%20patterns%202.PNG?raw=true)

![](https://github.com/AnushaJasti/Big-Data-Programming-Hadoop/blob/master/ICP5/Documentation/Part%203/3-identify%20patterns%203.PNG?raw=true)
***
### References : 
* https://www.tutorialspoint.com/sqoop/sqoop_quick_guide.htm
* https://dzone.com/articles/sqoop-import-data-from-mysql-to-hive