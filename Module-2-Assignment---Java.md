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
In Java, creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its type and name.

* Source File Declaration:
A Java file can have only one public class. If one source file contains a public class, the Java filename should be the public class name. Also, a Java source file can only have one package statement and unlimited import statements. The package statement (if any) must be the primary (non-comment) line during a source file and the import statements (if any) must come after the package and before the category declaration.

* Identifiers Declaration:
Identifiers in Java can begin with a letter, an underscore, or a currency character. Other types of naming are not allowed. They can be of any length. Only in the case of JavaBeans methods, they must be named using CamelCase, and counting on the method’s purpose, must start with set, get, is, add, or remove. In Java, we have variables, methods, classes, packages, and interfaces as identifiers.
 
* Local Variables:
The scope of local variables will be only within the given method or class. These variables should be initialized during declaration. 

* Instance Variables:
Instance variables are values that can be defined inside the class but outside the methods and begin to live when the class is defined.

Here, unlike local variables, we don’t need to assign initial values.
It can be defined as public, private, and protected.
It can be defined as a final.
It cannot be defined as abstract and static.

* Constructors:
We use the constructor to create new objects. Each class is built by the compiler, even if we do not create a constructor defined in itself. constructors can take arguments, including methods and variable arguments. They must have the same name as the name of the class in which it is defined. They can be defined as public, protected, or private. Static cannot be defined because it has a responsibility to create objects. Since it cannot be overridden, it cannot be defined as final and abstract. When the constructor is overloaded, the compiler does not define the default constructor, so we have to define it. The constructor creation order is from bottom to top in the inheritance tree .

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

```

class MyClass {
    // field, constructor, and 
    // method declarations
}

```

##  Declare Interfaces

```

Syntax:
interface <interface_name>{  
      
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
}  

```

##  Declare Class Members

Example - 

```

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
        
}

```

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


Instance Initializer block is used to initialize the instance data member. It run each time when object of the class is created.
The initialization of the instance variable can be done directly but there can be performed extra operations while initializing the instance variable in the instance initializer block.

Rules for instance initializer block :

*  The instance initializer block is created when instance of the class is created.
*  The instance initializer block is invoked after the parent class constructor is invoked (i.e. after super() constructor call).
*  The instance initializer block comes in the order in which they appear.

Tip: If we want to execute some code once for all objects of a class then we will be using [Static Block in Java]

##  Arrays, Enums

Types of Array in java
There are two types of array.

* Single Dimensional Array
* Multidimensional Array
### Single Dimensional Array in Java
Syntax to Declare an Array in Java
```
dataType[] arr; (or)  
dataType []arr; (or)  
dataType arr[];  
Instantiation of an Array in Java

arrayRefVar=new datatype[size];  
```
### Example of Java Array
Let's see the simple example of a java array, where we are going to declare, instantiate, initialize and traverse an array.

//Java Program to illustrate how to declare, instantiate, initialize  
//and traverse the Java array.  

```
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

``` 

### Multidimensional Array in Java
In such case, data is stored in row and column based index (also known as matrix form).

Syntax to Declare Multidimensional Array in Java
```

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

```
### Example of Multidimensional Java Array
Let's see the simple example to declare, instantiate, initialize and print the 2Dimensional array.
```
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
```
## Enums

An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables).

To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters:

### Example
```
enum Level {
  LOW,
  MEDIUM,
  HIGH
}
```
You can access enum constants with the dot syntax:
```
Level myVar = Level.MEDIUM;
```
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
```
class Subclass-name extends Superclass-name  
{  
   //methods and fields  
}  
```
### The types of Inheritance in Java.

* Single Inheritance
* Multi-level Inheritance
* Hierarchical Inheritance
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
```
class Simple1{  
 public static void main(String args[]){  
 Simple1 s=new Simple1();  
 System.out.println(s instanceof Simple1);//true  
 }  
}  
```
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
```
for (int i = 0; i < 5; i++) {
  System.out.println(i);
}
```
## Enhanced For Loop
```
for(data_type variable : array | collection){  
//body of for-each loop  
}  
```
## While Loop
```
while (condition){    
//code to be executed   
I ncrement / decrement statement  
}    
```
## Switch
```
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
```
## Do Loop
```
do{    
//code to be executed / loop body  
//update statement   
}while (condition);  
```
## Continue/Break

* Java Break
You have already seen the break statement used in an earlier chapter of this tutorial. It was used to "jump out" of a switch statement.

The break statement can also be used to jump out of a loop.

This example stops the loop when i is equal to 4:

Example
```
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    break;
  }
  System.out.println(i);
}
```
* Java Continue
The continue statement breaks one iteration (in the loop), if a specified condition occurs, and continues with the next iteration in the loop.

This example skips the value of 4:

Example
```
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
  }
  System.out.println(i);
}
```
## Labelled/Unlabelled Statements

Yes. Java supports labeled statements. You can put a label before a for statement and use the break/continue controls to jump to that label. 

Example
See the example below.

```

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
```
# Exceptions
## Using Try-Catch and Try-with-Resource

The try statement allows you to define a block of code to be tested for errors while it is being executed.

The catch statement allows you to define a block of code to be executed, if an error occurs in the try block.

The try and catch keywords come in pairs:

