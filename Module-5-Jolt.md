# JSON
JSON stands for JavaScript Object Notation. JSON is based on a subset of the JavaScript programming language, but it is language-independent and can be used with any programming language. JSON is often used to transmit data between a server and a web application. A JSON object is a collection of key-value pairs, where the keys are strings and the values can be strings, numbers, booleans, arrays, or other JSON objects.

# JOLT 
Jolt is a Java-based library for transforming JSON data from one format to another. It provides a simple way to convert JSON data into a new structure by specifying a set of transformation rules in JSON format. Jolt is particularly useful when working with complex or nested JSON structures, as it allows you to extract, modify, and combine data from multiple sources.

# How data is Transformed in JOLT

The transformation process in JOLT involves creating a set of JSON specifications or rules, called JOLT specifications or JOLT chains, that describe how the input JSON should be transformed. These specifications define the operations that should be performed on the input JSON data, such as removing or renaming fields, changing the data types, or modifying the structure of the data.

JOLT specifications are created using a simple syntax that consists of a series of key-value pairs. The keys in these pairs represent the input JSON fields, while the values represent the desired output fields or transformations. JOLT supports a variety of transformation operations, including shift, default, remove, and modify.

# Spec In JOLT

A JOLT specification is a set of rules that defines how JSON data should be transformed from one format to another

# Advantages and Disadvantages of JOLT

## Advantages - 

* Minimizes the code in Java applications.
* Faster data transfrmation.
* Spec can be reused and can be useful to transform the same type of data with some changes.

## Disadvantages - 

* Requirement of high memory as it stores whole objects rather than a stream.
* Documentation is bad.
* No stable release.
* It is difficult to write a spec for a complex JSON.

# Operations In JOLT

There are several types of operations in JOLT.
They are:
 
* shift

* default

* remove

* sort

* cardinality

* modify-default-beta

* modify-overwrite-beta

## shift

Used to change the structure of a JSON, keeping the values contained in that same JSON.

Example - 

Input  

```
{ 
  "client": { 
    "name": "Sample Client", 
    "email": "sample-client@email.com", 
    "ssn": "123.456.789.10", 
    "birthDate": "02/15/1985", 
    "address": "Sample Client street, 123",
    "country": "United States",
    "number": "8888-8888"
  } 
}
```
Spec: 

```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "birthDate": "customer.birthDate",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```
Explanation - 

Through the "." (dot) notation, we are able to define levels in the new JSON that we want to create. With "name":"customer.fullName" we take the value of the field name and throw it into the field fullName inside of the object customer, and in "address":"customer.address.street" we take the value of the field address and throw it into the field street inside of the object address which will also be contained in the object costumer.

output: 

```
{
  "customer" : {
    "fullName" : "Sample Client",
    "birthDate" : "02/15/1985",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "United States"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}
```

## default

It is used to add new fields or objects in a JSON if they don't already exist.

Example - 

Input  

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```
Spec: 

```
[
  {
    "operation": "default",
    "spec": {
      "customer": {
        "birthDate": "01/01/1970"
      }
    }
  }
]
```

output: 

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```


## remove

Used to remove fields or objects from a JSON.

Example - 

Input  

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10",
    "birthDate": "01/01/1970"
  }
}
```
Spec: 

```
[
  {
    "operation": "remove",
    "spec": {
      "customer": {
        "birthDate": ""
      }
    }
  }
]
```

output: 

```
{
  "customer": {
    "name": "Costumer Default",
    "ssn": "123.456.789.10"
  }
}
```


## sort

Used to sort fields and objects in JSON in alphabetical order.

Example - 

Input  

```
{
  "employee": {
    "phone": "9 9999-9999",
    "name": "Employee Sort",
    "birthDate": "01/01/1980",
    "role": "JOLT Analyst"
  }
}
```
Spec: 

```
[
  {
    "operation": "sort"
  }
]
```

output: 

```
{
  "employee": {
    "birthDate": "01/01/1980",
    "name": "Employee Sort",
    "phone": "9 9999-9999",
    "role": "JOLT Analyst"
  }
}
```


## cardinality

Used to transform simple fields and objects into lists of objects and vice-versa.

Example - 

Input  

```
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```
Spec: 

```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```

output: 

```
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}
```


## modify-default-beta

modify-default-beta will assign a value to a field if it does not exist

Example - 

Input  

```
{
  "student": {
    "name": "sanskar soni",
    "scores": [
      1,
      2,
      3,
      4
    ]
  }
}
```
Spec: 

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "student": {
        "name": "=toUpper(@(1,name))",
        "maxScore": "=max(@(1,scores))"
      }
    }
    }
]
```

