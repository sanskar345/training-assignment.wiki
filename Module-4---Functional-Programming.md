# Functional Programming - 

* Its main focus is on “what to solve” in contrast to an imperative style where the main focus is “how to solve”.
* Programming Languages that support Functional Programming are Javascript, Python.

## Concepts of functional programming: 

* Pure functions
* Recursion
* Referential transparency
* Functions are First-Class and can be Higher-Order
* Variables are Immutable

### Pure Functions : 

These functions have two main properties. First, they always produce the same output for same arguments irrespective of anything else. 
Secondly, they have no side-effects i.e. they do not modify any arguments or local/global variables or input/output streams. 
Later property is called immutability. The pure function’s only result is the value it returns. They are deterministic. 
Programs done using functional programming are easy to debug because pure functions have no side effects or hidden I/O. Pure functions also make it easier to write parallel/concurrent applications. When the code is written in this style, a smart compiler can do many things – it can parallelize the instructions, wait to evaluate results when needing them, and memorize the results since the results never change as long as the input doesn’t change. 

``
sum(x, y)  // sum is function taking x and y as arguments
   return x + y // sum is returning sum of x and y without changing them
``