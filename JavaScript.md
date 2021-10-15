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

```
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

```
 let a = 4;
let b = 2;
() => a + b + 100;
```

## Supported Paradigms
* 
* 
* 
## Data Structures and Libraries
* 
* 
* 
## Under the Hood
* 
* 
* 