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
