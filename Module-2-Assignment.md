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
# Using Try-Catch and Try-with-Resource
# Finally
# Exception Hierarchy
# Creating a custom Exception
# Strings
# String, StringBuilder and StringBuffer.
# String manipulation and various methods on String class.
# String and Memory
# Dates
# Working with Dates, TimeZone
# Date Parsing, Conversion
# Wrapper Classes
# Using Wrapper Classes.
# Creating Wrapper Objects.
# Autoboxing
# Wrapper Objects Conversion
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
