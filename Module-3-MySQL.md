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