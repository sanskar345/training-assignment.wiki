# Java Fundamentals -

## What is Java?
Java is a popular programming language, created in 1995.

It is owned by Oracle, and more than 3 billion devices run Java.

It is used for:

* Mobile applications (specially Android apps)
* Desktop applications
* Web applications
* Web servers and application servers
* Games
* Database connection
* And much, much more!

## Why Use Java?
* Java works on different platforms (Windows, Mac, Linux, Raspberry Pi, etc.)
* It is one of the most popular programming language in the world
* It has a large demand in the current job market
* It is easy to learn and simple to use
* It is open-source and free
* It is secure, fast and powerful
* It has a huge community support (tens of millions of developers)
* Java is an object oriented language which gives a clear structure to programs and allows code to be reused, lowering development costs
* As Java is close to [C++] and [C#], it makes it easy for programmers to switch to Java or vice versa.

# Java Fundamentals

##  Declarations and Access Controls
* Introduction
In Java, creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its type and name. This blog will talk about how declaration in Java works and the steps to create (declare) a variable and its different types such as Local variables, Instance variables. We will also learn constructors, Java access modifiers.

* Source File Declaration:
A Java file can have only one public class. If one source file contains a public class, the Java filename should be the public class name. Also, a Java source file can only have one package statement and unlimited import statements. The package statement (if any) must be the primary (non-comment) line during a source file and the import statements (if any) must come after the package and before the category declaration.

* Identifiers Declaration:
Identifiers in Java can begin with a letter, an underscore, or a currency character. Other types of naming are not allowed. They can be of any length. Only in the case of JavaBeans methods, they must be named using CamelCase, and counting on the method’s purpose, must start with set, get, is, add, or remove. In Java, we have variables, methods, classes, packages, and interfaces as identifiers.
 
* Local Variables:
The scope of local variables will be only within the given method or class. These variables should be initialized during declaration. Access modifiers cannot be applied to local variables.

* Instance Variables:
Instance variables are values that can be defined inside the class but outside the methods and begin to live when the class is defined.

Here, unlike local variables, we don’t need to assign initial values.
It can be defined as public, private, and protected.
It can be defined as a final.
It cannot be defined as abstract and static.

* Constructors:
We use the constructor to create new objects. Each class is built by the compiler, even if we do not create a constructor defined in itself. constructors can take arguments, including methods and variable arguments. They must have the same name as the name of the class in which it is defined. They can be defined as public, protected, or private. Static cannot be defined because it has a responsibility to create objects. Since it cannot be overridden, it cannot be defined as final and abstract. When the constructor is overloaded, the compiler does not define the default constructor, so we have to define it. The constructor creation order is from bottom to top in the inheritance tree.

* Static:
It allows invoking the variable and method that it defines without the need for any object. Abstract and static cannot be defined together, because the method presented as static can be called without creating objects and by giving parameters directly. The abstract is called to override a method. Abstract and static cannot be used together because static has different purposes in this respect.

* ENUM:
It is a structure that allows a variable to be constrained to be predefined by one value. With Enum’s getValues method, we can reach all values of enums. This is the most effective way to define and use constants in our Java program. 

### Features of Java Class Modifiers (non-access):
* Classes can be defined as final, abstract, or strictfp.
* Classes cannot be defined as both final and abstract.
* Subclasses of the final classes cannot be created.
* Instances of abstract classes are not created.
* Even if there is one abstract method in a class, this class should also be defined as abstract.
* The abstract class can contain both the non-abstract method and abstract method, or it may not contain any abstract method.
* All abstract methods should be overridden by the first concrete (non-abstract) class that extends the abstract class.

* Java Class Access Modifiers:
Access modifiers are an important part of a declaration that can be accessed outside the class or package in which it is made. Access modifiers enable you to decide whether a declaration is limited to a particular class, a class including its subclasses, a package, or if it is freely accessible. Java language has four access modifiers: public, protected, and private.
 
Public Enables a class or interfaces to be located outside of its package. It also permits a variable, method, or constructor to be located anywhere its class may be accessed.
Protected: Enables a variable, method, or constructor to be accessed by classes or interfaces of the same package or by subclasses of the class in which it is declared.
Private: Prevents a variable, method, or constructor from being accessed only from within the class in which it is declared.
Default: The default access occurs when none of the above access specifiers are specified. In such a case, the member is accessible within the package but not without the Java package.

##  Declare Classes

Classes defined in the following way:

class MyClass {
    // field, constructor, and 
    // method declarations
}

##  Declare Interfaces

Syntax:
interface <interface_name>{  
      
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
}  

##  Declare Class Members

Example - 

public class Bicycle {
        
    private int cadence;
    private int gear;
    private int speed;
    private int id;
    private static int numberOfBicycles = 0;
        
    public Bicycle(int startCadence, int startSpeed, int startGear){
        gear = startGear;
        cadence = startCadence;
        speed = startSpeed;

        // increment number of Bicycles
        // and assign ID number
        id = ++numberOfBicycles;
    }

    // new method to return the ID instance variable
    public int getID() {
        return id;
    }
        ...
}

##  Constructors, Destructors

### Constructor

In [Java], a constructor is a block of codes similar to the method. It is called when an instance of the [class] is created. At the time of calling constructor, memory for the object is allocated in the memory.

It is a special type of method which is used to initialize the object.
Every time an object is created using the new() keyword, at least one constructor is called.
It calls a default constructor if there is no constructor available in the class. In such case, Java compiler provides a default constructor by default.
There are two types of constructors in Java: no-arg constructor, and parameterized constructor.

### Destructor

It is a special method that automatically gets called when an object is no longer used. When an object completes its life-cycle the garbage collector deletes that object and deallocates or releases the memory occupied by the object.

It is also known as finalizers that are non-deterministic. In [Java](https://www.javatpoint.com/java-tutorial), the allocation and deallocation of objects handled by the garbage collector. The invocation of finalizers is not guaranteed because it invokes implicitly.

It is difficult for the programmer to forcefully execute the garbage collector to destroy the object. But Java provides an alternative way to do the same. The Java Object class provides the finalize() method that works the same as the destructor.

##  Access Modifiers (Public, Private, Protected)

There are four types of Java access modifiers:

*Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
*Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
*Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
*Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

##  Initialization Blocks

In order to perform any operations while assigning values to an instance data member, an initializer block is used. In simpler terms, the initializer block is used to declare/initialize the common part of various constructors of a class. It runs every time whenever the object is created. 

The initializer block contains the code that is always executed whenever an instance is created and it runs each time when an object of the class is created. There are 3 areas where we can use the initializer blocks:

* Constructors
* Methods
* Blocks 
Tip: If we want to execute some code once for all objects of a class then we will be using [Static Block in Java]

##  Arrays, Enums

Types of Array in java
There are two types of array.

* Single Dimensional Array
* Multidimensional Array
### Single Dimensional Array in Java
Syntax to Declare an Array in Java

dataType[] arr; (or)  
dataType []arr; (or)  
dataType arr[];  
Instantiation of an Array in Java

arrayRefVar=new datatype[size];  
### Example of Java Array
Let's see the simple example of java array, where we are going to declare, instantiate, initialize and traverse an array.

//Java Program to illustrate how to declare, instantiate, initialize  
//and traverse the Java array.  
class Testarray{  
public static void main(String args[]){  
int a[]=new int[5];//declaration and instantiation  
a[0]=10;//initialization  
a[1]=20;  
a[2]=70;  
a[3]=40;  
a[4]=50;  
//traversing array  
for(int i=0;i<a.length;i++)//length is the property of array  
System.out.println(a[i]);  
}}  

### Multidimensional Array in Java
In such case, data is stored in row and column based index (also known as matrix form).

Syntax to Declare Multidimensional Array in Java


dataType[][] arrayRefVar; (or)  
dataType [][]arrayRefVar; (or)  
dataType arrayRefVar[][]; (or)  
dataType []arrayRefVar[];   
Example to instantiate Multidimensional Array in Java

int[][] arr=new int[3][3];//3 row and 3 column  
Example to initialize Multidimensional Array in Java

arr[0][0]=1;  
arr[0][1]=2;  
arr[0][2]=3;  
arr[1][0]=4;  
arr[1][1]=5;  
arr[1][2]=6;  
arr[2][0]=7;  
arr[2][1]=8;  
arr[2][2]=9;  
### Example of Multidimensional Java Array
Let's see the simple example to declare, instantiate, initialize and print the 2Dimensional array.

//Java Program to illustrate the use of multidimensional array  
class Testarray3{  
public static void main(String args[]){  
//declaring and initializing 2D array  
int arr[][]={{1,2,3},{2,4,5},{4,4,5}};  
//printing 2D array  
for(int i=0;i<3;i++){  
 for(int j=0;j<3;j++){  
   System.out.print(arr[i][j]+" ");  
 }  
 System.out.println();  
}  
}}  

## Enums

An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables).

To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters:

### Example
enum Level {
  LOW,
  MEDIUM,
  HIGH
}
You can access enum constants with the dot syntax:

Level myVar = Level.MEDIUM;

##  Naming Conventions

<html>
<body>
<!--StartFragment--><h2 class="h2" style="line-height: 1.3em; font-family: erdana, helvetica, arial, sans-serif; color: rgb(97, 11, 56); font-weight: 400; font-size: 25px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Naming Conventions of the Different Identifiers</h2><p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following table shows the popular conventions used for the different identifiers.</p>

Identifiers Type | Naming Rules | Examples
-- | -- | --
Class | It should start with the uppercase letter.It should be a noun such as Color, Button, System, Thread, etc.Use appropriate words, instead of acronyms. | public class Employee{//code snippet}
Interface | It should start with the uppercase letter.It should be an adjective such as Runnable, Remote, ActionListener.Use appropriate words, instead of acronyms. | interface Printable{//code snippet}
Method | It should start with lowercase letter.It should be a verb such as main(), print(), println().If the name contains multiple words, start it with a lowercase letter followed by an uppercase letter such as actionPerformed(). | class Employee{// methodvoid draw(){//code snippet}}
Variable | It should start with a lowercase letter such as id, name.It should not start with the special characters like & (ampersand), $ (dollar), _ (underscore).If the name contains multiple words, start it with the lowercase letter followed by an uppercase letter such as firstName, lastName.Avoid using one-character variables such as x, y, z. | class Employee{// variableint id;//code snippet}
Package | It should be a lowercase letter such as java, lang.If the name contains multiple words, it should be separated by dots (.) such as java.util, java.lang. | //packagepackage com.javatpoint;class Employee{//code snippet}
Constant | It should be in uppercase letters such as RED, YELLOW.If the name contains multiple words, it should be separated by an underscore(_) such as MAX_PRIORITY.It may contain digits but not as the first letter. | class Employee{//constantstatic final int MIN_AGE = 18;//code snippet}

<!--EndFragment-->
</body>
</html>

# OOPs
##  Encapsulation

Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines.
We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.

The Java Bean class is the example of a fully encapsulated class.

##  Inheritance

Inheritance in Java
[Inheritance](https://www.javatpoint.com/inheritance-in-java#)
[Types of Inheritance](https://www.javatpoint.com/inheritance-in-java#inheritancetypes)
[Why multiple inheritance is not possible in Java in case of class?](https://www.javatpoint.com/inheritance-in-java#inheritancenotmultiple)
Inheritance in Java is a mechanism in which one object acquires all the properties and behaviors of a parent object. It is an important part of [OOPs](https://www.javatpoint.com/java-oops-concepts) (Object Oriented programming system).

The idea behind inheritance in Java is that you can create new [classes](https://www.javatpoint.com/object-and-class-in-java) that are built upon existing classes. When you inherit from an existing class, you can reuse methods and fields of the parent class. Moreover, you can add new methods and fields in your current class also.

Inheritance represents the IS-A relationship which is also known as a parent-child relationship.

* The syntax of Java Inheritance -- 
class Subclass-name extends Superclass-name  
{  
   //methods and fields  
}  

### The types of Inheritance in Java.

* Single-level inheritance
* Multi-level Inheritance
* Hierarchical Inheritance
* Multiple Inheritance
* Hybrid Inheritance

##  Polymorphism

Polymorphism means "many forms", and it occurs when we have many classes that are related to each other by inheritance.

In Java polymorphism is mainly divided into two types: 

* Compile-time Polymorphism
* Runtime Polymorphism



##  Overriding/Overloading

Method Overloading: When there are multiple functions with the same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by change in the number of arguments or/and a change in the type of arguments.

[Method overriding](https://www.geeksforgeeks.org/overriding-in-java/) : on the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.


# Operators

<html>
<body>
<!--StartFragment--><h2 class="h2" style="line-height: 1.3em; font-family: erdana, helvetica, arial, sans-serif; color: rgb(97, 11, 56); font-weight: 400; font-size: 25px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Java Operator</h2>

Operator Type | Category | Precedence
-- | -- | --
Unary | postfix | expr++ expr--
prefix | ++expr --expr +expr -expr ~ !
Arithmetic | multiplicative | * / %
additive | + -
Shift | shift | << >> >>>
Relational | comparison | < > <= >= instanceof
equality | == !=
Bitwise | bitwise AND | &
bitwise exclusive OR | ^
bitwise inclusive OR | \|
Logical | logical AND | &&
logical OR | \|\|
Ternary | ternary | ? :
Assignment | assignment | = += -= *= /= %= &= ^= \|= <<= >>= >>>=

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Instanceof

The java instanceof operator is used to test whether the object is an instance of the specified type (class or subclass or interface).

The instanceof in java is also known as type comparison operator because it compares the instance with type. It returns either true or false. If we apply the instanceof operator with any variable that has null value, it returns false.

Simple example of java instanceof
Let's see the simple example of instance operator where it tests the current class.

class Simple1{  
 public static void main(String args[]){  
 Simple1 s=new Simple1();  
 System.out.println(s instanceof Simple1);//true  
 }  
}  

## Conditional

### Java Conditions and If Statements
You already know that Java supports the usual logical conditions from mathematics:

* Less than: a < b
* Less than or equal to: a <= b
* Greater than: a > b
* Greater than or equal to: a >= b
* Equal to a == b
* Not Equal to: a != b
You can use these conditions to perform different actions for different decisions.

### Java has the following conditional statements:

* Use if to specify a block of code to be executed, if a specified condition is true
* Use else to specify a block of code to be executed, if the same condition is false
* Use else if to specify a new condition to test, if the first condition is false
* Use switch to specify many alternative blocks of code to be executed

## Logical

 <html>
<body>
<!--StartFragment--><p style="margin: 0px 0px 16px; padding: 0px; box-sizing: border-box; user-select: text !important; color: rgba(37, 38, 94, 0.7); font-size: 18px; line-height: 30px; font-family: euclid_circular_a, Arial, &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(249, 250, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Logical operators are used to check whether an expression is<span> </span><code style="margin: 0px 2px; padding: 0px 4px; box-sizing: border-box; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; font-size: 14px; border: 1px solid rgb(211, 220, 230); border-radius: 4px; font-style: normal; display: inline-block; line-height: 20px;">true</code><span> </span>or<span> </span><code style="margin: 0px 2px; padding: 0px 4px; box-sizing: border-box; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; font-size: 14px; border: 1px solid rgb(211, 220, 230); border-radius: 4px; font-style: normal; display: inline-block; line-height: 20px;">false</code>. They are used in decision making.</p><div class="table-responsive" style="margin: 0px 0px 28px; padding: 0px; box-sizing: border-box; overflow-x: auto; width: 760px; display: block; box-shadow: rgb(211, 220, 230) 0px 0px 0px 1px; border-radius: 4px; background-color: rgb(248, 250, 255); color: rgb(37, 38, 94); font-family: euclid_circular_a, Arial, &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Operator | Example | Meaning
-- | -- | --
&& (Logical AND) | expression1 && expression2 | true only if both expression1 and expression2 are true
\|\| (Logical OR) | expression1 \|\| expression2 | true if either expression1 or expression2 is true
! (Logical NOT) | !expression | true if expression is false and vice versa

</div><!--EndFragment-->
</body>
</html>

## Arithmetic

<html>
<body>
<!--StartFragment--><p style="margin: 0px 0px 16px; padding: 0px; box-sizing: border-box; user-select: text !important; color: rgba(37, 38, 94, 0.7); font-size: 18px; line-height: 30px; font-family: euclid_circular_a, Arial, &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(249, 250, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Arithmetic operators are used to perform arithmetic operations on variables and data. For example,</p><pre style="margin: 0px 0px 16px; padding: 16px; box-sizing: border-box; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; font-size: 14px; border-radius: 4px; border: 1px solid rgb(211, 220, 230); background-color: rgb(56, 59, 64); overflow: auto; line-height: 20px; color: rgb(213, 213, 213); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; max-height: 600px;"><code class="java hljs" style="margin: 0px; padding: 0px; box-sizing: border-box; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; font-size: 14px; color: rgb(211, 211, 211); background: rgb(56, 59, 64); border: none; border-radius: 4px; font-style: normal; display: inline-block; line-height: 20px; width: 726.4px;">a + b;</code></pre><p style="margin: 0px 0px 16px; padding: 0px; box-sizing: border-box; user-select: text !important; color: rgba(37, 38, 94, 0.7); font-size: 18px; line-height: 30px; font-family: euclid_circular_a, Arial, &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(249, 250, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Here, the<span> </span><code style="margin: 0px 2px; padding: 0px 4px; box-sizing: border-box; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; font-size: 14px; border: 1px solid rgb(211, 220, 230); border-radius: 4px; font-style: normal; display: inline-block; line-height: 20px;">+</code><span> </span>operator is used to add two variables<span> </span><var style="margin: 0px 2px; padding: 0px 4px; box-sizing: border-box; border: 1px solid rgb(211, 220, 230); border-radius: 4px; font-style: normal; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; display: inline-block; font-size: 14px; line-height: 20px;">a</var><span> </span>and<span> </span><var style="margin: 0px 2px; padding: 0px 4px; box-sizing: border-box; border: 1px solid rgb(211, 220, 230); border-radius: 4px; font-style: normal; font-family: &quot;Droid Sans Mono&quot;, Inconsolata, Menlo, Consolas, &quot;Bitstream Vera Sans Mono&quot;, Courier, monospace; display: inline-block; font-size: 14px; line-height: 20px;">b</var>. Similarly, there are various other arithmetic operators in Java.</p><div class="table-responsive" style="margin: 0px 0px 28px; padding: 0px; box-sizing: border-box; overflow-x: auto; width: 760px; display: block; box-shadow: rgb(211, 220, 230) 0px 0px 0px 1px; border-radius: 4px; background-color: rgb(248, 250, 255); color: rgb(37, 38, 94); font-family: euclid_circular_a, Arial, &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Operator | Operation
-- | --
+ | Addition
- | Subtraction
* | Multiplication
/ | Division
% | Modulo Operation (Remainder after division)

</div><!--EndFragment-->
</body>
</html>

# Control Flow Statements
## For Loop

for (int i = 0; i < 5; i++) {
  System.out.println(i);
}

## Enhanced For Loop

for(data_type variable : array | collection){  
//body of for-each loop  
}  

## While Loop

while (condition){    
//code to be executed   
I ncrement / decrement statement  
}    

## Switch

switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}

## Do Loop

do{    
//code to be executed / loop body  
//update statement   
}while (condition);  

## Continue/Break

* Java Break
You have already seen the break statement used in an earlier chapter of this tutorial. It was used to "jump out" of a switch statement.

The break statement can also be used to jump out of a loop.

This example stops the loop when i is equal to 4:

Example
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    break;
  }
  System.out.println(i);
}

* Java Continue
The continue statement breaks one iteration (in the loop), if a specified condition occurs, and continues with the next iteration in the loop.

This example skips the value of 4:

Example
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
  }
  System.out.println(i);
}

## Labelled/Unlabelled Statements

Yes. Java supports labeled statements. You can put a label before a for statement and use the break/continue controls to jump to that label. 

Example
See the example below.

[Live Demo](http://tpcg.io/MblYXv)

public class Tester {
   public static void main(String args[]) {

      first:
         for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++){
               if(i == 1){
                  continue first;
               }
               System.out.print(" [i = " + i + ", j = " + j + "] ");
            }
         }
         System.out.println();
     
      second:
         for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++){
               if(i == 1){
                  break second;
               }
               System.out.print(" [i = " + i + ", j = " + j + "] ");
            }
         }
   }
}
first is the label for first outermost for loop and continue first cause the loop to skip print statement if i = 1;

second is the label for second outermost for loop and continue second cause the loop to break the loop.

# Exceptions
## Using Try-Catch and Try-with-Resource

The try statement allows you to define a block of code to be tested for errors while it is being executed.

The catch statement allows you to define a block of code to be executed, if an error occurs in the try block.

The try and catch keywords come in pairs:

Syntax
try {
  //  Block of code to try
}
catch(Exception e) {
  //  Block of code to handle errors
}

* The throw keyword
The throw statement allows you to create a custom error.

The throw statement is used together with an exception type. There are many exception types available in Java: ArithmeticException, FileNotFoundException, ArrayIndexOutOfBoundsException, SecurityException, etc:

Example
Throw an exception if age is below 18 (print "Access denied"). If age is 18 or older, print "Access granted":

public class Main {
  static void checkAge(int age) {
    if (age < 18) {
      throw new ArithmeticException("Access denied - You must be at least 18 years old.");
    }
    else {
      System.out.println("Access granted - You are old enough!");
    }
  }

  public static void main(String[] args) {
    checkAge(15); // Set age to 15 (which is below 18...)
  }
}



## Finally

Finally
The finally statement lets you execute code, after try...catch, regardless of the result:

Example
public class Main {
  public static void main(String[] args) {
    try {
      int[] myNumbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } catch (Exception e) {
      System.out.println("Something went wrong.");
    } finally {
      System.out.println("The 'try catch' is finished.");
    }
  }
}

## Exception Hierarchy

![](https://static.javatpoint.com/core/images/hierarchy-of-exception-handling.png)

## Creating a custom Exception

// class representing custom exception  
class InvalidAgeException  extends Exception  
{  
    public InvalidAgeException (String str)  
    {  
        // calling the constructor of parent Exception  
        super(str);  
    }  
}  
    
// class that uses custom exception InvalidAgeException  
public class TestCustomException1  
{  
  
    // method to check the age  
    static void validate (int age) throws InvalidAgeException{    
       if(age < 18){  
  
        // throw an object of user defined exception  
        throw new InvalidAgeException("age is not valid to vote");    
    }  
       else {   
        System.out.println("welcome to vote");   
        }   
     }    
  
    // main method  
    public static void main(String args[])  
    {  
        try  
        {  
            // calling the method   
            validate(13);  
        }  
        catch (InvalidAgeException ex)  
        {  
            System.out.println("Caught the exception");  
    
            // printing the message from InvalidAgeException object  
            System.out.println("Exception occured: " + ex);  
        }  
  
        System.out.println("rest of the code...");    
    }  
}  

# Strings
## String, StringBuilder and StringBuffer.

In [Java](https://www.javatpoint.com/java-tutorial), string is basically an object that represents sequence of char values. An [array](https://www.javatpoint.com/array-in-java) of characters works same as Java string.

String s="javatpoint";  

Java String class provides a lot of methods to perform operations on strings such as compare(), concat(), equals(), split(), length(), replace(), compareTo(), intern(), substring() etc.

## String manipulation and various methods on String class.

<html>
<body>
<!--StartFragment--><p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The java.lang.String class provides many useful methods to perform operations on sequence of char values.</p>

No. | Method | Description
-- | -- | --
1 | char charAt(int index) | It returns char value for the particular index
2 | int length() | It returns string length
3 | static String format(String format, Object... args) | It returns a formatted string.
4 | static String format(Locale l, String format, Object... args) | It returns formatted string with given locale.
5 | String substring(int beginIndex) | It returns substring for given begin index.
6 | String substring(int beginIndex, int endIndex) | It returns substring for given begin index and end index.
7 | boolean contains(CharSequence s) | It returns true or false after matching the sequence of char value.
8 | static String join(CharSequence delimiter, CharSequence... elements) | It returns a joined string.
9 | static String join(CharSequence delimiter, Iterable<? extends CharSequence> elements) | It returns a joined string.
10 | boolean equals(Object another) | It checks the equality of string with the given object.
11 | boolean isEmpty() | It checks if string is empty.
12 | String concat(String str) | It concatenates the specified string.
13 | String replace(char old, char new) | It replaces all occurrences of the specified char value.
14 | String replace(CharSequence old, CharSequence new) | It replaces all occurrences of the specified CharSequence.
15 | static String equalsIgnoreCase(String another) | It compares another string. It doesn't check case.
16 | String[] split(String regex) | It returns a split string matching regex.
17 | String[] split(String regex, int limit) | It returns a split string matching regex and limit.
18 | String intern() | It returns an interned string.
19 | int indexOf(int ch) | It returns the specified char value index.
20 | int indexOf(int ch, int fromIndex) | It returns the specified char value index starting with given index.
21 | int indexOf(String substring) | It returns the specified substring index.
22 | int indexOf(String substring, int fromIndex) | It returns the specified substring index starting with given index.
23 | String toLowerCase() | It returns a string in lowercase.
24 | String toLowerCase(Locale l) | It returns a string in lowercase using specified locale.
25 | String toUpperCase() | It returns a string in uppercase.
26 | String toUpperCase(Locale l) | It returns a string in uppercase using specified locale.
27 | String trim() | It removes beginning and ending spaces of this string.
28 | static String valueOf(int value) | It converts given type into string. It is an overloaded method.

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## String and Memory

<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;">Let’s have a look to the concept with a java program and visualize the actual JVM memory Structure:</p><div class="responsive-tabs-wrapper" style="box-sizing: border-box; margin: 0px 0px 20px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; clear: both; zoom: 1; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="responsive-tabs responsive-tabs--enabled" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"><ul class="responsive-tabs__list" role="tablist" style="box-sizing: border-box; margin: 20px 0px 0px; padding: 0px; border: 0px; font-size: 18px; vertical-align: baseline; list-style: none; line-height: 18px;"><li class="responsive-tabs__list__item responsive-tabs__list__item--active" id="tablist1-tab1" aria-controls="tablist1-panel1" role="tab" tabindex="0" style="box-sizing: border-box; margin: 1px 6px 0px 0px; padding: 10px 8px; border-top: 1px solid rgb(221, 221, 221); border-right: 1px solid rgb(221, 221, 221); border-bottom: none rgb(221, 221, 221); border-left: 1px solid rgb(221, 221, 221); border-image: initial; font-size: 18px; vertical-align: baseline; display: inline; cursor: pointer; background: var(--gfg-tint-color); border-top-left-radius: 3px; border-top-right-radius: 3px; color: var(--gfg-green-white); line-height: 19px; text-transform: inherit; white-space: nowrap; float: left; user-select: none; position: relative; top: 1px;">Java</li></ul><div class="tabcontent responsive-tabs__panel responsive-tabs__panel--active" aria-hidden="false" role="tabpanel" aria-labelledby="tablist1-tab1" id="tablist1-panel1" style="box-sizing: border-box; margin: 0px; padding: 0px 5px; border: 1px solid rgb(221, 221, 221); font-size: 17px; vertical-align: baseline; background: var(--gfg-tint-color); border-radius: 0px; clear: left; overflow-wrap: break-word;"><div class="code-block" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: flex; flex-direction: row;"><div class="code-gutter" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; flex-flow: column; width: 40px;"><div class="editor-buttons-container" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; bottom: 0px; left: 0px; position: sticky; top: 120px; width: 40px;"><div class="editor-buttons" style="box-sizing: border-box; margin: 0px; padding: 6px 0px 0px; border: 0px; font-size: 17px; vertical-align: baseline; position: sticky; align-items: center; display: flex; flex-flow: column; top: 0px; width: 40px; z-index: 1;"><div class="editor-buttons-div" title="Run and Edit" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"><i id="copy-code-button" title="Copy Code" class="gfg-icon gfg-icon_copy code-sidebar-button padding-2px copy-code-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i id="run-and-edit-button" title="Edit Code" lang="java" class="gfg-icon gfg-icon_edit_1 padding-2px code-sidebar-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i id="run-code-button" lang="java" title="Run Code and See Output" class="gfg-icon gfg-icon_play padding-2px code-sidebar-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i title="Light Mode" class="gfg-icon padding-2px code-sidebar-button light-editor-button gfg-icon_light-toggle" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p></div></div></div></div><div class="code-container" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; flex: 1 1 0%; min-width: 0px; overflow-y: hidden; width: 381.175px;"><div id="highlighter_616160" class="syntaxhighlighter nogutter night" style="box-sizing: border-box; margin: 1em 0px !important; padding: 0px; border: 0px; font-size: 1em !important; vertical-align: baseline; width: 381.175px; position: relative !important; overflow: auto !important; background-color: rgb(39, 40, 34) !important;">

import java.io.*;  class GFG {    public static void main(String[] args)    {                  // String created using String literal        String s1 = "TAT";         String s2 = "TAT";                  // String created using 'new' keyword        String s3 = new String("TAT");         String s4 = new String("TAT");                System.out.println(s1);        System.out.println(s2);        System.out.println(s3);        System.out.println(s4);    }}
--


</div></div></div></div></div></div><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;"> </p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Output:</strong></p><pre style="box-sizing: border-box; margin: 0px 0px 10px; padding: 20px; border: 0px; font-size: 12pt; vertical-align: baseline; background-color: var(--gfg-grey-bg); border-radius: 10px; color: rgb(255, 255, 255); font-family: Consolas, monospace; overflow: auto; white-space: pre-wrap; overflow-wrap: break-word; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">TAT
TAT
TAT
TAT</pre><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;">The below figure illustrates the storage of String :</p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img src="https://media.geeksforgeeks.org/wp-content/uploads/20200820073435/JVMMemoryArea2.png" alt="Storage of String in Java" style="box-sizing: border-box; margin: 0px 0px 15px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; max-width: 100%; max-height: 300px; height: 300px; width: auto; object-fit: contain; cursor: -webkit-zoom-in !important;"></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;">Here in the above figure, the String is stored in String constant pool. String object reference variables are stored in the stack area under the method main( ). As main( ) is having some space in the stack area.</p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: justify;"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Note:</strong></p><ul style="box-sizing: border-box; margin: 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; list-style: outside disc; display: flex; flex-direction: column; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: justify; line-height: 1.58; color: var(--color-black);">All objects in Java are stored in the heap. The reference variable to the object stored in the stack area or they can be contained in other objects which puts them in the heap area also.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: justify; line-height: 1.58; color: var(--color-black);">The string is passed by reference by java.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: justify; line-height: 1.58; color: var(--color-black);">A string reference variable is not a reference itself. It is a variable that stores a reference (memory address).</li></ul><!--EndFragment-->
</body>
</html>

# Dates
## Working with Dates, TimeZone

<html>
<body>
<!--StartFragment--><h2 style="box-sizing: inherit; font-size: 32px; font-family: &quot;Segoe UI&quot;, Arial, sans-serif; font-weight: 400; margin: 10px 0px; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Java Dates</h2><p style="box-sizing: inherit; margin-top: 1.2em; margin-bottom: 1.2em; font-size: 15px; user-select: text !important; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Java does not have a built-in Date class, but we can import the<span> </span><code class="w3-codespan" style="box-sizing: inherit; font-family: Consolas, Menlo, &quot;courier new&quot;, monospace; font-size: 15.75px; color: crimson; background-color: rgba(222, 222, 222, 0.3); padding-left: 4px; padding-right: 4px;">java.time</code><span> </span>package to work with the date and time API. The package includes many date and time classes. For example:</p><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; margin: -16px 0px;">

Class | Description
-- | --
LocalDate | Represents a date (year, month, day (yyyy-MM-dd))
LocalTime | Represents a time (hour, minute, second and nanoseconds (HH-mm-ss-ns))
LocalDateTime | Represents both a date and a time (yyyy-MM-dd-HH-mm-ss-ns)
DateTimeFormatter | Formatter for displaying and parsing date-time objects

</div><!--EndFragment-->
</body>
</html>

Display Current Date and Time
To display the current date and time, import the java.time.LocalDateTime class, and use its now() method:

Example
import java.time.LocalDateTime; // import the LocalDateTime class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myObj = LocalDateTime.now();
    System.out.println(myObj);
  }
}



## Date Parsing, Conversion

You can use the DateTimeFormatter class with the ofPattern() method in the same package to format or parse date-time objects.

# Wrapper Classes
## Using Wrapper Classes.

<html>
<body>
<!--StartFragment--><div id="main" class="wrapper single-page" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-basis: auto; flex-grow: 1; background-color: var(--gfg-body-color-alternate)  !important; flex-direction: column !important; color: rgba(0, 0, 0, 0.84); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="container-fluid bg-light" id="home-page" style="box-sizing: border-box; margin: 0px !important; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; scroll-behavior: smooth; position: relative; width: 1012.8px; max-width: 100%; background-color: var(--gfg-body-color)  !important; line-height: 1.5 !important;"><div class="article-page_flex" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-direction: row;"><div class="leftBar" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: calc(55% + 2px); max-width: calc(55% + 2px); min-width: 50%;"><div class="article--viewer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative; z-index: 1; background-color: transparent; color: var(--color-black);"><div class="article--viewer_content" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; text-align: left;"><div class="a-wrapper" style="box-sizing: border-box; margin: 40px 0px 0px; padding: 0px; border: 0px solid white; font-size: 10.8px; vertical-align: baseline; position: relative; border-radius: 16px;"><article class="content post-140172 post type-post status-publish format-standard hentry category-java tag-java-wrapper-class" id="post-140172" style="box-sizing: border-box; margin: 0px; padding: 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: block; text-align: left !important; position: relative; font-family: var(--font-sofia);"><div class="text" style="box-sizing: border-box; margin: 10px 0px 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; letter-spacing: 0.015rem; line-height: 1.67; font-family: var(--font-din); color: var(--color-black);"><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);">A Wrapper class is a class whose object wraps or contains primitive data types. When we create an object to a wrapper class, it contains a field and in this field, we can store primitive data types. In other words, we can wrap a primitive value into a wrapper class object.</p><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Need of Wrapper Classes</strong></p><div id="GFG_AD_gfg_mobile_336x280" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"></div><ol style="box-sizing: border-box; margin: 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; list-style: outside decimal;"><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">They convert primitive data types into objects. Objects are needed if we wish to modify the arguments passed into a method (because primitive types are passed by value).</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">The classes in java.util package handles only objects and hence wrapper classes help in this case also.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">Data structures in the Collection framework, such as<span> </span><a href="https://www.geeksforgeeks.org/arraylist-in-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline;">ArrayList</a><span> </span>and<span> </span><a href="https://www.geeksforgeeks.org/vector-vs-arraylist-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline;">Vector</a>, store only objects (reference types) and not primitive types.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">An object is needed to support synchronization in multithreading.</li></ol><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Primitive Data types and their Corresponding Wrapper class</strong></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);"><img src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java.png" alt="Wrapper-Class-in-Java" class="aligncenter size-full wp-image-465504" srcset="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java.png 1000w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-300x153.png 300w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-768x392.png 768w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-660x337.png 660w" sizes="(max-width: 1000px) 100vw, 1000px" style="box-sizing: border-box; margin: 0px auto !important; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: block; height: 300px !important; max-width: 100%; max-height: 300px !important; width: auto; object-fit: contain; cursor: pointer; float: unset !important;"></p><div id="_GFG_ABP_Incontent_728x90" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: center;"></div><div id="GFG_AD_Desktop_InContent_ATF_336x280" data-google-query-id="CMXvpMev4vwCFU4X1Qodrq0JeA" style="box-sizing: border-box; margin: 20px 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; min-height: 280px; text-align: center;"><div id="google_ads_iframe_/27823234/GFG_Desktop_PostContent_336x280_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 17px; vertical-align: baseline; width: 336px; height: 0px;"></div></div><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Autoboxing and Unboxing</strong></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Autoboxing:</strong><span> </span>Automatic conversion of primitive types to the object of their corresponding wrapper classes is known as autoboxing. For example – conversion of int to Integer, long to Long, double to Double etc.<br style="box-sizing: border-box;">Example:</p><div class="code-block" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: flex; flex-direction: row;"><div class="code-gutter" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; flex-flow: column; width: 40px;"><div class="editor-buttons-container" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; bottom: 0px; left: 0px; position: sticky; top: 120px; width: 40px;"><div class="editor-buttons" style="box-sizing: border-box; margin: 0px; padding: 6px 0px 0px; border: 0px; font-size: 17px; vertical-align: baseline; position: sticky; align-items: center; display: flex; flex-flow: column; top: 0px; width: 40px; z-index: 1;"><div class="editor-buttons-div" title="Run and Edit" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"><i id="copy-code-button" title="Copy Code" class="gfg-icon gfg-icon_copy code-sidebar-button padding-2px copy-code-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i id="run-and-edit-button" title="Edit Code" lang="java" class="gfg-icon gfg-icon_edit_1 padding-2px code-sidebar-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i id="run-code-button" lang="java" title="Run Code and See Output" class="gfg-icon gfg-icon_play padding-2px code-sidebar-button" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; line-height: inherit; color: var(--color-black);"><i title="Light Mode" class="gfg-icon padding-2px code-sidebar-button light-editor-button gfg-icon_light-toggle" style="box-sizing: border-box; margin: 5px 0px 0px; padding: 0.15em; border: 0px; font-size: 17px; vertical-align: baseline; display: inline-block; border-radius: 50%; box-shadow: 0px 0px 2px 1px var(--gfg-head-shadow); background: var(--gfg-body-color); cursor: pointer; color: var(--color-black); line-height: 23px !important; height: 34px !important; width: 34px !important;"></i></p></div></div></div></div><div class="code-container" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; flex: 1 1 0%; min-width: 0px; overflow-y: hidden; width: 392.242px;"><div id="highlighter_375877" class="syntaxhighlighter nogutter night" style="box-sizing: border-box; margin: 1em 0px !important; padding: 0px; border: 0px; font-size: 1em !important; vertical-align: baseline; width: 392.242px; position: relative !important; overflow: auto !important; background-color: rgb(39, 40, 34) !important;">

// Java program to demonstrate Autoboxing  import java.util.ArrayList;class Autoboxing{    public static void main(String[] args)    {        char ch = 'a';          // Autoboxing- primitive to Character object conversion        Character a = ch;          ArrayList<Integer> arrayList = new ArrayList<Integer>();          // Autoboxing because ArrayList stores only objects        arrayList.add(25);          // printing the values from object        System.out.println(arrayList.get(0));    }}
--


</div></div></div><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Output:</strong></p><pre style="box-sizing: border-box; margin: 0px 0px 10px; padding: 20px; border: 0px; font-size: 12pt; vertical-align: baseline; background-color: var(--gfg-grey-bg); border-radius: 10px; color: var(--color-black); font-family: Consolas, monospace; overflow: auto; white-space: pre-wrap; overflow-wrap: break-word;">Values of Wrapper objects (printing as objects)
Byte object byteobj:  1
Integer object intobj:  10
Float object floatobj:  18.6
Double object doubleobj:  250.5
Character object charobj: a
Unwrapped values (printing as data types)
byte value, bv: 1
int value, iv: 10
float value, fv: 18.6
double value, dv: 250.5
char value, cv: a
</pre><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Related Article :</strong><br style="box-sizing: border-box;"><a href="https://www.geeksforgeeks.org/comparison-autoboxed-integer-objects-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline; word-break: break-word;">Comparison of Autoboxed Integer objects in Java</a></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);">This article is contributed by<span> </span><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"><a href="https://www.facebook.com/ChippingEye2766" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline; word-break: break-word;">Nishant Sharma</a></strong>. If you like GeeksforGeeks and would like to contribute, you can also write an article using<span> </span><a href="http://www.contribute.geeksforgeeks.org/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline; word-break: break-word;">contribute.geeksforgeeks.org</a><span> </span>or mail your article to contribute@geeksforgeeks.org. See your article appearing on the GeeksforGeeks main page and help other Geeks.</p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);">Please write comments if you find anything incorrect, or you want to share more information about the topic discussed above.</p><div class="textBasedMannualAds_2" style="box-sizing: border-box; margin: 0px 0px 8px; padding: 5px; border: 0px; font-size: 12pt; vertical-align: baseline; background-color: var(--gfg-body-color); border-radius: 4px; min-height: 90px;"><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; color: var(--color-black); max-width: 100%;"><a href="https://practice.geeksforgeeks.org/courses?utm_source=geeksforgeeks&amp;utm_medium=belowarticle_default&amp;utm_campaign=inbound_promotions" target="_blank" rel="noopener" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: rgb(15, 43, 60) !important; text-decoration: underline; font-weight: 600; display: inline; word-break: break-word;"><img class="ad_course_banner" src="https://media.geeksforgeeks.org/wp-content/post-ads-banner/2022-11-30-16-24-00-Master-Coding-Premium-In-Article.gif" alt="" style="box-sizing: border-box; margin: 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; height: 300px; font-weight: 600; color: rgb(15, 43, 60) !important; max-width: 100%; max-height: 300px; width: auto; object-fit: contain;"></a></p></div><br style="box-sizing: border-box;"><div id="AP_G4GR_6" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"></div></div></article><div class="article-meta" style="box-sizing: border-box; margin: 0px; padding: 0px 40px 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative; font-family: var(--font-sofia);"><div class="vote-wrap" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative; display: flex; flex-flow: row wrap;"><div style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; align-items: center; justify-content: center; width: 432.242px;"><button data-type="like" class="vote-this" style="box-sizing: border-box; border: 2px solid rgb(249, 209, 225); border-radius: 10px; font-family: var(--font-din); margin-right: 0px; margin-bottom: 7px; padding: 8px 10px; line-height: normal; position: relative; cursor: pointer; display: flex; flex-flow: row wrap; align-items: center; margin-left: 0px; box-shadow: 0px 0px 0px; outline: 0px; background-color: var(--gfg-body-color); color: var(--color-black);"><i class="gfg-icon gfg-icon_like favoriteIcon" style="box-sizing: border-box; margin: 0px; padding: 12px 20px; border: 0px; font-size: 20pt; vertical-align: baseline; display: flex; align-items: center; color: rgb(249, 209, 225); transition: all 300ms ease-in 0s;"></i><span class="favoriteLike" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 14pt; vertical-align: baseline; user-select: text !important; font-weight: 600; transition: all 300ms ease-in 0s;">Like</span><figure class="favoriteText" style="box-sizing: border-box; margin: 0px 25px 0px 20px; padding: 0px; border: 0px; font-size: 13pt; vertical-align: baseline; display: block; text-align: justify; transition: all 300ms ease-in 0s;">240</figure></button></div></div><div class="d-row content-bw article-pgnavi v-divider-gfg" style="box-sizing: border-box; margin: 20px 0px 0px; padding: 20px 0px 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row wrap; justify-content: space-between; position: relative;"><div class="article-pgnavi_prev" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: 50%; display: flex; flex-flow: column wrap; font-family: var(--font-sofia);"><a href="https://www.geeksforgeeks.org/access-modifiers-java/" class="pg-head" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 15pt; vertical-align: baseline; outline: none; color: var(--gfg-color-lg); text-decoration: none; font-weight: 400; display: flex; align-items: center; flex-direction: row; font-family: var(--font-din);"><span class="gfg-icon gfg-icon_previous" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 20px; vertical-align: baseline; user-select: text !important;"></span><span style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 20px; vertical-align: baseline; user-select: text !important;">Previous</span></a><div class="pg-main" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; max-width: 90%;"><a href="https://www.geeksforgeeks.org/access-modifiers-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16pt; vertical-align: baseline; outline: none; color: var(--color-black); text-decoration: none !important; font-weight: 600; display: inline;">Access Modifiers in Java</a></div></div><div class="article-pgnavi_next" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: 50%; display: flex; flex-flow: column wrap; font-family: var(--font-sofia); text-align: right;"><a href="https://www.geeksforgeeks.org/need-of-wrapper-classes-in-java/" class="pg-head" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 15pt; vertical-align: baseline; outline: none; color: var(--gfg-color-lg); text-decoration: none; font-weight: 400; display: flex; align-items: center; flex-direction: row; font-family: var(--font-din);"><span style="box-sizing: border-box; margin: 0px 5px 0px auto; padding: 0px; border: 0px; font-size: 20px; vertical-align: baseline; user-select: text !important;">Next</span><span class="gfg-icon gfg-icon_next" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 20px; vertical-align: baseline; user-select: text !important;"></span></a><div class="pg-main" style="box-sizing: border-box; margin: 0px 0px 0px auto; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; max-width: 90%;"><a href="https://www.geeksforgeeks.org/need-of-wrapper-classes-in-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16pt; vertical-align: baseline; outline: none; color: var(--color-black); text-decoration: none !important; font-weight: 600; display: inline;">Need of Wrapper Classes in Java</a></div></div></div></div><div class="article--recommended" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-color: var(--gfg-body-color); width: 512.242px;"><div class="article--recommended_wrapper" style="box-sizing: border-box; margin: 0px 0px 20px; padding: 0px 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; font-family: var(--font-sofia);"><div class="new-top-bar" style="box-sizing: border-box; margin: 0px; padding: 8.64167px 0px 0px 4.31667px; border: 0px; font-size: 24px; vertical-align: baseline; line-height: 26px; width: 432.242px; font-style: normal; font-weight: 500; color: var(--black-to-white); background-color: var(--gfg-body-color);">Related Articles</div><div class="new-gfg--carousel" style="box-sizing: border-box; margin: 0px; padding: 17.2833px 12.9667px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">1.</span><a href="https://www.geeksforgeeks.org/primitive-wrapper-classes-are-immutable-in-java/?ref=rp" title="Permalink to Primitive Wrapper Classes are Immutable in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Primitive Wrapper Classes are Immutable in Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">2.</span><a href="https://www.geeksforgeeks.org/utility-methods-of-wrapper-classes-in-java/?ref=rp" title="Permalink to Utility Methods of Wrapper Classes in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Utility Methods of Wrapper Classes in Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">3.</span><a href="https://www.geeksforgeeks.org/sorting-elements-of-arrays-and-wrapper-classes-that-already-implements-comparable-in-java/?ref=rp" title="Permalink to Sorting Elements of Arrays and Wrapper Classes that Already Implements Comparable in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Sorting Elements of Arrays and Wrapper Classes that Already Implements Comparable in Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">4.</span><a href="https://www.geeksforgeeks.org/need-of-wrapper-classes-in-java/?ref=rp" title="Permalink to Need of Wrapper Classes in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Need of Wrapper Classes in Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">5.</span><a href="https://www.geeksforgeeks.org/different-ways-to-create-the-instances-of-wrapper-classes-in-java/?ref=rp" title="Permalink to Different Ways to Create the Instances of Wrapper Classes in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Different Ways to Create the Instances of Wrapper Classes in Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">6.</span><a href="https://www.geeksforgeeks.org/java-program-to-convert-binary-string-to-decimal-using-wrapper-class/?ref=rp" title="Permalink to Java Program to Convert Binary String to Decimal Using Wrapper Class" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Java Program to Convert Binary String to Decimal Using Wrapper Class</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">7.</span><a href="https://www.geeksforgeeks.org/java-i-o-operation-wrapper-class-vs-primitive-class-variables/?ref=rp" title="Permalink to Java I/O Operation - Wrapper Class vs Primitive Class Variables" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Java I/O Operation - Wrapper Class vs Primitive Class Variables</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">8.</span><a href="https://www.geeksforgeeks.org/compute-modulus-division-power-2-number-using-wrapper-class/?ref=rp" title="Permalink to Compute modulus division by a power-of-2-number using Wrapper Class" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Compute modulus division by a power-of-2-number using Wrapper Class</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border-top: 0px; border-right: 0px; border-bottom: 1px solid var(--related-art-border); border-left: 0px; border-image: initial; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">9.</span><a href="https://www.geeksforgeeks.org/catching-base-and-derived-classes-as-exceptions-in-cpp-and-java/?ref=rp" title="Permalink to Catching Base and Derived Classes as Exceptions in C++ and Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Catching Base and Derived Classes as Exceptions in C++ and Java</span></a></div><div class="new-gfg--carousel_wrap" style="box-sizing: border-box; margin: 0px 13px; padding: 14px 0px; border: unset; font-size: 16px; vertical-align: baseline; background-color: var(--gfg-body-color); display: flex; align-items: baseline; font-style: normal;"><span id="SNoOfRecomArti" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; min-width: 25px; font-weight: 700; color: rgb(136, 136, 136); cursor: default;">10.</span><a href="https://www.geeksforgeeks.org/access-modifiers-for-classes-or-interfaces-in-java/?ref=rp" title="Permalink to Access modifiers for classes or interfaces in Java" rel="bookmark" class="c-wrap" style="box-sizing: border-box; margin: 0px 0px 0px 15px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-family: var(--font-sofia); display: inline; flex-flow: column wrap; font-weight: 500;"><span id="RecomArtiTitle" style="box-sizing: border-box; margin: 0px 0px 0px -5px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; user-select: text !important; font-weight: 500; color: var(--black-to-white); display: block;">Access modifiers for classes or interfaces in Java</span></a></div></div></div></div><div class="article-meta" style="box-sizing: border-box; margin: 0px; padding: 0px 40px 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative; font-family: var(--font-sofia);"><div class="bottom-wrap d-row divider-gfg" style="box-sizing: border-box; margin: 0px; padding: 30px 0px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row wrap; position: relative;"><div class="credits" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: 50%;"><div class="by" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: var(--font-article-head); vertical-align: baseline; font-family: var(--font-din); font-weight: 700;">Article Contributed By :</div><div class="media" style="box-sizing: border-box; margin: 15px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row wrap; justify-content: space-between;"><div class="author" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row wrap; align-items: center;"><div class="image-wrap" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row wrap; align-items: center;"><img src="https://media.geeksforgeeks.org/wp-content/uploads/20200717172614/authPreLogo.png" class="img-fluid restrict-popup-gfg" alt="https://media.geeksforgeeks.org/auth/avatar.png" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 2px solid var(--color-gfg); font-size: 10.8px; vertical-align: baseline; border-radius: 50px; width: 45px; height: 45px; object-fit: cover; max-width: 60px;"></div><div class="info" style="box-sizing: border-box; margin: 0px 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: column wrap;"><div class="name" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12pt; vertical-align: baseline;"><a href="javascript:void(0)" rel="nofollow" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12.5pt; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 600; display: inline;">GeeksforGeeks</a></div></div></div></div></div><div class="vote-block" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="vote-d" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: var(--font-article-head); vertical-align: baseline; font-family: var(--font-din); font-weight: 700;">Vote for difficulty</div><div class="vote-s" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; font-family: var(--font-din); color: var(--gfg-text-color);">Current difficulty :<span> </span><a href="https://www.geeksforgeeks.org/easy/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 14.6667px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline;">Easy</a></div><div class="d-column" style="box-sizing: border-box; margin: 20px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="label-list without-bg" style="box-sizing: border-box; margin: 10px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 363.117px; display: flex; flex-flow: row wrap; justify-content: start;"><button data-gfg-action="article-difficulty" data-rating="1" class="btn" style="box-sizing: border-box; border: 1px solid rgb(204, 204, 204); border-radius: 5px; font-family: inherit; margin-right: 7px; margin-bottom: 8px; padding: 7px 13px 9px; line-height: normal; position: relative; background-color: var(--gfg-tint-color); text-decoration: none; font-size: 10pt; color: var(--gfg-color-lg); cursor: pointer;">Easy</button><button data-gfg-action="article-difficulty" data-rating="2" class="btn" style="box-sizing: border-box; border: 1px solid rgb(204, 204, 204); border-radius: 5px; font-family: inherit; margin-right: 7px; margin-bottom: 8px; padding: 7px 13px 9px; line-height: normal; position: relative; background-color: var(--gfg-tint-color); text-decoration: none; font-size: 10pt; color: var(--gfg-color-lg); cursor: pointer;">Normal</button><button data-gfg-action="article-difficulty" data-rating="3" class="btn" style="box-sizing: border-box; border: 1px solid rgb(204, 204, 204); border-radius: 5px; font-family: inherit; margin-right: 7px; margin-bottom: 8px; padding: 7px 13px 9px; line-height: normal; position: relative; background-color: var(--gfg-tint-color); text-decoration: none; font-size: 10pt; color: var(--gfg-color-lg); cursor: pointer;">Medium</button><button data-gfg-action="article-difficulty" data-rating="4" class="btn" style="box-sizing: border-box; border: 1px solid rgb(204, 204, 204); border-radius: 5px; font-family: inherit; margin-right: 7px; margin-bottom: 8px; padding: 7px 13px 9px; line-height: normal; position: relative; background-color: var(--gfg-tint-color); text-decoration: none; font-size: 10pt; color: var(--gfg-color-lg); cursor: pointer;">Hard</button><button data-gfg-action="article-difficulty" data-rating="5" class="btn" style="box-sizing: border-box; border: 1px solid rgb(204, 204, 204); border-radius: 5px; font-family: inherit; margin-right: 7px; margin-bottom: 8px; padding: 7px 13px 9px; line-height: normal; position: relative; background-color: var(--gfg-tint-color); text-decoration: none; font-size: 10pt; color: var(--gfg-color-lg); cursor: pointer;">Expert</button></div><div class="gfg-process" style="box-sizing: border-box; margin: 10px 0px 0px; padding: 0px; border: 0px; font-size: 10pt; vertical-align: baseline; font-family: var(--font-din);"></div></div></div></div><div class="bottom-wrap" style="box-sizing: border-box; margin: 0px; padding: 30px 0px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative;"><div class="improved" style="box-sizing: border-box; margin: 15px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row nowrap;"><div class="t-head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline; font-weight: 600; min-width: 120px;">Improved By :</div><ul style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-flow: row wrap;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 10px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline;"><a href="https://auth.geeksforgeeks.org/user/PasinduSiriwardana" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 400; display: inline;">PasinduSiriwardana</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 10px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline;"><a href="https://auth.geeksforgeeks.org/user/aditiyadav20102001" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 400; display: inline;">aditiyadav20102001</a></li></ul></div><div class="improved" style="box-sizing: border-box; margin: 15px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row nowrap;"><div class="t-head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline; font-weight: 600; min-width: 120px;">Article Tags :</div><ul style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-flow: row wrap;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 10px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline;"><a href="https://www.geeksforgeeks.org/tag/java-wrapper-class/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 400; display: inline;">java-wrapper-class</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 10px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline;"><a href="https://www.geeksforgeeks.org/category/programming-language/java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 400; display: inline;">Java</a></li></ul></div><div class="improved" style="box-sizing: border-box; margin: 15px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-flow: row nowrap;"><div class="t-head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline; font-weight: 600; min-width: 120px;">Practice Tags :</div><ul style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-flow: row wrap;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 10px; border: 0px; font-size: var(--font-article-subtext); vertical-align: baseline;"><a href="https://practice.geeksforgeeks.org/explore?category[]=Java" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 16px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; font-weight: 400; display: inline;">Java</a></li></ul></div></div><div class="bottom-wrap" style="box-sizing: border-box; margin: 0px; padding: 30px 0px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative;"><div class="improveArticleWrap" style="box-sizing: border-box; margin: 20px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; align-self: center;"><div pid="140172" ptitle="Wrapper Classes in Java" id="improveArticleButtonDiv" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><button class="improveArticleButton" onclick="improveArticleCall()" style="box-sizing: border-box; border: 1px solid var(--color-black)  !important; border-radius: 8px; font-family: var(--font-sofia)  !important; margin-right: 5px; margin-bottom: 0px !important; padding: 6px 20px !important; line-height: normal; display: inline-block; background-color: transparent !important; color: var(--color-black)  !important; transition: background 200ms ease 0s; font-size: 11pt !important; text-decoration: none !important;">Improve Article</button></div><a href="mailto:review-team@geeksforgeeks.org" class="reportButton" style="box-sizing: border-box; margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 10px; padding: 6px 20px !important; border: 1px solid var(--color-black)  !important; font-size: 11pt !important; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; border-radius: 8px; transition: background 200ms ease 0s; background-color: transparent !important; font-family: var(--font-sofia)  !important; font-weight: 500; display: inline;">Report Issue</a></div></div></div></div></div></div></div><div class="rightBar" style="box-sizing: border-box; margin: 0px; padding: 40px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: 24%; max-width: 95%;"><div id="secondary" class="widget-area" role="complementary" style="box-sizing: border-box; margin: 0px; padding: 0px !important; border: 0px; font-size: 10.8px; vertical-align: baseline; float: unset; width: 300px; height: 6748.02px; min-width: 300px;"><div class="rba_all_pages" id="whatsNewCardContainer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="heading" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="def-title_wrap" style="box-sizing: border-box; margin: 0px; padding: 0px 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; font-family: var(--font-sofia); align-items: center; justify-content: space-between;"><div class="title" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 16pt; vertical-align: baseline; text-transform: uppercase; font-weight: 300; color: var(--color-gfg); letter-spacing: 0.2rem;">WHAT'S NEW</div><div id="edit-icon" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"></div></div></div><div class="card-layout-parent" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; overflow-y: scroll; max-height: 255px;"><div class="card-layout" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="content-wrapper" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="side--container_wscard" style="box-sizing: border-box; margin: 0px; padding: 2px 10px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 294.133px; background-color: inherit;"><a href="https://practice.geeksforgeeks.org/courses/Java-Programming-basic-to-advanced?utm_source=geeksforgeeks&amp;utm_medium=rightbar_java&amp;utm_campaign=inbound_promotions" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: inherit; text-decoration: none !important;"><div class="card-content" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; box-shadow: rgba(255, 255, 255, 0.1) 0px 0px 4px; background-color: var(--gfg-body-color); display: flex; flex-direction: row;"><div class="thumbnail" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-grow: 1;"><img src="https://media.geeksforgeeks.org/wp-content/post-ads-banner/2023-01-07-14-08-40-java.gif" class="img-fluid" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 100px; height: 100px; position: relative; min-height: 100%; object-fit: cover; object-position: left center;"></div><div class="content" style="box-sizing: border-box; margin: 0px; padding: 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: calc(100% - 100px); display: flex; flex-direction: column;"><div class="head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12pt; vertical-align: baseline; color: var(--color-black); font-family: var(--font-sofia); font-weight: 600;">Master JAVA: Basic To Advanced</div><div class="ref" style="box-sizing: border-box; margin: auto 0px 0px auto; padding: 0px; border: 0px; font-size: 10pt; vertical-align: baseline; color: var(--color-gfg); font-family: var(--font-sofia); float: right;">View Details</div></div></div></a></div></div></div><div class="card-layout" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="content-wrapper" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="side--container_wscard" style="box-sizing: border-box; margin: -25px 0px 0px; padding: 25px 10px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 294.133px; background-color: inherit;"><a href="https://practice.geeksforgeeks.org/courses/geeks-classes-live?utm_source=geeksforgeeks&amp;utm_medium=rightbar_dsalive_default&amp;utm_campaign=inbound_promotions" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: inherit; text-decoration: none !important;"><div class="card-content" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; box-shadow: rgba(255, 255, 255, 0.1) 0px 0px 4px; background-color: var(--gfg-body-color); display: flex; flex-direction: row;"><div class="thumbnail" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-grow: 1;"><img src="https://media.geeksforgeeks.org/wp-content/post-ads-banner/2023-01-02-16-40-42-cip.gif" class="img-fluid" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 100px; height: 100px; position: relative; min-height: 100%; object-fit: cover; object-position: left center;"></div><div class="content" style="box-sizing: border-box; margin: 0px; padding: 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: calc(100% - 100px); display: flex; flex-direction: column;"><div class="head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12pt; vertical-align: baseline; color: var(--color-black); font-family: var(--font-sofia); font-weight: 600;">DSA- Live Classes</div><div class="ref" style="box-sizing: border-box; margin: auto 0px 0px auto; padding: 0px; border: 0px; font-size: 10pt; vertical-align: baseline; color: var(--color-gfg); font-family: var(--font-sofia); float: right;">View Details</div></div></div></a></div></div></div><div class="card-layout" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="content-wrapper" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="side--container_wscard" style="box-sizing: border-box; margin: -25px 0px 0px; padding: 25px 10px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 294.133px; background-color: inherit;"><a href="https://practice.geeksforgeeks.org/courses/system-design-live?utm_source=geeksforgeeks&amp;utm_medium=rightbar_sdlive_default&amp;utm_campaign=inbound_promotions" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: inherit; text-decoration: none !important;"><div class="card-content" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; box-shadow: rgba(255, 255, 255, 0.1) 0px 0px 4px; background-color: var(--gfg-body-color); display: flex; flex-direction: row;"><div class="thumbnail" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-grow: 1;"><img src="https://media.geeksforgeeks.org/wp-content/post-ads-banner/2023-01-02-16-50-48-system-design.gif" class="img-fluid" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 100px; height: 100px; position: relative; min-height: 100%; object-fit: cover; object-position: left center;"></div><div class="content" style="box-sizing: border-box; margin: 0px; padding: 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: calc(100% - 100px); display: flex; flex-direction: column;"><div class="head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12pt; vertical-align: baseline; color: var(--color-black); font-family: var(--font-sofia); font-weight: 600;">System Design- Live Classes</div><div class="ref" style="box-sizing: border-box; margin: auto 0px 0px auto; padding: 0px; border: 0px; font-size: 10pt; vertical-align: baseline; color: var(--color-gfg); font-family: var(--font-sofia); float: right;">View Details</div></div></div></a></div></div></div><div class="card-layout" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="content-wrapper" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"><div class="side--container_wscard" style="box-sizing: border-box; margin: -25px 0px 0px; padding: 25px 10px 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 294.133px; background-color: inherit;"><a href="https://practice.geeksforgeeks.org/courses/data-science-live?utm_source=geeksforgeeks&amp;utm_medium=rightbar_dsl_def&amp;utm_campaign=inbound_promotions" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: inherit; text-decoration: none !important;"><div class="card-content" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; box-shadow: rgba(255, 255, 255, 0.1) 0px 0px 4px; background-color: var(--gfg-body-color); display: flex; flex-direction: row;"><div class="thumbnail" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-grow: 1;"><img src="https://media.geeksforgeeks.org/wp-content/post-ads-banner/2023-01-05-13-23-50-cds.gif" class="img-fluid" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: 100px; height: 100px; position: relative; min-height: 100%; object-fit: cover; object-position: left center;"></div><div class="content" style="box-sizing: border-box; margin: 0px; padding: 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; width: calc(100% - 100px); display: flex; flex-direction: column;"><div class="head" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 12pt; vertical-align: baseline; color: var(--color-black); font-family: var(--font-sofia); font-weight: 600;">Complete Data Science Program</div><div class="ref" style="box-sizing: border-box; margin: auto 0px 0px auto; padding: 0px; border: 0px; font-size: 10pt; vertical-align: baseline; color: var(--color-gfg); font-family: var(--font-sofia); float: right;">View Details</div></div></div></a></div></div></div></div></div><aside id="text-15" class="widget widget_text" style="box-sizing: border-box; margin: 0px 0px 20px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; text-align: justify; hyphens: auto; overflow-wrap: break-word; flex-direction: column;"><div class="textwidget" style="box-sizing: border-box; margin: 0px 0px 0px auto; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; line-height: 1.64615; text-align: right;"><div id="_GFG_ABP_Desktop_RightSideBar_ATF_300x600" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="_GFG_ABP_Desktop_RightSideBar_ATF_300x250" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="GFG_AD_Desktop_RightSideBar_ATF_300x600" data-google-query-id="CObKxMev4vwCFQ_raAodGx4POQ" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 300px; min-height: 600px;"><div id="google_ads_iframe_/27823234/22683361272_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 13px; vertical-align: baseline; width: 300px; height: 0px;"></div></div><div id="GFG_AD_Desktop_RightSideBar_ATF_300x250_2" data-google-query-id="CNmBxcev4vwCFQ8L1QoddWEGNw" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 300px; min-height: 250px;"><div id="google_ads_iframe_/27823234/GFG_Desktop_RightSideBar_ATF_300x250_2_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 13px; vertical-align: baseline; width: 250px; height: 0px;"></div></div></div></aside><aside id="text-16" class="widget widget_text" style="box-sizing: border-box; margin: 0px 0px 20px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; text-align: justify; hyphens: auto; overflow-wrap: break-word;"><div class="textwidget" style="box-sizing: border-box; margin: 0px 0px 0px auto; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; line-height: 1.64615; text-align: right;"><div id="GFG_AD_Desktop_ATF_300x100" data-google-query-id="COzgxcev4vwCFQ5MaAod1xwKZw" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 300px; min-height: 100px;"><div id="google_ads_iframe_/27823234/GFG_Desktop_ATF_300x100_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 13px; vertical-align: baseline; width: 300px; height: 0px;"></div></div><div id="_GFG_ABP_Desktop_RightSideBar_MTF_300x600" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="_GFG_ABP_Desktop_RightSideBar_ATF_300x250_2" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="GFG_AD_Desktop_RightSideBar_MTF_300x250" data-google-query-id="CLKPx8ev4vwCFUjPaAodIe0M7w" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 300px; min-height: 250px;"><div id="google_ads_iframe_/27823234/GFG_Desktop_RightSideBar_MTF_300x250_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 13px; vertical-align: baseline; width: 300px; height: 0px;"></div></div></div></aside><aside id="text-18" class="widget widget_text" style="box-sizing: border-box; margin: 0px 0px 20px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; text-align: justify; hyphens: auto; overflow-wrap: break-word; position: sticky; z-index: 999; left: 0px; top: 70px !important;"><div class="textwidget" style="box-sizing: border-box; margin: 0px 0px 0px auto; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; line-height: 1.64615; text-align: right;"><div id="_GFG_ABP_Desktop_RightSideBar_BTF_300x600" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="_GFG_ABP_Desktop_RightSideBar_BTF_300x600_3" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline;"></div><div id="GFG_AD_Desktop_RightSideBar_Docked_160x600" data-google-query-id="COaCysev4vwCFeKIrAIdtaoAKQ" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 160px;"><div id="google_ads_iframe_/27823234/GFG_Desktop_RightSideBar_Docked_160x600_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 13px; vertical-align: baseline; display: inline-block; width: 160px; height: 600px;"><iframe frameborder="0" src="https://6d095579a6f08faa02e64e10f9d6118b.safeframe.googlesyndication.com/safeframe/1-0-40/html/container.html" id="google_ads_iframe_/27823234/GFG_Desktop_RightSideBar_Docked_160x600_0" title="3rd party ad content" name="" scrolling="no" marginwidth="0" marginheight="0" width="160" height="600" data-is-safeframe="true" sandbox="allow-forms allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts allow-top-navigation-by-user-activation" role="region" aria-label="Advertisement" tabindex="0" data-google-container-id="8" data-load-complete="true" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: bottom; max-width: 100%;"></iframe></div></div><div id="GFG_AD_Desktop_RightSideBar_BTFdocked_300x600" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13px; vertical-align: baseline; min-width: 300px;"></div></div></aside></div></div></div><section class="disqus-section" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: block; text-align: justify;"><div class="article-page_flex" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-direction: row;"><div class="leftBar" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: calc(55% + 2px); max-width: calc(55% + 2px); min-width: 50%;"></div></div></section></div></div><footer class="gfg-footer" id="gfg-footer" style="box-sizing: border-box; margin: 0px 0px -11px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: block; text-align: justify; font-family: Roboto, sans-serif; line-height: 1; color: rgba(0, 0, 0, 0.84); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="footer-wrapper" style="box-sizing: border-box; margin: 0px; padding: 20px 20px 10px; border-top: 1px solid var(--gfg-footer-border); border-right: 0px; border-bottom: 0px; border-left: 0px; border-image: initial; font-size: 10.8px; vertical-align: baseline; font-family: var(--font-sofia); display: flex; flex-direction: row; background-color: var(--gfg-footer-background);"><div class="footer-wrapper_branding" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-direction: column;"><a class="footer-wrapper_branding-anchor" href="https://www.geeksforgeeks.org/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><svg class="footer-wrapper_branding-nlogo" id="Group_230" data-name="Group 230" xmlns="http://www.w3.org/2000/svg" width="300.826" height="39.577" viewBox="0 0 300.826 39.577"><g id="logo" transform="translate(-3608 -227)"><g id="Group_155" data-name="Group 155" transform="translate(3608 227)"><path id="Path_242" data-name="Path 242" d="M988.871 586.642h-32.7a13.06 13.06.0 0122.949-6.9l4.757-4.783a19.789 19.789.0 00-34.466 11.678H949.3a19.789 19.789.0 00-34.466-11.678l4.757 4.783a13.06 13.06.0 0122.949 6.9h-32.7q-.057.757-.058 1.529a19.791 19.791.0 0039.055 4.533h1.042a19.789 19.789.0 0039.055-4.533Q988.929 587.4 988.871 586.642zm-59.305 14.589a13.063 13.063.0 01-12.261-8.555h24.522A13.064 13.064.0 01929.565 601.231zm39.576.0a13.064 13.064.0 01-12.262-8.555H981.4A13.063 13.063.0 01969.141 601.231z" transform="translate(-909.777 -568.383)" fill="#2f8d46"></path></g><g id="Group_170" data-name="Group 170" transform="translate(3703.022 236.148)"><g id="Group_156" data-name="Group 156" transform="translate(26.144 4.527)"><line id="Line_1" data-name="Line 1" x1="1.046" fill="#0f2b3c"></line></g><g id="Group_157" data-name="Group 157" transform="translate(56.695 0.004)"><path id="Path_243" data-name="Path 243" d="M1352.9 615.759l-6.714-6.771v6.771h-3.09V594.521h3.09v12.53l6.084-6.056h3.909l-6.988 6.988 7.67 7.782z" transform="translate(-1343.095 -594.521)" fill="#0f2b3c"></path></g><g id="Group_158" data-name="Group 158" transform="translate(113.247 6.427)"><path id="Path_244" data-name="Path 244" d="M1504.614 627.712V612.948h3.09v2.558a3.7 3.7.0 011.447-1.91 3.9 3.9.0 012.262-.73 5.447 5.447.0 011.208.112l-.7 3a2.449 2.449.0 00-.842-.082 3.044 3.044.0 00-2.388 1.138 4.676 4.676.0 00-.983 3.16v7.515z" transform="translate(-1504.614 -612.865)" fill="#0f2b3c"></path></g><g id="Group_159" data-name="Group 159" transform="translate(70.943 6.509)"><path id="Path_245" data-name="Path 245" d="M1385.943 626.817a5.668 5.668.0 01-2.152-2.683l2.669-1.171a3.743 3.743.0 001.376 1.662 3.657 3.657.0 002.029.572 4.049 4.049.0 001.879-.395 1.266 1.266.0 00.763-1.185 1.367 1.367.0 00-.654-1.2 6.492 6.492.0 00-2.016-.763l-1.662-.409a5.974 5.974.0 01-2.752-1.444 3.452 3.452.0 01-1.089-2.615 3.4 3.4.0 01.722-2.152 4.647 4.647.0 011.948-1.43 6.957 6.957.0 012.67-.5 7.191 7.191.0 013.405.776 4.6 4.6.0 012.125 2.247l-2.615 1.144a2.925 2.925.0 00-2.888-1.608 3.231 3.231.0 00-1.689.409 1.213 1.213.0 00-.681 1.063 1.226 1.226.0 00.518 1.021 4.442 4.442.0 001.526.667l2.043.518a6.573 6.573.0 013.092 1.566 3.5 3.5.0 011.049 2.575 3.72 3.72.0 01-.749 2.3 4.829 4.829.0 01-2.057 1.539 7.44 7.44.0 01-2.887.545A6.781 6.781.0 011385.943 626.817z" transform="translate(-1383.791 -613.101)" fill="#0f2b3c"></path></g><g id="Group_160" data-name="Group 160" transform="translate(96.285 6.525)"><path id="Path_246" data-name="Path 246" d="M1463.543 613.146a7.374 7.374.0 107.374 7.374A7.374 7.374.0 001463.543 613.146zm0 11.532a4.228 4.228.0 114.228-4.228A4.228 4.228.0 011463.543 624.678z" transform="translate(-1456.169 -613.146)" fill="#0f2b3c"></path></g><g id="Group_161" data-name="Group 161" transform="translate(23.011 6.524)"><path id="Path_247" data-name="Path 247" d="M1261.615 621.145c.017-.232.027-.466.024-.7a7.292 7.292.0 00-.212-1.685 7.375 7.375.0 00-14.537 1.84c0 .236.017.47.04.7a7.263 7.263.0 00.673 2.382 7.374 7.374.0 0013.389-.141l-3.267.034a4.617 4.617.0 01-8.014-2.3zm-11.664-2.266a4.614 4.614.0 018.592-.09z" transform="translate(-1246.891 -613.144)" fill="#0f2b3c"></path></g><g id="Group_162" data-name="Group 162" transform="translate(39.461 6.524)"><path id="Path_248" data-name="Path 248" d="M1308.6 621.145c.017-.232.027-.466.025-.7a7.375 7.375.0 10-14.749.155c0 .236.017.47.04.7a7.257 7.257.0 00.672 2.382 7.375 7.375.0 0013.39-.141l-3.268.034a4.616 4.616.0 01-8.014-2.3zm-11.663-2.266a4.614 4.614.0 018.592-.09z" transform="translate(-1293.873 -613.144)" fill="#0f2b3c"></path></g><g id="Group_163" data-name="Group 163" transform="translate(85.044 0.245)"><path id="Path_249" data-name="Path 249" d="M1430.636 598.566a2.5 2.5.0 011.8-.549 4.2 4.2.0 011.657.281v-2.752a7.24 7.24.0 00-2.3-.337 4.82 4.82.0 00-3.455 1.278 4.666 4.666.0 00-1.349 3.554v1.417h-2.922v2.752h2.922v12.036h3.091V604.209h4.016v-2.752h-4.016V600.4A2.5 2.5.0 011430.636 598.566z" transform="translate(-1424.063 -595.209)" fill="#0f2b3c"></path></g><g id="Group_164" data-name="Group 164" transform="translate(0)"><path id="Path_250" data-name="Path 250" d="M1202.443 605.147a10.637 10.637.0 11-2.72-7.1l-1.983 1.982a7.837 7.837.0 101.656 7.09h-6.883v-2.851h9.895Q1202.443 604.7 1202.443 605.147z" transform="translate(-1181.169 -594.51)" fill="#0f2b3c"></path></g><g id="Group_165" data-name="Group 165" transform="translate(179.788 0.004)"><path id="Path_251" data-name="Path 251" d="M1704.467 615.759l-6.714-6.771v6.771h-3.09V594.521h3.09v12.53l6.084-6.056h3.909l-6.988 6.988 7.669 7.782z" transform="translate(-1694.663 -594.521)" fill="#0f2b3c"></path></g><g id="Group_166" data-name="Group 166" transform="translate(194.036 6.509)"><path id="Path_252" data-name="Path 252" d="M1737.51 626.817a5.667 5.667.0 01-2.152-2.683l2.67-1.171a3.742 3.742.0 001.375 1.662 3.658 3.658.0 002.03.572 4.051 4.051.0 001.88-.395 1.267 1.267.0 00.763-1.185 1.367 1.367.0 00-.654-1.2 6.492 6.492.0 00-2.016-.763l-1.662-.409a5.974 5.974.0 01-2.751-1.444 3.451 3.451.0 01-1.09-2.615 3.4 3.4.0 01.722-2.152 4.651 4.651.0 011.948-1.43 6.96 6.96.0 012.67-.5 7.191 7.191.0 013.405.776 4.6 4.6.0 012.125 2.247l-2.615 1.144a2.926 2.926.0 00-2.888-1.608 3.232 3.232.0 00-1.689.409 1.214 1.214.0 00-.681 1.063 1.227 1.227.0 00.518 1.021 4.443 4.443.0 001.526.667l2.043.518a6.576 6.576.0 013.092 1.566 3.5 3.5.0 011.049 2.575 3.719 3.719.0 01-.749 2.3 4.833 4.833.0 01-2.057 1.539 7.44 7.44.0 01-2.888.545A6.781 6.781.0 011737.51 626.817z" transform="translate(-1735.358 -613.101)" fill="#0f2b3c"></path></g><g id="Group_167" data-name="Group 167" transform="translate(146.104 6.524)"><path id="Path_253" data-name="Path 253" d="M1613.182 621.145c.017-.232.027-.466.025-.7a7.375 7.375.0 10-14.749.155c0 .236.017.47.04.7a7.254 7.254.0 00.673 2.382 7.375 7.375.0 0013.389-.141l-3.268.034a4.616 4.616.0 01-8.014-2.3zm-11.663-2.266a4.615 4.615.0 018.592-.09z" transform="translate(-1598.458 -613.144)" fill="#0f2b3c"></path></g><g id="Group_168" data-name="Group 168" transform="translate(162.554 6.524)"><path id="Path_254" data-name="Path 254" d="M1660.165 621.145c.017-.232.027-.466.024-.7a7.375 7.375.0 10-14.749.155c0 .236.017.47.04.7a7.266 7.266.0 00.673 2.382 7.375 7.375.0 0013.389-.141l-3.268.034a4.616 4.616.0 01-8.014-2.3zm-11.663-2.266a4.614 4.614.0 018.592-.09z" transform="translate(-1645.44 -613.144)" fill="#0f2b3c"></path></g><g id="Group_169" data-name="Group 169" transform="translate(123.093)"><path id="Path_255" data-name="Path 255" d="M1554.01 605.147a10.636 10.636.0 11-2.72-7.1l-1.983 1.982a7.837 7.837.0 101.656 7.09h-6.884v-2.851h9.895Q1554.01 604.7 1554.01 605.147z" transform="translate(-1532.736 -594.51)" fill="#0f2b3c"></path></g></g></g></svg></a><div class="footer-wrapper_branding-address" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 11pt !important; vertical-align: baseline; color: rgb(105, 105, 105); display: flex; flex-direction: row; place-content: flex-start start;"><i class="gfg-icon gfg-icon_pin" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 14.6667px; vertical-align: baseline;"></i><span style="box-sizing: border-box; margin: auto 0px auto 10px; padding: 0px; border: 0px; font-size: 14.6667px; vertical-align: baseline; user-select: text !important; text-decoration: none; color: var(--gfg-footer-text-color);">A-143, 9th Floor, Sovereign Corporate Tower,<br style="box-sizing: border-box;">Sector-136, Noida, Uttar Pradesh - 201305</span></div><div class="footer-wrapper_branding-email" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 11pt !important; vertical-align: baseline; color: rgb(105, 105, 105); display: flex; flex-direction: row; place-content: flex-start start;"><i class="gfg-icon gfg-icon_mail" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 14.6667px; vertical-align: baseline;"></i><a href="mailto:feedback@geeksforgeeks.org" style="box-sizing: border-box; margin: auto 0px auto 10px; padding: 0px; border: 0px; font-size: 14.6667px; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none;">feedback@geeksforgeeks.org</a></div><div class="footer-wrapper_branding-social" style="box-sizing: border-box; margin: 16px 0px 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex;"><a href="https://www.facebook.com/geeksforgeeks.org/" rel="noopener noreferrer" aria-label="GeeksforGeeks Facebook" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="facebook" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px 0px;"></div></a><a href="https://www.instagram.com/geeks_for_geeks/" rel="noopener noreferrer" aria-label="GeeksforGeeks Instagram" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="instagram" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px -38px;"></div></a><a href="https://in.linkedin.com/company/geeksforgeeks" rel="noopener noreferrer" aria-label="GeeksforGeeks LinkedIn" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="linkedin" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px -76px;"></div></a><a href="https://twitter.com/geeksforgeeks" rel="noopener noreferrer" aria-label="GeeksforGeeks Twitter" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="twitter" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px -114px;"></div></a><a href="https://www.youtube.com/geeksforgeeksvideos" rel="noopener noreferrer" aria-label="GeeksforGeeks YouTube" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="youtube" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px -152px;"></div></a><a href="https://play.google.com/store/apps/details?id=free.programming.programming" rel="noopener noreferrer" aria-label="GeeksforGeeks App" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none;"><div class="android" style="box-sizing: border-box; margin: 0px 0px 0px 5px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-image: url(&quot;https://media.geeksforgeeks.org/wp-content/cdn-uploads/social_sprites_icons.svg&quot;); display: inline-block; background-size: 100%; width: 38px; height: 38px; background-position: 0px -380px;"></div></a></div></div><div class="footer-wrapper_links" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-grow: 1; flex-direction: row; justify-content: space-between;"><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;">Company</li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/about/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">About Us</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://geeksforgeeks.zohorecruit.in/careers" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Careers</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/press-release/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">In Media</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/about/contact-us/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Contact Us</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/privacy-policy/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Privacy Policy</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/copyright-information/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Copyright Policy</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/advertise-with-us/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Advertise with us</a></li></ul><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;">Learn</li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/learn-data-structures-and-algorithms-dsa-tutorial/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">DSA</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/fundamentals-of-algorithms/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Algorithms</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/data-structures/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Data Structures</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/gfg-sde-sheet-a-complete-guide-for-sde-preparation/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">SDE Cheat Sheet</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/machine-learning/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Machine learning</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/articles-on-computer-science-subjects-gq/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">CS Subjects</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/videos/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Video Tutorials</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://practice.geeksforgeeks.org/courses/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Courses</a></li></ul><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding-top: 0px; padding-right: 0px; padding-bottom: 0px !important; padding-left: 0px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;"><a class="link-head" href="https://news.geeksforgeeks.org/?ref=footer" style="box-sizing: border-box; margin: 0px 0px -10px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: none; display: inline-block; text-align: initial; font-weight: 600;">News</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/top?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Top News</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/technology?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Technology</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/work-career?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Work &amp; Career</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/business?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Business</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/finance?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Finance</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/lifestyle?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Lifestyle</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://news.geeksforgeeks.org/knowledge?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Knowledge</a></li></ul><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;">Languages</li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/python-programming-language/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Python</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/java/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Java</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/c-plus-plus/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">CPP</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/golang/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Golang</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/csharp-programming-language/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">C#</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/sql-tutorial/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">SQL</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/kotlin-programming-language/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Kotlin</a></li></ul><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;">Web Development</li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/web-development/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Web Tutorials</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/django-tutorial/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Django Tutorial</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/html-tutorials/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">HTML</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/javascript-tutorial/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">JavaScript</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/bootstrap-tutorials/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Bootstrap</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/reactjs-tutorials/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">ReactJS</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/nodejs/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">NodeJS</a></li></ul><ul class="footer-wrapper_links-list" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; list-style: none; display: flex; flex-direction: column; margin-block: 0px 1em; margin-inline: 0px; padding-inline-start: 30px;"><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 10px; border: 0px; font-size: 13.5pt; vertical-align: baseline; line-height: 1.67; color: var(--color-gfg); font-weight: 600;">Contribute</li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/contribute/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Write an Article</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/how-to-improve-an-article/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Improve an Article</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://write.geeksforgeeks.org/pick-article?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Pick Topics to Write</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/write-interview-experience/?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Write Interview Experience</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://www.geeksforgeeks.org/careers/?job_type=1&amp;ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Internships</a></li><li style="box-sizing: border-box; margin: 0px; padding: 0px 0px 6px; border: 0px; font-size: 10.8px; vertical-align: baseline; line-height: 1.67;"><a href="https://script.geeksforgeeks.org/on-boarding/youtube?ref=footer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: var(--gfg-footer-text-color); text-decoration: none; display: inline-block; text-align: initial;">Video Internship</a></li></ul></div></div><div class="footer-strip" style="box-sizing: border-box; margin: 0px; padding: 0px 0px 0px 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; background-color: var(--color-gfg-alternate); font-family: var(--font-sofia); height: 40px; display: flex; color: white;"><div class="copyright" style="box-sizing: border-box; margin: auto 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; align-items: center;"><a href="https://www.geeksforgeeks.org/" rel="noopener noreferrer" target="_blank" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: white !important; text-decoration: none;">@geeksforgeeks</a><span> </span><span style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; user-select: text !important; text-decoration: none; color: white !important;">,<span> </span><a href="https://www.geeksforgeeks.org/copyright-information/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 11pt; vertical-align: baseline; outline: none; color: white !important; text-decoration: none;">Some rights reserved</a></span></div><div class="social-links" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline;"></div></div></footer><div class="darkMode-wrap" data-mode="Switch to Light Mode" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: fixed; left: 0px; border-top-right-radius: 50%; border-bottom-right-radius: 50%; background-color: rgb(19, 20, 23); box-shadow: rgba(255, 255, 255, 0.5) 0px 0px 4px; transition: all 200ms ease-in 0s; z-index: 1000 !important; bottom: 4.75px; color: rgba(0, 0, 0, 0.84); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button data-gfg-action="toggleGFGTheme" style="box-sizing: border-box; border: 0px; border-radius: 50%; font-family: inherit; margin: 2px; padding: 8px 10px; line-height: normal; box-shadow: rgba(0, 0, 0, 0.1) 0px 0px 4px; transform: scale(0.75); background-color: rgb(228, 228, 232); cursor: pointer; transition: all 200ms ease-in 0s; width: 45px; height: 45px;"><i class="gfg-icon gfg-icon_dark-mode" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 13.3333px; vertical-align: baseline;"></i></button></div><div class="lightbox-target" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: fixed; top: 0px; bottom: 0px; z-index: -1; background: rgba(0, 0, 0, 0.7); width: 1012.8px; opacity: 0; transition: all 0.5s ease-in-out 0s; overflow: hidden; cursor: -webkit-zoom-out !important; color: rgba(0, 0, 0, 0.84); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img id="lightbox-image" src="https://www.geeksforgeeks.org/wrapper-classes-java/" alt="Lightbox" style="box-sizing: border-box; margin: auto; padding: 0px; border: 3px solid white; font-size: 10.8px; vertical-align: baseline; position: absolute; inset: 0px; max-height: 0%; max-width: 0%; box-shadow: rgba(0, 0, 0, 0.3) 0px 0px 8px; transition: all 0.5s ease-in-out 0s; cursor: auto !important;"><span class="lightbox-close" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; user-select: text !important; display: block; width: 50px; height: 50px; border-radius: 50%; background: white; color: black; text-decoration: none; position: absolute; cursor: pointer; transition: opacity 200ms ease 0s; top: 10px !important; right: 10px !important;"></span></div><div class="shell" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; color: rgba(0, 0, 0, 0.84); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="shell-container" style="box-sizing: border-box; margin: 0px; padding: 10px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: fixed; bottom: 0px; transform: translateY(100%); left: 0px; width: 1012.8px; background-color: var(--gfg-tint-color); box-shadow: rgba(183, 183, 183, 0.16) 0px -2px 6px; font-family: var(--font-sofia); text-align: center; transition: transform 400ms ease-in-out 0s; z-index: 999 !important;"><div class="shell-container_content" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; align-items: center; justify-content: center; color: var(--gfg-body-color);"><h2 style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 24px; vertical-align: baseline; clear: both; color: var(--color-black) ;">Start Your Coding Journey Now!</h2><div class="shell-container_actions" style="box-sizing: border-box; margin: 0px 0px 0px 32px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; align-items: center;"><button title="Login" data-gfg-action="login-modal" style="box-sizing: border-box; border: 1px solid var(--color-gfg); border-radius: 4px; font-family: inherit; margin-right: 24px; margin-bottom: 0px; padding: 8px 40px; line-height: normal; color: var(--color-gfg); background-color: var(--gfg-tint-color); box-shadow: none; outline: none; cursor: pointer; font-size: 16px;">Login</button><button title="Register" data-gfg-action="register-modal" style="box-sizing: border-box; border: 1px solid var(--color-gfg); border-radius: 4px; font-family: inherit; margin-right: 0px; margin-bottom: 0px; padding: 8px 40px; line-height: normal; color: white; background-color: var(--color-gfg); box-shadow: none; outline: none; cursor: pointer; font-size: 16px;">Register</button></div></div></div></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Creating Wrapper Objects.
## Autoboxing
## Wrapper Objects Conversion
# Garbage Collection
# Java Memory Management Overview
# Collections and Generics
# HashCode and Equals methods.
# Collections classes.
# Comparator and Comparable interfaces.
# Collections Sorting
# Generics
# File IO
# Understanding of various File related classes
# Read/Write Files
# Various IO Stream Classes and their usages.
# Class Hierarchy of various File IO classes.
# Java Stream API
# Lambda Expressions
# Functional Interfaces
# SupplierConsumer and BiConsumer
# Predicate and BiPredicate
# Function and BiFunction
# UnaryOperator and BinaryOperator
# Using Java Streams with Collections.
# Serialization
# ObjectOutputStream and ObjectInputStream.
# Object Graphs.
# Using writeObject and readObject.
# Inner Classes
# Regular Inner Classes
# Method-Local Inner Class
# Anonymous Inner Class
# Static Inner Class
# Threads
# Creating Threads and starting.
# Thread States.
# Sleep, notify, notifyAll, yield, join methods.
# Synchronization.
# Locks.
# Thread Interaction.



















































































































































































































































































