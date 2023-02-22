# Functional Programming - 

* Its main focus is on “what to solve” in contrast to an imperative style where the main focus is “how to solve”.
* Programming Languages that support Functional Programming are Javascript, Python.
* building programs by applying and composing functions.
* FP also uses immutable data and avoids concepts like shared states.
* Functions are also treated like first-class citizens—meaning they can pass as arguments, return from other functions, and attach to names
* Many of [today’s top programming languages](https://www.codingdojo.com/blog/top-programming-languages)—including C#, Java, JavaScript, PHP, and Python—support programming in a functional style or use features found in FP.
* Some programming languages support nested functions
* Code is thread-safe when no two concurrent processes try to access the same data simultaneously. This bug is a race condition. Since pure functions never share a state with other sections of the program, race conditions can’t occur. 


## Concepts of functional programming: 

* Pure functions
* Recursion
* Referential transparency
* Functions are First-Class and can be Higher-Order
* Variables are Immutable
* Function Composition

### Pure Functions : 

These functions have two main properties. First, they always produce the same output for same arguments irrespective of anything else. 
Secondly, they have no side-effects i.e. they do not modify any arguments or local/global variables or input/output streams. 
Later property is called immutability. The pure function’s only result is the value it returns. They are deterministic. 
Programs done using functional programming are easy to debug because pure functions have no side effects or hidden I/O. Pure functions also make it easier to write parallel/concurrent applications. When the code is written in this style, a smart compiler can do many things – it can parallelize the instructions, wait to evaluate results when needing them, and memorize the results since the results never change as long as the input doesn’t change. 


`sum(x, y){`
   `return x + y `
`}`

`// sum is function taking x and y as arguments`
`//sum is returning sum of x and y without changing them`


**To see pure functions in action, refer to the following JavaScript code:**

`function updateMyAddress(newAddress) {`

   `const myAddress = [“ChurchSt”, “CovingtonCross”];`

   `myAddresses[myAddresses.length] = newAddress;`

   `return myAddresses;`

`}`

updateMyAddress() doesn’t need any external code to accomplish its tasks. This means it’s a pure function.

**To see impure functions in action, check out this JavaScript code:**
 
`const myAddresses = [“ChurchSt.”, “CovingtonCross”];`

`function updateMyAddress(newAddress) {`

  `myAddresses.push(newAddress);`

  `return myAddresses;`

`} `


updateMyAddess() is an impure function since it contains code (myAddress). This code mutates an external state, which gives updateMyAddress() some side effects.

### Recurrsion : 

There are no “for” or “while” loop in functional languages. Iteration in functional languages is implemented through recursion. Recursive functions repeatedly call themselves, until it reaches the base case. 

### Referential transparency : 

In functional programs variables once defined do not change their value throughout the program. Functional programs do not have assignment statements. If we have to store some value, we define new variables instead. This eliminates any chances of side effects because any variable can be replaced with its actual value at any point of execution. State of any variable is constant at any instant. 

### Functions are First-Class and can be Higher-Order : 

First-class functions are treated as first-class variable. The first class variables can be passed to functions as parameter, can be returned from functions or stored in data structures. Higher order functions are the functions that take other functions as arguments and they can also return functions. 

A programming language is said to have First-class functions when functions in that language are treated like any other variable. For example, in such a language, a function can be passed as an argument to other functions, can be returned by another function and can be assigned as a value to a variable.

Example  -
Assigning a function to a variable (First Class Function)  

`
const foo = () => {
  console.log("foobar");
};
foo(); // Invoke it using the variable
// foobar
`

### Variables are Immutable:  

In functional programming, we can’t modify a variable after it’s been initialized. We can create new variables – but we can’t modify existing variables, and this really helps to maintain state throughout the runtime of a program. Once we create a variable and set its value, we can have full confidence knowing that the value of that variable will never change.  

## Advantages and Disadvantages of Functional programming

### Advantages:  

* Pure functions are easier to understand because they don’t change any states and depend only on the input given to them. Whatever output they produce is the return value they give. Their function signature gives all the information about them i.e. their return type and their arguments.
* The ability of functional programming languages to treat functions as values and pass them to functions as parameters make the code more readable and easily understandable.
* Testing and debugging is easier. Since pure functions take only arguments and produce output, they don’t produce any changes don’t take input or produce some hidden output. They use immutable values, so it becomes easier to check some problems in programs written uses pure functions.
* It is used to implement concurrency/parallelism because pure functions don’t change variables or any other data outside of it.
* It adopts lazy evaluation which avoids repeated evaluation because the value is evaluated and stored only when it is needed.

### Disadvantages:  

* Sometimes writing pure functions can reduce the readability of code.
* Writing programs in recursive style instead of using loops can be bit intimidating.
* Writing pure functions are easy but combining them with the rest of the application and I/O operations is a difficult task.
* Immutable values and recursion can lead to decrease in performance.

## Applications: 

It is used in mathematical computations.
It is needed where concurrency or parallelism is required.

**Fact: Whatsapp needs only 50 engineers for its 900M users because Erlang is used to implement its concurrency needs. Facebook uses Haskell in its anti-spam system.**

### Function Composition: 

Function composition allows you to combine pure functions to create more complicated ones. The same principle applies in mathematics: the result of one function continues as the argument of the following function, and the result of the last function is the result of the whole.

In coding, we can combine multiple steps into a single code line or into a new function. 

# Why Functional Programming Matters : 

While FP has generally been less popular than object-oriented programming, it has grown in popularity in recent years due to the rise of machine learning and big data. Functional programming is notable for its ability to efficiently parallelize pure functions. Code for data analysis workflows and tasks is easier to analyze, test, and maintain using the functional programming paradigm.

Due to its pure nature, FP is ideally suited for analyzing extensive data sets and machine learning. Pure functions will always generate the same results, with no outside values to influence the final results. 

Algorithms created using FP can also quickly identify and correct errors. Many programmers and software developers would rather work with a programming paradigm that is easy to debug because of its pure functions. 

As highlighted in a paper published by John Hughes of the University of Glasgow, functional programming plays a crucial role in future tech development because of its modularity. Modularity breaks down large and complex projects into simpler modules. You can test the modules separately, which lessens the amount of time spent on unit testing and debugging.

“Functional programming languages provide two new kinds of glue — higher-order functions and lazy evaluation. Using these glues, one can modularize programs in new and useful ways,” Hughes notes in his paper.


# Object-Oriented Programming vs Functional Programming

While there are several key differences between object-oriented and functional programming, one is the imperative versus declarative programming model. 

OOP uses the imperative programming model, meaning functions are invariably coded in every step needed to solve a problem. You code each operation with the code itself specifying how to solve the problem. This model requires the programmer to know which functions are necessary to solve a problem instead of relying on models that can solve the problems. 

FP uses the declarative programming model, meaning it relies on the underlying concepts of a programming language to execute the necessary steps to reach the predetermined outcome. 

Imperative programs focus on the step-by-step process of solving a problem, whereas declarative programs focus on the result of solving a problem.

Another critical difference is mutability: OOP uses mutable data while FP uses immutable data. You can alter (or mutate) mutable objects after creation, whereas you can’t for immutable objects. In FP, you’ll need to make a copy of the object and use that copy to write the rest of your code. 

Overall, immutable code is easier to update, more efficient to manage, and easier to test and debug. And because variables are constant, the resulting code is easier to understand and reason about. Many programmers and software developers prefer to work with FP models. 

Ultimately, the right programming paradigm for you will depend on your intended application. OOP works best for standardized and straightforward projects, whereas FP works best for projects that require scalability and flexibility.

# Terms Used in Functional Programming - 

## High Order Function

* Functions can be variable

![image](https://user-images.githubusercontent.com/67117461/220603403-c640d3ec-9370-4b70-96ea-8cb96e12fba1.png)

* Function in an Argument and a function can return a function.  

![image](https://user-images.githubusercontent.com/67117461/220604257-6621c4cd-a7a1-4c86-a916-f513c9616c2e.png)

_Function that goes into another function is called Callback Functions_

## High Order Array Functions 

### Filter Array Function 

* This returns an array having those elements that contain or pass the particular login return in a callback function.

### Map Array Function

* A function that returns a new array by transforming the values of the array. For transformation it takes a function as an argument that has the transformation logic.   

![image](https://user-images.githubusercontent.com/67117461/220606798-446d72b0-c61f-4ce9-94d1-063e9c1299c6.png)

### Reduce

* Returns a value by doing something to all the values in a array. It also needs a callback function for the logic.  

![Untitled](https://user-images.githubusercontent.com/67117461/220621122-211a407c-065b-4d39-b36d-6033c0bf3ae0.png)


### reject 

* Rejects the element in an array that returns true in a callback function logic. It is like filter but reverse of it.

### find

* same as filter but returns only the first value which is true on login and so return an array containing a single element.

## Closures 

A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

Basically a function in a javascript is a closure because it has access to the outer scope of the function.  

![image](https://user-images.githubusercontent.com/67117461/220625625-b231679b-089f-4777-8825-e967a7a2c24c.png)   

init() creates a local variable called name and a function called displayName(). The displayName() function is an inner function that is defined inside init() and is available only within the body of the init() function. Note that the displayName() function has no local variables of its own. However, since inner functions have access to the variables of outer functions, displayName() can access the variable name declared in the parent function, init().  

![image](https://user-images.githubusercontent.com/67117461/220626215-a49b8306-31f9-440c-be44-5fd5c6fdf5ba.png)  

Running this code has exactly the same effect as the previous example of the init() function above. What's different (and interesting) is that the displayName() inner function is returned from the outer function before being executed.

At first glance, it might seem unintuitive that this code still works. In some programming languages, the local variables within a function exist for just the duration of that function's execution. Once makeFunc() finishes executing, you might expect that the name variable would no longer be accessible. However, because the code still works as expected, this is obviously not the case in JavaScript.

The reason is that functions in JavaScript form closures. A closure is the combination of a function and the lexical environment within which that function was declared. This environment consists of any local variables that were in-scope at the time the closure was created. In this case, myFunc is a reference to the instance of the function displayName that is created when makeFunc is run. The instance of displayName maintains a reference to its lexical environment, within which the variable name exists. For this reason, when myFunc is invoked, the variable name remains available for use, and "Mozilla" is passed to console.log.  

## currying  

Currying is when a function, instead of taking all arguments at one time, takes the first one and returns a new function that takes the second one and returns a new function which takes the third one, and so forth, until all arguments have been fulfilled. 





