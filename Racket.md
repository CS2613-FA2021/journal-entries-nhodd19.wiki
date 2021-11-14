## Syntax & Semantics

### Variables
* To do anything in Racket you have to define a function for what you want to do. Unlike most other programming languages<br />  you have to define a function to define a variable.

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

### Primitive data types
*
### Data Structures
*
### Libraries
*

## Supported Paradigms
* 
* 
* 
## Under the Hood
* 
* 
* 
## References