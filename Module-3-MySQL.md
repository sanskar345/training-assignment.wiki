# Database : 
```
CREATE DATABASE [IF NOT EXISTS] database_name ;
```
We can check the created database using the following query:
```
SHOW DATABASES; 
```
You can use SQL command USE to select a particular database.
```
USE database_name;  
```
We can drop an existing database in MySQL by using the DROP DATABASE statement with the below syntax:
```
DROP DATABASE [IF EXISTS] database_name;    
```
# Tables:
MySQL allows us to create a table into the database by using the CREATE TABLE command. Following is a generic syntax for creating a MySQL table in the database.
```
CREATE TABLE [IF NOT EXISTS] table_name(  
    column_definition1,  
    column_definition2,  
    ........,  
    table_constraints  
);  
```
```
mysql> CREATE TABLE employee_table(  
    id int NOT NULL AUTO_INCREMENT,  
    name varchar(45) NOT NULL,  
    occupation varchar(35) NOT NULL,  
    age int NOT NULL,  
    PRIMARY KEY (id)  
);  
```
##  ALTER Table:

1) ADD a column in the table:
```
ALTER TABLE table_name  
ADD new_column_name column_definition  
[ FIRST | AFTER column_name ];  
```
2) Add multiple columns in the table:
```
ALTER TABLE table_name  
 ADD new_column_name column_definition  
 [ FIRST | AFTER column_name ],  
ADD new_column_name column_definition  
[ FIRST | AFTER column_name ],  
  ...  
;  
```
3) MODIFY column in the table:
```
ALTER TABLE cus_tbl  
MODIFY cus_surname varchar(50) NULL;  
```
5) RENAME column in table:
```
ALTER TABLE table_name  
CHANGE COLUMN old_name new_name   
column_definition ;
```
6) RENAME table:
```
ALTER TABLE table_name  
RENAME TO new_table_name;  
```
To show Tables:
```
SHOW TABLES;  
```
The following are the syntax used to change the name of the table:
```
 RENAME old_table TO new_table;  
```
The following syntax explains the TRUNCATE command to remove data from the table:
```
TRUNCATE [TABLE] table_name;  
```
The following are the syntax to display the table structure:
```
DESCRIBE customer;  
```
The following are the syntax to remove the table in MySQL:
```
DROP TABLE  table_name;  
```
## Temporary Table
MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. It is available in MySQL for the user from version 3.23, and above so if we use an older version, this table cannot be used. This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection. We can also use the [DROP TABLE](https://www.javatpoint.com/mysql-drop-table) command for removing this table explicitly when the user is not going to use it.

If we use a [PHP](https://www.javatpoint.com/php-tutorial) script to run the code, this table removes automatically as long as the script has finished its execution. If the user is connected with the server through the MySQL client, then this table will exist until the user closes the MySQL client program or terminates the connection or removed the table manually.

A temporary table provides a very useful and flexible feature that allows us to achieve complex tasks quickly, such as when we query data that requires a single [SELECT statement](https://www.javatpoint.com/mysql-select) with [JOIN](https://www.javatpoint.com/mysql-join) clauses. Here, the user can use this table to keep the output and performs another query to process it.

A temporary table in [MySQL](https://www.javatpoint.com/mysql-tutorial) has many features, which are given below:



MySQL uses the CREATE TEMPORARY TABLE statement to create a temporary table.
This statement can only be used when the MySQL server has the CREATE TEMPORARY TABLES privilege.
It can be visible and accessible to the client who creates it, which means two different clients can use the temporary tables with the same name without conflicting with each other. It is because this table can only be seen by that client who creates it. Thus, the user cannot create two temporary tables with the same name in the same session.
A temporary table in MySQL will be dropped automatically when the user closes the session or terminates the connection manually.
A temporary table can be created by the user with the same name as a normal table in a database. For example, if the user creates a temporary table with the name student, then the existing student table cannot be accessible. So, the user performs any query against the student table, is now going to refer to the temporary student table. When the user removes a temporary table, the permanent student table becomes accessible again.

Syntax of Creating Temporary Table:
```
mysql> CREATE TEMPORARY TABLE table_name (  
   column_1, column_2, ..., table_constraints  
);  
```
## We can copy an existing table to a new table using the CREATE TABLE and SELECT statement, as shown below:
```
CREATE TABLE new_table_name  
SELECT column1, column2, column3   
FROM existing_table_name;  
```
We want to get the columns information of this table, we can use the statement as follows:
```
SHOW COLUMNS FROM student_info;  
```
# MySQL View:

A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.

Following is the syntax to create a view in MySQL:
```
CREATE [OR REPLACE] VIEW view_name AS    
SELECT columns    
FROM tables    
[WHERE conditions];    
```

In MYSQL, the ALTER VIEW statement is used to modify or update the already created VIEW without dropping it:
```
ALTER VIEW view_name AS    
SELECT columns    
FROM table    
WHERE conditions;    
```
We can drop the existing VIEW by using the DROP VIEW statement:
```
DROP VIEW [IF EXISTS] view_name;    
```

Create a view Trainer along with the join statement:
```
CREATE VIEW Trainer       
AS SELECT c.course_name, c.trainer, t.email       
FROM courses c, contact t   
WHERE c.id = t.id;  
```
# MySQL Table Locking:
MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

A session in MySQL can acquire or release locks on the table only for itself. Therefore, one session cannot acquire or release table locks for other sessions. It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.

Table Locking in MySQL is mainly used to solve concurrency problems. It will be used while running a transaction, i.e., first read a value from a table (database) and then write it into the table (database).

[MySQL](https://www.javatpoint.com/mysql-tutorial) provides two types of locks onto the table, which are:
READ LOCK: This lock allows a user to only read the data from a table.

WRITE LOCK: This lock allows a user to do both reading and writing into a table.

It is to note that the default storage engine used in MySQL is InnoDB. The InnoDB storage engine does not require table locking manually because MySQL automatically uses row-level locking for InnoDB tables. Therefore, we can do multiple transactions on the same table simultaneously to read and write operations without making each other wait. All other storage engines use table locking in MySQL.

The following is the syntax that allows us to acquire a table lock explicitly:
```
LOCK TABLES table_name [READ | WRITE];  
```
The following is the syntax that allows us to release a lock for a table in MySQL:
```
UNLOCK TABLES;  
```
# Queries:
1) MySQL Create Database:
```
create database db1;   
```
2) MySQL Select/Use Database:
```
use db1;   
```
3) MySQL Create Query:
```
CREATE TABLE customers    
(id int(10),    
 name varchar(50),    
 city varchar(50),  
 PRIMARY KEY (id )    
);    
```
4) MySQL Alter Query:
```
ALTER TABLE customers   
ADD age varchar(50);    
```
5) MySQL Insert Query:
```
insert into customers values(101,'rahul','delhi');  
```
6) MySQL Update Query:
```
update customers set name='bob', city='london' where id=101;  
```
7) MySQL Delete Query:
```
delete from customers where id=101;  
```
8) MySQL Select Query
```
SELECT * from customers;  
```
9) MySQL Truncate Table Query:
```
truncate table customers;  
```
10) MySQL Drop Query:
```
drop table customers;  
```
# Index:

