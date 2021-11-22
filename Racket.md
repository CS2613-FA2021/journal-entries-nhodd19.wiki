## Insights

Racket is a somewhat obscure general purpose programming language. Compared to other programming languages like Python or Java, Racket has a very small following and is not widely used. One thing I noticed about Racket is the structuring or formatting of functions. In Java and Python programs are structured quite well making them easy to read. But with Racket it seems like there's no objective way for formatting your code which I found kind of hard to get used to.

```java
//Java code

class Dog {
  constructor(name, weight, numDays) {
     this._name = name;
      this._weight = weight;
      this._numDays = numDays;
    }
    get name(){
        return this._name;
    }
    get weight(){
        return this._weight;
    }
    get numDays(){
        return this._numDays;
    }
  }
```

```racket
;Racket code

#lang racket
(define (my-map f lst)
  (cond
   [(empty? lst) empty]
   [else (cons (f (first lst))
               (my-map f (rest lst)))]))

```
>### Pros
>1. Interesting to learn since its so vastly different to most popular languages
>2. You'll be smarter having learned it
>### Cons
>1. Subjective code formatting making the code difficult to read
>2. Basically no resources for the language other than the official documentation

## Syntax & Semantics

### Variables
* To do anything in Racket you have to define a function for what you want to do. <br />Unlike most other programming languages you have to define a function to define a variable.

> ```racket
> (define variableName (10))
> ```
### Comments
* One line comments are denoted by `;`
> ```
> ; this is a one line comment in Racket
> ```
* Multi- line comments are denoted by an opening `#|` and a closing `|#`
> ```
> #|
>  this is a multi-line comment in Racket
>  this is a multi-line comment in Racket
> #|
> ```

### Functions
>* Functions in Racket are not written like most other programming languages.<br /> 
>the basic syntax for functions can be defined in two different ways.
>```racket
> 1. 
>
>(define hello-world (      ; the define keyword creates a function and the method signature follows "hello-world"
>     lambda ()              ; then a lambda function which has the body of the function is called within it 
>        "Hello World"
>    )
>  )
>(hello-world)              ; this calls the function and prints "Hello World"
>
>```
>```racket
> 2. 
>
>(define (hello-world2) "Hello World") ; this is somewhat of a shorthand function that doesn't use lambda
>
>(hello-world2)                        ; this calls the function and prints "Hello World"
>
>```
### Mathematical operations
>* All mathematical operations are done in form (operator num1 num2) <br />
>Racket has built in functions for more complex operators like expt, remainder, and quotient.
>```racket
>(+ 5 5) = 10
>
>(- 10 2) = 8
>
>(* 2 2) = 4
>
>(/ 4 2) = 4
>
>(expt 2 4) = 16 ; the first number is the base and the second number is the exponent
>
>(remainder 7 3) = 1
>
>(quotient 7 3) = 2
>
>(+ (* 1 2) 3) ; nested operations - will return (1*2) + 3 = 5
>
>(+ (/ 4 2) 10) ; nested operations - will return (4/2) + 10 = 12
>``` 

## Data Structures and Libraries

### Data types
* String: Racket's String type is used to represent textual data. Each element in the String 
occupies a position in the String.<br/> Like C they are represented by arrays of chars. The length of a String is the number of elements in it.<br/>
>can be only be denoted by quotations
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"hello my name is Nick"`

* Boolean: Racket represents its boolean values with the syntax &nbsp;` #t `&nbsp; and &nbsp;` #f `&nbsp; <br/>
Rackets functionality also supports logical operators like &nbsp;`and`&nbsp; `or`&nbsp; `not`.&nbsp; And they are laid out the same way that mathematical expressions are.

>```racket
>(and #t #f)
>(or #t #f)
>(not #f)
>```

* Number: Unlike most other programming languages, there is no specific primitive 
data type for different types of numbers like, integer, double, float etc.<br/>
 Thus, when you write a number you don't have to specify its type like in java

>```java
>// Java
> int age = 10;
>```
>```racket
>; Racket
> (define (age) 10)
>```
### Data Structures
* Pair: A pair joins two values and holds them. To construct pairs you need to use `cons` <br/>
there are also useful keywords to extract the first or last element in the pair. <br/>Being `car` which accesses the first element and `cdr` which accesses the last.