output: 

```
{
  "student" : {
    "name" : "SANSKAR SONI",
    "scores" : [ 1, 2, 3, 4 ],
    "maxScore" : 4
  }
}
```


## modify-overwrite-beta

modify-overwrite-beta will overwrite any value even if the field already exists.

Example - 

Input  

```
{
  "student": {
    "name": "sanskar soni",
    "scores": [
      1,
      2,
      3,
      4
    ]
  }
}
```
Spec: 

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "student": {
        "name": "=toUpper(@(1,name))",
        "maxScore": "=max(@(1,scores))"
      }
    }
    }
]
```

output: 

```
{
  "student" : {
    "name" : "sanskar soni`",
    "scores" : [ 1, 2, 3, 4 ],
    "maxScore" : 4
  }
}

```

# Wildcards in JOLT

## &

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

Usage: RHS
Operation: shift

Example:

Input:

```
{
  "name": "Client Example",
  "email": "client-example@email.com"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "name": "client.&",
      "email": "client.&"
    }
  }
]
```

Output:

```
{
  "client": {
    "name": "Client Example",
    "email": "client-example@email.com"
  }
}
```

## * (asterisk)

References all fields and objects in a JSON without having to make their names explicit in the transformation.

Usage: LHS
Operations: shift, remove, cardinality, modify-default-beta e modify-overwrite-beta

Example:

Input:

```
{
  "name": "Customer Example",
  "email": "cliente-exemplo@email.com",
  "document": "1234567890",
  "birthDate": "10/31/1990",
  "address": "Customer Example Street"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "*": "customer.&",
      "document": "customer.ssn"
    }
  }
]
```

Output:

```
{
  "customer": {
    "name": "Customer Example",
    "email": "client-example@email.com",
    "document": "1234567890",
    "birthDate": "10/31/1990",
    "address": "Customer Example Street"
  }
}
```


## @

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

Usage: LHS e RHS
Operations: shift (LHS e RHS), modify-default-beta (RHS) e modify-overwrite-beta (RHS).

Example:

Input:

```
{
  "key": "code",
  "value": "123-ABC"
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]
```

Output:

```
{
  "product": {
    "code": "123-ABC"
  }
}
```


## $

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

Usage: LHS
Operations: shift

Example:

Input:

```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
```

Output:

```
{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
```


## '#'

If used in LHS, it has the function of entering values ​​manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Usage: LHS e RHS
Operations: shift

Example:

Input:

```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "weight": 25 
  } 
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#DEFAULT-CATEGORY": "product.category"
      }
    }
  }
]
```

Output:

```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "category": "CATEG-1", 
    "weight": 25 
  } 
}
```


## | (pipe)

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

Usage: LHS
Operations: shift

Example:

Input:

```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

Spec:

```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]
```

Output:

```
{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

# Different Functions 

String   
toLower, toUpper, concat, join, split, substring, trim, leftPad e rightPad

Number   
min, max, abs, avg, intSum, doubleSum, longSum, intSubtract, doubleSubtract, longSubtract, divide e divideAndRound

Type      
toInteger, toDouble, toLong, toBoolean, toString, recursivelySquashNulls, squashNulls, size

List   
firstElement, lastElement, elementAt, toList, sort

# Map to list

Input: 
```
{
  "ratings": {
    "primary": 5,
    "quality": 4,
    "design": 5
  }
}
```

Spec:
```
[
  {
    "operation": "shift",
    "spec": {
      "ratings": {
        "*": {
          // #2 means go three levels up the tree (count from 0),
          //  and ask the "ratings" node, how many of it's
          //  children have been matched.
          //
          // This allows us to put the Name and the Value into
          //  the same object in the Ratings array.
          "$": "Ratings[#2].Name",
          "@": "Ratings[#2].Value"
        }
      }
    }
  }
]
```

Ouput:
```
{
  "Ratings" : [ {
    "Name" : "primary",
    "Value" : 5
  }, {
    "Name" : "quality",
    "Value" : 4
  }, {
    "Name" : "design",
    "Value" : 5
  } ]
}

