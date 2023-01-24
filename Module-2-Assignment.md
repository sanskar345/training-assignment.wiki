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

Types of Polymorphism in Java
There are two main types of polymorphism in Java.

1. Compile-time polymorphism
This type of polymorphism in Java is also called static polymorphism or static method dispatch. It can be achieved by method overloading. In this process, an overloaded method is resolved at compile time rather than resolving at runtime.

Method overloading
Consider a class where multiple methods have the same name. It will be difficult for the compiler to distinguish between every method.

To overcome this problem, we pass a different number of arguments to the method or different types of arguments to the method. In this way, we achieve method overloading.

In other words, a class can have multiple methods of the same name, and each method can be differentiated either by bypassing different types of parameters or bypassing a different number of parameters.

Example 1

Passing different numbers of arguments to the function.

class CompileTime {
  // perimeter method with a single argument
  static int perimeter(int a) {
    return 4 * a;
  }
  // perimeter method with two arguments (overloading)
  static int perimeter(int l, int b) {
    return 2 * (l + b);
  }
}
class Polymorphism {
  public static void main(String[] args) {
    // calling perimeter method by passing a single argument 
    System.out.println("Side of square : 4\nPerimeter of square will be : " + Compiletime.perimeter(4) + "\n");
    // calling perimeter method by passing two arguments
    System.out.println("Sides of rectangle are : 10, 13\nPerimeter of rectangle will be : " + Compiletime.perimeter(10, 13));
  }
}
Output

Side of square : 4
Perimeter of square will be : 16

Sides of rectangle are : 10, 13
Perimeter of rectangle will be : 46
Explanation

In the above example, the CompileTime class has two functions, both having the same name, but the first function has a single argument to pass, and another one has two arguments to pass.

Here, the perimeter() function can calculate the perimeter of square and rectangle. In this way, two functions having the same name are distinguished, and compile-time polymorphism is achieved.

For the first time, when we call the perimeter method, we pass a single integer to the method, so the first method is evoked, and for the second time, we pass two integers to the method, and this time the second method is evoked.

Example 2

Passing different types of argument to the function.

class Compiletime{
    // contact method, which takes two arguments String and long 
	static void contact(String fname, long number) {
		System.out.println("Name : "+fname+"\nNumber : "+number);
 	}
    // contact method, which takes two arguments and both are Strings (overloading)
	static void contact(String fname, String mailid) {
		System.out.println("Name : "+fname+"\nEmail : "+mailid);
	}
}
class Polymorphism{
    public static void main(String[] args) {
        // calling first contact method
        Compiletime.contact("Soham", 1234567890);
        System.out.print("\n");
        // calling second contact method
        Compiletime.contact("Soham", "soham@mail.com");
    }
}
Output

Name : Soham
Number : 1234567890

Name : Soham
Email : soham@mail.com
Explanation

In the above example, the CompileTime class has two functions, both having the same name, but in the first function, we pass a string and long as an argument, and in the second function, we pass two strings as an argument.

It shows that we can save the person's contact by mobile number or email. In this way, compile-time polymorphism is achieved.

For the first time, when we call the contact() method, we pass a name and mobile number (string and long) as arguments, so the first contact method is evoked.

The second time while calling the contact method, we pass a name and email (string and string) as arguments, so the second contact method is evoked.

2. Runtime Polymorphism
Runtime polymorphism is also called Dynamic method dispatch. Instead of resolving the overridden method at compile-time, it is resolved at runtime.

Here, an overridden child class method is called through its parent's reference. Then the method is evoked according to the type of object. In runtime, JVM figures out the object type and the method belonging to that object.

Runtime polymorphism in Java occurs when we have two or more classes, and all are interrelated through inheritance. To achieve runtime polymorphism, we must build an "IS-A" relationship between classes and override a method.

Method overriding
If a child class has a method as its parent class, it is called method overriding.

If the derived class has a specific implementation of the method that has been declared in its parent class is known as method overriding.

Rules for overriding a method in Java
There must be inheritance between classes.
The method between the classes must be the same(name of the class, number, and type of arguments must be the same).
Example 1: Animal class

//parent class Animal
class Animal{
    // creating place method
	void place(){
		System.out.println("Animals live on earth.");
	}
}
// Dog class extends Animal class
class Dog extends Animal{
    // overriding place method
	void place(){
		System.out.println("Dog lives in kennel.");
	}
}
// Horse class extends Animal class
class Horse extends Animal{
    // overriding place method
	void place(){
		System.out.println("Horse lives in stable.");
	}
}
// Rabbit class extends Animal class
class Rabbit extends Animal{
    // overriding place method
	void place(){
		System.out.println("Rabbit lives in burrow.");
	}
}
class Polymorphism{
    public static void main(String[] args) {
        // creating object of Animal class
    	Animal A = new Animal();
    	A.place();
    	A = new Dog();
    	A.place();
    	A = new Horse();
    	A.place();
    	A = new Rabbit();
    	A.place();
    }
}
Output