An index is a data structure that allows us to add indexes in the existing table. It enables you to improve the faster retrieval of records on a database table. It creates an entry for each value of the indexed columns. We use it to quickly find the record without searching each row in a database table whenever the table is accessed. We can create an index by using one or more columns of the table for efficient access to the records.

When a table is created with a primary key or unique key, it automatically creates a special index named PRIMARY. We called this index as a clustered index. All indexes other than PRIMARY indexes are known as a non-clustered index or secondary index.

Need for Indexing in MySQL
Suppose we have a contact book that contains names and mobile numbers of the user. In this contact book, we want to find the mobile number of Martin Williamson. If the contact book is an unordered format means the name of the contact book is not sorted alphabetically, we need to go over all pages and read every name until we will not find the desired name that we are looking for. This type of searching name is known as sequential searching.

To find the name and contact of the user from table contactbooks, generally, we used to execute the following query:
```
SELECT mobile_number FROM contactbooks WHERE first_name = 'Martin' AND last_name = 'Taybu';  
```
This query is very simple and easy. Although it finds the phone number and name of the user fast, the database searches entire rows of the table until it will not find the rows that you want. Assume, the contactbooks table contains millions of rows, then, without an index, the data retrieval takes a lot of time to find the result. In that case, the database indexing plays an important role in returning the desired result and improves the overall performance of the query.

If we want to add index in table, we will use the CREATE INDEX statement as follows:
```
mysql> CREATE INDEX [index_name] ON [table_name] (column names)  
```

# Clauses:
##  WHERE:
MySQL WHERE Clause is used with SELECT, INSERT, UPDATE and DELETE clause to filter the results. It specifies a specific position where you have to do the operation.
## Distinct:
MySQL DISTINCT clause is used to remove duplicate records from the table and fetch only the unique records. The DISTINCT clause is only used with the SELECT statement.
## FROM:
The MySQL FROM Clause is used to select some records from a table. It can also be used to retrieve records from multiple tables using JOIN condition.
## ORDER BY:
The MYSQL ORDER BY Clause is used to sort the records in ascending or descending order.
## GROUP BY:
The MYSQL GROUP BY Clause is used to collect data from multiple records and group the result by one or more column. It is generally used in a SELECT statement.

