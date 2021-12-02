## Insights

* Matlab is a language used by engineers and scientists all over the world. Its main applications involve machine learning,<br/> plotting data, image and video processing, and computational finance.

>### Pros
>1. Very applicable since its used a lot by engineers
>2. Its ability to display data visually 
>### Cons
>1. Super slow and uses a lot of memory
>2. You have to pay a lot of money to use it

## Syntax & Semantics

### Comments
* One line comments are denoted by `%`
> ```
> % this is a one line comment in Matlab
> ```
* Multi- line comments are denoted by an opening `%{` and a closing `%}`
> ```
> %{
>  this is a multi-line comment in Matlab
>  this is a multi-line comment in Matlab
> %}
> ```

### Scripts
>* Scripts are the simplest form of reusable code. Scripts consist of multiple sequential lines of commands and function calls.<br/> Script files are saved with the extension .m 
>* Script files can be run by typing the name of the file in the command line 
>```Matlab
> %in the file add.m
> x = 5;
> y = 10;
> answer = x + y;
>```

### Functions
>* In Matlab, functions are composed of the keyword "function", statements within the function, and then the keyword "end" to end the function.
>* Function declarations are located at the bottom of a file
>* Functions are called in the same fashion as most other programming languages. ([code](https://www.mathworks.com/help/matlab/matlab_prog/create-functions-in-files.html))
>```Matlab
>x = 3;
>y = 2;
>z = perm(x,y)
>
>function p = perm(n,r)
>    p = fact(n)/fact(n-r);
>end
>
>function f = fact(n)
>    f = prod(1:n);
>end
>```
### Conditionals & Looping
* In Matlab all loops and conditionals are enclosed by the keyword "end"
* Although both of these concepts are very similar to other programming languages there are some slight variations 

> 1. Conditionals <br/>
>* Matlab's conditionals are scoped by indentation and there are no semi-colons surrounding if or else if statements
>```Matlab 
>age = 21;
>if age >= 100
>    disp("Yikes")
>elseif age < 100 && age >= 30
>    disp("old");
>else
>    disp("perfect");
>end
>```

> 2. Looping <br/>
>* In Matlab loops are indexed starting with 1 instead of 0 like most other programming languages
>```Matlab
>loopValues = [1 5 8 10 34 56];
>for n = 1:6
>    disp(loopValues(n))
>end 

### Plotting
> * Matlab offers numerous ways to represent your data For example: Scatter, histogram, pie charts, bar graph and many more.
> * Matlab also contains functionality to manipulate and label the  graphs so that it can look exactly how you want it to. <br/><br/>
> Scatter plot
>
> ![](https://www.mathworks.com/help/examples/graphics/win64/VaryCircleColorExample_01.png)
>
> Histogram
>
>![](https://www.mathworks.com/help/examples/matlab/win64/ChangeNumberOfHistogramBinsExample_02.png)
>
> Bar graph
>
>![](https://www.mathworks.com/help/examples/graphics/win64/BarLabelsOnBarsExample_03.png)

## Data Structures and Libraries

### Data types
 * Numeric types
> 1. Integers
> * There are eight different integer classes in Matlab. To store a number as an integer you must use one of the eight conversion functions. <br/> Matlab will round to the nearest number but you can also specify this rounding with built in functions like ceiling and floor.
>
>| Class | Range of values | Conversion Function
>| :--: | :--: |  :--: |
>|Signed 8 bit int| -2^7 to 2^7-1 | int8 |
>|Signed 16-bit integer| -2^15 to 2^15-1 | int16 |
>|Signed 32-bit integer| -2^31 to 2^31-1 | int32 |
>|Signed 64-bit integer| -2^63 to 2^63-1 | int64 |
>|Unsigned 8-bit integer| 0 to 2^8-1 | uint8 |
>|Unsigned 16-bit integer| 0 to 2^16-1 | uint16 |
>|Unsigned 32-bit integer| 0 to 2^32-1 | uint32 |
>|Unsigned 64-bit integer| 0 to 2^64-1 | uint64 |

> 2. Floating point numbers
> * There are two types of floating point numbers in Matlab being `Double-Precision Floating Point`<br/>
> and `Single-Precision Floating Point`
>
>><ins>Double-Precision Floating Point</ins>: Any value stored as a double requires 64 bits
>
>><ins>Single-Precision Floating Point</ins>: Any value stored as a single requires 32 bits

* Strings
> Matlab has the ability to store text in either single quotes double quotes. <br/>
> Strings in Matlab have built in functionality that allows you to easily manipulate them.<br/>
> Here is an example of concatenation:
>```Matlab 
>str1 = ["bed", "room"]; %string array 
>fullName = join(str2); % = "bedroom"
>```

### Data Structures

* Arrays
> Matlab is made to operate on arrays and variations of arrays (2D,3D) etc. Arrays are defined with square brackets and semicolons for <br/>separating rows of the matrix. Pretty much any operator can be used on a matrix as a whole but special functions for matrices do exist. 
>```Matlab
>arr1 = [5 10 11 34 78 32 23 54 99]; %1X9 matrix
>arr2 = [5 10 11; 34 78 32; 23 54 99]; %3X3 matrix
>
>% Matlab has cool functionality where you can manipulate an array 
>% by adding, subtracting, multiplying a number to it
>
>newArr = arr1 + 10; 
>
>% [15 20 21 44 88 42 33 64 109]
>```

* Structures
>You can define a structure with the keyword struct or dot notation.<br/>
 Matlab offers different functionality to manipulate structures easily.<br/>
 Structs are great tools to use for implementing abstraction.
>```Matlab
>book.title = "The Master and Margarita"; %one definition of a structure
>book.author = "Mikhail Bulgakov"; 
>book.pages = 321; 
>title = getfield(book, title);
>
>book1 = struct(title, "Nausea", author, "Jean-Paul Sartre", pages, 321);
>book1.pages = 333; %now person has a new value for its age field 
>```

### Libraries

> You have the ability to install many different libraries but Matlab also supports import statements.<br/>
Import statements follow the same syntax as most other programming languages `import <package>` <br/>
Matlab also allows programmers to import libraries from other languages. <br/>
For example, you could import libraries from C and use their functionality

## Supported Paradigms
Matlab consists of the following paradigms: functional, imperative, and object oriented

> ### Functional 
> * Functional programming is a paradigm that bases itself on creating and applying functions.<br/> Matlab allows for functional programming by facilitating files that include functions and also anonymous functions.
> ```Matlab
>min_and_max = @(x) [min(x), max(x)];
>min_and_max([3 4 1 6 2])
>```

> ### Imperative
> * is a programming paradigm that uses statements that change a program's state. An imperative program <br/>
consists of sequential commands for the computer to perform.
> ```Matlab
>loopValues = [4 5 6];
>for n = 1:3
>    disp(loopValues(n))
>end 
>```

> ### Object oriented
> * Matlab allows you to define classes that are very similar to Java. Matlab also allows has functionality to have private, protected and public classes. A class in Matlab includes properties of the class and methods that act on the object. ([Code](https://www.mathworks.com/help/matlab/matlab_oop/create-a-simple-class.html))
>```Matlab
>classdef BasicClass
>   properties
>      Value {mustBeNumeric}
>   end
>   methods
>      function r = roundOff(obj)
>         r = round([obj.Value],2);
>      end
>      function r = multiplyBy(obj,n)
>         r = [obj.Value] * n;
>      end
>   end
>end
>```

## Under the Hood

### Interpretation
> * like Python, Matlab is an interpreted language. This means that Matlab code is not compiled into machine code.<br/>
 Interpretation in one step only but since it is not compiled it makes programs run a lot slower. Matlab is interpreted at run-time. 

### Memory
> * Matlab is very large and a Minimum of 4 GB RAM per MATLAB worker is recommended. If you don't have much space on your computer <br/> 
buckle up for a laggy experience. This is something that is not ideal for most users.
>
> * Memory requirements differ for MATLAB data types. When you assign an array to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. MATLAB also stores metadata about the array, like its class and dimensions in what's called a header.<br/>
When you add a new element to an array MATLAB expands the array in memory to keep it contiguous. this typically happens by finding a new block of memory that is big enough to hold the new array.

## References

### Syntax & Semantics
> * [Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)
> * [Scripts](https://www.mathworks.com/help/matlab/learn_matlab/scripts.html)
> * [Functions](https://www.mathworks.com/help/matlab/ref/function.html)
> * [Conditionals](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html)
> * [Looping](https://www.mathworks.com/help/matlab/ref/for.html)

### Data Structures and Libraries
> * [Data Types](https://www.mathworks.com/help/matlab/data-types.html)
> * [Data Structures](https://www.mathworks.com/help/matlab/structures.html)
> * [Libraries](https://www.mathworks.com/help/simulink/gui/libraries.html)

### Supported Paradigms
> * [Supported Paradigms](https://en.wikipedia.org/wiki/MATLAB)

### Under the Hood
> * [Interpretation](https://www.mathworks.com/matlabcentral/answers/358105-is-matlab-a-compiler)
> * [Memory](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)