Syntax : 
```
try {
  //  Block of code to try
}
catch(Exception e) {
  //  Block of code to handle errors
}
```
* The throw keyword
The throw statement allows you to create a custom error.

The throw statement is used together with an exception type. There are many exception types available in Java: ArithmeticException, FileNotFoundException, ArrayIndexOutOfBoundsException, SecurityException, etc:

Example
Throw an exception if age is below 18 (print "Access denied"). If age is 18 or older, print "Access granted":
```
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

```

## Finally

Finally
The finally statement lets you execute code, after try...catch, regardless of the result:

Example
```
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
```
## Exception Hierarchy

![](https://static.javatpoint.com/core/images/hierarchy-of-exception-handling.png)

## Creating a custom Exception
```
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
```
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
```
import java.time.LocalDateTime; // import the LocalDateTime class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myObj = LocalDateTime.now();
    System.out.println(myObj);
  }
}

```

## Date Parsing, Conversion

You can use the DateTimeFormatter class with the ofPattern() method in the same package to format or parse date-time objects.

# Wrapper Classes
## Using Wrapper Classes.

<html>
<body>
<!--StartFragment--><div id="main" class="wrapper single-page" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-basis: auto; flex-grow: 1; background-color: var(--gfg-body-color-alternate)  !important; flex-direction: column !important; color: rgba(0, 0, 0, 0.84); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="container-fluid bg-light" id="home-page" style="box-sizing: border-box; margin: 0px !important; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; scroll-behavior: smooth; position: relative; width: 1012.8px; max-width: 100%; background-color: var(--gfg-body-color)  !important; line-height: 1.5 !important;"><div class="article-page_flex" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: flex; flex-direction: row;"><div class="leftBar" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; flex-basis: calc(55% + 2px); max-width: calc(55% + 2px); min-width: 50%;"><div class="article--viewer" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; position: relative; z-index: 1; background-color: transparent; color: var(--color-black);"><div class="article--viewer_content" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 10.8px; vertical-align: baseline; text-align: left;"><div class="a-wrapper" style="box-sizing: border-box; margin: 40px 0px 0px; padding: 0px; border: 0px solid white; font-size: 10.8px; vertical-align: baseline; position: relative; border-radius: 16px;"><article class="content post-140172 post type-post status-publish format-standard hentry category-java tag-java-wrapper-class" id="post-140172" style="box-sizing: border-box; margin: 0px; padding: 40px; border: 0px; font-size: 10.8px; vertical-align: baseline; display: block; text-align: left !important; position: relative; font-family: var(--font-sofia);"><div class="text" style="box-sizing: border-box; margin: 10px 0px 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; letter-spacing: 0.015rem; line-height: 1.67; font-family: var(--font-din); color: var(--color-black);"><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);">A Wrapper class is a class whose object wraps or contains primitive data types. When we create an object to a wrapper class, it contains a field and in this field, we can store primitive data types. In other words, we can wrap a primitive value into a wrapper class object.</p><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Need of Wrapper Classes</strong></p><div id="GFG_AD_gfg_mobile_336x280" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;"></div><ol style="box-sizing: border-box; margin: 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; list-style: outside decimal;"><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">They convert primitive data types into objects. Objects are needed if we wish to modify the arguments passed into a method (because primitive types are passed by value).</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">The classes in java.util package handles only objects and hence wrapper classes help in this case also.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">Data structures in the Collection framework, such as<span> </span><a href="https://www.geeksforgeeks.org/arraylist-in-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline;">ArrayList</a><span> </span>and<span> </span><a href="https://www.geeksforgeeks.org/vector-vs-arraylist-java/" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; outline: none; color: var(--color-gfg); text-decoration: underline; font-weight: 500; display: inline;">Vector</a>, store only objects (reference types) and not primitive types.</li><li style="box-sizing: border-box; margin: 0px 0px 0px 24px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: left; line-height: 1.58;">An object is needed to support synchronization in multithreading.</li></ol><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">Primitive Data types and their Corresponding Wrapper class</strong></p><p style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; color: var(--color-black);"><img src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java.png" alt="Wrapper-Class-in-Java" class="aligncenter size-full wp-image-465504" srcset="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java.png 1000w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-300x153.png 300w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-768x392.png 768w, https://media.geeksforgeeks.org/wp-content/cdn-uploads/20200806191733/Wrapper-Class-in-Java-660x337.png 660w" sizes="(max-width: 1000px) 100vw, 1000px" style="box-sizing: border-box; margin: 0px auto !important; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: block; height: 300px !important; max-width: 100%; max-height: 300px !important; width: auto; object-fit: contain; cursor: pointer; float: unset !important;"></p><div id="_GFG_ABP_Incontent_728x90" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; text-align: center;"></div><div id="GFG_AD_Desktop_InContent_ATF_336x280" data-google-query-id="CMXvpMev4vwCFU4X1Qodrq0JeA" style="box-sizing: border-box; margin: 20px 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; min-height: 280px; text-align: center;"><div id="google_ads_iframe_/27823234/GFG_Desktop_PostContent_336x280_0__container__" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0pt none; font-size: 17px; vertical-align: baseline; width: 336px; height: 0px;"></div></div><p align="center" style="box-sizing: border-box; margin: 0px 0px 10px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; user-select: text !important; text-align: center; color: var(--color-black);"><strong style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline;">

## Autoboxing

