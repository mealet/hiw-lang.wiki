# Introduction

**Hiw-lang** is a dynamic typical language, which means you have dynamic types on variables, functions, arguments, and etc.
<br/><br/>

# Variables

Variables in memory contains in the next case: `stringified_name -> Value<STR, INT, BOOL, ARRAY>`<br/>
All variables here are globals, there is no scopes or any other limitations. Once you declarated variable - it will be in memory until program's end.


Variable Declaration:
```cpp
varname = value
```

# Data Types

In language there are only 4 data-types:
1. Integer (INT)
2. String (STR)
3. Boolean (BOOL)
4. Array (ARRAY)

Example of declarating variables with these **types**:
```cpp
a = 1; // INT
b = "hey"; // STR
c = true; // BOOL
d = [1,2,3,4] // ARRAY
```

**Arrays** in _hiw_ is dynamic, so you can use any type in enumerations:
```cpp
array = [1, "str", true, variable];
```

# Operations
The current list of possible operations in the language:
* Plus "+"
* Minus "-"
* Multiply "*"
* Divide "/"

You can use operations on values, variables, or function's result:
```cpp
a = 1 + 1;
b = a + 1;
c = "Hello, " + "World!";
```

# Concatenation
You concatenate types right in expression, function, enumeration, or variable declaration:
```cpp
// In variable
a = 1 + " - is a number!";
print(a); // "1 - is a number!"

// In function
print("Hello, " + "World!");

// In array
a = [1, "exam" + "ple", 2, 3];
```

#### List of avaible operations between types:
* *INT* + *STR*
* *BOOL* + *STR*
* *ARRAY* + *STR*
* *STR* * *INT*
* *ARRAY* * *INT*
* *STR* / *INT*

# Conditions
For checking values, variables, result, and etc. you can use conditions with if/else constructions.

#### If construction usage:
```cpp
if condition {
    // code
};
```
#### If/Else constructions usage:
```cpp
if condition {
    // code
} else {
    // code
};
```

You can also use expression, booleans and functions right in condition. **Example:**
```cpp
// simple
a = 0;
if a < 5 {
    print("less");
} else {
    print("bigger");
};

// with expression
b = 2;
if b + 2 == 4 {
    print("equals 4");
};
```

Or test strings/arrays:
```cpp
// Strings
a = "abc" // length is 3
b = "abcd" // length is 4

if a < b {
    print("yes");
else {
    print("no");
}; // Will print "yes", because 'a' length is bigger

// Arrays
a = [1,2,3]; // length is 3
b = [1,2]; // length is 2

if a > b {
    print("bigger");
}; // Will print "bigger", because 'a' array's length is bigger

// boolean
a = true;
if a {
    print("is true");
}; // Will print "is true" because a equals boolean true
```

# Iterators
List of avaible iterators in *hiw-lang*:
* WHILE
* FOR

## While
**Usage:**
```cpp
while condition {
    // code
};
```

**Example:**
```cpp
// Simple
a = 0;
while a < 5 {
    a = a + 1;
    print(a);
};

// You can use anything in conditions (variables, functions, boolean, etc.)
```

## For
**Usage:**
```cpp
for varname in <ARRAY, STRING, NUMBER, VARIABLE> {
    // code
};
```

**Example:**
```cpp
// Using number
for i in 5 {
    print(i);
};
// Output:
// 0
// 1
// 2
// 3
// 4

// Using array
for i in [1,5,3] {
    print(i);
};
// Output:
// 1,
// 5,
// 3

// Using string
for i in "hey" {
    print(i);
};
// Output:
// h
// e
// y

// Using variable
a = [1,2,3];
for i in a {
    print(a);
};
// Output:
// 1
// 2
// 3
```

# Slices
#### Slices - is a tool, which helps you to get elements from arrays & strings
Slice usage:
```cpp
array[index];
```

**Example:**
```cpp
arr = [1,2,3];
first = arr[0]; // 0 is first, because indexing in programming languages starts from 0

print(first); // Will print "1"
```

# Modules
#### Modules - files with `.hiw` extension which contains functions and program to compile.
##### Compiler modules is modules in executable path of hiw-compiler. You can open and edit it if you want.
##### User modules is manually written `.hiw` files which can be in any dir.

### `using` keyword
**using** keyword imports modules by name. First priority takes _compiler modules_.
_Usage:_
```cpp
using "path/to/file.hiw";
```
_Example_:
```cpp
// Importing std module or any others compiler modules
using "std.hiw"

// Importing module at the same path where you running program
using "example.hiw";

// Importing file in another directory
using "path/to/file.hiw";
```

# Functions
## Built-in functions
#### Built-in functions - is functions you can use just when you installed the language. It calls by typing function name, and arguments between parenthesises "()"

For **std** functions you have to import this module:
```cpp
using "std.hiw";
```

List of built-in functions:
* `print(args)` -- prints variable, or value to the console
* `input()` -- takes input from user and returns it as a string
<br/>**std:**
* `range(start, end)` -- returns array of number from _start_ to _end_
* `type(variable` **or** `variable.type()` -- returns string with type of variable
* `to_int(<STR>)` **or** `<STR>.to_int` -- takes string as input and returns numbers as integer type
* `to_str(<ARRAY, INT, BOOL>)` **or** `<ARRAY, INT, BOOL>.to_str()` -- takes variable's value and returns it as string

Example:
```cpp
// Print
a = "test";
print(a);

// Input
a = input();
print(a);
```

## Functions from code
### Declarating functions
To create function you need just use `define` macro. **Usage:**
```cpp
define functionName(argument1, argument2) {
    // code
    // You can also return value here
    return VALUE
};
```

**Example:**
```cpp
define foo(x) {
    return x + 1;
};
```

### Calling functions
Calling declarated functions is just like calling built-in functions. Use function name, and arguments in brackets.
#### Usage:
```cpp
function(argument1, argument2);
```

#### Example:
```cpp
// Simple
a = 0;
b = foo(a);
print(b); // Prints "1"

// In another function
a = 0;
print(foo(a));
```

# Manually Writing Byte Code
#### To manually write byte code to the program just use `op!()` macro.
**Usage:**
```cpp
op!(OPERATION1, OPERATION2, OPERATION3);
// You can check operations list and their's code in file `vm.rs`
```

**Example:**
```cpp
op!(PUSH, Hello World, PRINT); // Will print "Hello World"
```

**TIP:** You can use `op!()` macro to create more customed functions.

_02.07.2024 23:51_