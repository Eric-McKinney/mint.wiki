# Overview

There are a few ways to use mint:

- Using mint without any arguments opens the mint repl where you can type out commands one at a time and see outputs as you go
    - (i.e. `mint`)
- Supplying mint with arguments will concatenate those arguments and evaluate them as one expression, printing the output
    - (e.g. `mint 3 + 4^2`)
- Using mint with input redirection will evaluate the file line by line, only printing the result of the last non-empty line
    - (e.g. `mint < input_file`)

# Features

Each of the following features are explained with examples using the repl where inputs are preceded by the prompt, `mint|> `, and outputs (if there are any) are on the line immediately after without the prompt.

## Arithmetic

Arithmetic in mint works just as you would expect it to.

You can add numbers using `+`.

```
mint|> 2 + 4
6
```

As many as you'd like, in fact.

```
mint|> 2 + 3 + 5 + 200
210
```

Similarly, subtract numbers with `-`, multiply with `*`, and divide with `/`.

```
mint|> 100 - 23 - 3 - 7
67
mint|> 23 * 4 * 2
184
mint|> 144 / 12
12
```

There are negative numbers.

```
mint|> 4 + -3
1
mint|> 3 - 7
-4
```

Note that negative numbers have the `-` next to the number without a space and subtraction does not. \
The below expressions are invalid for this reason.

```
mint|> 3 -7
mint|> 2-1
```

Other than the previous distinction, operators can be surrounded with an arbitrary amount of space (including none). \
All of the below expression are valid.

```
mint|> (1+24)/5*3
15
mint|> 24              *          23       /           12      -            24
22
mint|> 44*4          /4
44
```

There are also decimals which are rounded to 6 digits past the decimal point. 

```
mint|> 4.4 - 1.2
3.200000
mint|> 10 / 3
3.333333
```

Chain as many as you'd like in combination and mint will follow proper order of operations.

```
mint|> 34 - 22 / 2 * 6 + 3
-29
```

You can include parenthesis as well.

```
mint|> (34 - 22) / 2 * (6 + 3)
54
```

Exponents are also supported with the `^` operator.

```
mint|> 2^3
8
```

Exponents also work with non-integer values.

```
mint|> 64^0.5
8.000000
mint|> 125^(1/3)
5.000000
```

Larger expressions are fine too, but parenthesis are required.

```
mint|> (1 + 2 + 3)^(20 - 10 - 3^2)
6
```

## Variables

Variables are used to store the result of evaluating an expression. \
This can be just a number.

```
mint|> radius = 4
radius: 4
```

Or it can be the result of a larger calculation.

```
mint|> mean = (1 + 4 + 5 + 1 + 4 + 6) / 6
mean: 3.500000
```

Once a variable is assigned a value, it keeps its value until it is overwritten (by being assigned another value) or the file/shell ends.

```
mint|> x = 3
x: 3
mint|> x = 43
x: 43
```

Variables can be used in any expression.

```
mint|> x = 5
x: 5
mint|> x * x + 1
26
```

This includes the variable by itself in case you want to check the value.

```
mint|> y = 1
y: 1
mint|> y
1
```

It also includes variable assignments.

```
mint|> length = 3
length: 3
mint|> width = 5 * length
width: 15
mint|> area = length * width
area: 45
```

It even includes a variable's own reassignment.

```
mint|> value = 2.4
value: 2.400000
mint|> value = value * 2
value: 4.800000
```

## Functions

Functions can be used to define calculations in terms of one or more variables, so they can be reused later. \
Define a function with the `fn` keyword followed by the function name, parameters in parentheses in a comma separated list, and the function body.

```
mint|> fn area(length, width) = length * width
area(length, width) = length * width
```

Apply a function by using it's name followed by its arguments in parentheses.

```
mint|> area(3, 6)
18
```
Similar to variables, put just the function name to see its value.

```
mint|> fn f(x) = x + 1
f(x) = x + 1
mint|> f
f(x) = x + 1
```

It's worth noting that parameters are scoped to the function body of the function they belong to.

```
mint|> x = 5
x: 5
mint|> fn f(x) = x + 4
f(x) = x + 4
mint|> x
5
mint|> f(9)
13
```

It's also worth noting that any variables defined outside of a function will always reference their most recent definition.

```
mint|> x = 5
x: 5
mint|> fn f(y) = x * y + 1
f(y) = x * y + 1
mint|> f(2)
11
mint|> x = 3
x: 3
mint|> f(2)
7
```

Same goes for functions.

```
mint|> fn f(y) = y + 1
f(y) = y + 1
mint|> g(z) = f(z) + 2*z
g(z) = f(z) + 2 * z
mint|> g(2)
7
mint|> fn f(y) = y
f(y) = y
mint|> g(2)
6
```

Higher order functions (functions that take other functions as arguments) are not currently supported. \
However, function composition is supported.

```
mint|> fn f(x) = 3*x
f(x) = 3 * x
mint|> fn g(y) = y * (y - 1)
g(y) = y * (y - 1)
mint|> f(g(4))
36
mint|> fn h(z) = f(g(z))
h(z) = 3 * z * (z - 1)
```
Functions can be redefined/overwritten the same way they were initially defined.

```
mint|> fn f(x) = x^2 + 2
f(x) = x^2 + 2
mint|> f(5)
27
mint|> fn f(x) = (x - 3)^3
f(x) = (x - 3)^3
mint|> f(4)
1
```

Functions are not allowed to be recursive either by calling themselves or by calling functions that then call themselves (mutually recursive).

```
mint|> fn f(x) = x + 3
f(x) = x + 3
mint|> fn f(x) = f(x)
mint: error: (E7009) function is infinitely recursive
mint|> f(2)
5
mint|> fn g(y) = f(y)
g(y) = f(y)
mint|> g(2)
5
mint|> fn f(x) = g(x)
mint: error: (E7009) function is infinitely recursive
mint|> f(2)
5
```

## Comments

Comments can be put at the end of any line or on a line by themselves using `#`.
Anything put after the `#` will be ignored.

```
mint|> # this is a comment
mint|> 3 * 4  # this is also a comment
12
```