```

# List to Map

Input:

```
{
  "Photos": [
    {
      "Id": "327703",
      "Caption": "TEST>> photo 1",
      "Url": "http://bob.com/0001/327703/photo.jpg"
    },
    {
      "Id": "327704",
      "Caption": "TEST>> photo 2",
      "Url": "http://bob.com/0001/327704/photo.jpg"
    }
  ]
}
````

Spec:

```
  [
    // Flatten an array of photo objects into a prefixed
    //  soup of properties.
    {
      "operation": "shift",
      "spec": {
        "Photos": {
          "*": {
            "Id": "photo-&1-id",
            "Caption": "photo-&1-caption",
            "Url": "photo-&1-url"
          }
        }
      }
    }
  ]
```

Output:

```
{
  "photo-0-id" : "327703",
  "photo-0-caption" : "TEST>> photo 1",
  "photo-0-url" : "http://bob.com/0001/327703/photo.jpg",
  "photo-1-id" : "327704",
  "photo-1-caption" : "TEST>> photo 2",
  "photo-1-url" : "http://bob.com/0001/327704/photo.jpg"
}

```

# How to multiply without using multiply 

For example, you want to multiply 2 * 3 = 6.

You can do this by - 1/3  = 0.3333, 
                     2/0.3333 = 6, 
                     that is . - 2/1/3 = 6

# Escaping Characters 

We can use \\ to escape character

Input - 

```
{
  "@ratings": {
    "value": 6
  }
}
```

Spec - 

```
[
  {
    "operation": "shift",
    "spec": {
      "\\@ratings": "rating"
    }
  }
  ]

```

Output - 

```
{
  "rating" : {
    "value" : 6
  }
}

```

# List Functions - 

* size - Gives the size of the list.
* firstElement - Gives the first element.
* lastElement - Gives the last element.
* sort - sorts the list in ascending order

Input - 

```
{
  "scores": [
    4,
    2,
    8,
    7,
    5
  ]
}
```

Spec - 

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      // what is the length of the scores array
      "numScores": "=size(@(1,scores))",
      //
      // Pull individual data out of the scores array
      "firstScore": "=firstElement(@(1,scores))",
      "lastScore": "=lastElement(@(1,scores))",
      //
      // Assuming that the scores array is always size of 5
      "scoreAtMidPoint": "=elementAt(@(1,scores),2)",
      // Sort the scores ascending
      "sortedScores": "=sort(@(1,scores))"
    }
  }
]
```

Output - 

```
{
  "scores" : [ 4, 2, 8, 7, 5 ],
  "numScores" : 5,
  "firstScore" : 4,
  "lastScore" : 5,
  "sortedScores" : [ 2, 4, 5, 7, 8 ]
}

```

# Concatenation in String 

* concat - concats strings.
* join -  join the values in the array into a string.

# How to grab LHS key values 

We can use $ for this.

Input - 

```
{
  "rating": {
    "primary": {
      "value": 3,
      "max": 5
    },
    "quality": {
      "value": 3,
      "max": 7
    }
  }
}
```

Spec - 

```
[
  {
    "operation": "shift",
    "spec": {
      "rating": {
        // loop thru all the ratings
        "*": {
          // "$" is actually "$(0)" means grab the key 0 levels up the tree
          //   and use that as the output.
          // "ratingNames[]" means send the ouput to a ratingNames array,
          //   even if there is only one output
          "$": "ratingNames[]"
        }
      }
    }
  }
]

```

Output -

```
{
  "ratingNames" : [ "primary", "quality" ]
}

