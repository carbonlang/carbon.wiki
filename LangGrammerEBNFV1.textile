h3. Reserved Words

module
char
bool
int
uint
int8
int16
int32
int64
uint8
uint16
uint32
uint64
float32
float64
float128
ptr
generic
new
calloc
alloc
free
def
const
struct
enum
union
type
if
else
switch
case
default
for
foreach
in
while
do
return
break
continue
defer
require
string
asm
public
private
protect
volatile
restrict
atomic
extern
auto
register
static
true
false
nil
goto

h3. Identifier

"_"

h3. Operators

<<
>>
==
!=
<=
>=
&&
||
++
--
+=
-=
*=
/=
%=
&=
|=
^=
>>=
<<=
->
=
+
-
*
/
%
&
|
^
@
<
>
?
(
)
[
]
{
}
,
;
:
.
~



h3. Notation

The syntax is specified using Extended Backus-Naur Form (EBNF):

Production  = [ Expression ] ;

Productions are expressions constructed from terms and the following operators, in increasing precedence:

|   alternation
()  grouping
[]  option (0 or 1 times)
{}  repetition (0 to n times)

Lower-case production names are used to identify lexical tokens. Lexical tokens are enclosed in double quotes "".

Non-terminals are in CamelCase.

The form a ... b represents the set of characters from a through b as alternatives.

h3. Letter and Digits

letter        = { unicode_letter | "_" } ;
decimal_digit = { "0" ... "9" } ;
binary_digit  = { "0" | "1" } ;
octal_digit   = { "0" ... "7" } ;
hex_digit     = { "0" ... "9" | "A" ... "F" | "a" ... "f" } ;

h3. Semicolon ??

Programs may omit most of these semicolons using the following two rules:

1. When the input is broken into tokens, a semicolon is automatically inserted into the token stream immediately after a line's final token if that token is
- an identifier
- an integer, floating-point, or string literal
- one of the keywords break, continue, fallthrough, or return
- one of the operators and delimiters ++, --, ), ], or }

h3. Tokens

- Identifiers
- Keywords
- Operators and delimiters
- Literals

2. To allow complex statements to occupy a single line, a semicolon may be omitted before a closing ")" or "}".

h3. Identifiers

Identifiers name program entities such as variables and types. An identifier is a sequence of one or more letters, digits and underscore. The first character in an identifier must be a letter.

identifier = letter { letter | decimal_digit | "_" } ;

h3. Reserved Keywords

The following keywords are reserved and may not be used as identifiers.

auto
ref
new
delete
const
const_ptr
func
defer
return
static
struct
enum
type
if
else
switch
case
default
for
foreach
while
do
break
continue
goto
len
sizeof
module
use
include
asm
assert
static_assert

h3. Operators and Delimiters

The following character sequences represent operators, delimiters, and other special tokens:

Arithmetic operators : + , -, *, /, %
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT)
Shift operators : << , >>
String concatenation : a + b, a + = b
Comparison operators : ==, !=, <, >, <=, >=
Logical operators : && (AND), || (OR), ^ (NOT)
Increament / Decrement : i++, i—
Assignment operators : + =, -=, *=, /=, %=, &=, |=, ^=, >>= <<=, &^=
Address of : @
Value pointed to : *
Pointer declaration : ptr
Function return values : ->
Ternary operator : ? :
If error operator : ? { }
Range operator : in
Parameter operator : (, )
Array access operator : [, ]
Block operator : {, }
Multiple parameters and return separator : ,
End of line : ;
Structure access : .
Type conversion : (new-type)value
Asm register prefix : %
Data and function attributes : :

h3. Integer literals

int_lit     = decimal_lit | binary_lit | octal_lit | hex_lit ;
decimal_lit = [ "#10#" ] ( "0" ... "9" ) { decimal_digit } ;
binary_lit  = "2#" ( "0" | "1" ) { binary_digit } ;
octal_lit   = "8#" ( "0" ... "7" ) { octal_digit } ;
hex_lit     = "16#" ( "0" ... "9" | "A" ... "F" | "a" ... "f" ) { hex_digit } ;

h3. Floating point literals

float_lit = decimals "." [ decimals ] [ exponent ]
            | decimals exponent
            | "." decimals [ exponent ] ;
decimals  = decimal_digit { decimal_digit } ;
exponent  = ( "e" | "E" ) [ "+" | "-" ] decimals ;

h3. String literals

string_lit             = raw_string_lit | interpreted_string_lit ;
raw_string_lit         = "`" { unicode_char | newline } "`" ;
interpreted_string_lit = `"` { unicode_value | byte_value } `"` ;

h3. Constants

h3. Variables

h3. Types

Defines new type.

Type = "type" TypeLiteral identifier

h4. Character types

h4. Boolean types

h4. Numeric types

h4. String types

h4. Array types

h4. Struct types

h4. Enumeration types

h4. Pointer types

h4. Function types