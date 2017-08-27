h3. Globals

Prefix to access global variables - $
global datatype $varname

h3. Basic datatypes

char - 8 (uint8)
bool - 8 (uint8)
(u)int - (depends on processor 32/64)
(u)int(8|16|32|64)
float(32|64|128)

[datatype] [variable1], [variable2], ... = value

Base prefix for numbers - 16#, 8#, 10# (default), 2#
Numbers can be split by _ character
Numeric literals are of type int by default hence we need to use suffix U/L/UL/LL/ULL at time of comparison/shift operations

h3. Pointers

Address of - @
Pointer dereference - *

int ptr a;
int ptr a[num];
(int ptr) a[num];

h3. Pointers and arrays

int x[num] => @ x = @ x[zero]
int ptr p[]
p = @ x => @ x[zero]
*p = *@ x => *@ x[zero] => x[zero]
*(p + 1) = *(@ x + 1) => *(@ x[zero] + 1) => *(@ x[one]) => x[one]

h3. New and Delete operators

int x[] = new int[num] {
    // on error
}

def int $x[] // global declaration

$x = new int[num] ? {
    // on error
}

delete($x)

$x can be used later

Useful for allocating memory on heap and using a normal variable name rather than pointer

h3. Functions

func f1(p1, p2) -> (r1, r2) {
}

func f1(p1, p2) { // void return
}

func f1(p1, p2) _noreturn { // function does not return [1]
}

Function type = (p1, p2) -> (r1, r2)

Function pointer = (p1, p2) -> (r1, r2) ptr z;

Pointer to array of function pointers = (p1, p2) -> (r1, r2) ptr z[];

Array of function pointers = ((p1, p2) -> (r1, r2) ptr) z[];

h3. Arguments

- Pass by value for all datatypes (default). Note arrays are not allowed as pass by values.
- Pass by reference using pointers
- Pass as alias using reference variables (ref)

h3. Reference variables

int a = 100;
double(ref a);
func double(ref int z) {
    z = 10;
}
int z[size];
double(z);
func double(ref int b[]) {
}

- z and a have same value in symbol table. value type.
- z cannot be dereferenced. *a is not allowed.
- address of operator is permitted. @z = @a.
- can create reference types of pointer variables.

h3. Constants

const
const_ptr

const int x;
const int ptr x;
int const_ptr x;
const int const_ptr x;

h3. Composite datatypes

array = []

if a[num] ? {
    // error
}

struct // on pass by value copy the values and access using . & -> operators

string = " "

enum weekdays { SUNDAY = 1, MONDAY, .... };

enum weekdays { SUNDAY = 1, MONDAY, .... } iso_week = weekdays.SUNDAY @long; // enum attribute [1]

enum weekdays iso_week = weekdays.MONDAY;

iso_week = weekdays.SUNDAY;

int x = (int)weekdays.SUNDAY; // explicit convert to int or respective type

switch iso_week {
    case weekdays.SUNDAY : ... // all cases MUST be listed
}

h3. Generic (void)

generic ptr x;

h3. Custom datatype

Defines a totally new type.

type large_int = int64
type int_arr = int ptr [size] // integer array
type func_sq = (p1, p2) -> (r1, r2) // function type

h3. Assignments

x = 5;
x, y = f();
x, y = 3, 4;
_ = f(); // blank, ignore

h3. If statements

if __ {
}
if simple-statement; __ {
} else {
}

h3. Ternary operator (??)

If condition is true, first expression is evaluated and becomes the result, if false the second expression is evaluated and becomes the result. Only one of two expressions is ever evaluated.

[variable] = [condition] ? [if true] : [if false]

h3. Switch statements

switch simple-statement; __ {
case 1, 2, 3 :
case i < 10 :
default :
}

switch { // true
}

h3. For loop

for {
}
for a < b {
}
for int i = 0; i < 10; i++ {
}
foreach [index], [value] in [collection] { // collection = array, range
}

h3. While and Do - While Loops

while [condition] {
}

do {
} while [condition]

h3. Return

return // no return or named parameter for result
return x, y

h3. Other statements

break [label]
continue [label]
goto [label]
continue // for fall through in switch statements

h3. Defer

defer {
}

h3. Label

label1: statements...

h3. Operators

Arithmetic operators : <notextile>+</notextile>, <notextile>-</notextile>, *, /, %
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT)
Shift operators : << , >>
String concatenation : a <notextile>+</notextile> b, a <notextile>+=</notextile> b
Comparison operators : ==, !=, <, >, <=, >=
Logical operators : && (AND), || (OR), ^ (NOT)
Increament / Decrement : i++, i--
Type conversion : (new-type)x

h3. Built-in functions / operators

len() sizeof()

h3. Namespace / Modules

module [...] // file level

module [...] {
}

module [...] { // nested module
   module [...] {
   }
}

module linux.fs.ext4 // nested module

ren/use module [old name] // full include within current namespace
ren/use module [old name] as [new name]

include "..." // include file
include <...>

h3. Assembly

asm {
}

register prefix with %

h3. Assert

assert()
static_assert()

h3. Comments

// single line comment
/* multi line comment */

h3. Data and function attributes (:)

:< Name of attribute > (Value1, Value2 = ...)

h3. Zero values

- 0 for numeric types,
- false for the boolean type, and
- "" (the empty string) for strings.

h3. Miscellaneous

static keyword - variable that saves its state even after function exits.
const, restrict, volatile, atomic
extern, static, thread_local, auto, register
const restrict - if an underlying hardware mechanism updates the value every second, but the variable is not writable in the (possibly embedded) hardware.



h3. Pre-processor

#define - Substitutes a preprocessor macro.
#include - Inserts a particular header from another file.
#undef - Undefines a preprocessor macro.
#ifdef - Returns true if this macro is defined.
#ifndef - Returns true if this macro is not defined.
#if - Tests if a compile time condition is true.
#else - The alternative for #if.
#elif - #else and #if in one statement.
#endif - Ends preprocessor conditional.
#error - Prints error message on stderr.
#pragma - Issues special commands to the compiler, using a standardized method.

Stringize (#) Operator - converts a macro parameter into a string constant.
#define message_for(a, b) printf(#a " and " #b ": are friends!\n") => Someone and Noone: are friends!

Token Pasting (##) Operator - It permits two separate tokens in the macro definition to be joined into a single token.
#define sayhello(n) printf ("times " #n " = %d", greet##n) -> printf ("times 50 = %d", greet50);

Macro Continuation () Operator [1]

Macros ??? [1]