```

# If-Else with Jolt

Example - 

In this example, we are making the field citizenship and on a conditional basis adding value to the field citizenship that is if Brazil then Brazilian and for any other Foreigner.

Input - 

```
{  
    "client": {    
        "name": "Sample client",    
        "age": "32",    
        "maritalStatus": "Single",    
        "country": "Brazil"  
    }
}
```

Spec - 

```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "client.name",
        "country": {
          "Brazil": {
            "#Brazilian": "client.citizenship"
          },
          "*": {
            "#Foreigner": "client.citizenship"
          }
        }
      }
    }
  }
]
```

output - 

```
{
  "client" : {
    "name" : "Sample client",
    "citizenship" : "Brazilian"
  }
}
```

# Type Conversion Example 

Input - 

```
{
  "running": "true",
  "name": "sanskar",
  "number": 44,
  "numberInString": "55"
}
```

Spec - 

```
[{
    "operation": "modify-overwrite-beta",
    "spec": {
      "running": ["=toBoolean", false],
      "name": ["=toBoolean", false],
      "number": ["=toString", "n/a"],
      "numberInString": ["=toInteger", 1]
    }
}
  ]

```

Output - 

```
{
  "running" : true,
  "name" : false,
  "number" : "44",
  "numberInString" : 55
}


```

# String Concatenation Example 

Input -

```
{
  "fname": "Sanskar",
  "lname": "Soni",
  "fullname": [
    "Sanskar",
    "Soni"
  ]
}
```

Spec - 

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "name": "=concat(@(1,fname), ' ',@(1,lname))",
      "fullName": "=join(' ', @(1,fullname))"
    }
  },

  // for removing

  {
    "operation": "remove",
    "spec": {
      "fname": "",
      "lname": "",
      "fullname": ""
    }
  }
  ]

```

Output - 

```
{
  "name" : "Sanskar Soni",
  "fullName" : "Sanskar Soni"
}

```

# Brief overview of JOLT functions

## String

* toLower - converts the string into lowercase -- accepts only one argument that is string.  
* toUpper - converts the string into uppercase -- accepts only one argument that is string.  
* concat - concats strings -- can accept multiple args of string   
* join - Join the string with the string given in first arg -- accepts three strings as argument where first is the joining string.  
* split - split the string into an array based on the given delimiter -- accepts two args : first - delimiter, second - string  
* substring - to create a substring -- accepts three args: first - string, second - start index, third - end index  
* trim - trims the extra space before and after the string -- accepts one arg that is string  
* leftPad e rightPad - adds the characters to the string on start or end to make it to the desired length -- accepts three args: first - input string,   
                     second - string desired length, third - character that is to be added   

## Type

* toInteger - converts the to int   
* toDouble - converts the to double  
* toLong - converts the to ong  
* toBoolean - converts the to int   
* toString - converts the to string  
* squashNulls - Regarding the recursivelySquashNulls and squashNulls functions, both are applicable only to objects and lists and serve to remove fields   
              with null values, however while recursivelySquashNulls will look at all levels below the object or list, squashNulls will look just 1 level 
              below.  
size - return the size of string  

## List 

* firstElement - returns the first element from the array -- accepts only one arg i.e. array  
* lastElement - returns the last element from the array -- accepts only one arg i.e. array   
* elementAt - return the element at index -- accepts two args: first - array, second - index  
* toList - return an array containing the give string -- accepts only one  arg that is string
* sort - sorts the array lexicographical order -- accepts only one arg i.e. array  

## Number

* min - return min from the array  -- accepts two arg - first and second val  
* max - returns max from the array  -- accepts two arg - first and second val   
* abs - give the absolute value -- accepts only one arg i.e. int val  
* avg - calculates the avg from the array -- accepts array  
* intSum - sums the array  -- accepts array and have variable args
* doubleSum - sums the array returns the value in double  -- accepts array and have variable args
* longSum - sums the array returns the value in long -- accepts array   and have variable args
* intSubtract - subtracts two value -- accepts two arg - first and second val   and have variable args
* doubleSubtract -- accepts two arg - first and second val   and have variable args
* longSubtract -- accepts two arg - first and second val   and have variable args
* divide e divideAndRound - divides two value -- accepts two arg - first and second val  
