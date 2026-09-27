# Overview

Errors handled by mint should print an error message along the lines of `mint: error: (E1234) something bad happened` where `E1234` is the error code. Find these kind of errors below by their code for information on what went wrong and how to fix it. For easier navigation, use the table of contents on the right.

If your error message does not follow this format, then congratulations you've found a bug! Please report it as described by the [reporting bugs](Reporting-bugs) wiki page.

As an aside, if the error code is divisible by 5, then in all likelihood the error is a result of a bug in the code and it should be reported. However, it's possible that this convention may not be followed as strictly in the future, so be sure to check the entry for the code to be sure.

# Error codes

## E0001

> `mint: error: (E0001) int # does not fall within storable range of -9223372036854775808 to 9223372036854775807` \
> `try declaring it as a float instead (i.e. #.0)`

### Notes

The `#` in the error above is just a placeholder. In the actual error message, the integer in question will be shown.

### Cause

The error explains pretty much everything, but to elaborate further, due to technical limitations the storable range of integers is as seen in the error. If a variable assignment for an integer falls outside of those bounds then there is no way to store it given the way mint is programmed. This holds true for the results of calculations as well, but if an overflow or underflow occurs a different error will take place.

### Solution

The reason that changing the number to a float/decimal fixes this issue (sometimes) is due to another technical detail. Floating point numbers are stored differently and have bounds of their own to worry about. This begs the question "Why not store everything as floats if the storable range is larger?" and the answer is because the math gets less precise. This is a quirk of how floating point numbers are represented by computers.

## E0002

> `mint: error: (E0002) invalid token starting with "..." at index ...`

### Notes

The `...` above are placeholders which will have real values in the error message which will help you identify the invalid token. The index starts at 0 with the first character in the input and increases by one for each character (including spaces and tabs).

### Cause

When processing an input, the first step is to check that everything fits into "tokens" which basically is a means to enforce proper variable/function names and recognize keywords. For this error to occur, something in the input is not following the expected format whether it's a single character or an improperly formatted variable name.

### Solution

Ensure that your input is following the proper format for variable/function names (aka an ID) and numbers. The correct format for IDs is any letter followed by any number of letters, numbers, or underscores. Additionally, ensure that no illegal characters appear (these should be made obvious by the error message).

## E0003

> `mint: error: (E0003) name too long`

### Cause

A variable or function was given a name longer than the maximum allowed length. As of writing that is 50 characters.

### Solution

Use a shorter name.

## E0005

> `mint: error: (E0005) input is NULL`

### Notes

This error should not occur under normal circumstances. It should not be possible to cause this error with a malformed input.

### Cause

If after reading the input, somehow the input string is NULL and it goes unnoticed, this error occurs.

### Solution

If you get this error, then please submit a bug report as described [here](Reporting-bugs).

## E1001

> `mint: error: (E1001) expected ... from remaining input "...", but got "..." instead`

### Notes

The `...` above are placeholders which will be replaced with the parts of the input which doesn't follow the expected format.

### Cause

When checking an input's format from left to right, depending on the expression certain assumptions about the remaining input are made. Assumptions like if there is an open parenthesis then there should be a closing parenthesis at some point and some expression or parameter should be between them. If something appears which goes against this assumption then this error occurs.

### Solution

To resolve this error, try editing the part of the input as indicated by the error message as long as the resulting expression does what you originally wanted. Otherwise, consult the wiki page for [how to use mint](Using-mint) to see how you might go about doing what you want to do.

If you believe your input should not be causing this error, then please submit a bug report as described [here](Reporting-bugs).

## E1002

> `mint: error: (E1002) parsing ended early with remaining tokens: "..."`

### Notes

The `...` in the error message above is a placeholder which will be replaced with the input starting at where the error occurred.

### Cause

Parsing ends when a fully formed expression is found starting from the left. If any input remains after that, then this error occurs. Generally speaking, this could mean that an operator is missing or that a space was put in accidentally.

### Solution

To resolve this error, try editing the part of your input that comes right before the part shown in the error message. Try to connect the expression shown in the error to the expression which comes before it perhaps by using an operator or by removing the space.

If you believe your input should not be causing this error, then please submit a bug report as described [here](Reporting-bugs).

## E1003

> `mint: error: (E1003) malformed parameter "..."`

### Notes

The `...` in the error message above is a placeholder which will be replaced with the malformed parameter.

### Cause

Function definitions are expected to have at least one parameter. Multiple parameters should be given as a comma separated list. At the first sight of this format not being adhered to (within the part of the function definition for listing parameters), this error occurs and the part of the input where things went awry should be within the error message.

### Solution

Ensure that your function definition has at least one parameter and that all parameters are separated by a comma.

## E1004

> `mint: error: (E1004) incomplete expression`

### Cause

This error is caused when an operator (+,-,=, etc.) which requires two operands was only given the first operand.


examples:
> `4 +` \
> `x =` \
> `fn f(x) =`

### Solution

Provide a second operand to finish the expression.

# I don't see my error here, what gives?

If your error doesn't have a code like `E1234`, then you've found a bug. Please report it as described [here](Reporting-bugs).

If your error does have a code like the ones discussed here, but there doesn't seem to be a section for it, then I probably just forgot to document it or haven't gotten around to it yet. Please submit a documentation request as described [here](Requesting-documentation).