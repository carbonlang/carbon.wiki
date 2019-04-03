h3. TODO

- Generic / untyped pointer
- Result type
- Access function from global scope
- Import source files
- Strings
- Access modifiers
- Tuples
- String size[]

- Extension
- Data and function attributes
- Preprocessor
- type methods + method chaining
- function as first class object
- D - auto, global, slice, scope, fat pointer, templates, delegate, is, variadic functions, etc

h3. Globals (ok)

- Explicit global variables not allowed
- Use module variables / constants
- Only functions and type definitions allowed in global scope

```
module global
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

h3. Tuple (???)

- Does not create a new type like struct

```
(int, float) z = (1, 1.3)
z = (3, 3.3)
z[0] // int
z[1] // float

(int x, float y) z = (6, 6.3) // named elements
z.x
z.y

x, y = calc(10) // function returning multiple values : def calc(int) -> (int, float)
vs.
(x, y) = calc(10) // function returning a tupple : def calc(int) -> ((int, float))
```

h3. Pointers (ok)

Address of - @
Pointer dereference - *

```
ptr a : int
ptr[num] a : int // array of pointers to int
ptr a : int[num] // pointer to an array of int where num is the size of the array of int
ptr[num1] a : int[num2] // array of pointers to array of int
ptr z // generic pointer
ptr f2 : (int) -> (int) = @f1 // function pointer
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

int[10] a
int[10] b
a = b // not permitted
f1(a) // passing array as argument to function, not permitted
f1(@a) // passing pointer to the array is permitted
f1(ptr x : int[]) // definition of function receiving a array as parameter ???
```

h3. New/Alloc/Calloc/Free (ok)

```
ptr c1 : int
c1 = new(int) // allocation by data type, zero out the memory
if c1 == null
    // error handling
free(c1)

c2 = (ptr : int)alloc(num) // allocate by size in bytes, returns generic pointer address
c3 = (ptr : int)calloc(num) // allocate by size in bytes, returns generic pointer address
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

def (p1, p2) -> (r1)  // anonymous function
    ...
    () // call anonymous function

ptr f1 : (p1) -> (r1) // function pointer
f1 = @x1 // assign function pointer to point to another function
(*f1)(a1) // function call using pointer

def f1(ptr f2 : (a1) -> (r1)) // function pointer as parameter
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

h3. Composite datatypes - Array, Struct, Enum, Union (ok)

```
int[num] arr // Arrays

// When passed by value copy the values and access using "." and when pass as pointer use ~> operator
type struct Person
    age int
    ...

type enum Weekdays : long
    SUNDAY = 1,
    MONDAY,
    ...

Weekdays iso_week = Weekdays.SUNDAY

iso_week = Weekdays.SUNDAY

int x = (int)Weekdays.SUNDAY // explicit convert to int or respective type

switch iso_week
    case weekdays.SUNDAY : ... // all cases MUST be listed

Person p1 = (age: 34, gender: "M") // declare variable with initial values
Person p2 = (
    age : 34,
    ...
)

// union 

type union Result
    float ok
    error err

// Tagged union

type union Result : tag int
    float ok
    error err

Result r = calc(100)
match r
    case .ok: return .ok
    case .err : return .err

match calc(100)
    case .ok: return .ok
    rematch .err : return .err

check calc(100)
    // if error execute the following cases
    case .err.FILE_NOT_FOUND : ...
    case .err.DISK FULL : ...
```

h3. Structures and pointers (ok)

```
(*p).name
p1~>name 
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

h3. Label (ok)

```
label1: statements...
```

h3. Operators (ok)

Arithmetic operators : <notextile>+</notextile>, <notextile>-</notextile>, *, /, %
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT), ~ (BITWISE NEGATION)
Shift operators : << , >>
String concatenation : a <notextile>+</notextile> b, a <notextile>+=</notextile> b
Comparison operators : ==, !=, <, >, <=, >=
Logical operators : && (AND), || (OR), ! (NOT)
Increament / Decrement : i++, i--
Assignment operators : =, +=, -=, *=, /=, %=
Type conversion : (new-type)x
Ternary operator : ?:

h3. Built-in functions / operators (ok)

len()
size()
new(), alloc(), calloc(), free()

h3. Modules (ok)

```
module m2
    ...

module m3 // nested module
    module c3
        ...

module linux.fs.ext4 // nested module
    ...

use m1.x1 // introduce a name in current declaration thus avoid need to qualify.
          // it can be a single identifier or a entire namespace.

.main() // acccess function from global scope

module m2 = m1.x1.c1 // rename a module, scope rules apply
```

- Executable program has one main() function in global scope where the execution begins
- Library files do not have main() function
- Module declaration comes after the import declarations in the file
- Use fully qualified name if want to access a identifier in the parent module
- Modules can have module level variables / constants
- Global variables and constants not permitted, use a module called "global"
- If you want to access a function in global scope then prepend it with a "."

h3. Imports (Libraries / Source files)

Import libraries

```
import 'app/math' // Import a entire library
import 'trig' from 'app/math' // Import a specific module or function from a library
import 'trig' from 'app/math' as calc // Import a specific module or function from a library and rename it
import 'trig' from 'app/math' as . // Import a specific module or function from a library and insert in local scope
```

Import source files

```
import './f1.crb' // Import from relative path
import '../../gen.crb' // Import from relative path but parent folders
import '/usr/src/projects/f3.crb' // Import from absolute path
import 'f1.crb' // Import as per import path rules
```

General rules :-
- There is one main source file per application
- As per import statements in the source files it will automatically import all modules and source files and there is no need to compile individual files separately and link them
- If you want to use any function in parent file, then will have to include the parent file also\
- If file not found compile will fail
- Module name is independent of file name
- When compiling specify output executable file name as -o parameter
- Import can be used anywhere within the source file ??
- Scope rules apply
- Access the modules using the "."

Import path rules :-
- Relative local path
- Full path
- $LOAD_PATH

h3. Strings (ok)

- immutable
- internally stored as array of bytes (unit8) whose first 4 bytes and holds the length of the string len(s)
- string array of bytes storage is independent of the format (ASCII, utf-8, utf-16, utf-32, etc)
- all strings are utf-8 encoded
- foreach loop -> each char / rune (uint32)
- for loop -> each byte
- len(s) -> number of bytes in a string
- % used as format specifier
- raw string does not support unicode \u{...}
- raw string does not support variable expansion, used in regular expressions
- raw string no language specific interpretation
- string is always pass by reference
- each character can be mutable individual but not extension or reduction of length is permitted
- unicode character - hex data is stored in actual file
- access using string methods

```
string str1