>```racket
>(cons 1 2)
>(car (cons 1 2)) ; returns 1
>(cdr (cons 1 2)) ; returns 2
>```
* List: Lists are the arrays of Java. They have to contain the same type. Racket supports a lot of <br/>
functions for list manipulation: first, append, reverse, map and many more.
>```racket
>(define list1 '(1 2 3))
>(first list1) ; would return the first element of the list so 1
>(append (list 1 2) (list 3 4)); takes two lists and appends the second list to the first
>```
>

* Struct: A struct in Racket is composed of a number of fields. they are created with constructors<br/> and its values are accessed and changed with respective accessor and mutator methods.
### Libraries
* Racket has numerous libraries to help satisfy programming needs. All libraries are imported at the top<br/> of the file and look similar to other programming languages imports `#lang <package name>`

> #lang racket: This library is the core foundation of programming in racket and must be included in all files. <br/> <br/>
> #lang racket/draw: This library provides basic drawing tools. <br/> <br/>
> #lang slideshow: is a library for creating presentation slides. <br/> <br/>
> #lang racket/gui: is composed of two parts <br/>
> 1. windowing toolbox: Allows you to implement buttons, text boxes, windows, menus etc.<br/>
> 2. editor toolbox: helps with traditional text editors and editors that mix text and graphics.

## Supported Paradigms
Racket consists of the following paradigms: functional, imperative, logic, meta, and modular 
> ### Functional 
> functional programming is a paradigm that bases itself on creating and applying functions <br/>
> Functions in Racket can be created and applied in a variety of ways.
>```racket
> (define (function) (+ 5 4))
>```
> ### Logic
> Logic programming is largely how it sounds. It is heavily based on formal logic. <br/>
> This typically means you might have to be more methodical in your approach to writing programs. <br/>
> I found this to be very true of Racket. You need to allot more time in trying to figure out <br/>how you're going to approach the problem >rather than just trying to program. 
>
> ### Meta
> Meta programming involves being able to treat programs as data. This means that<br/> a program can manipulate, read, or analyze other programs.
>
> ### Modular
> Modular programming consists of separating functionality into modules with all <br/>of the functionality needed for the module contained within the module. ([Code](https://docs.racket-lang.org/reference/module.html))
>>```racket
>> (module duck racket/base
>>    (provide num-eggs quack)
>>    (define num-eggs 2)
>>    (define (quack n)
>>      (unless (zero? n)
>>       (printf "quack\n")
>>        (quack (sub1 n)))))
>>```

## Under the Hood

### Compilation
> Racket comes with its own IDE, called Dr Racket. It allows users to write, compile, and run their code all in one application. Racket code gets compiled in two stages. First, the Racket BC runtime system, compiles the code from source code to bytecode format, and then the Just-in-time compiler converts the bytecode into machine code. The JIT compiler, like with Python and JavaScript, only compiles the code at runtime.


 ### Family
> Racket is a descendent of Lisp. Therefore, the core ideas behind Racket and Lisp are the same. Both Racket and Lisp share the characteristic of having prefix notation for mathematical expressions, in which the operations come before the arguments. They also both heavily support functional programming features.


 ### Memory
> Unlike C where you have to allocate and free memory yourself, Racket uses the malloc function and other allocation functions to manage memory on its own. These functions are provided by a garbage collector, which is a type of automatic memory management that looks for memory that was allocated but is no longer being referenced, and reclaims that memory.


## References
### Syntax & Semantics

* [Variables](https://docs.racket-lang.org/guide/syntax-overview.html) <br />
* [Comments](https://sodocumentation.net/racket/topic/3147/comments) <br />
* [Functions](https://docs.racket-lang.org/guide/syntax-overview.html)
### Data Structures and Libraries

* [Data types](https://docs.racket-lang.org/guide/datatypes.html) <br />
* [Data Structures](https://docs.racket-lang.org/reference/pairs.html)
* [Libraries](https://kinsta.com/blog/javascript-libraries/)

### Supported Paradigms

* [Functional](https://en.wikipedia.org/wiki/Functional_programming)
* [Logic](https://en.wikipedia.org/wiki/Logic_programming)
* [Meta](https://en.wikipedia.org/wiki/Metaprogramming)
* [Modular](https://en.wikipedia.org/wiki/Modular_programming)

### Under the Hood

* [Compilation](https://en.wikipedia.org/wiki/Racket_(programming_language))
* [Family](https://en.wikipedia.org/wiki/Racket_(programming_language))
* [Memory](https://en.wikipedia.org/wiki/Racket_(programming_language))
