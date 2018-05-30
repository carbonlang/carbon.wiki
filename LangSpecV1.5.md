h3. Globals (ok)

- Explicit global variables not allowed
- Use module variables / constants

```
module Global
    int counter
    const int PI = 3.14
```

h3. Basic datatypes (ok)

```
byte // 8 (uint8)
bool // 8 (uint8)
(u)int // (depends on processor 32/64)
(u)int(8|16|32|64)
float(32|64|128)

int var1, var2, ... = value
```

Notes :
- Base prefix for numbers - 16x, 10x, 8x, 2x
- Numbers can be split by _ character
- Numeric literals are of type int by default hence we need to use suffix U/L/UL/LL/ULL at time of comparison/shift operations

h3. Pointers (ok)

Address of - @
Pointer dereference - *

```
ptr a : int
ptr[num] a : int // array of pointers to int
ptr a : int[num] // pointer to an array of int where num is the size of the array of int
ptr[num1] a : int[num2] // array of pointers to array of int
ptr z // generic pointer
ptr f2 : (int) -> (int) = &f1 // function pointer
(*f2)() // call a function using function pointer
def f3(ptr a : int[num]) -> () // pass pointer to array of integers since cannot pass arrays by value
    (*a)[4] // access the array
def f4(ptr f : () -> ()) -> () // pass pointer to function since cannot pass functions by value
```

h3. Pointers and arrays (ok)

```
int[num] x => @ x = @ x[zero]
ptr p : int []
p = @ x => @ x[zero]
*p = *@ x => *@ x[zero] => x[zero]
*(p + 1) = *(@ x + 1) => *(@ x[zero] + 1) => *(@ x[one]) => x[one]
```

h3. New/Alloc/Calloc/Free (ok)

```
ptr c1 : int
c1 = new(int) // allocation by data type, zero out the memory
if c1 == nil
    // error handling
free(c1)

c2 = alloc(num) // allocate by size in bytes, returns generic pointer address
c3 = calloc(num) // allocate by size in bytes, returns generic pointer address
free(c2)
free(c3)

size(int)
```

h3. Functions (ok)

```
def f1(p1, p2) -> (r1, r2)
    ...

def f1(p1, p2)
    ...

def f1(p1, p2)
    ...
```

Function type = (p1, p2) -> (r1, r2)

Function pointer = ptr fn : (p1, p2) -> (r1, r2)

Pointer to array of function pointers = ptr fn : (p1, p2) -> (r1, r2) [num]

Array of function pointers = ptr[num] fn : (p1, p2) -> (r1, r2)

h3. Arguments (ok)

- Pass by value for all datatypes (default). Note arrays are not allowed as pass by values.
- Pass by reference using pointers

h3. Constants (ok)

```
const int x
const ptr x : int
const ptr x : const int
const ptr x : const int
```

h3. Composite datatypes - Array, Struct, Enum (ok)

```
int[num] arr // Arrays

type struct Person // When passed by value copy the values and access using "." and when pass as pointer use -> operator
    age int
    ...

type enum Weekdays : long
    SUNDAY = 1,
    MONDAY,
    ...

struct Weekdays iso_week = Weekdays.SUNDAY

iso_week = Weekdays.SUNDAY

int x = (int)Weekdays.SUNDAY // explicit convert to int or respective type

switch iso_week
    case weekdays.SUNDAY : ... // all cases MUST be listed
```

h3. Structures and pointers (TODO)

```
(*p).name
p1~>name 
p1-->name
p.name
```

h3. Generic pointer (ok)

```
ptr z : generic // It can point to any address, no need of type cast.
```

h3. Custom datatype (ok)

Defines a totally new type.

```
type large_int = int64 // integer type
type int_arr = ptr : int[size] // integer array type
type func_sq = (p1, p2) -> (r1, r2) // function type
```

h3. Assignments (ok)

```
x = 5
x, y = f()
x, y = 3, 4
_ = f() // blank, ignore
```

h3. If statements (ok)

```
if __
    ...

if __
    ...
else if __
    ...
else
    ...
```

h3. Ternary operator (ok)

If condition is true, first expression is evaluated and becomes the result, if false the second expression is evaluated and becomes the result. Only one of two expressions is ever evaluated.

[variable] = [condition] ? [if true] : [if false]

h3. Switch statements (ok)

```
switch __
    case 1, 2, 3 :
    case i < 10 :
    default :

switch // true
    ...
```

h3. For loop (ok)

```
for
    ...

for a < b
    ...

for i = 0; i < 10; i++
    ...

foreach [index], [value] in [collection] // collection = array, range
    ...
```

h3. While and Do - While Loops (ok)

```
while [condition]
    ...

do
    ...
while [condition]
```

h3. Return (ok)

```
return // no return or named parameter for result
return x, y
```

h3. Other statements (ok)

```
break [label]
continue [label]
goto [label]
continue // for fall through in switch statements
```

h3. Defer (ok)

```
defer
    ...
```

h3. Error handling

No exceptions