You can also use some aggregate functions like COUNT, SUM, MIN, MAX, AVG etc. on the grouped column.
## HAVING:
MySQL HAVING Clause is used with GROUP BY clause. It always returns the rows where condition is TRUE.

# Joins:
1. All RDBMS are relational in nature, we refer to other tables to get meaningful outcomes.
2. FK are used to do reference to other table.
## INNER JOIN
1. Returns a resultant table that has matching values from both the tables or all the tables.
2. SELECT column-list FROM table1 INNER JOIN table2 ON condition1
INNER JOIN table3 ON condition2
…;
## Alias in MySQL (AS)
Aliases in MySQL is used to give a temporary name to a table or a column in a table for the purpose of
a particular query. It works as a nickname for expressing the tables or column names. It makes the query short
and neat.
2. SELECT col_name AS alias_name FROM table_name;
3. SELECT col_name1, col_name2,... FROM table_name AS alias_name;
## OUTER JOIN
## LEFT JOIN
1. This returns a resulting table that all the data from left table and the matched data from the right table.
2. SELECT columns FROM table LEFT JOIN table2 ON Join_Condition;
## RIGHT JOIN
1. This returns a resulting table that all the data from right table and the matched data from the left table.
2. SELECT columns FROM table RIGHT JOIN table2 ON join_cond;
## FULL JOIN
1. This returns a resulting table that contains all data when there is a match on left or right table data.
2. Emulated in MySQL using LEFT and RIGHT JOIN.
3. LEFT JOIN UNION RIGHT JOIN.  
Example:  
SELECT columns FROM table1 as t1 LEFT JOIN table2 as t2 ON t1.id = t2.id  
UNION  
SELECT columns FROM table1 as t1 RIGHT JOIN table2 as t2 ON t1.id = t2.id;  
UNION ALL, can also be used this will duplicate values as well while UNION gives unique values.
## CROSS JOIN
1. This returns all the cartesian products of the data present in both tables. Hence, all possible variations
are reflected in the output.
2. Used rarely in practical purpose.
3. Table-1 has 10 rows and table-2 has 5, then resultant would have 50 rows.
4. SELECT column-lists FROM table1 CROSS JOIN table2;
## SELF JOIN
1. It is used to get the output from a particular table when the same table is joined to itself.
2. Used very less.
3. Emulated using INNER JOIN.
4. SELECT columns FROM table as t1 INNER JOIN table as t2 ON t1.id = t2.id;
## Join without using join keywords.
1. SELECT * FROM table1, table2 WHERE condition;
2. e.g., SELECT artist_name, album_name, year_recordedFROM artist, albumWHERE artist.id = album.artist_id;

# SET OPERATIONS:
Used to combine multiple select statements.
Always gives distinct rows.
## UNION
Combines two or more SELECT statements.  
SELECT * FROM table1  
UNION  
SELECT * FROM table2;  
Number of column, order of column must be same for table1 and table2.
## INTERSECT
Returns common values of the tables.
Emulated.
SELECT DISTINCT column-list FROM table-1 INNER JOIN table-2 USING(join_cond);
SELECT DISTINCT * FROM table1 INNER JOIN table2 ON USING(id);
## MINUS
This operator returns the distinct row from the first table that does not occur in the second table.
Emulated.
SELECT column_list FROM table1 LEFT JOIN table2 ON condition WHERE table2.column_name IS NULL;
e.g., SELECT id FROM table-1 LEFT JOIN table-2 USING(id) WHERE table-2.id IS NULL;

# Normalization: 
Normalisation is a step towards DB optimisation.
1. Normalisation is used to minimise the redundancy from a relations. It is also used to eliminate undesirable
characteristics like Insertion, Update, and Deletion Anomalies.
2. Normalisation divides the composite attributes into individual attributes OR larger table into smaller and links them
using relationships.
3. The normal form is used to reduce redundancy from the database table.

## Types of Normal forms:
1. 1NF
* Every relation cell must have atomic value.
* Relation must not have multi-valued attributes.

2. 2NF
* Relation must be in 1NF.
* There should not be any partial dependency.
* All non-prime attributes must be fully dependent on PK.
* Non prime attribute can not depend on the part of the PK.
3. 3NF
* Relation must be in 2NF.
* No transitivity dependency exists.
* Non-prime attribute should not find a non-prime attribute.
4. BCNF (Boyce-Codd normal form)
* Relation must be in 3NF.
* FD: A -> B, A must be a super key.
* We must not derive prime attribute from any prime or non-prime attribute.