Animals live on earth.
Dog lives in kennel.
Horse lives in stable.
Rabbit lives in burrow.
Explanation

In the above example, the Animal class is parent class, and Dog, Horse, Rabbit are its derived class where the place() method is overridden.

We have created an instance of the Animal class. When an object of every child class is created, the method inside the child class is called. As, the parent class method is overridden by child class.

Example 2: Shape Class

// parent class Shape
class Shape{
    // creating area method
	void area(){
		System.out.println("Formula for areas.");
	}
}
// Square class extends Shape class
class Square extends Shape{
    // overriding area method
	void area(){
		System.out.println("Area of square : a * a");
	}
}
// Rectangle class extends Shape class
class Rectangle extends Shape{
    // overriding area method
	void area(){
		System.out.println("Area of rectangle : 2 * (a + b)");
	}
}
// Circle class extends Shape class
class Circle extends Shape{
    // overriding area method
	void area(){
		System.out.println("Area of circle : pi * r * r");
	}
}
class Polymorphism{
    public static void main(String[] args) {
        // creating new object of Shape class
    	Shape S = new Shape();
    	S.area();
    	S = new Square();
    	S.area();
    	S = new Rectangle();
    	S.area();
    	S = new Circle();
    	S.area();
    }
}
Output

Formula for areas.
Area of square : a * a
Area of rectangle : 2 * (a + b)
Area of circle : pi * r * r
Explanation

In the above example, the Shape class is parent class and Square, Rectangle, and Circle are its derived class where the area() method is overridden.

Example 3: Bank Class

// parent class Bank
class Bank{
    // creating rateOfInterest method
	float rateOfInterest(){
		return 0;
	}
}
// ICICI class extends Bank class
class ICICI extends Bank{
    // overriding rateOfInterest method
	float rateOfInterest(){
		return 5.5f;
	}
}
// SBI class extends Bank class
class SBI extends Bank{
    // overriding rateOfInterest method
	float rateOfInterest(){
		return 10.6f;
	}
}
// HDFC class extends Bank class
class HDFC extends Bank{
    // overriding rateOfInterest method
	float rateOfInterest(){
		return 9.4f;
	}
}
class Polymorphism{
    public static void main(String[] args) {
        // creating variable of Bank class
    	Bank B;
	B = new ICICI();
    	System.out.println("Rate of interest of ICICI is: "+B.rateOfInterest());
    	B = new SBI();
    	System.out.println("Rate of interest of SBI is: "+B.rateOfInterest());
    	B = new HDFC();
    	System.out.println("Rate of interest of HDFC is: "+B.rateOfInterest());
    }
}
Output

Rate of interest of ICICI is: 5.5
Rate of interest of SBI is: 10.6
Rate of interest of HDFC is: 9.4
Explanation

In the above example, the Bank class is parent class and ICICI, SBI, and HDFC are its derived class where the rate() method is overridden.

Example 4: Using Data Members

// Parent class
class Parent{
	int value = 50;
}
// Child class extends Parent class
class Child extends Parent{
	int value = 100;
}
class Polymorphism{
    public static void main(String[] args) {
    // creating new object of Parent class
	Parent obj1 = new Child();
	System.out.println("Child value : "+obj1.value);
    }
}
Output

Child value : 50
Explanation

In the above example, we can see that value in the child class is not overrode, as the "value" remains 50 after overriding. The above program concludes that data members are not overridden, so data members can't achieve polymorphism.

Example 5: Multilevel Inheritance

// parent class Animal
class Animal{
    // creating move method
	void move(){
		System.out.println("Animals can move.");
	}
}
// Tiger class extends Animal class
class Tiger extends Animal{
    // overriding move method
	void move(){
		System.out.println("Tiger can walk as well as run.");
	}
}
// Cub class extends Tiger class
class Cub extends Tiger{
    // overriding move method
	void move(){
		System.out.println("Cub can walk.");
	}
}
class Polymorphism{
    public static void main(String[] args) {
                // creating new object of Animal class
		Animal A = new Animal();
		A.move();
		A = new Tiger();
		A.move();
		A = new Cub();
		A.move();
    }
}
Output

Animals can move.
Tiger can walk as well as run.
Cub can walk.
Explanation

In the above example, the Animal class extends the Tiger class and the Tiger class extends the Cub class. move() function is overridden in the Tiger class and the Cub class.



##  Overriding/Overloading
# Operators
# Instanceof
# Conditional
# Logical
# Arithmetic
# Control Flow Statements
# For Loop
# Enhanced For Loop
# While Loop
# Switch
# Do Loop
# Continue/Break
# Labelled/Unlabelled Statements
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
