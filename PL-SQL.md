# PL/SQL

* Procedural Language/Standard Query Language
* PL/SQL is a block-structured language that enables developers to combine the power of SQL with procedural statements

# Blocks in PL/SQL

* Blocks are basic programming units in Pl/SQL Language.

## Types of Block

There are three types of blocks that make up a PL/SQL program:

* Anonymous blocks: These are the unnamed PL/SQL blocks that are embedded within an application or are issued interactively.
* Procedures: These are the named PL/SQL blocks. These blocks accept inbound parameters but won't explicitly return any value.
* Functions: These are the named PL/SQL blocks. These blocks accept inbound parameters and will always return a value.

## sections:

A PL/SQL Block consists of three sections:

* Declarative(optional): This section begins with the keyword DECLARE and ends when your executable section starts.
* Executable(required): This section begins with the keyword BEGIN and ends with END. The keyword END should be terminated with a semicolon.
* Exception handling(optional): The exception section is nested within the executable section. This section begins with the keyword EXCEPTION.
A PL/SQL program is comprised of one or more blocks. These blocks can be entirely separate or nested within one another.

![image](https://user-images.githubusercontent.com/67117461/217434168-7263459a-ee5e-4489-9889-598f9e50f61f.png)


