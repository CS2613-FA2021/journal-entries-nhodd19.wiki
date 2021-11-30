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

### Data Structures

### Libraries


## Supported Paradigms
Matlab consists of the following paradigms: multi-paradigm, functional, imperative, and procedural

## Under the Hood

## References

### Syntax & Semantics


### Data Structures and Libraries


### Supported Paradigms


### Under the Hood