Autoboxing
The automatic conversion of primitive data type into its corresponding wrapper class is known as autoboxing, for example, byte to Byte, char to Character, int to Integer, long to Long, float to Float, boolean to Boolean, double to Double, and short to Short.

Since Java 5, we do not need to use the valueOf() method of wrapper classes to convert the primitive into objects.

Wrapper class Example: Primitive to Wrapper
```
//Java program to convert primitive into objects  
//Autoboxing example of int to Integer  
public class WrapperExample1{  
public static void main(String args[]){  
//Converting int into Integer  
int a=20;  
Integer i=Integer.valueOf(a);//converting int into Integer explicitly  
Integer j=a;//autoboxing, now compiler will write Integer.valueOf(a) internally  
  
System.out.println(a+" "+i+" "+j);  
}}  
```
## Wrapper Objects Conversion

### Unboxing
The automatic conversion of wrapper type into its corresponding primitive type is known as unboxing. It is the reverse process of autoboxing. Since Java 5, we do not need to use the intValue() method of wrapper classes to convert the wrapper type into primitives.

Wrapper class Example: Wrapper to Primitive
```
//Java program to convert object into primitives  
//Unboxing example of Integer to int  
public class WrapperExample2{    
public static void main(String args[]){    
//Converting Integer to int    
Integer a=new Integer(3);    
int i=a.intValue();//converting Integer to int explicitly  
int j=a;//unboxing, now compiler will write a.intValue() internally    
    
System.out.println(a+" "+i+" "+j);    
}}    
```
# Garbage Collection
## Java Memory Management Overview

Memory Management in Java
In Java, memory management is the process of allocation and de-allocation of objects, called Memory management. Java does memory management automatically. Java uses an automatic memory management system called a garbage collector. Thus, we are not required to implement memory management logic in our application. Java memory management divides into two major parts:

JVM Memory Structure
Working of the Garbage Collector

JVM creates various run time data areas in a heap. These areas are used during the program execution. The memory areas are destroyed when JVM exits, whereas the data areas are destroyed when the thread exits.

Memory Management in Java
Method Area
Method Area is a part of the heap memory which is shared among all the threads. It creates when the JVM starts up. It is used to store class structure, superclass name, interface name, and constructors. The JVM stores the following kinds of information in the method area:

A Fully qualified name of a type (ex: String)
The type's modifiers
Type's direct superclass name
A structured list of the fully qualified names of super interfaces.
Heap Area
Heap stores the actual objects. It creates when the JVM starts up. The user can control the heap if needed. It can be of fixed or dynamic size. When you use a new keyword, the JVM creates an instance for the object in a heap. While the reference of that object stores in the stack. There exists only one heap for each running JVM process. When heap becomes full, the garbage is collected.

* Garbage Collector Overview
When a program executes in Java, it uses memory in different ways. The heap is a part of memory where objects live. It?s the only part of memory that involved in the garbage collection process. It is also known as garbage collectible heap. All the garbage collection makes sure that the heap has as much free space as possible. The function of the garbage collector is to find and delete the objects that cannot be reached.

# Collections and Generics
## HashCode and Equals methods.

### equals() method

In java equals() method is used to compare equality of two Objects. The equality can be compared in two ways:

Shallow comparison: The default implementation of equals method is defined in Java.lang.Object class which simply checks if two Object references (say x and y) refer to the same Object. i.e. It checks if x == y. Since Object class has no data members that define its state, it is also known as shallow comparison.
Deep Comparison: Suppose a class provides its own implementation of equals() method in order to compare the Objects of that class w.r.t state of the Objects. That means data members (i.e. fields) of Objects are to be compared with one another. Such Comparison based on data members is known as deep comparison.

#### Hashcode()

It returns the hashcode value as an Integer. Hashcode value is mostly used in hashing based collections like HashMap, HashSet, HashTable….etc. This method must be overridden in every class which overrides equals() method.
Syntax :

public int hashCode()

// This method returns the hash code value 
// for the object on which this method is invoked.
The general contract of hashCode is:

During the execution of the application, if hashCode() is invoked more than once on the same Object then it must consistently return the same Integer value, provided no information used in equals(Object) comparison on the Object is modified. It is not necessary that this Integer value to be remained same from one execution of the application to another execution of the same application.
If two Objects are equal, according to the equals(Object) method, then hashCode() method must produce the same Integer on each of the two Objects.
If two Objects are unequal, according to the equals(Object) method, It is not necessary the Integer value produced by hashCode() method on each of the two Objects will be distinct. It can be same but producing the distinct Integer on each of the two Objects is better for improving the performance of hashing based Collections like HashMap, HashTable…etc.
Note: Equal objects must produce the same hash code as long as they are equal, however unequal objects need not produce distinct hash codes.

## Collections classes.

