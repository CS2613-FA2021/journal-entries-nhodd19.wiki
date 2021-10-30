## Syntax & Semantics
### Variables
* Unlike Java that uses data types to define variables like &nbsp; `int` &nbsp; `char` &nbsp; `String` &nbsp; and so on, <br />
 JavaScript defines variables by scope.
> ### Block Scope
>> in Block Scope, variables are scoped to the immediate enclosing block denoted by { }
> 1. let
> 2. const
> ### Function Scope
>> in Function Scope, variables are scoped to the immediate function body
> 3. var

### Comments
> One line comments: `// this is a single line comment` <br />
> Multiple line comments: `/* this used for a multi line comment */`

### Functions

Functions in JavaScript are defined in two distinct ways.

1. Typical function

```JavaScript
function synchronousSum(arr){
    let sum = 0;

  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr[i].length; j++) {
      sum = sum + arr[i][j]
    }
  }
  return sum
}
```
2. Arrow function

```JavaScript
let a = 4;
let b = 2;
() => a + b + 100;
```
### Testing
* JavaScript has functionality for you to implement a variety of testing frameworks based on your needs as a programmer or business.
<br /> Whether it be unit, integration, or e2e testing, there is a framework for everyone.
* A few of the most common frameworks include 
> 1. Jest
> 2. Jasmine
> 3. Mocha

* All testing frameworks are essentially laid out the same but the differences come with the syntax.

* For example this is what a typical Jest test would look like. <br />
within test, the purpose of the test is put in to tell the reader what it actually does.<br /> Then an assertion is made to check if the functionality works as expected.
>```JavaScript
>test('adds 1 + 2 to equal 3', () => {
>    expect(sum(5, 10)).toBe(15);
>  });
>```

***

## Data Structures and Libraries
### Primitive data types
1. <ins>String</ins>: JavaScript's String type is used to represent textual data. Each element in the String <br /> occupies a position in the String. The length of a String is the number of elements in it. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;can be denoted

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"hello my name is Nick"` &nbsp; or &nbsp;
`'hello my name is Nick'`

2. <ins>Boolean</ins>: Logical operator in JavaScript is denoted by `True` and `False`. <br /> 
 Everything that is undefined or zero equates to being `False` and everything with a value equates to being `True`


3. <ins>Number</ins>: Unlike most other programming languages, there is no specific primitive <br />  data type for different types of numbers like, integer, double, float etc. 

4. <ins>Undefined</ins>: A variable that has not been assigned a value is given 

### Data Structures

* JavaScript includes functionality for all of the normal data structures you would see in other programming languages.<br />
For example: Arrays, Stacks, Queues, linked lists, trees etc.

><ins>Arrays</ins>
> * You can define arrays by inserting the values initially 
>```JavaScript
>let movies = ["A Clockwork Orange", "The Shining", "Full Metal Jacket"];
>```
> * Or you can declare an array and insert elements based on the index
>```JavaScript
>let movies = [];
> movies[0]= "A Clockwork Orange";
> movies[1]= "The Shining";
> movies[2]= "Full Metal Jacket";
>```
> > 

### Libraries

- Generally speaking, JavaScript libraries are collections of prewritten code snippets that can  <br /> be used and reused to perform common JavaScript functions. <br />
- There are many Javascript libraries but ones list are most used <br />

1. <ins>React JS</ins>: JS is a web component-based library and an open source JavaSscript framework <br /> that helps developers design simple views for each state of the JavaScript application
2. <ins>JQuery</ins>: Query is a JavaScript library designed to simplify HTML DOM tree traversal and manipulation

***

## Supported Paradigms
### Functional Programming
> - Functional programming is a way of thinking about software construction by creating pure functions <br />
> - A function is called pure function if it always returns the same result for same argument values <br /> and it has no side effects like modifying an argument.
>```JavaScript
>function add(x,y){
>    return x + y;
>}
>```

### Object Oriented Programming
> - JavaScript is a prototype based object oriented language, which means it doesn't have classes <br /> rather, it defines behaviours using constructor function and then reuse it using the prototype. 
>```JavaScript
>class Dog {
>   constructor(name, weight, numDays) {
>      this._name = name;
>       this._weight = weight;
>       this._numDays = numDays;
>     }
>     get name(){
>         return this._name;
>     }
>     get weight(){
>         return this._weight;
>     }
>     get numDays(){
>         return this._numDays;
>     }
>   }
>```
### Asynchronous Programming

> * Asynchronous Programming was devised to alleviate the time from which an API call is made to it actually returning a value. <br />
> This is style of programming is very important for apps or websites to load screens.

***

## Under the Hood

### Language Type

* JavaScript is similar to Python in the sense that it is a dynamic scripting language <br />
A scripting language is a program that gets translated into machine-level code and executed <br />in a run-time environment by what is called an interpreter.


### Just In Time Compilation
* JavaScript is an interpreted language that uses **'Just in time compilation'**. 

> Just in time compilation combines the best from interpretation and compilation. <br />The program is not compiled all at once like some other the other languages like Java, it gets compiled as it executes.

### First-class functions
* It is also an object-oriented language with first-class functions.
* <ins>First class functions</ins>: Are functions that are treated like any other variable.<br /> Which means it can be passed as an argument to other functions and can be assigned to a variable as a value.


***

# References

### Syntax & Semantics

* [Variables](https://www.w3schools.com/js/js_variables.asp) <br />
* [Comments](https://www.w3schools.com/js/js_comments.asp) <br />
* [Functions](https://www.w3schools.com/js/js_functions.asp)

### Data Structures and Libraries

* [Data types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures) <br />
* [Data Structures](https://www.w3schools.com/js/js_arrays.asp)
* [Libraries](https://kinsta.com/blog/javascript-libraries/)

### Supported Paradigms

* [Paradigms](https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb)
* [Asynchronous programming](https://www.bmc.com/blogs/asynchronous-programming/)

### Under the Hood

* [Just in Time Compilation](https://www.freecodecamp.org/news/just-in-time-compilation-explained/)
[First Class Functions](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function)