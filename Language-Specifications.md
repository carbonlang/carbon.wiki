### Globals

Prefix to access global variables - $

### Preprocessor

Prefix to use preprocessor directives - #

### Basic datatypes

(u)char - 8  
bool  
byte - 8  
short - 16  
int - 32  
(u)int(8|16|32|64)  
long - 64  
float - 32  
double - 64  
decimal - 128  
utf8
auto

< datatype > < variable1 >, < variable2 >, ... = value

Prefix - 0x / 0X

Suffix - U/L

### Pointers

Address of - @  
Pointer dereference - *

int ptr a;  
int ptr a[10];  
(int ptr) a[10];

No array and pointer jugad. Pointer to array != first element of the array - applicable in add / del.

### New and Delete operators

int x[] = new int[100] {  
  // on error  
}

def int $x[] // global declaration

$x = new int[10] {  
  // on error  
}

delete($x)

$x can be used later

Useful for allocating memory on heap and using a normal variable name rather than pointer

### Functions

func f1(p1, p2) -> (r1, r2) {  
}

func f1(p1, p2) { // void return  
}

func f1(p1, p2) _noreturn { // function does not return  
}

Function type = (p1, p2) -> (r1, r2)

Function pointer = (p1, p2) -> (r1, r2) ptr z;

Pointer to array of function pointers = (p1, p2) -> (r1, r2) ptr z[];

Array of function pointers = ((p1, p2) -> (r1, r2) ptr) z[];

Arguments  
- Pass by value (default). Note arrays are not allowed as pass by values.
- Pass by reference
- Pass by alias. Prefix with & / inout / alias ?? Parameters should be prefix with @ (address of) so can be used interchangably with reference. func param(& int c, & float z,...). Just syntatic sugar.

### Constants / Final / Readonly

const  
const_ptr

const int x;  
const int ptr x;  
int const_ptr x;  
const int const_ptr x;

### Alias

alias int ptr x;

### Composite datatypes

array = [] // arrays are not pointers

struct = struct (on pass by value copy the values) & access using . & ->

string = "   "

enum = week.sunday  
enum raw values ?  
case ?

### Array boundary check

if a[10]? {  
  // valid  
} else {  
  // error  
}

### Generic / Void values

generic ptr x;

### Custom datatype

type int int64;  
typedef ?

# Statements

### Assignments

x = 5;  
x, y = f();  
x, y = 3, 4;  
_ = f(); // blank, ignore

shorthand x := 10 ??

### If statements

if __ {  
}  
if simple-statement; __ {  
} else ...

### Ternary operator (??)

< condition > ? < if true > : < if false >

### Switch statements

switch simple-statement; __ {  
case 1, 2, 3 :  
case i < 10 :  
default :  
}

switch { // true  
}

### For loop

for {  
}  
for a < b {  
}  
for int i = 0; i < 10; i++ {  
}  
foreach < index >, < value > in < collection > { // collection = array, range  
}

### While and Do - While Loops

while < ... > {  
}

do {  
} while < ... >

### Return

return  
return x, y  
return // if named parameters for result

### Other statements

break < label >  
continue < label >  
goto < label >  
fallthough

### Defer

defer {  
}

### Label

label1: statements...

### Operators

Arithmetic operators : +, -, *, /, %  
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT)  
Shift operators : \<\< , \>\>
String concatenation : a + b, a += b  
Comparison operators : ==, !=, \<, \>, \<=, \>=  
Logical operators : && (AND), || (OR),  ^ (NOT)  
Address of : @  
Pointer to : *  
Increament / Decrement : i++, i--  
Type conversion : (new-type)x / newtype(x) ???

### Built-in functions / operators

len()
sizeof()

### Namespace / Modules

module < ... > // file level

module < ... > {  
}

module < ... > {  // nested module  
  module < ... > {  
  }  
}

module linux.fs.ext4 // nested module

ren/use module < old name > // full include within current namespace  
ren/use module < old name > as < new name >

include "..."  // include file  
include < ... >

### Assembly

asm {  
}

register prefix with %

### Assert

assert()  
static_assert()

### Pre-processor

#define Substitutes a preprocessor macro.  
#include Inserts a particular header from another file.  
#undef Undefines a preprocessor macro.  
#ifdef Returns true if this macro is defined.  
#ifndef Returns true if this macro is not defined.  
#if Tests if a compile time condition is true.  
#else The alternative for #if.  
#elif #else and #if in one statement.  
#endif Ends preprocessor conditional.  
#error Prints error message on stderr.  
#pragma Issues special commands to the compiler, using a standardized method.

Stringize (#) Operator - converts a macro parameter into a string constant.  
#define message_for(a, b) printf(#a " and " #b ": are friends!\n") => Someone and Noone: are friends!

Token Pasting (##) Operator - It permits two separate tokens in the macro definition to be joined into a single token.  
#define sayhello(n) printf ("times " #n " = %d", greet##n) -> printf ("times 50 = %d", greet50);

Macro Continuation (\) Operator.

### Pending

overload operators / functions / modules  
templates  
generics  
type methods + method chaining  
swift try? try!  
go  
anonymous functions  
function as first class object  
Assembly and low level code  
Nullable types  
Error handling
using ??
_Alignas, _Alignof, _Atomic, _Complex, _Generic, _Imaginary, _Noreturn, _Thread_local, __func__