h3. Label (ok)

```
label1: statements...
```

h3. Operators (ok)

Arithmetic operators : <notextile>+</notextile>, <notextile>-</notextile>, *, /, %
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT)
Shift operators : << , >>
String concatenation : a <notextile>+</notextile> b, a <notextile>+=</notextile> b
Comparison operators : ==, !=, <, >, <=, >=
Logical operators : && (AND), || (OR), ^ (NOT)
Increament / Decrement : i++, i--
Type conversion : (new-type)x

h3. Built-in functions / operators (ok)

len()
size()
new(), alloc(), calloc(), free()

h3. Modules (ok)

modules can have module level variables / constants.

```
module m1 : // anything after it till the end of the file part of the module

module m2
    ...

module m3 // nested module
    module c3
        ...

module linux.fs.ext4 // nested module
    ...

use m2 = m1.x1.c1 // rename a module, scope rules apply

require 'f1' // include from $LOAD_PATH
require "./f2" // include from current path
require './f3.crb' // include a source file from current path
```

Notes :
- module name independent of file name
- when compiling specify output file name as -o parameter
- require is a executable statement, hence it can be used anywhere
- scope rules apply
- access module using the "." operator

h3. Strings (ok)

- immutable
- internally stored as struct { length, data pointer }
- actual string stored in array of bytes, it is independent of the format (ASCII, utf-8, utf-16, utf-32, etc)
- all strings are utf-8 encoded
- foreach loop -> each char (utf-8)
- for loop -> each byte
- size = ???

```
string str1

'...' = %q{...} // raw string
"..." = %Q{...}

"... #{var1} ..." // variable substitution

"..." + "..." // contact string

print("hello world") - normal print
printn("hello world") - print with new line added automatically at the end of line
printf("hello world from %s", name) - print with support for formatted output

string heredoc1 = ~ <<--  // ~ = remove extra space from start of line & [--] optional marker
    data starts from here
    optional marker can be any character(s)
    start-marker if it contains { or [ like characters then it will automatically substitute the } or ] as end-marker
    data ends here
    -->> // extra spaces are removed from the start of heredoc-end line
```

h3. Assembly (ok)

```
asm
    mov %r1, 100
```

register prefix with %

h3. Assert (ok)

```
assert()
static_assert()
```

h3. Comments (ok)

```
// single line comment
/* multi line comment */
```

h3. Data and function attributes (ok)

```
[attribute(param1, param2 = value2, ...)]
```

h3. Zero values (ok)

- 0 for numeric types
- false for the boolean type
- "" (the empty string) for strings

h3. Access modifiers (ok)

- public (default, anyone can access)
- private (access only within the same module)
- protected (access only within the same module or sub-modules)
- function / modules variables / structure definition

```
public def...
public int ...
public struct ...
```

h3. Miscellaneous (ok)

- static keyword - variable that saves its state even after function exits.
- const restrict - if an underlying hardware mechanism updates the value every second, but the variable is not writable in the (possibly embedded) hardware.
- blank identifier - "_"
- Type qualifiers - const, volatile, restrict, atomic
- Storage class - register, static

h3. Pre-processor (todo)

#define - Substitutes a preprocessor macro.
#undef - Undefines a preprocessor macro.
#ifdef - Returns true if this macro is defined.
#ifndef - Returns true if this macro is not defined.
#if - Tests if a compile time condition is true.
#else - The alternative for #if.
#elseif - #else and #if in one statement.
#end - Ends preprocessor conditional.
#error - Prints error message on stderr.
#pragma - Issues special commands to the compiler, using a standardized method.

Stringize (#) Operator - converts a macro parameter into a string constant surrounded by quotes.
#define message_for(a, b) printf(#a " and " #b " : are friends!\n") => Someone and None : are friends!

Token Pasting (##) Operator - It permits two separate tokens in the macro definition to be joined into a single token.
#define sayhello(n) printf ("times " #n " = %d", greet##n) -> printf ("times 50 = %d", greet50);

__ LINE __, __ FILE __, __ DATE __, __ TIME __

h3. TODO

- Error handling
- Variable arguments
- Null operator
- Segmentation fault / Panic
- Type methods
- Function / operator overloading
- Struct methods
- Extension
- Generic
- Protocol
- Interface
- Nullable types
- Modules / Import
- Data and function attributes
- Preprocessor
- Templates
- type methods + method chaining
- swift try? try!
- function as first class object

h3. Operator / Function overloading

```
def op+(int a, int b) -> (....)       // both parameters by value
def op-(int a, ptr b : int) -> (....) // second parameter by reference
```

List of op that can be overloaded ???

h3. Struct methods

First parameter is the struct variable of the same type either by value or reference.

```
struct Person
    def (struct Person p) : go(....) -> (....)       // Pass the struct variable by value
    def (ptr p : struct Person) : go(....) -> (....) // Pass the struct variable by reference
```

h3. Type methods

```
def (int x) : go(....) -> (....)
def (ptr x : int) : go(....) -> (....)
```