r'...' // raw string
r"..." // raw string
'...'  // interpreted string
"..."  // interpreted string

r'''...''' // raw heredoc string
r"""...""" // raw heredoc string
'''...'''  // interpreted heredoc string
"""..."""  // interpreted heredoc string

\u{...} // unicode character

"... #{var1} ..." // variable substitution

"..." + "..." // contact string

print("hello world") - normal print
printn("hello world") - print with new line added automatically at the end of line
printf("hello world from %s", name) - print with support for formatted output

string heredoc1 = """  // string starts from next line
    data starts from here
    optional marker can be any character(s)
    start-marker if it contains { or [ like characters then it will automatically substitute the } or ] as end-marker
    data ends here
    """ // string ends on previous lines, extra space on this line is removed

str.at(0) // string methods
str.sub(0, 4) // string methods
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
- private (access only within the same module and sub modules)
- Applicable for function / modules variables / structure definition

```
public def...
public int ...
public struct ...
```

h3. Miscellaneous (ok)

- blank identifier - "_"

h3. Type qualifiers

- const - constant.
- volatile - dont optimize. value many change from any other source. always do a fresh read.
- restrict - only access through the pointer.
- atomic - all atomic operations are a single unit.
- const restrict - if an underlying hardware mechanism updates the value every second, but the variable is not writable in the (possibly embedded) hardware.

h3. Storage class

- register - hint to allot hardware register for that variable.
- static - variable that saves its state even after function exits. zero initialized.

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

h3. Function overloading (ok)

- Permitted
- Same function name with different parameters

h3. Operator overloading (ok)

```
def +(int a, int b) -> (....)       // both parameters by value
def -(int a, ptr b : int) -> (....) // second parameter by reference
def +(struct Person p, ptr q : int) -> (...)
```

- Arguments can be pass by value or reference

```
// Operators that cannot be overloaded
. (dot)
::
?:
```

h3. Struct / Union / Enum methods (ok)

```
type struct Person
    def sing(....) -> (....) // struct function defined within the struct
        this // pointer to the object
        *this // value of the object

extend struct Person
    def sleep(....) -> (....) // struct function defined outside of the struct
        this // pointer to the object
        *this // value of the object

```

h3. Type methods (ok)

```
extend int
    def up() -> ()
        this // pointer to the object
        *this // value of the object
```
- Can be basic or user defined type, struct, union, array ???

h3. Variable arguments (ok)

The variables are automatically defined in a variable argument function

```
def varfunc(...) // function accepting variable arguments
ptr va_start : byte // pointer to 1st byte of 1st argument, if no arguments then the value is null
ptr va_end : byte   // pointer to the last byte of the last argument
ptr va_next : byte  // pointer to starting byte of next variable
va_arg(int) // return value of the current argument and advance va_next to next argument
```

h3. Reference types (ok)

- string - ""
- array - []
- pointer - null

h3. Zero values (ok)

bool = false
numeric  = 0 or 0.0
char = "\0"
struct
enum
union

h3. Extensions

- Only add functions for struct and other types

h3. Error handling

- overflow / underflow / divide by zero can be checked using macros
- signal and signal handlers
- segmentation fault and out of memory errors - null check and signal handlers
- defer
- die, panic, exit, etc
- Result type

h3. Safe navigation operator

- check for null rather than throwing a error
- replaces == null
- null condition operator
- null coalescing operator

```
a?.b // returns null is "a" is null else returns a.b
a?.b?.c ?? 0 // returns "0" is either a or b is null else returns a.b.c
a[10]?.c // if a[10] is null returns null
```

```
ptr z : int[]
z = new(int[100]) // saves the size
*z[10] = 1
*z.len
z = (ptr z : int[])calloc(sizeof(int) * 100)
```

- String is not a array, nor can it be accessed using array suffixes
- Its a block of memory + size
- Its not a pointer
- Use string methods to access elements of the string
- string != arrays

- Slice

```
int[..] a = b.slice(1, 2)

// internal implementation
slice {
    pointer_to_array
    size
}
```

h3. Generics

Generic functions

```
def calc<T, V>(T t1, V t2)
    print(t1, t2)

def calc<char, char>(T t1, V v2)
    print("Template specialization")
    print(t1, t2)

calc<int, string>(10, "Hello")
```

Generic types

```
struct Stack<T>
    T top
    ptr next : T 
```

h3. Nullable types (??)

- Cannot be a reference type
- Null coalescing operator (??) is a binary operator

```
nullable<bool> b = null / true / false
bool? b = 10
bool? b = bull

b.has_value
b.value
b == null
b != null
bool c = b ?? true // null coalescing operator

b.get_value_or_default()
b.has_value()
b.value()

// internal representation
struct nullable<T>
    private bool hasValue
    internal T value
```