Java Collections framework comes with many implementation classes for the interfaces. Most common implementations are [ArrayList](https://www.digitalocean.com/community/tutorials/java-arraylist), [HashMap](https://www.digitalocean.com/community/tutorials/java-hashmap) and HashSet. Java 1.5 included Concurrent implementations; for example ConcurrentHashMap and CopyOnWriteArrayList. Usually Collection classes are not thread-safe and their iterator is fail-fast. In this section, we will learn about commonly used collection classes.

1. HashSet Class
[Java HashSet](https://www.digitalocean.com/community/tutorials/java-hashset) is the basic implementation the Set interface that is backed by a [HashMap](https://www.digitalocean.com/community/tutorials/java-hashmap). It makes no guarantees for iteration order of the set and permits the null element.

This class offers constant time performance for basic operations (add, remove, contains and size), assuming the hash function disperses the elements properly among the buckets. We can set the initial capacity and load factor for this collection. The load factor is a measure of how full the hash map is allowed to get before its capacity is automatically increased.

2. TreeSet Class
A NavigableSet implementation based on a TreeMap. The elements are ordered using their natural ordering, or by a Comparator provided at set creation time, depending on which constructor is used.

Refer: [Java Comparable Comparator](https://www.digitalocean.com/community/tutorials/comparable-and-comparator-in-java-example)

This implementation provides guaranteed log(n) time cost for the basic operations (add, remove, and contains).

Note that the ordering maintained by a set (whether or not an explicit comparator is provided) must be consistent with equals if it is to correctly implement the Set interface. (See Comparable or Comparator for a precise definition of consistent with equals.) This is so because the Set interface is defined in terms of the equals operation, but a TreeSet instance performs all element comparisons using its compareTo (or compare) method, so two elements that are deemed equal by this method are, from the standpoint of the set, equal.

3. ArrayList Class
[Java ArrayList](https://www.digitalocean.com/community/tutorials/java-arraylist) is the resizable-array implementation of the List interface. Implements all optional list operations, and permits all elements, including null. In addition to implementing the List interface, this class provides methods to manipulate the size of the array that is used internally to store the list. (This class is roughly equivalent to Vector, except that it is unsynchronized.)

The size, isEmpty, get, set, iterator, and list iterator operations run in constant time. The add operation runs in amortized constant time, that is, adding n elements requires O(n) time. All of the other operations run in linear time (roughly speaking). The constant factor is low compared to that for the LinkedList implementation.

Further reading: [Java ArrayList and Iterator](https://www.digitalocean.com/community/tutorials/copyonwritearraylist-java)

4. LinkedList Class
Doubly-linked list implementation of the List and Deque interfaces. Implements all optional list operations, and permits all elements (including null).

All of the operations perform as expected for a doubly-linked list. Operations that index into the list will traverse the list from the start or the end, whichever is closer to the specified index.

5. HashMap Class
Hash table based implementation of the Map interface. This implementation provides all of the optional map operations and permits null values and the null key. HashMap class is roughly equivalent to Hashtable, except that it is unsynchronized and permits null. This class makes no guarantees for the order of the map.

This implementation provides constant-time performance for the basic operations (get and put). It provides constructors to set initial capacity and load factor for the collection.

Further Read: [HashMap vs ConcurrentHashMap](https://www.digitalocean.com/community/tutorials/concurrenthashmap-in-java)

6. TreeMap Class
A Red-Black tree based NavigableMap implementation. The map is sorted according to the natural ordering of its keys, or by a Comparator provided at map creation time, depending on which constructor is used.

This implementation provides guaranteed log(n) time cost for the containsKey, get, put, and remove operations. Algorithms are adaptations of those in Cormen, Leiserson, and Rivest’s Introduction to Algorithms.

Note that the ordering maintained by a TreeMap, like any sorted map, and whether or not an explicit comparator is provided, must be consistent with equals if this sorted map is to correctly implement the Map interface. (See Comparable or Comparator for a precise definition of consistent with equals.) This is so because the Map interface is defined in terms of the equals operation, but a sorted map performs all key comparisons using its compareTo (or compare) method, so two keys that are deemed equal by this method are, from the standpoint of the sorted map, equal. The behavior of a sorted map is well-defined even if its ordering is inconsistent with equals; it just fails to obey the general contract of the Map interface.

7. PriorityQueue Class
Queue processes its elements in FIFO order but sometimes we want elements to be processed based on their priority. We can use PriorityQueue in this case and we need to provide a Comparator implementation while instantiation the PriorityQueue. PriorityQueue doesn’t allow null values and it’s unbounded. For more details about this,

## Comparator and Comparable interfaces.

### Using Comparable Interface

A comparable object is capable of comparing itself with another object. The class itself must implements the java.lang.Comparable interface to compare its instances. 
Consider a Movie class that has members like, rating, name, year. Suppose we wish to sort a list of Movies based on year of release. We can implement the Comparable interface with the Movie class, and we override the method compareTo() of Comparable interface. 

### Using Comparator

Unlike Comparable, Comparator is external to the element type we are comparing. It’s a separate class. We create multiple separate classes (that implement Comparator) to compare by different members.
Collections class has a second sort() method and it takes Comparator. The sort() method invokes the compare() to sort objects.
To compare movies by Rating, we need to do 3 things : 
 

Create a class that implements Comparator (and thus the compare() method that does the work previously done by compareTo()).
Make an instance of the Comparator class.
Call the overloaded sort() method, giving it both the list and the instance of the class that implements Comparator.

## Collections Sorting

java.util.Collections.sort() method is present in java.util.Collections class. It is used to sort the elements present in the specified [list](https://www.geeksforgeeks.org/list-interface-java-examples/) of Collection in ascending order. It works similar to [java.util.Arrays.sort()](https://www.geeksforgeeks.org/arrays-sort-in-java-with-examples/) method but it is better than as it can sort the elements of Array as well as linked list, queue and many more present in it.

## Generics


Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types. An entity such as class, interface, or method that operates on a parameterized type is a generic entity.

Like C++, we use <> to specify parameter types in generic class creation. To create objects of a generic class, we use the following syntax. 

```
// Java program to show working of user defined
// Generic classes
  
// We use < > to specify Parameter type
class Test<T> {
    // An object of type T is declared
    T obj;
    Test(T obj) { this.obj = obj; } // constructor
    public T getObject() { return this.obj; }
}
  
// Driver class to test above
class Main {
    public static void main(String[] args)
    {
        // instance of Integer type
        Test<Integer> iObj = new Test<Integer>(15);
        System.out.println(iObj.getObject());
  
        // instance of String type
        Test<String> sObj
            = new Test<String>("GeeksForGeeks");
        System.out.println(sObj.getObject());
    }
}

```

# File IO
## Understanding of various File related classes

<html>
<body>
<!--StartFragment--><p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The File class is an abstract representation of file and directory pathname. A pathname can be either absolute or relative.</p><p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The File class have several methods for working with directories and files such as creating new directories or files, deleting and renaming directories or files, listing the contents of a directory etc.</p><h3 class="h3" style="line-height: 1.3em; font-weight: 400; font-family: erdana, helvetica, arial, sans-serif; color: rgb(97, 11, 75); font-size: 21px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Fields</h3>

Modifier | Type | Field | Description
-- | -- | -- | --
static | String | pathSeparator | It is system-dependent path-separator character, represented as a string for convenience.
static | char | pathSeparatorChar | It is system-dependent path-separator character.
static | String | separator | It is system-dependent default name-separator character, represented as a string for convenience.
static | char | separatorChar | It is system-dependent default name-separator character.

<!--EndFragment-->
</body>
</html>

## Read/Write Files

Create a File
To create a file in Java, you can use the createNewFile() method. This method returns a boolean value: true if the file was successfully created, and false if the file already exists. Note that the method is enclosed in a try...catch block. This is necessary because it throws an IOException if an error occurs (if the file cannot be created for some reason):

Example
```
import java.io.File;  // Import the File class
import java.io.IOException;  // Import the IOException class to handle errors

public class CreateFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt");
      if (myObj.createNewFile()) {
        System.out.println("File created: " + myObj.getName());
      } else {
        System.out.println("File already exists.");
      }
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```
The output will be:

File created: filename.txt

[Run Example »](https://www.w3schools.com/java/showjava.asp?filename=demo_files_create)

To create a file in a specific directory (requires permission), specify the path of the file and use double backslashes to escape the "\" character (for Windows). On Mac and Linux you can just write the path, like: /Users/name/filename.txt

Example
File myObj = new File("C:\\Users\\MyName\\filename.txt");
[Run Example »](https://www.w3schools.com/java/showjava.asp?filename=demo_files_create2)

Write To a File
In the following example, we use the FileWriter class together with its write() method to write some text to the file we created in the example above. Note that when you are done writing to the file, you should close it with the close() method:

Example
```
import java.io.FileWriter;   // Import the FileWriter class
import java.io.IOException;  // Import the IOException class to handle errors

public class WriteToFile {
  public static void main(String[] args) {
    try {
      FileWriter myWriter = new FileWriter("filename.txt");
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      myWriter.close();
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```
The output will be:

Successfully wrote to the file.



Program to read from a file using BufferedReader class
```
import java. Io *;
class ReadTest
{
  public static void main(String[] args)
  {
    try
    {
      File fl = new File("d:/myfile.txt");
      BufferedReader br = new BufferedReader(new FileReader(fl)) ;
      String str;
      while ((str=br.readLine())!=null)
      {
        System.out.println(str);
      }
      br.close();
      fl.close();
    }
    catch(IOException  e) { 
      e.printStackTrace(); 
    }
  }
}
```

Program to write to a File using FileWriter class
```
import java. Io *;
class WriteTest
{
 public static void main(String[] args)
 {
  try
  {
   File fl = new File("d:/myfile.txt");
   String str="Write this string to my file";
   FileWriter fw = new FileWriter(fl) ;
   fw.write(str);
   fw.close();
   fl.close();
  }
  catch (IOException  e)
  { e.printStackTrace(); }
 }
}
```
## Various IO Stream Classes and their usages.

Before understanding IO streams, let us discuss streams. A Stream is also a sequence of data. It is neither a data structure nor it stores data. Take an example of a river stream, where water flows from source to destination. Similarly, these are data streams; data flows through one point to another.

To handle these sequences, we introduce a term called IO streams.

The java.io package helps the user to perform all types of input-output operations. Java IO package is primarily focused on input-output files, network streams, internal memory buffers, etc. Data is read and written from Java IO's InputStream and OutputStream classes.

In other words, IO streams in java help to read the data from an input stream such as a file and write the data into an output stream such as the standard display or a file again. It represents source as input and destination as output. It can handle all types of data, from primitive values to advanced objects.

## Class Hierarchy of various File IO classes.





![](https://static.javatpoint.com/java/javaio/images/java-outputstream.png)







![](https://static.javatpoint.com/java/javaio/images/java-inputstream.png)



# Java Stream API
## Lambda Expressions

Lambda Expressions were added in Java 8.

A lambda expression is a short block of code which takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

Syntax
The simplest lambda expression contains a single parameter and an expression:

parameter -> expression
To use more than one parameter, wrap them in parentheses:

(parameter1, parameter2) -> expression
Expressions are limited. They have to immediately return a value, and they cannot contain variables, assignments or statements such as if or for. In order to do more complex operations, a code block can be used with curly braces. If the lambda expression needs to return a value, then the code block should have a return statement.

(parameter1, parameter2) -> { code block }
  
## Functional Interfaces

Functional Interface is an interface with only single abstract method. As a functional interface can have only one abstract method that’s why it is also known as Single Abstract Method Interfaces or SAM Interfaces. We can either create our own functional interface or can use predefined functional interfaces provided by java.

* Example -- 
```
package com.w3spoint;
 
@FunctionalInterface  
interface AddInterface{  
    void add(int a, int b);  
}  
 
public class FunctionalInterfaceExample implements AddInterface {
	public void add(int a, int b){  
        System.out.println(a+b);  
    } 
	public static void main(String args[]){
		FunctionalInterfaceExample fie = new FunctionalInterfaceExample();  
        fie.add(10, 20);  
	}
}
```
## SupplierConsumer and BiConsumer

A supplier is any method which takes no arguments and returns a value. Its job is to supply an instance of an expected class.

Whereas, a consumer is a method that consumes some value (as in method argument), and does some operations on them. So a Consumer is any method which takes arguments and returns nothing.

* Supplier : 
For example, every reference to a getter method is a supplier.
```
public class MyClass {
	private Integer count;

	public Integer getCount() {
		return this.count;
	}
}
```
* Consumer : 
For example, every reference to a setter method is consumer:
```
public class MyClass {
	private Integer count;

	public void setCount(Integer count){
		this.count = count;
	}
}
```
## Predicate and BiPredicate

Predicate is a functional interface in Java that accepts exactly one input and can return a boolean value. Before going into it, we first need to understand the Functional Interface.

Example : 
```
Predicate<Employee> maleAndAgeGreaterThan25 =
                employee -> Gender.MALE.equals(employee.getGender()) 
                    && employee.getAge() > 25;
```
BiPredicate is a functional interface in Java that accepts two inputs and can return a boolean value. It is similar to the Predicate interface. The only difference is that it takes two inputs instead of one.

Example : 
```
BiPredicate<Integer, Integer> isDivisible = (a, b) -> a % b == 0;
```
## Function and BiFunction

The Function interface is a pre-defined functional interface that can be used as an assignment target for a lambda expression or method reference. It takes a single parameter and returns result by calling the apply() method. While the BiFunction interface is also a pre-defined functional interface that takes two parameters and returns a result. It is similar to the Function interface except it takes two parameters.

Syntax: 
```
@FunctionalInterface
public interface Function<T, R>

@FunctionalInterface
public interface BiFunction<T, U, R>
Example
import java.util.function.BiFunction;
import java.util.function.Function;

public class SampleFunctionBiFunctionTest {
   public static void main(String[] args) {
      Function<Integer, Integer> printNumber = a -> a*10;
      System.out.println("The number is: "+ printNumber.apply(10));

      BiFunction<Integer, Integer, Integer> add = (a, b) -> a+b;
      System.out.println("The addition of two numbers are: "+ add.apply(3,2));
   }
}
```
## UnaryOperator and BinaryOperator

### UnaryOperator

The UnaryOperator Interface<T> is a part of the java.util.function package which has been introduced since Java 8, to implement [functional programming in Java.](https://www.geeksforgeeks.org/functional-programming-paradigm/) It represents a function which takes in one argument and operates on it. However what distinguishes it from a normal Function is that both its argument and return type are the same.

Hence this functional interface which takes in one generic namely:-

T: denotes the type of the input argument to the operation
Hence the UnaryOperator<T> overloads the Function<T, T> type. So it inherits the following methods from the Function Interface:

[T apply(T t)](https://www.geeksforgeeks.org/function-interface-in-java-with-examples/)
[default <V> Function<T, V> andThen(Function<? super R, ? extends V> after)](https://www.geeksforgeeks.org/function-interface-in-java-with-examples/)
[default <V> Function<V, R> compose(Function<? super V, ? extends T> before)](https://www.geeksforgeeks.org/function-interface-in-java-with-examples/)
The lambda expression assigned to an object of UnaryOperator type is used to define its accept() which eventually applies the given operation on its argument.

### BinaryOperator

The BinaryOperator Interface<T> is a part of the java.util.function package which has been introduced since Java 8, to implement [functional programming in Java.](https://www.geeksforgeeks.org/functional-programming-paradigm/) It represents a binary operator which takes two operands and operates on them to produce a result. However, what distinguishes it from a normal BiFunciton is that both of its arguments and its return type are same.

This functional interface which takes in one generic namely:- 

T: denotes the type of the input arguments and the return value of the operation
The BinaryOperator<T> extends the BiFunction<T, T, T> type. So it inherits the following methods from the BiFunction Interface:  

[apply(T t, T u)](https://www.geeksforgeeks.org/java-bifunction-interface-methods-apply-and-addthen/)
[andThen(Function<? super R, ? extends V> after)](https://www.geeksforgeeks.org/java-bifunction-interface-methods-apply-and-addthen/)
The lambda expression assigned to an object of BiaryOperator type is used to define its apply() which eventually applies the given operation on its arguments.

## Using Java Streams with Collections.

Introduced in Java 8, the Stream API is used to process collections of objects. A stream is a sequence of objects that supports various methods which can be pipelined to produce the desired result.
The features of Java stream are –

A stream is not a data structure instead it takes input from the Collections, Arrays or I/O channels.
Streams don’t change the original data structure, they only provide the result as per the pipelined methods.
Each intermediate operation is lazily executed and returns a stream as a result, hence various intermediate operations can be pipelined. Terminal operations mark the end of the stream and return the result.
Different Operations On Streams-
Intermediate Operations:

* map: The map method is used to returns a stream consisting of the results of applying the given function to the elements of this stream.
List number = Arrays.asList(2,3,4,5);
List square = number.stream().map(x->x*x).collect(Collectors.toList());
* filter: The filter method is used to select elements as per the Predicate passed as argument.
List names = Arrays.asList("Reflection","Collection","Stream");
List result = names.stream().filter(s->s.startsWith("S")).collect(Collectors.toList());
* sorted: The sorted method is used to sort the stream.
List names = Arrays.asList("Reflection","Collection","Stream");
List result = names.stream().sorted().collect(Collectors.toList());


Terminal Operations:

* collect: The collect method is used to return the result of the intermediate operations performed on the stream.
List number = Arrays.asList(2,3,4,5,3);
Set square = number.stream().map(x->x*x).collect(Collectors.toSet());
* forEach: The forEach method is used to iterate through every element of the stream.
List number = Arrays.asList(2,3,4,5);
number.stream().map(x->x*x).forEach(y->System.out.println(y));
* reduce: The reduce method is used to reduce the elements of a stream to a single value.
The reduce method takes a BinaryOperator as a parameter.
List number = Arrays.asList(2,3,4,5);
int even = number.stream().filter(x->x%2==0).reduce(0,(ans,i)-> ans+i);

Here ans variable is assigned 0 as the initial value and i is added to it .

# Serialization

Serialization in Java is a mechanism of writing the state of an object into a byte-stream. It is mainly used in Hibernate, RMI, JPA, EJB and JMS technologies.

The reverse operation of serialization is called deserialization where byte-stream is converted into an object. The serialization and deserialization process is platform-independent, it means you can serialize an object on one platform and deserialize it on a different platform.

For serializing the object, we call the writeObject() method of ObjectOutputStream class, and for deserialization we call the readObject() method of ObjectInputStream class.

We must have to implement the Serializable interface for serializing the object.

## ObjectOutputStream and ObjectInputStream.

### ObjectOutputStream class
The ObjectOutputStream class is used to write primitive data types, and Java objects to an OutputStream. Only objects that support the java.io.Serializable interface can be written to streams.

<html>
<body>
<!--StartFragment--><p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-family: inter-bold, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 700;">Constructor</strong></p>

1) public ObjectOutputStream(OutputStream out) throws IOException {} | It creates an ObjectOutputStream that writes to the specified OutputStream.
-- | --


<p style="user-select: text !important; color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-family: inter-bold, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-weight: 700;">Important Methods</strong></p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Method | Description
-- | --
1) public final Object readObject() throws IOException, ClassNotFoundException{} | It reads an object from the input stream.
2) public void close() throws IOException {} | It closes ObjectInputStream.

<!--EndFragment-->
</body>
</html>

## Object Graphs.

An Object Graph is the set of objects which will be serialized automatically, if the object which contains reference to them is serialized.
In other words, we can say that when we serialize any object and if it contains any other object reference then JVM serializes the object and as well as its object references.

## Using writeObject and readObject.

For serializing the object, we call the writeObject() method of ObjectOutputStream class, and for deserialization we call the readObject() method of ObjectInputStream class. We must have to implement the Serializable interface for serializing the object.

# Inner Classes
## Regular Inner Classes

Java inner class or nested class is a class that is declared inside the class or interface.

We use inner classes to logically group classes and interfaces in one place to be more readable and maintainable.

Additionally, it can access all the members of the outer class, including private data members and methods.
```
* Syntax of Inner class -- 
class Java_Outer_class{  
 //code  
 class Java_Inner_class{  
  //code  
 }  
}  
```
## Method-Local Inner Class

A class i.e., created inside a method, is called local inner class in java. Local Inner Classes are the inner classes that are defined inside a block. Generally, this block is a method body. Sometimes this block can be a for loop, or an if clause. Local Inner classes are not a member of any enclosing classes. They belong to the block they are defined within, due to which local inner classes cannot have any access modifiers associated with them. However, they can be marked as final or abstract. These classes have access to the fields of the class enclosing it.

If you want to invoke the methods of the local inner class, you must instantiate this class inside the method.

Java local inner class example
LocalInner1.java
```
public class localInner1{  
 private int data=30;//instance variable  
 void display(){  
  class Local{  
   void msg(){System.out.println(data);}  
  }  
  Local l=new Local();  
  l.msg();  
 }  
 public static void main(String args[]){  
  localInner1 obj=new localInner1();  
  obj.display();  
 }  
}  
```
## Anonymous Inner Class

Java anonymous inner class is an inner class without a name and for which only a single object is created. An anonymous inner class can be useful when making an instance of an object with certain "extras" such as overloading methods of a class or interface, without having to actually subclass a class.

In simple words, a class that has no name is known as an anonymous inner class in Java. It should be used if you have to override a method of class or interface. Java Anonymous inner class can be created in two ways:

Class (may be abstract or concrete).
Interface
Java anonymous inner class example using class
TestAnonymousInner.java
```
abstract class Person{  
  abstract void eat();  
}  
class TestAnonymousInner{  
 public static void main(String args[]){  
  Person p=new Person(){  
  void eat(){System.out.println("nice fruits");}  
  };  
  p.eat();  
 }  
}  
```

## Static Inner Class

A static class is a class that is created inside a class, is called a static nested class in Java. It cannot access non-static data members and methods. It can be accessed by outer class name.

It can access static data members of the outer class, including private.
The static nested class cannot access non-static (instance) data members or
Java static nested class example with instance method

* Example -- 
```
class TestOuter1{  
  static int data=30;  
  static class Inner{  
   void msg(){System.out.println("data is "+data);}  
  }  
  public static void main(String args[]){  
  TestOuter1.Inner obj=new TestOuter1.Inner();  
  obj.msg();  
  }  
}  
```
# Threads
## Creating Threads and starting.

* 1) Java Thread Example by extending Thread class
```
class Multi extends Thread{  
public void run(){  
System.out.println("thread is running...");  
}  
public static void main(String args[]){  
Multi t1=new Multi();  
t1.start();  
 }  
}  
```
* 2) Java Thread Example by implementing Runnable interface
```
class Multi3 implements Runnable{  
public void run(){  
System.out.println("thread is running...");  
}  
  
public static void main(String args[]){  
Multi3 m1=new Multi3();  
Thread t1 =new Thread(m1);   // Using the constructor Thread(Runnable r)  
t1.start();  
 }  
} 

```

## Thread States.

A thread state. A thread can be in one of the following states:
[NEW](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#NEW)
A thread that has not yet started is in this state.
[RUNNABLE](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#RUNNABLE)
A thread executing in the Java virtual machine is in this state.
[BLOCKED](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#BLOCKED)
A thread that is blocked waiting for a monitor lock is in this state.
[WAITING](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#WAITING)
A thread that is waiting indefinitely for another thread to perform a particular action is in this state.
[TIMED_WAITING](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#TIMED_WAITING)
A thread that is waiting for another thread to perform an action for up to a specified waiting time is in this state.
[TERMINATED](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#TERMINATED)
A thread that has exited is in this state.
A thread can be in only one state at a given point in time. These states are virtual machine states which do not reflect any operating system thread states.

## Sleep, notify, notifyAll, yield, join methods.

### 1. yield() Method

The yield() basically means that the thread is not doing anything particularly important and if any other threads or processes need to be run, they should run. Otherwise, the current thread will continue to run.

Use of yield method: 

* Whenever a thread calls java.lang.Thread.yield method gives hint to the thread scheduler that it is ready to pause its execution. The thread scheduler is free to ignore this hint.
* If any thread executes the yield method, the thread scheduler checks if there is any thread with the same or high priority as this thread. If the processor finds any thread with higher or same priority then it will move the current thread to Ready/Runnable state and give the processor to another thread and if not – the current thread will keep executing.
* Once a thread has executed the yield method and there are many threads with the same priority is waiting for the processor, then we can’t specify which thread will get the execution chance first.
* The thread which executes the yield method will enter in the Runnable state from Running state.
* Once a thread pauses its execution, we can’t specify when it will get a chance again it depends on the thread scheduler.
* The underlying platform must provide support for preemptive scheduling if we are using the yield method.

### 2. sleep() Method

This method causes the currently executing thread to sleep for the specified number of milliseconds, subject to the precision and accuracy of system timers and schedulers. 

### 3. join() Method

The join() method of a Thread instance is used to join the start of a thread’s execution to the end of another thread’s execution such that a thread does not start running until another thread ends. If join() is called on a Thread instance, the currently running thread will block until the Thread instance has finished executing. The join() method waits at most this many milliseconds for this thread to die. A timeout of 0 means to wait forever.

###  The notify() : 
method is defined in the Object class, which is Java's top-level class. It's used to wake up only one thread that's waiting for an object, and that thread then begins execution.

### notifyAll(): 
The notifyAll() wakes up all threads that are waiting on this object's monitor.

## Synchronization.

Synchronization in java is the capability to control the access of multiple threads to any shared resource. In the Multithreading concept, multiple threads try to access the shared resources at a time to produce inconsistent results. The synchronization is necessary for reliable communication between threads.

### Why we use Synchronization

* Synchronization helps in preventing thread interference.
* Synchronization helps to prevent concurrency problems.
* Types of Synchronization

Example - 

Acess_modifiers synchronized return_type method_name (Method_Parameters) {
}

## Locks.

The Lock interface has been around since Java 1.5. It's defined inside the java.util.concurrent.lock package, and it provides extensive operations for locking.

Refer to  - https://www.baeldung.com/java-concurrent-locks

## Thread Interaction.

Inter-thread communication or Co-operation is all about allowing synchronized threads to communicate with each other.

Cooperation (Inter-thread communication) is a mechanism in which a thread is paused running in its critical section and another thread is allowed to enter (or lock) in the same critical section to be executed.It is implemented by following methods of Object class:

wait()
notify()
notifyAll()
